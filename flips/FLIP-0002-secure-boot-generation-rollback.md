---
layout: flip
parent: FLIPs
nav_order: 2
flip: "0002"
title: "FLIP-0002: UEFI Secure Boot"
authors: ["Lead Engineer & Freeside OS Core Team"]
status: deferred
created: 2026-12-17
updated: 2026-12-26
type: architectural
component: bootloader
---

## Summary

Define the complete architecture and two-stage roadmap for running **Freeside OS under enforced UEFI Secure Boot** — covering firmware trust, upstream-signed UKIs, deduplicated generation rollback, custom kernel command lines (without multi-profile UKIs), and seamless TPM2-backed UKI updates:

1. **Phase 1 — Minimal Baseline (Active Target, Secure Boot Off):** Eliminate out-of-band `channel.toml` UKI downloads. `straylight sync` copies `/usr/lib/kernel/uki-<kver>.efi` (installed by `linux-uki`) from `@rootfs.next` to `/boot/EFI/freeside/uki-<kver>.efi` (deduplicated by kernel version) and writes per-generation Type #1 `systemd-boot` entries (`/boot/loader/entries/freeside-<gen>-<hash>.conf`). Because `systemd-stub` **replaces** (rather than appends to) the UKI's embedded `.cmdline` whenever `options` is passed with Secure Boot disabled, each entry's `options` line includes the base kernel parameters from `/usr/lib/kernel/cmdline` alongside `rootflags=subvol=@rootfs_<gen>_<hash>`.
2. **Phase 2 — Enforced UEFI Secure Boot (Deferred Target):**
   - **Trust Chain:** Direct `systemd-boot` signed with **Freeside PK/KEK/db keys** (no `shim`), zero private signing keys on client machines by default, and SBAT revocation metadata.
   - **Generation Rollback:** Replace unsigned `.conf` `options` with an initramfs generator reading `systemd-boot`'s `LoaderEntrySelected` EFI variable + `+3` boot assessment (`systemd-bless-boot.service`), keeping `/boot/EFI/freeside/uki-<kver>.efi` deduplicated.
   - **Custom Kernel Command Lines (Option B):** Move non-early configuration into `/usr/lib/` + `/etc/` drop-ins, trim `packages/linux-uki/cmdline` to prod-safe defaults, ship an upstream-signed global addon catalog under `/boot/loader/addons/*.addon.efi` (including `serial-console.addon.efi` for QEMU/CI), and offer an **opt-in** user-enrolled secondary key slot for `/boot/loader/addons/local.addon.efi` when arbitrary `key=value` parameters are needed.
   - **Seamless UKI Updates with TPM2:** Replace raw `--tpm2-pcrs=0+7` with `--tpm2-pcrs=7 --tpm2-public-key=<freeside-pcr-pub.pem> --tpm2-public-key-pcrs=11`, signing the `enter-initrd` PCR 11 measurement upstream with a separate PCR signing keypair and extending PCR 11 at runtime via `systemd-pcrphase`.

---

## Motivation

### Current Gaps
- **Out-of-band UKI duplication:** `linux-uki` already builds `/usr/lib/kernel/uki-<kver>.efi` inside the rootfs, and `freeside-install` copies it from `/usr/lib/kernel/` to `/boot`. However, legacy `channel.toml` (`uki_path`) workflows risked kernel/`/usr/lib/modules` mismatches.
- **False rollback entries under [FLIP-0001](FLIP-0001-discoverable-partitions-spec.md):** Because `linux-uki` embeds `root=gpt-auto` without `rootflags=subvol=...`, placing multiple `freeside-@rootfs_*.efi` binaries in `/boot/EFI/Linux/` does not actually roll back user-space — every UKI mounts whatever `btrfs subvolume set-default` points to, while leaking ~80 MiB on `/boot` per update.
- **UEFI Secure Boot cmdline constraint:** Under enforced Secure Boot, `systemd-stub` rightfully ignores unsigned plain-text `options` from `/boot/loader/entries/*.conf` so an attacker with FAT32 `/boot` write access cannot inject `init=/bin/sh`. That blocks both generation selection (`rootflags=subvol=...`) and user-supplied kernel parameters.
- **Dev/QEMU flags baked into the prod UKI:** `packages/linux-uki/cmdline` currently contains `root=gpt-auto rw console=tty0 console=ttyS0,115200n8 earlyprintk=serial,ttyS0,115200 fsck.mode=skip`, coupling serial/earlyprintk/fsck-skip dev flags into every installed image.
- **Brittle TPM2 binding & missing systemd build flags:** `installer` currently runs `systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7`, which breaks on UEFI firmware updates (raw PCR 0) and does not bind a signed PCR 11 policy for seamless UKI updates. Meanwhile, `packages/systemd/package.justfile` enables `-Dukify=enabled` and `-Dlibcryptsetup=enabled`, but does **not** set `-Dtpm2=enabled` or `-Dopenssl=enabled`, and `packages/systemd/package.manifest` does not list `tpm2-tss` or `openssl`.

