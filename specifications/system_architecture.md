---
layout: default
title: System Architecture
parent: Specifications
nav_order: 1
description: High-level system design, filesystem layout, and boot flow for Freeside OS.
---

# Freeside OS: System Architecture Specification

## 1. Executive Summary & Philosophy

**Freeside** is an independent, LFS-based Linux distribution engineered for resilience, atomic updates, and reproducible builds. Named after the high-orbit habitat in *Neuromancer*, Freeside separates the immutable operating system tree from persistent host state and local configuration overrides.

### Core Tenets

*   **Immutable & Atomic Core:** The running root filesystem (`@rootfs_*`) is a read-only Btrfs subvolume. Updates never mutate the live root in-place; `straylightd` constructs the next generation in a sibling subvolume and switches the boot target atomically with instant rollback.
*   **Declarative Package State:** Installed software is declared in `/etc/freeside/packages.toml` and reconciled via a 3-way Merkle tree diff against upstream branch snapshots (`branches/<branch>/head.toml` → `trees/<tree_hash>.toml`). Meanwhile, `/etc` overlays local host deltas over vendor defaults, and `@var` persists mutable host state.
*   **Modern Systemd Stack:** Freeside treats `systemd` as its unified OS framework—handling init, boot (`systemd-boot` + UKI), Discoverable Partitions (DPS), network/time services, and post-install identity (`systemd-firstboot`).
*   **Hermetic Sandboxed Builds:** Distribution binaries are never compiled on the active host. All package builds execute inside isolated, transient `systemd-nspawn` containers built against Freeside's `musl-libc` toolchain.

---

## 2. Core Technology Stack

Freeside is built from scratch using modern, minimal components:

| Component | Technology | Rationale |
| :--- | :--- | :--- |
| **C Standard Library** | `musl-libc` | Clean, lightweight, strict POSIX compliance, avoids glibc bloat |
| **System Utilities** | `uutils` | Modern, Rust-based, memory-safe coreutils replacements |
| **Service & Init** | `systemd` | Unified init, networking, time, login, and first-boot provisioning |
| **Bootloader** | `systemd-boot` + UKI | Pre-assembled UKIs with per-generation Type #1 entries (upstream UEFI Secure Boot signing planned in [FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md)) |
| **Filesystem** | Btrfs | Subvolumes, CoW snapshots, compression (`zstd:3`), atomic generation swaps |
| **Synchronization** | Merkle Tree + SHA256 Tarballs | `straylight`/`straylightd` 3-way Merkle diff fetches only changed package tarballs |
| **Package CLI** | `straylight` | Privileged/unprivileged hybrid engine (`straylight` CLI + `straylightd` Varlink daemon) in Rust |

---

## 3. Filesystem & Disk Layout

Freeside enforces a strict **UsrMerge** directory layout. The dynamic linker, system libraries, vendor configuration defaults, and system utilities are located under `/usr`.

### Core Directory Hierarchy

```text
/                                  <-- Read-only Btrfs subvolume (@rootfs_<gen>_<hash>)
├── bin -> usr/bin
├── sbin -> usr/bin
├── lib -> usr/lib
├── lib64 -> usr/lib
├── boot/                          <-- FAT32 EFI System Partition (ESP)
│   ├── EFI/
│   │   ├── BOOT/BOOTX64.EFI       <-- systemd-boot UEFI fallback binary
│   │   ├── systemd/               <-- systemd-bootx64.efi
│   │   └── freeside/              <-- Deduplicated UKIs (uki-<kver>.efi)
│   └── loader/
│       ├── loader.conf
│       └── entries/               <-- Per-generation Type #1 .conf entries
├── etc/                           <-- OverlayFS (lower: /usr/share/freeside/etc, upper: /var/lib/freeside/mutable-etc)
├── var/                           <-- Read-write Btrfs subvolume (@var)
├── home/                          <-- Read-write Btrfs subvolume (@home, mounted via home.mount)
└── usr/                           <-- Part of read-only @rootfs_* subvolume
    ├── bin/
    ├── lib/
    │   ├── kernel/                <-- Staging uki-<kver>.efi and base cmdline
    │   └── freeside/              <-- Installed state ledger (state.toml) & db/*.files
    └── share/freeside/etc/        <-- Immutable vendor /etc defaults
```

