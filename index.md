---
layout: default
title: Home
nav_order: 1
permalink: /
description: Architecture, specifications, guides, and design proposals for Freeside OS.
---

# Freeside OS Documentation

Freeside OS is an immutable, reproducible Linux distribution built from scratch with `musl` libc, `systemd`, atomic Btrfs generations, `/etc` OverlayFS, sandboxed package builds, and AI-assisted engineering workflows.

Looking for the high-level project overview? Visit [freeside-os.github.io](https://freeside-os.github.io/).

## Start Here

Choose a reading path based on what you are working on:

- **Exploring Freeside**: [Using Freeside (Alpha Status)](user-guide/index.md) → [Known Limitations](reference/known_limitations.md) → [Profiles Registry](reference/profiles_registry.md)
- **New Contributors**: [Local Development](guides/local_development.md) → [Packaging Guide](guides/packaging_guide.md) → [Building Live Images](guides/live_image_build.md)
- **System Architects**: [System Architecture](specifications/system_architecture.md) → [Bootstrapping & Sandbox](specifications/bootstrapping_sandbox.md) → [Package Management](specifications/package_management.md) → [fstools Builder Toolkit](specifications/fstools.md)
- **AI Automation**: [Wintermute AI Harness](guides/wintermute.md) → [Wintermute Architecture](specifications/wintermute_architecture.md)
- **Reference & Proposals**: [Profiles Registry](reference/profiles_registry.md), [File Schemas](reference/file_schemas.md), [Visual Identity Guide](reference/visual_identity.md), [Known Limitations](reference/known_limitations.md), [FLIPs](flips/index.md)

## Sections

| Section | Description |
| --- | --- |
| [Using Freeside](user-guide/index.md) | End-user status (early alpha / under development) and pointers for developers trying Freeside in QEMU or on SSD. |
| [Developer Guides](guides/index.md) | Hands-on contributor workflows for `rig`, packaging, Live ISO builds, initrd customization, and Wintermute. |
| [Specifications](specifications/index.md) | Core architecture blueprints (`system_architecture`, `straylight`, `fstools`, `rig`, `wintermute`) plus [Future Specifications](specifications/future.md). |
| [Reference](reference/index.md) | Authoritative registries, file schemas, [Known Limitations](reference/known_limitations.md), and the [Visual Identity Guide](reference/visual_identity.md). |
| [FLIPs](flips/index.md) | Freeside Linux Improvement Proposals (design proposals and RFCs). |