### Rejected Alternatives
- **Machine-local `.addon.efi` signing keys by default:** Storing a UEFI `db`-trusted private signing key on every client filesystem breaks the root-compromise boundary (root compromise could sign persistent bootkits or malicious cmdlines), forces shipping PE signing tooling on minimal installs, and — if per-UKI `.extra.d/` addons are used — defeats ESP kernel deduplication.
- **Multi-profile UKIs:** Rejected to avoid combinatorial profile sprawl and duplicate `.cmdline` profiles inside the UKI.
- **Microsoft-signed `shim` + MOK as default:** Adds `shim` packaging maintenance and external Microsoft signing review overhead. Freeside standardizes on direct `systemd-boot` with Freeside PK/KEK/db keys instead (preserving Microsoft keys in `db` where Windows dual-boot is needed).
- **Separate `linux-uki-qemu` package:** Rejected because it duplicates an ~80 MiB UKI purely for serial/debug flags when a tiny global `serial-console.addon.efi` solves QEMU/CI cleanly.

---

## Specification

### Phase 1: Minimal Baseline (Active Target — Secure Boot Off)

1. **Single UKI Source of Truth (`linux-uki`):**
   - Remove `uki_path` and `latest_uki_sha256` from repository generation (`straylight-registry generate`, which replaced legacy `channel.toml` with `branches/<branch>/head.toml` + `trees/<tree_hash>.toml` per [FLIP-0003](FLIP-0003-multi-repo-and-publishing.md)).
   - During `straylight sync`, inspect `@rootfs.next/usr/lib/kernel/uki-<kver>.efi` and atomically copy (`tmp` + `fsync` + `rename`) to `/boot/EFI/freeside/uki-<kver>.efi` only if that kernel filename is not already present on `/boot`.
   - Store deduplicated UKIs under `/boot/EFI/freeside/` (outside `/boot/EFI/Linux/`) so `systemd-boot` does not synthesize duplicate raw auto-discovered entries.

2. **Per-Generation Loader Entries:**
   - With Secure Boot disabled, `systemd-stub` **replaces** (does not merge or append to) the UKI's embedded `.cmdline` whenever a Type #1 entry specifies `options`.
   - Phase 1 entries generated by `freeside-install` and `straylight sync` must therefore include the base kernel parameters from `/usr/lib/kernel/cmdline` (`root=gpt-auto rw console=tty0 console=ttyS0,115200n8 earlyprintk=serial,ttyS0,115200 fsck.mode=skip`) alongside `rootflags=subvol=@rootfs_<N>_<short_hash>`.
   - For each committed generation `@rootfs_<N>_<short_hash>`, write `/boot/loader/entries/freeside-<N>-<short_hash>.conf`:
     ```ini
     title      Freeside OS (Generation <N> - <short_hash>)
     version    <N>
     sort-key   freeside
     efi        /EFI/freeside/uki-<kver>.efi
     options    root=gpt-auto rw console=tty0 console=ttyS0,115200n8 earlyprintk=serial,ttyS0,115200 fsck.mode=skip rootflags=subvol=@rootfs_<N>_<short_hash>
     ```
   - `systemd-gpt-auto-generator` combines `root=gpt-auto` with `rootflags=subvol=...` from `options` when mounting `/sysroot`.

3. **Deterministic ESP Garbage Collection (`straylight gen prune`):**
   - Delete `/boot/loader/entries/freeside-<old>.conf` alongside pruned `@rootfs_<old>` Btrfs subvolumes.
   - Delete any `/boot/EFI/freeside/uki-*.efi` no longer referenced by any retained entry in `/boot/loader/entries/`.

---

### Phase 2: Enforced UEFI Secure Boot (Deferred Target)

