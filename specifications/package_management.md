---
layout: default
title: Package Management
parent: Specifications
nav_order: 3
description: Package lifecycle, dependency resolution, and Straylight CLI/daemon architecture.
---

# Freeside OS: Package Management & Deployment Specification

> [!NOTE]
> **Implementation Status:** `straylight` and `straylightd` implement socket-activated Varlink IPC (`/run/straylightd.sock`), Polkit + `SO_PEERCRED` authorization, 3-way Merkle tree synchronization over HTTP(S), single-pass Pacman-style package extraction/removal (`/usr/lib/freeside/db/<pkg>.files` v2 ledger + `<pkg>.manifest`), Btrfs `@rootfs_*` generation management, WAL crash recovery (`straylight-recover.service`), `status` / `add` / `remove` / `sync [--name NAME]` / `restore [--check]` / `search` / `list` / `show` / `gen {list, diff, rollback, pin, unpin, name, remove, prune}`, and `pkg {build, install, upload}`.
>
> **Post-Launch Roadmap:** `casync` chunking (`.caidx`), `versions` history lookup, `diff` / `reset` overlay commands, and the automated Wintermute curator loop are deferred to post-launch.

---

## 1. Straylight CLI & Daemon Architecture

Freeside splits package management, system mutations, and repository hosting across three binaries sharing the `straylight` library (`foundation`, `package`, `generation`, `repository`, `builder`, `adapters`):

1. **User-Space CLI (`straylight`):** Thin client built with `clap`, `console`, and `indicatif`. Handles local developer commands (`straylight pkg build`, `straylight pkg install`, `straylight pkg upload`) and forwards all system-level operations over Varlink to `straylightd`.
2. **Privileged System Daemon (`straylightd`):** Socket-activated via systemd (`straylightd.socket` → `/run/straylightd.sock`) with a declarative Varlink router (`adapters/varlink/router.rs`). Owns desired/actual state reconciliation, Btrfs generation snapshots, UKI staging, and crash recovery.
3. **Repository Registry (`straylight-registry`):** Manages Ed25519 signing keys, generates signed `trees/<hash>.toml` and `branches/<branch>/head.toml` manifests, verifies builder SSH attestations, and serves the PR upload/promotion/GC HTTP API (`tiny_http`).

### 1.1 Socket-Activated Execution Model

To minimize resident memory footprint, `straylightd` is activated on demand:

