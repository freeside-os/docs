---
layout: default
title: File Schemas
parent: Reference
nav_order: 2
description: Authoritative schemas for manifests, tree definitions, and configuration files.
---

# Freeside OS: Configuration & Metadata Schemas

This document serves as the single source of truth for file formats, manifests, and structured configurations used across the Freeside OS ecosystem.

---

## 1. Package Manifest (`package.manifest`)

Stored under `packages/<name>/package.manifest` to declare metadata, compile/runtime dependencies, source locations, and verification hashes.

```toml
[package]
name = "pkg-name"                        # string: unique identifier
version = "1.0.0"                        # string: package version
description = "Short summary"            # string: descriptive summary
group = "base"                           # string: 'base' | 'builder' | 'system' | 'linux' | 'server' | 'desktop' | 'extra' | 'live-image'
dependencies = ["musl"]                  # array of strings: runtime dependencies
# meta = false                           # optional bool: allow 0 payload files in $DESTDIR (meta-packages)

[[sources]]
url = "https://example.com/src.tar.gz"   # string: remote source URL (exclusive with file and git)
checksum = { algorithm = "sha256", value = "<hex>" }  # table: verification checksum

# Alternative Local File Source:
# file = "config.patch"
# checksum = { algorithm = "sha256", value = "<hex>" }

# Alternative Git Source (cannot include checksum):
# git = "https://github.com/example/repo.git"
# ref = "v1.0.0"

[build]
dependencies = ["llvm", "make"]          # array of strings: build-time dependencies
# strip = true                           # optional bool: enable/disable centralized ELF stripping (default: true)

[build.environment]
CFLAGS = "-O3"                           # key-value pairs: custom build variables
CONFIGURE_ARGS = "--prefix=/usr"

# [security]                             # optional: Grype CycloneDX SBOM / CVE auditing metadata
# cpe = "cpe:2.3:a:vendor:product:*:*:*:*:*:*:*:*"
# skip_audit = false                     # optional bool: skip CVE scanning (e.g. first-party Freeside packages)
# ignore_cves = ["CVE-2025-0000"]        # optional array: suppressed false-positive CVEs

# [upstream]                             # optional: upstream version checker overrides (fstools pkg check-updates)
# strategy = "github"                    # e.g. 'github' | 'gitlab' | 'pypi' | 'directory' | 'anitya' | 'manual'
```

---

## 2. Package Build Recipe (`package.justfile`)

Stored under `packages/<name>/package.justfile` to define step-by-step commands to compile and package source codes.

```just
# package.justfile template

# Invoked to compile binary output
build:
    cd src-* && ./configure && make

# Invoked to stage binary output
package:
    cd src-* && make DESTDIR="$DESTDIR" install
```

---

## 3. Host Desired Target State (`/etc/freeside/packages.toml`)

Stored in the `/etc` OverlayFS upperdir to declare the target profile, optional pinned tree hash, optional repository URL override, and additive applications. The `straylight sync` CLI never mutates this file (though the Varlink `Sync` RPC updates it atomically when `add_packages`/`remove_packages` arguments are passed).

```toml
[system]
profile = "dev"                          # string: baseline system profile ('core' | 'server' | 'dev')
# branch = "main"                        # optional string: overrides repo branch (e.g. "pr-142")
# tree = "<tree_hash>"                   # optional string: omit (or "latest") to track branch head; set to pin/rollback
# repo = "http://10.0.2.2:8080"          # optional string: overrides default repo bin_url

[packages]
apps = [                                 # array of strings: additive remote packages
    "zsh",
    "podman"
]

[packages.local.zlib]                    # table: local package staging overrides
path = "/var/cache/straylight/packages/zlib-1.4-1.tar.gz"
version = "1.4"
sha256 = "<tarball_sha256_hex>"          # required: verified before extraction
```

---

## 3b. Repository Configuration (`/etc/freeside/repos.toml`)

Repository definitions (`[repos.<name>]`) seeded at `/usr/share/freeside/etc/freeside/repos.toml` and exposed via OverlayFS at `/etc/freeside/repos.toml` for local overrides. Every repository must define `src_url` unless `binary_only = true` is explicitly set. By default, trusted Ed25519 keys are scoped per repo under `/usr/lib/freeside/keys/<repo>/*.pub` and `/etc/freeside/keys/<repo>/*.pub` (setting `keys_dir` replaces that lookup list rather than appending to it).

