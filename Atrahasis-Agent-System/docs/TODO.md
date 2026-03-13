# AAS TODO List
**Owner:** Chronicler
**Purpose:** Track pending tasks, future work, and deferred items.
**Source:** Gap analysis of original 15-layer Atrahasis architecture vs 19 AAS Master Tech Specs (2026-03-11).

---

## Active / In Progress

| ID | Task | Status | Priority | AAS | Notes |
|----|------|--------|----------|-----|-------|
| T-251 | A2A-to-AACP Universal Bridge | IN_PROGRESS | HIGH | FULL PIPELINE | Claimed by Ninsubur (CODEX), 2026-03-13 |
| T-260 | AACP Native Server Framework | IN_PROGRESS | CRITICAL | FULL PIPELINE | Claimed by Marduk (CODEX), 2026-03-13 |
System note: Master Prompt v2.2 model routing policy has been applied. No follow-up TODO item is required for this governance update.

---

## AAS Pipeline Required (New System Design)

These are genuinely missing subsystems that need task-scoped invention work - IDEATION through ASSESSMENT.

Policy note:
- `T-xxx` entries below are task / problem-space IDs, not preassigned invention IDs.
- A task may mint zero, one, or multiple `C-xxx` inventions after IDEATION selection.
- For any `FULL PIPELINE` task, Ideation Council output is advisory only. The assigned agent must stop after `IDEATION`, obtain explicit user concept approval, and record it in `docs/task_workspaces/T-<ID>/HITL_APPROVAL.md` before minting any `C-xxx` invention ID or creating per-invention artifacts.

### CRITICAL - Referenced by existing specs but never specified

(No remaining CRITICAL items â€” T-060 completed as C35 Seismographic Sentinel.)

### HIGH - Core architectural gaps

(No remaining HIGH items â€” T-062 completed as C34 BSRF.)

### MEDIUM - Needed for deployment but not blocking architecture

(No remaining MEDIUM items â€” T-064 completed as C36 EMA-I.)

### LOW - Architectural completeness, not blocking

(No remaining LOW items â€” T-067 completed as C37 Epistemic Feedback Fabric.)

---

## AACP/AASL Full Replacement (Alternative B)

