---
layout: flip
parent: FLIPs
nav_order: 4
flip: "0004"
title: "FLIP-0004: GCP Registry Hosting & Distribution"
authors: ["Lead Engineer & Freeside OS Core Team"]
status: proposed
created: 2026-12-26
type: architectural
component: straylight
---

## Summary

Specify the production Google Cloud Platform (GCP) hosting, storage, authentication, and CI/CD architecture for `straylight-registry` and public Freeside OS package distribution, building directly on the HTTP protocol and repository layout implemented in [FLIP-0003](FLIP-0003-multi-repo-and-publishing.md):

1. **Direct GCS Public-Read Distribution:** Serve `objects/tgz/*`, `trees/*`, and `branches/*` directly from a public-read Google Cloud Storage (GCS) bucket (`https://storage.googleapis.com/<bucket>`) with explicit `Cache-Control` headers so adding a CDN (Cloudflare or Cloud CDN) later requires zero code or client changes.
2. **Split Cloud Run Control Plane (`--role public|admin`):** Deploy the same `straylight-registry` container image as two distinct scale-to-zero Cloud Run services — a public service for SSH-attested developer uploads (`straylight-registry-public`) and a private IAM-gated service for CI promotion and garbage collection (`straylight-registry-admin`).
3. **Thin Direct GCS & GitHub Adapters:** Implement `GcsStorage` using direct GCS JSON REST calls + Cloud Run metadata-server tokens + IAM `signBlob` (for V4 signed PUT URLs) and `GitHubApiPrVerifier` inside `straylight`, keeping the binary small and `musl`-friendly with no heavy GCP SDK.
4. **Secret Manager Key Custody & Two-Tier GC:** Store the Ed25519 release signing key in GCP Secret Manager (mounted into Cloud Run), expire orphaned `incoming/*` uploads via a 24-hour GCS Object Lifecycle rule, and run daily `POST /gc` via Cloud Scheduler.
5. **Reproducible OpenTofu Provisioning:** Manage the entire GCP stack (bucket, lifecycle, Secret Manager, Cloud Run services, least-privilege service accounts, GitHub Actions WIF/OIDC, and Cloud Scheduler) as an OpenTofu / Terraform module.

---

## Motivation

[FLIP-0003](FLIP-0003-multi-repo-and-publishing.md) established and implemented the content-addressed repository layout, Ed25519 attestation flow, and `straylight-registry` HTTP API against `LocalDirStorage` and `LocalGitPrVerifier`. Moving from local/QEMU testing to a public internet-facing registry introduces four distinct architectural concerns that warrant a dedicated specification:

- **Cloud Run 32 MiB request body cap:** Large packages (`linux`, `llvm`, `rust`, `gcc`) regularly exceed 32 MiB and cannot be uploaded through Cloud Run HTTP/1 handlers. Direct GCS V4 Signed PUT URLs (`init → PUT → commit`) bypass Cloud Run completely.
- **Public vs. Admin authentication boundary:** Developer uploads (`/uploads/*`, `/branches/pr-<N>/publish`) authenticate via SSH-signed `attestation.toml` without requiring GCP accounts, whereas promotion and cleanup (`/promote`, `DELETE /branches/pr-<N>`, `/gc`) must be restricted to GitHub Actions (WIF/OIDC) and Cloud Scheduler. Splitting Cloud Run into two services lets Google's edge enforce IAM on admin routes with zero custom JWT verification code in Rust.
- **Zero local-disk dependency in `repository/publish.rs`:** Cloud Run instances are ephemeral and stateless. Overlay tree generation must operate purely in memory on `RepoTreeManifest` + package metadata rather than reading local tarballs (or local `packages/` / `system/profiles.toml` checkouts) from disk.
- **Low-overhead launch economics:** Direct GCS public reads + scale-to-zero Cloud Run + Secret Manager keep idle monthly cost near zero while remaining cleanly upgradable to a CDN front-end if traffic grows.

---

## Architecture

```mermaid
flowchart LR
    Client["straylight sync clients"] -->|"HTTPS GET objects/trees/branches"| GCS["GCS Bucket<br/>(public-read, private-write)"]
    Dev["Maintainer<br/>(straylight pkg upload)"] -->|"1. POST /uploads/init<br/>3. commit & publish<br/>SSH attestation"| PubRun["Cloud Run:<br/>straylight-registry-public<br/>(--allow-unauthenticated)"]
    Dev -->|"2. Signed V4 PUT<br/>incoming/sha256.tar.gz"| GCS
    PubRun -->|"Verify PR & authorized_builders"| GH["GitHub REST API<br/>(freeside-os/packages)"]
    PubRun -->|"Read/Write objects & pr-N heads<br/>IAM signBlob"| GCS

    GHA["GitHub Actions<br/>(promote-main / cleanup-pr)"] -->|"WIF / OIDC<br/>POST /promote, DELETE /pr-N"| AdmRun["Cloud Run:<br/>straylight-registry-admin<br/>(--no-allow-unauthenticated)"]
    Sched["Cloud Scheduler<br/>(Daily Cron)"] -->|"OIDC IAM<br/>POST /gc"| AdmRun
    AdmRun -->|"CAS head.toml & GC"| GCS
    SM["GCP Secret Manager<br/>(Ed25519 signing key)"] -.->|"Mounted secret"| PubRun
    SM -.->|"Mounted secret"| AdmRun
```

