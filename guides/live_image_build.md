---
layout: default
title: Building Live Images
parent: Developer Guides
nav_order: 3
description: Build the SquashFS live system image and boot it in QEMU.
---

# Freeside OS: Live Image Build & Boot Guide

This guide explains the live hybrid ISO architecture of **Freeside OS**, how to build the SquashFS live system image, and how to run it in a virtualized QEMU environment.

---

## 1. Architectural Overview

Freeside OS uses a stateless, read-only live architecture. The system boots from a hybrid ISO and mounts a compressed SquashFS root filesystem using OverlayFS for dynamic read-write access in memory.

### Boot Sequence

```mermaid
graph TD
    A["UEFI Firmware"] -->|Loads ESP| B["systemd-boot"]
    B -->|Loads Kernel & Dual Initramfs| C["Linux Kernel"]
    C -->|Launches| D["Initramfs systemd"]
    D -->|Executes Mount Units| E["run-initramfs-live.mount"]
    E -->|Mounts ISO by Label| F["Loop Mount rootfs.squashfs"]
    F -->|Mounts SquashFS RO| G["/sysroot"]
    G -->|Overlays tmpfs RW| H["OverlayFS /"]
    H -->|Switch Root| I["Stateless Active OS"]
```

1. **UEFI / systemd-boot**: The bootloader loads the Linux kernel (`vmlinuz`) and dual initramfs archives (`/initramfs-base.cpio.gz` + `/initramfs-live.cpio.gz`) from the ISO's 70 MiB FAT16 EFI System Partition (`efiboot.img`).
2. **Initramfs systemd**: systemd is initialized inside the initramfs with `systemd.volatile=overlay freeside.live` on the kernel command line (which skips the installed-system `@var`/`/etc` overlay unit and activates the live boot units).
3. **Mounting the ISO**: The custom mount unit `run-initramfs-live.mount` mounts `/dev/disk/by-label/FREESIDE_LIVE` (`iso9660`) to `/run/initramfs/live/`.
4. **Loop Mount SquashFS**: The custom mount unit `sysroot.mount` loop-mounts the compressed root filesystem `/run/initramfs/live/rootfs.squashfs` to the target system root `/sysroot/`.
5. **OverlayFS Staging**: `systemd.volatile=overlay` mounts a tmpfs overlay on top of the read-only SquashFS `/sysroot` to allow temporary runtime mutations (configurations, logs, etc.).
6. **Switch Root**: systemd pivots/switches root from the initramfs to the `/sysroot` overlay, handing control over to the stateless live environment (autologin as user `case` on `ttyS0`).

---

## 2. Prerequisites & Setup

### Host Build Dependencies

The ISO assembly runs on the host (not inside the Straylight sandbox) and requires the following tools:

| Tool | Arch Package | Purpose |
|---|---|---|
| `mkfs.vfat` | `dosfstools` | Creates the FAT16 filesystem for the EFI boot image |
| `mmd`, `mcopy` | `mtools` | Populates the FAT image without loopback mounts |
| `mksquashfs` | `squashfs-tools` | Compresses the root filesystem into SquashFS |
| `xorriso` | `libisoburn` | Compiles the final ISO 9660 image with UEFI boot |
| `dd` | `coreutils` | Allocates the raw EFI boot image (`efiboot.img`) |
| `systemd-hwdb` *(optional)* | `systemd` | Generates hardware database inside the live rootfs |

### Host Runtime Dependencies

| Tool | Arch Package | Purpose |
|---|---|---|
| `qemu-system-x86_64`, `qemu-img` | `qemu-full` | UEFI virtual machine & target disk (`build/disk.img`) provisioning |
| OVMF firmware | `edk2-ovmf` | UEFI firmware image (typically at `/usr/share/ovmf/x64/OVMF.4m.fd`) |

Install all dependencies on Arch Linux:
```bash
sudo pacman -S dosfstools mtools squashfs-tools libisoburn qemu-full edk2-ovmf
```

---

## 3. How to Build the Live Image

Building the live image requires compiling all packages in the `base`, `system`, `linux`, and `live-image` groups so that their compiled tarballs are cached, then assembling the final bootable ISO.

