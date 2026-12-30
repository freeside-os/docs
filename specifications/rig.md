---
layout: default
title: Rig Architecture & Specification
parent: Specifications
nav_order: 5
description: Host workspace conductor, tool boundaries, internal architecture, extension cookbook, and unified CI.
---

# `rig`: Workspace Conductor & Unified CI Runner

`rig` is the host-only developer orchestrator for the Freeside OS multi-repository workspace. It replaces ad-hoc root `justfile` wiring with a verb-first CLI and a DAG conductor that tracks host-tool staleness alongside `fstools` artifact metadata (`packages-info.toml`, `sandbox-info.toml`, `live-info.toml`).

---

## 1. Tool Boundaries & Architectural Rationale

Freeside separates workspace orchestration, OS package management, artifact assembly, and per-package build recipes across four distinct layers:

```mermaid
flowchart LR
    rig["rig (Host Workspace Conductor)"] --> straylight["straylight (OS Package Manager & Sandbox Runner)"]
    rig --> fstools["fstools (Artifact & Staleness Primitives)"]
    straylight --> fstools
    straylight --> just["just (Per-Package Recipes)"]
```

| Tool | Scope | Responsibility |
| :--- | :--- | :--- |
| **`rig`** | Host workspace only | Workspace DAG planning (`build --dry-run`), host-tool builds (`cargo`, `uvx pex`), `package_sync` checksum syncing, QEMU/disk orchestration, multi-repo git, unified CI, and `rig mcp`. Never ships in Freeside OS. |
| **`straylight`** | Ships in Freeside OS | User-facing package manager, system state sync, registry publishing/signing, and privileged `systemd-nspawn` sandboxed package builds (depends on `fstools`). |
| **`fstools`** | Ships in OS & sandbox | Source-to-artifact primitives: manifest parsing, topological dep resolution, staleness math (`build_meta.py`), `sandbox build`, `image build`, `initrd build`, and package authoring helpers (`verify`, `create`, `audit`). |
| **`just`** | Per-package recipes | Executes self-contained `build` and `package` steps inside `packages/*/package.justfile`. |

### Why this split exists

1. **Operator-free staleness:** Developers should not have to remember when to rebuild `straylight`, `fstools`, `installer`, `sandbox-root.tgz`, or transitive package groups. `rig` computes the minimal DAG plan and conducts the build.
2. **End-user simplicity (`straylight` → `fstools`):** End users and package maintainers interact with `straylight` (similar to `paru` driving `makepkg`), while `straylight` invokes `fstools` behind the scenes for manifest resolution and artifact assembly.
3. **No host-compilation leakage (`source-tarball` vs `binary`):**
   * Native compiled tools (`straylight`, written in Rust) are built on the host against **glibc** for `rig` to run locally (`build/straylight`), but **cannot** be copied into a **Musl** OS image. Therefore `[repos.straylight]` uses `package_sync = { pkg = "straylight", mode = "source-tarball" }`: `rig build straylight` packs a deterministic `straylight-<version>.tar.gz` into `packages/straylight/` and updates its SHA256 in `package.manifest`, triggering `straylight` to recompile inside the Musl sandbox.
   * Pure-Python PEX zipapps (`fstools`, `installer`) have no native libc linkage, so they use `mode = "binary"`, copying the host-built PEX directly into `packages/<pkg>/`.
4. **Keeping `just` where it shines:** Per-package `package.justfile` recipes remain isolated, declarative, and easy to read inside `systemd-nspawn`, without `just` trying to act as a multi-repo workspace DAG engine.

---

## 2. Internal Architecture

`rig` is structured as a layered Python (`uv`) package under `rig/src/rig/`:

