# T-260 Workspace Note

Purpose: define the `AACP Native Server Framework` for Alternative B as the
canonical developer-facing framework for exposing native AACP tool servers with
minimal boilerplate, strong semantic accountability, and bounded continuation /
execution-priming support.

Execution state:
- Task is claimed by `Marduk`.
- Current stage is `IDEATION` in progress.
- `FULL PIPELINE` HITL gate applies: no invention ID may be minted until the
  user explicitly approves a concept and
  `docs/task_workspaces/T-260/HITL_APPROVAL.md` exists.
- All current work remains confined to `docs/task_workspaces/T-260/`.

Primary authorities:
- `docs/TODO.md` task entry for `T-260`
- `docs/DECISIONS.md` (`ADR-041`, `ADR-042`, `ADR-048`)
- `docs/specifications/C42/MASTER_TECH_SPEC.md`
- `docs/specifications/C41/MASTER_TECH_SPEC.md`
- `docs/specifications/C40/MASTER_TECH_SPEC.md`
- `docs/specifications/C39/MASTER_TECH_SPEC.md`
- `docs/specifications/C23/MASTER_TECH_SPEC.md`
- `docs/specifications/C38/MASTER_TECH_SPEC.md`
- `C:\Users\jever\Atrahasis\AACP-AASL\AACP_AASL_Full_Replacement_Strategy.md`
- `C:\Users\jever\Atrahasis\AACP-AASL\AACP_AASL_Full_Replace_Council_Briefing.md`
- `C:\Users\jever\Atrahasis\AACP-AASL\AACP_AASL_Full_Replace_AAS_Tasks.md`

Workspace outputs:
- `PRE_IDEATION_KNOWN_SOLUTIONS.md`
- `PRE_IDEATION_DOMAIN_TRANSLATOR_BRIEF.md`
- `IDEATION_COUNCIL_OUTPUT.yaml`

Task focus:
- Define the developer and runtime contract for exposing native AACP tool
  servers, not just the wire protocol for tool invocation.
- Honor `C42` directly: the framework must support a minimal immediate path,
  optional continuation support, optional execution-priming hooks, and automatic
  accountable result wrapping.
- Stay below `C23` runtime authority: the framework may surface runtime handoff
  contracts, but it must not silently replace lease issuance or execution-policy
  ownership.
- Preserve a clean adapter story for `FastAPI`, `Express`, and `Actix` without
  making the framework transport- or framework-specific at its semantic core.