### Storage Layer Architecture

To separate immutable OS files from persistent host state and local configuration overrides, the disk layer combines **Btrfs Subvolumes** (inside a LUKS2-encrypted pool labeled `freeside_system`) and **OverlayFS**:

```text
                  ┌──────────────────────────────────────┐
                  │         LUKS2 Btrfs Pool             │
                  │       (label: freeside_system)       │
                  └──────┬───────────────┬───────────────┘
                         │               │
         ┌───────────────▼──┐         ┌──▼───────────────┐
         │ @rootfs_* (RO)   │         │ @var (RW)        │
         │ Mounted at /     │         │ Mounted at /var  │
         └───────┬──────────┘         └──┬───────────────┘
                 │                       │
                 │ lowerdir              │ upperdir & workdir
                 │ (/usr/share/          │ (/var/lib/freeside/
                 │  freeside/etc)        │  mutable-etc & etc-work)
                 └───────────┬───────────┘
                             ▼
                    ┌─────────────────┐
                    │  /etc (Overlay) │
                    └─────────────────┘
```

*   **The `@rootfs_*` Subvolumes (`/`):** Each installed generation (`@rootfs_gen0`, `@rootfs_<N>_<short_sha>`) is a complete rootfs subvolume sealed read-only (`ro = true`).
*   **Early Initrd Mounting:** Before `switch-root`, `freeside-initrd-etc-overlay.service` in the initramfs mounts `@var` at `/sysroot/var`, ensures the backing directories exist via `systemd-tmpfiles`, and mounts `/sysroot/etc` as an OverlayFS.
*   **The `/etc` Overlay:** Combines immutable vendor defaults with mutable local overrides:
    *   **Lower Layer (`lowerdir`):** `/usr/share/freeside/etc/` (vendor defaults from the active `@rootfs_*` generation).
    *   **Upper Layer (`upperdir`):** `/var/lib/freeside/mutable-etc/` (host-modified configuration files).
    *   **Work Directory (`workdir`):** `/var/lib/freeside/etc-work/` (required for atomic OverlayFS operations).
    *   **Mount Options:** `redirect_dir=on,index=off,xino=on` (`index=off` allows `lowerdir` to rotate across Btrfs rootfs generation snapshots without triggering OverlayFS `ESTALE` origin verification errors).

### Persistent `@var` Subvolume

Because `/var` is backed by its own `@var` subvolume rather than living inside `@rootfs_*`, its lifecycle is distinct from OS generations:

*   **Where It Lives:** A dedicated read-write Btrfs subvolume (`@var`) inside the LUKS2 `freeside_system` pool, mounted with `compress=zstd:3` at `/var`.
*   **What Data Lives There:**
    *   `/var/lib/freeside/mutable-etc/` and `/var/lib/freeside/etc-work/` (the `/etc` OverlayFS upperdir and workdir, including `/etc/freeside/packages.toml`, `/etc/passwd`, `/etc/shadow`, and `systemd-firstboot` outputs such as `/etc/machine-id` and `/etc/hostname`).
    *   `/var/lib/freeside/sync-state.toml` (Straylight WAL crash-recovery journal), `/var/lib/freeside/repo-state.toml`, `/var/lib/freeside/pinned-generations.toml`, `/var/lib/freeside/generation-names.toml`, and `/var/lib/freeside/installation-plan.toml`.
    *   `/var/cache/straylight/packages/` (downloaded SHA256-verified package tarballs).
    *   `/var/lib/iwd/` (Wi-Fi credentials), `/var/log/`, and runtime application/service state.
*   **Effect on Generations & Rollbacks:** `@var` is **shared across all generations**—it is *not* snapshotted or rolled back when switching `@rootfs_*` entries. Local `/etc` overrides and service data persist cleanly across OS upgrades and rollbacks. As a trade-off, if an upgraded service migrates its on-disk data schema in `/var`, rolling back `@rootfs_*` will not automatically downgrade that `/var` data.
*   **Effect of Wiping `@var`:** Booting with an empty `@var` performs a **factory reset** of host state: `freeside-initrd-etc-overlay.service` recreates `/var/lib/freeside/{mutable-etc,etc-work}`, `/etc` reverts to stock `/usr/share/freeside/etc/`, and `systemd-firstboot` re-triggers on boot. Note that local user accounts in `/etc/passwd`/`/etc/shadow` and `/etc/freeside/packages.toml` live in `mutable-etc` and are lost on a wipe, while `/home` (on `@home`) remains untouched.

