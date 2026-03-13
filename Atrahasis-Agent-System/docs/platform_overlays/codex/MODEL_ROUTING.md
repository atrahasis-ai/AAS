# Codex Model Routing Policy
**Platform:** OpenAI Codex
**Applies to:** AAS Master Prompt §2.6 model routing
**Effective:** 2026-03-11

---

## Model Assignments

Codex-specific model routing as established by ADR-030:

### Primary (invention-quality work)
**Model:** `gpt-5.4-pro`
**Roles:** Director, Visionary, Systems Thinker, Critic, Science Advisor, Adversarial Analyst, Pre-Mortem Analyst, Synthesis Engineer, Assessment Council

### Operational (routine work)
**Model:** `gpt-5.4`
**Roles:** All roles not explicitly assigned to another model

### Code-Only
**Model:** `gpt-5.2-codex`
**Roles:** Code-heavy execution, tooling, validators, C22 implementation work
**Restriction:** Must not be primary for IDEATION, FEASIBILITY, ASSESSMENT, or final invention judgment

## Override Rule
User direction overrides default routing. Absent explicit instruction, the above policy is binding.

---

*This file mirrors the policy from ADR-030 for Codex's platform overlay. Codex should maintain this file with any updates to its model routing.*