---

## Specification

### 1. Storage & Public Read Distribution

- **Bucket configuration:** Uniform bucket-level access enabled, public object viewer (`roles/storage.objectViewer` for `allUsers`), private writes restricted exclusively to the Cloud Run service accounts.
- **Public URL (Launch):** `https://storage.googleapis.com/<bucket>` (configured as `bin_url` in `repos.toml`).
- **Cache-Control policy (CDN-ready):** `GcsStorage` sets explicit `Cache-Control` metadata on every uploaded object:
  - `objects/tgz/<sha256>.tar.gz` and `trees/<hash>.toml`: `public, max-age=31536000, immutable`
  - `branches/<branch>/head.toml` and `head.toml.sig`: `public, max-age=30, must-revalidate`
  - `staging/*` and `incoming/*`: `no-store`
- **Future CDN upgrade path:** Fronting the bucket with Cloudflare (custom domain CNAME) or GCP Cloud CDN requires only DNS + `bin_url` updates; no changes to `straylight-registry` or `GcsStorage` are needed.

### 2. Split Cloud Run Control Plane (`--role`)

`straylight-registry serve` adds a `--role` flag (`all` [default for local dev], `public`, `admin`) so the exact same container image powers both Cloud Run services with minimal attack surface:

| Service | Ingress / Auth | Allowed Routes | Service Account Permissions |
| :--- | :--- | :--- | :--- |
| `straylight-registry-public` (`--role public`) | Public (`--allow-unauthenticated`); SSH attestation + `GitHubApiPrVerifier` | `POST /uploads/init`, `POST /uploads/commit`, `POST /branches/pr-<N>/publish`, `GET /healthz` | GCS read/write on `incoming/*`, `staging/*`, `objects/tgz/*`, `trees/*`, `branches/pr-*`; `roles/iam.serviceAccountTokenCreator` (self `signBlob` for V4 signed PUTs); Secret Manager accessor |
| `straylight-registry-admin` (`--role admin`) | Private (`--no-allow-unauthenticated`); Cloud Run IAM (`roles/run.invoker` for GitHub Actions WIF & Cloud Scheduler) | `POST /promote`, `DELETE /branches/pr-<N>`, `POST /gc`, `GET /healthz` | GCS objectAdmin on bucket (read/write/delete for promotion & GC); Secret Manager accessor |

- Any route outside a service's `--role` returns `404 Not Found`.
- Neither service runs `--static-read`; public reads go directly to GCS.

### 3. Rust Adapters & `repository/publish.rs` Refactor (`straylight`)

#### 3.1 In-Memory Overlay Refactor (`straylight/src/repository/publish.rs`) *(Partially Implemented)*
`build_overlay_tree_manifest` in `straylight/src/repository/publish.rs` computes `trees/<hash>.toml` in memory from `(RepoTreeManifest, packages_dir, profiles_path, BTreeMap<String, RepoPackage>)`, and `StorageBackend` in `straylight/src/repository/registry/storage.rs` exposes pure object operations without `root_dir()` or `file_path_for_read()`, removing local tarball assumptions. Remaining work for stateless Cloud Run execution is loading `packages/` manifests and `system/profiles.toml` without requiring local filesystem paths (`packages_dir` / `profiles_path`).

#### 3.2 `GcsStorage` (`StorageBackend` Implementation)
Implement a thin direct GCS JSON API v1 client (no heavy GCP SDK crate, keeping `straylight-registry` small and `musl`-compatible):
- **Auth:** Fetch and cache OAuth2 bearer tokens from the Cloud Run metadata server (`http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token`, header `Metadata-Flavor: Google`), refreshing proactively before expiry.
- **Compare-and-Swap (CAS):** Use GCS `ifGenerationMatch` preconditions:
  - `objects/tgz/<sha256>.tar.gz`: `ifGenerationMatch=0` (immutable, never overwrite).
  - `branches/<branch>/head.toml`: `ifGenerationMatch=<observed_generation>` with bounded retry on `412 Precondition Failed`.
- **Direct Upload URLs:** Generate GCS V4 Signed PUT URLs (`Content-Type: application/gzip`, 15-minute expiry, size-bounded) using the IAM Credentials `signBlob` REST endpoint (`POST https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/{email}:signBlob`).
- **Commit Verification:** On `POST /uploads/commit`, stream `incoming/<sha256>.tar.gz` from GCS to verify SHA-256 and extract `meta/build.toml` / `meta/files.toml`, then perform a server-side GCS rewrite/copy into `objects/tgz/<sha256>.tar.gz` (`ifGenerationMatch=0`) and delete the `incoming/` object.

