---
layout: default
title: Profiles Registry
parent: Reference
nav_order: 1
description: System profile inheritance hierarchy and package group catalogs.
---

# Freeside OS: System Profiles & Package Registry

> [!NOTE]
> **Implementation Status:** System profile inheritance is defined in `system/profiles.toml` (`core` → `server` → `dev`) and resolved into `trees/<tree_hash>.toml` by `straylight-registry generate`. A post-launch `desktop` Wayland profile is planned.

System profiles represent curated package collection baselines. Profiles are configured compositionally in `system/profiles.toml`, and then compiled and flattened directly into each upstream tree manifest (`trees/<tree_hash>.toml`) with all transitive runtime dependencies expanded.

---

## 1. Profile Inheritance & Dependency Flow

Freeside minimizes composition bloat by passing packages down a single inheritance chain:

```mermaid
flowchart TD
    core["core (base + system)"] --> server["server (+ server group)"]
    server --> dev["dev (+ llvm, mise)"]
    server -. "Post-Launch" .-> desktop["desktop (Wayland)"]
```

---

## 2. Release Repository Generation (`straylight-registry generate`)

During release metadata generation (`straylight/src/repository/publish.rs`):
1. Parses `system/profiles.toml`.
2. Resolves inheritance chains (`core` → `server` → `dev`) with cycle detection, expanding package `groups` + explicit `packages` + transitive **runtime** dependencies (never build-only dependencies).
3. Indexes compiled `.tar.gz` packages into content-addressed `objects/tgz/<sha256>.tar.gz` (or overlays `--add-tarball` onto `--base-tree`) and computes a deterministic Merkle root (`<tree_hash>`).
4. Writes `branches/<branch>/head.toml` and `trees/<tree_hash>.toml` with pre-flattened `[profiles.<name>]` package lists.

---

## 3. Active Profiles Configuration: `system/profiles.toml`

```toml
[profiles.core]
description = "Minimal bootable Freeside OS core system"
groups = ["base", "system"]
packages = ["linux-modules"]

[profiles.server]
description = "Headless server with containers, shells, and network diagnostics"
inherits = "core"
groups = ["server"]
packages = []

[profiles.dev]
description = "Self-hosting Freeside development workstation"
inherits = "server"
groups = []
packages = ["llvm", "mise"]
```

---

## 4. Package Groups Registry (107 Packages)

Each package recipe declares a `group` inside `packages/<name>/package.manifest`. Valid groups are `base`, `builder`, `system`, `linux`, `server`, `desktop` *(planned, 0 packages)*, `extra`, and `live-image`.

Below is the current inventory of all **107 packages** sorted by package group.

### A. The `base` Group (26 packages)

The foundational packages, containing the core C library (`musl`), shells, core utilities, and standard encryption/network layers.

| Package Name | Version | Description |
| :--- | :--- | :--- |
| **`base-files`** | `1.1.0` | Freeside OS base filesystem layout, directory topologies, and core OverlayFS templates |
| **`bash`** | `5.3` | GNU Bourne Again Shell |
| **`ca-certificates`** | `2026.12.03` | Mozilla CA certificate bundle for TLS verification |
| **`curl`** | `8.24.0` | Command line tool and library for transferring data with URLs |
| **`diffutils`** | `3.12` | GNU diffutils utilities |
| **`dosfstools`** | `4.2` | DOS filesystem utilities |
| **`file`** | `5.48` | Fine Free File Command |
| **`findutils`** | `4.11.0` | GNU utilities to locate files |
| **`gawk`** | `5.4.2` | GNU awk text processing utility |
| **`git`** | `2.98.0` | Fast, scalable, distributed revision control system |
| **`grep`** | `3.12` | GNU grep utility |
| **`gzip`** | `1.15` | GNU compression utilities |
| **`libffi`** | `3.8.3` | Portable foreign function interface library |
| **`linux-headers`** | `7.4` | Linux kernel headers for userspace development |
| **`musl`** | `1.2.6` | musl C library (libc) implementation for Freeside |
| **`ncurses`** | `6.6` | System V-compatible terminal screen handling library |
| **`openssl`** | `4.1.1` | Secure Sockets Layer toolkit |
| **`pambase`** | `20260616-1` | Base PAM configuration for services |
| **`python3`** | `3.15.3` | Python Programming Language |
| **`readline`** | `8.3` | GNU readline library for interactive line editing |
| **`rsync`** | `3.5.2` | A fast, versatile, remote (and local) file-copying tool |
| **`sed`** | `4.10` | GNU stream editor |
| **`sqlite`** | `3.55.0` | Self-contained, serverless, zero-configuration SQL database engine |
| **`tar`** | `1.35` | GNU tape archiver |
| **`uutils-coreutils`** | `0.13.0` | Rust implementation of GNU coreutils |
| **`zlib`** | `1.4` | Compression library implementing the deflate compression method found in gzip and PKZIP |

