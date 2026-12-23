---
layout: default
parent: FLIPs
nav_order: 4
flip: 0003
title: "Multi-Repository Model, Content-Addressed Publishing & straylight-registry"
authors: ["Lead Engineer & Freeside OS Core Team"]
status: accepted
created: 2026-12-20
type: architectural
component: straylight
---

## Summary

Redesign Freeside OS package distribution around a rolling-release, multi-repository model backed by plain public-read object storage, content-addressed artifacts, signed PR-bound package attestations, and a `straylight-registry` server binary:

1. **Unambiguous Naming & Minimal URLs:** Standardize on rolling-release branch `"main"`, rename remote manifests to `branches/<branch>/head.toml` + `trees/<tree_hash>.toml` + `objects/tgz/<sha256>.tar.gz`, rename the local installed ledger to `/usr/lib/freeside/state.toml`, and reduce repository endpoints to just `src_url` and `bin_url` (requiring explicit `binary_only = true` if `src_url` is omitted).
2. **Multi-Repo Isolation:** Nest repositories under `[repos.<name>]`, namespace non-`default` packages (`<repo>/<pkg>`), scope Ed25519 trust roots per repository, and drop stateful `sequence` counters for v1 so switching `main` ↔ `pr-<N>` and re-seeding repositories stay frictionless.
3. **Zero-Copy Branch Overlays & Merge-Only Promotion:** Build PR branch trees as lightweight delta manifests referencing a shared content-addressed object pool (`objects/tgz/`), require a single SSH-signed PR attestation (`attestation.toml`) binding the entire package batch to the PR number, exact head commit, base tree, `recipe_sha256`, and dependency hashes, disable squash/rebase merges in `freeside-os/packages`, and reclaim unreferenced artifacts via two-tier garbage collection.
4. **`straylight-registry` Binary:** Ship the upload, branch publishing, promotion, and GC HTTP endpoints directly inside `straylight` as a standard binary (`LocalDir` and `Gcs` storage backends), using direct GCS signed-URL uploads (`init` → `PUT` → `commit`) and explicit webhook calls instead of bucket-event triggers.

---

## Motivation

### Current Gaps
- **Single-repo, single-URL config:** `ReposConfig` in `straylight/src/schema.rs` only accepts `[default]` with a single `url` and `channel = "stable"`, and `RepoClient` assumes channel metadata, tree manifests, and tarballs live at hardcoded paths under one flat base URL.
- **Global trust pool:** `SyncEngine::resolve_repo` (`straylight/src/sync.rs`) always applies `default`'s security policy even for `system.repo` overrides, and `load_trusted_keys` (`straylight/src/repo.rs`) flattens every `*.pub` file into one shared keyring. A third-party key could validate `default` manifests.
- **Global anti-rollback sequence:** `sync.rs` rejects `channel.sequence < installed.channel_sequence` without scoping by branch/channel, blocking switches between `main` and short-lived PR branches and locking out clients whenever a bucket or branch is reset. Without an `expires_at` field it also cannot stop freeze attacks, so stateful `sequence` tracking is dropped in v1.
- **No parent-tree inheritance or content addressing:** `generate_repo` (`straylight/src/repo_publish.rs`) scans local tarballs in `build/packages/`, silently skips missing packages, and writes mutable `packages/<name>-<ver>-<build>.tar.gz` filenames that collide across branches when recipes or dependencies change.
- **Naming collision & legacy channel name:** `tree.toml` refers to both remote manifests (`trees/<hash>.toml`) and the local ledger (`/usr/lib/freeside/tree.toml`), while `"stable"` misrepresents Freeside's rolling-release model.
- **Missing provenance chain:** `fstools` already computes `recipe_sha256` and transitive dependency SHA-256 maps (`fstools/src/fstools/build_meta.py`), but those values remain in local `packages-info.toml` and are neither embedded in tarballs nor verified during upload or promotion.

### Rejected Alternatives
- **Client-side upload without attestation / CI verification:** A bare CLI attaching a git SHA and hash protects against accidental drift, not compromised or unauthorized clients. Package acceptance must require signatures verified against `authorized_builders` loaded exclusively from `main`.
- **Separate Python Cloud Functions + GCS bucket-event triggers:**
  - *Multi-package race conditions:* Uploading a package plus rebuilt dependents fires parallel object-creation events that race on `head.toml` and drop updates.
  - *Partial state & trigger loops:* Events on `.tar.gz` can fire before attestations land, and writing generated manifests back into the same bucket risks self-triggering loops.
  - *Logic drift:* Reimplementing Merkle hashing, profile resolution, TOML serialization, and Ed25519 signing in Python creates two implementations that must stay byte-for-byte identical.
