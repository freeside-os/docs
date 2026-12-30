---
layout: flip
parent: FLIPs
nav_order: 5
flip: "0005"
title: "FLIP-0005: Tree-Pinned Sandbox Distribution"
authors: ["Lead Engineer & Freeside OS Core Team"]
status: proposed
created: 2026-12-26
type: architectural
component: fstools
---

## Summary

Publish a signed, reproducible musl compiler sandbox tarball (`trees/<tree_hash>-sandbox.tgz`) alongside every `main` tree in the Freeside OS binary repository, eliminating the need for developers and CI runners to execute Stage 0 / Stage 1 sandbox bootstrapping from scratch:

1. **Predictable Per-Tree Artifact Paths (`main` only):** Every promoted `main` tree publishes `{bin_url}/trees/{tree_hash}-sandbox.tgz` and an Ed25519 sidecar signature `{bin_url}/trees/{tree_hash}-sandbox.tgz.sig`, keeping `trees/<tree_hash>.toml` strictly immutable.
2. **Zero-Rebuild Fast Path on Unchanged `base`/`builder`:** When a `main` promotion does not modify any package in the `base` or `builder` groups, `straylight-registry-admin` performs a server-side copy (`trees/<prev_tree>-sandbox.tgz` → `trees/<new_tree>-sandbox.tgz`) and mints the new `.sig` during `POST /promote`.
3. **Deterministic GitHub Actions Assembly on `base`/`builder` Changes:** When a merged PR modifies any `base` or `builder` package, `promote-main.yml` downloads the new tree's signed `objects/tgz/` tarballs, runs `fstools sandbox build`, and uploads the resulting tarball through `straylight-registry-admin` via a signed PUT URL.
4. **Auto-Pull & Explicit Pinning in `rig`:** `rig` automatically pulls and verifies `main`'s sandbox when `build/sandbox-root.tgz` is missing, and exposes `rig sandbox pull [--tree <branch|hash>]` for explicit refreshes or historical tree pinning.

---

## Motivation

Onboarding a new developer workspace in `tarball` mode currently requires either running the two-stage Stage 0/1 bootstrap pipeline (`bootstrap/` → `rig build sandbox`) or configuring `[sandbox] mode = "packages"` with `fetch_missing = true` to assemble a sandbox from individual remote `base`/`builder` package tarballs.

- **Slow onboarding & redundant compute:** Most contributors edit non-core packages (`system`, `server`, `extra`, `live-image`) and should never need to bootstrap a musl toolchain locally or download and extract 50+ individual tarballs on first setup.
- **Reproducibility tied to `tree_hash`:** Because a `main` tree manifest pins the exact compiled `base` and `builder` tarballs, publishing the assembled sandbox directly under `trees/<tree_hash>-sandbox.tgz` guarantees every developer and CI job compiles against the exact same musl userland for a given tree.
- **PR simplicity:** PRs that do not touch `base`/`builder` automatically inherit `main`'s sandbox; PRs that *do* modify `base`/`builder` already rebuild the sandbox locally via `rig build sandbox` during development and testing.

---

## Architecture

```mermaid
flowchart LR
    GHA["GitHub Actions<br/>(promote-main.yml)"] -->|"1. POST /promote<br/>WIF / OIDC"| AdmRun["Cloud Run:<br/>straylight-registry-admin"]
    AdmRun -->|"2a. base/builder unchanged:<br/>server-side copy + sign .sig"| GCS["GCS Bucket<br/>(trees/{hash}-sandbox.tgz)"]
    AdmRun -->|"2b. base/builder changed:<br/>returns sandbox_rebuild_required=true"| GHA
    GHA -->|"3. Fetch base+builder tarballs<br/>& run fstools sandbox build"| GHA
    GHA -->|"4. POST /sandbox/init → Signed PUT<br/>→ POST /sandbox/commit"| AdmRun
    AdmRun -->|"5. Verify SHA-256 & write<br/>trees/{hash}-sandbox.tgz.sig"| GCS

    Dev["Developer / CI<br/>(rig build / rig sandbox pull)"] -->|"HTTPS GET head.toml + sandbox.tgz + .sig"| GCS
```

---

## Specification

### 1. Remote Artifact Layout & Signature Contract

Under `{bin_url}` (extending [FLIP-0003](FLIP-0003-multi-repo-and-publishing.md) and [FLIP-0004](FLIP-0004-gcp-registry-hosting.md)):