```mermaid
flowchart TD
    cli["cli/ (app.py, commands.py, utils.py)"] --> ws["workspace.py (Workspace Facade)"]
    mcp["mcp/ (registry.py, server.py)"] --> cli
    ws --> plan["planner.py (PackageGraph & DAG Planner)"]
    ws --> proj["projects/ (Project ABC, ProjectRegistry, profiles/)"]
    ws --> art["artifacts/ (Artifact ABC, packages, sandbox, live_iso)"]
    cli --> util["utils/ (pkg.py, disk.py, registry.py)"]
    proj --> core["core/ (ui.py, runner.py, metadata.py, locks.py)"]
    art --> core
    util --> core
    ws --> cfg["config.py (RigConfig & freeside.toml)"]
```

### Module Responsibilities

* **`config.py`**: Loads `freeside.toml` and deep-merges gitignored `freeside.local.toml` into `RigConfig`. Also provides `detect_single_repo()` for standalone CI checkouts without `freeside.toml`.
* **`workspace.py`**: Top-level `Workspace` facade combining `ProjectRegistry`, `planner.py`, and OS `Artifact`s (`packages`, `sandbox`, `live_iso`). Owns `evaluate_status()`, `resolve_build_target()`, `plan()`, `execute_plan()`, and guarded `clean()`.
* **`planner.py`**: Pure DAG planner (`PlanStep`, `PackageGraph`, `compute_plan`) and host-tool dependency sets (`SANDBOX_HOST_TOOLS`, `PKG_HOST_TOOLS`, `LIVE_HOST_TOOLS`), propagating `package_sync` updates from rebuilt host tools to affected package groups.
* **`projects/`**:
  * `base.py`: `Project` ABC defining common repository operations (`status()`, `build()`, `clean_paths()`, `clean()`, `lint()`, `test()`, `ci()`, `has_lint()`, `has_tests()`).
  * `registry.py`: `ProjectRegistry` and `_PROFILE_MAP`, mapping `kind` strings to `Project` subclasses and resolving `lint`/`test`/`ci` targets.
  * `git.py`: Multi-repo `setup_workspace()` (`rig utils workspace init`), `collect_git_status()`, `git_status()`, `git_diff()`, `git_pull()`, and `git_tag()`.
  * `profiles/`: Language and repo profiles — `rust.py` (`RustProject`), `python.py` (`PythonProject`, `PythonPexProject`), `packages.py` (`PackagesProject`), `content.py` (`DocsProject`, `MetaProject`, `CustomProject`).
* **`artifacts/`**:
  * `base.py`: `Artifact` ABC and `ensure_fstools_importable()`.
  * `packages.py`: `PackagesArtifact` (`straylight pkg build`, `packages-info.toml`).
  * `sandbox.py`: `SandboxArtifact` (`fstools sandbox build`, `sandbox-root.tgz`, `shell()` via `systemd-nspawn`).
  * `live_iso.py`: `LiveIsoArtifact` (`fstools image build`, `build_qemu_argv()`, strict QEMU `run()`).
* **`utils/`**:
  * `pkg.py`: `run_fstools_cmd()` wrapper for `rig utils pkg ...` authoring and diagnostic commands.
  * `disk.py`: `inspect_disk()` (strictly read-only with Btrfs subvolume allowlist & symlink confinement) and `update_uki()`, plus `lsblk` mount/block-device safety checks.
  * `registry.py`: Local signed repository helpers (`generate_local_repo`, `serve_local_registry`, `get_dev_pubkey`, `ensure_dev_keypair`) for `rig utils registry ...`.
* **`core/`**:
  * `ui.py`: Unified `StepRunner` context manager (`rich.live.Live` footer + rolling tail on TTY, plain/CI `::group::` output on non-TTY), `StepSkipped`, `StepCommandError`, `extract_metric()`, and post-summary failure digest with logs in `build/logs/rig/`.
  * `runner.py`: `run_cmd()` (routes through active `StepRunner` via `_ACTIVE_RUNNER` `ContextVar`), `build_progress()`, SHA256, manifest checksum sync, and local file-URI link check.
  * `metadata.py`: `host-tools-info.toml` tracking and source-input hashing.
  * `locks.py`: Cross-process `fcntl.flock` locks in `build/.locks/<scope>.lock` (`host`, `pkg`, `sandbox`, `live`).
