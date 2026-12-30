---
layout: default
title: Known Limitations
parent: Reference
nav_order: 4
description: Current alpha limitations, known bugs, missing functionality, and deferred roadmap items across Freeside OS.
---

# Known Limitations & Missing Functionality

> [!WARNING]
> **Early-Alpha Status:** Freeside OS is an early-stage, self-hosting developer distribution under active development and is **not ready for general end-user or production adoption**. This page documents current gaps, known bugs, and intentionally deferred features grounded in the current codebase.

---

## 1. Architecture, Hardware & Desktop

* **x86_64 UEFI Only:** Both the Live ISO and installed systems require 64-bit x86 UEFI firmware. Legacy BIOS/CSM and non-x86 architectures (`aarch64`/ARM64, RISC-V) are unsupported.
* **No `linux-firmware` or `fwupd`:** Although the mainline 7.4 kernel builds broad driver modules (Intel/AMD/Nouveau DRM, Intel/Atheros/Realtek/Broadcom Wi-Fi, Bluetooth, SOF audio), no firmware blobs are packaged yet. Real-world laptops and desktops requiring external firmware for Wi-Fi, Bluetooth, GPU acceleration, or audio will lack full hardware support until `linux-firmware` is packaged.
* **No Desktop / Graphical Profile Yet:** `system/profiles.toml` currently provides headless and developer profiles (`core`, `server`, `dev`). A `desktop` Wayland profile (`wayland`, `mesa`, `pipewire`, `wireplumber`, `gstreamer`, `bluez`, terminal/compositor) is deferred to post-launch.
* **Small Initial Package Catalog (107 Packages):** Coverage focuses on self-hosting OS infrastructure, containers (`podman`), and core CLI tooling. Commonly expected utilities such as `iproute2`, `nftables`/`ufw`, `netcat-openbsd`, `dnsmasq`, `podman-compose`, `bat`, `ripgrep`, `fd`, `fzf`, and `tldr` are not packaged yet.

---

## 2. Boot, UEFI Secure Boot & TPM2

* **UEFI Secure Boot Not Enforced ([FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md) Phase 2 Deferred):**
  * `systemd-bootx64.efi` and `/boot/EFI/freeside/uki-<kver>.efi` are currently unsigned.
  * Generation selection relies on Phase 1 Type #1 `.conf` `options` (which `systemd-stub` ignores under Secure Boot); the Phase 2 `freeside-subvol-generator` (`LoaderEntrySelected`), `+3` automatic boot-counting rollback (`systemd-bless-boot.service`), and upstream-signed `/boot/loader/addons/*.addon.efi` catalog are not yet implemented.
  * Development/QEMU serial console and `fsck.mode=skip` flags remain baked into `packages/linux-uki/cmdline`.
* **TPM2 LUKS2 Auto-Unlock Non-Functional Out of the Box:**
  * `packages/systemd` is not yet compiled with `-Dtpm2=enabled` or `-Dopenssl=enabled` (and does not declare `tpm2-tss`/`openssl` dependencies), so `systemd-cryptenroll` / `systemd-cryptsetup` TPM2 integration cannot function until `systemd` is rebuilt with TPM2 support.
  * `freeside-install` currently binds raw `--tpm2-pcrs=0+7` (which breaks on UEFI firmware updates) rather than the planned signed PCR 11 policy ([FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md)).

---

## 3. Installer (`freeside-install`) & Live ISO

* **TUI Profile Selector Mismatch:** `freeside-install`'s Identity screen currently offers only `Desktop` (default) and `Server`, omitting `core` and `dev`. Because `desktop` does not exist in `system/profiles.toml`, leaving the default `Desktop` selected writes `profile = "desktop"` into `/etc/freeside/packages.toml`, which fails on `straylight sync` until edited to `core`, `server`, or `dev`.
* **TPM2 Checkbox Defaults to Enabled:** The TUI enables TPM2 enrollment by default; on machines without a TPM2 chip — or until `systemd` is built with `-Dtpm2=enabled` — installation step 5 will fail unless TPM2 enrollment is unchecked.
* **No Automated Disk Partitioning:** `freeside-install` expects pre-created GPT partitions and only formats/sets the DPS type UUID on user-selected partitions. The TUI `[C]` shortcut invokes bare `run0 cfdisk` without a target device path (defaulting to `/dev/sda` and failing on NVMe `/dev/nvme0n1` or virtio `/dev/vda`).
* **Limited Block Device Name Support:** Root partition DPS tagging rejects eMMC/SD (`/dev/mmcblk*`), loop (`/dev/loop*`), Xen (`/dev/xvd*`), and `/dev/disk/by-id/*` device paths.
* **`@home` Is Effectively Mandatory:** Although the model references `dedicated_home_partition`, it is not wired in the TUI or bootstrapper, and `packages/freeside-units/home.mount` unconditionally mounts `@home` on `local-fs.target`.
* **Hardcoded User Shell & Live Console:** The installer hardcodes `/bin/fish` for the created admin user. The Live ISO configures autologin on serial `ttyS0` only; bare-metal VGA (`tty1`) requires logging in manually as `case` (empty password).

