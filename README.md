# Freeside OS Documentation Index

Welcome to the central documentation repository for **Freeside OS**—a next-generation, independent Linux distribution engineered for resilience, absolute predictability, and zero-maintenance overhead.

Browse the published documentation site at **[https://freeside-os.github.io/docs/](https://freeside-os.github.io/docs/)**, or start from [index.md](index.md). This repository (`docs`) is the single source of truth for the system's architectural blueprints, development workflows, packaging guidelines, and data contract schemas.

---

## 1. Project Repository Index

Freeside OS is structured using a multi-repository workspace layout:

*   **Workspace (`freeside`)**: The parent workspace root (`git@github.com:freeside-os/freeside.git`) hosts `rig` (the workspace conductor) and mounts sub-repositories.
*   **[bootstrap](https://github.com/freeside-os/bootstrap)**: Stage 0 and Stage 1 bootstrap engine and sandboxing system.
    *   *Remote*: `git@github.com:freeside-os/bootstrap.git`
*   **[packages](https://github.com/freeside-os/packages)**: Declarative package recipes (`package.manifest` & `package.justfile`) and build scripts.
    *   *Remote*: `git@github.com:freeside-os/packages.git`
*   **[straylight](https://github.com/freeside-os/straylight)**: Custom package manager CLI and system daemon (`straylightd`), written in Rust.
    *   *Remote*: `git@github.com:freeside-os/straylight.git`
*   **[fstools](https://github.com/freeside-os/fstools)**: Developer and builder tools CLI (`pkg`, `initrd`, `image`, `sandbox`), written in Python and packaged as a PEX zipapp.
    *   *Remote*: `git@github.com:freeside-os/fstools.git`
*   **[installer](https://github.com/freeside-os/installer)**: Declarative interactive TUI system installer (`freeside-install`), written in Python (`textual`) and packaged as a PEX zipapp.
    *   *Remote*: `git@github.com:freeside-os/installer.git`
*   **[wintermute](https://github.com/freeside-os/wintermute)**: Autonomous agentic development platform and packaging harness for Freeside OS.
    *   *Remote*: `git@github.com:freeside-os/wintermute.git`
*   **[docs](https://github.com/freeside-os/docs)**: System design specifications, guides, reference schemas, and FLIPs (this repository).
    *   *Remote*: `git@github.com:freeside-os/docs.git`

---

## 2. Documentation Directory Structure

The documentation is organized into **[Guides](guides/index.md)** (step-by-step developer manuals), **[Specifications](specifications/index.md)** (architectural rules), **[Reference](reference/index.md)** (schemas and profile catalogs), and **[FLIPs](flips/index.md)** (Freeside Linux Improvement Proposals).

### A. Guides
*   **[Local Development](guides/local_development.md)**: Explains workspace checkouts, compiling the bootstrap sandbox, building `straylight`, `fstools`, and `installer`, building packages locally, running subproject test suites, and booting in QEMU.
*   **[Packaging Guide](guides/packaging_guide.md)**: A developer's manual on how to write package metadata manifests (`package.manifest` in TOML) and build recipes (`package.justfile` using Just).
*   **[Building Live Images](guides/live_image_build.md)**: Details building the hybrid SquashFS Live ISO via `rig build live-iso` and booting/installing in QEMU (`rig run`, `rig run --installed`, `rig utils disk update-uki`).
*   **[Customizing the Initrd](guides/customizing_initrd.md)**: Explains how `fstools initrd` constructs hermetic CPIO archives and how to customize early boot packages and UKIs.
*   **[Wintermute AI Harness](guides/wintermute.md)**: Operational guide for configuring `.env`, running interactive REPL (`wintermute chat`) and non-interactive `exec` workflows, and inspecting pipelines, pricing, and hybrid memory.

### B. Specifications
*   **[Rig Architecture & Specification](specifications/rig.md)**: Specifies the `rig -> straylight | fstools -> just` tool boundaries, `rig` internal architecture, extension cookbooks, SDLC integration, and `rig mcp`.
*   **[System Architecture](specifications/system_architecture.md)**: Details the filesystem layout, Btrfs subvolumes, OverlayFS overlays, UKI boot protocol, and the transactional Btrfs update and rollback mechanics.
*   **[Bootstrapping & Sandbox](specifications/bootstrapping_sandbox.md)**: Outlines Stage 0/1 compilation phases, topological sorting of packages inside Docker Alpine, host rootfs assembly (`fstools sandbox build`), and Straylight container execution.
*   **[Package Management](specifications/package_management.md)**: Specifies the Straylight CLI/Daemon model, Unix socket peer authorization, differential package installation (`straylight install-pkg`), the ingestion pipeline, and the Wintermute curator test loop.
*   **[Simstim Architecture](specifications/simstim_architecture.md)**: Specifies the declarative developer workstation subsystem, directory-based configuration (`.simstim`), Btrfs-backed snapshot lifecycle phases, host-guest UID/GID mapping, PTY terminal multiplexing, graphics/GPU forwarding, and nested rootless container virtualization.
*   **[Wintermute Architecture](specifications/wintermute_architecture.md)**: Specifies Wintermute's core concepts (`Session`/`Task`, `WorkUnit`, `SubagentRun`), hub-and-spoke agent organization, DAG orchestration, separate Session/WorkUnit state machines, stage-gate pipelines, `rig_*` tool synthesis, and supporting subsystems.

### C. Reference
*   **[Profiles Registry](reference/profiles_registry.md)**: Maps profile inheritance (`bootstrap` -> `builder` -> `server` -> `desktop`) and catalog lists of packages per group.
*   **[File Schemas](reference/file_schemas.md)**: Standard schemas for manifests (`package.manifest`, `packages.toml`, `tree.toml`, `channel.toml`, `trees/<tree_hash>.toml`, and `files.toml`).

### D. FLIPs
*   **[FLIP-0002: UEFI Secure Boot](flips/FLIP-0002-secure-boot-generation-rollback.md)** *(Deferred)*: Full Secure Boot roadmap — Freeside PK/KEK/db keys (no `shim`), upstream-signed UKIs & `LoaderEntrySelected` rollback, `/boot/loader/addons/*.addon.efi` + opt-in `local.addon.efi` cmdline model, and signed TPM2 PCR 11 policy.
*   **[FLIP-0001: Discoverable Partitions Specification (DPS)](flips/FLIP-0001-discoverable-partitions-spec.md)**: Zero-config early boot using systemd GPT auto-discovery (`root=gpt-auto`) and `@rootfs_gen0` default Btrfs subvolumes.
*   **[FLIP-0000: Proposal Template](flips/FLIP-0000-template.md)**: Standard template for Freeside enhancement proposals.
