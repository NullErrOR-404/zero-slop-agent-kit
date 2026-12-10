---
name: prototype
description: Use when rapidly validating an uncertain algorithm, state machine, business flow, or UI interaction via a throwaway or branch-isolated prototype before committing to production implementation.
---

# Rapid Logic & UI Prototyping

Validate high-uncertainty logic or UI ergonomics quickly before investing in production scaffolding.

## Progressive References
- **Core prototyping workflow & branch/scope discipline:** Read `references/prototype-guide.md`.
- **Logic, state machine, and data-flow spikes:** Read `references/LOGIC.md`.
- **Interactive UI and layout spikes:** Read `references/UI.md`.

## Guardrails
- State explicitly up front what single question the prototype must answer.
- Isolate prototype code cleanly so it never leaks unvalidated hacks into production modules.
- Once validated, either delete the spike or rewrite cleanly behind real boundaries, tests, and tenant/RBAC guards.
