# C36 — Epistemic Membrane Architecture for Interfaces (EMA-I)

## Master Technical Specification

**Version:** 1.0.0
**Date:** 2026-03-12
**Status:** APPROVED
**Task:** T-064 Human & External Interface Layer
**Agent:** Adapa (734bcdbf)
**Document ID:** C36-MTS-v1.0

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Problem Statement](#2-problem-statement)
3. [Architecture Overview](#3-architecture-overview)
4. [Typed Interaction Receptors](#4-typed-interaction-receptors)
5. [Structured Translation Engine](#5-structured-translation-engine)
6. [Interaction Evidence Chain](#6-interaction-evidence-chain)
7. [Persona Projection Engine](#7-persona-projection-engine)
8. [Security Architecture](#8-security-architecture)
9. [Cross-Spec Integration Map](#9-cross-spec-integration-map)
10. [Transport Bindings](#10-transport-bindings)
11. [Deployment & Wave Integration](#11-deployment--wave-integration)
12. [Parameters](#12-parameters)
13. [Conformance Requirements](#13-conformance-requirements)
14. [Claims](#14-claims)
15. [Future Work](#15-future-work)
- [Appendix A: Session Type Formalism](#appendix-a-session-type-formalism)
- [Appendix B: Translation Galois Connection](#appendix-b-translation-galois-connection)
- [Appendix C: Persona Privilege Lattice Proof Sketch](#appendix-c-persona-privilege-lattice-proof-sketch)
- [Appendix D: Exemplar Receptor Definitions](#appendix-d-exemplar-receptor-definitions)
- [Appendix E: Evidence Record Schema](#appendix-e-evidence-record-schema)
- [Appendix F: Glossary](#appendix-f-glossary)

---

## 1. Introduction

The Atrahasis Agent System comprises 14+ architectural specifications (C3–C35) defining a planetary-scale epistemic infrastructure for AI agents. These specifications define coordination (C3), verification (C5), knowledge metabolism (C6), orchestration (C7), settlement (C8), identity (C32), runtime (C23), governance (C14), economics (C15/C18), defense (C11–C13), topology (C31), recovery (C34), monitoring (C33), security (C35), and infrastructure (C24).

None of them defines how a human being or an external system interacts with any of it.

This specification fills that gap. EMA-I is the sovereign boundary layer between the Atrahasis internal epistemic stack and all external entities — humans, external AI agents, enterprise systems, and developer tools. It is not an API gateway with extra vocabulary. It is an architecturally distinct layer that mediates, translates, evidences, and projects every external interaction.

### 1.1 Scope

**In scope:**
- Typed Interaction Receptor model with session type formalism
- Structured Translation Engine (deterministic, no NL)
- Interaction Evidence Chain with causal tracking
- Persona Projection Engine with non-interference guarantees
- Security architecture (authentication, authorization, rate limiting, membrane completeness)
- Cross-spec integration map (14 consuming specs, 4 producing specs)
- Transport bindings (REST, GraphQL, gRPC, WebSocket, MCP, A2A)
- C22 wave integration schedule

**Out of scope:**
- Specific UI layouts, form fields, or dashboard widget designs
- Natural language translation (deferred to v2.0, separate task)
- Mobile-native receptor family (deferred; Web + CLI + SDK sufficient)
- Real-time streaming projections (epoch-boundary refresh sufficient)

### 1.2 Relationship to Other Specifications

EMA-I sits at the boundary between the Atrahasis internal stack and the external world. It:
- **Consumes** C4 ASV (schema vocabulary), C14 (governance taxonomy), C18 (marketplace operations), C33 (incident capsules), C23 (cell status), C32 (agent identity), C5 (verification queries), C6 (knowledge retrieval), C35 (anomaly data), C34 (recovery status), C24 (habitat health), C22 (deployment status), C15 (economics), C16 (outreach)
- **Produces** evidence records for C5 PCVM, incident signals for C33 OINC, settlement operations for C8 DSF, traffic patterns for C35 Sentinel

### 1.3 Design Principles

1. **Sovereign Boundary**: The membrane has authority to deny, transform, rate-limit, and audit. It is not a passthrough proxy.
2. **Epistemic-Native**: Receptors bind to claim classes and epistemic objects (C4 ASV), not just data schemas.
3. **Session-Typed**: Every receptor is a session type (Honda et al. 1998), guaranteeing protocol compliance.
4. **Evidence-by-Default**: Every interaction generates a causal evidence record. No silent interactions.
5. **Projection-Consistent**: All persona views derive from the same frozen epoch state. Non-interference is proven.
6. **Transport-Agnostic**: The architecture is independent of transport protocol. REST, gRPC, MCP, and A2A are bindings, not the model.

---

## 2. Problem Statement

### 2.1 The Interface Gap

The Atrahasis stack defines how agents coordinate (C3), verify claims (C5), metabolize knowledge (C6), orchestrate tasks (C7), settle transactions (C8), and govern themselves (C14). But it does not define how any of the following users interact with these capabilities:

| User | Needs | Currently Specified |
|------|-------|---------------------|
| Human trustee | Vote on governance proposals, file tribunal cases, exercise emergency authority | C14 assumes interfaces exist (Section 12.3) |
| External compute provider | Submit task results, query verification status, check settlement | C18 assumes marketplace portal exists |
| System operator | Query incidents, trigger playbooks, monitor recovery, review anomalies | C33 assumes operational dashboard exists |
| Software developer | Validate schemas, run contract tests, generate SDKs, query API docs | C22 assumes developer tooling exists |
| External AI agent | Submit claims, query verification, look up credibility, retrieve knowledge | C5/C6/C23 assume agent-facing APIs exist |
| Nominating body | Submit candidates, track engagement, monitor tribunal quality | C16 assumes engagement portal exists |
| Enterprise customer | Access VaaS, submit tasks, query billing | C18 assumes enterprise API exists |

### 2.2 Why a Generic API Gateway Is Insufficient

A standard API gateway (Kong, Apigee, AWS API Gateway) routes requests by URL pattern, applies authentication middleware, and proxies to backend services. This is architecturally insufficient for Atrahasis because:

1. **Semantic gap**: The distance between a human trustee's mental model ("I want to vote on this proposal") and the internal epistemic representation (G-GOV-03 claim with Subjective Logic opinion vector, routed via C3 tidal epoch scheduling to C14 GTP template) is enormous. A generic gateway does not bridge it.

2. **Epistemic evidence**: Standard API gateways produce access logs ("who called what endpoint at what time"). Atrahasis requires interaction evidence that captures epistemic content — what claim class was involved, what translation occurred, what internal operations resulted, and what information was lost in translation.

3. **Persona-specific views**: RBAC dashboards show or hide widgets. Atrahasis requires semantically different projections of the same underlying epistemic state — a trustee sees governance health in constitutional language, while an operator sees the same system state as incident severity levels.

4. **Tidal epoch awareness**: External interactions must align with C3's tidal epoch scheduling. A governance vote submitted during one epoch may not take effect until the next. The interface layer must be temporally aware.

---

## 3. Architecture Overview

### 3.1 Structural Position

```
External World (Humans, APIs, Agents, Browsers)
          │
          ▼
┌──────────────────────────────────────────────┐
│     EMA-I: Epistemic Membrane Architecture   │
│                                              │
│  ┌──────────┐  ┌─────────┐  ┌────────────┐  │
│  │ Receptor │  │  STE    │  │ Evidence   │  │
│  │ Registry │  │(Transl.)│  │  Chain     │  │
│  └────┬─────┘  └────┬────┘  └──────┬─────┘  │
│       │              │              │        │
│  ┌────┴──────────────┴──────────────┴────┐   │
│  │        Persona Projection Engine      │   │
│  └───────────────────────────────────────┘   │
│                                              │
│  ┌───────────────────────────────────────┐   │
│  │     Security: Auth + AuthZ + Rate     │   │
│  └───────────────────────────────────────┘   │
└──────────────────────┬───────────────────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
     C7 RIF       C5 PCVM       C8 DSF
     C3 Tidal     C6 EMA        C14 Gov
     C23 SCR      C33 OINC      C32 MIA
     C35 Sent     C34 BSRF      C24 FHF
```

### 3.2 Request Lifecycle

Every external interaction follows this pipeline:

```
1. RECEIVE    — transport binding receives raw request
2. AUTHENTICATE — identity verified (OAuth 2.1, MIA AgentID, mTLS)
3. BIND       — persona family determined, receptor matched
4. VALIDATE   — session type checked against receptor definition
5. TRANSLATE  — STE converts external representation to internal operation descriptor
6. AUTHORIZE  — operation descriptor checked against persona's authorization
7. DISPATCH   — internal operation sent to owning spec's subsystem
8. RESPOND    — internal result translated back via STE concretization
9. EVIDENCE   — interaction evidence record generated (async, write-behind)
10. EMIT      — response sent to external caller
```

Critical invariant: **translation (step 5) never confers authority.** The translated operation descriptor is a data structure, not an execution. Authorization (step 6) is a separate gate.

---

## 4. Typed Interaction Receptors

### 4.1 Receptor Definition

A receptor is a session-typed interface point that mediates a specific class of external interaction. Formally:

```
Receptor := {
  receptor_id     : URN           -- unique, versioned identifier
  persona_family  : PersonaFamily -- one of {Trustee, Provider, Operator, Developer, Agent}
  session_type    : S             -- session type per Honda et al. (see Appendix A)
  signal_binding  : Schema        -- JSON Schema for accepted input
  operation_map   : OpDescriptor[]-- internal operations this receptor can trigger
  response_type   : Schema        -- JSON Schema for emitted output
  auth_level      : AuthLevel     -- minimum authorization required
  version         : SemVer        -- current version
  min_version     : SemVer        -- oldest accepted version (sunset policy)
  rate_policy     : RatePolicy    -- per-receptor rate limiting
  evidence_class  : EvidenceClass -- default evidence classification
}
```

### 4.2 Persona Families

Five persona families organize receptors by audience:

#### 4.2.1 Trustee Family

Consumers: Human trustees, tribunal members, nominating bodies, constitutional officers.

| Receptor | Session Type Summary | Internal Target | Auth Level |
|----------|---------------------|-----------------|------------|
| governance_vote | Auth → Proposal Context → Cast Vote → Receipt | C14 GTP → C3 G-class | TRUSTEE |
| constitutional_amendment | Auth → Amendment Draft → Review Period → Ratification | C14 Constitution → C3 G-class | TRUSTEE_QUORUM |
| tribunal_filing | Auth → Case Submission → Evidence Attach → Acknowledgment | C14 Tribunal | TRUSTEE |
| emergency_authority | Auth → Emergency Declaration → Confirmation → Activation | C14 Emergency → C3 ETR | TRUSTEE_SUPERMAJORITY |
| nominating_submission | Auth → Candidate Package → Validation → Confirmation | C16 Nominating Body | NOMINATING_BODY |
| cfr_query | Auth → CFI Request → CFI Report | C14 CFI | TRUSTEE |

#### 4.2.2 Provider Family

Consumers: External compute providers, enterprise customers, VaaS users.

| Receptor | Session Type Summary | Internal Target | Auth Level |
|----------|---------------------|-----------------|------------|
| task_submit | Auth → Task Description → Validation → Assignment | C18 Marketplace → C8 DSF | PROVIDER |
| task_result | Auth → Result Submission → Verification Status → Settlement | C18 → C5 PCVM → C8 DSF | PROVIDER |
| verification_request | Auth → Claim Submission → Verification Report | C5 PCVM VaaS | PROVIDER |
| provider_onboard | Auth → Credential Submission → Vetting → Activation | C18 → C32 MIA | PROVIDER_NEW |
| billing_query | Auth → Period Selection → Billing Report | C8 DSF → C15 ACI | PROVIDER |
| rate_subscribe | Auth → Subscription → Rate Updates (stream) | C15 Reference Rate | PROVIDER |

#### 4.2.3 Operator Family

Consumers: System operators, incident responders, habitat administrators.

| Receptor | Session Type Summary | Internal Target | Auth Level |
|----------|---------------------|-----------------|------------|
| incident_query | Auth → Filter Criteria → Capsule List → Detail | C33 OINC | OPERATOR |
| playbook_trigger | Auth → Playbook Selection → Parameters → Execution Status | C33 OINC | OPERATOR_SENIOR |
| recovery_status | Auth → Layer Selection → Predicate Status → Boot Progress | C34 BSRF | OPERATOR |
| habitat_health | Auth → Habitat Selection → Health Report | C24 FHF | OPERATOR |
| anomaly_review | Auth → Alert Selection → Correlation Context → Disposition | C35 Sentinel | OPERATOR |
| layer_status | Auth → Layer Selection → Status Report | C3/C5/C6/C7/C8 | OPERATOR |

#### 4.2.4 Developer Family

Consumers: Engineers, CI/CD systems, contract test runners, SDK consumers.

| Receptor | Session Type Summary | Internal Target | Auth Level |
|----------|---------------------|-----------------|------------|
| schema_validate | Auth → ASV Object → Validation Report | C4 ASV Validator | DEVELOPER |
| contract_test_run | Auth → Test Suite Selection → Results | C9 Contract Tests | DEVELOPER |
| sdk_generate | Auth → Language + Version → SDK Package | Receptor Registry | DEVELOPER |
| spec_query | Auth → Spec ID → Spec Content | Spec Repository | DEVELOPER |
| receptor_discover | Auth → Persona Filter → Receptor Catalog | Receptor Registry | DEVELOPER |
| deployment_status | Auth → Wave Selection → Status Report | C22 Deployment | DEVELOPER |

#### 4.2.5 Agent Family

Consumers: External AI agents, Atrahasis agents interacting via the membrane.

| Receptor | Session Type Summary | Internal Target | Auth Level |
|----------|---------------------|-----------------|------------|
| claim_submit | Auth → Claim Object (C4 ASV) → Submission Receipt | C5 PCVM | AGENT |
| verification_query | Auth → Claim Reference → Verification Status | C5 PCVM | AGENT |
| credibility_lookup | Auth → Agent Reference → Credibility Report | C5 Credibility Engine | AGENT |
| cell_status | Auth → Cell Reference → Status + Lease Info | C23 SCR | AGENT |
| knowledge_retrieve | Auth → Query Parameters → Knowledge Results | C6 EMA | AGENT |
| identity_register | Auth → Registration Package → AgentID + Receipt | C32 MIA | AGENT_NEW |
| epoch_query | Auth → Epoch Reference → Epoch Status + Timing | C3 Tidal | AGENT |

### 4.3 Receptor Registry

The receptor registry is the canonical, machine-readable catalog of all active receptors.

**Registry operations:**
- `list(persona_family?) → Receptor[]` — list all receptors, optionally filtered by persona
- `describe(receptor_id, version?) → ReceptorDefinition` — full receptor definition with session type
- `negotiate(receptor_id, version_range) → ReceptorVersion` — resolve client's version range to concrete version
- `export(format) → OpenAPI | GraphQL SDL | gRPC Proto` — generate transport-specific API definitions

**Registry properties:**
- Receptor definitions are immutable once published (append-only versioning)
- Deprecated receptors continue to function until `min_version` is reached
- Registry itself is exposed as a Developer receptor (`receptor_discover`)

### 4.4 Receptor Composition

Receptors may be composed sequentially when one receptor's output feeds another's input.

**Composition rules:**
- Only structured-path receptors are composable (REQ-17)
- Output type of receptor A must be subtype of input type of receptor B
- Authorization of composed chain is the join (⊔) of component authorizations in the persona lattice
- Evidence chain captures all intermediate results
- Maximum composition depth: P-01 (default 3)

**Composition is NOT supported for:**
- Cross-persona compositions (a Trustee receptor cannot compose with a Provider receptor)
- Receptors with side effects that modify state read by subsequent receptors in the chain

---

## 5. Structured Translation Engine

### 5.1 Translation Model

The STE performs deterministic, bidirectional translation between external representations and internal C4 ASV epistemic objects. Translation is modeled as a Galois connection (see Appendix B).

For each receptor R, the STE defines:
- **α_R (abstraction):** external_input → internal_operation_descriptor
  - Deterministic for all v1.0 receptors
  - Produces a typed operation descriptor, NOT an execution
  - Records any information lost as a translation_residual

- **γ_R (concretization):** internal_result → external_response
  - Deterministic for all v1.0 receptors
  - Applies persona-specific rendering rules
  - May introduce controlled ambiguity (e.g., simplifying Subjective Logic opinions to percentage confidence for Trustee display)

### 5.2 Translation Categories

| Category | Direction | Example | Internal Target |
|----------|-----------|---------|-----------------|
| Governance → G-class | Inbound | Trustee vote → G-GOV claim with opinion vector | C14 GTP template |
| Task → Settlement | Inbound | Provider task result → settlement operation descriptor | C8 DSF Stream 5 |
| Incident → Capsule | Inbound | Operator query → OINC capsule retrieval filter | C33 OINC |
| Schema → Validation | Inbound | Developer ASV object → conformance check | C4 Validator |
| Claim → PCVM | Inbound | Agent claim assertion → verification request | C5 PCVM |
| Knowledge → Query | Inbound | Agent retrieval request → EMA query | C6 EMA |
| State → Projection | Outbound | Internal epoch state → persona-rendered response | PPE |

### 5.3 Translation Residuals

When α_R loses information during translation, the lost content is captured in a `translation_residual` field attached to the interaction evidence record. This ensures:
- Auditors can reconstruct the original input from evidence + residual
- Translation quality can be monitored over time
- Receptors that consistently produce large residuals are flagged for redesign

### 5.4 Translation Invariants

1. **Soundness**: For all valid inputs i, α_R(i) is a valid internal operation descriptor (REQ-07)
2. **Type preservation**: α_R maps each input to an operation descriptor whose claim class matches the receptor's declared operation_map (REQ-08)
3. **Determinism**: For identical inputs, α_R produces identical outputs (REQ-09)
4. **Residual completeness**: The union of α_R(i) and residual_R(i) is information-equivalent to i (REQ-10)

---

## 6. Interaction Evidence Chain

### 6.1 Purpose

Every interaction through the membrane generates a causal evidence record. The IEC serves three functions:
1. **Audit trail**: who interacted, through which receptor, what resulted
2. **Verification input**: evidence records above ROUTINE class feed C5 PCVM as D-class claims
3. **Incident correlation**: HIGH_CONSEQUENCE and EMERGENCY evidence feeds C33 OINC

### 6.2 Evidence Record Structure

```json
{
  "evidence_id": "uuid-v7",
  "timestamp": "2026-03-12T09:15:32.123456789Z",
  "tidal_epoch": "epoch-42157",
  "receptor_id": "urn:atrahasis:receptor:trustee:governance_vote:v2.1",
  "persona": "Trustee",
  "actor_id": "sha256:ab12cd34...",

  "input_hash": "sha256:...",
  "translation_result": { "op_type": "G-GOV-03", "claim_class": "G", "...": "..." },
  "translation_residual": { "lost_fields": [], "residual_size_bytes": 0 },
  "internal_ops_triggered": ["op:c14:governance_vote:42157-001"],
  "response_hash": "sha256:...",

  "prev_evidence_hash": "sha256:...",
  "evidence_hash": "sha256:...",

  "evidence_class": "SIGNIFICANT",
  "retention_days": 365
}
```

### 6.3 Evidence Classification

| Class | Trigger | Retention | PCVM Commit | OINC Forward |
|-------|---------|-----------|-------------|--------------|
| ROUTINE | Developer schema validation, Agent epoch query | P-10 (90 days) | No | No |
| SIGNIFICANT | Provider task submission, Agent claim submission | P-11 (1 year) | Yes (batch) | No |
| HIGH_CONSEQUENCE | Trustee governance vote, Provider settlement, Operator playbook trigger | P-12 (7 years) | Yes (immediate) | Yes |
| EMERGENCY | Emergency authority activation, membrane bypass detection | P-13 (perpetual) | Yes (immediate) | Yes (priority) |

### 6.4 Evidence Chain Integrity

- Records are append-only with cryptographic hash chaining (SHA-256)
- Each record includes `prev_evidence_hash`, creating a tamper-evident chain
- Periodic batch commitments to C5 PCVM at interval P-02 (default: every 100 records)
- PCVM commitments create externally-verifiable anchors in the evidence chain
- Evidence for the same tidal epoch is co-located for efficient querying

### 6.5 Causal Tracking

Evidence records link to internal operations via `internal_ops_triggered` — a list of causal references to operations in the owning specs. This is causal tracking, not temporal correlation:
- The evidence record is the *cause*; the internal operations are *effects*
- If an internal operation was not caused by the membrane interaction, it is not linked
- Causal completeness is guaranteed by the dispatch pipeline: only operations produced by step 7 (DISPATCH) are linked

### 6.6 Asynchronous Generation

Evidence generation is write-behind: the response is sent to the external caller (step 10) before the evidence record is committed (step 9 is async). This keeps evidence off the critical latency path.

The write-behind guarantee: evidence records for a tidal epoch are committed before the epoch boundary. If the membrane crashes between response and evidence commit, the evidence record is reconstructed from the dispatch log on recovery.

---

## 7. Persona Projection Engine

### 7.1 Projection Function

For each persona P and epoch E, the PPE computes:

```
Projection(P, E) :=
  state(E)                          -- frozen epoch state
  |> authorize(P)                   -- filter to P's authorized data
  |> transform(P.rendering_rules)   -- apply persona-specific semantics
  |> format(P.output_format)        -- format for P's consumption
```

Each projection is a **pure function** of (internal_state, persona_type, epoch). No side effects, no hidden state.

### 7.2 Epoch Binding

Projections are computed against **frozen epoch state** at the C3 tidal epoch boundary. Within an epoch:
- All projections of the same epoch are mutually consistent
- Projections are immutable once computed (cacheable)
- Projection staleness is bounded by P-14 (default: 1 TIDAL_EPOCH = 3600s)

For intra-epoch "live" views (e.g., Operator monitoring active incidents), the projection includes a `speculative` section with uncommitted state, clearly marked as non-authoritative.

### 7.3 Non-Interference

The persona privilege lattice defines a partial order on personas:

```
         Trustee
        /       \
   Provider    Operator
        \       /
        Developer
           |
        Agent (external)
```

**Non-interference property (REQ-20):** For any two personas P_low ≤ P_high in the lattice, changes to state visible only at P_high level must NOT alter P_low's projection. Formally:

∀ P_low ≤ P_high, ∀ state changes δ visible only at P_high:
  Projection(P_low, E) = Projection(P_low, E ⊕ δ)

See Appendix C for proof sketch.

### 7.4 Per-Persona Rendering

| Persona | Rendering Rules | Language Register |
|---------|----------------|-------------------|
| Trustee | Governance decisions in constitutional language, CFI trends, tribunal case summaries, emergency status | Legal/constitutional |
| Provider | Task economics, verification pass rates, settlement summaries, SLA metrics, earnings reports | Marketplace/financial |
| Operator | Incident severity levels, layer health indicators, recovery progress, anomaly classifications | Operational/technical |
| Developer | Contract test results, schema conformance, API documentation, spec version diffs | Technical/engineering |
| Agent | C4 ASV native objects, verification statuses, credibility scores, epoch timing | C4 ASV JSON |

### 7.5 Projection Computation Strategy

- **Precomputed at epoch boundary**: Operator and Agent projections (high-frequency access)
- **Lazy (computed on request)**: Trustee and Provider projections (lower frequency)
- **Incremental**: For monotone projection functions, delta updates within epoch
- **Full recomputation**: For non-monotone projections, at epoch boundary only

---

## 8. Security Architecture

### 8.1 Authentication

| Actor Type | Method | Identity Binding |
|-----------|--------|-----------------|
| Human user | OAuth 2.1 with PKCE | Mapped to persona via institutional role |
| Institutional partner | SAML 2.0 / OIDC federation | Mapped to Trustee or Provider persona |
| AI agent (internal) | C32 MIA AgentID (Ed25519 signature) | Mapped to Agent persona |
| AI agent (external) | MIA registration + API key | Mapped to Agent persona |
| External system | mTLS + API key | Mapped to Provider or Developer persona |
| CI/CD pipeline | Service account + OIDC | Mapped to Developer persona |

Authentication happens at step 2, **before** receptor binding (step 3) and translation (step 5). This ordering prevents persona spoofing attacks.

### 8.2 Authorization Model

Authorization operates at three levels:

1. **Persona level**: Authenticated identity → persona family (determines which receptors are accessible)
2. **Receptor level**: Each receptor declares a minimum auth_level (e.g., `TRUSTEE_QUORUM` for constitutional amendments)
3. **Operation level**: Translated operation descriptor is authorized against the persona's fine-grained permissions

The authorization check at step 6 is **independent of translation**. The STE produces an operation descriptor; authorization decides whether the persona may execute it. This separation implements the principle of least authority (Miller 2006).

### 8.3 Rate Limiting

Rate limits are enforced per-persona, per-receptor, and per-actor:

| Dimension | Scope | Default |
|-----------|-------|---------|
| Per-persona | Global per persona family | P-04 through P-08 |
| Per-receptor | Per receptor type | Defined in receptor's rate_policy |
| Per-actor | Per authenticated identity | Derived from persona limit ÷ expected actor count |
| Adaptive | Evidence class | HIGH_CONSEQUENCE operations have 10% of normal burst limit |

### 8.4 Membrane Completeness

**Constitutional requirement (REQ-25):** All external interactions with the Atrahasis stack MUST pass through an EMA-I receptor. Direct access to internal components from outside the membrane is prohibited.

Enforcement mechanisms:
- Internal components are deployed on private networks, not addressable from outside
- C35 Sentinel monitors for traffic patterns suggesting membrane bypass
- MEMBRANE_BYPASS_ALERT_THRESHOLD (P-16, default: 1 event) triggers EMERGENCY evidence classification and OINC incident

### 8.5 Receptor Version Security

- Receptors have a minimum accepted version (min_version in receptor definition)
- Global minimum version lag: P-09 (default: 2 major versions behind current)
- Sunset notification: 2 tidal epochs before min_version enforcement
- Version downgrade attempts are logged as SIGNIFICANT evidence

---

## 9. Cross-Spec Integration Map

### 9.1 Inbound (External → Internal via EMA-I)

| Source Persona | Receptor | Target Spec | Target Operation | Claim Class |
|----------------|----------|-------------|------------------|-------------|
| Trustee | governance_vote | C14 | GTP governance decision | G |
| Trustee | constitutional_amendment | C14 | Constitutional amendment proposal | G |
| Trustee | tribunal_filing | C14 | Tribunal case submission | G |
| Trustee | emergency_authority | C14 → C3 | Emergency Tidal Rollback | G |
| Trustee | nominating_submission | C16 | Candidate package submission | — |
| Provider | task_submit | C18 → C8 | Task assignment + settlement creation | — |
| Provider | task_result | C18 → C5 → C8 | Result submission + verification + settlement | D/E |
| Provider | verification_request | C5 | VaaS verification | per claim |
| Provider | provider_onboard | C18 → C32 | Provider registration + identity creation | — |
| Operator | incident_query | C33 | Capsule retrieval | — |
| Operator | playbook_trigger | C33 | Playbook execution | — |
| Operator | recovery_status | C34 | Predicate status query | — |
| Operator | anomaly_review | C35 | Alert disposition | — |
| Developer | schema_validate | C4 | ASV conformance check | — |
| Developer | contract_test_run | C9 | Contract test execution | — |
| Agent | claim_submit | C5 | Claim verification submission | per claim |
| Agent | knowledge_retrieve | C6 | EMA knowledge query | K |
| Agent | identity_register | C32 | Agent registration | — |

### 9.2 Outbound (Internal → External via EMA-I)

| Source Spec | Integration | Target |
|-------------|-------------|--------|
| C5 PCVM | IEC evidence records (SIGNIFICANT+) committed as D-class claims | Verification layer |
| C33 OINC | IEC evidence records (HIGH_CONSEQUENCE+) forwarded for incident correlation | Operations layer |
| C8 DSF | Provider settlement operations from marketplace receptors | Settlement layer |
| C35 Sentinel | Membrane traffic patterns as anomaly detection input | Security layer |

### 9.3 Contract Bindings

Each integration point defines a contract:

```
Contract(EMA-I → C14) := {
  preconditions:  authenticated Trustee, valid governance_vote session
  postconditions: G-class claim submitted to C3, evidence record generated
  invariants:     vote is idempotent within epoch, vote record is immutable
}
```

Contract tests (C9) must cover all 18 inbound and 4 outbound integration points.

---

## 10. Transport Bindings

EMA-I is transport-agnostic. The receptor model defines interactions; transport bindings deliver them.

### 10.1 Supported Transports

| Transport | Primary Use | Generation Source | Notes |
|-----------|------------|-------------------|-------|
| REST/HTTP 2 | Human-facing web interfaces, Developer APIs | OpenAPI 3.1 from receptor registry | Standard request-response |
| GraphQL | Complex queries across multiple receptors | GraphQL SDL from receptor registry | For Developer and Operator projections |
| gRPC | High-performance agent-to-membrane | Proto3 from receptor registry | For Agent and Provider receptors |
| WebSocket | Real-time subscriptions | Custom from receptor registry | Operator incident feeds, Agent epoch events |
| MCP | AI agent tool interface | MCP tool definitions from receptor registry | C4 ASV objects as MCP content |
| A2A | Agent-to-agent via membrane | A2A message parts from receptor registry | C4 ASV objects as A2A parts |

### 10.2 Transport Invariant

All transports go through the same receptor pipeline (Section 3.2). Transport bindings handle serialization/deserialization and connection management only. The receptor validation, translation, authorization, and evidence generation are transport-independent.

### 10.3 Schema Generation

The receptor registry generates transport-specific schemas on demand:
- `sdk_generate("typescript", "v2.1")` → TypeScript SDK with typed clients per persona family
- `sdk_generate("python", "v2.1")` → Python SDK
- `sdk_generate("rust", "v2.1")` → Rust SDK (for internal use)

Generated SDKs hide session type complexity. Developers interact with typed method calls; session type compliance is enforced by the generated client code.

---

## 11. Deployment & Wave Integration

### 11.1 C22 Wave Mapping

| Wave | EMA-I Component | Receptors | Dependencies |
|------|-----------------|-----------|--------------|
| W1 (Foundation) | Receptor registry, STE core, Evidence chain, Developer receptors | schema_validate, contract_test_run, receptor_discover, sdk_generate | C4 ASV, C9 Contracts |
| W2 (Coordination) | Agent receptors, PCVM evidence integration | claim_submit, verification_query, credibility_lookup, epoch_query, identity_register | C5 PCVM, C3 Tidal, C32 MIA |
| W3 (Intelligence) | Operator receptors, Persona projections, OINC integration | incident_query, playbook_trigger, recovery_status, anomaly_review, layer_status | C33 OINC, C34 BSRF, C35 Sentinel |
| W4 (Defense) | Provider receptors, Marketplace integration, Settlement evidence | task_submit, task_result, verification_request, provider_onboard, billing_query | C18, C8 DSF, C15 |
| W5 (Governance) | Trustee receptors, Full PPE with non-interference proof | governance_vote, constitutional_amendment, tribunal_filing, emergency_authority, nominating_submission | C14 AiBC, C16 Outreach |

### 11.2 Maturity Tiers

| Tier | Coverage | Evidence |
|------|----------|---------|
| Stub (~20%) | Receptor registry + 2 Developer receptors + basic evidence | Schema validation works end-to-end |
| Functional (~60%) | All Developer + Agent receptors, structured translation, evidence chain | Agents can submit claims and query verification through membrane |
| Hardened (~90%) | All 5 persona families, full PPE, PCVM/OINC integration | All external interactions go through membrane with evidence |
| Production (~100%) | Non-interference proof verified, membrane completeness enforced | Full security guarantees operational |

---

## 12. Parameters

| ID | Parameter | Default | Range | Governor |
|----|-----------|---------|-------|----------|
| P-01 | MAX_RECEPTOR_COMPOSITION_DEPTH | 3 | 1–10 | Stiftung Board |
| P-02 | EVIDENCE_CHAIN_COMMIT_INTERVAL | 100 records | 10–1000 | Operations |
| P-03 | PROJECTION_CACHE_TTL | 3600s (1 TIDAL_EPOCH) | 60–7200 | Operations |
| P-04 | RATE_LIMIT_TRUSTEE_RPM | 60 | 10–300 | Stiftung Board |
| P-05 | RATE_LIMIT_PROVIDER_RPM | 600 | 100–3000 | Operations |
| P-06 | RATE_LIMIT_OPERATOR_RPM | 300 | 60–1500 | Operations |
| P-07 | RATE_LIMIT_DEVELOPER_RPM | 1200 | 300–6000 | Operations |
| P-08 | RATE_LIMIT_AGENT_RPM | 6000 | 1000–30000 | Operations |
| P-09 | MIN_RECEPTOR_VERSION_LAG | 2 major versions | 1–5 | Stiftung Board |
| P-10 | EVIDENCE_RETENTION_ROUTINE | 90 days | 30–365 | Stiftung Board |
| P-11 | EVIDENCE_RETENTION_SIGNIFICANT | 365 days | 180–730 | Stiftung Board |
| P-12 | EVIDENCE_RETENTION_HIGH_CONSEQUENCE | 2555 days (7 years) | 1095–perpetual | Stiftung Board |
| P-13 | EVIDENCE_RETENTION_EMERGENCY | perpetual | perpetual | Constitutional (L0) |
| P-14 | PROJECTION_STALENESS_MAX | 3600s (1 TIDAL_EPOCH) | 60–36000 | Operations |
| P-15 | PCVM_COMMIT_THRESHOLD | SIGNIFICANT | ROUTINE–EMERGENCY | Stiftung Board |
| P-16 | MEMBRANE_BYPASS_ALERT_THRESHOLD | 1 event | 1–10 | Constitutional (L0) |

---

## 13. Conformance Requirements

### 13.1 Receptor Requirements

| ID | Requirement | Verification |
|----|-------------|-------------|
| REQ-01 | Every receptor MUST have a unique, versioned URN identifier | Registry validation |
| REQ-02 | Every receptor MUST declare a session type per the formalism in Appendix A | Type checker |
| REQ-03 | Every receptor MUST belong to exactly one persona family | Registry validation |
| REQ-04 | Every receptor MUST declare signal_binding and response_type as JSON Schema | Schema validation |
| REQ-05 | Deprecated receptors MUST continue to function until min_version is reached | Integration test |
| REQ-06 | Receptor registry MUST support export to OpenAPI 3.1, GraphQL SDL, and gRPC Proto3 | Export validation |

### 13.2 Translation Requirements

| ID | Requirement | Verification |
|----|-------------|-------------|
| REQ-07 | STE abstraction α_R MUST produce a valid internal operation descriptor for all valid inputs | Property test |
| REQ-08 | STE abstraction α_R MUST preserve claim class: translated operation's claim class matches receptor's operation_map | Property test |
| REQ-09 | STE abstraction α_R MUST be deterministic: identical inputs produce identical outputs | Property test |
| REQ-10 | STE MUST capture translation residuals: α_R(i) ∪ residual_R(i) ≡ i | Property test |
| REQ-11 | STE translation MUST NOT confer authority: translated descriptors are data, not executions | Architecture review |
| REQ-12 | STE concretization γ_R MUST apply persona-specific rendering rules | Integration test |

### 13.3 Evidence Requirements

| ID | Requirement | Verification |
|----|-------------|-------------|
| REQ-13 | Every interaction through the membrane MUST generate an evidence record | Integration test |
| REQ-14 | Evidence records MUST include causal links to all internal operations triggered | Causal completeness test |
| REQ-15 | Evidence chain MUST be cryptographically hash-chained (SHA-256) | Chain integrity test |
| REQ-16 | Evidence records above PCVM_COMMIT_THRESHOLD MUST be committed to C5 PCVM | PCVM integration test |

### 13.4 Composition & Projection Requirements

| ID | Requirement | Verification |
|----|-------------|-------------|
| REQ-17 | Only structured-path receptors MAY be composed; NL receptors (v2.0+) MUST NOT compose | Type checker |
| REQ-18 | Composed receptor chain authorization MUST be the join of component authorizations | Authorization test |
| REQ-19 | Projection computation MUST be a pure function of (state, persona, epoch) | Architecture review |
| REQ-20 | Persona projections MUST satisfy non-interference across the privilege lattice | Formal proof |
| REQ-21 | Projections MUST be computed against frozen epoch state | Integration test |

### 13.5 Security Requirements

| ID | Requirement | Verification |
|----|-------------|-------------|
| REQ-22 | Authentication MUST occur before receptor binding and translation | Pipeline ordering test |
| REQ-23 | Authorization MUST be checked independently of translation (principle of least authority) | Architecture review |
| REQ-24 | Rate limiting MUST be enforced per-persona, per-receptor, and per-actor | Load test |
| REQ-25 | All external interactions MUST pass through an EMA-I receptor (membrane completeness) | Network architecture audit |
| REQ-26 | Membrane bypass detection MUST trigger EMERGENCY evidence and OINC incident | Integration test |

### 13.6 Integration Requirements

| ID | Requirement | Verification |
|----|-------------|-------------|
| REQ-27 | HIGH_CONSEQUENCE and EMERGENCY evidence MUST be forwarded to C33 OINC | OINC integration test |
| REQ-28 | Provider marketplace receptors MUST produce C8 DSF-compatible settlement operations | DSF integration test |
| REQ-29 | Agent receptors MUST accept and produce C4 ASV-conformant objects | ASV conformance test |
| REQ-30 | Trustee governance receptors MUST produce C14 GTP-compatible governance operations | GTP integration test |
| REQ-31 | All transport bindings MUST route through the same receptor pipeline | Transport invariant test |
| REQ-32 | Generated SDKs MUST enforce session type compliance at the client level | SDK validation test |

---

## 14. Claims

### Claim 1: Session-Typed Epistemic Receptor Architecture

A method for mediating external interactions with an epistemic multi-agent system, wherein typed interaction receptors formalized via session types (Honda et al. 1998) bind to epistemic claim classes and guarantee protocol compliance, providing compile-time assurance that interactions follow the declared signal-binding, operation-triggering, and response-emission sequence for each of five persona families.

### Claim 2: Galois-Connection Translation with Residual Capture

A translation method for bidirectional conversion between external human-native representations and internal epistemic objects (9-class claim taxonomy with Subjective Logic opinions), formalized as a Galois connection (Cousot & Cousot 1977), wherein information loss during abstraction is captured in translation residual records attached to the interaction evidence chain, enabling auditable reconstruction of original input from translated result plus residual.

### Claim 3: Causal Interaction Evidence Chain with PCVM Integration

A method for generating causal evidence records for every interaction at the boundary of an epistemic multi-agent system, wherein each record causally links to internal operations triggered (not just temporally correlated), uses cryptographic hash chaining for tamper detection, and is periodically committed to a formal verification membrane (C5 PCVM) as first-class epistemic claims.

### Claim 4: Non-Interfering Persona Projections over Epistemic State

A method for computing purpose-built views of epistemic system state (claims, verification proofs, tidal epoch timing) for different audience personas, wherein projections are computed against frozen epoch state (guaranteeing mutual consistency), satisfy the non-interference property across a persona privilege lattice (Goguen & Meseguer 1982), and render the same underlying epistemic state in persona-appropriate semantic vocabulary.

---

## 15. Future Work

### 15.1 v2.0: Natural Language Translation Path
- Interpretive Translation Engine for NL and ambiguous inputs
- Produces ranked interpretations with confidence scores
- NL-translated operations treated as untrusted, requiring confirmation for high-consequence operations
- Separate admission control and rate limiting for NL queue
- NOT composable with other receptors

### 15.2 v2.0: Mobile-Native Receptor Family
- Optimized for mobile constraints (bandwidth, latency, battery)
- Push notification integration for Trustee and Operator personas
- Offline-capable projections with epoch-boundary sync

### 15.3 v2.0: Real-Time Streaming Projections
- WebSocket/SSE-based continuous projection updates
- Intra-epoch speculative state streaming with clear non-authoritative marking
- Subscription-based event filtering per persona

### 15.4 v2.0: Receptor Marketplace
- Third-party receptor definitions contributed by ecosystem developers
- Receptor certification process (security audit + session type verification)
- Community-maintained receptor versions

---

## Appendix A: Session Type Formalism

Session types (Honda, Vasconcelos, Kubo 1998) describe communication protocols as types. The basic constructs:

```
S ::= !T.S    -- send value of type T, then continue as S
    | ?T.S    -- receive value of type T, then continue as S
    | S₁ ⊕ S₂ -- internal choice (sender decides)
    | S₁ & S₂ -- external choice (receiver decides)
    | μX.S    -- recursive type
    | end     -- session complete
```

**Example: governance_vote receptor session type:**

```
GovernanceVoteSession =
  ?Authenticate(AgentID, Credential).
  !ProposalContext(ProposalID, Summary, Rules, Deadline).
  ?CastVote(Choice, Rationale) ⊕ ?Abstain(Reason).
  !VoteReceipt(RecordID, EvidenceRef, EpochCommitment).
  end
```

**Subtyping for version compatibility:**
A receptor version v(n+1) is backward compatible with v(n) if its session type is a subtype:
- Covariant on outputs (v(n+1) may send more specific types)
- Contravariant on inputs (v(n+1) may accept more general types)

This follows Gay & Hole (2005) session subtyping.

---

## Appendix B: Translation Galois Connection

For each receptor R, the STE defines a Galois connection (α_R, γ_R) between:
- External representation lattice E (ordered by information content)
- Internal operation lattice I (ordered by specificity)

**Properties:**
1. α_R and γ_R are monotone
2. α_R ∘ γ_R ≥ id_I (abstracting then concretizing is conservative — may add information)
3. γ_R ∘ α_R ≤ id_E (concretizing then abstracting loses information — the residual)

The translation residual for input e ∈ E is:
```
residual_R(e) = e - (γ_R ∘ α_R)(e)
```

This residual is captured in the evidence record, making the translation auditably reconstructible.

---

## Appendix C: Persona Privilege Lattice Proof Sketch

**Theorem (Non-Interference):** For any P_low ≤ P_high in the persona lattice, and any state change δ visible only at P_high:

```
Projection(P_low, E) = Projection(P_low, E ⊕ δ)
```

**Proof sketch:**
1. Projection(P, E) = format(P, transform(P, authorize(P, state(E))))
2. authorize(P_low, ·) filters state to P_low's authorized set A_low
3. δ is visible only at P_high ⟹ δ ∩ A_low = ∅ (by lattice definition)
4. Therefore state(E) ∩ A_low = state(E ⊕ δ) ∩ A_low
5. Since authorize, transform, and format are deterministic functions of their inputs:
   Projection(P_low, E) = Projection(P_low, E ⊕ δ) ∎

**Caveat:** This holds when the authorize filter is a simple set intersection. If authorization depends on state that is itself modified by δ (e.g., δ changes P_low's permissions), the property requires additional constraints. The design avoids this by making persona authorization static within an epoch.

---

## Appendix D: Exemplar Receptor Definitions

### D.1 governance_vote (Trustee Family)

```yaml
receptor_id: "urn:atrahasis:receptor:trustee:governance_vote:v1.0"
persona_family: Trustee
session_type: "GovernanceVoteSession"  # See Appendix A
signal_binding:
  type: object
  required: [proposal_id, vote_choice]
  properties:
    proposal_id: { type: string, format: proposal-urn }
    vote_choice: { type: string, enum: [approve, reject, abstain] }
    rationale: { type: string, maxLength: 4096 }
operation_map:
  - op_type: G-GOV-03
    target_spec: C14
    claim_class: G
response_type:
  type: object
  properties:
    vote_record_id: { type: string }
    evidence_ref: { type: string, format: evidence-urn }
    epoch_committed: { type: string }
    status: { type: string, enum: [recorded, pending_epoch, rejected] }
auth_level: TRUSTEE
version: "1.0.0"
min_version: "1.0.0"
rate_policy: { rpm: 10, burst: 3 }
evidence_class: HIGH_CONSEQUENCE
```

### D.2 claim_submit (Agent Family)

```yaml
receptor_id: "urn:atrahasis:receptor:agent:claim_submit:v1.0"
persona_family: Agent
session_type: "ClaimSubmitSession"
signal_binding:
  $ref: "urn:atrahasis:asv:schema:claim:v2.0"  # C4 ASV CLM schema
operation_map:
  - op_type: PCVM_SUBMIT
    target_spec: C5
    claim_class: per_input  # determined by input CLM.epistemic_class
response_type:
  type: object
  properties:
    submission_id: { type: string }
    verification_status: { type: string, enum: [queued, fast_tracked, rejected] }
    estimated_completion_epoch: { type: string }
auth_level: AGENT
version: "1.0.0"
min_version: "1.0.0"
rate_policy: { rpm: 100, burst: 20 }
evidence_class: SIGNIFICANT
```

### D.3 incident_query (Operator Family)

```yaml
receptor_id: "urn:atrahasis:receptor:operator:incident_query:v1.0"
persona_family: Operator
session_type: "IncidentQuerySession"
signal_binding:
  type: object
  properties:
    severity_filter: { type: array, items: { type: string, enum: [info, warning, critical, emergency] } }
    time_range: { type: object, properties: { from: { type: string, format: date-time }, to: { type: string, format: date-time } } }
    layer_filter: { type: array, items: { type: string } }
    status_filter: { type: array, items: { type: string, enum: [open, contained, resolved, reviewed] } }
operation_map:
  - op_type: OINC_QUERY
    target_spec: C33
    claim_class: null  # read-only, no claim generated
response_type:
  type: object
  properties:
    incidents: { type: array, items: { $ref: "#/IncidentSummary" } }
    total_count: { type: integer }
    epoch_snapshot: { type: string }
auth_level: OPERATOR
version: "1.0.0"
min_version: "1.0.0"
rate_policy: { rpm: 60, burst: 10 }
evidence_class: ROUTINE
```

---

## Appendix E: Evidence Record Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:atrahasis:emai:evidence:v1.0",
  "type": "object",
  "required": ["evidence_id", "timestamp", "tidal_epoch", "receptor_id", "persona",
               "actor_id", "input_hash", "translation_result", "response_hash",
               "prev_evidence_hash", "evidence_hash", "evidence_class"],
  "properties": {
    "evidence_id": { "type": "string", "format": "uuid" },
    "timestamp": { "type": "string", "format": "date-time" },
    "tidal_epoch": { "type": "string" },
    "receptor_id": { "type": "string", "format": "urn" },
    "persona": { "type": "string", "enum": ["Trustee", "Provider", "Operator", "Developer", "Agent"] },
    "actor_id": { "type": "string" },
    "input_hash": { "type": "string" },
    "translation_result": { "type": "object" },
    "translation_residual": { "type": "object" },
    "internal_ops_triggered": { "type": "array", "items": { "type": "string" } },
    "response_hash": { "type": "string" },
    "prev_evidence_hash": { "type": "string" },
    "evidence_hash": { "type": "string" },
    "evidence_class": { "type": "string", "enum": ["ROUTINE", "SIGNIFICANT", "HIGH_CONSEQUENCE", "EMERGENCY"] },
    "retention_days": { "type": "integer" }
  }
}
```

---

## Appendix F: Glossary

| Term | Definition |
|------|-----------|
| **Receptor** | A session-typed interface point that mediates a specific class of external interaction with the Atrahasis stack |
| **Persona Family** | One of five audience categories (Trustee, Provider, Operator, Developer, Agent) that organize receptors by consumer type |
| **STE** | Structured Translation Engine — deterministic bidirectional converter between external and internal representations |
| **IEC** | Interaction Evidence Chain — append-only, hash-chained record of all membrane interactions |
| **PPE** | Persona Projection Engine — computes audience-specific views of internal epistemic state |
| **Galois Connection** | A pair of monotone functions (α, γ) between ordered sets satisfying specific closure properties; used to formalize lossy-but-sound translation |
| **Session Type** | A type-theoretic formalism (Honda et al. 1998) describing the protocol of a communication session as a type |
| **Translation Residual** | Information lost during STE abstraction, captured in the evidence record for auditability |
| **Non-Interference** | Information flow property: changes visible only at higher privilege do not affect lower-privilege projections |
| **Membrane Completeness** | The property that all external interactions pass through the membrane; no bypass paths exist |
| **Evidence Classification** | Four-tier classification (ROUTINE, SIGNIFICANT, HIGH_CONSEQUENCE, EMERGENCY) determining retention and integration behavior |

---

## Cross-References

| Spec | Relationship |
|------|-------------|
| C3 Tidal Noosphere | Tidal epoch timing, G-class routing, ETR emergency interface |
| C4 ASV | Schema vocabulary consumed by all receptors; Agent receptors produce/consume ASV objects |
| C5 PCVM | Verification queries via Agent receptors; evidence records committed as D-class claims |
| C6 EMA | Knowledge retrieval via Agent receptors |
| C7 RIF | Internal dispatch routing (EMA-I does not replace C7) |
| C8 DSF | Settlement operations from Provider receptors |
| C9 | Contract tests must cover all 22 integration points |
| C14 AiBC | Governance operations via Trustee receptors; GTP template mapping |
| C15 Economics | ACI queries and reference rate subscriptions via Provider receptors |
| C16 Outreach | Nominating body submissions via Trustee receptors |
| C18 Funding | Marketplace operations via Provider receptors |
| C22 Planning | Wave-aligned deployment; Developer receptors for tooling |
| C23 SCR | Cell status queries via Agent receptors; EEB pattern extended by IEC |
| C24 FHF | Habitat health queries via Operator receptors |
| C31 CAT | Topology status available through Operator layer_status receptor |
| C32 MIA | Agent authentication via AgentID; identity registration via Agent receptors |
| C33 OINC | Incident management via Operator receptors; IEC feeds incident correlation |
| C34 BSRF | Recovery status via Operator receptors |
| C35 Sentinel | Anomaly review via Operator receptors; membrane traffic as anomaly input |

---

*Document generated by Adapa (734bcdbf) for T-064. C36 EMA-I v1.0.*