#### 3.3 `GitHubApiPrVerifier` (`PrVerifier` Implementation)
- Queries GitHub REST API for `freeside-os/packages`:
  - `GET /repos/{owner}/{repo}/pulls/{pr}` to verify `state == "open"` and `head.sha == attestation.commit`.
  - `GET /repos/{owner}/{repo}/contents/.github/authorized_builders?ref=main` (always pinned to `main`, never the PR ref) to load allowed builder SSH public keys.
- Supports optional read-only GitHub token (from Secret Manager) to avoid unauthenticated rate limits.

#### 3.4 Signed `head.toml` Verification in `straylight pkg upload`
When `--base-tree` is omitted in `straylight/src/repository/upload.rs`, verify `branches/main/head.toml.sig` via `RepoClient` (rather than fetching unsigned `head.toml`) before populating the advisory `base_tree` field.

### 4. Release Signing Key Custody

- Store the Ed25519 private signing key in **GCP Secret Manager** (`straylight-release-signing-key`) and mount it as a read-only secret file into Cloud Run (`/run/secrets/signing-key`, passed via `--signing-key`).
- Zero signing format changes: `straylight` continues verifying standard Ed25519 signatures on `head.toml.sig` and `trees/<hash>.toml.sig`.
- Public key distribution remains pinned under `/usr/lib/freeside/keys/default/*.pub` (matching [FLIP-0003](FLIP-0003-multi-repo-and-publishing.md), where `straylight-registry keygen` emits `<key_id>.pub`).

### 5. Two-Tier Garbage Collection

1. **Tier 1 — Orphaned uploads (`incoming/*`):** Handled natively by a **GCS Object Lifecycle rule** deleting objects under prefix `incoming/` with `age >= 1 day` (zero Cloud Run compute cost).
2. **Tier 2 — Unreferenced blobs & expired trees:** A daily **Cloud Scheduler** job calls `POST /gc` on `straylight-registry-admin` using an OIDC token bound to a dedicated scheduler service account (`roles/run.invoker`), reclaiming unreferenced `objects/tgz/*` and old `trees/*` past the retention window.

### 6. Infrastructure-as-Code (OpenTofu / Terraform)

Provision all GCP resources via a reproducible OpenTofu module (e.g., `infra/gcp-registry/`):
- `google_storage_bucket` (uniform bucket-level access, `incoming/` 1-day lifecycle rule, public `objectViewer` IAM binding)
- `google_secret_manager_secret` (Ed25519 release signing key; secret value populated out-of-band, never stored in state)
- `google_service_account` × 3 (`registry-public`, `registry-admin`, `registry-gc-scheduler`) with least-privilege IAM bindings
- `google_cloud_run_v2_service` × 2 (`straylight-registry-public` with `allUsers` invoker; `straylight-registry-admin` restricted to GHA WIF + GC scheduler)
- `google_iam_workload_identity_pool` & `provider` scoped strictly to `repository == "freeside-os/packages"` and `ref == "refs/heads/main"` (for `/promote`) / PR close events (for `DELETE /branches/pr-<N>`)
- `google_cloud_scheduler_job` (daily `POST /gc` with OIDC auth)

---

## Security & Cost Considerations

- **Edge IAM isolation:** Even if a bug existed in public upload parsing, `straylight-registry-public` does not mount `/promote`, `DELETE`, or `/gc` routes and its service account lacks permission to modify `branches/main/*`.
- **Zero static cloud credentials:** Developers use SSH attestations only; GitHub Actions uses short-lived WIF/OIDC tokens.
- **Cost profile (low-traffic launch):** Cloud Run scales to zero; Secret Manager is ~$0.06/mo; GCS storage is ~$0.02/GB-mo. Raw GCS egress (~$0.12/GB after free tier) is monitored via a GCP billing budget alert; if traffic spikes, adding a Cloudflare proxy in front of the bucket eliminates egress surprises immediately.

---

## Implementation Plan

| Phase | Repository | Deliverables |
| :--- | :--- | :--- |
| **1. `publish` Refactor & `--role`** | `straylight` | In-memory overlay entry point + clean `StorageBackend` *(done)*; add `--role public\|admin\|all` to `straylight-registry serve`; verify `head.toml.sig` in `repository/upload.rs` when `--base-tree` is omitted. |
| **2. `GcsStorage` & `GitHubApiPrVerifier`** | `straylight` | Implement thin GCS REST JSON client (metadata token cache, `ifGenerationMatch` CAS, `Cache-Control`, IAM `signBlob` V4 signed PUTs) and `GitHubApiPrVerifier` with mock-server unit tests. |
| **3. OpenTofu IaC & Container Image** | `infra` / `straylight` | Author OpenTofu module for bucket, lifecycle, Secret Manager, split Cloud Run services, WIF/OIDC, and Cloud Scheduler; add minimal `distroless`/`scratch` container build for `straylight-registry`. |
| **4. GitHub Actions & Cutover** | `packages`, `docs` | Add `.github/authorized_builders`, `promote-main.yml`, and `cleanup-pr.yml` to `freeside-os/packages`; seed `branches/main` in GCS; run E2E `straylight pkg upload` → PR test → merge → `straylight sync` verification. |
