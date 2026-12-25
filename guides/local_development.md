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
├── wintermute/                  # git@github.com:freeside-os/wintermute.git
│                                # Autonomous agentic development and packaging harness
└── bootstrap/                   # git@github.com:freeside-os/bootstrap.git (optional: --include-bootstrap)
                                 # Stage 0/1 compilation engine, Docker build envs, sandbox packaging
```

### Host Requirements

Your local development machine must satisfy the following:
*   **Operating System:** Linux (Arch Linux is recommended)
*   **Privileges:** Sudo/root access (required for container sandboxing via `systemd-nspawn`)
*   **Required Packages:** `just` (>= 1.51.0), `uv`, `systemd` (with `systemd-nspawn`), `curl`, `tar`, `docker` (optional, for Stage 0 build)

---

## 2. Compilation Workflows

### A. Building the Bootstrapping Sandbox

Freeside OS bootstrapping is a two-stage process:

1.  **Stage 0: Alpine Host Sandbox (One-time Setup)**
    To build the initial musl-based compiler sandbox core inside a Docker container, execute:
    ```bash
    just bootstrap::build-sandbox
    ```
    This command runs Stage 0 Alpine host container assembly and packages the results to `build/bootstrap/sandbox-root.tgz`.

2.  **Stage 0 to Stage 1 Promotion (Manual Step)**
    Since Straylight expects the sandbox core at the root of the builder output, manually copy the sandbox tarball:
    ```bash
    cp build/bootstrap/sandbox-root.tgz build/sandbox-root.tgz
    ```

3.  **Stage 1: Pure Sandbox Recompilation & Assembly**
    Once the `base` and `builder` package groups are compiled inside the isolated Freeside sandbox (`rig build --pkg-group base` and `rig build --pkg-group builder`), assemble the pure `build/sandbox-root.tgz` archive using `rig`:
    ```bash
    rig build sandbox
    ```

### B. Compiling Host Tools & Running CI

`rig` orchestrates host-tool compilation, staleness tracking, and cross-repo verification (see [Rig Architecture & Specification](../specifications/rig.md)):

*   **Check Workspace Freshness:**
    ```bash
    rig status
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

You can use the local `straylight` binary to build packages. The CLI requires three environment variables to define its locations:

*   `STRAYLIGHT_PACKAGES_ROOT`: Location of the package source directory (e.g. `$(pwd)/packages`).
*   `STRAYLIGHT_BUILDER_ROOT`: Location of the build sandbox and staging workspace (e.g. `$(pwd)/build`).
*   `STRAYLIGHT_BUILDER_OUTPUT_ROOT`: Location where compiled tarballs are written (e.g. `$(pwd)/build/packages`).

1.  Run the build command using `sudo -E` to preserve these variables:
    ```bash
    STRAYLIGHT_PACKAGES_ROOT="$(pwd)/packages" \
    STRAYLIGHT_BUILDER_ROOT="$(pwd)/build" \
    STRAYLIGHT_BUILDER_OUTPUT_ROOT="$(pwd)/build/packages" \
    sudo -E build/straylight build --pkg <package-name>
    ```
2.  **What happens under the hood:**
    *   Straylight checks for an extracted sandbox under `STRAYLIGHT_BUILDER_ROOT/sandbox/`.
    *   If missing, it locates `sandbox-root.tgz` and extracts it.
    *   It mounts the sandbox container, binds the package source folder and builder workspaces, and executes the compilation targets.
    *   Completed package outputs are compiled and written directly into `STRAYLIGHT_BUILDER_OUTPUT_ROOT`.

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

To clean temporary workspaces, Cargo build outputs, and transient build sandboxes:
```bash
rig clean tools
```

To preview what would be deleted before cleaning, or purge compiled packages / Live ISO:
```bash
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