```toml
[repos.default]
branch = "main"
src_url = "https://github.com/freeside-os/packages.git"
bin_url = "https://repo.freeside.os"
# binary_only = false                          # optional: set true to omit src_url
# public_key = "<ed25519_hex>"                 # optional: inline hex Ed25519 public key
# keys_dir = "/usr/lib/freeside/keys/default"  # optional: replaces default *.pub key directory lookup
# allow_unsigned = false                       # dev-only escape hatch
# allow_insecure_http = false                  # dev-only escape hatch (loopback http allowed)

# [repos.community]
# src_url = "https://example.com/community-packages.git"
```

---

## 3c. Straylight Configuration (`/etc/freeside/straylight.toml`)

Unified configuration for `straylight` and `straylightd` under `/etc/freeside/straylight.toml` (seeded with defaults from `/usr/share/freeside/etc/freeside/straylight.toml` via OverlayFS). All fields are optional and fall back to the defaults shown below.

```toml
[prune]
keep = 2                                 # integer: inactive, unpinned rollback generations to retain on prune
auto_prune = false                       # bool: automatically run prune after `straylight sync` commits
clean_cache = false                      # bool: also prune unreferenced cached tarballs & tree manifests during auto-prune

[sandbox]
mode = "tarball"                         # string: "tarball" (extract sandbox-root.tgz) | "packages" (assemble directly from base+builder tarballs)
fetch_missing = false                    # bool: in "packages" mode, pull missing base/builder tarballs from remote repo into cache
# repo_url = "https://repo.freeside.os"  # optional: overrides /etc/freeside/repos.toml [repos.default].bin_url when fetch_missing = true
# branch = "main"                        # optional: repository branch to pull missing sandbox packages from
# cache_dir = "/path/to/cache/packages"  # optional: defaults to $STRAYLIGHT_BUILDER_ROOT/cache/packages (or STRAYLIGHT_PKG_CACHE_ROOT)
# public_key = "<hex>"                   # optional: hex Ed25519 public key for manifest verification
# keys_dir = "/usr/lib/freeside/keys/default"  # optional: directory of trusted *.pub Ed25519 keys
# allow_unsigned = false                 # optional: allow unsigned remote manifests (dev/testing only)
# allow_insecure_http = false            # optional: allow non-HTTPS remote URLs (dev/testing only)
```

---

## 4. Host Actual State Ledger (`/usr/lib/freeside/state.toml`)

Generated automatically by `straylightd` inside each `@rootfs_<gen>_<hash>` generation before sealing `ro = true`. Because it lives inside `/usr`, rolling back a Btrfs generation automatically rolls back the active state ledger.

```toml
branch = "main"                          # string: tracked repository branch
tree = "<tree_hash>"                     # string: currently active tree hash
profile = "dev"                          # string: profile synced in this generation
synced_at = "1765911600"                 # string: UTC unix timestamp of synchronization
desired_apps = ["zsh"]                   # array of strings: desired apps at sync time

[local_overrides]                        # map: pkg -> sha256 of local overrides at sync time

[packages.musl]                          # table: packages present in this generation
version = "1.2.6"
sha256 = "<tarball_sha256_hex>"
```

---

## 5. Remote Branch Head (`branches/<branch>/head.toml`)

Maintained on upstream HTTP/storage endpoints (with detached Ed25519 signature `head.toml.sig` over `"freeside-head-v1\n"` + raw bytes) to point each rolling branch at its latest immutable tree.

```toml
branch = "main"                          # string: branch identifier ('main' | 'pr-<N>')
updated_at = "2026-12-20T19:00:00Z"      # string: upstream update timestamp (UTC ISO-8601)
latest_tree = "<tree_hash>"              # string: latest tree hash on this branch
tree_sha256 = "<sha256_hex>"             # string: SHA256 of trees/<tree_hash>.toml
```

---

## 6. Upstream Tree Manifest (`trees/<tree_hash>.toml`)

Maintained on upstream mirrors (with detached Ed25519 signature `trees/<tree_hash>.toml.sig` over `"freeside-tree-v1\n"` + raw bytes). Maps pre-flattened profiles and release-wide packages to content-addressed `objects/tgz/<sha256>.tar.gz` artifacts (and optional post-launch `casync` `.caidx` indices).