---

## 4. Unified Kernel Image (UKI) & UEFI Boot Protocol

Freeside eliminates local initramfs generation and kernel install hooks. The `linux-uki` package ships a pre-assembled **Unified Kernel Image (UKI)** staged on the ESP and booted by `systemd-boot` using per-generation Type #1 Boot Loader Specification entries.

```mermaid
graph TD
    subgraph UKI ["Unified Kernel Image (uki-kver.efi)"]
        stub["linuxx64.efi.stub"]
        linux[".linux (Mainline vmlinuz)"]
        initrd[".initrd (Generic Initramfs)"]
        osrel[".osrel (/etc/os-release)"]
        cmdline[".cmdline (Fallback cmdline)"]
    end
    esp["ESP: /boot/EFI/freeside/uki-kver.efi"]
    entry["/boot/loader/entries/freeside-gen-hash.conf<br/>(efi + options rootflags=subvol=...)"]

    UKI --> esp
    esp --> entry
```

### Anatomy of a Freeside UKI

The UKI is a single UEFI PE executable assembled at build time with `ukify` from:
*   **Base Stub:** `systemd-boot`'s `linuxx64.efi.stub`.
*   **`.linux`:** Mainline Linux kernel (`vmlinuz`, built with Clang/LLD and `freeside_defconfig`).
*   **`.initrd`:** Generic initramfs containing `systemd`, `udevd`, and `freeside-initrd-etc-overlay.service`.
*   **`.osrel`:** Distribution `/etc/os-release` metadata.
*   **`.cmdline`:** Fallback kernel parameters from `/usr/lib/kernel/cmdline`.

### Kernel Command Line & Active Phase 1 Boot ([FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md))

The active kernel command line is **not** hardcoded into the UKI for boot selection. While UEFI Secure Boot is disabled (FLIP-0002 Phase 1), `systemd-stub` **replaces** the UKI's embedded `.cmdline` whenever a Type #1 loader entry specifies `options`:

1.  `straylightd` (during `straylight sync`) or `freeside-install` inspects `/usr/lib/kernel/uki-<kver>.efi` inside the target rootfs and atomically stages it (`temp` + `fsync` + `rename`) into `/boot/EFI/freeside/uki-<kver>.efi`, deduplicated by kernel version.
2.  It reads base kernel parameters from `/usr/lib/kernel/cmdline` (`root=gpt-auto rw console=tty0 ...`), appends `rootflags=subvol=@rootfs_<gen>_<short_sha>`, and writes `/boot/loader/entries/freeside-<gen>-<short_sha>.conf`.
3.  `/boot/loader/loader.conf` is initialized once by the installer with `default freeside-*`. `straylightd` does not rewrite `loader.conf` on updates; `systemd-boot` automatically selects the newest generation using `sort-key freeside` and `version <N>`, keeping prior entries selectable for rollback.

### Planned UEFI Secure Boot (FLIP-0002 Phase 2)

Enforced UEFI Secure Boot is a deferred Phase 2 target in [FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md):
1.  **Direct `systemd-boot` with Freeside `PK`/`KEK`/`db` keys** (no `shim` layer; preserve Microsoft `db` keys for Windows dual-boot), with `systemd-bootx64.efi`, `uki-<kver>.efi`, and upstream addons signed exclusively upstream (zero local signing keys by default) and SBAT revocation metadata.
2.  **Deduplicated generation rollback:** Unsigned `.conf` `options` lines are ignored under Secure Boot. An initramfs generator (`freeside-subvol-generator`) reads `systemd-boot`'s `LoaderEntrySelected` EFI variable, allow-lists the generation name, and mounts the corresponding sealed `@rootfs_*` subvolume, paired with `+3` boot counting (`systemd-bless-boot.service`).
3.  **Custom kernel command lines (Option B, no multi-profile UKIs):** Non-early config moves to `/usr/lib/{sysctl.d,modprobe.d,modules-load.d}/50-*.conf` + `/etc/` overrides; `packages/linux-uki/cmdline` trims to prod-safe defaults; common boot flags ship as an upstream-signed global addon catalog at `/boot/loader/addons/*.addon.efi` (including `serial-console.addon.efi` for QEMU/CI); power users may opt in to a secondary user-enrolled key signing `/boot/loader/addons/local.addon.efi`.
4.  **Seamless UKI updates with TPM2:** A separate upstream PCR signing keypair signs PCR 11 (`enter-initrd`), replacing raw `--tpm2-pcrs=0+7` with `--tpm2-pcrs=7 --tpm2-public-key=<freeside-pcr-pub.pem> --tpm2-public-key-pcrs=11` alongside `systemd-pcrphase` and a recovery passphrase slot.