```mermaid
flowchart LR
    subgraph Upstream ["1. Build / Release (HSM or Dev Keys)"]
        sign["Sign systemd-bootx64.efi, uki-kver.efi, and addon catalog"]
        pcr["Sign PCR 11 enter-initrd measurement (separate PCR key)"]
    end
    subgraph Runtime ["2. straylight sync (Zero default local keys)"]
        copy["Copy signed uki-kver.efi to /boot/EFI/freeside/"]
        addons["Stage addons in /boot/loader/addons/*.addon.efi"]
        conf["Write /boot/loader/entries/freeside-N-hash+3.conf"]
    end
    subgraph Boot ["3. UEFI Secure Boot + Initrd"]
        uefi["UEFI verifies systemd-boot, UKI, and global addons"]
        var["systemd-boot sets LoaderEntrySelected EFI var"]
        gen["freeside-subvol-generator emits sysroot.mount.d/10-subvol.conf"]
        tpm["TPM2 unseals LUKS2 (PCR 7 + signed PCR 11); systemd-pcrphase extends PCR 11"]
    end
    Upstream --> Runtime --> Boot
    uefi --> var --> gen --> tpm
```

#### 1. UEFI Trust Chain & Upstream PE Signing
- **Direct `systemd-boot` with Freeside PK/KEK/db keys:** No `shim` layer. Target systems enroll Freeside's public keys into UEFI firmware (`Setup Mode` via `systemd-boot` / `bootctl` or installer flow). For dual-booting Windows, retain Microsoft's UEFI CA entries in `db`.
- **Two separate upstream keypairs:**
  1. **Secure Boot PE signing key:** Signs `systemd-bootx64.efi`, `/usr/lib/kernel/uki-<kver>.efi`, and the upstream global `.addon.efi` catalog.
  2. **TPM2 PCR 11 signing key:** Generated separately (`ukify genkey --pcr-private-key=... --pcr-public-key=...`) to sign predicted PCR 11 measurements inside UKIs.
- **Dev / CI tier:** Auto-generate gitignored dev PK/KEK/db and PCR keys under `build/keys/` and enroll the Secure Boot keys into QEMU `OVMF_VARS.fd` so `rig run` and Wintermute boot gates test with Secure Boot enforced.
- **Release tier:** Sign official channel artifacts via offline/HSM Freeside release keys; maintain SBAT metadata (`-Dsbat-distro="freeside"` in `packages/systemd/package.justfile`) to revoke vulnerable historical UKIs and addons.

#### 2. Deduplicated Generation Rollback (`LoaderEntrySelected`)
- Remove reliance on unsigned `.conf` `options` (ignored by `systemd-stub` under Secure Boot).
- Ship `/usr/lib/systemd/system-generators/freeside-subvol-generator` inside `base-initramfs`:
  1. Read `/sys/firmware/efi/efivars/LoaderEntrySelected-4a67b082-0a4c-41cf-b6c7-440b29bb8c4f` (UTF-16LE).
  2. Strip optional `+<tries>-<count>` boot-assessment suffixes.
  3. Strictly allow-list `^freeside-(gen0|[0-9]+-[0-9a-f]{8})$`; ignore anything else (falling back to the Btrfs `default-subvol`).
  4. Emit `/run/systemd/generator/sysroot.mount.d/10-subvol.conf` setting `Options=subvol=/@rootfs_<target>`.
- **Security boundary:** Because `@rootfs_*` subvolumes live inside the LUKS2-encrypted Btrfs pool and are sealed `ro=true`, tampering with unencrypted `/boot` cannot inject kernel parameters or mount untrusted filesystems. An attacker with `/boot` write access can only select an older *retained* generation (bounded downgrade until `straylight gen prune` removes old subvolumes).
- **Unattended boot assessment (`+3` boot counting):** Write new entries as `freeside-<N>-<hash>+3.conf` and mark boots good via `systemd-bless-boot.service` so broken generations automatically roll back after 3 failed boots without duplicating UKIs.

#### 3. Kernel Command Line Architecture (Option B — No Multi-Profile UKIs)

