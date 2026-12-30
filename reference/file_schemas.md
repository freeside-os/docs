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

[[sources]]
url = "https://example.com/src.tar.gz"   # string: remote source URL (exclusive with file and git)
checksum = { algorithm = "sha256", value = "<hex>" }  # table: verification checksum

# Alternative Local File Source:
# file = "config.patch"
# checksum = { algorithm = "sha256", value = "<hex>" }

# Alternative Git Source:
# git = "https://github.com/example/repo.git"
# ref = "v1.0.0"

[build]
dependencies = ["llvm", "make"]          # array of strings: build-time dependencies

[build.environment]
CFLAGS = "-O3"                           # key-value pairs: custom build variables
CONFIGURE_ARGS = "--prefix=/usr"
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

Stored in the `/etc` OverlayFS upperdir to declare the target profile, optional pinned tree hash, optional repository URL override, and additive applications. `straylight sync` never mutates this file.

```toml
[system]
profile = "dev"                          # string: baseline system profile
# branch = "main"                        # optional string: overrides repo branch (e.g. "pr-142")
# tree = "<tree_hash>"                   # optional string: omit (or "latest") to track branch head; set to pin/rollback
# repo = "http://10.0.2.2:8080"          # optional string: overrides default repo bin_url

[packages]
apps = [                                 # array of strings: additive remote packages
    "kitty",
    "firefox"
]

[packages.local.zlib]                    # table: local package staging overrides
path = "/var/cache/straylight/packages/zlib-1.3.1-1.tar.gz"
version = "1.3.1"
sha256 = "<tarball_sha256_hex>"          # required: verified before extraction
```

---

## 3b. Repository Configuration (`/etc/freeside/repos.toml`)

Repository definitions (`[repos.<name>]`) seeded at `/usr/share/freeside/etc/freeside/repos.toml` and exposed via OverlayFS at `/etc/freeside/repos.toml` for local overrides. Every repository must define `src_url` unless `binary_only = true` is explicitly set. Trusted Ed25519 keys are scoped per repo under `/usr/lib/freeside/keys/<repo>/*.pub` and `/etc/freeside/keys/<repo>/*.pub`.

```toml
[repos.default]
branch = "main"
src_url = "https://github.com/freeside-os/packages.git"
bin_url = "https://repo.freeside.os"
# keys_dir = "/usr/lib/freeside/keys/default"  # optional: directory of trusted *.pub Ed25519 keys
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
# cache_dir = "/var/cache/straylight/packages" # optional: package cache directory for fetched tarballs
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
desired_apps = ["kitty"]                 # array of strings: desired apps at sync time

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
mode = "0755"                            # string: UNIX file mode (for type = 'file')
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
state = "staging"                        # string: 'staging' | 'committing' | 'committed'
prev_gen = "@rootfs_gen0"                # string: active generation before sync
target_gen = "@rootfs_1_a1b2c3d4"        # optional string: target generation name
target_entry = "freeside-1-a1b2c3d4.conf" # optional string: /boot/loader/entries/ filename
staged_uki = "uki-7.1.3.efi"             # optional string: newly staged UKI filename
```

---

## 9. Package File Ownership Database (`/usr/lib/freeside/db/<pkg>.files` & `<pkg>.manifest`)

Versioned ledger of all relative paths (directories, regular files, symlinks, and hardlinks, with `/etc/...` relocated to `usr/share/freeside/etc/...`) owned by `<pkg>` inside a generation. Alongside `<pkg>.files`, `apply_package_tarball` also persists the package's `meta/package.manifest` at `/usr/lib/freeside/db/<pkg>.manifest` (and `remove_package` cleans up both files) so offline and cross-generation queries (`list`, `show`) always have full descriptions, groups, and dependency metadata.

### v2 Ledger Format (`# package-db version: 2`)

New writes emit a `# package-db version: 2` header followed by 7-column tab-separated (`TSV`) records:

`<type>\t<mode>\t<uid>\t<gid>\t<size>\t<digest>\t<path>`

* **`type`:** `d` (directory), `f` (regular file), `l` (symlink), or `h` (hardlink).
* **`mode`:** Octal UNIX permissions (e.g. `0755`, `0644`, `0777`).
* **`uid` / `gid`:** Numeric owner user and group IDs.
* **`size`:** Byte size for regular files (`0` for non-regular entries).
* **`digest`:** SHA-256 hex digest for regular files (`-` for directories, symlinks, and hardlinks).
* **`path`:** Generation-relative path without a leading slash.

```text
# package-db version: 2
d	0755	0	0	0	-	usr/share/freeside/etc/freeside
f	0755	0	0	2097152	<sha256_hex>	usr/bin/straylight
f	0644	0	0	512	<sha256_hex>	usr/share/freeside/etc/freeside/repos.toml
l	0777	0	0	0	-	usr/lib/systemd/system/sockets.target.wants/straylightd.socket
h	0755	0	0	0	-	usr/bin/straylight-cli
```

### v1 Backward Compatibility

During the transition from v1 to v2, readers (`apply_package_tarball`, `remove_package`, `show`, `restore`) remain backward-compatible with legacy v1 `<pkg>.files` ledgers: if the `# package-db version: 2` header is absent, each non-empty line is parsed as a bare relative path (`usr/bin/straylight`). New package installations and upgrades always write the v2 format.

---

## 10. Declarative Phase A Trigger (`/usr/lib/freeside/triggers/<name>.toml`)

Installed by base packages into `/usr/lib/freeside/triggers/*.toml` and executed once inside `@rootfs.next` via `unshare --net --ipc --uts --root=...` (falling back to `chroot`) + `env_clear()` when any `added ∪ updated ∪ removed` path matches a `watch` glob. Optional `for_each_dir` expands `exec` once per sorted subdirectory under that relative path (e.g. `usr/lib/modules/<kver>` for `depmod -a`).

```toml
[trigger]
name = "systemd-hwdb"
watch = ["usr/lib/udev/hwdb.d/*"]
exec = ["/usr/bin/systemd-hwdb", "--usr", "update"]
# for_each_dir = "usr/lib/modules"       # optional: appends each sorted subdir name to exec
```