- **Streaming tarballs through Cloud Run HTTP/1:** Cloud Run / Cloud Run functions enforce a 32 MiB HTTP/1 request body cap, which large packages (`llvm`, `rust`, `linux-kernel`) exceed, while unnecessarily buffering binaries in memory.

---

## Specification

### 1. Terminology

| Term | Meaning |
| :--- | :--- |
| **Branch** | Mutable named pointer (rolling-release default: `"main"`; PR preview: `"pr-<N>"`). Replaces `"channel"`. |
| **Remote tree** | Immutable manifest `trees/<tree_hash>.toml` describing flattened profiles and package artifact references. |
| **Local state** | Installed ledger `/usr/lib/freeside/state.toml` stored inside each `@rootfs_*` Btrfs generation. Replaces local `tree.toml`. |
| **Object** | Immutable content-addressed artifact stored once under `objects/` and shared across all branches. |
| **Attestation** | Canonical metadata payload signed with an authorized builder's SSH Ed25519 key binding a tarball hash to a PR, commit, recipe hash, and dependency hashes. |

### 2. Remote & Local File Layout

#### Remote Layout (under `bin_url`)

```text
objects/
  tgz/<sha256>.tar.gz                  # immutable, content-addressed, shared across branches
  # casync/<sha256>.caidx              # reserved for post-launch casync transport
trees/
  <tree_hash>.toml                     # immutable remote tree manifest
  <tree_hash>.toml.sig                 # Ed25519 sig over "freeside-tree-v1\n" + raw bytes
branches/
  main/
    head.toml                          # mutable branch pointer (latest_tree, tree_sha256)
    head.toml.sig                      # Ed25519 sig over "freeside-head-v1\n" + raw bytes
  pr-142/
    head.toml                          # ~500 bytes; references tree inheriting unchanged pkgs from main
    head.toml.sig
staging/                               # non-public or temporary PR staging metadata (deleted on close/merge)
  pr-142/
    attestation.toml
    attestation.toml.sig
incoming/                              # temporary signed-PUT landing prefix (moved to objects/tgz/ on commit)
  <sha256>.tar.gz
```

#### Local Layout (on Freeside OS)

| Previous Path | New Path | Owner / Layer | Purpose |
| :--- | :--- | :--- | :--- |
| `/usr/lib/freeside/repos.toml` | `/etc/freeside/repos.toml` | OverlayFS (lowerdir `/usr/share/freeside/etc/freeside/repos.toml`) | Repository definitions (OS defaults + local overrides). |
| `/usr/lib/freeside/keys/*.pub` | `/usr/lib/freeside/keys/<repo>/*.pub` | OS (`/usr`) | Per-repo trusted Ed25519 public keys (plus `/etc/freeside/keys/<repo>/*.pub`). |
| `/usr/lib/freeside/tree.toml` | `/usr/lib/freeside/state.toml` | `straylightd` (`/usr`) | Actual installed generation ledger (rolls back with Btrfs snapshot). |
| `/etc/freeside/packages.toml` | `/etc/freeside/packages.toml` | User (`/etc` upper) | Desired state (`profile`, optional `branch` / `tree` pin, additive `apps`). |

### 3. Multi-Repository Configuration & Implicit URL Resolution

```toml
# /etc/freeside/repos.toml (lowerdir: /usr/share/freeside/etc/freeside/repos.toml)
[repos.default]
branch = "main"
src_url = "https://github.com/freeside-os/packages.git"
bin_url = "https://repo.freeside.os"

[repos.community]
src_url = "https://example.com/community-packages.git"
# No bin_url -> source-only repository (local build; deferred execution)

# Omitting src_url requires explicit opt-in:
# [repos.vendor]
# binary_only = true
# bin_url = "https://vendor.example.com/freeside"
```