---

## 5. System Installation & Provisioning

The **freeside-installer** (`freeside-install`) is a declarative TUI written in Python (`textual`) and packaged as a standalone PEX zipapp (`build/freeside-install`). It performs **Stage 1 offline provisioning** from the Live ISO, while machine identity is completed on first boot via `systemd-firstboot`.

```mermaid
graph TD
    boot["Freeside Live ISO Boot"]
    partition["1. Select & Format Targets<br/>(Existing ESP + DPS Root Type UUID + LUKS2 Btrfs)"]
    subvol["2. Create Btrfs Subvolumes<br/>(@rootfs_gen0, @var, @home; set default)"]
    seed["3. Hydrate Target Rootfs<br/>(Extract base & system archives, UsrMerge symlinks)"]
    prov["4. Offline Provisioning<br/>(Mount /etc overlay, sysusers, admin user, state.toml, network carryover)"]
    uki["5. Bootloader Setup<br/>(bootctl install, stage uki-kver.efi, freeside-gen0.conf)"]
    seal["6. Seal @rootfs_gen0 Read-Only"]
    firstboot["7. First Boot (Post-Install)<br/>(systemd-firstboot sets hostname, locale, keymap, timezone, machine-id)"]

    boot --> partition --> subvol --> seed --> prov --> uki --> seal --> firstboot
```

### Offline Provisioning & Security Configuration

1.  **Target Partition Formatting & DPS Type UUIDs ([FLIP-0001](../flips/FLIP-0001-discoverable-partitions-spec.md)):** Operates on pre-created GPT partitions selected by the user (the installer does not auto-partition disks):
    *   **EFI System Partition (ESP):** Optional FAT32 format, mounted to `/boot`.
    *   **Root Partition:** Assigned the systemd Discoverable Partitions Specification (DPS) Linux root (x86-64) type UUID (`4f68bce3-e8cd-4db1-96e7-fbcaf984b709`) via `sfdisk --part-type` and formatted with LUKS2 (`argon2id`) containing the `freeside_system` Btrfs pool.
2.  **Subvolume Layout Creation:** Formats Btrfs and creates `@rootfs_gen0`, `@var`, and `@home` (mounted with `compress=zstd:3`; `home.mount` unconditionally mounts `@home` at `/home`), marking `@rootfs_gen0` as the default subvolume via `btrfs subvolume set-default`.
3.  **System Hydration:** Extracts `base` and `system` package tarballs into `@rootfs_gen0` and establishes UsrMerge symlinks.
4.  **Offline Provisioning:** Mounts `/etc` OverlayFS (`mutable-etc` / `etc-work` on `@var`), runs `systemd-sysusers --root=...`, creates the initial admin user via `useradd --root`, stages `/var/lib/freeside/installation-plan.toml`, seeds `/etc/freeside/packages.toml` and `/usr/lib/freeside/state.toml`, and carries over any Live ISO Wi-Fi (`.psk`) or `systemd-networkd` (`.network`) configurations.
5.  **Bootloader & TPM2:** Installs `systemd-boot` via `bootctl install` (populating `/boot/EFI/systemd/` and `/boot/EFI/BOOT/BOOTX64.EFI`), copies `uki-<kver>.efi` to `/boot/EFI/freeside/uki-<kver>.efi`, and writes `/boot/loader/loader.conf` (`default freeside-*`) and `/boot/loader/entries/freeside-gen0.conf`. The installer also includes an optional TPM2 enrollment hook (`systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7`), though TPM2 unsealing is not currently functional because Freeside's `systemd` package is not yet compiled with `-Dtpm2=enabled` (see [Known Limitations](../reference/known_limitations.md) and [FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md) Phase 2 for planned PCR 7 + signed PCR 11 support).
6.  **Sealing & First Boot:** Flushes and seals `@rootfs_gen0` read-only (`ro = true`). On the target machine's first boot, `systemd-firstboot.service` interactively configures hostname, locale, keymap, timezone, and `/etc/machine-id`.