```text
trees/
  <tree_hash>.toml                     # immutable tree manifest (unchanged)
  <tree_hash>.toml.sig                 # Ed25519 signature over tree manifest
  <tree_hash>-sandbox.tgz              # musl compiler sandbox for <tree_hash> (main only)
  <tree_hash>-sandbox.tgz.sig          # Ed25519 signature + metadata sidecar
```

- **Cache-Control headers:** Both `trees/<tree_hash>-sandbox.tgz` and `.sig` are immutable and uploaded with `Cache-Control: public, max-age=31536000, immutable`.
- **Signed sidecar format (`trees/<tree_hash>-sandbox.tgz.sig`):**
  To allow verification of both cryptographic authenticity and tarball integrity without mutating `trees/<tree_hash>.toml`, the `.sig` sidecar is a small TOML document carrying the Ed25519 signature over the canonical payload:

  ```toml
  # trees/<tree_hash>-sandbox.tgz.sig
  tree_hash = "<tree_hash>"
  sha256 = "<sandbox_tarball_sha256>"
  size = 148291040
  signature = "<base64_ed25519_sig>"
  ```

  The canonical signed byte sequence is:

  ```text
  freeside-sandbox-v1\n<tree_hash>\n<sha256>\n<size>\n
  ```

  Signed with the same Ed25519 release signing key held in GCP Secret Manager ([FLIP-0004](FLIP-0004-gcp-registry-hosting.md)) and verified against `/usr/lib/freeside/keys/default/*.pub` (or the repository's configured release public key).

### 2. Promotion & Assembly Flow (`main` Only)

When `promote-main.yml` calls `POST /promote` on `straylight-registry-admin`:

1. `straylight-registry-admin` compares the set of `base` and `builder` package hashes between `prev_tree` and `new_tree`.
2. **Case A — No `base`/`builder` package changed (Fast Path):**
   - `straylight-registry-admin` performs a server-side copy from `trees/<prev_tree>-sandbox.tgz` to `trees/<new_tree>-sandbox.tgz` (`ifGenerationMatch=0` on GCS; copy/hardlink on `LocalDir`).
   - Reuses the verified `sha256` and `size` from `prev_tree`, signs `trees/<new_tree>-sandbox.tgz.sig`, and returns `"sandbox_status": "copied"` in the `/promote` JSON response.
3. **Case B — One or more `base`/`builder` packages changed (Rebuild Path):**
   - `POST /promote` updates `branches/main/head.toml` and returns `"sandbox_status": "rebuild_required"` alongside `new_tree`.
   - `promote-main.yml` runs a follow-up step:
     1. Fetches the `base` and `builder` tarballs referenced in `trees/<new_tree>.toml` from `{bin_url}/objects/tgz/` (verifying every tarball's SHA-256).
     2. Executes `fstools sandbox build --output sandbox-root.tgz` to assemble the deterministic sandbox tarball.
     3. Calls `POST /sandbox/init` on `straylight-registry-admin` (IAM-authenticated via WIF/OIDC) with `{ "tree_hash", "sha256", "size" }` to receive a GCS V4 Signed PUT URL (or local `/_incoming/` token URL on `LocalDir`).
     4. Streams `sandbox-root.tgz` directly to GCS (bypassing Cloud Run's 32 MiB body cap).
     5. Calls `POST /sandbox/commit` on `straylight-registry-admin`, which verifies the uploaded object's SHA-256 and byte length, promotes it to `trees/<new_tree>-sandbox.tgz` (`ifGenerationMatch=0`), writes `trees/<new_tree>-sandbox.tgz.sig`, and deletes the temporary `incoming/` object.

> [!NOTE]
> **Seeding the initial sandbox:** On initial bootstrap of `branches/main` (when no `prev_tree` exists), `straylight-registry generate` / `promote-main.yml` runs the Rebuild Path once to publish the seed `trees/<seed_tree>-sandbox.tgz{,.sig}`.

### 3. Admin API Extensions (`straylight-registry-admin`)

Mounted exclusively under `--role admin` (and `--role all` for local testing):

| Endpoint | Auth | Behavior |
| :--- | :--- | :--- |
| `POST /sandbox/init` | Cloud Run IAM (WIF) / `--admin-token` | Validates `trees/<tree_hash>.toml` exists and `trees/<tree_hash>-sandbox.tgz` does not yet exist; returns a short-lived signed PUT URL to `incoming/sandbox-<sha256>.tgz`. |
| `POST /sandbox/commit` | Cloud Run IAM (WIF) / `--admin-token` | Verifies streamed SHA-256 and size of `incoming/sandbox-<sha256>.tgz`, promotes via server-side copy (`ifGenerationMatch=0`) to `trees/<tree_hash>-sandbox.tgz`, signs and writes `trees/<tree_hash>-sandbox.tgz.sig`, and removes the `incoming/` object. |

### 4. Garbage Collection Integration

`POST /gc` (defined in [FLIP-0003](FLIP-0003-multi-repo-and-publishing.md) and scheduled daily in [FLIP-0004](FLIP-0004-gcp-registry-hosting.md)) extends tree pruning by deleting `trees/<tree_hash>-sandbox.tgz` and `trees/<tree_hash>-sandbox.tgz.sig` in lockstep whenever an unreferenced, expired `trees/<tree_hash>.toml` is removed. Orphaned `incoming/sandbox-*.tgz` uploads are automatically cleaned up after 24 hours by the existing GCS Lifecycle rule.

### 5. Developer & CI Consumption (`rig`)

- **Auto-pull on missing sandbox:** When running `rig build` (e.g., `rig build --pkg <name>`) and `build/sandbox-root.tgz` does not exist on disk:
  1. `rig` fetches and verifies `branches/main/head.toml{,.sig}` from the configured `default` repository `bin_url`.
  2. Downloads `trees/<latest_tree>-sandbox.tgz` and `.sig`, verifies the Ed25519 signature over `freeside-sandbox-v1` and the downloaded tarball's SHA-256.
  3. Writes `build/sandbox-root.tgz` atomically and records the pulled `tree_hash` + `sha256` in `build/meta/sandbox-info.toml`.
- **Explicit CLI command:**
  ```bash
  rig sandbox pull                     # Pull latest main sandbox (skips if local sha256 matches)
  rig sandbox pull --tree <tree_hash>  # Pull sandbox pinned to a specific historical tree
  ```
- **Local `base`/`builder` edits take precedence:** If a developer modifies a `base` or `builder` package recipe locally, `rig status` / `fstools status` detects staleness as usual and prompts `rig build sandbox` to rebuild locally rather than overwriting local changes from remote.

---

## Security & Cost Considerations

- **Cryptographic integrity:** Clients never trust an unsigned `sandbox.tgz`. Both `head.toml.sig` (for branch resolution) and `trees/<tree_hash>-sandbox.tgz.sig` (for the sandbox tarball) are verified against the pinned Ed25519 release public key before extraction.
- **Admin-only publishing:** Only `straylight-registry-admin` (gated by Cloud Run IAM / WIF) can publish or sign sandboxes; `straylight-registry-public` has no sandbox write endpoints.
- **Storage footprint:** Storing a per-tree copy (`~100–150 MiB` compressed) across the active GC tree retention window (e.g., 14–30 retained trees) totals ~2–4 GiB on GCS (~$0.04–$0.08/month), trading negligible storage cost for predictable URLs and zero-indirection downloads.

---

## Implementation Plan

| Phase | Repository | Deliverables |
| :--- | :--- | :--- |
| **1. Registry & GC Support** | `straylight` | Add `freeside-sandbox-v1` signing/verification helpers; add server-side sandbox copy + `sandbox_status` in `POST /promote`; add `POST /sandbox/init` and `POST /sandbox/commit` under `--role admin`; extend `POST /gc` to prune `trees/<hash>-sandbox.tgz{,.sig}` alongside expired trees. |
| **2. CI Assembly Workflow** | `packages`, `fstools` | Update `promote-main.yml` to check `sandbox_status == "rebuild_required"`, fetch verified `base`+`builder` tarballs, run `fstools sandbox build`, and upload via `/sandbox/init` → PUT → `/sandbox/commit`. |
| **3. `rig` Auto-Pull & CLI** | `rig`, `fstools` | Add `rig sandbox pull [--tree <branch|hash>]`, auto-pull when `build/sandbox-root.tgz` is missing, Ed25519 + SHA-256 verification, and `sandbox-info.toml` tracking. |
| **4. Docs & E2E Test** | `docs`, `straylight` | Update [Local Development](../guides/local_development.md) and [Bootstrapping & Sandbox](../specifications/bootstrapping_sandbox.md) to reflect zero-bootstrap onboarding; add E2E test covering `promote` copy fast-path, `base` rebuild path, and `rig sandbox pull`. |
