---
layout: default
title: FLIPs
nav_order: 5
description: Freeside Linux Improvement Proposals (design proposals and RFCs).
---

# FLIPs (Freeside Linux Improvement Proposals)

FLIPs are formal design documents proposing new features, architectural changes, or standards for Freeside OS.

## Proposing a FLIP

1. Copy [FLIP-0000: Template](FLIP-0000-template.md) to a new numbered file (`FLIP-XXXX-short-title.md`).
2. Fill in the YAML front matter (`flip`, `title`, `authors`, `status`, `created`, `type`, `component`) and keep `layout: default`, `parent: FLIPs`, and `nav_order`.
3. Open a pull request against `freeside-os/docs` for review.

## Proposals

- [FLIP-0003: Multi-Repository Model, Content-Addressed Publishing & straylight-registry (Accepted)](FLIP-0003-multi-repo-and-publishing.md)
- [FLIP-0002: Upstream-Signed UKIs & Secure Boot Generation Rollback (Deferred)](FLIP-0002-secure-boot-generation-rollback.md)
- [FLIP-0001: Discoverable Partitions Spec](FLIP-0001-discoverable-partitions-spec.md)
- [FLIP-0000: Template](FLIP-0000-template.md)