```toml
tree = "<tree_hash>"                     # string: deterministic Merkle root identifier

[profiles.dev]                           # table: pre-flattened profile package compositions
packages = ["musl", "systemd", "openssh", "rust"]

[packages.musl]                          # table: package artifact metadata
version = "1.2.6"
tarball = "objects/tgz/<sha256>.tar.gz"
sha256 = "<tarball_sha256_hex>"
size = 1048576                           # integer: exact tarball size in bytes
# description = "The musl C standard library" # optional: package summary from package.manifest
# group = "base"                         # optional: package group from package.manifest
# dependencies = []                      # optional: runtime dependencies from package.manifest
# src_commit = "<git_sha>"               # optional: clean git commit SHA from meta/build.toml
# recipe_sha256 = "<sha256_hex>"         # optional: deterministic recipe hash from meta/build.toml
# caidx = "objects/casync/<sha256>.caidx"  # optional: post-launch casync index
```

---

## 6b. Tarball Build Provenance (`meta/build.toml`) & PR Attestation (`attestation.toml`)

Embedded at `meta/build.toml` inside compiled `.tar.gz` packages by `fstools`:

```toml
pkg = "zlib"
version = "1.3.2"
recipe_sha256 = "<sha256_hex>"
src_commit = "<git_sha>"                 # present when built from a clean git package directory
built_at = "2026-12-20T18:55:00Z"

[deps]
musl = "<tarball_sha256_hex>"
```

Signed once per `straylight pkg upload` batch (`attestation.toml` + `attestation.toml.sig` via `ssh-keygen -Y sign -n freeside-pr`):

```toml
schema = "freeside-pr-attestation-v1"
pr = 142
commit = "<pr_head_git_sha>"
base_tree = "<main_tree_hash>"

[packages.zlib]
version = "1.3.2"
recipe_sha256 = "<sha256_hex>"
tarball_sha256 = "<tarball_sha256_hex>"
size = 1048576

[packages.zlib.deps]
musl = "<tarball_sha256_hex>"
```

---

## 7. Package Files Listing Schema (`meta/files.toml`)

Included inside compiled package tarballs at `meta/files.toml` to list regular files, symlinks, and hardlinks. `type` defaults to `"file"` if omitted.

```toml
[[files]]
path = "./usr/bin/kitty"                 # string: relative target path
type = "file"                            # string: 'file' | 'symlink' | 'hardlink'
sha256 = "<sha256_hex>"                  # string: file verification hash (for type = 'file')
size = 1048576                           # integer: size in bytes (for type = 'file')
mode = "0755"                            # string: UNIX file mode (for files and directories)
uid = 0                                  # integer: owner UID
gid = 0                                  # integer: owner GID

[[files]]
path = "./usr/lib/systemd/system/sockets.target.wants/straylightd.socket"
type = "symlink"
target = "../straylightd.socket"
uid = 0
gid = 0

[[files]]
path = "./usr/bin/kitty-hard"
type = "hardlink"
target = "./usr/bin/kitty"
```

---

## 8. Sync Transaction WAL (`/var/lib/freeside/sync-state.toml`)

Transient Write-Ahead Log maintained by `straylightd` during a `sync` transaction and removed upon clean commit. Its presence at boot triggers `straylight-recover.service` (`ConditionPathExists=/var/lib/freeside/sync-state.toml`) to clean up any interrupted staging artifacts.

```toml
state = "staging"                        # string: 'staging' | 'committing' (deleted on clean commit)
prev_gen = "@rootfs_gen0"                # string: active generation before sync
target_gen = "@rootfs_1_a1b2c3d4"        # optional string: target generation name
target_entry = "freeside-1-a1b2c3d4.conf" # optional string: /boot/loader/entries/ filename
staged_uki = "uki-7.4.efi"               # optional string: newly staged UKI filename
```

---

## 9. Package File Ownership Database (`/usr/lib/freeside/db/<pkg>.files` & `<pkg>.manifest`)

