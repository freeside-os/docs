---
layout: default
parent: FLIPs
nav_order: 3
flip: 0002
title: "Upstream-Signed UKIs & Zero-Local-Key Secure Boot Generation Rollback"
authors: ["Lead Engineer & Freeside OS Core Team"]
status: deferred
created: 2026-12-17
type: architectural
component: bootloader
---

## Summary

Define a two-stage roadmap for Unified Kernel Image (UKI) deployment and per-generation `systemd-boot` rollback:

1. **Immediate Minimal Baseline (No Secure Boot):** Eliminate out-of-band `channel.toml` UKI downloads. `straylight sync` copies `/usr/lib/kernel/uki-<kver>.efi` (installed by `linux-uki`) from `@rootfs.next` to `/boot/EFI/freeside/uki-<kver>.efi` (deduplicated by kernel version) and writes per-generation Type #1 `systemd-boot` entries (`/boot/loader/entries/freeside-<gen>-<hash>.conf`) passing `options rootflags=subvol=@rootfs_<gen>_<hash>`.
2. **Deferred Secure Boot Architecture (This FLIP):** Sign `systemd-bootx64.efi` and `uki-<kver>.efi` exclusively upstream (zero private Secure Boot keys on client machines), and replace unsigned plain-text `.conf` `options` with an initramfs generator that reads `systemd-boot`'s `LoaderEntrySelected` EFI variable to mount the selected `@rootfs_*` subvolume safely under enforced UEFI Secure Boot.

---

## Motivation

### Current Gaps
- **Out-of-band UKI duplication:** `linux-uki` already builds `/usr/lib/kernel/uki-<kver>.efi` inside the rootfs, and `freeside-install` copies it from `/usr/lib/kernel/` to `/boot`. However, `straylight sync` currently downloads a second copy out-of-band via `channel.toml` (`uki_path`), skipping UKI updates when `system.tree` is pinned and risking kernel/`/usr/lib/modules` mismatches.
- **False rollback entries under [FLIP-0001](FLIP-0001-discoverable-partitions-spec.md):** Because `linux-uki` embeds `root=gpt-auto` without `rootflags=subvol=...`, placing multiple `freeside-@rootfs_*.efi` binaries in `/boot/EFI/Linux/` does not actually roll back user-space — every UKI mounts whatever `btrfs subvolume set-default` points to, while leaking ~80 MiB on `/boot` per update.
- **UEFI Secure Boot constraint:** Under enforced Secure Boot, `systemd-stub` rightfully ignores unsigned plain-text `options` from `/boot/loader/entries/*.conf` so an attacker with FAT32 `/boot` write access cannot inject `init=/bin/sh`.

### Why Local `.addon.efi` Signing Keys Are Rejected
Signing per-generation Type #2 `.addon.efi` cmdline stubs locally during `straylight sync` was considered and rejected:
1. **Breaks the root-compromise boundary:** Storing a UEFI `db`-trusted private signing key on the local filesystem allows a compromised root process to sign persistent bootkits or malicious kernel parameters.
2. **Defeats ESP kernel deduplication:** Type #2 addons attach per `.efi` image in `/EFI/Linux/<entry>.efi.extra.d/`, forcing an 80 MiB UKI copy per generation on `/boot`.
3. **Runtime bloat:** Requires shipping PE signing tooling (`ukify`/`sbsign`) on minimal `"core"` systems and enrolling unique per-machine keys into firmware.

---

## Specification

### Phase 1: Minimal Baseline (Active Target — Secure Boot Off)

1. **Single UKI Source of Truth (`linux-uki`):**
   - Remove `uki_path` and `latest_uki_sha256` from `channel.toml` generation in `fstools repo generate`.
   - During `straylight sync`, inspect `@rootfs.next/usr/lib/kernel/uki-<kver>.efi` and atomically copy (`tmp` + `fsync` + `rename`) to `/boot/EFI/freeside/uki-<kver>.efi` only if that kernel filename is not already present on `/boot`.
   - Store deduplicated UKIs under `/boot/EFI/freeside/` (outside `/boot/EFI/Linux/`) so `systemd-boot` does not synthesize duplicate raw auto-discovered entries.

2. **Per-Generation Loader Entries:**
   - For each committed generation `@rootfs_<N>_<short_hash>`, write `/boot/loader/entries/freeside-<N>-<short_hash>.conf`:
     ```ini
     title      Freeside OS (Generation <N> - <short_hash>)
     version    <N>
     sort-key   freeside
     efi        /EFI/freeside/uki-<kver>.efi
     options    rootflags=subvol=@rootfs_<N>_<short_hash>
     ```
   - `systemd-gpt-auto-generator` combines the UKI's embedded `root=gpt-auto` with `rootflags=subvol=...` when mounting `/sysroot`.

