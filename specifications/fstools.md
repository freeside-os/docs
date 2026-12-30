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
| `cli.py` | Root `fstools` Click CLI entrypoint (supports `--simple` plain output) and unified `fstools status` freshness reporter. |
| `pkg.py` | `package.manifest` parsing, topological dependency/reverse-dependency sorting, cycle detection, in-sandbox package builds, and `meta/files.toml` + `meta/build.toml` generation. |
| `pkg_parser.py` | Arch Linux `PKGBUILD` converter (`fstools pkg convert`). |
| `audit.py` | Grype CycloneDX 1.5 SBOM CVE scanning and missing-checksum auditing (`fstools pkg audit`, `fstools pkg sbom`). |
| `upstream.py` | Parallel upstream version checker (`[upstream]` overrides, GitHub, PyPI, GitLab, directory-index scraping, and Anitya fallback). |
| `staging.py` | Inode-preserving `$DESTDIR` staging (hardlinks, symlinks, permissions, and timestamps). |
| `strip.py` | Centralized ELF binary stripping (`ET_EXEC`, `ET_DYN`, and `.ko` modules) with hardlink preservation and mode restoration. |
| `build_meta.py` | Artifact staleness and freshness evaluation across packages, compiler sandbox, and Live ISO (`UP-TO-DATE`, `STALE`, `MISSING`), plus `meta/build.toml` provenance. |
| `sandbox.py` | Pure Stage 1 musl compiler sandbox assembly (`build/sandbox-root.tgz`) from compiled `base` and `builder` packages. |
| `initrd.py` | Compressed `newc` CPIO initramfs generation and archive inspection. |
| `image.py` | Bootable Live ISO assembly (SquashFS rootfs, dual-initrd staging, UEFI FAT16 boot layout). |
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
| `fstools pkg build` | Compile and package target(s) **inside** the sandbox container launched by `straylight pkg build` (`--pkg`, `--group`, `--dependents`, `--stale`, `--with-deps`, `--keep-all-logs`). |
| `fstools pkg verify` | Validate package directory layout, manifest syntax, and dependency integrity (`--all` or single package). |
| `fstools pkg info` | Inspect parsed metadata, recipe path, and dependencies for a package. |
| `fstools pkg list` | List available package groups (`--groups`) or packages within a group (`--json` emits manifests merged with built tarball metadata). |
| `fstools pkg create` | Scaffold a new package directory (`package.manifest` + `package.justfile`). |
| `fstools pkg convert` | Convert an Arch Linux `PKGBUILD` into Freeside manifest/justfile format. |
| `fstools pkg checksum` | Fetch a source URL or local tarball and compute its SHA-256 checksum (`--insecure` skips TLS verification). |
| `fstools pkg logs` | Extract compiler/linker error context and trailing lines from the latest build log. |
| `fstools pkg check-updates` | Check upstream releases in parallel (`[PKGNAMES]...`, `--group`, `--all`, `--json`, `--timeout`, `--workers`, `--include-prereleases`, `--ignore`). |
| `fstools pkg audit` | Audit packages for CVEs via Grype SBOM scanning (`[security].cpe`, supported PURLs, `[security].ignore_cves`, `skip_audit`), report explicit scan coverage (`scanned`/`unscanned`/`skipped`), and detect missing checksums (`FSTOOLS_GRYPE_BIN` overrides binary path). |
| `fstools pkg sbom` | Generate a CycloneDX 1.5 JSON SBOM for a package, group, or all packages (`[PKGNAME]`, `--group`, `--output`). |
| `fstools pkg init-meta` | Seed `build/meta/packages-info.toml` from existing compiled tarballs (`--force` overwrites existing entries). |

### Sandbox, Initrd & Live ISO

```bash
fstools sandbox build [--output PATH] [--allow-stale]                # Assemble build/sandbox-root.tgz from base/builder packages
fstools initrd build [--packages-dir DIR] [--output PATH] [--work-dir DIR] # Build compressed initramfs archive
fstools initrd list <archive>                                        # Inspect entries inside a compressed newc CPIO initramfs
fstools image build [--packages-dir DIR] [--build-dir DIR] [--output PATH] [--groups G] [--allow-stale] # Assemble Live ISO
```

---

## Boundary with `rig` and `straylight`

* **`rig` → `straylight` & `fstools`:** Developers normally invoke `rig status`, `rig build --dry-run`, and `rig build` from the workspace root. `rig` coordinates host tool builds (`straylight`, `fstools`, `installer`), delegates sandboxed package builds to `straylight pkg build` (which launches `systemd-nspawn` and runs `fstools pkg build` inside the container), and calls `fstools` directly for sandbox/Live ISO assembly and authoring helpers.
* **`fstools` → `straylight`:** `fstools` builds offline artifacts (package tarballs, sandboxes, initrds, Live ISOs) and provides staleness/audit/update primitives. `straylight` / `straylightd` handles `systemd-nspawn` container execution, online runtime package installation, 3-way Merkle synchronization, and atomic Btrfs generations on a running Freeside system.

## Related Documentation

* [Building Live Images](../guides/live_image_build.md)
* [Customizing the Initrd](../guides/customizing_initrd.md)
* [Bootstrapping & Sandbox](bootstrapping_sandbox.md)
* [Rig Architecture & Specification](rig.md)
