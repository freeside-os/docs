---
layout: default
title: fstools Builder Toolkit
parent: Specifications
nav_order: 4
description: Architecture and CLI reference for fstools — Freeside OS's low-level packaging, sandbox, initrd, and Live ISO builder toolkit.
---

# fstools Builder Toolkit

`fstools` (`freeside-fstools`) is the Python developer and builder toolkit responsible for turning Freeside package manifests into compiled musl tarballs, pure compiler sandboxes, initramfs archives, and bootable Live ISOs.

Whereas [`rig`](rig.md) acts as the top-level host workspace conductor and DAG planner, **`fstools` is the execution engine** that performs manifest parsing, dependency resolution, freshness evaluation, sandbox assembly, initrd creation, and image building.

---

## Responsibilities & Architecture

`fstools` is structured into focused modules under `fstools/src/fstools/`:

| Module | Responsibility |
| --- | --- |
| `cli.py` | Root `fstools` Click CLI entrypoint and unified `fstools status` freshness reporter. |
| `pkg.py` / `pkg_parser.py` | `package.manifest` parsing, topological dependency/reverse-dependency sorting, cycle detection, sandboxed package builds, SBOM/file ledger generation (`meta/files.toml`), and OSV vulnerability auditing. |
| `staging.py` | Inode-preserving `$DESTDIR` staging (hardlinks, symlinks, permissions, and timestamps). |
| `strip.py` | Centralized ELF binary stripping (`ET_EXEC`, `ET_DYN`, and `.ko` modules) with hardlink preservation and mode restoration. |
| `build_meta.py` | Artifact staleness and freshness evaluation across packages, compiler sandbox, and Live ISO (`UP-TO-DATE`, `STALE`, `MISSING`). |
| `sandbox.py` | Pure Stage 1 musl compiler sandbox assembly (`build/sandbox-root.tgz`) from compiled `base` and `builder` packages. |
| `initrd.py` | Compressed `newc` CPIO initramfs generation and archive inspection. |
| `image.py` | Bootable Live ISO assembly (SquashFS rootfs, kernel/UKI staging, UEFI boot layout). |
| `common.py` | Shared workspace path resolution and configuration loading. |

---

## CLI Surface

### Workspace Freshness

```bash
fstools status                     # Freshness of packages, sandbox, and Live ISO
fstools status --group base -v     # Filter by package group with full staleness reasons
fstools status --json              # Machine-readable JSON output (consumed by rig)
```

### Package Management (`fstools pkg`)

| Command | Description |
| --- | --- |
| `fstools pkg resolve` | Compute topologically sorted build order for a package, group, dependents, or stale set. |
| `fstools pkg build` | Compile and package target(s) inside the isolated `systemd-nspawn` sandbox (`--pkg`, `--group`, `--stale`, `--with-deps`, `--keep-sandbox`). |
| `fstools pkg verify` | Validate package directory layout, manifest syntax, and dependency integrity (`--all` or single package). |
| `fstools pkg info` | Inspect parsed metadata and dependencies for a package. |
| `fstools pkg list` | List available package groups or packages within a group (`--json` emits manifests merged with built tarball metadata). |
| `fstools pkg create` | Scaffold a new package directory (`package.manifest` + `package.justfile`). |
| `fstools pkg convert` | Convert an Arch Linux `PKGBUILD` into Freeside manifest/justfile format. |
| `fstools pkg checksum` | Fetch a source URL or local tarball and compute its SHA-256 checksum. |
| `fstools pkg logs` | Extract compiler/linker error context and trailing lines from the latest build log. |
| `fstools pkg audit` | Audit packages for CVEs via Grype SBOM scanning (`[security].cpe`, supported PURLs, `[security].ignore_cves`, `skip_audit`), report explicit scan coverage (`scanned`/`unscanned`/`skipped`), and detect missing checksums (`FSTOOLS_GRYPE_BIN` overrides binary path). |
| `fstools pkg init-meta` | Seed `build/meta/packages-info.toml` from existing compiled tarballs. |

### Sandbox, Initrd & Live ISO

```bash
fstools sandbox build              # Assemble build/sandbox-root.tgz from compiled base/builder packages
fstools initrd build               # Build compressed initramfs archive from compiled packages
fstools initrd list <archive>      # Inspect entries inside a compressed newc CPIO initramfs
fstools image build                # Assemble bootable Stage 1 Live ISO image
```

---

## Boundary with `rig` and `straylight`

* **`rig` → `fstools`:** Developers normally invoke `rig status`, `rig plan`, and `rig build` from the workspace root. `rig` coordinates host tool builds (`straylight`, `fstools`, `installer`) and delegates package, sandbox, and Live ISO execution to `fstools`.
* **`fstools` → `straylight`:** `fstools` builds offline artifacts (package tarballs, sandboxes, initrds, Live ISOs) on the build host. `straylight` / `straylightd` handles online runtime package installation, 3-way Merkle synchronization, and atomic Btrfs generations on a running Freeside system.

## Related Documentation

* [Building Live Images](../guides/live_image_build.md)
* [Customizing the Initrd](../guides/customizing_initrd.md)
* [Bootstrapping & Sandbox](bootstrapping_sandbox.md)
* [Rig Architecture & Specification](rig.md)