### B. The `builder` Group (26 packages)

The compilation toolchain, compiler infrastructure, and auxiliary build helpers.

| Package Name | Version | Description |
| :--- | :--- | :--- |
| **`bison`** | `3.8.2` | GNU general-purpose parser generator |
| **`bzip2`** | `1.0.8` | High-quality data compressor |
| **`ccache`** | `4.14.4` | A fast compiler cache |
| **`cmake`** | `4.5.2` | Cross-platform, open-source build system |
| **`flex`** | `2.7.26` | Fast lexical analyzer generator |
| **`gcompat`** | `1.1.0` | The GNU C Library compatibility layer for musl |
| **`gettext`** | `1.0` | GNU internationalization utilities |
| **`gperf`** | `3.3` | Perfect hash function generator |
| **`just`** | `1.60.0` | Just a handy command runner |
| **`llvm`** | `23.1.8` | The LLVM Compiler Infrastructure (including Clang, LLD, Compiler-RT) |
| **`m4`** | `1.4.21` | GNU macro processor |
| **`make`** | `4.4.1` | GNU Make utility to maintain groups of programs |
| **`meson`** | `1.12.1` | High-productivity build system |
| **`ninja`** | `1.13.2` | Small build system with a focus on speed |
| **`patch`** | `2.8.1` | Apply a diff file to an original |
| **`patchelf`** | `0.19.3` | A utility for modifying ELF binaries' dynamic linker and rpath |
| **`perl`** | `5.45.5` | Practical Extraction and Report Language |
| **`pkgconf`** | `3.0.11` | Package compiler and linker configuration tool |
| **`python-jinja2`** | `3.1.6` | A very fast and expressive template engine |
| **`python-markupsafe`** | `3.0.4` | Safely add untrusted strings to HTML/XML markup |
| **`python-pyelftools`** | `0.33` | Python library for analyzing ELF files and DWARF debugging information |
| **`rust`** | `1.101.0` | The Rust Programming Language Compiler and Cargo |
| **`setuptools`** | `84.2.1` | Easily download, build, install, upgrade, and uninstall Python packages |
| **`unzip`** | `6.0-r3` | ZIP extraction utility |
| **`xz`** | `5.8.5` | LZMA compression utilities |
| **`zstd`** | `1.6.0` | Fast real-time compression algorithm |

### C. The `system` Group (35 packages)

System management utilities, core system daemons, service orchestration, Unified Kernel Image (UKI), kernel modules, and main system libraries.