#### Validation & Scoping Rules
1. **Source requirement:** Every repository entry MUST define `src_url`, unless it explicitly sets `binary_only = true` alongside `bin_url`. At least one of `src_url` or `bin_url` must be present.
2. **Implicit URLs (derived strictly from `bin_url`):**
   - Branch head: `{bin_url}/branches/{branch}/head.toml` (and `.sig`)
   - Tree manifest: `{bin_url}/trees/{tree_hash}.toml` (and `.sig`)
   - Tarball artifact: `{bin_url}/{pkg.tarball}` (relative `objects/tgz/<sha256>.tar.gz`)
   - Future `casync` indices drop under `objects/casync/` on the same `bin_url` without introducing extra URL keys.
3. **Package namespacing:** Packages from `default` are unprefixed (`openssh`, `zlib`). Packages from any other repository MUST be namespaced (`community/foo`), preventing third-party repositories from shadowing core packages.
4. **Per-repo trust isolation:** `RepoSecurityPolicy` loads trusted keys exclusively from the target repository's `public_key`, `keys_dir`, `/usr/lib/freeside/keys/<repo>/*.pub`, and `/etc/freeside/keys/<repo>/*.pub`. A key trusted for `community` MUST never validate `default` manifests. `allow_unsigned` and `allow_insecure_http` are scoped per repository entry (loopback HTTP remains permitted for local testing).

#### Desired State (`/etc/freeside/packages.toml`)

```toml
[system]
profile = "dev"
branch = "main"                          # optional; defaults to repo's branch (e.g. set "pr-142" to test a PR)
# tree = "<tree_hash>"                   # optional; omit (or "latest") to track branch head; set to pin/rollback
# repo = "http://127.0.0.1:8000"         # optional dev override for default repo bin_url

[packages]
apps = ["kitty"]
```

### 4. Manifest, State & Attestation Schemas

#### Branch Head (`branches/<branch>/head.toml`)
Signed with detached `head.toml.sig` over domain `"freeside-head-v1\n"` + raw file bytes (replaces `channel.toml` and `"freeside-channel-v1\n"`):

```toml
branch = "main"
updated_at = "2026-12-20T19:00:00Z"
latest_tree = "<tree_hash>"
tree_sha256 = "<sha256_hex>"
```

#### Remote Tree Manifest (`trees/<tree_hash>.toml`)
Signed with detached `.sig` over domain `"freeside-tree-v1\n"` + raw file bytes:

```toml
tree = "<tree_hash>"

[profiles.dev]
packages = ["musl", "systemd", "openssh", "rust"]

[packages.zlib]
version = "1.3.2"
tarball = "objects/tgz/<sha256>.tar.gz"
sha256 = "<tarball_sha256_hex>"
size = 1048576
# caidx = "objects/casync/<sha256>.caidx"   # future
# src_commit = "<git_sha>"                  # optional provenance
# recipe_sha256 = "<sha256_hex>"            # optional provenance
```

`compute_merkle_tree_hash` continues hashing `pkg:<name>:<version>:<sha256>` plus sorted profile members for v1 compatibility. Folding provenance fields into the Merkle root requires a versioned v2 tree format.

#### Local Installed State (`/usr/lib/freeside/state.toml`)
Replaces `/usr/lib/freeside/tree.toml` inside each generation:

```toml
branch = "main"
tree = "<tree_hash>"
profile = "dev"
synced_at = "1766257200"
desired_apps = ["kitty"]

[local_overrides]

[packages.musl]
version = "1.2.6"
sha256 = "<tarball_sha256_hex>"
```

`sequence` and `channel_sequence` are intentionally removed in v1; integrity relies on HTTPS, Ed25519 manifest signatures, and Merkle root verification. Reintroducing replay/freeze protection is deferred alongside `expires_at` and TUF-style key rotation.

#### Tarball Build Provenance (`meta/build.toml`)
Written inside every `.tar.gz` by `fstools` (reusing `compute_recipe_sha256` and transitive dependency hashes already computed in `fstools/src/fstools/build_meta.py`):

```toml
pkg = "zlib"
version = "1.3.2"
recipe_sha256 = "<sha256_hex>"
src_commit = "<git_sha>"                 # omitted if built from dirty/non-git tree
built_at = "2026-12-20T18:55:00Z"

[deps]
musl = "<tarball_sha256_hex>"
```

#### PR Attestation (`attestation.toml` + SSH Ed25519 Signature)
Signed once per PR upload batch over the **exact raw bytes** of `attestation.toml` with the builder's SSH Ed25519 key (the same key used for signed git commits, via `ssh-keygen -Y sign -n freeside-pr`) instead of signing per-package `<pr>:<filename>` strings:

```toml
schema = "freeside-pr-attestation-v1"
pr = 142
commit = "<pr_head_git_sha>"
base_tree = "<main_tree_hash>"

[packages.zlib]
version = "1.3.2"
recipe_sha256 = "<sha256_hex>"
tarball_sha256 = "<sha256_hex>"
size = 1048576

[packages.zlib.deps]
musl = "<sha256_hex>"

[packages.curl]
version = "8.10.1"
recipe_sha256 = "<sha256_hex>"
tarball_sha256 = "<sha256_hex>"
size = 2097152

[packages.curl.deps]
musl = "<sha256_hex>"
zlib = "<new_zlib_sha256_hex>"
```

Signing a single raw TOML file avoids N separate `ssh-keygen` / hardware-key prompts when rebuilding dependents, eliminates canonicalization bugs (matching `head.toml.sig` and `trees/<hash>.toml.sig`), and binds the entire package set atomically so builds cannot be spliced or dropped. If a developer adds a forgotten dependent and re-runs `straylight pkg upload`, blobs already present in `objects/tgz/` are skipped and only the missing tarball plus the updated signed `attestation.toml` are uploaded. *(Trade-off: one builder signs a given PR's batch, which matches how reverse dependents are built against freshly built dependencies anyway.)*

### 5. Binary & Command Surface

Once `straylight-registry` exists, keeping `straylight repo` splits repo-operator tooling across two binaries for no real benefit. Remove `straylight repo` and place all repository authoring, signing, verification, and serving subcommands on `straylight-registry` (keeping the shared `straylight/src/repo_publish.rs` library unchanged). Likewise, `upload` lives under `straylight pkg upload` because it is a pure local developer command that runs as the calling user (never talking to `straylightd` or root-owned keys):

| Binary | Domain | Subcommands |
| :--- | :--- | :--- |
| **`straylight`** | Host client (`straylightd`) + local dev (`pkg`) | `status`, `add`, `remove`, `sync`, `install`, `uninstall`, `prune`; `pkg build`, `pkg install`, `pkg upload` *(no `straylightd`)* |
| **`straylightd`** | Privileged host daemon | Varlink IPC daemon managing `/etc/freeside/packages.toml`, Btrfs generations, and `/usr/lib/freeside/state.toml` |
| **`straylight-registry`** | Repo operator CLI & server | `serve`, `keygen`, `generate`, `sign`, `verify-attestation` |

Changes to the migrated `straylight-registry` subcommands:
- **`generate`:** Default `--branch` to `"main"` (replacing `--channel stable`), drop `--sequence`, emit content-addressed `objects/tgz/<sha256>.tar.gz`, `trees/<tree_hash>.toml{,.sig}`, and `branches/<branch>/head.toml{,.sig}`, and add `--base-tree <path|url>` + repeatable `--add-tarball <path>` so branch and promotion builds inherit unchanged packages verbatim without copying tarballs.
- **`verify-attestation`:** Verify `attestation.toml{,.sig}` via `ssh-keygen -Y verify` against an `allowed_signers` file loaded from `main` (reused by CI and `serve`).
- **`serve`:** Runs the HTTP registry server (Section 7).

### 6. Upload, PR Branch & Merge-Only Promotion Workflow

```mermaid
sequenceDiagram
    participant Dev as "Dev (straylight pkg upload)"
    participant API as "straylight-registry (Cloud Run)"
    participant GCS as "GCS Bucket (public read)"
    participant GHA as "GitHub Actions (packages)"

    Dev->>API: "POST /uploads/init (attestation.toml + SSH sig)"
    API->>API: "Verify sig vs main authorized_builders & PR head"
    API-->>Dev: "Signed PUT URLs (incoming/sha256.tar.gz for missing blobs)"
    Dev->>GCS: "PUT tarballs directly (bypasses 32 MiB limit; skips existing blobs)"
    Dev->>API: "POST /uploads/commit (attestation.toml + SSH sig)"
    API->>GCS: "Verify all sha256 -> promote objects/tgz/, write staging/pr-N/attestation.toml"
    Dev->>API: "POST /branches/pr-N/publish"
    API->>GCS: "Overlay attestation batch onto main, sign, CAS branches/pr-N/head.toml"
    Note over Dev,GHA: "Review & merge commit (no squash/rebase)"
    GHA->>API: "POST /promote (OIDC/WIF, pr-N, head_sha)"
    API->>API: "Verify head.sha, recipe_sha256 & intra-PR/main deps"
    API->>GCS: "Write trees/ & CAS branches/main/head.toml"
    API->>GCS: "Delete branches/pr-N/ & staging/pr-N/"
```

#### `straylight pkg upload` CLI Flow
`straylight pkg upload --pkg <name>... --pr <N>` runs entirely as the developer's unprivileged user (zero `straylightd` involvement, reading the user's own `~/.ssh` / `ssh-agent` key) and uploads one or more packages in a single batch (for example, a package together with its rebuilt reverse dependents). All packages in a batch **MUST** belong to the same PR `<N>` and exact `HEAD` commit:
1. Verify each `packages/<pkg>/` has no uncommitted changes in git, reject duplicate package names in the batch, and verify every tarball's `meta/build.toml` `recipe_sha256` matches the working recipe and single shared `HEAD` commit.
2. Generate a single `attestation.toml` (`schema = "freeside-pr-attestation-v1"`, `pr`, `commit`, `base_tree`, and `[packages.<name>]` entries) and sign its raw bytes once with the user's SSH Ed25519 key (`ssh-keygen -Y sign -n freeside-pr`).
3. Send `attestation.toml` + `attestation.toml.sig` to `POST /uploads/init`, which validates the signature against `main`'s `authorized_builders` and returns signed PUT URLs only for blobs not already present in `objects/tgz/`.
4. Stream every missing `.tar.gz` directly to its returned signed PUT URL (bounded parallelism or sequential).
5. Send `attestation.toml` + `attestation.toml.sig` to `POST /uploads/commit`. If any package fails SHA-256, size, or attestation verification, the server rejects the whole batch without mutating `staging/pr-<N>/` or `branches/pr-<N>/head.toml`.
6. Call `POST /branches/pr-<N>/publish` once commit succeeds to overlay the entire attested package set onto `branches/main` as a single atomic tree update.