* **`mcp/`**:
  * `registry.py`: Reflects Click commands/options and `@tool_meta` annotations into MCP tool schemas (`rig_*`).
  * `server.py`: Multiplexed async JSON-RPC 2.0 stdio MCP server supporting concurrent tasks, `notifications/cancelled` process termination, and `_workspace` / `_build_root` overrides.
* **`cli/`**:
  * `app.py`: Root Click group, `CliContext`, and `cli_entry()` clean error boundary (`RIG_DEBUG=1` to re-raise tracebacks).
  * `commands.py`: Top-level dev-loop verbs (`status`, `build`, `run`, `shell`, `clean`, `lint`, `test`, `ci`, `diff`, `pull`, `tag`, `mcp`).
  * `utils.py`: `rig utils` subgroups (`pkg`, `disk`, `registry`, `workspace`).

---

## 3. Extending `rig` (Developer Cookbook)

### A. Adding a New Language Profile (e.g., Go)

1. **Create a profile** in `rig/src/rig/projects/profiles/go.py` subclassing `Project`:
   ```python
   class GoProject(Project):
       is_buildable = True
       source_inputs = ("go.mod", "go.sum", "cmd", "internal", "pkg")

       def expected_artifacts(self) -> list[Path]:
           assert self.cfg is not None
           return [self.cfg.build_dir / b for b in self.repo_cfg.binaries]

       def lint_commands(self) -> list[tuple[str, list[str]]]:
           return [("go vet", ["go", "vet", "./..."])]

       def test_commands(self) -> list[tuple[str, list[str]]]:
           return [("go test", ["go", "test", "./..."])]

       def build(self, *, verbose: bool = False) -> None:
           ...  # build_progress + build_lock("host") + run_cmd + record_build()

       def clean_paths(self) -> list[Path]:
           ...

       def clean(self) -> None:
           ...
   ```
2. **Register it** in `_PROFILE_MAP` inside `rig/src/rig/projects/registry.py` (`"go": GoProject`).
3. **Add standalone CI detection** in `detect_single_repo()` inside `rig/src/rig/config.py` (e.g., `(target / "go.mod").is_file()` → `kind="go"`).
4. **Declare the repo** in `freeside.toml` (`[repos.<name>]` with `kind = "go"`), and add toolchain setup (e.g., `actions/setup-go`) before `freeside-os/.github/actions/rig@main` in that repo's `ci.yml`.
5. Everything else (`status`, `build`, `clean`, `lint`, `test`, `ci`, `diff`, `pull`, `tag`, `mcp`) works automatically. If the new tool feeds packages, `sandbox`, or `live-iso`, also add it to `PKG_HOST_TOOLS`, `SANDBOX_HOST_TOOLS`, or `LIVE_HOST_TOOLS` in `rig/src/rig/planner.py`.

### B. Adding a New OS Artifact

1. Subclass `Artifact` in `rig/src/rig/artifacts/<name>.py` and implement `status()`, `build()`, `clean_paths()`, and `clean()`.
2. Instantiate it on `Workspace` in `rig/src/rig/workspace.py` and wire its target name into `resolve_build_target()`, `plan()`, `execute_plan()`, and `clean()`.

### C. Adding a New Utility Command

1. Implement domain logic in `rig/src/rig/utils/<domain>.py` (keeping safety checks such as block-device guards and path confinement inside the helper).
2. Mount a Click command or subgroup in `rig/src/rig/cli/utils.py` decorated with `@tool_meta(read_only=..., affected_repos=..., lock_scope=..., agent_allowed=...)` so it is reflected into `rig mcp` automatically.

---

## 4. How `rig` Fits Freeside's SDLC

```mermaid
flowchart LR
    init["1. Bootstrap (rig utils workspace init)"] --> loop["2. Inner Dev Loop (rig lint / test / build)"]
    loop --> vm["3. OS & VM Verification (rig build live-iso / rig run)"]
    vm --> agent["4. Agentic Automation (wintermute via rig mcp)"]
    agent --> ci["5. Unified CI (freeside-os/.github/actions/rig)"]
    ci --> rel["6. Release & Maintenance (rig tag / rig clean)"]
```