1. **Move Non-Early Configuration Off the Command Line:**
   - Use native systemd/kmod drop-in layering:
     - **Vendor defaults:** `/usr/lib/{sysctl.d,modprobe.d,modules-load.d}/50-*.conf` (immutable `/usr`). Placing defaults in `/usr/lib/` avoids relocating `./etc/*` into `/usr/share/freeside/etc/*` and lets untouched vendor defaults update cleanly across generations.
     - **User overrides:** `/etc/{sysctl.d,modprobe.d,modules-load.d}/` (OverlayFS `mutable-etc` on `@var`, via `99-*.conf`, same-filename shadowing, or symlink to `/dev/null`).
     - **Writable `/sys` knobs** not exposed via `sysctl`: use `tmpfiles.d` `w` lines at runtime.
   - **Package ownership:**
     - Existing consumers: `kmod` (owns `modprobe`, `/usr/lib/modprobe.d`, `/etc/modprobe.d`, `depmod`) and `systemd` (`systemd-sysctl`, `systemd-modules-load`, `systemd-tmpfiles`).
     - Distro-wide Freeside defaults: `freeside-units` (`group = "system"`).
     - Subsystem/driver defaults: individual packages ship their own scoped drop-ins so settings disappear on uninstall.
   - **Early-boot limits:** Built-in kernel params (`=y`) and initramfs-loaded drivers cannot read `/etc/modprobe.d` after pivoting into `/sysroot`. Note that `fstools/src/fstools/initrd.py` does not currently bundle `modprobe.d`. Upstream defaults for initramfs-loaded drivers can stay in the UKI (embedded `.cmdline` or bundled into `initramfs.cpio`), while user-specific overrides still require a global `.addon.efi`.

2. **Trim Production UKI Defaults (`packages/linux-uki/cmdline`):**
   - Current `packages/linux-uki/cmdline` is already all early-boot/dev flags (`root=gpt-auto rw console=tty0 console=ttyS0,115200n8 earlyprintk=serial,ttyS0,115200 fsck.mode=skip`).
   - Trim to prod-safe defaults: `root=gpt-auto rw console=tty0` (dropping `earlyprintk=serial,ttyS0,115200` and `fsck.mode=skip`; Btrfs does not run a traditional boot-time `fsck`).
   - *Note:* The Live ISO (`fstools/src/fstools/image.py`) does not use `linux-uki` — it boots `vmlinuz` + `initramfs-live.cpio.gz` with its own `BOOT_OPTIONS`.

3. **Upstream-Signed Global Addon Catalog (`/boot/loader/addons/*.addon.efi`):**
   - `systemd-stub` loads global addons from **`/loader/addons/*.addon.efi`** on the ESP root (`/boot/loader/addons/*.addon.efi`), applying them to **all** UKIs in alphabetical order after the embedded `.cmdline` and measuring them into **TPM PCR 12**. Because they are global rather than per-UKI `.extra.d/`, `/boot/EFI/freeside/uki-<kver>.efi` stays deduplicated.
   - Freeside upstream signs a small catalog of safe flags (e.g., `serial-console.addon.efi`, `quiet.addon.efi`, `iommu-on.addon.efi`, `nomodeset.addon.efi`).
   - **Safety rule:** The upstream-signed catalog must **never** include dangerous parameters (`init=`, debug shells, rescue modes, or anything that weakens early-boot isolation).
   - **QEMU / CI without `linux-uki-qemu`:** Ship `serial-console.addon.efi` containing `console=ttyS0,115200n8 earlyprintk=serial,ttyS0,115200` (Linux `console=` is additive). QEMU/CI attaches this addon on every boot — eliminating a duplicate 80 MiB UKI package and exercising the Secure Boot addon path continuously.

4. **Opt-In User-Enrolled Secondary Key (`/boot/loader/addons/local.addon.efi`):**
   - Zero local signing keys remain the default for all installations.
   - Power users who need arbitrary `key=value` kernel parameters (e.g., `vfio-pci.ids=...`, `isolcpus=...`, `amdgpu.ppfeaturemask=...`) can explicitly opt in to enrolling their own secondary public key into UEFI `db` and signing a single `/boot/loader/addons/local.addon.efi`.
   - **Security trade-off:** Keeping the user's private signing key on disk relaxes the root-compromise boundary *on that machine only*; storing it on a hardware token (e.g., YubiKey/PKCS#11) or offline preserves the boundary.
   - **Fleet / enterprise extension:** An external or offline signing service (e.g., org HSM / Wintermute job) can populate `/boot/loader/addons/local.addon.efi` using this exact same secondary-key slot with zero boot-layout changes.

