---
layout: default
title: System Architecture
parent: Specifications
nav_order: 1
description: High-level system design, filesystem layout, and boot flow for Freeside OS.
---

# Freeside OS: System Architecture Specification

## 1. Executive Summary & Philosophy

**Freeside** is a next-generation, independent Linux distribution engineered for resilience, absolute predictability, and zero-maintenance overhead. Named after the high-orbit luxury habitat in *Neuromancer*, Freeside operates on a strict ideological separation between global system states and local workspace customizations.

### Core Tenets

*   **Declarative & Stateless Core:** The base operating system operates as an immutable, read-only system image. Any machine state is fully reconstructed from a single declarative target configuration.
*   **Modern Systemd Stack:** We explicitly bypass legacy boot processes, custom service scripts, and dynamic init tools. Freeside treats systemd not just as an init system, but as a complete OS management framework.
*   **Content-Addressable Deployment:** Filesystem payloads are transported and indexed via byte-level, content-addressable chunking rather than traditional file-by-file archives.
*   **Zero Compilation Leakage:** System binaries are never built on the active production system. Compilation is strictly handled within isolated, transient sandbox containers that match the host's runtime library definitions precisely.

---

## 2. Core Technology Stack

Freeside is built from scratch utilizing modern, memory-safe, and highly optimized components:

| Component | Technology | Rationale |
| :--- | :--- | :--- |
| **C Standard Library** | `musl-libc` | Clean, lightweight, strict compliance, avoids bloat |
| **System Utilities** | `uutils` | Modern, Rust-based, memory-safe replacements |
| **Service & Init** | `systemd` | Unified network, time, login, and process execution |
| **Bootloader** | `systemd-boot` + UKI | Pre-compiled, signed images loaded by UEFI |
| **Filesystem** | Btrfs | Subvolumes, CoW snapshots, integrity checks |
| **Synchronization** | `casync` | Chunk-based transport minimizing overhead |
| **Package CLI** | `straylight` | Privileged/unprivileged hybrid engine in Rust |

---

## 3. Filesystem & Disk Layout

Freeside enforces a strict **UsrMerge** directory layout. The dynamic linker, system libraries, configuration templates, and basic system utilities are located exclusively under the `/usr` prefix.

### Core Directory Hierarchy

```text
/
├── bin -> usr/bin
├── sbin -> usr/bin
├── lib -> usr/lib
├── lib64 -> usr/lib
├── boot/
│   └── EFI/
│       ├── BOOT/
│       └── Linux/                 <-- Location of active UKIs
├── etc/                           <-- OverlayFS mutable layer
├── var/                           <-- Mutable persistent storage
└── usr/                           <-- Mounted read-only (Btrfs Subvol)
    ├── bin/
    ├── lib/
    ├── share/
    └── lib/freeside/              <-- System profiles
```

### Storage Layer Architecture

To maintain absolute resilience and simple system recovery, the disk layer separates mutable and immutable data using a combination of **Btrfs Subvolumes** and **OverlayFS**:

```text
                  ┌───────────────────────────────┐
                  │          / (Root)             │
                  └──────────────┬────────────────┘
                                 │
                 ┌───────────────┴───────────────┐
                 │                               │
  ┌──────────────▼──────────────┐ ┌──────────────▼──────────────┐
  │         /etc (Overlay)      │ │     /usr (Btrfs Subvol)     │
  ├─────────────────────────────┤ ├─────────────────────────────┤
  │ Upper (Mutable): /var/etc   │ │ Read-Only File Store        │
  │ Lower (Immutable): usr/etc  │ │ Managed by casync           │
  └─────────────────────────────┘ └─────────────────────────────┘
```

*   **The /usr Subvolume:** This volume is mounted as completely read-only (`ro`) during normal operations. It contains the entire immutable operating system core.
*   **The /etc Overlay:** To allow runtime modifications while preserving the ability to reset to defaults, `/etc` is mounted via OverlayFS:
    *   **Lower Layer (lowerdir):** `/usr/share/freeside/etc/` (stock defaults).
    *   **Upper Layer (upperdir):** `/var/lib/freeside/mutable-etc/` (user-modified files).
    *   **Work Directory (workdir):** `/var/lib/freeside/etc-work/` (required for atomic transactions).
    *   **Mount Options:** `redirect_dir=on,index=off,xino=on` (`index=off` is required so `lowerdir` can rotate across Btrfs rootfs generation snapshots without triggering OverlayFS `ESTALE` origin verification errors)
    *   **Result:** Deleting the upper layer instantly restores the system to factory defaults.

---

## 4. Multi-Repository Workspace Architecture