---

## 6. Transactional Update & Rollback Flow

Freeside treats the entire distribution tree (`<tree_hash>`) as a single atomic version unit. By default, systems track `tree_sha256` from `branches/<branch>/head.toml`; rolling back means booting an earlier `freeside-<gen>-<short_sha>.conf` entry in `systemd-boot`, running `straylight gen rollback`, or pinning `tree = "<tree_hash>"` in `/etc/freeside/packages.toml`.

> [!IMPORTANT]
> **Whole-Tree Atomicity Trade-off:** Because every generation resolves against a single immutable repository tree (`trees/<tree_hash>.toml`), users **cannot mix and match** individual library or application versions across different trees (for example, holding back a single shared library while upgrading the rest of the system). All pinning and rollbacks operate strictly at the whole-tree / generation level.

### Operator Flow: System Synchronization (`straylight sync`)

`straylight sync` connects over Varlink (`/run/straylightd.sock`) to `straylightd` (authorized via Polkit or `uid == 0`), performs a 3-way Merkle reconciliation across desired state (`/etc/freeside/packages.toml`), installed state (`/usr/lib/freeside/state.toml`), and the upstream repo (`branches/<branch>/head.toml` → `trees/<tree_hash>.toml`), and executes an atomic Btrfs generation swap:

```mermaid
flowchart TD
    start["Operator triggers 'straylight sync'"] --> lock["Acquire flock & recover any stale staging state"]
    lock --> read["3-way diff: packages.toml + /usr/lib/freeside/state.toml + head.toml / trees/hash.toml"]
    read --> changed{"Delta non-empty?"}
    changed -->|No| noop["Exit 0 (already up to date)"]
    changed -->|Yes| dl["Download & SHA256-verify tarballs into /var/cache/straylight/packages"]
    dl --> pool["Mount Btrfs subvolid=5 at /run/straylight/pool-pid-seq (RAII Drop guard)"]
    pool --> snap["Snapshot @rootfs_current → @rootfs.next (CoW) & set ro = false"]
    snap --> apply["Remove dropped pkgs via db/*.files; extract updates, run triggers & write state.toml"]
    apply --> uki["Stage deduplicated /boot/EFI/freeside/uki-kver.efi (if new) & mark WAL committing"]
    uki --> seal["Seal @rootfs.next ro = true, rename → @rootfs_gen_hash, btrfs filesystem sync & set-default"]
    seal --> commit["Write /boot/loader/entries/freeside-gen-hash.conf & clear sync-state.toml"]
```

*   **Failure & Power-Loss Atomicity:** Any error during download, extraction, or trigger execution triggers the RAII `BtrfsPoolGuard` to delete `@rootfs.next` and unmount `/run/straylight/pool-<pid>-<seq>`, leaving the active generation and default subvolume untouched. On boot after an unexpected power loss, `straylight-recover.service` (`ConditionPathExists=/var/lib/freeside/sync-state.toml`) runs `/usr/libexec/straylightd --recover-oneshot` to clean up partial `@rootfs.next`, `*.straylight_tmp`, or orphaned loader/UKI artifacts.
*   **Garbage Collection (`straylight gen prune`):** Deletes unpinned old `@rootfs_*` subvolumes alongside their `/boot/loader/entries/freeside-*.conf` files, removes any `/boot/EFI/freeside/uki-*.efi` binary no longer referenced by a retained boot entry, and (with `--cache`) cleans unreferenced cached tarballs and tree manifests.

---

*For contributor repository layout and local build workflows, see the [Local Development Guide](../guides/local_development.md) and [Rig Architecture Specification](rig.md).*