1. **Workspace Bootstrap:** `rig utils workspace init` clones all configured sub-repositories from `freeside.toml`, and `.mise.toml` auto-syncs `rig/.venv` and `wintermute/.venv` on directory entry.
2. **Inner Dev Loop:** Developers edit code in sub-repos and run `rig lint`, `rig test`, `rig ci`, or `rig build <tool>`. `build` compiles artifacts only; `test` and `ci` own test execution.
3. **OS & VM Verification:** `rig status` inspects freshness across host tools, packages, sandbox, and Live ISO. `rig build live-iso --dry-run` previews the minimal DAG plan; `rig build live-iso` rebuilds stale host tools, affected package groups, and the ISO; `rig run` / `rig run --installed` boots QEMU, and `rig shell` opens an interactive `systemd-nspawn` sandbox shell for package debugging.
4. **Agentic Automation (`wintermute`):** Wintermute discovers workspace capabilities dynamically via `rig mcp`, running commands concurrently with `fcntl.flock` coordination and cancellation support.
5. **Unified CI:** Every repository's `.github/workflows/ci.yml` delegates to `freeside-os/.github/actions/rig@main`, which runs `rig ci --path .` with `::group::` markers and failure digests.
6. **Release & Maintenance:** `rig status`, `rig pull`, and `rig tag <v>` coordinate multi-repo releases; `rig clean <target> --dry-run` safely previews and reclaims build artifacts without touching `build/disk.img` unless `--include-disk` is passed.

---

## 5. Command Reference (Verb-First CLI)

### Global Options
All commands accept root flags: `--workspace PATH`, `-y/--yes`, `--no-rebuild`, `--dry-run`, `--non-interactive`, and `-v/--verbose`.

### Core Dev Loop
* `rig status [group] [--group GROUP] [--repo REPO] [--repos-only]` — Unified freshness across host tools, packages, sandbox, Live ISO, and git repositories (`-v`, `--json`). Wintermute's `/workspace` view consumes `rig status --repos-only --json`.
* `rig build [target] [--dry-run] [--outdated] [--pkg NAME] [--group GROUP] [--dependents PKG] [--keep-sandbox] [--force] [--skip-live-iso | --no-skip-live-iso] [--no-sandbox-rebuild]` — Build any target (compiles artifacts only; use `rig test` / `rig ci` for tests; captured output by default, pass `-v/--verbose` to stream, or `--dry-run` to preview the minimal DAG rebuild plan):
  * `all` (default) — full pipeline up through Live ISO (unless `[live].skip_live_iso = true`)
  * `tools` — all host tools (`straylight`, `fstools`, `installer`)
  * `straylight` | `fstools` | `installer` — single host tool
  * `sandbox` — compiler sandbox (`build/sandbox-root.tgz`)
  * `live-iso` (alias `live`) — Live ISO (`build/freeside-live.iso`)
  * `--outdated` — build all stale/missing OS packages across all non-excluded groups
  * `--pkg <name>` — single OS package inside sandbox
  * `--group <group>` — all OS packages in a group (e.g. `base`, `system`, `extra`)
  * `--dependents <pkg>` — reverse dependents of a package
  * `--keep-sandbox` — retain the extracted sandbox directory after package builds for debugging
  * `--force` — force rebuild even if up-to-date
  * `--skip-live-iso` / `--no-skip-live-iso` — toggle Live ISO assembly (defaults to `[live].skip_live_iso`)
  * `--no-sandbox-rebuild` — skip rebuilding `sandbox-root.tgz` when stale
