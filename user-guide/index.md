---
layout: default
title: Using Freeside
nav_order: 2
description: End-user documentation for Freeside OS (currently under active development).
---

# Using Freeside

> [!WARNING]
> **Under Active Development:** Freeside OS is currently in early alpha and is **not yet ready for general end-user adoption**. Interfaces, installation flows, and system profiles are actively evolving.

This section will become the home for end-user installation, day-to-day system administration (`straylight`), `/etc` OverlayFS management, networking, and generation rollback guides once Freeside reaches a user-ready milestone.

## Trying Freeside Today (Developers & Testers)

If you want to explore Freeside right now from source (booting in QEMU or dogfooding on an external SSD):

1. **Set up the workspace:** Follow the [Local Development](../guides/local_development.md) guide to initialize the workspace with `rig`.
2. **Build & boot the Live ISO:** Follow [Building Live Images](../guides/live_image_build.md) to assemble the Stage 1 Live ISO and launch it in QEMU via `rig run`.
3. **Understand system updates & rollbacks:** Read the [Package Management](../specifications/package_management.md) specification for the `straylight sync` and `straylight gen` (`list`, `diff`, `rollback`, `pin`, `unpin`, `name`, `remove`, `prune`) workflows.
4. **Explore target profiles:** Check the [Profiles Registry](../reference/profiles_registry.md) (`core`, `server`, `dev`).
5. **Check current caveats:** Review [Known Limitations & Missing Functionality](../reference/known_limitations.md) for current installer, TPM2/Secure Boot, Wi-Fi/firmware, and packaging gaps before installing on real hardware.

## Planned User Documentation

* **Quickstart:** Installing from the Stage 1 Live ISO (`freeside-install` TUI) to QEMU or bare-metal SSD and hydrating a profile with `straylight sync`.
* **Managing Generations:** Day-to-day upgrades, package additions, diffs, pinning, pruning, and instant rollbacks.
* **Configuration & Networking:** Working with `/etc` OverlayFS, factory resets, `systemd-networkd` / `iwd`, and `openssh`.
