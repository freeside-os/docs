---
layout: default
title: Wintermute Architecture
parent: Specifications
nav_order: 6
description: System architecture, domain boundaries, stage-gate pipeline engine, and storage/runtime contracts for Wintermute.
---

# Wintermute Platform: System Architecture Specification

This document specifies the system architecture, domain boundaries, stage-gate pipeline engine, and storage/runtime contracts for **Wintermute**, the autonomous development platform for Freeside OS built on the **Google Antigravity Python SDK** (`google-antigravity`).

---

## 1. Architectural Blueprint & Hexagonal Layers

Wintermute uses a Pragmatic Hexagonal (Ports & Adapters) architecture under [wintermute/app/](https://github.com/freeside-os/wintermute/blob/main/app) so pure domain logic and pipeline state machines remain isolated from SDK, SQLite, git, and terminal specifics:

```mermaid
graph TD
    subgraph Inbound ["Inbound Adapters (CLI / REPL / Web)"]
        CLI["wintermute exec / ui / sessions / packages / budget / tools / pipelines / models / memory"]
        REPL["wintermute chat (Interactive REPL + Slash Commands)"]
    end

    subgraph Application ["Application Services & Ports"]
        Router["SessionRunnerService (Orchestrator / Fast-Path / Multi-Unit)"]
        Pipeline["WorkUnitPipelineEngine (Stage-Gate Machine)"]
        CostSvc["CostController (Budgets & Ledger)"]
        KnowSvc["KnowledgeService (Hybrid RRF Retrieval)"]
        PkgWatch["PackageWatchService (Upstream + Trivy CVE Watch)"]
        Ports["Protocol Ports (ports.py)"]
    end

    subgraph Domain ["Pure Domain Core (Zero I/O)"]
        Models["Task, WorkUnit, PipelineTemplate, StageSpec, KnowledgeEntry"]
        CostMath["TokenUsage & USD Cost Calculation (cost.py)"]
    end

    subgraph Outbound ["Outbound Adapters"]
        Harness["AntigravityHarnessAdapter (Policies, Hooks, Subagents, Sessions)"]
        JustSynth["JustToolSynthesizer (just --dump JSON AST + Semaphores)"]
        Storage["SQLiteStorageAdapter (WAL + FTS5 + sqlite-vec vec0)"]
        Pricing["PricingCatalogAdapter (models.dev / OpenRouter / Emergency Cache)"]
        Worktree["WorktreeManagerAdapter (Lazy Git Worktree / --no-worktree)"]
    end

    CLI --> Router
    REPL --> Router
    Router --> Pipeline
    Router --> CostSvc
    Router --> KnowSvc
    PkgWatch --> Router
    PkgWatch --> Ports
    Pipeline --> Ports
    Ports --> Outbound
    Application --> Domain
```

### Layer Responsibilities

1. **Domain Layer ([wintermute/app/domain/](https://github.com/freeside-os/wintermute/blob/main/app/domain)):** Consolidated 2-entity core (`Task`/`Session` and unified DAG-capable `WorkUnit` with append-only `WorkUnitAttempt` history) in [models.py](https://github.com/freeside-os/wintermute/blob/main/app/domain/models.py), strictly separated state machines in `session_state_machine.py` (where unresolvable session blockers converge to `WAITING_FOR_INPUT` with operator guidance) and `work_unit_state_machine.py` (8 pure execution states with live derived dependency readiness), and token/USD pricing math in [cost.py](https://github.com/freeside-os/wintermute/blob/main/app/domain/cost.py).
2. **Application Layer ([wintermute/app/application/](https://github.com/freeside-os/wintermute/blob/main/app/application)):**
   - **Ports ([ports.py](https://github.com/freeside-os/wintermute/blob/main/app/application/ports.py)):** Async `Protocol` contracts (`StoragePort` with field-scoped `patch_task`/`patch_work_unit` and atomic `retry_work_unit_in_place`, `AgentHarnessPort`, `WorktreePort`, `JustToolProviderPort`, `PricingCatalogPort`) and callback types.
   - **Session Reconciler & Snapshot ([session_reconciler.py](https://github.com/freeside-os/wintermute/blob/main/app/application/session_reconciler.py)):** Pure, idempotent convergence of SQLite + Git state producing one canonical `SessionSnapshot` shared across the Orchestrator ledger, Scheduler, and Web UI — auto-converging interrupted sessions with clean commits to `READY_FOR_REVIEW` and cleaning stale `.git/index.lock` files pre-turn.
   - **Orchestrator & Unified Executor ([session_runner_service.py](https://github.com/freeside-os/wintermute/blob/main/app/application/session_runner_service.py), `work_unit_executor.py`, `plan_mode.py`):** Routes tasks between Fast-Path and Live In-Turn Orchestration (`dispatch_work_unit`, `submit_work_unit_dag`, in-place `retry_work_unit`/`replace_work_unit`, `skip_work_unit`, `cancel_work_unit`, `resolve_work_unit`, `commit_verified_work_unit`, `complete_session`), rotates expired SDK `conversation_id`s, and performs idempotent per-repo PR approval.
   - **Scheduler & Watchdog ([scheduler.py](https://github.com/freeside-os/wintermute/blob/main/app/application/scheduler.py)):** Bounded concurrency with per-session `asyncio.Lock` serialization, SQLite-persisted `task_options`/`pending_interaction`/`queued_followups`, startup reconciliation, and a periodic drift + stall watchdog (`STAGE_STALLED`).
   - **Pipeline Engine ([pipeline.py](https://github.com/freeside-os/wintermute/blob/main/app/application/pipeline.py)):** Deterministic stage-gate runner owning strictly `WorkUnit` transitions and emitting typed `WorkUnitOutcomeKind` signals upward (never mutating `Task.status` directly), with `@hooks.stop` file-edit enforcement, automatic `pkg::logs` attachment, and pre-commit guards.
   - **Cost Controller ([cost_service.py](https://github.com/freeside-os/wintermute/blob/main/app/application/cost_service.py)):** Pre-turn and post-turn enforcement of per-task and daily USD budgets via targeted `patch_task()`, transitioning to `PAUSED_BUDGET` on limit breach and `PAUSED` on budget grant (never writing `RUNNING` directly).
   - **Knowledge Service ([knowledge_service.py](https://github.com/freeside-os/wintermute/blob/main/app/application/knowledge_service.py)):** Embeds notes with `gemini-embedding-001` (`768` dims) or offline deterministic hashing, primes `AGENT` prompts, captures automatic/explicit notes, and consolidates stale entries per `(domain, target)`.
   - **Package Watch Service ([package_watch_service.py](https://github.com/freeside-os/wintermute/blob/main/app/application/package_watch_service.py)):** Periodic and on-demand upstream version checks (`upstream_checker.py` via Anitya/GitHub), CycloneDX SBOM + `trivy` CVE scanning (`trivy_cve_scanner.py`), and automated upgrade/CVE remediation dispatch (`wintermute packages ...` and Web UI `/packages`).
3. **Bootstrap, Config & Telemetry ([wintermute/app/bootstrap/](https://github.com/freeside-os/wintermute/blob/main/app/bootstrap)):** Loads and merges [wintermute.toml](https://github.com/freeside-os/wintermute/blob/main/wintermute.toml) + `.wintermute/config.toml`, resolves markdown role files + overrides, validates `agentskills.io` skills, configures OpenTelemetry SDK + OTLP export ([telemetry.py](https://github.com/freeside-os/wintermute/blob/main/app/bootstrap/telemetry.py), defaulting to `otlp.duck-hamlet.ts.net` and configured in `wintermute.toml` as `groundcontrol.duck-hamlet.ts.net`), and wires the dependency container ([container.py](https://github.com/freeside-os/wintermute/blob/main/app/bootstrap/container.py)).
4. **Outbound Adapters ([wintermute/app/adapters/outbound/](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound)):** Concrete implementations of every port (`antigravity_harness.py`, `just_synthesizer.py`, `sqlite_storage.py`, `pricing_catalog.py`, `worktree_manager.py`, `network_client.py`, `upstream_checker.py`, `trivy_cve_scanner.py`, `github_pr.py`).
5. **Inbound Adapters ([wintermute/app/adapters/inbound/](https://github.com/freeside-os/wintermute/blob/main/app/adapters/inbound)):**
   - Click + Rich CLI and REPL ([main.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/inbound/cli/main.py), [ui.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/inbound/cli/ui.py)) with `ui`, `packages`, `sessions`, `budget`, `tools`, `pipelines`, `models`, and `memory` commands, plus `active_server_lease` ownership indicators.
   - BlackSheep + Uvicorn Web Mission Control & Admin Console ([web/__init__.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/inbound/web/__init__.py)) using server-rendered Jinja2, vendored Pico CSS / HTMX / Alpine.js, SSE with `Last-Event-ID` replay via `EventBus` ([event_bus.py](https://github.com/freeside-os/wintermute/blob/main/app/application/event_bus.py)), and `SessionScheduler` ([scheduler.py](https://github.com/freeside-os/wintermute/blob/main/app/application/scheduler.py)) for bounded concurrent execution, parallel `WorkUnit` fan-out (`mode="multi"`), async HITL, package watch/CVE dashboards (`routes_packages.py`), and `READY_FOR_REVIEW` merge gating (`ff` / `no-ff`), protected by loopback-by-default binding, `WINTERMUTE_WEB_TOKEN` auth, CSRF tokens, and path canonicalization.

---

## 2. Three-Tier Configuration, Roles & `agentskills.io` Skills

Configuration separates infrastructure, role permissions, and reusable workflows cleanly:

| Tier | Source Files | Responsibility |
| :--- | :--- | :--- |
| **Platform & Pipelines** | [wintermute.toml](https://github.com/freeside-os/wintermute/blob/main/wintermute.toml), `.wintermute/config.toml` | `[models.*]` profiles (Gemini API, Vertex AI, `openai_compat`, `litert`), `[agents.*]` model/`thinking_level`/`compaction_token_threshold`/budget defaults, `[cost]`, `[memory]`, `[telemetry]`, `[concurrency.build_locks]`, `[pipeline]` templates, and `domain_defaults`. |
| **Role Definitions** | `wintermute/agents/<role>.md`, `.wintermute/agents/<role>.md` | YAML frontmatter (`description`, `read_only`, `thinking_level`, `compaction_token_threshold`, `skills`, `allowed_subagents`, `allowed_tools`, `denied_tools`) + markdown system instructions. Supports `@domain`, `@read_only`, and glob tool patterns. |
| **Agent Skills** | `wintermute/skills/<skill>/SKILL.md`, `.wintermute/skills/<skill>/SKILL.md` | Follows the [agentskills.io](https://agentskills.io/) specification (`name`, `description` frontmatter) surfaced via SDK `skills_paths` for progressive disclosure and stage prompt injection. |

---

## 3. Pluggable Stage-Gate Pipelines & SDK Enforcement

### Stage-Gate Templates

| Template | Default Domains | Flow & Invariants |
| :--- | :--- | :--- |
| **`package_lifecycle`** | `packages` | `scaffold_or_edit` -> `static_verify` (`pkg::verify`, `pkg::resolve`) -> `sandbox_build` (`pkg::build`) -> `troubleshoot_build` (`run_only_on_failure = true`, `attach_build_logs = true`) -> `compliance_review` (`read_only`, `pass_git_diff`, `on_fail_goto = "scaffold_or_edit"`) -> `commit` |
| **`tdd_coding`** | `straylight`, `installer`, `fstools`, `wintermute` (`complex`) | `write_tests` (test-file scope guard) -> `implement` (dirty-worktree aware) -> `validate_green` (`@domain_test`) -> `review` (`read_only`, `pass_git_diff`, `on_fail_goto = "implement"`) -> `commit` |
| **`standard_change`** | `docs`, plus `simple` code fixes | `implement` (`doc_writer` when `domain == "docs"`) -> `validate_1` (`@domain_test`) -> `review` (`read_only`, `pass_git_diff`, `on_fail_goto = "implement"`) -> `commit` |
| **`verify_and_commit`** | Recovery | `validate_existing` (`@domain_test`) -> `troubleshoot_existing` (on fail) -> `review` (`read_only`, `pass_git_diff`, `on_fail_goto = "troubleshoot_existing"`) -> `commit` |
| **`investigation_audit`** | Explicit | `research` -> `synthesize` (both `read_only = true`, zero commits or mutations) |

### Antigravity SDK Guardrails ([antigravity_harness.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/antigravity_harness.py))

* **Capabilities & Subagents:** `CapabilitiesConfig` explicitly enables filtered built-in tools (`read_only` stages strip `edit_file`, `create_file`, and `run_command`), populates `SubagentConfig` targets from `allowed_subagents`, and propagates role `AgentRoleConfig.thinking_level` (or escalation override via `GeminiModelOptions.thinking_level`) onto Gemini/Vertex targets.
* **Deny-First Exact Policy:** Constructs ordered `PolicyBuilder` rules: blocks raw `cargo`/`pytest`/`straylight`/`fstools` invocations inside `run_command` via `should_block_raw_command`, applies explicit denies (`read_only` writes + `denied_tools`), adds exact `policy.allow(name)` entries for allowed synthesized `just_*` and built-in tools, and finishes with `policy.deny("*", ..., name="deny_all")`.
* **Runtime Hooks & Sessions:** Attaches `@hooks.stop` (verifying worktree edits before allowing stop), `@hooks.pre_tool_call_decide` (lazy sub-repo materialization prior to writes), `@hooks.on_interaction` (interactive clarification routing), `@hooks.on_compaction`, Antigravity SDK `get_otel_hooks()` tracing, and 36-char UUID4 `conversation_id` persistence with `SessionContinuationMode.CREATE_OR_RESUME`.

---

## 4. Tool Synthesis, Unified State & Worktree Isolation

* **Just AST Synthesis & Host Network Egress ([just_synthesizer.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/just_synthesizer.py), [network_client.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/network_client.py)):** Inspects `just --dump --dump-format json`, maps recipe targets and parameters into typed async Python callables with `inspect.Signature` (strictly blocking `bootstrap::*` and `sandbox::*` recipes so agents never rebuild the bootstrap or compiler sandbox), normalizes `packages/<pkg>` targets to bare `<pkg>` names, preserves intermediate empty optional positional parameters, resolves `pkg_name` <-> `target` aliases safely, falls back from `pkg::verify` to `pkg::verify-all` when untargeted, and enforces `asyncio.Semaphore` build locks (`pkg::build`, `pkg::build-group`, `live::build`, `live::run`). While `run_command` remains strictly offline-sandboxed (`enable_sandbox=True`), host-side `http_fetch` routes through `NetworkEgressClient`, enforcing `[network]` `allowed_domains`/`denied_domains` and logging peer `ip:port`, status, and bytes to OpenTelemetry and SQLite `task_events` (`NETWORK_EGRESS`).
* **Guarded No-Op Confirmation, Lifecycle Control & Canonical Ledger ([session_runner_service.py](https://github.com/freeside-os/wintermute/blob/main/app/application/session_runner_service.py), [session_reconciler.py](https://github.com/freeside-os/wintermute/blob/main/app/application/session_reconciler.py)):** Exposes `retry_work_unit` / `replace_work_unit` (atomic in-place retries archiving prior history in `work_unit_attempts`), `skip_work_unit`, `cancel_work_unit`, `resolve_work_unit`, `commit_verified_work_unit`, `complete_session`, and `get_work_unit_status()` to `orchestrator`. Both the orchestrator ledger and the Web UI render the exact same reconciled `SessionSnapshot`.
* **Package Tool Consolidation:** [fstools/src/fstools/pkg.py](https://github.com/freeside-os/fstools/blob/main/src/fstools/pkg.py) and [just/pkg.just](https://github.com/freeside-os/freeside/blob/main/just/pkg.just) expose `audit` (OSV.dev), `checksum`, `logs`, `verify`, `verify-all`, `resolve`, `build`, `create`, `convert`, `info`, and `list`.
* **Unified SQLite + Hybrid Memory ([sqlite_storage.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/sqlite_storage.py)):** WAL-mode database holding `tasks`, unified `work_units` (with embedded DAG `key`/`depends_on`/`file_scopes`), append-only `work_unit_attempts`, persisted `queued_followups`, `subagent_runs`, `task_events`, `task_messages`, `cost_ledger`, `monthly_spend`, `model_pricing_cache`, `runtime_settings`, `knowledge_entries`, `knowledge_fts` (`FTS5`), and `knowledge_vec` (`sqlite-vec` `vec0` with pure-Python cosine fallback), fused via Reciprocal Rank Fusion (`k = 60`). Also supports `reset_current_month_budget()` to clear current-month ledger/rollups and extra budget grants/overrides.
* **Worktree & Build Isolation ([worktree_manager.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/worktree_manager.py)):** Provisioned lazily under `.wintermute/worktrees/<task_id>` with copied root `justfile` / `just/` (preventing symlink canonicalization from escaping back to the host workspace), per-sub-repo `git worktree add -B wintermute/<task_id>`, rebase-before-ff onto `main` with `commit.gpgsign=false`, and isolated `build/workspace/<task_id>` directories.

---

## 5. Database Entity-Relationship (ER) Diagram

For full column definitions, indices, and extension guides (adding new roles, skills, tools, and pipelines), see [wintermute/docs/architecture.md](https://github.com/freeside-os/wintermute/blob/main/docs/architecture.md).

```mermaid
erDiagram
    tasks ||--o{ work_units : "decomposes into"
    tasks ||--o{ subagent_runs : "executes turns"
    tasks ||--o{ task_events : "emits audit trail"
    tasks ||--o{ task_messages : "stores conversation"
    tasks ||--o{ cost_ledger : "accrues spend"
    work_units ||--o{ subagent_runs : "runs stage turns"
    knowledge_entries ||--|| knowledge_fts : "indexed in FTS5 (rowid)"
    knowledge_entries ||--o| knowledge_vec : "indexed in vec0 (rowid)"

    tasks {
        TEXT id PK
        TEXT title
        TEXT description
        TEXT status
        TEXT domain
        TEXT target
        REAL total_tokens
        REAL total_usd_cost
        REAL extra_usd_granted
        REAL max_usd
        TEXT conversation_id
        TEXT updated_at
    }

    work_units {
        TEXT id PK
        TEXT task_id FK
        TEXT title
        TEXT status
        TEXT pipeline_template
        INTEGER current_stage_index
        TEXT assigned_role
        TEXT stage_conversations_json
        TEXT last_gate_passed_at
        TEXT last_file_modified_at
    }

    subagent_runs {
        TEXT id PK
        TEXT task_id FK
        TEXT work_unit_id FK
        TEXT role
        TEXT model_id
        INTEGER total_tokens
        REAL usd_cost
        TEXT status
    }

    cost_ledger {
        INTEGER id PK
        TEXT timestamp
        TEXT task_id FK
        TEXT subagent_run_id FK
        TEXT model_id
        INTEGER total_tokens
        REAL usd_cost
    }

    monthly_spend {
        TEXT month PK
        REAL total_usd
        INTEGER total_tokens
        TEXT updated_at
    }

    runtime_settings {
        TEXT key PK
        TEXT value
        TEXT updated_at
    }

    model_pricing_cache {
        TEXT model_id PK
        REAL input_per_1m_usd
        REAL output_per_1m_usd
    }

    knowledge_entries {
        TEXT id PK
        TEXT category
        TEXT domain
        TEXT target
        TEXT title
        TEXT content
        BLOB embedding_blob
    }
```

For operational commands and REPL usage, see the [Wintermute Platform Guide](../guides/wintermute.md).