---

## 4. OS Core, Security Posture & Networking

* **Privilege Escalation & Auth Defaults (Alpha Posture):**
  * `sudo` and `doas` are not shipped; privilege elevation uses `run0` + Polkit exclusively.
  * Users in the `wheel` group currently receive **passwordless** Polkit escalation for `run0` / unit management (`10-run0.rules`) and `straylight` mutations (`10-straylight.rules`); the Live ISO grants passwordless `wheel` access for all Polkit actions.
  * `base-files` ships a blank `root` password and `pambase` enables `nullok` for early bring-up.
  * Unprivileged users cannot change their own passwords with `passwd` directly because SUID bits are stripped on `shadow` and `util-linux` (`--disable-makeinstall-setuid`); password changes currently require `run0`.
* **No glibc NSS Modules:** Freeside's `musl` host cannot load glibc NSS modules, and `systemd` is built with `-Dnss-myhostname=false`, `-Dnss-mymachines=disabled`, `-Dnss-resolve=disabled`, `-Dnss-systemd=false`, `-Dhomed=disabled`, `-Dsysupdate=disabled`, `-Doomd=false`, and `-Ddefault-dnssec=no`.
* **Wi-Fi & Firewall Gaps:**
  * `iwd.service` is not enabled by default, and `freeside-units` ships `89-ethernet.network` (`Type=ether`) without a default `Type=wlan` `.network` file or `/etc/iwd/main.conf` (`EnableNetworkConfiguration=true`). Carrying over Wi-Fi credentials alone requires manual `iwd`/`networkd` setup to obtain DHCP.
  * `NetworkManager` is deferred to the post-launch `desktop` profile.
  * While the kernel builds `nftables` modules, no firewall userspace (`nftables`, `ufw`) is packaged yet.
  * `openssh` is included in `system`, with `sshd.service` disabled by default.
* **Shared `@var` & Whole-Tree Atomicity Trade-offs:**
  * Individual packages cannot be held back or mixed across different repository trees; pinning and rollbacks operate strictly at the whole-tree / generation level.
  * `@var` is shared across generations, so on-disk database/state schema migrations in `/var` are not automatically downgraded when rolling back `@rootfs_*`.

---

## 5. Package Management (`straylight`) & Public Distribution

* **Public Hosting & Zero-Bootstrap Onboarding In Progress:**
  * The shipped default `/etc/freeside/repos.toml` points to a placeholder URL (`https://repo.freeside.os`), and `/usr/lib/freeside/keys/default/` currently ships without a release `.pub` key.
  * Publishing the signed static repository + `freeside-live.iso` to public storage and adding zero-bootstrap sandbox creation (`straylight pkg create-sandbox` / [FLIP-0005](../flips/FLIP-0005-tree-pinned-sandbox-distribution.md)) are active launch milestones.
* **Single-Repository Sync Only:** Multi-repository runtime sync (`<repo>/<pkg>`) and local compilation of source-only repositories are explicitly deferred (`straylightd` currently syncs only `[repos.default]`).
* **Cloud Registry Control Plane Deferred ([FLIP-0004](../flips/FLIP-0004-gcp-registry-hosting.md)):**
  * `straylight-registry` currently implements `LocalDirStorage` and `LocalGitPrVerifier` only; `GcsStorage`, `GitHubApiPrVerifier`, `--role public|admin|all`, `GET /healthz`, OpenTofu IaC, and GitHub Actions promotion/cleanup workflows are not yet implemented.
  * Overlay tree publishing still reads `packages/` manifests and `system/profiles.toml` from local filesystem paths.
  * `POST /gc` retains trees by count (`keep_main_trees = 20`) plus a 24-hour grace period; time-based 30-day retention is not implemented.
