---
layout: default
title: Local Development
parent: Developer Guides
nav_order: 1
description: Set up your local development workspace, bootstrapping sandbox, and package recipes.
---

# Freeside OS: Local Development Guide

This guide describes how to set up your local development workspace, build the bootstrapping compiler sandbox, develop package recipes, compile them locally, and test the operating system states.

---

## 1. Multi-Repository Workspace Architecture

To decouple release cycles, isolate toolchains, and organize dependencies, Freeside's codebase is divided into separate sub-repositories under the `freeside-os` GitHub organization, coordinated from a single local workspace (`rig utils workspace init` automates cloning, and `mise` auto-syncs tool virtual environments on entry):

```text
freeside/ (Workspace Root)
├── .github/                     # git@github.com:freeside-os/.github.git
│                                # Organization profile README and reusable CI workflows
├── docs/                        # git@github.com:freeside-os/docs.git
│                                # System specifications, packaging guides, reference schemas, and FLIPs
├── fstools/                     # git@github.com:freeside-os/fstools.git
│                                # Python builder/developer CLI (pkg, initrd, image, sandbox) packaged via PEX
├── installer/                   # git@github.com:freeside-os/installer.git
│                                # Interactive Textual TUI system installer (freeside-install)
├── packages/                    # git@github.com:freeside-os/packages.git
│                                # User-space and system declarative package manifests and recipes
├── rig/                         # Workspace DAG build/dev conductor, freshness tracker, and QEMU runner
├── straylight/                  # git@github.com:freeside-os/straylight.git
│                                # Rust CLI client, compilation daemon (straylightd), and state sync orchestrator
├── system/                      # System profile definitions (system/profiles.toml)
├── website/                     # Public landing site (freeside-os.github.io)
├── wintermute/                  # git@github.com:freeside-os/wintermute.git
│                                # Autonomous agentic development and packaging harness
├── freeside.toml                # Committed workspace defaults (override via gitignored freeside.local.toml)
├── .mise.toml                   # Toolchain versions & auto-sync enter hooks
└── bootstrap/                   # git@github.com:freeside-os/bootstrap.git (optional: --include-bootstrap)
                                 # Stage 0/1 compilation engine, Docker build envs, sandbox packaging
```

### Host Requirements

Your local development machine must satisfy the following:
*   **Operating System:** Linux (Arch Linux or Freeside OS with the `dev` profile)
*   **Privileges:** `run0` / polkit access (systemd — `rig` uses `run0` for privilege elevation on both Arch and Freeside; `sudo` is not required or installed on Freeside)
*   **Required Packages:** `mise` (recommended — manages `python`, `uv`, `just`, and `rust`), `systemd` (with `systemd-nspawn` and `run0`), `curl`, `tar`
*   **Optional / Feature-Specific Packages:** `dosfstools`, `mtools`, `squashfs-tools`, `libisoburn` (`xorriso`) for Live ISO builds; `qemu-full` (`qemu-system-x86_64`, `qemu-img`) + `edk2-ovmf` for VM runs; `grype` for `rig utils pkg audit`; `docker` for Stage 0 bootstrap builds

### Quick Start

1.  **Clone the workspace root and enter it:**
    ```bash
    git clone git@github.com:freeside-os/freeside.git
    cd freeside
    ```