#### GitHub Branch Protection & Promotion Rules (`freeside-os/packages`)
- **Merge commits only:** Disable squash and rebase merges so the PR's signed head commit SHA and author SSH signature remain intact in `main`'s history.
- **Require signed commits** and **require branches to be up to date before merging**.
- **`authorized_builders` file on `main`** (e.g. `.github/authorized_builders` in OpenSSH `allowed_signers` format): ALWAYS loaded from `main` (never from the PR ref), preventing attacker PRs from authorizing their own key.
- **Serialized promotion:** `promote-main.yml` triggers on `pull_request` `closed` (`merged == true`) with `concurrency: { group: publish-main, cancel-in-progress: false }`.
- **Promotion invariants checked before advancing `branches/main/head.toml`:**
  1. `staging/pr-<N>/attestation.toml` exists, its detached SSH signature verifies against `main`'s `authorized_builders`, and every changed package in the PR is present in `[packages]`.
  2. Attestation `commit` matches `pull_request.head.sha`, and `head.sha`'s git commit signature verifies against `authorized_builders` (or the builder key is explicitly authorized to attest for that commit).
  3. Each package's `recipe_sha256` in the attestation matches the merged `packages/<pkg>/` directory on `main`.
  4. Every dependency hash in `[packages.<name>.deps]` matches **either** another package in the same PR attestation (for intra-PR rebuilds) **or** the current `branches/main` tree; if any dependency drifted, promotion MUST fail and request a rebuild rather than publishing an ABI-mismatched binary.
- On PR close without merge, `cleanup-pr.yml` invokes `DELETE /branches/pr-<N>`.

### 7. `straylight-registry` Server Architecture

Add `straylight-registry` as a standard third binary inside `straylight/` (`src/bin/straylight-registry.rs`), shipped alongside `straylight` and `straylightd` with no feature gate for v1:

```toml
[[bin]]
name = "straylight-registry"
path = "src/bin/straylight-registry.rs"
```

Keep server dependencies lean (e.g. matching the existing synchronous `ureq` + std-thread model rather than pulling in a heavy async runtime if unnecessary). If the server later grows large or needs to be omitted from minimal images, split it out into a Cargo workspace (`straylight-core`, `straylight`, `straylight-registry`) or package it separately.

#### Storage, Verification & Auth Adapters
Keep `LocalDir` and `Gcs` speaking the **exact same HTTP protocol** (zero special cases in `straylight pkg upload` or `sync`) by isolating only three adapters:

1. **`StorageBackend` (`LocalDir` vs `Gcs`):**
   - **`LocalDir`:** Reads/writes a local filesystem directory using temp file + `sync_all` + `rename` with a `Mutex` + `flock` (mirroring GCS `ifGenerationMatch`). `POST /uploads/init` returns a local PUT URL (`/_incoming/<sha256>.tar.gz`) gated by a short-lived upload token so clients follow the same `init → PUT → commit` flow as GCS signed URLs. Optional `--static-read` also serves `GET /objects/*`, `/trees/*`, and `/branches/*` from disk so no separate HTTP server is needed for local development or QEMU testing.
   - **`Gcs`:** Thin REST JSON client using bearer tokens from the Cloud Run metadata server, `ifGenerationMatch` preconditions for compare-and-swap writes on `branches/<branch>/head.toml`, and IAM `signBlob` for short-lived V4 signed PUT URLs (no heavy GCP SDK required).
2. **`PrVerifier` (`LocalGit` vs `GitHubApi`):**
   - **`LocalGit`:** Reads `authorized_builders` from `--authorized-builders` and verifies commits/recipes directly against a local git checkout (`--packages-repo packages`) with zero GitHub API calls.
   - **`GitHubApi`:** Verifies PR open state, `head.sha`, commit signature, and `authorized_builders` fetched from `main` via the GitHub API.
3. **Admin route auth (`POST /promote`, `DELETE /branches/*`, `POST /gc`):**
   - **Local mode:** Loopback-only (`127.0.0.1` / `::1`) by default, or requires `--admin-token <token>` when bound to a non-loopback interface.
   - **GCP mode:** Enforced at the edge by Cloud Run IAM (GitHub Actions WIF/OIDC or Cloud Scheduler).

#### HTTP Endpoints (Explicit — No Bucket Event Triggers)

| Endpoint | Auth | Responsibility |
| :--- | :--- | :--- |
| `POST /uploads/init` | Attestation SSH sig (`main` `authorized_builders`) + `PrVerifier` | Accepts `attestation.toml` + `.sig`, verifies `pr` is open and `commit == head.sha` (no duplicate pkg names), and returns PUT URLs (GCS signed URL or local `/_incoming/<sha256>.tar.gz` token URL) for blobs not yet in `objects/tgz/`. |
| `PUT /_incoming/<sha256>.tar.gz` | Short-lived upload token (`LocalDir` only) | Streams tarball to `incoming/<sha256>.tar.gz` (size-capped, temp file + `sync_all` + `rename`). In `Gcs` mode, clients PUT directly to GCS instead. |
| `POST /uploads/commit` | Same attestation / upload token | Verifies actual `sha256` & `size` of every blob listed in `attestation.toml` (in `incoming/` or already in `objects/tgz/`), rejects the whole batch on any failure, promotes `incoming/` blobs to `objects/tgz/<sha256>.tar.gz` (no overwrite), deletes `incoming/` blobs, and atomically replaces `staging/pr-<N>/attestation.toml{,.sig}`. |
| `POST /branches/pr-<N>/publish` | Attestation / authorized builder | Reads `branches/main` head + tree and `staging/pr-<N>/attestation.toml{,.sig}` (confirming `commit == pr.head.sha`), overlays the batch using `repo_publish`, signs with key from GCP Secret Manager (or `--signing-key`), and CAS-writes `branches/pr-<N>/head.toml{,.sig}`. |
| `POST /promote` | Cloud Run IAM (or loopback / `--admin-token`) | Verifies promotion invariants, builds delta tree on current `branches/main`, signs, CAS-advances `branches/main/head.toml{,.sig}`, then deletes `branches/pr-<N>/` and `staging/pr-<N>/`. |
| `DELETE /branches/pr-<N>` | Cloud Run IAM (or loopback / `--admin-token`) | Deletes `branches/pr-<N>/` and `staging/pr-<N>/` when a PR closes or finishes merging. |
| `POST /gc` | Cloud Run IAM (or loopback / `--admin-token`) | Runs two-tier garbage collection sweep (Section 9). |
| `GET /objects/*`, `/trees/*`, `/branches/*` | Public (`--static-read` only) | Serves repository files directly from `--storage-dir` for local development and QEMU testing. In `Gcs` mode, object storage / CDN serves these directly. |

Container packaging uses a minimal image containing the static `straylight-registry` binary and `openssh-client` (for `ssh-keygen -Y verify`).

