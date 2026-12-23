# `fsdev`: Workspace Conductor & Unified CI Runner

`fsdev` is the host-only developer orchestrator for the Freeside OS multi-repository workspace. It replaces ad-hoc root `justfile` scripts with a dependency-aware DAG conductor that tracks host tool staleness alongside `fstools` artifact metadata (`packages-info.toml`, `sandbox-info.toml`, `live-info.toml`).

---

## 1. Tool Boundaries

| Tool | Scope | Responsibility |
| :--- | :--- | :--- |
| **`fsdev`** | Host workspace only | Workspace DAG planning, host tool builds (`cargo`, `uvx pex`), manifest checksum syncing, QEMU/disk orchestration, multi-repo git, unified CI, and `schema --json` export. |
| **`straylight`** | Ships in Freeside OS | Package manager, system state sync, registry publishing/signing, and privileged `systemd-nspawn` sandboxed package builds (depends on `fstools`). |
| **`fstools`** | Ships in `builder` group | Source-to-artifact primitives: manifest parsing, topological dep resolution, staleness math (`build_meta.py`), `sandbox build`, `image build`, `initrd build`, and package authoring helpers (`verify`, `create`, `audit`). |
| **`just`** | Per-package recipes | Executes self-contained build/package steps inside `packages/*/package.justfile`. |

---

## 2. Configuration (`freeside.toml` & `freeside.local.toml`)

Committed workspace defaults live in `freeside.toml` at the repository root. Developers may override any setting locally via a gitignored `freeside.local.toml` (deep-merged on load).

### Repositories (`[repos.<name>]`)
Each repository declares a `kind` (`rust`, `python-pex`, `python`, `packages`, `docs`, `meta`, `custom`), optional `binaries` (for Rust), and optional `package_sync` (`mode = "binary"` or `"source-tarball"`) so `fsdev` automatically updates `packages/<pkg>/package.manifest` checksums after host builds.

### Live ISO & QEMU (`[live]`, `[live.qemu]`, `[live.qemu.network]`)
- `live.disk`: Path to a raw virtual disk file (`build/disk.img`, auto-created as sparse `live.disk_size`) **or** a physical block device (e.g., `/dev/disk/by-id/usb-...`).
  - **Block-device safety:** `fsdev` checks `lsblk` and refuses if any partition on the device is mounted, prompts for confirmation before passing the device read-write to QEMU, and never deletes a block device on `fsdev live clean`.
- `live.qemu`: Configures `memory`, `cpus`, `ovmf`, `accel` (`auto` | `kvm` | `hvf` | `none`), `display`, and `extra_args`.
- `live.qemu.network`: Configures `mode` (`user` | `bridge` | `none`), `model` (default `virtio-net-pci`), `hostfwd` (for `user`), and `bridge` (for `bridge`).
- Use `fsdev live run --installed` to boot the target disk directly without attaching the Live ISO.

---

## 3. DAG Staleness & Confirmation Policy

1. **Fast host steps** (rebuilding stale `straylight`, `fstools`, `installer` and syncing their package manifests): **auto-rebuilt** automatically.
2. **Heavy OS steps** (rebuilding stale packages, `sandbox-root.tgz`, or `freeside-live.iso`): `fsdev` prints the minimal ordered plan with reasons and prompts for confirmation.
3. **Overrides:**
   - `--dry-run` (or `fsdev plan <target>`): preview the plan without executing.
   - `-y` / `--yes`: auto-approve heavy rebuilds.
   - `--no-rebuild`: skip heavy rebuilds and proceed with existing artifacts.
   - `--non-interactive` / `FSDEV_NON_INTERACTIVE=1`: fail cleanly (exit code `2`) instead of blocking on a prompt when heavy rebuilds require confirmation.

---

## 4. Wintermute & MCP Integration (`fsdev mcp` / `fsdev schema --json`)

`fsdev mcp` starts a multiplexed async JSON-RPC 2.0 stdio MCP server exposing the command registry from `schema.py` (`tools/list`, `tools/call`, `notifications/cancelled`):
* Concurrent calls run in separate `asyncio` tasks backed by async subprocesses (fast `fsdev_pkg_verify` calls never block behind slow `fsdev_pkg_build` calls).
* `notifications/cancelled` terminates the matching child subprocess (`SIGTERM`, then `SIGKILL`).
* Tools expose `annotations.readOnlyHint`, `_meta.affected_repos`, `_meta.lock_scope`, and optional `_workspace` / `_build_root` overrides so Wintermute's pre-call hook can materialize worktrees transparently.
* Cross-process `fcntl.flock` locks in `build/.locks/<scope>.lock` coordinate `pkg`, `sandbox`, `live`, and `host` builds across CLI and MCP clients.

`fsdev schema --json` remains available for lightweight static inspection.

---

## 5. Unified CI (`freeside-os/.github/actions/fsdev`)

Sub-repositories use the composite GitHub Action `freeside-os/.github/actions/fsdev@main`:

```yaml
- uses: freeside-os/.github/actions/fsdev@main
  with:
    command: ci
```

`fsdev ci --path .` auto-detects the repository type (`Cargo.toml` -> `cargo fmt`/`clippy`/`test`, `pyproject.toml` -> `uvx ruff check`/`pytest`, `packages/` -> `fstools pkg verify --all`, `docs` -> forbidden local file URI link check, `.github` -> `yamllint` + link check).