2.  **Activate `mise` in your shell** (for `fish`, follow the [mise fish setup](https://mise.jdx.dev/shell-setup.html#fish)) and install the toolchain:
    ```bash
    mise install
    ```
    Entering the directory runs `.mise.toml`'s enter hook, which auto-syncs `rig/.venv` and `wintermute/.venv`. On `musl` hosts (including Freeside) where `musl-clang` is absent, the hook automatically sets `CC=clang` (or `cc`) so Python C extensions build cleanly from source.
3.  **Bootstrap sub-repositories and build directories:**
    ```bash
    rig utils workspace init
    ```
    This clones all configured sub-repos and creates `build/` and `build/packages/`. Pass `--include-bootstrap` if you also need the optional `bootstrap` repo.
4.  **Optional — customize local build scope (`freeside.local.toml`):**
    Not every dev machine needs to build every package group or the Live ISO. Create a gitignored `freeside.local.toml`:
    ```toml
    [workspace]
    exclude_groups = ["server", "extra"]

    [live]
    skip_live_iso = true
    ```
    Setting `skip_live_iso = true` implicitly adds `live-image` to excluded groups in both `rig status` and `rig build` (you can still override on the CLI with `--no-skip-live-iso` or target `rig build live-iso` / `rig build --group <group>` directly).
5.  **Configure the compiler sandbox:**
    *   **`tarball` mode (default):** Place a prebuilt sandbox tarball at `build/sandbox-root.tgz` (or copy from `sandbox/` / run Stage 0 bootstrap; see [Building the Bootstrapping Sandbox](#a-building-the-bootstrapping-sandbox) below).
    *   **`packages` mode:** Set `[sandbox] mode = "packages"` (optionally `fetch_missing = true` with a repository URL) in `freeside.local.toml` to assemble the sandbox directly from compiled `base` + `builder` tarballs without packing `sandbox-root.tgz`.
6.  **Check status and build:**
    ```bash
    rig status              # Fetches repos, shows per-group package status (add -v for full lists)
    rig build               # Builds host tools, sandbox, core/live packages, and Live ISO (respects freeside.local.toml)
    rig build --outdated    # Rebuilds all stale/missing packages across non-excluded groups (including server/extra)
    ```

---

## 2. Compilation Workflows

### A. Building the Bootstrapping Sandbox

Freeside OS bootstrapping is a two-stage process:

1.  **Stage 0: Alpine Host Sandbox (One-time Setup)**
    Clone the optional `bootstrap/` repository (`rig utils workspace init --include-bootstrap`) and run its Docker build/assembly pipeline to compile the initial musl-based `base` and `builder` packages into `build/bootstrap/sandbox-root.tgz`. (See [Bootstrapping & Sandbox Specification](../specifications/bootstrapping_sandbox.md) for details.)

2.  **Stage 0 to Stage 1 Promotion (Manual Step)**
    Since Straylight expects the sandbox core at the root of the builder output, manually copy the sandbox tarball:
    ```bash
    cp build/bootstrap/sandbox-root.tgz build/sandbox-root.tgz
    ```

3.  **Stage 1: Pure Sandbox Recompilation & Assembly**
    Once the `base` and `builder` package groups are compiled inside the isolated Freeside sandbox (`rig build --group base` and `rig build --group builder`), assemble the pure `build/sandbox-root.tgz` archive using `rig`:
    ```bash
    rig build sandbox
    ```

### B. Compiling Host Tools & Running CI

`rig` orchestrates host-tool compilation, staleness tracking, and cross-repo verification (see [Rig Architecture & Specification](../specifications/rig.md)):

*   **Check Workspace Freshness:**
    ```bash
    rig status              # Add -v to expand stale/missing packages and dirty file lists
    ```
*   **Straylight CLI (`build/straylight` & synced source tarball):**
    ```bash
    rig build straylight
    ```
*   **Fstools ZipApp (`build/fstools` & synced to `packages/fstools/`):**
    ```bash
    rig build fstools
    ```
*   **Installer ZipApp (`build/freeside-install` & synced to `packages/freeside-installer/`):**
    ```bash
    rig build installer
    ```
*   **Preview Any Rebuild Plan Without Executing:**
    ```bash
    rig build live-iso --dry-run
    ```
*   **Run Lint, Tests, or Full CI Across All Repos:**
    ```bash
    rig lint
    rig test
    rig ci
    ```
*   **Open an Interactive Sandbox Shell:**
    ```bash
    rig shell
    ```

### C. Compiling Packages Locally

You can use `rig build --pkg <package-name>` (recommended) or invoke the local `straylight` binary directly. The CLI requires three environment variables to define its locations:

*   `STRAYLIGHT_PACKAGES_ROOT`: Location of the package source directory (e.g. `$(pwd)/packages`).
*   `STRAYLIGHT_BUILDER_ROOT`: Location of the build sandbox and staging workspace (e.g. `$(pwd)/build`).
*   `STRAYLIGHT_BUILDER_OUTPUT_ROOT`: Location where compiled tarballs are written (e.g. `$(pwd)/build/packages`).

1.  Run the build command using `run0 --setenv=...` to preserve these variables:
    ```bash
    run0 \
      --setenv=STRAYLIGHT_PACKAGES_ROOT="$(pwd)/packages" \
      --setenv=STRAYLIGHT_BUILDER_ROOT="$(pwd)/build" \
      --setenv=STRAYLIGHT_BUILDER_OUTPUT_ROOT="$(pwd)/build/packages" \
      -- build/straylight pkg build --pkg <package-name>
    ```
2.  **What happens under the hood:**
    *   Straylight checks for an extracted sandbox under `STRAYLIGHT_BUILDER_ROOT/sandbox/`.
    *   If missing, it initializes the sandbox according to the active sandbox mode: extracting `sandbox-root.tgz` (`tarball` mode) or unpacking `base` + `builder` tarballs in parallel (`packages` mode, optionally fetching missing tarballs when `fetch_missing = true`).
    *   It injects the host `build/fstools` PEX into `sandbox/usr/bin/fstools`, launches `systemd-nspawn` with read-only recipe mounts and disk-backed `meta`/`logs`/`workspace` binds, and executes `fstools pkg build` inside the container.
    *   Completed package tarballs are written directly into `STRAYLIGHT_BUILDER_OUTPUT_ROOT`.

### D. Running the Wintermute AI Agent

To use Wintermute from the workspace root, copy [.env-example](https://github.com/freeside-os/freeside/blob/main/.env-example) to `.env` at the root directory, add your `GEMINI_API_KEY` (or configure Vertex AI / local models in [wintermute.toml](https://github.com/freeside-os/wintermute/blob/main/wintermute.toml)), and run:
```bash
cp .env-example .env
wintermute chat
wintermute exec "Patch CVE in zlib" --domain packages --target zlib
```
See the [Wintermute Platform Guide](wintermute.md) for full CLI options, REPL slash commands, and pipeline details.


---

## 3. Maintenance & Clean Operations

To clean host project build directories (`target/`, `.venv/`, `.pytest_cache/`, `dist/`) and `build/meta/host-tools-info.toml`:
```bash
rig clean tools
```

To clean extracted sandbox directories or orphaned/old-version package tarballs, previewing first with `--dry-run`:
```bash
rig clean sandbox --dry-run
rig clean packages --old --dry-run
rig clean live --dry-run
rig clean live
```

---

## 4. Boot Emulation & VM Verification

To build and boot the live system image in a QEMU virtual machine:
1.  Ensure you have `qemu-system-x86_64` and `edk2-ovmf` (UEFI firmware) installed on your development machine.
2.  Build the live ISO:
    ```bash
    rig build live-iso
    ```
3.  Boot the ISO in QEMU:
    ```bash
    rig run
    ```
4.  This validates that OverlayFS mounts correctly, the `/usr` filesystem is read-only, and systemd reaches `multi-user.target` with zero failures.

For more details on the live image architecture and boot process, see the [Live Image Build & Boot Guide](live_image_build.md).