These tasks activate the sovereign Atrahasis communication stack described in the March 12, 2026 source packet under `C:\Users\jever\Atrahasis\AACP-AASL\`.

Policy notes:
- `T-200` through `T-291` are the protocol buildout tasks derived directly from the Alternative B strategy packet.
- `T-300` through `T-309` are mandatory retrofit tasks for the rest of the Atrahasis repo, because large parts of the current system assume `C4 ASV + A2A/MCP`.
- A2A/MCP bridges remain allowed as migration scaffolding, not as the intended end-state architecture.
- `C4 ASV` and related materials are retained as the historical baseline and compatibility reference; they are not normative design authority for `T-200`+ protocol-design tasks.
- Direct use of ASV-era materials is expected for supersession, audit, retrofit, migration, and compatibility tasks (`T-300`+), or when a task explicitly requires comparison against the old stack.
- Do not delete or archive ASV materials out of the working repo until the Alternative B retrofit program is complete.

### Dependency Safety Rules

- The `Dependencies` column is a hard gate, not a hint. If a listed prerequisite is not complete, the downstream task must stop rather than invent missing architecture.
- `FULL PIPELINE` tasks establish upstream design authority. `DIRECT SPEC`, `Governance`, `Analysis`, and `Packaging` tasks must consume those upstream artifacts instead of fabricating placeholders.
- `FULL PIPELINE` tasks must also honor the ideation approval gate: `recommended_concepts` are not self-approving, and no promoted invention may be minted without `docs/task_workspaces/T-<ID>/HITL_APPROVAL.md`.
- If a task discovers that its declared prerequisites are insufficient, the correct action is to add or assign a prerequisite task, not to fill the gap with speculative details.
- `T-301` is intentionally early. It audits the old `ASV + A2A/MCP` footprint so later retrofit tasks do not miss stale assumptions.
- Parallel-capacity notes below are **surface-safe dispatch ceilings**, not just dependency counts. They assume one writer per canonical surface.
- A task may be dependency-ready but still blocked if another active claim owns the same primary write surface: the same spec file, the same future `C` master spec, the same governance/shared-doc surface, or the same external AASL corpus.
- When a wave contains multiple direct-spec tasks on one primary surface, only one of those tasks may run at a time even if every dependency is complete.
- Claim files remain authoritative. If a task's concrete `scope.safe_zone_paths` overlap a live claim, stop and wait even if the wave note says capacity remains.
- The wave counts below are conservative planning numbers for delegation. If a claim reveals broader overlap than the table assumed, use the smaller number.

### Dispatch Lane Rules

- Treat the lane notes under each wave as the actual assignment rule. If two tasks appear on the same lane, they are mutually exclusive and must serialize.
- Do not assign two direct-spec tasks in the same wave unless they sit on different named lanes.
- For `FULL PIPELINE` tasks, the lane is the task workspace before approval and the minted `C-xxx` safe zone after approval. Two different `FULL PIPELINE` tasks are parallel-safe only if they are on different lanes and the ideation approval gate is respected.
- If a lane note says "broad existing-stack surface" or "shared governance/docs surface", assume overlap unless a fresh claim review proves otherwise.
- When in doubt, dispatch fewer tasks and let the claim review expand capacity instead of assuming the larger wave count is safe.

### Wave 1 - Foundation (Sequential)

These tasks should run first and in order.
Surface-safe dispatch ceiling: 1 task at a time.

| ID | Task | Type | Priority | Dependencies | Notes |
|----|------|------|----------|--------------|-------|

### Wave 1A - Early Audit (Can Run After T-200)

Surface-safe dispatch ceiling: 1 additional task. This wave can overlap with Wave 1 after `T-200`, so the early global ceiling is 2 concurrent tasks (`T-301` plus one Wave 1 task).

| ID | Task | Type | Priority | Dependencies | Notes |
|----|------|------|----------|--------------|-------|

### Wave 2 - Core Protocol (After T-210, Can Parallelize)

Surface-safe dispatch ceiling: no open tasks. Wave 2 is complete.

(No remaining open Wave 2 tasks - `T-211`, `T-212`, `T-213`, and `T-215` are complete. Historical note: `T-213` and `T-215` serialized because both refined the `C38` master spec surface.)

### Wave 3 - Transport, Auth, and Manifest (After Wave 2, Can Parallelize)

Surface-safe dispatch ceiling: no open tasks. Wave 3 is complete.
Dispatch lanes:
- Historical note: the serialized `C38` transport lane (`T-220` -> `T-221` -> `T-222` -> `T-223`) is complete.
- Historical note: `T-214` completed as `C41`, so downstream tasks now consume the canonical manifest authority surface rather than dispatching the invention lane.

| ID | Task | Type | Priority | Dependencies | Notes |
|----|------|------|----------|--------------|-------|
(No remaining open Wave 3 tasks - the serialized C38 transport lane is complete.)

### Wave 4 - Tool Connectivity and Operational Semantics (After T-211, T-212, T-230)

Surface-safe dispatch ceiling: 1 concurrent task.
Dispatch lanes:
- `Tool invention lane`: complete as `C42` Lease-Primed Execution Mesh (LPEM); downstream tasks now consume the canonical tool-authority surface.
- `C39 message-semantics lane`: `T-243`. Treat this lane as serialized because it continues to elaborate the message/resource/prompt/stream/sampling surface established by `C39`.
- `Security addendum lane`: complete as the `C40 v1.0.1` semantic-poisoning defense addendum; downstream tasks now consume the bounded admission-gate and manifest anti-spoofing surface.

| ID | Task | Type | Priority | Dependencies | Notes |
|----|------|------|----------|--------------|-------|
| T-243 | AACP Streaming and Push Protocol | DIRECT SPEC | HIGH | T-211, T-220, T-222 | Specify stream begin/data/end, push subscriptions, ordered reassembly, progress signals, and webhook delivery. |

### Wave 5 - Bridges, Framework, and Generation (After T-240)

Surface-safe dispatch ceiling: 4 tasks. Each task in this wave owns a separate invention surface once its dependencies are satisfied.
Dispatch lanes:
- `Bridge lane A`: `T-250`
- `Bridge lane B`: `T-251`
- `Framework lane`: `T-260`
- `Generation lane`: `T-270`

| ID | Task | Type | Priority | Dependencies | Notes |
|----|------|------|----------|--------------|-------|
| T-250 | MCP-to-AACP Universal Bridge | FULL PIPELINE | CRITICAL | T-240 | Design the generic bridge from MCP servers into AACP endpoints with automatic semantic enrichment and native-vs-bridge provenance markers. |
| T-251 | A2A-to-AACP Universal Bridge | FULL PIPELINE | HIGH | T-214 | Design the generic bridge from A2A Agent Cards/messages/tasks into Agent Manifests, AACP messages, and AASL semantic bundles. |
| T-260 | AACP Native Server Framework | FULL PIPELINE | CRITICAL | T-240, T-220, T-221 | Design the native server framework, decorator model, schema validation, auto-wrapping, provenance generation, and FastAPI/Express/Actix adapters. |
| T-270 | LLM Generation and Constrained Decoding for AASL-T | FULL PIPELINE | HIGH | T-212 | Design few-shot prompts, constrained decoding, dataset requirements, and benchmark targets for well-formed AASL-T generation. |

### Wave 6 - Ecosystem and Cross-Layer Integration (After Wave 5)

Surface-safe dispatch ceiling: 3 concurrent tasks.
Dispatch lanes:
- `Ecosystem lane`: `T-261`, `T-262`, `T-280`. Serialize these; `T-280` also remains blocked until `T-262` is complete.
- `Conformance lane`: `T-281`.
- `Cross-layer integration lane`: `T-290`. Treat as a broad existing-stack integration surface and do not overlap it with any retrofit task that touches the same layers.

| ID | Task | Type | Priority | Dependencies | Notes |
|----|------|------|----------|--------------|-------|
| T-261 | AACP Server Registry | DIRECT SPEC | HIGH | T-260, T-214 | Specify the public server registry, manifest format, tool indexing, search, trust scoring, and programmatic discovery. |
| T-262 | AACP SDK Architecture | DIRECT SPEC | HIGH | T-210, T-230, T-240, T-260 | Specify the 5-module SDK shape for Python, TypeScript, and Rust, including AACPClient/AACPServer surfaces and message builders. Keep it after `T-260` so the client/server API is shaped by the framework rather than guessed separately. |
| T-280 | AACP Developer Tooling Suite | DIRECT SPEC | MEDIUM | T-262 | Specify `aacp-cli`, AACP Inspector, bridge-management CLI, and editor/tooling support for message flows and semantic visualization. |
| T-281 | AACP Conformance and Certification Framework | DIRECT SPEC | MEDIUM | T-210, T-211, T-230, T-250, T-260 | Specify certification tiers, 1,000+ test vectors, interoperability methodology, bridge conformance, and transport binding matrices after the major protocol surfaces are defined. |
| T-290 | AACP v2 Cross-Layer Integration with Atrahasis Stack | DIRECT SPEC | HIGH | T-210, T-230, T-240, T-214 | Specify integration with C3, C5, C7, C8, C23, C24, C36, and the rest of the current stack. |

### Wave 7 - Validation, Governance, and Supersession Boundary (After Wave 6)

Surface-safe dispatch ceiling: 2 concurrent tasks.
Dispatch lanes:
- `Validation lane`: `T-291`
- `Governance/shared-doc lane`: `T-282`, `T-300`. These must serialize because both edit shared governance/read-first surfaces.

| ID | Task | Type | Priority | Dependencies | Notes |
|----|------|------|----------|--------------|-------|
| T-291 | AACP v2 Justification Test Specification | DIRECT SPEC | HIGH | T-250, T-260, T-270, T-290 | Define the seven pass/fail justification tests and fallback-to-Complement criteria. |
| T-282 | AACP Governance and Open-Source Release Plan | Governance | MEDIUM | T-260 | Define Apache 2.0 release scope, SEP process, contributor governance, foundation path, and early-adopter recruitment strategy. |
| T-300 | ADR: C4 Supersession Boundary and Compatibility Policy | Governance | CRITICAL | T-210, T-301 | Define how ADR-006 and ADR-007 are superseded, what remains authoritative from C4, and what becomes compatibility-only. Kept after the early audit so the boundary is defined against the actual old-stack footprint. |

### Wave 8 - Repo-Wide Retrofit (After Boundary and Integration Artifacts Exist)

These follow-on tasks revise the rest of the Atrahasis repo after the Alternative B architecture stabilizes.
Surface-safe dispatch ceiling: 3 concurrent tasks.
Dispatch lanes:
- `Core retrofit lane`: `T-302`, `T-303`. These must serialize because both touch the verification/communication core and overlap on `C5`-side surfaces.
- `Economics lane`: `T-304`
- `Governance retrofit lane`: `T-305`, `T-307`. These must serialize because both edit shared planning/governance docs.
- `Interface retrofit lane`: `T-306`. Blocked until `T-302` and `T-280` are complete; once open, it may overlap with one economics task and one governance task if claim review confirms no shared file collision.

| ID | Task | Type | Priority | Dependencies | Notes |
|----|------|------|----------|--------------|-------|
| T-302 | Cross-Layer Communication Retrofit Addendum | DIRECT SPEC | CRITICAL | T-300, T-301, T-210, T-211, T-214, T-290 | Rewrite communication assumptions across C3, C5, C7, C8, C9, C23, C24, C36, and C37 around AACP v2/AASL. |
| T-303 | Verification, Memory, and Provenance Retrofit | DIRECT SPEC | HIGH | T-301, T-240, T-250, T-290 | Align C5, C6, C34, and C35 trust boundaries, provenance handling, and native-vs-bridge semantics with the new stack. |
| T-304 | Economics, Funding, and Cost Model Rewrite | DIRECT SPEC | HIGH | T-301, T-290, T-291 | Recompute DSF, funding strategy, and build-vs-buy assumptions for sovereign transport, bridges, and protocol maintenance. |
| T-305 | Implementation Plan and Wave Sequencing Rewrite | Governance | HIGH | T-301, T-210, T-230, T-240, T-260, T-290 | Replace the current implementation roadmap with Alternative B sequencing, staffing, rollout gates, and ownership splits. |
| T-306 | Interface and Developer Experience Retrofit | DIRECT SPEC | MEDIUM | T-302, T-260, T-280 | Update EMA-I, developer/operator touchpoints, and tool assumptions for native AACP/AASL workflows. |
| T-307 | Migration, Bridge, and Fallback Strategy | Governance | HIGH | T-300, T-250, T-251, T-291 | Define coexistence, cutover, rollback triggers, bridge retirement criteria, and legacy compatibility windows. |

### Wave 9 - Cleanup and Publication

Surface-safe dispatch ceiling: 1 task launch from the Alternative B tranche. `T-308` starts first; `T-309` remains blocked until `T-308` is complete.
Dispatch lane:
- `Publication lane`: `T-308`, `T-309`. Serialize these; `T-309` remains blocked on `T-308`.

| ID | Task | Type | Priority | Dependencies | Notes |
|----|------|------|----------|--------------|-------|
| T-308 | Repo-Wide Terminology and Reference Sweep | Packaging | MEDIUM | T-300, T-301, T-302, T-307 | Replace stale ASV/A2A/MCP end-state language across read-first docs, spec introductions, and cross-references. |
| T-309 | External Review Package Refresh | Packaging | LOW | T-304, T-305, T-308 | Repackage the repo for external reviewers after the communication-architecture shift, including funding and implementation narrative updates. Absorbs the former `T-011` packaging scope. |

---

## Direct Spec Edits (No AAS Pipeline)

These are gaps that can be closed by adding sections to existing specs.

### HIGH Priority

| ID | Task | Type | Target Spec | Notes |
|----|------|------|-------------|-------|
(No remaining HIGH direct edit items â€” T-074 completed as C5 Section 10.5 Membrane Certificate Engine, T-076 completed as C14 Section 7.6 Governance Directive Registry.)

### MEDIUM Priority

| ID | Task | Type | Target Spec | Notes |
|----|------|------|-------------|-------|
(No remaining MEDIUM direct edit items â€” T-080 completed as C6 Section 4.6 Four-Tier Memory Model, T-083 completed as C14 Section 4.4 Trustee Ratification Interface, T-084 completed as C5 Section 10.6 Contestable Reliance Membrane.)

### LOW Priority

| ID | Task | Type | Target Spec | Notes |
|----|------|------|-------------|-------|
(No remaining LOW direct edit items. Legacy packaging task `T-011` has been folded into `T-309`.)

---

## Out of Scope (No Action Needed)

These items are not active work for the current AAS backlog:

- Physical planetary network deployment remains deferred beyond current AAS specification scope; current work stops at the architecture/specification layer.
- Legacy Verichain, CIOS, and Knowledge Cortex continuation work is out of scope as standalone lines because C5, C7, and C6 replaced them.

## User Dispatch Order (Simple)

Use this section for assignment order. It is intentionally simplified and already accounts for the known non-conflict lanes.
When a task listed here is completed, remove its task ID from this section as part of shared-state closeout. During parallel execution, queue that removal in the handoff rather than editing the UDO live.

1. `SOLO transport lane` -
2. `PARALLEL` - any one active transport task from Step 1
3. `SOLO` - `T-243`
4. `PARALLEL` - `T-250 + T-251 + T-260 + T-270`
5. `PARALLEL` - one of `T-261 / T-262 / T-280` + `T-281` + `T-290`
6. `PARALLEL` - `T-291` + one of `T-282 / T-300`
7. `PARALLEL` - one of `T-302 / T-303` + `T-304` + one of `T-305 / T-307`
8. `PARALLEL after T-302 and T-280` - `T-306` + `T-304` + one of `T-305 / T-307`
9. `SOLO` - `T-308`
10. `SOLO after T-308` - `T-309`

Completed tasks are archived in [COMPLETED.md](COMPLETED.md) (108 tasks).

---

*Last updated: 2026-03-13 (T-244 closeout - Nammu)*