* `rig run [--installed] [--disk PATH] [--memory SIZE]` — Ensure Live ISO is fresh and boot QEMU (`--installed` boots the target disk directly).
* `rig shell` — Interactive bash shell inside an extracted compiler sandbox (`systemd-nspawn`).
* `rig clean <tools|sandbox|live|packages|all|project> [--dry-run] [--include-disk] [--disk PATH] [--old] [-y/--yes]` — Clean workspace artifacts (target required; previews paths & sizes and prompts for confirmation; `--old` deletes orphaned/old-version package tarballs when cleaning `packages`; preserves `build/disk.img` unless `--include-disk`; never deletes block devices).

### Quality & CI (default: all repos, including `rig` itself)
* `rig lint [repo] [--all] [--path DIR] [--fail-fast] [-v/--verbose]` — Lint all repos by default, or pass a repo name / `--path <dir>`.
* `rig test [repo] [--all] [--path DIR] [--fail-fast] [-v/--verbose]` — Run tests for all repos by default, or pass a repo name / `--path <dir>`.
* `rig ci [repo] [--all] [--path DIR] [--fail-fast] [-v/--verbose]` — Full lint + test across all repos by default, or pass a repo name / `--path <dir>`.

Multi-step commands (`build`, `lint`, `test`, `ci`, `clean`, `utils workspace init`, `pull`, `tag`) render a Rich live progress footer, per-step status checklist, and a 1-line total on interactive TTYs (`-v/--verbose` adds a summary table after scrolled output), and emit plain ANSI-free output (with `::group::` / `::endgroup::` markers on GitHub Actions) in non-TTY/CI/MCP environments. Failed steps write full logs under `build/logs/rig/` and print a failure digest at the bottom.

### Multi-Repo Operations
* `rig diff [repo] [--no-pager]` — Show git diff across workspace and configured repos, or a single repo.
* `rig pull [repo] [-v/--verbose]` — Fast-forward pull across workspace and configured repos, or a single repo.
* `rig tag <tag> [repo]` — Create and push a git tag across all clean repos, or a single repo.

### Focused Toolboxes & Plumbing
* `rig utils pkg ...` — Package authoring & inspection (`verify`, `resolve`, `info`, `list`, `create`, `check-updates`, `audit`, `checksum`, `logs`).
  * `check-updates [PKGNAMES]... [--group GROUP] [--json] [--timeout SEC] [--workers N] [--include-prereleases] [--ignore PKG]` — Unified upstream version checker powered by `fstools` (`[upstream]` manifest overrides, GitHub, PyPI, GitLab, directory index scraping, and Anitya fallback). Wintermute's backend Package Watch calls `fstools pkg check-updates --json` directly, while LLM sessions invoke `rig utils pkg check-updates`.
  * `audit [TARGET|--all] [--group GROUP] [--json] [--min-severity critical|high|medium|low] [--only-fixed] [--ignore PKG]` — Unified CVE and checksum audit powered by `fstools` (Grype CycloneDX SBOM scan with explicit coverage reporting). Wintermute's backend Package Watch calls `fstools pkg audit --all --json` directly, while LLM sessions invoke `rig utils pkg audit`.
  * `list [--group GROUP] [--json]` — List packages/groups; `--json` emits manifest + built tarball inventory consumed by Wintermute.
* `rig utils disk ...` — Target disk / USB drive tools (`inspect`, `update-uki`).
* `rig utils registry ...` — Local signed repository generation & HTTP registry server (`generate`, `serve`, `pubkey`).
* `rig utils workspace init` — Bootstrap workspace & clone repos from `freeside.toml`.
* `rig mcp [--include-all] [--allow-root PATH]` — Multiplexed async stdio MCP server (`--allow-root` is repeatable to whitelist external workspace/build roots).

---

## 6. Configuration (`freeside.toml` & `freeside.local.toml`)

Committed workspace defaults live in `freeside.toml` at the repository root. Developers may override any setting locally via a gitignored `freeside.local.toml` (deep-merged on load).

