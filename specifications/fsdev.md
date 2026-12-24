# `fsdev`: Workspace Conductor & Unified CI Runner

`fsdev` is the host-only developer orchestrator for the Freeside OS multi-repository workspace. It provides a verb-first CLI and a DAG conductor that tracks host tool staleness alongside `fstools` artifact metadata (`packages-info.toml`, `sandbox-info.toml`, `live-info.toml`).

---

## 1. Tool Boundaries

| Tool | Scope | Responsibility |
| :--- | :--- | :--- |
| **`fsdev`** | Host workspace only | Workspace DAG planning, host tool builds (`cargo`, `uvx pex`), manifest checksum syncing, QEMU/disk orchestration, multi-repo git, unified CI, and `fsdev mcp`. |
| **`straylight`** | Ships in Freeside OS | Package manager, system state sync, registry publishing/signing, and privileged `systemd-nspawn` sandboxed package builds (depends on `fstools`). |
| **`fstools`** | Ships in `builder` group | Source-to-artifact primitives: manifest parsing, topological dep resolution, staleness math (`build_meta.py`), `sandbox build`, `image build`, `initrd build`, and package authoring helpers (`verify`, `create`, `audit`). |
| **`just`** | Per-package recipes | Executes self-contained build/package steps inside `packages/*/package.justfile`. |

---

## 2. Command Reference (Verb-First CLI)

### Core Dev Loop
* `fsdev status [group]` — Freshness across host tools, packages, sandbox, and Live ISO (`-v`, `--json`).
* `fsdev build [target] [--dry-run]` — Build any target (compiles artifacts only; use `fsdev test` / `fsdev ci` for tests; captured output by default, pass `-v/--verbose` to stream, or `--dry-run` to preview the minimal DAG rebuild plan):
  * `all` (default) — full pipeline up through Live ISO
  * `tools` — all host tools (`straylight`, `fstools`, `installer`)
  * `straylight` | `fstools` | `installer` — single host tool
  * `sandbox` — compiler sandbox (`build/sandbox-root.tgz`)
  * `live-iso` (alias `live`) — Live ISO (`build/freeside-live.iso`)
  * `stale` — all stale OS packages
  * `--pkg <name>` — single OS package inside sandbox
  * `--pkg-group <group>` — all OS packages in a group (e.g. `base`, `system`)
  * `--dependents <pkg>` — reverse dependents of a package
* `fsdev run [--installed] [--disk PATH] [--memory SIZE]` — Ensure Live ISO is fresh and boot QEMU (`--installed` boots the target disk directly).
* `fsdev shell` — Interactive bash shell inside the compiler sandbox (`systemd-nspawn`).
* `fsdev clean <tools|sandbox|live|packages|all|project> [--dry-run] [--include-disk] [-y/--yes]` — Clean workspace artifacts (target required; previews paths & sizes and prompts for confirmation; preserves `build/disk.img` unless `--include-disk`; never deletes block devices).

### Quality & CI (default: all repos)
* `fsdev lint [repo]` — Lint all repos by default, or pass a repo name / `--path <dir>`.
* `fsdev test [repo]` — Run tests for all repos by default, or pass a repo name / `--path <dir>`.
* `fsdev ci [repo]` — Full lint + test across all repos by default, or pass a repo name / `--path <dir>`.

Multi-step commands (`build`, `lint`, `test`, `ci`, `clean`, `utils workspace init`, `git pull`) render a Rich live progress footer and summary table on interactive TTYs, and emit plain ANSI-free output (with `::group::` / `::endgroup::` markers on GitHub Actions) in non-TTY/CI/MCP environments. Failed steps write full logs under `build/logs/fsdev/` and print a failure digest after the summary table.

### Focused Toolboxes & Plumbing
* `fsdev utils pkg ...` — Package authoring & inspection (`verify`, `resolve`, `info`, `list`, `create`, `check-updates`, `audit`, `checksum`, `logs`).
* `fsdev utils disk ...` — Target disk / USB drive tools (`inspect`, `update-uki`).
* `fsdev utils workspace init` — Bootstrap workspace & clone repos from `freeside.toml`.
* `fsdev git ...` — Multi-repo git (`status`, `diff`, `pull`, `tag`).
* `fsdev mcp` — Multiplexed async stdio MCP server.

---

## 3. Configuration (`freeside.toml` & `freeside.local.toml`)

Committed workspace defaults live in `freeside.toml` at the repository root. Developers may override any setting locally via a gitignored `freeside.local.toml` (deep-merged on load).

* `[repos.<name>]`: Declares `kind` (`rust`, `python-pex`, `python`, `packages`, `docs`, `meta`, `custom`), optional `binaries`, and optional `package_sync` (`mode = "binary"` or `"source-tarball"`).
* `[live]`, `[live.qemu]`, `[live.qemu.network]`: Configures `iso`, `disk` (raw file or physical block device with `lsblk` mount guards and clean protection), `disk_size`, `memory`, `cpus`, `ovmf`, `accel`, `display`, `extra_args`, and networking (`user` + `hostfwd`, `bridge`, `none`).

---

## 4. DAG Staleness & Confirmation Policy

1. **Fast host steps** (rebuilding stale `straylight`, `fstools`, `installer`): **auto-rebuilt** automatically.
2. **Heavy upstream steps** (stale compiler sandbox or transitive package groups): `fsdev` prints the minimal plan and prompts for confirmation.
3. **Overrides:** `--dry-run`, `-y/--yes`, `--no-rebuild`, `--non-interactive` / `FSDEV_NON_INTERACTIVE=1` (fails cleanly with exit code `2` instead of prompting).

---

## 5. Wintermute & MCP Integration (`fsdev mcp`)

`fsdev mcp` starts a multiplexed async JSON-RPC 2.0 stdio MCP server (`tools/list`, `tools/call`, `notifications/cancelled`):
* Concurrent calls run in separate `asyncio` tasks backed by async subprocesses.
* `notifications/cancelled` terminates the matching child subprocess (`SIGTERM`, then `SIGKILL`).
* Tools expose `annotations.readOnlyHint`, `_meta.affected_repos`, `_meta.lock_scope`, and optional `_workspace` / `_build_root` overrides for isolated worktree execution.
* Cross-process `fcntl.flock` locks in `build/.locks/<scope>.lock` coordinate `pkg`, `sandbox`, `live`, and `host` builds across CLI and MCP clients.

---

## 6. Unified CI (`freeside-os/.github/actions/fsdev`)

Sub-repositories use the composite GitHub Action `freeside-os/.github/actions/fsdev@main`:

```yaml
- uses: freeside-os/.github/actions/fsdev@main
  with:
    command: ci
```

`fsdev ci --path .` auto-detects the repository type (`Cargo.toml` -> `cargo fmt`/`clippy`/`test`, `pyproject.toml` -> `uvx ruff check`/`pytest`, `packages/` -> `fstools pkg verify --all`, `docs` -> forbidden local file URI link check, `.github` -> `yamllint` + link check).