To improve build modularity, decouple release cycles, and organize dependencies, Freeside's codebase is divided into separate sub-repositories under the `freeside-os` organization, with a local workspace coordinating development:

```text
freeside/ (Local Workspace)
├── bootstrap/                   # git@github.com:freeside-os/bootstrap.git
│                                # Stage 0/1 compilation engine, Docker build envs, sandbox packaging
├── docs/                        # git@github.com:freeside-os/docs.git
│                                # System specifications, packaging guides, reference schemas, and FLIPs
├── fstools/                     # git@github.com:freeside-os/fstools.git
│                                # Python builder/developer CLI (pkg, initrd, image, sandbox) packaged via PEX
├── installer/                   # git@github.com:freeside-os/installer.git
│                                # Interactive Textual TUI system installer (freeside-install)
├── packages/                    # git@github.com:freeside-os/packages.git
│                                # User-space and system declarative package manifests and recipes
├── straylight/                  # git@github.com:freeside-os/straylight.git
│                                # Rust CLI client, compilation daemon (straylightd), and state sync orchestrator
└── wintermute/                  # git@github.com:freeside-os/wintermute.git
                                 # Autonomous agentic development and packaging harness
```

---

## 5. Unified Kernel Image (UKI) & UEFI Boot Protocol

Freeside has eliminated local initramfs generation, kernel hooks, and complex boot generation tools. The system utilizes a pre-compiled, cryptographically signed **Unified Kernel Image (UKI)** model loaded natively by the UEFI firmware.

```mermaid
graph TD
    subgraph UKI ["Unified Kernel Image (.efi)"]
        stub["systemd-stub.efi"]
        kernel["vmlinuz (Hardened)"]
        initrd["Generic Initramfs"]
        cmdline["Hardcoded CMDLINE"]
    end
    esp["EFI System Partition"]
    target["/boot/EFI/Linux/freeside-linux-atomic.efi"]

    UKI --> esp
    esp --> target
```

### Anatomy of a Freeside UKI

The UKI is a single, self-contained UEFI PE executable containing the following sections stitched together using `ukify`:
*   **`.stub`:** The `systemd-stub` UEFI bootloader helper.
*   **`.kernel`:** Hardened Linux kernel image.
*   **`.initrd`:** Generic initramfs with `systemd` and `udevd`.
*   **`.cmdline`:** Hardcoded boot parameters.

### Security & Signing
For deployments utilizing UEFI Secure Boot:
1.  The UKI is compiled on secure build infrastructures.
2.  It is cryptographically signed using private distribution keys via `sbctl` or standard Hardware Security Modules (HSMs).
3.  The matching public certificate is enrolled in the local machine's firmware database (`db`). Secure boot verifies the image integrity before executing the kernel.

### The ESP Deployment Vector ([FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md))
During a system update, `straylightd` updates the boot target without re-signing UKI PE binaries on the target machine:
1.  It extracts the pre-signed `uki-<kver>.efi` artifact from the `linux-uki` package and stages it atomically (`temp` + `fsync` + `rename`) into `/boot/EFI/freeside/uki-<kver>.efi`.
2.  It writes a per-generation Type #1 Boot Loader Specification drop-in at `/boot/loader/entries/freeside-<gen>-<short_sha>.conf` pointing `efi /EFI/freeside/uki-<kver>.efi` with `options rootflags=subvol=@rootfs_<gen>_<short_sha>` (selecting the immutable Btrfs generation under Phase 1; Phase 2 embeds per-tree cmdline addons).
3.  It atomically updates `default freeside-<gen>-<short_sha>.conf` in `/boot/loader/loader.conf`, keeping prior generation entries intact in the `systemd-boot` menu for rollback.

---

## 6. System Installation & Provisioning

The **freeside-installer** (`freeside-install`) is a declarative, interactive TUI written in Python using the `textual` framework and packaged as a standalone PEX zipapp (`build/freeside-install`).

```mermaid
graph TD
    boot["Freeside Live ISO Boot"]
    partition["Partition & format targets<br/>(EFI System Partition + DPS Root Type UUID + LUKS2 Btrfs)"]
    subvol["Build Btrfs Subvolume Tree<br/>• Create @rootfs_gen0, @var, (optional @home)<br/>• Set @rootfs_gen0 as default Btrfs subvolume"]
    seed["Hydrate Target Rootfs<br/>(Extract compiled base & system package tarballs)"]
    kernel["Deploy Unified Kernel Image (UKI)<br/>(Stage /boot/EFI/freeside/uki-kver.efi + loader/entries/freeside-gen0.conf)"]
    tpm["Enroll cryptographically bound keys<br/>(Binds LUKS2 keys to physical Hardware TPM2)"]
    state["Configure System Identity & State<br/>(Hostname, locale, root/user accounts, OverlayFS /etc)"]

    boot --> partition
    partition --> subvol
    subvol --> seed
    seed --> kernel
    kernel --> tpm
    tpm --> state
```

