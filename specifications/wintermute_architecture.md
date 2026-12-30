---
layout: default
title: Wintermute Architecture
parent: Specifications
nav_order: 6
description: Conceptual model, agent organization, session and WorkUnit lifecycles, DAG orchestration, stage-gate pipelines, and platform architecture for Wintermute.
---

# Wintermute Architecture & Specification

**Wintermute** is the autonomous development and packaging platform for Freeside OS. Built on the **Google Antigravity Python SDK** (`google-antigravity`), it coordinates specialized AI agents across the multi-repository Freeside workspace (`packages`, `straylight`, `installer`, `fstools`, `docs`, and `wintermute`) while keeping builds, tests, git state, and human approval strictly governed.

This specification focuses on **how Wintermute thinks and works**: its core concepts, how agents are organized, how work flows from a prompt to a verified change, and the invariants that keep autonomous execution predictable. For file-by-file module maps, full SQLite column definitions, and contributor extension cookbooks, see [wintermute/docs/architecture.md](https://github.com/freeside-os/wintermute/blob/main/docs/architecture.md). For CLI commands and day-to-day operation, see the [Wintermute Platform Guide](../guides/wintermute.md).

---

## 1. Design Philosophy & Core Invariants

Wintermute is designed around five principles that distinguish it from a free-form coding chat:

1. **Planning and Execution Are Separate:** One conversational **Orchestrator** owns intake, research, decomposition, recovery, and completion. Specialist workers never plan arbitrarily or spawn nested work units; they execute narrowly scoped stages inside deterministic pipelines.
2. **Deterministic Gates Wrap Probabilistic Turns:** LLM agents author code, diagnose failures, and review diffs, but deterministic validators (`rig` verification, test suites, sandbox builds) decide whether a gate passes. A WorkUnit cannot commit if files changed after its last passing gate.
3. **Derived Readiness Over Stale State:** Dependency blocking inside a DAG is computed live from `depends_on` relationships and upstream statuses rather than persisted as a mutable `BLOCKED` flag. Downstream work automatically unblocks the moment upstream completes or is skipped.
4. **Isolated Ephemeral Workspaces:** Sessions operate inside lazy per-session multi-repo git worktrees (`wintermute/<task_id>`) and isolated build directories so concurrent sessions never collide with each other or mutate your host checkout.
5. **Explicit Human Review Before Landing:** Agents commit verified work locally on the session branch and transition the session to `READY_FOR_REVIEW`. Pushing, merging, or opening pull requests waits for explicit operator approval.

---

## 2. Core Concepts & Entity Hierarchy

Wintermute models all autonomous work using a small hierarchy of persistent concepts:

```mermaid
flowchart TD
    User["Operator (CLI / REPL / Web Mission Control)"] --> Session["Session (Task)<br/>Conversation, Worktree & Approval Boundary"]
    Session --> Followups["QueuedFollowup<br/>Persisted Prompts & PR-Watch Jobs"]
    Session --> Messages["TaskMessage & Attachments<br/>Chat Transcript"]
    Session --> Events["TaskEvent<br/>Audit Trail & Live SSE Stream"]
    Session --> PRs["SessionPullRequest<br/>Linked GitHub PRs & CI State"]
    Session --> WU["WorkUnit (DAG Node)<br/>Atomic Deliverable for (domain, target)"]
    WU -. "depends_on" .-> WU
    WU --> Attempts["WorkUnitAttempt<br/>Append-Only Retry History"]
    WU --> Runs["SubagentRun<br/>Individual Stage LLM Turn"]
    Session --> OrchRuns["SubagentRun<br/>Orchestrator Conversation Turn"]
    Runs --> Cost["Cost Ledger & Rollups<br/>Tokens & USD Spend"]
    OrchRuns --> Cost
    Knowledge["KnowledgeEntry<br/>Hybrid Memory (FTS5 + Vector)"] -. "primes & captures" .-> WU
```

| Concept | Storage Name / ID | Purpose & Scope |
| :--- | :--- | :--- |
| **Session** | `tasks` (`session_<hex>`, legacy `task_<hex>`) | The top-level user-facing conversation and workspace boundary. Owns the persistent SDK `conversation_id`, git worktree and branch (`wintermute/<task_id>`), execution mode, budget ceiling/top-ups, completion report, and review state. Internally called `Task` in the domain model. |
| **WorkUnit** | `work_units` (`wu_<hex>`) | The atomic deliverable unit of work inside a Session. Targets a single `(domain, target)` (for example, `packages` / `zlib` or `straylight`), runs through a declarative **Stage-Gate Pipeline**, and carries DAG metadata (`key`, `depends_on`, `file_scopes`), `complexity` (`simple` or `complex`), explicit `skills`, verification timestamps, and an optional `commit_sha`. |
| **WorkUnitAttempt** | `work_unit_attempts` (`att_<hex>`) | An append-only, read-only history entry archived whenever a WorkUnit is retried or replaced in place. Preserves full auditability without leaving stale duplicate rows that confuse DAG dependencies. |
| **SubagentRun** | `subagent_runs` (`run_<hex>`) | A single LLM turn performed by one agent role. Linked to a `work_unit_id` when running a pipeline stage, or unlinked (`NULL`) for Session-level `orchestrator` turns. Records model alias/ID, prompt/cached/output/thinking tokens, and USD cost. |
| **QueuedFollowup** | `queued_followups` (`fup_<hex>`) | A persisted follow-up prompt or automated PR-watch CI job waiting behind a busy Session lock so queued work survives server restarts. |
| **SessionPullRequest** | `session_pull_requests` | Links a Session to GitHub pull requests opened for its modified sub-repositories, tracking PR state, head SHA, CI check status, and already-dispatched events. |
| **TaskMessage & Attachment** | `task_messages`, `task_attachments` | Durable conversation transcript and uploaded context files (such as screenshots or logs) powering session resumption across CLI and Web UI. |
| **TaskEvent** | `task_events` (`evt_<hex>`) | Structured, append-only audit trail (`STAGE_STARTED`, `GATE_PASSED`, `GATE_FAILED`, `WORK_UNIT_COMMITTED`, `TASK_WAITING_FOR_INPUT`, `NETWORK_EGRESS`, etc.) streamed live over SSE. |
| **KnowledgeEntry** | `knowledge_entries` (`know_<hex>`) | A reusable engineering lesson keyed by `(domain, target)` — typically a non-obvious compiler, musl, or sandbox fix — indexed for hybrid full-text and semantic retrieval. |

### Session Modes

A Session's runtime `mode` controls how it accepts and executes work:

* **`multi` (default):** Full multi-agent orchestration supporting decomposition into parallel/DAG WorkUnits inside an isolated multi-repo worktree.
* **`single`:** Serialized single-unit execution without parallel fan-out.
* **`ask`:** Question-and-answer posture focused on read-only inspection and discussion.

*(Note: Plan Mode — forcing an inspect-then-propose approval step via `ask_question` before mutating WorkUnits — is toggled orthogonally via the `plan_mode` boolean flag rather than `mode`. The domain enum also reserves `plan` and `auto` values for compatibility, which runtime execution coerces to `single`/`multi`.)*

### Session Templates

Common recurring workflows are defined declaratively as **Session Templates** in `wintermute.toml` (`[sessions.templates.*]`), capturing a reusable title, prompt template, domain, mode, and typed form arguments:

* **`upgrade_package`** — Upgrade a single Freeside package to a specified upstream version.
* **`upgrade_package_group`** — Check upstream updates and upgrade all outdated packages in a group.
* **`patch_cve`** — Investigate and remediate a CVE in a specific package.
* **`workspace_git_sync`** — Commit pending changes, rebase-pull from `origin`, resolve conflicts, and push across workspace sub-repos.

---

## 3. Agent Organization & Authority Boundaries

Wintermute uses a **hub-and-spoke organization**, not free-form peer-to-peer agent chatter. A single **Root Orchestrator** converses with the operator and coordinates six specialist roles with strictly scoped capabilities:

```mermaid
flowchart TD
    Operator["Operator"] <--> Orch["orchestrator<br/>(neon · medium thinking)<br/>Owns Session, Plan & Recovery"]

    Orch -. "direct read-only Q&A / parallel fan-out" .-> Res["researcher<br/>(helium · low)<br/>Read-Only Explorer"]
    Orch -- "dispatches WorkUnits / DAGs" --> Pipe["Stage-Gate Pipeline Engine"]
    Orch -. "in-turn failure diagnosis" .-> TS["troubleshooter<br/>(helium · medium)<br/>Failure Recovery"]

    subgraph Specialists ["Pipeline Stage Specialists"]
        SC["senior_coder<br/>(helium · high)<br/>Complex Changes"]
        JC["junior_coder<br/>(helium · low)<br/>Routine Changes"]
        DW["doc_writer<br/>(helium · low)<br/>Docs & Specs"]
        TS2["troubleshooter<br/>(helium · medium)<br/>Build/Gate Fixes"]
        Rev["reviewer<br/>(helium · high)<br/>Read-Only Diff Audit"]
        Res2["researcher<br/>(helium · low)<br/>Audit Research"]
    end

    Pipe --> Specialists
    Specialists -. "escalate_to_orchestrator" .-> Orch
```

### Role Roster & Resource Budgets

Default model profiles, thinking levels, and per-turn safety caps are defined in `wintermute.toml` (`[models.*]` and `[agents.*]`):

| Role | Default Model & Thinking | Call / Token Caps | Responsibility |
| :--- | :--- | :--- | :--- |
| **`orchestrator`** | `neon` (`gemini-4-neon`), `medium` | 120 model / 200 tool / 2M tokens | Unified session lead: conversation, codebase Q&A, Plan Mode, multi-repo decomposition, WorkUnit/DAG dispatch, in-turn recovery, progress tracking, completion reporting, and PR creation. Legacy role names `coordinator` and `tech_lead` map here. |
| **`senior_coder`** | `helium` (`gemini-helium`), `high` | 50 model / 100 tool / 500K tokens | Complex Rust/Python implementation, multi-file refactoring, deep compiler/linker debugging, and tricky package/CVE work. |
| **`junior_coder`** | `helium` (`gemini-helium`), `low` | 20 model / 40 tool / 150K tokens | Fast, routine changes: manifest bumps, simple bug fixes, scaffolding, and boilerplate. |
| **`troubleshooter`** | `helium` (`gemini-helium`), `medium` | 25 model / 50 tool / 250K tokens | Failure-recovery specialist invoked on failing pipeline gates (`run_only_on_failure`) or directly by `orchestrator` to inspect logs/diffs and fix root causes. |
| **`researcher`** | `helium` (`gemini-helium`), `low` | 20 model / 40 tool / 150K tokens | Read-only codebase explorer, build-log analyzer, and web/upstream researcher. Runs directly under `orchestrator` (`invoke_subagent` / `run_workflow`) or inside `investigation_audit` stages. |
| **`reviewer`** | `helium` (`gemini-helium`), `high` | 20 model / 50 tool / 500K tokens | Strictly read-only diff and compliance auditor. Evaluates `git diff` against Freeside conventions and emits a structured `ReviewVerdict` (`approved`, `summary`, `issues`). |
| **`doc_writer`** | `helium` (`gemini-helium`), `low` | 15 model / 30 tool / 100K tokens | Technical writer for `docs/` specifications, guides, reference schemas, and READMEs. |

### Capability & Safety Matrix

| Role | Edit / Create Files | Shell (`run_command`) | Web / `http_fetch` | Memory | Scope of Control |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`orchestrator`** | No | No | No | Read | `@read_only` tools, `researcher` delegation, WorkUnit/DAG lifecycle, `ask_question`, `complete_session`, `create_pull_request`, config/tool reload |
| **`senior_coder`** | Yes | Yes (sandboxed) | Yes | Read + Write | `@domain` tools + `escalate_to_orchestrator` |
| **`junior_coder`** | Yes | Yes (sandboxed) | Yes | Read + Write | `@domain` tools + `escalate_to_orchestrator` |
| **`troubleshooter`** | Yes | Yes (sandboxed) | Yes | Read + Write | `@domain` tools + `rig_utils_pkg_logs` + `escalate_to_orchestrator` |
| **`researcher`** | No | Yes (approval required, read-only diagnostics) | Yes | Read | `@read_only` tools + `escalate_to_orchestrator` |
| **`reviewer`** | No | No | No | Read | `@read_only` tools + `escalate_to_orchestrator` |
| **`doc_writer`** | Yes | No | `search_web` / `read_url_content` | Read + Write | `@read_only` + `@domain` + `escalate_to_orchestrator` |

### Key Delegation & Safety Rules

* **Automatic `coder` Resolution:** Pipeline templates use the abstract role `"coder"` rather than hardcoding a tier. At runtime, Wintermute selects:
  1. **`doc_writer`** when `domain == "docs"`,
  2. **`senior_coder`** when `complexity == "complex"`,
  3. **`junior_coder`** otherwise (`simple`).
* **No Self-Dispatch by Specialists:** Every specialist role explicitly denies `dispatch_work_unit`, `reload_rig_tools`, and `reload_wintermute_config`. Only `orchestrator` can create, retry, skip, cancel, or complete work.
* **No Bootstrap or Sandbox Rebuilds:** `rig_bootstrap_*`, `rig_sandbox_*`, and `rig_shell` are explicitly denied across roles (and blocked at tool synthesis). Packages always compile inside the pre-built sandbox.
* **Why `doc_writer` Cannot Run CI Commands:** Because `doc_writer` denies `run_command`, failures in documentation PR workflows that require running `gh`, builds, or linters are handled by `orchestrator` diagnosis or a role with shell execution.

---

## 4. How Work Flows: Orchestration, DAGs & Plan Mode

By default (`pipeline.in_turn_orchestration = true`), Wintermute uses **Live In-Turn Orchestration**: the `orchestrator` stays live across planning, dispatch, execution, recovery, and completion within a turn rather than firing off blind background tasks.

```mermaid
sequenceDiagram
    actor User
    participant Or as orchestrator
    participant Res as researcher (Subagent)
    participant DAG as WorkUnit Executor / Pipeline Engine
    participant Git as Session Worktree

    User->>Or: Prompt (chat / exec / Web UI / template)
    opt Broad exploration or unknown upstream versions
        Or->>Res: invoke_subagent / run_workflow (parallel, workspace="inherit")
        Res-->>Or: Grounded findings (paths, symbols, versions)
    end

    alt Pure Q&A or Status Check
        Or-->>User: Direct answer (0 WorkUnits dispatched)
    else Plan Mode Active
        Or->>User: Proposed plan + ask_question (Approve / Revise)
        User-->>Or: Explicit approval
    end

    alt Single / Batch / DAG Execution
        Or->>DAG: dispatch_work_unit / dispatch_work_units / submit_work_unit_dag
        DAG->>Git: Lazy per-sub-repo worktree materialization
        DAG->>DAG: Execute stages (agent -> gate -> review -> commit)
        DAG-->>Or: Structured outcome ledger & commit SHAs
    end

    opt Escalation Recovery (in-turn)
        Or->>DAG: dispatch_troubleshooter / retry / replace / skip / resolve
        DAG-->>Or: Updated outcome
    end

    Or->>User: complete_session -> READY_FOR_REVIEW (Summary & Diff)
    User->>Git: Explicit Approve / Land (or optional Create PR)
```

### Routing & Dispatch Modes

1. **Read-Only Q&A:** Questions about architecture, package status, or design options inspect files and memory directly (or delegate to `researcher`) and answer without creating any WorkUnits.
2. **Parallel Read-Only Fan-Out:** For multi-repo audits or batch upstream lookups, `orchestrator` can fan out parallel `researcher` subagents via `run_workflow`. Workflows are restricted to `workspace="inherit"` so Wintermute's worktree manager remains the sole owner of session branches.
3. **Plan Mode Gate:** When Plan Mode is enabled, `orchestrator` must inspect read-only, present a concrete plan (scope, target repos/packages, proposed WorkUnits, pipeline templates, risks), and wait for explicit approval via `ask_question`. Follow-up questions about the plan are answered as Q&A without mutating or approving the plan.
4. **Live Dispatch Patterns:**
   * **`dispatch_work_unit`:** Single self-contained change (runs inline through its pipeline and returns the outcome immediately).
   * **`dispatch_work_units`:** Batch dispatch for independent items such as upgrading all outdated packages in a package group (checked first with a single `rig_utils_pkg_check_updates` call).
   * **`submit_work_unit_dag`:** Multi-step or cross-repo plan expressed as a validated directed acyclic graph of WorkUnits with explicit `key`, `depends_on`, and `file_scopes`.
5. **Fast-Path (Optional):** When explicitly requested (`--fast-path`, `/fast-path on`, or `fast_path:` prefix), Wintermute bypasses the orchestrator planning turn and runs a single WorkUnit directly through its stage-gate pipeline.

### DAG Validation & Scope Exclusivity

Before any DAG executes, Wintermute validates it strictly:

* **Structural Integrity:** Every node has a unique non-empty `key`, valid `domain`, safe relative `file_scopes` (no `..` traversal), valid `depends_on` targets, and no cycles (checked via Kahn's topological sort with deterministic tie-breaking).
* **Parallel Safety:** Any two nodes that can run concurrently (neither is an ancestor of the other) **must** have disjoint scopes:
  * Different domains/repos may run in parallel.
  * In the same repo, parallel nodes require disjoint `file_scopes` (or disjoint bare package targets in `packages`). Repo-wide edits with empty `file_scopes` cannot run in parallel with another node in the same repo.
* **Runtime Concurrency:** Runnable DAG nodes execute concurrently up to `max_concurrent_subagents_per_task` (default `3`), while independent batch calls serialize on overlapping `(domain, target)` lock keys. Heavy OS/build operations are further throttled globally by `[concurrency.build_locks]` semaphores (`pkg = 1`, `sandbox = 1`, `live = 1`, `host = 1`).

### In-Turn Escalation & Recovery

When a WorkUnit stops short of completion (failed gate retries, agent escalation, or missing requirement), `orchestrator` chooses the right recovery action in the same turn:

* **`dispatch_troubleshooter`** — Diagnose partial work using curated build logs and `git diff`.
* **`retry_work_unit`** — Retry **in place** (with optional guidance or `from_start`), incrementing `attempt` and archiving the prior attempt in `work_unit_attempts` while keeping the same ID/key and downstream edges intact.
* **`replace_work_unit`** — Refine the prompt or complexity **in place** while preserving downstream `depends_on` edges.
* **`skip_work_unit`** — Mark an obsolete WorkUnit `SKIPPED`, automatically unblocking dependents waiting on it.
* **`cancel_work_unit`** — Abort a WorkUnit permanently (downstream dependents derive as `BLOCKED_BY_UPSTREAM`).
* **`resolve_work_unit`** — Mark a clean, verified no-op `COMPLETED` (for example, a package that was already at the latest version and passed verification). Refuses if uncommitted edits exist or a gate failed.
* **`get_work_unit_status`** — Inspect the current status, attempts, and gate outcomes of a WorkUnit.
* **`discard_worktree_paths`** — Discard unwanted uncommitted edits in the session worktree cleanly.
* **`ask_question`** — Pause the session cleanly in `WAITING_FOR_INPUT` when an operator decision is required. *(Uncommitted edits are handed back to a WorkUnit via `retry_work_unit` or `verify_and_commit` rather than committed directly by the orchestrator.)*

### Live Progress & Session Completion

During multi-step work, `orchestrator` emits live focus updates (`update_focus`) and checklist steps (`update_steps`) surfaced directly in Mission Control. Once work is committed on the session branch, `orchestrator` calls `complete_session(summary, highlights, follow_ups)`, moving modified sessions to `READY_FOR_REVIEW`. The operator reviews the diff in the Review drawer and explicitly approves/lands it (fast-forward or merge commit) or requests PR creation.

---

## 5. Lifecycle State Machines & Reconciliation

Wintermute **strictly separates** Session lifecycle from WorkUnit execution lifecycle. The Pipeline Engine only transitions `WorkUnit` states and emits typed upward signals (`WorkUnitOutcomeKind`: `completed`, `escalated`, `budget_exceeded`, `awaiting_input`, `paused`, `failed`, `cancelled`); it never mutates `Session.status` directly.

### 5.1 Session (`Task`) Lifecycle

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> RUNNING
    RUNNING --> IDLE
    IDLE --> RUNNING
    RUNNING --> WAITING_FOR_INPUT: "ask_question / unresolvable escalation"
    WAITING_FOR_INPUT --> QUEUED: "operator reply"
    RUNNING --> PAUSED: "manual pause / budget grant"
    PAUSED --> QUEUED: "resume"
    RUNNING --> PAUSED_BUDGET: "task or daily USD limit hit"
    PAUSED_BUDGET --> PAUSED: "budget top-up"
    RUNNING --> READY_FOR_REVIEW: "complete_session (changes committed)"
    READY_FOR_REVIEW --> COMPLETED: "operator approves & lands"
    READY_FOR_REVIEW --> RUNNING: "follow-up / review revisions"
    RUNNING --> COMPLETED: "no repo changes"
    RUNNING --> FAILED
    RUNNING --> CANCELLED
    QUEUED --> CANCELLED
```

* Legacy persisted `BLOCKED` session statuses are normalized to `WAITING_FOR_INPUT` with operator guidance; `BLOCKED` is never a legal target for new transitions.
* `COMPLETED`, `FAILED`, and `CANCELLED` are terminal states (though explicit follow-ups can re-enter `QUEUED`/`RUNNING` from `COMPLETED` or `FAILED`).

### 5.2 WorkUnit Execution Lifecycle & Derived Readiness

A WorkUnit has **8 pure stored execution states** — no session-level mirror states like `PAUSED_BUDGET` or `WAITING_FOR_INPUT`, and no stored `BLOCKED` or `SUPERSEDED` zombie rows:

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> RUNNING
    RUNNING --> COMPLETED: "committed / resolved"
    RUNNING --> PAUSED: "budget / input pause"
    PAUSED --> PENDING
    PAUSED --> RUNNING
    RUNNING --> ESCALATED: "gate retries exhausted / agent escalated"
    RUNNING --> FAILED
    RUNNING --> CANCELLED
    ESCALATED --> PENDING: "retry / replace"
    ESCALATED --> RUNNING
    ESCALATED --> COMPLETED: "resolve_work_unit"
    ESCALATED --> SKIPPED: "skip_work_unit"
    ESCALATED --> CANCELLED: "cancel_work_unit"
    PENDING --> SKIPPED
    PENDING --> CANCELLED
```

* **Satisfied dependency states:** `COMPLETED`, `SKIPPED`.
* **Failed dependency states:** `ESCALATED`, `FAILED`, `CANCELLED`.
* **Terminal states:** `COMPLETED`, `SKIPPED`, `CANCELLED`.

**Live Derived Readiness:** At read and schedule time, Wintermute computes each WorkUnit's scheduling readiness purely from its own status and its `depends_on` edges:

| Derived Readiness | Meaning | Display Label |
| :--- | :--- | :--- |
| **`RUNNABLE`** | `PENDING`/`PAUSED` with all dependencies satisfied | `PENDING` / `PAUSED` |
| **`WAITING_ON_DEPS`** | Waiting on upstream unit(s) that are still pending or active | `WAITING` |
| **`BLOCKED_BY_UPSTREAM`** | At least one dependency is `ESCALATED`, `FAILED`, or `CANCELLED` | `BLOCKED` |
| **`ACTIVE`** | Currently executing inside a pipeline | `RUNNING` |
| **`ESCALATED`** | Needs orchestrator/operator recovery | `ESCALATED` |
| **`TERMINAL`** | `COMPLETED`, `SKIPPED`, or `CANCELLED` | Status value |

### 5.3 Reconciliation & Single Source of Truth

A pure, idempotent **Session Reconciler** merges SQLite state and live Git worktree inspection into a single canonical **`SessionSnapshot`** consumed identically by the Orchestrator's WorkUnit Ledger, the Scheduler, and Web Mission Control.

* **Startup & Pre-Turn Hygiene:** Clears stale `.git/index.lock` files and reconciles sessions interrupted by a crash or restart (auto-converging clean committed worktrees to `READY_FOR_REVIEW`).
* **Drift & Stall Watchdog:** Periodically sweeps active sessions to detect drift and emit `STAGE_STALLED` warnings if a stage exceeds the stall threshold (default 15 minutes).

---

## 6. Stage-Gate Pipelines

Every WorkUnit runs through a declarative **Pipeline Template** configured in `wintermute.toml`. A pipeline is an ordered list of stages of three kinds:

1. **`agent` stage:** Runs an isolated LLM turn (`conversation_id = None`) for a specific role. Injects stage instructions, explicit `WorkUnit.skills`, primed hybrid memory lessons, optional compacted `git diff` (`pass_git_diff`), gate failure output, and extracted package build logs (`attach_build_logs`).
2. **`gate` stage:** Deterministically runs validators (`@domain_test` expanded from `[pipeline.domain_test_targets]`, or explicit targets like `utils pkg verify`, `utils pkg resolve`, `build`). Records `last_gate_passed_at` on success; on failure, increments retry counters and either jumps to `on_fail_goto` or escalates once `max_retries_per_gate` (default `3`) is reached.
3. **`commit` stage:** Commits verified changes inside materialized sub-repos with `git commit --no-gpg-sign` and optionally captures a lesson in hybrid memory (`capture_knowledge = true`).

### Built-In Enforcement Invariants

* **Edit Enforcement (`require_file_edits`):** An SDK stop hook prevents an implementing stage from exiting without modifying files in the worktree (unless valid uncommitted edits already exist for that target or the agent explicitly calls `escalate_to_orchestrator`).
* **Test-Only Guard (`write_tests`):** During TDD `write_tests` stages, a pre-tool hook restricts file edits to test paths (`tests/`, `*_test.*`) so production code waits for `implement`.
* **Structured Review Loop:** `reviewer` stages run read-only with the compacted `git diff` and emit a structured `ReviewVerdict` (`approved`, `summary`, `issues`). Rejecting (`approved = false`) routes execution back to `on_fail_goto` with the reviewer's actionable comments injected into the prompt.
* **Hard Pre-Commit Verification Guard:** A `commit` stage **refuses to commit and escalates** if `last_file_modified_at > last_gate_passed_at`.

### Built-In Pipeline Templates

| Template | Default Domains | Flow |
| :--- | :--- | :--- |
| **`package_lifecycle`** | `packages` | `scaffold_or_edit` → `static_verify` (`utils pkg verify`, `utils pkg resolve`) → `sandbox_build` (`build`) → *(on fail)* `troubleshoot_build` (attaches logs, loops to `static_verify`) → `compliance_review` (read-only, loops to `scaffold_or_edit` on reject) → `commit` |
| **`tdd_coding`** | `straylight`, `installer`, `fstools`, `wintermute` | `write_tests` (test files only) → `implement` → `validate_green` (`@domain_test`, loops to `implement` on fail) → `review` (read-only, loops to `implement` on reject) → `commit` |
| **`standard_change`** | `docs` (and fallback default) | `implement` (`doc_writer` for `docs`) → `validate_1` (`@domain_test`, loops to `implement` on fail) → `review` (read-only, loops to `implement` on reject) → `commit` |
| **`verify_and_commit`** | Recovery | `validate_existing` (`@domain_verify` via `[pipeline.domain_verification_validators]`) → *(on fail)* `troubleshoot_existing` (loops to `validate_existing`) → `review` (read-only, loops to `troubleshoot_existing` on reject) → `commit` |
| **`investigation_audit`** | Explicit | `research` (`researcher`, read-only) → `synthesize` (`reviewer`, read-only). Zero edits or commits. |

---

## 7. Configuration, Roles, Skills & Tools

Wintermute separates **infrastructure**, **agent permissions**, and **domain workflows** into three independent tiers, each supporting workspace-local overrides under `.wintermute/`:

| Tier | Files | What It Controls |
| :--- | :--- | :--- |
| **Platform & Pipelines** | `wintermute.toml`, `.wintermute/config.toml` | Workspace paths, concurrency & build locks, cost limits & pricing feeds, memory settings, telemetry OTLP target, network egress rules, package/PR watch intervals, retry policy, pipeline templates, session templates, model profiles, and per-role budgets. |
| **Role Definitions** | `wintermute/agents/<role>.md`, `.wintermute/agents/<role>.md` | YAML frontmatter (`name`, `description`, `read_only`, `skills`, `allowed_subagents`, `allowed_tools`, `denied_tools`) + markdown system instructions. Supports `@domain`, `@read_only`, and glob selectors; `denied_tools` always overrides `allowed_tools`. |
| **Agent Skills** | `wintermute/skills/<skill>/SKILL.md`, `.wintermute/skills/<skill>/SKILL.md` | Follows the [agentskills.io](https://agentskills.io) format (`name` and `description` frontmatter). Loaded in hybrid mode: progressive SDK discovery via `skills_paths` for a role's listed skills, plus direct prompt injection when a WorkUnit explicitly binds a skill. |

### Two-Tier Tool Model & Guardrails

1. **Synthesized `rig_*` Tools:** Wintermute introspects `rig`'s MCP/command schema and synthesizes typed async Python tools (mapping legacy `mod::target` validator names transparently). Agents are routed through `rig_*` tools instead of raw `cargo`, `pytest`, `straylight`, or `fstools` shell commands, which are blocked by policy. Package targets normalize automatically (e.g., `packages/zlib` → `zlib`), build-lock semaphores throttle heavy builds, and `bootstrap::*` / `sandbox::*` targets are strictly excluded.
2. **Orchestration & Service Tools:** Internal tools backed by Wintermute's application layer — WorkUnit/DAG lifecycle (`dispatch_*`, `submit_work_unit_dag`, `get_work_unit_status`, `retry_*`, `replace_*`, `skip_*`, `cancel_*`, `resolve_*`, `discard_worktree_paths`), progress (`update_focus`, `update_steps`), session lifecycle (`complete_session`, `create_pull_request`, `ask_question`), memory (`search_memory`, `save_memory_note`), runtime reloads (`reload_rig_tools`, `reload_wintermute_config`), and audited host-side `http_fetch`.

Policies are **deny-first exact allowlists**: explicit denies apply first (including write tools on `read_only` stages and raw shell build commands), exact allowed tool names are permitted next, and everything else falls through to a final `deny_all` rule.

---

## 8. Supporting Subsystems

### Multi-Repo Worktree & Build Isolation
Each Session runs in `.wintermute/worktrees/<task_id>` with isolated `build/workspace/<task_id>` outputs (unless `--no-worktree` direct mode is requested). Sub-repositories are materialized lazily on branch `wintermute/<task_id>` only when touched by a write or build tool. Shared read-only host artifacts (`sandbox-root.tgz`, `straylight`, `fstools`) are symlinked and pre-built package tarballs are hardlinked for copy-on-write sandbox builds. Completed builds promote updated tarballs safely back to the host cache.

### Hybrid Knowledge & Memory
Wintermute maintains a persistent engineering memory keyed by `(domain, target)`. Retrieval combines **SQLite FTS5 BM25** full-text search with **768-dimensional vector similarity** (pure-Python cosine similarity over embeddings stored in `knowledge_entries`) using **Reciprocal Rank Fusion** (`k = 60`). Embeddings use `gemini-embedding-001` online with a deterministic offline hash fallback. Notes are primed automatically into stage prompts, captured explicitly (`save_memory_note`) or on `commit`, and consolidated once entries per target exceed `consolidate_threshold`.

### Cost Accounting & Budget Governance
Token usage (`prompt`, `cached`, `candidate`, `thoughts`, `total`) and USD spend are tracked per `SubagentRun` and enforced at three levels:
* **Per-Session Budget:** Configured `max_task_usd` (default `$20.00`) plus any operator-granted `extra_usd_granted`.
* **Daily Budget:** Configured `max_daily_usd` (default `$50.00`) or overridden persistently in `runtime_settings`.
* **Monthly Rollup:** Stored in `monthly_spend` (`YYYY-MM`) independently of `tasks`, so deleting old sessions never erases monthly spend history.

Pre-turn and post-turn checks pause sessions cleanly into `PAUSED_BUDGET` when limits are reached and move them to `PAUSED` when topped up (never jumping straight to `RUNNING`). Rates come from a live pricing catalog (`models.dev` with LiteLLM fallback) cached in SQLite with TTL expiration.

### Background Watchers
* **Package Watch (Zero-LLM):** Periodically (default every 24h) and on demand checks upstream package versions via `fstools pkg check-updates` and runs CVE scans via `fstools pkg audit`. Surfaces outdated packages and CVEs in the CLI and Web UI `/packages` dashboard, and can trigger upgrade or remediation Sessions (manual by default).
* **PR Watch:** Periodically polls GitHub pull requests linked to Sessions (`session_pull_requests`) for failing checks, reviews, and comments. Deduplicates events per head SHA and queues follow-up jobs into `queued_followups` on the owning Session.

### Inbound Surfaces, Concurrency & Security
* **CLI & Interactive REPL:** Click + Rich terminal interface (`chat`, `exec`, `ui`, `sessions`, `packages`, `budget`, `tools`, `pipelines`, `models`, `memory`).
* **Web Mission Control & Admin Console:** Server-rendered BlackSheep + Uvicorn + Jinja2 UI (vendored Pico CSS, HTMX, Alpine.js) streaming live updates over SSE with `Last-Event-ID` replay from an in-process `EventBus`. Includes session DAG/WorkUnit views, inline human-in-the-loop replies, diff review & Approve/Land, package/CVE dashboards, budget governance, and memory administration.
* **Concurrency & Ownership:** Bounded concurrent sessions (`max_concurrent_tasks`, default `2`) with per-session serialization locks. When the Web server runs, an `active_server_lease` record signals session ownership to the CLI.
* **Network & Web Security:** Containerized `run_command` remains sandboxed; host-side `http_fetch` enforces `[network]` domain allowlists/denylists and logs `NETWORK_EGRESS` audit events. The Web UI binds to `127.0.0.1:8420` by default; non-loopback bindings require `WINTERMUTE_WEB_TOKEN`, alongside CSRF tokens and path canonicalization.

### Observability
Wintermute emits OpenTelemetry traces, metrics, and logs via OTLP (code default `otlp.duck-hamlet.ts.net`, configured in `wintermute.toml` to `groundcontrol.duck-hamlet.ts.net`), combining SDK spans with system, SQLite, HTTPX, and custom domain metrics alongside the SQLite `task_events` audit stream.

---

## 9. High-Level Architecture & Persistence Boundary

Wintermute isolates its pure domain concepts and state machines from external I/O using a **Hexagonal (Ports & Adapters)** layout:

```mermaid
flowchart TD
    subgraph Inbound ["Inbound Surfaces"]
        CLI["CLI & Interactive REPL"]
        Web["Web Mission Control & Admin (SSE)"]
    end

    subgraph Application ["Application Layer"]
        Sched["Session Scheduler & Watchdog"]
        Runner["Session Runner & DAG Executor"]
        Reconcile["Session Reconciler (SessionSnapshot)"]
        Pipe["Stage-Gate Pipeline Engine"]
        Services["Cost · Knowledge · Package Watch · PR Watch"]
        Ports["Protocol Ports"]
    end

    subgraph Domain ["Pure Domain Core (Zero I/O)"]
        Entities["Session, WorkUnit, Attempt, Pipeline & Cost Math"]
        SM["Session & WorkUnit State Machines · DAG Validation"]
    end

    subgraph Outbound ["Outbound Adapters"]
        SDK["Antigravity SDK Harness (Policies, Hooks, Sessions)"]
        Rig["Rig Tool Synthesizer & Build Locks"]
        DB["SQLite (WAL + FTS5 + Embeddings)"]
        WT["Multi-Repo Git Worktree Manager"]
        Ext["Pricing Catalog · GitHub PR · fstools · Network Egress"]
    end

    CLI --> Runner
    Web --> Sched
    Sched --> Runner
    Sched --> Reconcile
    Runner --> Pipe
    Runner --> Reconcile
    Runner --> Services
    Pipe --> Ports
    Services --> Ports
    Ports --> Outbound
    Application --> Domain
```

### Persistent State Groups (`.wintermute/wintermute.db`)

All state lives in a single WAL-mode SQLite database with foreign keys enabled, grouped into four areas:

| Group | Tables |
| :--- | :--- |
| **Execution & Conversation** | `tasks`, `work_units`, `work_unit_attempts`, `queued_followups`, `subagent_runs`, `task_events`, `task_messages`, `task_attachments`, `session_pull_requests` |
| **Cost & Settings** | `cost_ledger`, `daily_spend`, `monthly_spend`, `model_pricing_cache`, `runtime_settings` |
| **Hybrid Memory** | `knowledge_entries` (includes serialized embeddings), `knowledge_fts` (`FTS5`) |
| **Package & CVE Watch** | `package_watch_runs`, `package_updates`, `cve_scan_runs`, `package_cves` |

---

## Related Documentation

* **[Wintermute Platform Guide](../guides/wintermute.md)** — Setup, authentication, CLI commands, slash commands, and operational workflows.
* **[wintermute/docs/architecture.md](https://github.com/freeside-os/wintermute/blob/main/docs/architecture.md)** — File-by-file module map, full SQLite ER/column schema, and recipes for adding roles, skills, tools, and pipelines.
* **[Rig Architecture & Specification](rig.md)** — Host workspace conductor and tool boundary powering Wintermute's synthesized `rig_*` tools.