1. **Socket Unit:** `straylightd.socket` (enabled in `/usr/lib/systemd/system/sockets.target.wants/`) listens on `/run/straylightd.sock` (`SocketMode=0666` so any local user can connect and let Polkit enforce authorization).
2. **On-Demand Activation:** `systemd` spawns `straylightd.service` (`/usr/libexec/straylightd`, without `network-online.target` dependency so offline commands activate immediately) passing the listening socket via `LISTEN_FDS` (fd 3, validated with `socket_acceptconn` and `FD_CLOEXEC`).
3. **Bounded Thread-Per-Connection & Admission Control:** `straylightd` inspects peer credentials at `accept()`, enforces `MAX_TOTAL_CONNS = 16` (`ROOT_RESERVED_SLOTS = 2` reserved for `uid == 0`), `MAX_CONNS_PER_UID = 4`, 10-second idle read timeouts, and asymmetric frame limits (`MAX_REQUEST_FRAME_BYTES = 64 KiB` inbound to preserve the DoS boundary on the `0666` socket; `MAX_REPLY_FRAME_BYTES = 16 MiB` outbound for large `list`/`search`/`show --files` responses). Read-only RPCs run concurrently; mutating RPCs serialize behind an in-process `Mutex<()>` and `0600` `/run/straylight/sync.lock` (inside `0700` `/run/straylight/`).
4. **Handshake, Streaming & Shutdown:** Clients send `org.freeside.straylight.Hello`, then invoke methods (`more: true` / `continues: true` streaming for `Sync` and `Restore` progress, and for `ImportLocalPackage`'s FD-transfer readiness handshake). `straylightd` handles `SIGTERM`/`SIGINT` cleanly, draining active clients so `BtrfsPoolGuard` unmounts per-session `/run/straylight/pool-<pid>-<seq>` mounts, and exits after `STRAYLIGHTD_IDLE_TIMEOUT_SECS` (default `60`s) when idle.

### 1.2 Varlink Protocol (`org.freeside.straylight`)

`straylightd` speaks NUL-terminated (`\0`) JSON Varlink over `/run/straylightd.sock`. The canonical IDL lives at `straylight/varlink/org.freeside.straylight.varlink` and is embedded at compile time, supporting standard `org.varlink.service.GetInfo` and `org.varlink.service.GetInterfaceDescription` introspection.

| Method | Auth Required | Description |
| :--- | :--- | :--- |
| `Hello(client_name, client_version, protocol_version)` | No | Logs sanitized client identity and validates `protocol_version == 1`. |
| `Status(refresh)` | No | Returns active/pending `@rootfs_*` subvolumes, package diffs, last repo contact (`/var/lib/freeside/repo-state.toml`), desired config, and pending changes; when `refresh` is `true`, refreshes upstream `head.toml` and tree cache first (soft-failing into `last_error` when offline). |
| `AddPackages(packages)` | `manage-packages` | Appends package(s) to `[packages].apps` in `/etc/freeside/packages.toml`. |
| `RemovePackages(packages)` | `manage-packages` | Removes package(s) from `[packages].apps` and `[packages.local]` in `/etc/freeside/packages.toml`. |
| `Sync(dry_run, add_packages, remove_packages, name)` | `sync` *(read-only when `dry_run`)* | Performs 3-way Merkle reconciliation (optionally updating `/etc/freeside/packages.toml` if `add_packages`/`remove_packages` are supplied via RPC), streams `ProgressEvent`s, commits `@rootfs_<gen>_<hash>` (optionally named), and runs auto-prune when `[prune].auto_prune = true` in `/etc/freeside/straylight.toml`. |
| `Restore(check)` | `sync` *(read-only when `check`)* | Verifies installed package file ledgers against the active rootfs (with cached check support) and repairs drifted packages into a new generation. |
| `Prune(keep, recover_only, dry_run, older_than_secs, clean_cache)` | `prune` *(read-only when `dry_run`)* | Cleans interrupted staging artifacts/WAL, orphans, old unpinned `@rootfs_*` generations + ESP entries/UKIs (default `keep` from `/etc/freeside/straylight.toml` or `2`), and optionally unreferenced cached tarballs and cached tree manifests. |
| `ListGenerations()` | No | Lists all `@rootfs_*` generations with names, total & exclusive Btrfs sizes, dates, profiles, kernels, cache usage, and orphan report. |
| `DiffGenerations(from, to)` | No | Diffs packages, profile, branch, and tree between two generations (defaults `to` to the running generation). |
| `PinGeneration(generation, pinned)` | `prune` | Persists pinned generations in `/var/lib/freeside/pinned-generations.toml` to protect them from `gen prune`. |
| `NameGeneration(generation, name)` | `prune` | Assigns or clears a unique human-readable label in `/var/lib/freeside/generation-names.toml` and updates the generation's systemd-boot entry title. |
| `RemoveGenerations(generations, dry_run)` | `prune` *(read-only when `dry_run`)* | Explicitly deletes inactive generations (including pinned ones), cleaning up pin/name metadata and unreferenced boot entries/UKIs. |
| `RollbackGeneration(generation)` | `sync` | Sets `btrfs subvolume set-default` to the previous or specified generation. |
| `ImportLocalPackage(filename)` | `sync` | Receives a local tarball FD over `SCM_RIGHTS`, caches & hashes it under `/var/cache/straylight/packages/` (capped at 512 MiB), and registers `[packages.local.<pkg>]` *(daemon & Varlink client only; no CLI subcommand yet)*. |
| `SearchPackages(queries, group, refresh, offline)` | No | Searches the cached or refreshed repository tree (`trees/<hash>.toml` under `/var/cache/straylight/trees/`) with installed/pending annotations. |
| `ListPackages(explicit, local, upgradable, generation, refresh, offline)` | No | Lists installed packages in the running or specified generation, optionally filtered to `--explicit`, `--local`, or `--upgradable`. |
| `ShowPackage(name, files, generation, refresh, offline)` | No | Returns merged installed + repository metadata, dependencies, reverse dependencies, profiles, sizes, and optional owned file paths. |

### 1.3 Peer Credential & Polkit Authorization

On every accepted connection, `straylightd` captures peer `(pid, uid, gid)` via `SO_PEERCRED` and opens a `pidfd` (`pidfd_open` with before/after `/proc/<pid>/stat` start-time verification):

* **Root Fast-Path (`uid == 0`):** Immediately authorized without a D-Bus round-trip.
* **Non-Root Callers:** `straylightd` calls `polkitd` (`org.freedesktop.PolicyKit1.Authority.CheckAuthorization`) over system D-Bus with `pidfd` + `uid`, structured `details`, and a unique `cancellation_id` (cancelled via `CancelCheckAuthorization` if the client disconnects mid-prompt). `polkit/10-straylight.rules` (`/usr/share/polkit-1/rules.d/10-straylight.rules`) grants passwordless access to users in the `wheel` group; non-`wheel` callers fall back to `org.freeside.straylight.policy` (`auth_admin` / `auth_admin_keep` via an active Polkit authentication agent):
  * `org.freeside.straylight.sync` (`allow_active = auth_admin_keep`, implies `manage-packages`)
  * `org.freeside.straylight.manage-packages` (`allow_active = auth_admin_keep`)
  * `org.freeside.straylight.prune` (`allow_active = auth_admin`)

### 1.4 CLI Command Mapping

| Command | Execution Domain | Description |
| :--- | :--- | :--- |
| **`status [--refresh] [--json]`** | `straylightd` (`Status`) | Displays active/pending generations, last repo check, pending package/profile changes, and drift (`--refresh` forces an upstream metadata check; status also implicitly refreshes when the last successful check is more than 12 hours old or missing; `straylight-check.timer` runs this every 6 hours). |
| **`add <pkg...>`** | `straylightd` (`AddPackages`) | Adds package(s) to `/etc/freeside/packages.toml` without mutating Btrfs. |
| **`remove <pkg...>`** | `straylightd` (`RemovePackages`) | Removes package(s) from `/etc/freeside/packages.toml` (including `[packages.local]` overrides). |
| **`sync [-n \| --dry-run] [--name NAME]`** | `straylightd` (`Sync`) | Reconciles desired state, installed state, and target repo tree (expanding transitive dependencies for `apps`); displays the plan before applying, creates the next `@rootfs_*` generation (optionally named), caches `trees/<hash>.toml` under `/var/cache/straylight/trees/`, updates `/var/lib/freeside/repo-state.toml`, and auto-prunes when enabled in `/etc/freeside/straylight.toml` (`-n` is unauthenticated and makes no Btrfs/boot/config changes). |
| **`restore [--check]`** | `straylightd` (`Restore`) | Verifies installed package integrity against `/usr/lib/freeside/db/<pkg>.files` (and repairs drifted packages into a new generation unless `--check` is passed). |
| **`search <query...> [--group G] [--refresh \| --offline] [--json]`** | `straylightd` (`SearchPackages`) | Searches available packages in the repository tree (15-minute TTL cache with offline fallback). |
| **`list [--explicit \| --local \| --upgradable] [--gen GEN] [--refresh \| --offline] [--json]`** (`ls`) | `straylightd` (`ListPackages`) | Lists installed packages (offline by default; `--upgradable` checks the repository tree). |
| **`show <pkg> [-f \| --files] [--gen GEN] [--refresh \| --offline] [--json]`** (`info`) | `straylightd` (`ShowPackage`) | Shows detailed metadata, dependencies, reverse dependencies, profiles, and optionally owned files for an installed or available package. |
| **`gen list [--json]`** (`ls`) | `straylightd` (`ListGenerations`) | Shows all installed generations with total & exclusive Btrfs sizes, dates, profiles, branches, trees, kernels, cache stats, and detected orphans. |
| **`gen diff <from> [to] [--json]`** | `straylightd` (`DiffGenerations`) | Shows offline package/profile/branch/tree differences between two generations. |
| **`gen rollback [gen]`** (`activate`) | `straylightd` (`RollbackGeneration`) | Sets the default boot subvolume to the previous (or specified) generation. |
| **`gen pin \| unpin <gen>`** | `straylightd` (`PinGeneration`) | Protects or unprotects a generation from `gen prune` (`/var/lib/freeside/pinned-generations.toml`). |
| **`gen name <gen> <name \| --clear>`** | `straylightd` (`NameGeneration`) | Assigns or clears a unique human-readable generation name (`/var/lib/freeside/generation-names.toml`) and updates its systemd-boot entry title. |
| **`gen remove <gen...> [-n]`** (`rm`) | `straylightd` (`RemoveGenerations`) | Explicitly deletes inactive generation(s), including pinned ones (`-n` is strictly read-only and unauthenticated). |
| **`gen prune [--keep N] [--older-than DUR] [--cache] [--recover-only] [-n]`** | `straylightd` (`Prune`) | Recovers interrupted syncs/orphans, deletes old unpinned generations beyond `N` (default from `/etc/freeside/straylight.toml` or `2`, optionally filtered by age), and optionally cleans unreferenced cached tarballs and cached tree manifests (`-n` is strictly read-only and unauthenticated). |
| **`pkg build [--pkg NAME \| --group G \| --dependents P \| --stale] [--keep-sandbox] [--sandbox-mode MODE] [--fetch-missing] ...`** | Local Dev CLI | Compiles packages inside isolated `systemd-nspawn` sandboxes (`--bind-ro` recipes, disk-backed scoped `meta`/`logs`/`workspace`, `env_clear()`). Supports `tarball` and `packages` sandbox assembly modes plus repo/key flags. |
| **`pkg install --root <DIR> <target>`** | Local Dev CLI | Offline rootfs staging only (requires `--root` or `STRAYLIGHT_RW_SYSTEM_ROOT`; does not write `packages.toml`). |
| **`pkg upload --pkg <name>... --pr <N> --ssh-key <PATH> --registry <URL>`** | Local Dev CLI | Signs a `freeside-pr-attestation-v1` batch with the user's SSH Ed25519 key and uploads tarballs to `straylight-registry` (`--registry` may also come from `STRAYLIGHT_REGISTRY_URL`; optional `--packages-dir`, `--tarballs-dir`, `--base-tree`; no `straylightd`). |
| **`straylight-registry <cmd>`** | Repo Operator CLI / Server | `serve` (`LocalDir` + `LocalGit` HTTP registry), `keygen`, `generate`, `sign`, `verify-attestation`. |
| *`versions <pkg>`* | *Post-Launch Roadmap* | Lists historical `<tree_hash>` values containing each version of `<pkg>` for rollback pinning. |
| *`diff <pkg>` / `reset <pkg>`* | *Post-Launch Roadmap* | Compares or resets OverlayFS `/etc` overrides against `/usr/share/freeside/etc/`. |

---

## 2. Desired vs. Actual State & Pacman-Style Package Engine

### 2.1 State Separation (`/etc` vs. `/usr`)

* **Desired State (`/etc/freeside/packages.toml` — OverlayFS upperdir):** User-owned intent (`profile`, optional `branch`/`tree` pin, optional `repo` override, additive `apps`). The `straylight sync` CLI **never mutates** this file (though the Varlink `Sync` RPC can atomically update it if `add_packages`/`remove_packages` are passed).
* **Repositories (`/etc/freeside/repos.toml` — OverlayFS lowerdir `/usr/share/freeside/etc/freeside/repos.toml`):** `[repos.<name>]` definitions (`branch`, `src_url`, `bin_url`, `binary_only`), seeded with OS defaults and writable in `/etc` for local overrides.
* **Straylight Configuration (`/etc/freeside/straylight.toml` — OverlayFS lowerdir `/usr/share/freeside/etc/freeside/straylight.toml`):** Unified runtime policy for `straylightd` (`[prune]` with `keep = 2`, `auto_prune = false`, `clean_cache = false`) and `straylight pkg build` (`[sandbox]` with `mode = "tarball" | "packages"`, `fetch_missing = false`).
* **Generation Metadata (`/var/lib/freeside/pinned-generations.toml`, `/var/lib/freeside/generation-names.toml`):** Mutable per-host pin state and unique human-readable labels for `@rootfs_*` generations.
* **Actual Generation State (`/usr/lib/freeside/state.toml`):** Written by `straylightd` inside the new generation before sealing `ro = true`. Rolling back a Btrfs generation automatically rolls back `state.toml` to match.
* **File Ownership Ledger (`/usr/lib/freeside/db/<pkg>.files` & `<pkg>.manifest`):** Versioned v2 ledger (`# package-db version: 2`, 7-column TSV recording entry type `d`/`f`/`l`/`h`, mode, uid, gid, size, digest/target, and relative path, with backward-compatible v1 bare-path reading) alongside the installed `package.manifest`, stored inside the generation itself and used by `straylight restore [--check]` to verify or restore package-owned files (caching check results in `/var/cache/straylight/restore-check.toml` by tree hash, generation, and timestamp; `--check` always runs a full check and refreshes the cache).

### 2.2 Single-Pass Extraction & Removal Engine

Replaces multi-scan extraction with a single linear stream per `.tar.gz` (`apply_package_tarball`):

1. **Metadata Pass:** Reads `meta/files.toml` (extended with `type = "file" | "symlink" | "hardlink"` and `target`) and `meta/package.manifest` into memory with strict size caps (16 MiB / 1 MiB). Arbitrary `meta/hooks/*` scripts are not supported.
2. **Single-Pass Differential Extraction:** Iterates the `.tar.gz` once, rejecting `..`, control characters, parent-symlink escapes, undeclared entries, and special device/FIFO entries:
   * Skips `meta/*`.
   * Relocates `./etc/...` payload paths to `./usr/share/freeside/etc/...` so OverlayFS exposes package defaults cleanly, and normalizes UsrMerge paths (`usr/sbin`/`sbin`/`bin` → `usr/bin`; `usr/lib64`/`lib64`/`lib` → `usr/lib`, skipping compat symlinks).
   * **Regular files:** Compares size, mode, uid, gid, and SHA256 against the destination; skips identical files, or streams/verifies SHA256 + byte count atomically (`create_unique_temp_file` + `sync_all` + `rename`) and applies `lchown` before `chmod` (preserving `S_ISUID`/`S_ISGID`).
   * **Symlinks:** Skips if `readlink` already matches; otherwise replaces atomically (never `remove_dir_all` on non-empty dirs).
   * **Hardlinks:** Deferred until regular files are in place, then linked if `(dev, ino)` differs.
3. **Upgrade Cleanup, DB Registration & Declarative Triggers:** Diffs the previous `<pkg>.files` ledger (supporting both v2 TSV and legacy v1 bare-path entries) to delete retired files not shared with other packages, writes `/usr/lib/freeside/db/<pkg>.files` (v2 ledger format) and `<pkg>.manifest` atomically, and runs matching Phase A `/usr/lib/freeside/triggers/*.toml` specs once inside `@rootfs.next` via `/usr/bin/unshare --mount --pid --fork --mount-proc --net --ipc --uts --root=<staging_root>` (falling back to `chroot` if `/usr/bin/unshare` is absent) with `env_clear()`, `PATH=/usr/bin:/bin`, and `umask(0022)` before sealing `ro = true`.
4. **Clean Removal (`remove_package`):** Loads all other installed packages' `db/*.files` into a `HashSet`, unlinks only paths exclusive to the removed package, deletes `<pkg>.files`, and prunes empty parent directories upward (stopping before protected system directories).

---

## 3. Transactional Sync, Error Handling & Power-Loss Recovery

### 3.1 Three-Way Merkle Reconciliation

`straylight sync` reconciles three inputs:
1. **Desired Intent:** `/etc/freeside/packages.toml` (`profile`, `apps`, `[packages.local]` overrides with `sha256`, optional `branch`/`tree` pin).
2. **Installed State:** `/usr/lib/freeside/state.toml` (`branch`, `tree` Merkle root, `profile`, `desired_apps`, `local_overrides`, `{pkg: {version, sha256}}`).
3. **Target Repo Tree:** Ed25519-signed `branches/<branch>/head.toml` (domain `"freeside-head-v1\n"`, `tree_sha256`) → Ed25519-signed `trees/<target_tree_hash>.toml` (domain `"freeside-tree-v1\n"`, verified Merkle root, `size`-capped `{version, tarball, sha256, size}` leaves pointing to `objects/tgz/<sha256>.tar.gz`). Trusted public keys are scoped per repository in `/usr/lib/freeside/keys/<repo>/*.pub` and `/etc/freeside/keys/<repo>/*.pub`.

### 3.2 Atomic Btrfs Generation Lifecycle (Plan-then-Execute)

`generation/planner.rs` computes pure, zero-I/O `SyncPlan` / `PrunePlan` structures before any disk mutation occurs (ensuring `--dry-run` and live execution share a single source of truth), and both `sync` and `restore` execute through a shared `GenerationTransaction`:

1. **Lock & Preflight:** Acquires non-blocking `flock` on `0600` `/run/straylight/sync.lock` (inside `0700` `/run/straylight/`), runs interrupted-transaction recovery, and checks free disk space via `statvfs`.
2. **Download & Verify First:** Downloads and SHA256/size-verifies all required `.tar.gz` tarballs into `/var/cache/straylight/packages/` (`*.straylight_tmp` + `fsync` + `rename`) *before* creating any Btrfs snapshot.
3. **Stage Snapshot:** Mounts `subvolid=5,nosuid,nodev` at a per-session unique `0700` `/run/straylight/pool-<pid>-<seq>` directory via an RAII `BtrfsPoolGuard` (preventing concurrent read/write mount collisions), records `state = "staging"` in `/var/lib/freeside/sync-state.toml`, snapshots the current default generation → `@rootfs.next`, and sets `ro = false`.
4. **Mutate, Trigger & Stage UKI:** Applies removals, single-pass installs/updates, runs matching `/usr/lib/freeside/triggers/*.toml`, writes `@rootfs.next/usr/lib/freeside/state.toml`, stages `@rootfs.next/usr/lib/kernel/uki-<kver>.efi` to `/boot/EFI/freeside/uki-<kver>.efi` (only if not already present, with `/boot` free-space preflight), reads `@rootfs.next/usr/lib/kernel/cmdline`, and updates `sync-state.toml` to `state = "committing"`.
5. **Seal, Flip Default & Write Boot Entry ([FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md) Phase 1):** Seals `@rootfs.next` `ro = true`, renames it to `@rootfs_<gen>_<short_hash>`, runs `btrfs filesystem sync` and `btrfs subvolume set-default`, writes `/boot/loader/entries/freeside-<gen>-<short_hash>.conf` (`options <base_cmdline> rootflags=subvol=@rootfs_<gen>_<short_hash>`, since `systemd-stub` replaces `.cmdline` when `options` is set with Secure Boot disabled), and deletes `sync-state.toml`.

### 3.3 Boot-Time Crash Recovery (`straylight-recover.service`)

`straylight-recover.service` (`Type=oneshot`, `Before=sysinit.target`, enabled under `multi-user.target.wants/`, gated by `ConditionPathExists=/var/lib/freeside/sync-state.toml`) invokes `/usr/libexec/straylightd --recover-oneshot` directly (zero Varlink/Polkit/D-Bus dependency):
* **Normal boots:** `sync-state.toml` does not exist, so systemd skips the unit in 0ms.
* **Post-power-loss boots:** Detects `sync-state.toml`, deletes any dirty `@rootfs.next` and `*.straylight_tmp` files, preserves committed generations whose `default_subvolume` already flipped, cleans uncommitted entries/UKIs, and removes `sync-state.toml`.

---

## 4. Overlay Configuration Resets & Diffing *(Post-Launch Roadmap)*

Because `/etc` uses OverlayFS (lowerdir: `/usr/share/freeside/etc/`, upperdir: `/var/lib/freeside/mutable-etc/`), user modifications remain isolated from immutable generations:
* **`straylight diff <package>`:** Diffs `/usr/share/freeside/etc/<package>/` against `/etc/<package>/`.
* **`straylight reset <package>`:** Removes `/var/lib/freeside/mutable-etc/<package>/` to restore stock defaults.

---

## 5. `casync` Distribution & Wintermute Curator *(Post-Launch Roadmap)*

Post-launch releases will layer `casync` chunking (`.caidx` + `/var/lib/straylight/local/chunks/`) onto `trees/<tree_hash>.toml` (whose schema already reserves an optional `caidx` field) and automate package triage, QEMU+`swtpm` boot gating, and UKI signing via the **Wintermute** curator loop.