3. **Deterministic ESP Garbage Collection (`straylight prune`):**
   - Delete `/boot/loader/entries/freeside-<old>.conf` alongside pruned `@rootfs_<old>` Btrfs subvolumes.
   - Delete any `/boot/EFI/freeside/uki-*.efi` no longer referenced by any retained entry in `/boot/loader/entries/`.

---

### Phase 2: Enforced UEFI Secure Boot (Deferred Future Implementation)

```mermaid
flowchart LR
    subgraph Upstream ["1. Build / Wintermute Release"]
        sign["Sign systemd-bootx64.efi &amp; uki-kver.efi<br/>with Freeside Secure Boot Key"]
    end
    subgraph Runtime ["2. straylight sync (Zero local keys)"]
        copy["Copy signed /usr/lib/kernel/uki-kver.efi<br/>&rarr; /boot/EFI/freeside/uki-kver.efi"]
        conf["Write /boot/loader/entries/freeside-N-hash+3.conf"]
    end
    subgraph Boot ["3. UEFI Secure Boot + Initrd"]
        uefi["UEFI verifies systemd-boot &amp; uki-kver.efi"]
        var["systemd-boot sets EFI var LoaderEntrySelected"]
        gen["Initrd generator validates regex &amp; writes<br/>sysroot.mount.d/10-subvol.conf"]
    end
    Upstream --> Runtime --> Boot
    uefi --> var --> gen
```

1. **Upstream-Only PE Signing:**
   - Sign `systemd-bootx64.efi` and `/usr/lib/kernel/uki-<kver>.efi` during build/release (`ukify build --secureboot-private-key=... --secureboot-certificate=...`).
   - **Dev / CI tier:** Auto-generate gitignored dev PK/KEK/db keys under `build/keys/` and enroll them into QEMU `OVMF_VARS.fd` so `just live::boot-system` and Wintermute boot gates run with Secure Boot enforced.
   - **Release tier:** Sign official channel artifacts via offline/HSM Freeside release keys; use SBAT metadata to revoke vulnerable historical UKIs.

2. **Initramfs `LoaderEntrySelected` Subvolume Generator:**
   - Remove reliance on unsigned `.conf` `options`.
   - Ship `/usr/lib/systemd/system-generators/freeside-subvol-generator` inside `base-initramfs`:
     1. Read `/sys/firmware/efi/efivars/LoaderEntrySelected-4a67b082-0a4c-41cf-b6c7-440b29bb8c4f` (UTF-16LE).
     2. Strip optional `+<tries>-<count>` boot-assessment suffixes.
     3. Strictly allow-list `^freeside-(gen0|[0-9]+-[0-9a-f]{8})$`; ignore anything else (falling back to Btrfs `default-subvol`).
     4. Emit `/run/systemd/generator/sysroot.mount.d/10-subvol.conf` setting `Options=subvol=/@rootfs_<target>`.
   - Because `@rootfs_*` subvolumes live inside the LUKS2-encrypted Btrfs pool and are sealed `ro=true`, tampering with unencrypted `/boot` cannot inject kernel parameters or mount untrusted filesystems.

3. **Unattended Boot Assessment (`+3` Boot Counting) & Enrollment:**
   - Write new entries as `freeside-<N>-<hash>+3.conf` and mark boots good via `systemd-bless-boot.service` so failed generations automatically roll back after 3 failed boots.
   - Update `freeside-install` to stage Freeside public Secure Boot keys for `systemd-boot` Setup Mode enrollment and bind LUKS2 TPM2 unsealing (`--tpm2-pcrs=0+7`).

---

## Implementation

| Phase | Repository | Planned Changes |
| :--- | :--- | :--- |
| **Phase 1 (Now)** | `installer` | Deploy initial UKI to `/boot/EFI/freeside/uki-<kver>.efi` and write `/boot/loader/entries/freeside-gen0.conf`. |
| **Phase 1 (Now)** | `straylight` | Copy UKI from `@rootfs.next/usr/lib/kernel/` to `/boot/EFI/freeside/`, emit `.conf` entries with `rootflags=subvol=...`, and prune unreferenced UKIs/entries. |
| **Phase 1 (Now)** | `fstools` | Deprecate out-of-band `--uki` / `uki_path` in `fstools repo generate`. |
| **Phase 2 (Future)** | `fstools` / `packages` | Add `freeside-subvol-generator` to `initrd.py` (`base-initramfs`) and `ukify` signing hooks to `linux-uki` / `systemd`. |
| **Phase 2 (Future)** | `wintermute` / `installer` | Integrate HSM/CI release signing, OVMF Secure Boot QEMU verification, `+3` boot counting, and UEFI key enrollment. |