### 8. Bootstrapping `LocalDir` from Existing Artifacts

An existing local build output (`build/packages/`, `packages/`, and `system/profiles.toml`) seeds a working `LocalDir` repository without rebuilding packages or requiring cloud/GitHub setup:

1. **Generate a signing keypair:**
   ```bash
   straylight-registry keygen --output-dir build/keys
   ```
2. **Seed `branches/main` from existing tarballs:**
   ```bash
   straylight-registry generate \
     --packages-dir packages \
     --tarballs-dir build/packages \
     --profiles system/profiles.toml \
     --output build/repo \
     --branch main \
     --signing-key build/keys/<key_id>.key
   ```
   `straylight-registry generate` hashes each tarball, places it at `objects/tgz/<sha256>.tar.gz` (skipping blobs already present; hardlinking on the same filesystem with copy fallback), and writes signed `trees/<tree_hash>.toml{,.sig}` and `branches/main/head.toml{,.sig}`.
   - Pre-existing tarballs without `meta/build.toml` bootstrap cleanly: `generate` only requires tarball bytes (`sha256` + `size`), `package.manifest`, and `system/profiles.toml`.
   - Future PR `deps` checks compare against `[packages.<name>].sha256` in `trees/<tree_hash>.toml`, which is populated immediately for every bootstrapped package.
   - Backfilling `recipe_sha256` from `build/meta/packages-info.toml` is optional and not required to bootstrap.
3. **Start `straylight-registry serve` against `build/repo`:**
   ```bash
   straylight-registry serve \
     --storage-dir build/repo \
     --packages-repo packages \
     --listen 127.0.0.1:8080 \
     --signing-key build/keys/<key_id>.key \
     --authorized-builders packages/.github/authorized_builders \
     --static-read
   ```
4. **Local end-to-end smoke test:**
   - Install `build/keys/<key_id>.pub` into `/usr/lib/freeside/keys/default/` (or `/etc/freeside/keys/default/`).
   - Point `repos.toml` / `packages.toml` at `http://127.0.0.1:8080` (for QEMU slirp `http://10.0.2.2:8080`, set `allow_insecure_http = true` in dev `repos.toml`, since `is_loopback_http` only exempts `127.0.0.1`, `localhost`, and `[::1]`) and run `straylight sync`.
   - Rebuild one package, run `straylight pkg upload --pkg <name> --pr 1`, switch to `branch = "pr-1"` to verify, then call `POST /promote` and confirm `branches/main/head.toml` advances and `branches/pr-1/` is deleted.

### 9. Two-Tier Garbage Collection

Because `objects/tgz/` is content-addressed and shared across branches, promotion never copies blobs and PR deletion must never immediately delete blobs referenced by `main` or rollback trees:

1. **Tier 1 (Immediate on PR merge/close):** Delete `branches/pr-<N>/` and `staging/pr-<N>/`.
2. **Tier 2 (Scheduled `POST /gc`):**
   - Build the live reference set from every active `branches/*` head tree **plus** the last `N` retained `main` trees (default: last 20 trees or 30 days, whichever retains more).
   - Delete `objects/tgz/<sha256>.tar.gz` blobs absent from the live set **and** older than a 24-hour grace window (protecting in-flight uploads and syncs).
   - Delete orphaned `incoming/*` blobs older than 24 hours.
   - Retain `trees/<hash>.toml{,.sig}` matching the live set; prune older unreferenced tree manifests.

### 10. Security Boundaries

- **Key separation:** `straylight-registry`'s public upload routes (`/uploads/*`) never mint signatures for `branches/main/`. The Ed25519 release signing key lives in GCP Secret Manager and is only used after verifying either PR staging rules (for `branches/pr-<N>/`) or IAM-authenticated promotion checks (for `branches/main/`).
- **Zero static cloud credentials:** Developers authenticate to `/uploads/*` strictly via SSH Ed25519 attestations (no GCP IAM accounts or bucket creds). GitHub Actions authenticates to `/promote` and `DELETE /branches/pr-<N>` via Workload Identity Federation / OIDC.
- **No self-authorization:** `authorized_builders` is always fetched from `main`, never from the PR ref.
- **Immutable blobs:** `objects/tgz/<sha256>.tar.gz` writes use no-overwrite preconditions (`ifGenerationMatch=0` on GCS) and verify streamed SHA-256 + byte count before publication.
- **Trust honesty:** Builder attestations from developer machines prove *which authorized key built a tarball for a specific committed recipe*, not zero-trust reproducibility. Closing that gap (isolated CI builders or 2-of-N reproducible build attestations) is explicitly left cleanly composable on top of this same attestation schema.

