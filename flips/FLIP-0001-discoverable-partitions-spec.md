---
layout: flip
parent: FLIPs
nav_order: 1
flip: "0001"
title: "FLIP-0001: Discoverable Partitions"
authors: ["Lead Engineer & Freeside OS Core Team"]
status: implemented
created: 2026-07-28
type: architectural
component: installer
---

## Summary

Transition from explicit kernel command-line parameters (`rd.luks.name=...`, `root=/dev/mapper/...`, `rootflags=subvol=...`) to zero-config early boot using systemd's Discoverable Partitions Specification (`root=gpt-auto`).

## Motivation

- **Verbose Cmdline**: Machine-specific UUIDs and hardcoded mapper names (`freeside_crypt`) make bootloader configurations brittle.
- **Systemd Alignment**: The Discoverable Partitions Specification (DPS) is the standard across modern systemd distributions for automatic device discovery.
- **Clean UKI Support**: Enables identical, signed Unified Kernel Images (UKIs) without machine-specific parameters.

## Specification

### 1. Partition Type UUIDs
Assign exact DPS Partition Type UUIDs during disk partitioning:
- **Linux Root (x86-64)**: `4f68bce3-e8cd-4db1-96e7-fbcaf984b709`
- **EFI System Partition**: `c12a7328-f81f-11d2-ba4b-00a0c93ec93b`

### 2. Default Btrfs Subvolume
Designate `@rootfs_gen0` as the default Btrfs subvolume during filesystem creation:
```bash
btrfs subvolume set-default /mnt/freeside-install/@rootfs_gen0
```

### 3. UKI Staging & Multi-Generation Boot Entries
> **Note:** Superseded in part by [FLIP-0002](FLIP-0002-secure-boot-generation-rollback.md) Phase 1. While `root=gpt-auto` remains embedded in the UKI `.cmdline` section for DPS partition discovery, UKIs are now staged under `/boot/EFI/freeside/uki-<kver>.efi` (while `bootctl install` places `systemd-boot` at `/boot/EFI/systemd/` and `/boot/EFI/BOOT/BOOTX64.EFI`) and paired with per-generation `/boot/loader/entries/freeside-*.conf` entries (`options <base_cmdline> rootflags=subvol=@rootfs_*`) so every Btrfs generation is independently selectable from `systemd-boot`.

## Implementation

1. **Storage Service**: `StorageService.set_root_partition_type` applies the DPS Linux Root (x86-64) GPT Partition Type UUID via `sfdisk --part-type`.
2. **Btrfs Service**: `BtrfsService.create_subvolumes` executes `btrfs subvolume set-default` on `@rootfs_gen0`.
3. **Bootloader Service**: `BootloaderService.install_systemd_boot` runs `bootctl install` (populating `/boot/EFI/systemd/` and `/boot/EFI/BOOT/BOOTX64.EFI`), and `BootloaderService.deploy_uki` copies the UKI to `/boot/EFI/freeside/uki-<kver>.efi` and writes `/boot/loader/entries/freeside-gen0.conf` plus `/boot/loader/loader.conf` (per [FLIP-0002](FLIP-0002-secure-boot-generation-rollback.md)).
