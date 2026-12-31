---
layout: default
title: Wintermute AI Harness
parent: Developer Guides
nav_order: 5
description: Operate and configure the Wintermute autonomous agentic development platform.
---

# Wintermute Platform Guide

Wintermute is the autonomous agentic development platform and harness for Freeside OS. Built on the **Google Antigravity Python SDK** (`google-antigravity`), it automates development, package maintenance, testing, troubleshooting, and documentation workflows across all Freeside repositories (`packages`, `straylight`, `installer`, `fstools`, `wintermute`, and `docs`).

---

## 1. Hexagonal Architecture

Wintermute follows a strict hexagonal architecture inside [wintermute/app/](https://github.com/freeside-os/wintermute/blob/main/app):

1. **Domain ([wintermute/app/domain/](https://github.com/freeside-os/wintermute/blob/main/app/domain)):** Consolidated 2-entity model (`Task`/`Session` and unified DAG-capable `WorkUnit` with append-only `WorkUnitAttempt` history), strictly separated `Session` and `WorkUnit` state machines (`session_state_machine.py`, `work_unit_state_machine.py`), token/USD cost calculators (`cost.py`), and diagnostic-preserving output/diff compaction (`text_compaction.py`).
2. **Application Services & Ports ([wintermute/app/application/](https://github.com/freeside-os/wintermute/blob/main/app/application)):**
   - **Session Reconciler & Watchdog ([session_reconciler.py](https://github.com/freeside-os/wintermute/blob/main/app/application/session_reconciler.py), [scheduler.py](https://github.com/freeside-os/wintermute/blob/main/app/application/scheduler.py)):** Continuously reconciles SQLite + Git into a single canonical `SessionSnapshot` shared by the Orchestrator and Web UI, persists queued follow-ups/options/HITL prompts across restarts, auto-converges interrupted sessions with clean commits to `READY_FOR_REVIEW`, and detects runtime drift or stalled stages (`STAGE_STALLED`).
   - **Pluggable Pipeline Engine ([pipeline.py](https://github.com/freeside-os/wintermute/blob/main/app/application/pipeline.py)):** Executes declarative stage-gate pipelines for each `WorkUnit` with isolated per-stage turns, complexity-scaled memory priming, SDK `@hooks.stop` gates, and pre-commit verification enforcement.
   - **Session Runner & Unified Executor ([session_runner_service.py](https://github.com/freeside-os/wintermute/blob/main/app/application/session_runner_service.py), `work_unit_executor.py`, `plan_mode.py`):** Routes user turns through `orchestrator` (`neon`, `medium` thinking) for conversational Q&A, Plan Mode review, single/batched/DAG `WorkUnit` execution, in-place retries (`retry_work_unit`/`replace_work_unit`), explicit `skip_work_unit`/`cancel_work_unit`, and escalation recovery. When an unresolvable escalation needs operator input, the session pauses cleanly in `WAITING_FOR_INPUT`.
   - **Cost Controller ([cost_service.py](https://github.com/freeside-os/wintermute/blob/main/app/application/cost_service.py)):** Enforces task and daily USD budgets with pause/top-up resumption (`PAUSED_BUDGET`).
   - **Knowledge Service ([knowledge_service.py](https://github.com/freeside-os/wintermute/blob/main/app/application/knowledge_service.py)):** Provides context priming, explicit/automatic note capture, and target consolidation.
   - **Package Watch Service ([package_watch_service.py](https://github.com/freeside-os/wintermute/blob/main/app/application/package_watch_service.py)):** Runs upstream version checks (`fstools pkg check-updates`) and CVE scans (`fstools pkg audit`), dispatching upgrade or CVE remediation tasks on demand or on schedule.
3. **Outbound Adapters ([wintermute/app/adapters/outbound/](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound)):**
   - **Antigravity SDK Harness ([antigravity_harness.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/antigravity_harness.py)):** Maps role definitions to `LocalAgentConfig` (with upfront `ModelTarget` / `GeminiAPIEndpoint` / `VertexEndpoint` + `service_tier`), `LocalOpenAIAgentConfig`, or `LiteRTAgentConfig` with per-role `thinking_level`, `TemplatedSystemInstructions`, `CompactionConfig`, `RetryConfig`, `ToolOutputTruncationConfig`, `.wintermute/appdata` isolation (`app_data_dir`), deterministic tool/skill ordering, exact allowlist policies, raw build-command guards, scoped `SubagentConfig` wiring, `@hooks.pre_tool_call_decide` worktree materialization, `@hooks.post_tool_call` / `@hooks.on_tool_error` telemetry, `@hooks.on_interaction` structured selection, `sandbox_status` verification, and session continuation (`conversation_id`).
   - **Rig Tool Synthesizer ([rig_synthesizer.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/rig_synthesizer.py)):** Introspects `rig`'s MCP/command schema into typed Python `rig_*` tools scoped per role and domain (with output compaction and per-scope `build_locks`), plus `dispatch_work_unit` and `escalate_to_orchestrator`.
   - **Worktree Manager ([worktree_manager.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/worktree_manager.py)):** Manages ephemeral per-task workspaces (`.wintermute/worktrees/<task_id>` with lazy `git worktree add`, plus `--no-worktree` direct mode) and isolated `build/workspace/<task_id>` outputs.
   - **SQLite Storage ([sqlite_storage.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/sqlite_storage.py)):** Unified persistence for tasks, work units, subagent runs, audit events, cost ledger, model pricing cache, and hybrid `FTS5` + pure-Python cosine similarity memory.
   - **Auto-Pricing Catalog ([pricing_catalog.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/outbound/pricing_catalog.py)):** Syncs live model rates from `models.dev` (prioritizing first-party vendor rates such as `google` / `google-vertex` over third-party proxy resellers) with `[models.<alias>.pricing]` overrides, LiteLLM JSON fallback, and updated tier emergency rates.
4. **Inbound CLI, REPL & Web Mission Control ([wintermute/app/adapters/inbound/](https://github.com/freeside-os/wintermute/blob/main/app/adapters/inbound)):**
   - **CLI & REPL ([cli/main.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/inbound/cli/main.py)):** Click + Rich terminal interface supporting `chat`, `exec`, `ui`, `sessions`, `packages`, `budget`, `tools`, `pipelines`, `models`, and `memory`, displaying `active_server_lease` ownership when sessions run under the web server.
   - **Web Mission Control & Admin Console ([web/__init__.py](https://github.com/freeside-os/wintermute/blob/main/app/adapters/inbound/web/__init__.py)):** BlackSheep + Uvicorn + Jinja2 + vendored Pico CSS / HTMX / Alpine.js browser UI on `127.0.0.1:8420` with live SSE (`Last-Event-ID` replay), parallel `WorkUnit` inspection, inline HITL replies, `READY_FOR_REVIEW` diff review & Approve/Land (`ff` / `no-ff`), budget/pricing governance, lock/worktree operations, platform introspection, and hybrid memory administration. Non-loopback bindings require `WINTERMUTE_WEB_TOKEN`.

---

## 2. Configuration, Roles & AgentSkills

Wintermute uses a clean three-tier configuration model:

- **Platform & Pipeline Config ([wintermute.toml](https://github.com/freeside-os/wintermute/blob/main/wintermute.toml) + `.wintermute/config.toml`):** Defines `[workspace]` (`app_data_dir`, `tool_output_max_tokens`, `use_rtk` — surfaced on `/admin/platform#rtk` with `wintermute.rtk.available` / `wintermute.rtk.rewrites` OTel metrics), `[retry]` (`RetryConfig`), `[models.*]` profiles (Gemini with optional `service_tier`, `max_output_tokens`, and `[models.*.pricing]` overrides, Vertex, local OpenAI-compatible, LiteRT), `[agents.*]` defaults (`model`, `thinking_level`, `compaction_token_threshold`, and token/call budgets including `max_input_tokens` / `max_output_tokens`), `[cost]` (including `billing_timezone`, defaulting to `America/Los_Angeles`), `[memory]`, `[concurrency.build_locks]`, and `[pipeline]` templates. Secrets and runtime environment overrides (such as `GEMINI_API_KEY`, `WINTERMUTE_MAX_TASK_USD`, or `WINTERMUTE_BILLING_TIMEZONE`) are automatically loaded via `python-dotenv` from `.env`, `.wintermute/.env`, or `wintermute/.env` without overriding variables already exported in the shell.
- **Role Definitions ([wintermute/agents/](https://github.com/freeside-os/wintermute/blob/main/agents)):** Markdown files (`<role>.md`) with YAML frontmatter controlling `description`, `read_only`, optional `thinking_level` / `compaction_token_threshold`, default `skills`, `allowed_subagents`, `allowed_tools` (supporting `@domain`, `@read_only`, and globs), and `denied_tools`, paired with the role's system prompt body. Project-local overrides live in `.wintermute/agents/<role>.md`.
- **Portable Skills ([wintermute/skills/](https://github.com/freeside-os/wintermute/blob/main/skills)):** Follows the `agentskills.io` specification (`SKILL.md` with strict `name` and `description` frontmatter) passed via `skills_paths` for progressive disclosure and stage instruction injection.

---

## 3. Pluggable Stage-Gate Pipelines

| Template | Default Domains | Stages & Behavior |
| :--- | :--- | :--- |
| **`package_lifecycle`** | `packages` | `scaffold_or_edit` -> `static_verify` (`utils pkg verify`, `utils pkg resolve`) -> `sandbox_build` (`build`) -> `troubleshoot_build` (on fail only, loops to `static_verify`) -> `compliance_review` (read-only, loops to `scaffold_or_edit` on reject) -> `commit` |
| **`tdd_coding`** | `straylight`, `installer`, `fstools`, `wintermute` (`complex`) | `write_tests` (test files only) -> `implement` (dirty-worktree aware) -> `validate_green` (`@domain_test`) -> `review` (read-only `ReviewVerdict`, loops to `implement` on reject) -> `commit` |
| **`standard_change`** | `docs`, plus `simple` code fixes | `implement` -> `validate_1` (`@domain_test`) -> `review` (read-only, loops to `implement` on reject) -> `commit` |
| **`verify_and_commit`** | Recovery (`verify_and_commit`) | `validate_existing` (`@domain_verify`) -> `troubleshoot_existing` (on fail) -> `review` (read-only, loops to `troubleshoot_existing` on reject) -> `commit` (lands pre-existing uncommitted worktree edits without `require_file_edits` deadlocks) |
| **`investigation_audit`** | Explicit (`investigation_audit`) | Read-only `research` -> `synthesize` stages (`read_only = true`, no edits/commits) |

A work unit **cannot** commit if files were modified after the last passing `GATE` stage, guaranteeing verified commits.

---

## 4. Tool Synthesis & Guardrails

Agents never run raw `cargo`, `pytest`, `straylight`, or `fstools` shell commands directly—`run_command` policies block those invocations and route agents through synthesized `rig_*` tools (such as `rig_utils_pkg_verify`, `rig_build`, `rig_test`). Before executing writes or `rig` targets affecting a sub-repo, Wintermute lazily materializes that sub-repo in the task worktree.

Package recipes integrate directly with [fstools/src/fstools/pkg.py](https://github.com/freeside-os/fstools/blob/main/src/fstools/pkg.py) via `rig utils pkg` (`verify`, `resolve`, `build`, `checksum`, `check-updates`, `audit`, `logs`, `create`).

---

## 5. CLI & Operational Usage

First, create a git-ignored `.env` file at the Freeside root from [.env-example](https://github.com/freeside-os/freeside/blob/main/.env-example) and set `GEMINI_API_KEY` (or export it in your shell):

```bash
cp .env-example .env
```

With `mise` activated in the workspace root (`.mise.toml` puts `wintermute/.venv/bin` on `PATH`), run `wintermute ...` directly (or `uv run --directory wintermute wintermute ...`):

```bash
# Start an interactive REPL session (or continue the most recent stored session)
wintermute chat
wintermute chat --continue
wintermute chat --resume session_abc123def456

# List, inspect, resume, rename, or delete stored cross-process sessions
wintermute sessions list
wintermute sessions show latest
wintermute sessions resume session_abc123def456
wintermute sessions rename session_abc123def456 "zlib Musl Fix"
wintermute sessions delete session_abc123def456

# Check upstream package versions, scan CVEs, or trigger remediation
wintermute packages check
wintermute packages status
wintermute packages upgrade zlib
wintermute packages cve-check
wintermute packages patch-cve openssl CVE-2025-1234

# Start the Web Mission Control & Admin server (default 127.0.0.1:8420)
wintermute ui
WINTERMUTE_WEB_TOKEN="secret" wintermute ui --host 0.0.0.0 --port 8420

# Execute a single prompt non-interactively
wintermute exec "Patch CVE-2025-1234 in zlib" --domain packages --target zlib

# Execute directly in the workspace without creating a git worktree
wintermute exec "Update README notes" --domain docs --no-worktree

# Resume a paused or existing session (optionally granting extra budget) or retry a WorkUnit
wintermute exec --resume session_abc123def456 --budget-top-up 5.0
wintermute exec --work-unit wu_xyz789 --from-start

# Inspect configured pipelines, models/pricing, role-scoped tools, and budget
wintermute pipelines
wintermute models
wintermute tools --role senior_coder --domain packages
wintermute budget

# Reset current month budget (forgets all monthly expenses and any extra task/daily budget added)
wintermute budget reset

# Search, inspect, add, or consolidate hybrid knowledge entries
wintermute memory search "musl static link"
wintermute memory add "zlib musl build" "Set LDFLAGS=-static" --domain packages --target zlib
wintermute memory consolidate --domain packages --target zlib

# Run linter and test suite via rig
rig lint wintermute
rig test wintermute
```

Inside `wintermute chat`, slash commands provide live inspection and control: `/sessions [n|<id>|show <id>|delete <id>|rename <id> <title>|resume <id>]`, `/resume <id|prefix|#n|latest>`, `/rename <title>`, `/new`, `/status [id]`, `/fast-path [on|off]`, `/wu-resume [id] [hint]`, `/wu-retry [id] [hint]`, `/history [n]`, `/retry [n]`, `/pipeline`, `/cost [id]`, `/budget +<amount> | daily [+]<amount> | reset [YYYY-MM]`, `/diff`, `/tools [role] [domain]`, `/memory [query]`, `/help`, and `/exit` (or `/quit`).

For architecture details, extension guides (how to add new agents, skills, tools, and pipelines), and the full SQLite Entity-Relationship (ER) schema, see [wintermute/docs/architecture.md](https://github.com/freeside-os/wintermute/blob/main/docs/architecture.md) and [Wintermute Architecture Specification](../specifications/wintermute_architecture.md).