---

## Deferred Scope (Post-v1)

- **Local source-only repository builds:** Building `community` packages locally via `straylight pkg build` against the active `default` tree (and importing into `straylightd`).
- **Third-party `binary_only = true` multi-repo sync:** Schema validation lands now; runtime syncing across multiple remote repositories is deferred until needed.
- **`casync` transport:** `.caidx` generation and chunk fetching under `objects/casync/`.
- **Dynamic key rotation & TUF freshness role:** Signed `keys.toml` replacing static `/usr/lib/freeside/keys/<repo>/*.pub` files, plus optional rollback/freeze protection (`sequence` + `expires_at`) if untrusted third-party mirrors are added later.
- **Isolated CI / reproducible build quorum:** Running untrusted/automated builds on dedicated runners and requiring matching `tarball_sha256` across independent builders before promoting to `main`.

---

## Implementation Plan

> [!NOTE]
> **Implementation Status:** Phases 1–4 (`LocalDirStorage` + `LocalGitPrVerifier`) are implemented and verified. Phase 5 (`Gcs` backend, `GitHubApi` verifier, and GCP/GHA hosting) is pending.
>
> - **GCS backend refactor note:** Before implementing `Gcs`, add an in-memory overlay entry point in `straylight/src/repo_publish.rs` taking `(RepoTreeManifest, BTreeMap<String, RepoPackage>)` so `publish_overlay_branch_locked` and `handle_promote` do not rely on local filesystem paths (`StorageBackend::root_dir` / `file_path_for_read`) or re-download blobs from GCS to generate `trees/<hash>.toml`.
> - **`straylight pkg upload` note:** When `--base-tree` is omitted, `upload.rs` currently fetches `branches/main/head.toml` unsigned (only populating the advisory `base_tree` field); verify `head.toml.sig` via `RepoClient` or pass `--base-tree` explicitly once production signing keys are deployed.

| Phase | Repository | Changes |
| :--- | :--- | :--- |
| **1. Core Schema & Local Client** | `straylight` | Update `repos.toml` / `ReposConfig` (`[repos.<name>]`, `branch`, `src_url`, `bin_url`, `binary_only`, namespacing validation); scope `RepoSecurityPolicy` & `load_trusted_keys` per repo; rename `channel.toml` → `head.toml` (`"freeside-head-v1\n"`) and local `tree.toml` → `/usr/lib/freeside/state.toml`; remove `sequence` / `channel_sequence` rollback checks; update `repo_publish` for `objects/tgz/<sha256>.tar.gz`, `branches/<branch>/`, `--base-tree`, and `--add-tarball`; remove `straylight repo`. |
| **2. Build Provenance** | `fstools` | Emit `meta/build.toml` (`pkg`, `version`, `recipe_sha256`, `src_commit`, `built_at`, `deps`) inside built `.tar.gz` archives reusing `build_meta.py`. |
| **3. Upload CLI & Registry** | `straylight` | Add `straylight pkg upload` (`init` → signed PUT → `commit` → `publish`, no `straylightd`) and `straylight-registry` (`serve`, `keygen`, `generate`, `sign`, `verify-attestation`; `StorageBackend` with `LocalDir` + `Gcs`, `PrVerifier` with `LocalGit` + `GitHubApi`, `--static-read`, loopback/`--admin-token` auth, explicit HTTP endpoints, two-tier GC, end-to-end `cargo test` against `LocalDir`). |
| **4. Installer & Docs Alignment** | `installer`, `docs` | Update `installer` references from `tree.toml` to `/usr/lib/freeside/state.toml` and `channel = "stable"` to `branch = "main"`. Update `docs/reference/file_schemas.md`, `docs/reference/profiles_registry.md`, and `docs/specifications/package_management.md` as implementation lands. |
| **5. Hosting & CI/CD** | `packages`, GCP | Provision GCS bucket (public read via CDN/LB, private write), Secret Manager Ed25519 key, Cloud Run deployment of `straylight-registry`, WIF/OIDC binding, Cloud Scheduler GC job, branch protection (merge commits only, signed commits, up-to-date branches), `.github/authorized_builders` on `main`, `promote-main.yml`, and `cleanup-pr.yml`. |