Versioned ledger of all relative paths (directories, regular files, symlinks, and hardlinks) owned by `<pkg>` inside a generation. Extraction relocates `/etc/...` to `usr/share/freeside/etc/...` and normalizes UsrMerge paths (`usr/sbin`/`sbin`/`bin` → `usr/bin`; `usr/lib64`/`lib64`/`lib` → `usr/lib`). Alongside `<pkg>.files`, `apply_package_tarball` also persists the package's `meta/package.manifest` at `/usr/lib/freeside/db/<pkg>.manifest` (and `remove_package` cleans up both files) so offline and cross-generation queries (`list`, `show`) always have full descriptions, groups, and dependency metadata.

### v2 Ledger Format (`# package-db version: 2`)

New writes emit a `# package-db version: 2` header followed by 7-column tab-separated (`TSV`) records:

`<type>\t<mode>\t<uid>\t<gid>\t<size>\t<digest>\t<path>`

* **`type`:** `d` (directory), `f` (regular file), `l` (symlink), or `h` (hardlink).
* **`mode`:** Octal UNIX permissions (e.g. `0755`, `0644`, `0777`), or `-` for hardlinks (`h`).
* **`uid` / `gid`:** Numeric owner user and group IDs, or `-` for hardlinks (`h`).
* **`size`:** Byte size for regular files (`f`), or `-` for non-regular entries (`d`, `l`, `h`).
* **`digest`:**
  * `f` (regular file): `sha256:<sha256_hex>` (the `sha256:` prefix is mandatory for verification).
  * `l` (symlink): `target:<link_target>`.
  * `h` (hardlink): `target:<relocated_target_path>`.
  * `d` (directory): `-`.
* **`path`:** Generation-relative path without a leading slash.

```text
# package-db version: 2
d	0755	0	0	-	-	usr/share/freeside/etc/freeside
f	0755	0	0	2097152	sha256:<sha256_hex>	usr/bin/straylight
f	0644	0	0	512	sha256:<sha256_hex>	usr/share/freeside/etc/freeside/repos.toml
l	0777	0	0	-	target:../straylightd.socket	usr/lib/systemd/system/sockets.target.wants/straylightd.socket
h	-	-	-	-	target:usr/bin/straylight	usr/bin/straylight-cli
```

### v1 Backward Compatibility

During the transition from v1 to v2, readers (`apply_package_tarball`, `remove_package`, `show`, `restore`) remain backward-compatible with legacy v1 `<pkg>.files` ledgers: if the `# package-db version: 2` header is absent, each non-empty line is parsed as a bare relative path (`usr/bin/straylight`). New package installations and upgrades always write the v2 format.

---

## 10. Declarative Phase A Trigger (`/usr/lib/freeside/triggers/<name>.toml`)

Installed by base packages into `/usr/lib/freeside/triggers/*.toml` and executed once inside `@rootfs.next` via `/usr/bin/unshare --mount --pid --fork --mount-proc --net --ipc --uts --root=<staging_root> -- <argv>` (falling back to `chroot` only if `/usr/bin/unshare` is absent) with `env_clear()`, `PATH=/usr/bin:/bin`, and `umask(0022)` when any `added ∪ updated ∪ removed` path matches a `watch` glob. `exec[0]` must reside under `/usr/bin/`, `/bin/`, or `/usr/libexec/`. Optional `for_each_dir` expands `exec` once per sorted subdirectory under that relative path (e.g. `usr/lib/modules/<kver>` for `depmod -a`).

```toml
[trigger]
name = "systemd-hwdb"
watch = ["usr/lib/udev/hwdb.d/*"]
exec = ["/usr/bin/systemd-hwdb", "--usr", "update"]
# for_each_dir = "usr/lib/modules"       # optional: appends each sorted subdir name to exec
```

---

## 11. Auxiliary Runtime & Registry State Files

* **`/var/lib/freeside/repo-state.toml`**: Persists last upstream repository check timestamp, remote tree hash, and soft-failed offline errors for `straylight status` and `straylight-check.timer`.
* **`/var/lib/freeside/pinned-generations.toml`**: List of `@rootfs_*` generation subvolume names protected from `straylight gen prune`.
* **`/var/lib/freeside/generation-names.toml`**: Map of `@rootfs_*` subvolume names to unique user-assigned generation labels (`straylight gen name`).
* **`/var/cache/straylight/restore-check.toml`**: Cached `straylight restore` integrity check results keyed by tree hash, generation, and timestamp.
* **`branches/main/history`**: Newline-delimited list of published `main` tree hashes written by `straylight-registry` and consulted by `POST /gc` retention logic.