### Provisions and Security Configuration

1.  **Target Disk Formatting & DPS Type UUIDs ([FLIP-0001](../flips/FLIP-0001-discoverable-partitions-spec.md)):** Sets up a clean GPT partition layout:
    *   **Partition 1:** FAT32 (EFI System Partition, ESP), mounted to `/boot`.
    *   **Partition 2:** Assigned the systemd Discoverable Partitions Specification (DPS) Linux root (x86-64) type UUID (`4f68bce3-e8cd-4db1-96e7-fbcaf984b709`) and formatted with LUKS2 (`argon2id`) containing the Btrfs pool.
2.  **Subvolume Layout Creation:** Configures the Btrfs pool layout (`compress=zstd:3`):
    *   `@rootfs_gen0` (initial immutable system generation, set as the default Btrfs subvolume via `btrfs subvolume set-default`)
    *   `@var` (persistent local storage, mounted read-write)
    *   `@home` (optional dedicated user home subvolume)
3.  **System Hydration Phase:** Extracts the local package archives (`base` and `system` groups) and initializes UsrMerge symlinks and `/var/lib/freeside/mutable-etc` OverlayFS directories.
4.  **Bootstrapping the UKI ([FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md)):** Installs `systemd-boot` via `bootctl`, copies the pre-built Unified Kernel Image (`uki-<kver>.efi`) to `/boot/EFI/freeside/uki-<kver>.efi` and `/boot/EFI/BOOT/BOOTX64.EFI` (UEFI default fallback path), and writes `/boot/loader/entries/freeside-gen0.conf` plus `/boot/loader/loader.conf`.
5.  **TPM2 & Encryption Binding:** Optionally binds the LUKS2 decryption key directly to the machine's Hardware TPM2 chip utilizing `systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7`.

---

## 7. Transactional Update & Rollback Flow

Freeside treats the entire distribution tree (`<tree_hash>`) as a single atomic version unit. By default, systems track `latest_tree` from `channel.toml`; rolling back a package or system update means either selecting an earlier `freeside-<gen>-<short_sha>.conf` entry in `systemd-boot` or pinning `tree = "<tree_hash>"` in `/etc/freeside/packages.toml`.

### Operator Flow: System Synchronization (`straylight sync`)

`straylight sync` connects over Varlink (`/run/straylightd.sock`) to `straylightd` (authorized via Polkit or `uid == 0` fast-path), performs 3-way Merkle reconciliation across desired state (`/etc/freeside/packages.toml`), installed state (`/usr/lib/freeside/tree.toml`), and the upstream repo (`channel.toml` → `trees/<tree_hash>.toml`), and executes an atomic Btrfs generation swap:

```mermaid
flowchart TD
    start["Operator triggers 'straylight sync'"] --> lock["Acquire flock &amp; recover any stale staging state"]
    lock --> read["3-way diff: packages.toml + /usr/lib/freeside/tree.toml + channel.toml / trees/hash.toml"]
    read --> changed{"Delta non-empty?"}
    changed -->|No| noop["Exit 0 (already up to date)"]
    changed -->|Yes| dl["Download &amp; SHA256-verify tarballs into /var/cache/straylight/packages"]
    dl --> pool["Mount Btrfs subvolid=5 at /run/straylight/pool (RAII Drop guard)"]
    pool --> snap["Snapshot @rootfs_current &rarr; @rootfs.next (CoW) &amp; set ro = false"]
    snap --> apply["Remove dropped pkgs via db/*.files; extract updates, run declarative triggers &amp; write tree.toml"]
    apply --> seal["Seal @rootfs.next ro = true, rename &rarr; @rootfs_gen_hash, btrfs filesystem sync"]
    seal --> uki["Stage /boot/EFI/freeside/uki-kver.efi &amp; /boot/loader/entries/freeside-gen-hash.conf"]
    uki --> boot["Update loader.conf default, set default Btrfs subvolume &amp; clear sync-state.toml"]
```

* **Failure & Power-Loss Atomicity:** Any error during download, extraction, or declarative trigger execution triggers the RAII `BtrfsPoolGuard` to delete `@rootfs.next` and unmount `/run/straylight/pool`, leaving the active generation and default subvolume untouched. On boot after an unexpected power loss, `straylight-recover.service` (`ConditionPathExists=/var/lib/freeside/sync-state.toml`) runs `/usr/libexec/straylightd --recover-oneshot` to clean up any partial `@rootfs.next`, `*.straylight_tmp`, or orphaned loader/UKI artifacts.
