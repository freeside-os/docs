---
layout: default
title: Customizing the Initrd
parent: Developer Guides
nav_order: 4
description: Customize the initramfs, build a custom CPIO, and repackage into a UEFI bootable UKI.
---

# Customizing the Freeside OS Early Userspace (Initramfs & UKI)

Freeside OS utilizes a stateless, hermetic early boot process where systemd is loaded directly from a Unified Kernel Image (UKI) containing the kernel, command line parameters, and a compressed CPIO initramfs archive. 

This guide describes how package builders and developers can customize the initramfs, build a custom CPIO, and repackage it into a new UEFI bootable UKI.

---

## 1. Architectural Role of fstools

The `fstools` utility (specifically the `fstools initrd` subcommand group) is designed to generate early boot configurations programmatically without needing `root` or `sudo` privileges on the host. It:
1.  Loads binary packages from the local compile cache.
2.  Extracts files matching the runtime layout rules.
3.  Injects early-boot `@var` and `/etc` OverlayFS mount units (`freeside-initrd-etc-overlay.service` and `/etc/freeside/initrd-etc-overlay.conf`, guarded by `ConditionKernelCommandLine=!freeside.live`) plus OOM score overrides (`OOM_OVERRIDE_SERVICES`).
4.  Creates character device files (e.g. `/dev/console` and `/dev/null`) programmatically.
5.  Compresses the final CPIO archive using gzip.

---

## 2. Customizing Initramfs Contents

The baseline packages included in the initramfs are defined in the `fstools` codebase (`fstools/src/fstools/initrd.py`).

To customize the packages included in the initramfs:
1.  **Add/Remove Packages:** Edit the `REQUIRED_BOOT_PACKAGES` list in `fstools/src/fstools/initrd.py` (16 packages: `musl`, `base-files`, `systemd`, `cryptsetup`, `btrfs-progs`, `util-linux`, `kmod`, `bash`, `libcap`, `libxcrypt`, `openssl`, `xz`, `zstd`, `zlib`, `json-c`, and `lvm2`) to specify additional packages (e.g., adding `strace` or custom network tools).
2.  **Filter Payload Paths:** Adjust `PAYLOAD_EXCLUDE_FILTERS` in the same file to exclude files that are not critical for early booting, which keeps the initramfs lightweight and fast to load.
3.  **VFS Hierarchy:** Define additional directories, sticky dirs, or compatibility symlinks in `VFS_SKELETON_DIRECTORIES`, `VFS_STICKY_DIRECTORIES`, or `VFS_COMPATIBILITY_SYMLINKS`.

---

## 3. Repackaging the Initramfs

Once your package dependencies are compiled, you can build a new CPIO archive directly using `build/fstools` (or `uv run --project fstools fstools`):

```bash
build/fstools initrd build \
    --packages-dir build/packages \
    --output build/initramfs-custom.cpio.gz \
    --work-dir build/initramfs-custom-staging
```
*(Note: `--work-dir` is cleaned up automatically after the CPIO archive is written.)*

### Scripted Verification
You can inspect the contents of the generated CPIO archive to verify all files and permissions are correct:

```bash
build/fstools initrd list build/initramfs-custom.cpio.gz
```

---

## 4. Re-assembling the Unified Kernel Image (UKI)

To construct a bootable UEFI PE executable (`.efi` file) from your customized initramfs:

1.  **Extract the Linux Kernel:**
    Locate the compiled `linux-kernel-<version>-1.tar.gz` tarball in `build/packages/` (check the current version with `rig utils pkg info linux-kernel`) and extract `usr/lib/freeside/linux/kernel/vmlinuz`:
    ```bash
    tar -xf build/packages/linux-kernel-7.4-1.tar.gz ./usr/lib/freeside/linux/kernel/vmlinuz
    ```

2.  **Stitch the UKI:**
    Use `ukify` (provided by the `systemd` package at `/usr/lib/systemd/ukify` inside Freeside, or `ukify` on your host) to stitch the components together — matching `packages/linux-uki/package.justfile`:
    ```bash
    ukify build \
        --linux=usr/lib/freeside/linux/kernel/vmlinuz \
        --initrd=build/initramfs-custom.cpio.gz \
        --os-release=@/etc/os-release \
        --stub=/usr/lib/systemd/boot/efi/linuxx64.efi.stub \
        --cmdline="root=gpt-auto rw console=tty0 console=ttyS0,115200n8 earlyprintk=serial,ttyS0,115200 fsck.mode=skip" \
        --output=build/EFI/Linux/freeside-custom.efi
    ```

3.  **Boot the Custom UKI:**
    Copy `freeside-custom.efi` directly to the EFI System Partition (ESP) at `/boot/EFI/Linux/` for standalone auto-discovered testing — or rebuild `linux-uki` (`rig build --pkg linux-uki`) and deploy it to your QEMU target disk via `rig utils disk update-uki` (managed Freeside installs stage deduplicated UKIs at `/boot/EFI/freeside/uki-<kver>.efi` with Type #1 entries per [FLIP-0002](../flips/FLIP-0002-secure-boot-generation-rollback.md)).

For more details on package manifest specs, refer to the [Package Packaging Guide](packaging_guide.md) or the [Live Image Build Guide](live_image_build.md).