* `[workspace]`: Configures GitHub org (`org`), workspace directories (`build_dir`, `packages_dir`, `output_dir`), and optional `exclude_groups` (default `[]`).
* `[sandbox]`: Configures compiler sandbox assembly (`mode = "tarball" | "packages"`, default `"tarball"`; `fetch_missing = false`; optional `repo_url`, `branch`, `cache_dir`, `public_key`, `keys_dir`, `allow_unsigned`, `allow_insecure_http`). Forwarded explicitly to `straylight pkg build` so workspace builds have a single source of truth without duplicating config. In `"packages"` mode, `rig` omits `sandbox-root.tgz` assembly from build plans and tracks readiness from `base`/`builder` packages directly.
* `[repos.<name>]`: Declares `kind` (`rust`, `python-pex`, `python`, `packages`, `docs`, `meta`, `custom`), optional `path`, `repo`, `optional`, `binaries`, and optional `package_sync` (`pkg`, `mode = "binary" | "source-tarball"`, optional `archive`).
* `[live]`, `[live.qemu]`, `[live.qemu.network]`: Configures `iso`, `disk` (raw file or physical block device with `lsblk` mount guards and clean protection), `disk_size`, `groups`, `skip_live_iso`, `memory`, `cpus`, `ovmf`, `accel`, `display`, `extra_args`, and networking (`mode` = `user` | `bridge` | `none`, `model`, `hostfwd`, `bridge`).

---

## 7. DAG Staleness & Confirmation Policy

1. **Fast host steps** (rebuilding stale `straylight`, `fstools`, `installer`): **auto-rebuilt** automatically.
2. **Heavy upstream steps** (stale compiler sandbox, transitive package groups, or destructive `clean`): `rig` prints the plan/paths and prompts for confirmation.
3. **Overrides:**
   * `--dry-run`: preview the plan/paths without mutating anything.
   * `-y` / `--yes` (**fail-open**): auto-approve confirmation gates.
   * `--no-rebuild`: skip heavy upstream rebuilds and proceed with existing artifacts.
   * `--non-interactive` / `RIG_NON_INTERACTIVE=1` (**fail-closed**): never prompt; abort with exit code `2` if confirmation is required without `--yes`.

---

## 8. Wintermute & MCP Integration (`rig mcp`)

`rig mcp` starts a multiplexed async JSON-RPC 2.0 stdio MCP server (`tools/list`, `tools/call`, `notifications/cancelled`):
* Concurrent calls run in separate `asyncio` tasks backed by async subprocesses.
* `notifications/cancelled` terminates the matching child subprocess (`SIGTERM`, then `SIGKILL`).
* Tools expose `annotations.readOnlyHint`, `annotations.destructiveHint`, `_meta.affected_repos`, `_meta.lock_scope`, and optional `_workspace` / `_build_root` overrides for isolated worktree execution.
* Cross-process `fcntl.flock` locks in `build/.locks/<scope>.lock` coordinate `pkg`, `sandbox`, `live`, and `host` builds across CLI and MCP clients.
* `build_cli_argv()` always runs subprocesses with `--non-interactive` / `RIG_NON_INTERACTIVE=1`, and transparently injects `--yes` only for commands marked `auto_yes=True` in `@tool_meta` (currently `build`, so building `base`/`builder` packages can rebuild `sandbox-root.tgz` without blocking). Commands that confirm physical block device writes (e.g. `utils disk update-uki`) keep `auto_yes=False` and remain fail-closed.
* Commands marked `mcp_blocked=True` (currently `clean`) are always excluded from `tools/list` — even with `rig mcp --include-all` — and rejected by `build_cli_argv()`.

---

## 9. Unified CI (`freeside-os/.github/actions/rig`)

Sub-repositories use the composite GitHub Action `freeside-os/.github/actions/rig@main`:

```yaml
- uses: freeside-os/.github/actions/rig@main
  with:
    command: ci
```

`rig ci --path .` auto-detects the repository type (`Cargo.toml` -> `cargo fmt`/`clippy`/`test`, `pyproject.toml` -> `uvx ruff check`/`pytest`, `packages/` -> `fstools pkg verify --all` via `build/fstools` → `uv run --project fstools` → `uvx`, `docs` -> forbidden local file URI link check, `.github` -> `yamllint` + link check).
