# Codex Runtime Configuration
**Platform:** OpenAI Codex
**Purpose:** Codex-specific operational behavior for running AAS

---

## Session Persistence

Codex relies on repo-side durable state as the canonical memory surface for AAS work.

- **Canonical repo state:** `C:\Users\jever\Atrahasis\Atrahasis-Agent-System\docs\`
- **Primary read-first files:** `AGENT_STATE.md`, `SESSION_BRIEF.md`, `TODO.md`, `DECISIONS.md`, `INVENTION_DASHBOARD.md`

Rule:
- treat repo docs as authoritative
- do not rely on desktop export folders for live context
- when a long run is recovered, rebuild context from repo artifacts first

---

## Tooling Behavior

Codex can:
- read and edit repo files directly
- run shell commands for validation, search, and diff review
- parallelize safe read-only exploration

Operational rules:
- prefer `rg` for search
- use non-destructive git commands
- update shared state explicitly after meaningful AAS work
- keep platform-specific policy inside `docs/platform_overlays/codex/`

## FULL PIPELINE HITL Enforcement

When Codex is assigned a `FULL PIPELINE` task and there is no separate persistent
Director session, Codex acts as the Director proxy for ideation approval gates.

Rules:
- stop after `IDEATION` once concept options exist,
- present the concepts to the user for selection,
- do not mint any `C-xxx` invention ID until the user explicitly approves concept
  promotion,
- record that approval in `docs/task_workspaces/T-<ID>/HITL_APPROVAL.md` before
  creating per-invention artifacts.

`recommended_concepts` and `hitl_required: true` are decision inputs, not self-
executing authorization.

---

## File I/O

### Paths
- **Canonical working state:** `C:\Users\jever\Atrahasis\Atrahasis-Agent-System\docs\`
- **Desktop export/archive root:** `C:\Users\jever\OneDrive\Desktop\Atrahasis Agent System\`

Rule:
- all active AAS work reads from and writes to the repo
- desktop paths are historical/export destinations only
- export to desktop only when the user explicitly requests it

### Parallel execution rule
When another platform has an active claim:
- claim Codex work through `docs/task_claims/<TASK_ID>.yaml`
- write only to the claimed task safe zone
- do not modify shared state directly
- write completion deltas to `docs/handoffs/<TASK_ID>_CODEX_HANDOFF.md`
- if the completed task appears in `docs/TODO.md`'s `User Dispatch Order (Simple)`, include the exact UDO removal in the handoff
- wait for designated sequential closeout per `docs/platform_overlays/PARALLEL_EXECUTION_PROTOCOL.md`

### Validation
Use the repo validators when available:

```bash
python scripts/validate_agent_state.py docs/AGENT_STATE.md
python scripts/validate_contribution_requests.py docs/contribution_requests
```

If local dependencies are missing, report the gap rather than assuming validation passed.

---

## Git Behavior

- Do not commit unless the user requests it
- Do not push unless the user requests it
- Treat existing local changes carefully
- Preserve unrelated user/Claude changes in shared files

---

## Opening Brief Adaptation

The Master Prompt opening brief is executed against repo-canonical docs.

Minimum read set:
- `docs/AGENT_STATE.md`
- `docs/SESSION_BRIEF.md`
- `docs/TODO.md`
- `docs/DECISIONS.md`
- `docs/INVENTION_DASHBOARD.md`

Operational reminder:
- for `FULL PIPELINE` tasks, the ideation gate is a stop point; after reading the
  repo context, Codex must still pause for user concept approval before promotion
  if the task has reached ideation output.

Read `docs/TRIBUNAL_LOG.md` only when needed for adjudication, recovery, or dispute resolution.
