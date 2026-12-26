---
layout: default
title: Specifications
nav_order: 4
description: Core architecture and subsystem specifications for Freeside OS.
---

# Specifications

Authoritative blueprints for Freeside OS subsystems, sandboxing, package management, builder tooling, and automation architecture.

## Core Specifications

1. [System Architecture](system_architecture.md) — High-level system design, filesystem layout, and boot flow.
2. [Bootstrapping & Sandbox](bootstrapping_sandbox.md) — Reproducible rootfs bootstrapping and isolated build sandboxes.
3. [Package Management](package_management.md) — Package lifecycle, dependency resolution, and Straylight CLI/daemon architecture.
4. [fstools Builder Toolkit](fstools.md) — Low-level packaging, sandbox, initrd, and Live ISO builder engine.
5. [Rig Architecture & Specification](rig.md) — Host workspace conductor, tool boundaries, internal architecture, and unified CI.
6. [Wintermute Architecture](wintermute_architecture.md) — Conceptual model, agent organization, session/WorkUnit lifecycles, DAG orchestration, and stage-gate pipelines.

## Future & Experimental

- [Future Specifications](future.md) — Forward-looking designs not part of the current launch milestone (including [Simstim Architecture](simstim_architecture.md)).