#### 4. Signed TPM2 PCR 11 Policy (Seamless UKI Updates)
- **Why not raw `--tpm2-pcrs=0+7`:** Current `installer/src/freeside_installer/services/bootloader.py` binds raw PCR `0+7`. Raw PCR 0 breaks on UEFI firmware updates, and without PCR 11 signing, kernel/UKI updates either go unmeasured or force manual TPM2 re-enrollment.
- **Target design:**
  1. In `linux-uki` (`ukify build`), sign the predicted PCR 11 measurement (`enter-initrd` phase) with `--pcr-private-key=<freeside-pcr-priv.pem>` and embed `.pcrsig` and `.pcrpkey` in the UKI.
  2. In `installer` (`enroll_tpm2`), replace `--tpm2-pcrs=0+7` with:
     ```bash
     systemd-cryptenroll --tpm2-device=auto \
       --tpm2-pcrs=7 \
       --tpm2-public-key=<freeside-pcr-pub.pem> \
       --tpm2-public-key-pcrs=11 \
       <luks-device>
     ```
  3. Always retain a **recovery passphrase slot** in LUKS2.
  4. Run `systemd-pcrphase` across boot phases (`leave-initrd`, `sysinit`, etc.) to extend PCR 11 so userspace cannot unseal the LUKS2 volume key after exiting initramfs.
- **Gotchas to account for during implementation:**
  - **PCR 0:** Raw PCR 0 is intentionally dropped so UEFI firmware updates do not break automatic unlock. Revisit `systemd-pcrlock` later if firmware measurement is desired.
  - **PCR 12 vs. global addons:** Toggling `/boot/loader/addons/*.addon.efi` changes TPM PCR 12. Binding raw PCR 12 means adding/removing addons forces a one-time TPM2 re-enrollment via the recovery passphrase; omitting PCR 12 avoids that friction, making it critical that the upstream addon catalog excludes unsafe parameters (`init=`, debug shells, rescue modes).
  - **Missing `packages/systemd` build support (verified gap):** `packages/systemd/package.justfile` (lines 97–130) enables `-Dukify=enabled` and `-Dlibcryptsetup=enabled`, but does **not** explicitly enable `-Dtpm2=enabled` or `-Dopenssl=enabled`, and `packages/systemd/package.manifest` does not list `tpm2-tss` or `openssl` dependencies. Both are required for `systemd-measure`, `systemd-pcrphase`, and signed-policy support in `systemd-cryptenroll` / `systemd-cryptsetup`. Package recipe updates must be performed via Wintermute.

---

## Implementation

| Phase | Repository | Changes & Status |
| :--- | :--- | :--- |
| **Phase 1 (Implemented)** | `installer` | Deploy initial UKI to `/boot/EFI/freeside/uki-<kver>.efi` and write `/boot/loader/entries/freeside-gen0.conf`. |
| **Phase 1 (Implemented)** | `straylight` | Copy UKI from `@rootfs.next/usr/lib/kernel/` to `/boot/EFI/freeside/`, emit `.conf` entries with `rootflags=subvol=...`, and prune unreferenced UKIs/entries via `straylight gen prune`. |
| **Phase 1 (Implemented)** | `straylight` / `fstools` | Removed out-of-band `--uki` / `uki_path` and migrated repository generation into `straylight-registry generate` ([FLIP-0003](FLIP-0003-multi-repo-and-publishing.md)). |
| **Phase 2 (Future)** | `packages` *(via Wintermute)* | Enable `-Dtpm2=enabled`, `-Dopenssl=enabled` + `tpm2-tss`/`openssl` deps in `systemd`; trim `linux-uki/cmdline` and add PE + PCR 11 signing to `linux-uki` (`ukify build`); build upstream global `.addon.efi` catalog (incl. `serial-console.addon.efi`); put distro defaults in `freeside-units` (`/usr/lib/{sysctl.d,modprobe.d,modules-load.d}/50-*.conf`). |
| **Phase 2 (Future)** | `fstools` | Add `freeside-subvol-generator` to `initrd.py` (`base-initramfs`); optionally bundle vendor `modprobe.d` if initramfs drivers require it. |
| **Phase 2 (Future)** | `installer` | Stage Freeside public PK/KEK/db keys for UEFI enrollment; switch `enroll_tpm2` to `--tpm2-pcrs=7 --tpm2-public-key=<freeside-pcr-pub.pem> --tpm2-public-key-pcrs=11` while keeping recovery passphrase enrollment. |
| **Phase 2 (Future)** | `straylight` | Manage `/boot/loader/addons/*.addon.efi` declaratively, support opt-in `local.addon.efi` secondary-key slot, and emit `+3` boot-counting entries paired with `systemd-bless-boot.service`. |
| **Phase 2 (Future)** | `wintermute` | Generate/manage dev & HSM release Secure Boot + PCR 11 keypairs; run OVMF Secure Boot QEMU verification using `serial-console.addon.efi`. |