### Step 1: Ensure Sandbox Environment
Ensure your compiler sandbox is ready (`build/sandbox-root.tgz` in `tarball` mode, or `[sandbox] mode = "packages"` in `freeside.local.toml` — see the [Local Development Guide](local_development.md#a-building-the-bootstrapping-sandbox)).

### Step 2: Compile Package Groups
Compile the `base`, `system`, and `linux` package groups to populate the local tarball cache (`build/packages/`):
```bash
rig build --group base
rig build --group system
rig build --group linux
```

### Step 3: Build the Live ISO
Assemble the final bootable ISO:
```bash
rig build live-iso
```

This command:
1. Ensures `build/straylight`, `build/fstools`, and `build/freeside-install` are built if stale (`rig` host-tool steps) and rebuilds any invalidated package groups.
2. Compiles any missing `live-image` group packages (`freeside-installer`, `live-initramfs`, `mtools`, `xorriso`, `squashfs-tools`) inside the sandbox via `run0 --setenv=... -- build/straylight pkg build --group live-image`.
3. Runs `build/fstools image build` on the host, which:
   - Resolves the topologically-sorted package list for the `base` and `system` groups (plus `fish`).
   - Extracts each package's compiled tarball into a SquashFS staging root (with UsrMerge symlinks), injects the host-built `build/freeside-install` TUI binary, provisions live `/etc` + user `case` (autologin on `ttyS0`, passwordless `wheel` polkit rule), and updates `systemd-hwdb`.
   - Builds offline install archives (`usr/lib/freeside/images/freeside-{base,system}-v1.tar.zst`) and stages package tarballs in `/var/cache/freeside/packages` (symlinked from `/var/cache/straylight/packages`).
   - Compresses the root tree into `rootfs.squashfs` using `mksquashfs` with Zstd compression.
   - Assembles a 70 MiB FAT16 UEFI boot image (`efiboot.img`) with `systemd-boot`, `vmlinuz`, and dual initramfs archives (`/initramfs-base.cpio.gz` + `/initramfs-live.cpio.gz`).
   - Invokes `xorriso` with UEFI parameters and `-iso-level 3` (to allow files larger than 4 GiB) to output the hybrid image at `build/freeside-live.iso`.

> **Note:** The SquashFS rootfs is always built fresh from package tarballs; caching is disabled to prevent stale package configurations or systemd unit changes from being silently bypassed.

---

## 4. Running the Live Image

### Running via QEMU
Boot the live ISO directly with `rig` (QEMU & networking settings are configured in `freeside.toml` / `freeside.local.toml`, auto-creating `build/disk.img` at `50G` via `qemu-img` if missing):
```bash
rig run                      # Optional overrides: --disk PATH --memory SIZE
```

With the default `freeside.toml` configuration, this runs QEMU with KVM acceleration (`-M q35`), 4 GB of memory (`-m 4G`), 2 vCPUs (`-smp 2`), user-mode networking forwarding host port `2222` to guest SSH (`22`), and OVMF UEFI firmware. It boots from the live image (`build/freeside-live.iso`) emulating a USB thumbdrive, and attaches the target virtual disk (`build/disk.img`) as the primary SATA hard drive where the system will be installed. The serial console is redirected to the terminal:
```bash
qemu-system-x86_64 \
    -enable-kvm -M q35 -cpu host -m 4G -smp 2 \
    -bios /usr/share/ovmf/x64/OVMF.4m.fd \
    -nic user,model=virtio-net-pci,hostfwd=tcp::2222-:22 \
    -device ahci,id=sata \
    -drive file=build/disk.img,id=primary_disk,format=raw,if=none \
    -device ide-hd,bus=sata.0,drive=primary_disk,bootindex=2 \
    -device qemu-xhci,id=xhci \
    -drive file=build/freeside-live.iso,id=usbkey,format=raw,if=none \
    -device usb-storage,bus=xhci.0,drive=usbkey,removable=on,bootindex=1 \
    -nographic -serial mon:stdio
```

> **Note:** The target disk is attached as a SATA hard disk (`ide-hd`), which will be detected as `/dev/sda` for installation, while the USB image bootindex is configured to boot first.

### Booting the Installed System
After completing the installation on the virtual disk image (`build/disk.img`), boot directly into the newly installed operating system (bypassing the live USB installer):
```bash
rig run --installed
```

This launches QEMU configured with `bootindex=1` for `build/disk.img`.

### Updating UKI on Target Disk
To update the Unified Kernel Image (kernel, initramfs, cmdline) on the installed virtual disk image (`build/disk.img`) without re-running the full installer:
```bash
rig utils disk update-uki
```

This extracts the latest `linux-uki` package tarball from `build/packages/` and updates the UKI binary inside `build/disk.img`'s EFI System Partition (`::/EFI/freeside/<uki_name>`).

To exit QEMU, use the console shortcut: `Ctrl-A` then press `x`.
