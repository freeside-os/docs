# Freeside OS Documentation Index

Welcome to the central documentation repository for **Freeside OS**—an independent, immutable Linux distribution engineered for resilience, atomic Btrfs generations, and reproducible sandboxed builds.

Browse the published documentation site at **[https://freeside-os.github.io/docs/](https://freeside-os.github.io/docs/)**, or start from [index.md](index.md). This repository (`docs`) is the single source of truth for the system's architectural blueprints, development workflows, packaging guidelines, data contract schemas, known limitations, and design proposals (FLIPs).

---

## 1. Project Repository Index

Freeside OS is structured using a multi-repository workspace layout:

*   **Workspace (`freeside`)**: The parent workspace root (`git@github.com:freeside-os/freeside.git`) hosts `rig` (the workspace conductor), `system/profiles.toml`, and `freeside.toml`, and mounts sub-repositories.
*   **[.github](https://github.com/freeside-os/.github)**: Organization profile and reusable CI workflows (`freeside-os/.github/actions/rig`).
*   **[packages](https://github.com/freeside-os/packages)**: Declarative package recipes (`package.manifest` & `package.justfile`) and build scripts.
*   **[straylight](https://github.com/freeside-os/straylight)**: Custom package manager CLI (`straylight`), Varlink daemon (`straylightd`), and signed registry (`straylight-registry`), written in Rust.
*   **[fstools](https://github.com/freeside-os/fstools)**: Developer and builder tools CLI (`pkg`, `initrd`, `image`, `sandbox`), written in Python and packaged as a PEX zipapp.
*   **[installer](https://github.com/freeside-os/installer)**: Declarative interactive TUI system installer (`freeside-install`), written in Python (`textual`) and packaged as a PEX zipapp.
*   **[wintermute](https://github.com/freeside-os/wintermute)**: Autonomous agentic development platform and packaging harness for Freeside OS.
*   **[website](https://github.com/freeside-os/freeside-os.github.io)**: Static landing site published at [https://freeside-os.github.io/](https://freeside-os.github.io/).
*   **[docs](https://github.com/freeside-os/docs)**: System design specifications, guides, reference schemas, and FLIPs (this repository).
*   **[bootstrap](https://github.com/freeside-os/bootstrap)** *(optional — `--include-bootstrap`)*: Stage 0 Alpine Docker bootstrap engine for initial sandbox generation.

---

## 2. Documentation Directory Structure

The documentation is organized into **[Using Freeside](user-guide/index.md)**, **[Developer Guides](guides/index.md)**, **[Specifications](specifications/index.md)**, **[Reference](reference/index.md)**, and **[FLIPs](flips/index.md)**.

### A. Using Freeside
*   **[Using Freeside](user-guide/index.md)**: Early-alpha end-user status, developer/tester pointers for QEMU or SSD evaluation, and planned user guides.

### B. Developer Guides
*   **[Local Development](guides/local_development.md)**: Workspace setup (`mise`, `run0`, `rig`), compiler sandbox modes (`tarball` / `packages`), building `straylight`/`fstools`/`installer`, local package compilation, CI, and QEMU verification.
*   **[Packaging Guide](guides/packaging_guide.md)**: How to write `package.manifest` (TOML) and `package.justfile` recipes, configure `[upstream]` and `[security]` metadata, and use `rig utils pkg` helpers.
*   **[Building Live Images](guides/live_image_build.md)**: Building the hybrid SquashFS Live ISO via `rig build live-iso` and booting/installing in QEMU (`rig run`, `rig run --installed`, `rig utils disk update-uki`).
*   **[Customizing the Initrd](guides/customizing_initrd.md)**: How `fstools initrd` constructs CPIO initramfs archives and how to re-assemble custom Unified Kernel Images (UKIs) with `ukify`.
*   **[Wintermute AI Harness](guides/wintermute.md)**: Operational guide for configuring `.env`, running the CLI/REPL (`wintermute chat`, `exec`, `sessions`, `packages`) and Web Mission Control (`wintermute ui`), and inspecting pipelines, pricing, and hybrid memory.

### C. Specifications
*   **[System Architecture](specifications/system_architecture.md)**: Filesystem layout, Btrfs `@rootfs_*`/`@var`/`@home` subvolumes, `/etc` OverlayFS, UKI boot protocol, Stage 1 installation, and atomic `straylight sync` / rollback flow.
*   **[Bootstrapping & Sandbox](specifications/bootstrapping_sandbox.md)**: Stage 0/1/2 self-hosting compilation phases, sandbox modes (`tarball` and `packages`), and `systemd-nspawn` isolation.
*   **[Package Management](specifications/package_management.md)**: `straylight` CLI, socket-activated `straylightd` Varlink daemon, Polkit + `SO_PEERCRED` auth, single-pass extraction/v2 ledger, 3-way Merkle sync, and WAL crash recovery.
*   **[fstools Builder Toolkit](specifications/fstools.md)**: Module architecture and CLI reference for `fstools` (`pkg`, `sandbox`, `initrd`, `image`, SBOM/Grype CVE auditing, and upstream update checking).
*   **[Rig Architecture & Specification](specifications/rig.md)**: `rig -> straylight | fstools -> just` tool boundaries, internal DAG planner, extension cookbooks, unified CI, and `rig mcp`.
*   **[Wintermute Architecture](specifications/wintermute_architecture.md)**: Conceptual model (`Session`/`Task`, `WorkUnit`, `SubagentRun`), hub-and-spoke agent roles, DAG orchestration, stage-gate pipelines, `rig_*` tool synthesis, and supporting subsystems.
*   **[Future Specifications](specifications/future.md)**: Forward-looking post-launch designs, including **[Simstim Architecture](specifications/simstim_architecture.md)** (declarative containerized developer workstations).

### D. Reference
*   **[Profiles Registry](reference/profiles_registry.md)**: System profile inheritance (`core` → `server` → `dev`, plus planned `desktop`) and the complete 107-package inventory across all groups.
*   **[File Schemas](reference/file_schemas.md)**: Authoritative TOML and TSV schemas (`package.manifest`, `packages.toml`, `repos.toml`, `straylight.toml`, `state.toml`, `head.toml`, `trees/<hash>.toml`, `meta/build.toml`, `meta/files.toml`, `sync-state.toml`, v2 `db/<pkg>.files` ledgers, triggers, and auxiliary state files).
*   **[Visual Identity Guide](reference/visual_identity.md)**: Sliced Monolith Spindle brand mark, Deep Space Navy + cyan-to-magenta color tokens, typography, and cross-site styling conventions.
*   **[Known Limitations](reference/known_limitations.md)**: Transparent inventory of current early-alpha gaps, known bugs, missing packages/features, and deferred roadmap items.

### E. FLIPs
*   **[FLIPs Index](flips/index.md)**: Live table of all Freeside Linux Improvement Proposals.
*   **[FLIP-0001: Discoverable Partitions](flips/FLIP-0001-discoverable-partitions-spec.md)** *(Implemented)*: Zero-config early boot using systemd GPT auto-discovery (`root=gpt-auto`) and `@rootfs_gen0` default Btrfs subvolumes.
*   **[FLIP-0002: UEFI Secure Boot](flips/FLIP-0002-secure-boot-generation-rollback.md)** *(Deferred — Phase 1 Implemented)*: Direct `systemd-boot` with Freeside PK/KEK/db keys, upstream-signed UKIs & `LoaderEntrySelected` rollback, global `.addon.efi` catalog, and signed TPM2 PCR 11 policy.
*   **[FLIP-0003: Multi-Repo Publishing](flips/FLIP-0003-multi-repo-and-publishing.md)** *(Implemented)*: Rolling-release branches, content-addressed `objects/tgz/`, Ed25519 PR attestations, and `straylight-registry`.
*   **[FLIP-0004: GCP Registry Hosting & Distribution](flips/FLIP-0004-gcp-registry-hosting.md)** *(Proposed)*: Public-read GCS distribution, split Cloud Run control plane, Secret Manager key custody, and OpenTofu IaC.
*   **[FLIP-0005: Tree-Pinned Sandbox Distribution](flips/FLIP-0005-tree-pinned-sandbox-distribution.md)** *(Proposed)*: Signed, tree-pinned `sandbox.tgz` distribution and `rig sandbox pull` auto-onboarding.
*   **[FLIP-0000: Proposal Template](flips/FLIP-0000-template.md)**: Standard template for new Freeside proposals.
