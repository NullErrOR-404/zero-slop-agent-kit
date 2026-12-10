---
name: grilling-and-domain
description: Use when scoping a new feature, client business flow, domain glossary, ADR, or verifying spec feasibility before coding. Interviews relentlessly to resolve ambiguity, models domain boundaries, and runs builder-check feasibility audits.
---

# Grilling & Domain Modeling

Use this skill before writing code on any non-trivial feature, client workflow, or architectural decision.

## Workflow
1. **Relentless Scope Grilling** — Read `references/grilling.md`. Walk down every branch of the user's decision tree one question at a time until shared understanding is reached. Inspect the repo first so you never ask questions the codebase already answers.
2. **Domain Modeling (`GLOSSARY-MAP.md` & ADRs)** — Read `references/domain-modeling.md`. Establish ubiquitous language (`references/GLOSSARY-FORMAT.md`), bounded contexts, invariants, state transitions, and hard-to-reverse decisions (`references/ADR-FORMAT.md`).
3. **Builder-Check Feasibility Gate** — Read `references/builder-check.md`. Stress-test the finalized spec against real repo constraints, missing edge cases, multi-tenant permissions, and hidden dependencies before planning or implementation.

## Deliverables
- Updated `docs/PRD.md` + `GLOSSARY-MAP.md` (when business scope or terminology changes).
- `docs/decisions/ADR-NNN.md` for hard-to-reverse architecture decisions.
- Explicit go/no-go builder-check summary flagging blockers before coding starts.