* **Post-Launch `straylight` Features:** `casync` chunking (`.caidx`), `straylight versions <pkg>`, `straylight diff` / `straylight reset` for `/etc` OverlayFS, dynamic key rotation (`keys.toml`), rollback/freeze protection (`sequence`/`expires_at`), and the Btrfs CoW `@builder_cache_<tree_hash>` builder cache are not implemented.
* **Known Implementation Gaps & Bugs in `straylight`:**
  * **`ImportLocalPackage` has no CLI surface:** Implemented in `straylightd` and `VarlinkClient` (capped at 512 MiB), but not yet exposed as a `straylight` CLI subcommand.
  * **Polkit policy typo:** `straylight/polkit/org.freeside.straylight.policy` sets `<allow_active>auth_admin_active</allow_active>` (instead of `auth_admin`) on `org.freeside.straylight.prune` (affects non-`wheel` callers falling back to the `.policy` file).
  * **Upload & promotion verification gaps:** `straylight pkg upload` does not yet verify `head.toml.sig` when `--base-tree` is omitted or verify `meta/build.toml`'s `src_commit` against `HEAD`; `LocalGitPrVerifier` does not check that every modified package in a PR diff is attested or verify git commit SSH signatures.
  * **`straylight-recover.service` target:** Enabled under `multi-user.target.wants/` rather than `sysinit.target.wants/`, so rescue-target boots will not trigger WAL recovery automatically.

---

## 6. Developer & AI Tooling (`rig`, `fstools`, `wintermute`, `simstim`)

### `rig`
* **`rig shell` requires a pre-extracted sandbox:** `rig shell` expects `build/sandbox/` to already exist (it is cleaned up after `rig build sandbox`) and deletes it on exit; it does not auto-extract `sandbox-root.tgz` or assemble from `packages` mode.
* **`rig utils disk inspect` non-interactive auth:** Invokes `run0 -n`, failing on LUKS/Btrfs inspection if passwordless `run0` is unavailable even on an interactive TTY.
* **Manual Stage 0 bootstrap:** The optional `bootstrap/` repo has no automated `rig` build target (and the legacy root `justfile` has been removed).

### `fstools` & Packaging Pipeline
* **Sequential builds & no distfiles cache:** Multi-package builds run sequentially inside one container and re-download remote URL sources on every rebuild.
* **No build-revision (`pkgrel`) suffix:** Compiled tarballs are hardcoded to `<pkg>-<version>-1.tar.gz`.
* **Build sandbox constraints:** Requires root (`run0` + `systemd-nspawn`) with network access enabled (sources are fetched inside the container); multi-package group builds share a mutable container `/` (which can mask undeclared build deps); `musl` cannot be hot-installed mid-build and requires a sandbox rebuild.
* **Source & manifest edge cases:** `git` sources use `git clone --depth=1` before `git checkout <ref>` (failing for non-HEAD commits/tags); local `file` sources are not checksum-verified at build time; `fstools pkg verify` does not reject unknown manifest keys; `fstools pkg convert` omits `[package].group` and `makedepends`.
* **Hardcoded initrd & Live ISO parameters:** Initrd package lists, exclusions, and `@var` mount units are hardcoded in `fstools/src/fstools/initrd.py` (with no kernel modules bundled and non-deterministic walk/gzip mtime); `fstools image build` hardcodes a 70 MiB FAT16 EFI partition, `EXTRA_PACKAGES = ["fish"]`, and requires the host-built `build/freeside-install` PEX.

### `wintermute`
* **Strict Python `>=3.15` runtime:** Managed via `mise`/`uv` rather than typical host distro Python versions.
* **In-process web/scheduler execution:** `SessionScheduler` and background Package/PR Watch loops run inside `wintermute ui`; restarting the server interrupts active turns (marking them `PAUSED` on restart), and CLI commands do not run background polling.
* **Process-local build locks:** `[concurrency.build_locks]` use in-memory `asyncio.Semaphore`s and are not shared between concurrent CLI and Web UI processes.
* **Memory retrieval & consolidation:** Semantic search performs an `O(N)` pure-Python cosine scan over SQLite rows (no ANN index) and falls back to token-hash vectors when offline; consolidation concatenates deduplicated snippets rather than running LLM synthesis.
* **Execution & merge caveats:** OS command sandboxing fails open with a warning if unavailable; LiteRT profiles cannot spawn subagents; session landing supports `--ff-only`/`--no-ff` with no merge conflict resolution; `rig`, `website`, `.github`, and `bootstrap` are excluded from lazy worktree materialization.

### `simstim`
* **Unimplemented specification:** [Simstim Architecture](../specifications/simstim_architecture.md) is a post-launch design document only; no `simstim` / `simstimd` implementation exists yet (`simstim/` is empty).