| Package Name | Version | Description |
| :--- | :--- | :--- |
| **`bmon`** | `5.0` | A portable bandwidth monitor and rate estimator with multiple output modes |
| **`btrfs-progs`** | `7.3` | Btrfs filesystem utilities |
| **`cryptsetup`** | `2.8.9` | Userspace setup tool for transparent encryption of block devices using dm-crypt |
| **`dbus-broker`** | `37` | Linux D-Bus Message Broker - high-performance drop-in replacement |
| **`fish`** | `4.10.0` | A smart and user-friendly command line shell |
| **`freeside-units`** | `1.1.0` | Freeside OS system-level systemd units |
| **`fstools`** | `1.1.0` | Freeside Developer and Builder Tools |
| **`glib2`** | `2.88.4` | Low level core library |
| **`htop`** | `3.5.3` | An interactive process viewer |
| **`iwd`** | `3.12` | Internet Wireless Daemon |
| **`jq`** | `1.8.2` | Lightweight and flexible command-line JSON processor |
| **`json-c`** | `0.19-20260627` | A JSON implementation in C |
| **`kdb`** | `3.2.0` | A database connectivity and creation framework for various database vendors |
| **`kmod`** | `34.4` | Linux kernel module management tools and library |
| **`libarchive`** | `3.8.12` | Multi-format archive and compression library |
| **`libcap`** | `2.78` | POSIX 1003.1e capabilities library |
| **`libexpat`** | `2.11.0` | Stream-oriented XML parser library |
| **`libxcrypt`** | `4.5.2` | Extended crypt library for descrypt, md5crypt, bcrypt, and yescrypt |
| **`linux-modules`** | `7.4` | Driver modules for Mainline Linux Kernel |
| **`linux-uki`** | `7.4` | Unified Kernel Image (UKI) PE executable for Freeside boot |
| **`lvm2`** | `2.03.44` | Logical Volume Manager 2 utilities and Device Mapper library |
| **`musl-utils`** | `1.2.5` | Essential utilities associated with the musl C library |
| **`openssh`** | `10.6p2` | Portable OpenSSH implementation of the SSH protocol suite |
| **`pam`** | `1.7.4` | PAM (Pluggable Authentication Modules) library |
| **`polkit`** | `128` | Application development toolkit for controlling system-wide privileges |
| **`procps-ng`** | `4.0.8` | Utilities for monitoring your system and its processes |
| **`shadow`** | `0.6.0` | Memory-safe Rust reimplementation of Linux shadow-utils |
| **`strace`** | `7.4` | System call tracer for Linux |
| **`straylight`** | `1.1.0` | Straylight Package Manager CLI |
| **`systemd`** | `263` | System and Service Manager |
| **`tpm2-tools`** | `5.8` | Command line tools that provide access to a TPM 2.0 compatible device |
| **`tpm2-tss`** | `4.2.3` | Implementation of the TCG Trusted Platform Module 2.0 Software Stack (TSS2) |
| **`tzdata`** | `2026f` | Time Zone Database |
| **`util-linux`** | `2.42.4` | Miscellaneous system utilities for Linux |
| **`vim`** | `9.2.1600` | Improved vi-style text editor |

### D. The `linux` Group (9 packages)

Linux kernel builds, initramfs generation, and kernel-adjacent support libraries.

| Package Name | Version | Description |
| :--- | :--- | :--- |
| **`argp-standalone`** | `1.4.1` | Standalone argp library for systems lacking it in libc (like musl) |
| **`base-initramfs`** | `1.0.0` | Stateless generic initramfs CPIO archive for Freeside early-boot |
| **`bc`** | `1.08.2` | An arbitrary precision calculator language |
| **`elfutils`** | `0.197` | Handle ELF object files and DWARF debugging information |
| **`linux-kernel`** | `7.4` | Raw Mainline Linux Kernel image (vmlinuz) |
| **`linux-mainline`** | `7.4` | Pristine Mainline Linux Kernel build tree output |
| **`musl-fts`** | `1.2.7` | Implementation of fts(3) for musl libc |
| **`musl-obstack`** | `1.1` | Standalone obstack implementation for musl |
| **`python-pefile`** | `2024.8.26` | Python PE parsing module |

### E. The `live-image` Group (5 packages)

Tools and early-boot overlays for building bootable live ISO images and the Stage 1 installer.

| Package Name | Version | Description |
| :--- | :--- | :--- |
| **`freeside-installer`** | `1.0.0` | Freeside OS Stage 1 installer |
| **`live-initramfs`** | `1.0.0` | Micro initramfs overlay for Freeside Live ISO boot media |
| **`mtools`** | `4.0.50` | A collection of utilities to access MS-DOS disks |
| **`squashfs-tools`** | `4.7.5` | Tools for squashfs, a highly compressed read-only filesystem for Linux |
| **`xorriso`** | `1.5.8.pl02` | ISO 9660 Rock Ridge Filesystem Manipulator |

### F. The `server` Group (4 packages)

User-facing server utilities, container runtimes, and network diagnostic tools.

| Package Name | Version | Description |
| :--- | :--- | :--- |
| **`nmap`** | `7.993` | Network exploration and security auditing utility |
| **`podman`** | `6.2.1` | Daemonless container engine for developing, managing, and running OCI Containers |
| **`podman-docker`** | `6.2.1` | Emulate Docker CLI using Podman |
| **`socat`** | `1.8.1.3` | Multipurpose relay for bidirectional data transfer |

### G. The `extra` Group (2 packages)

Opt-in packages outside the base/system/server groups (note that `mise` is pulled into the `dev` profile explicitly).

| Package Name | Version | Description |
| :--- | :--- | :--- |
| **`mise`** | `2026.12.19` | Polyglot dev environment and tool-version manager |
| **`zsh`** | `5.9.3` | A very advanced and programmable command interpreter (shell) |
