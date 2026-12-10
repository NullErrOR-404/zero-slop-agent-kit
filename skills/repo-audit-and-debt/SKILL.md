---
name: repo-audit-and-debt
description: Use when auditing repository health, mapping codebase structure, cataloging technical debt, enforcing constraint-driven quality floors, or running automated quality gates.
---

# Repo Audit, Technical Debt & Quality Floors

Map the codebase objectively, quantify debt hotspots, and lock in non-regressing quality floors.

## Progressive References
- **Repository health & hotspot audit:** Read `references/ponytail-audit.md`.
- **Technical debt triage & payoff sequencing:** Read `references/ponytail-debt.md`.
- **Constraint-driven development & quality floor discipline:** Read `references/constraint-driven-development.md` and `references/floor-guard.md`.

## Scripts
- `scripts/ponytail-map.js` — Generate a lightweight structural map of the repository.
- `scripts/quality-gate.mjs` — Enforce non-regressing quality floors (`node scripts/quality-gate.mjs`).

## Rules
- Measure before prescribing refactors; back every debt finding with concrete file paths and churn/coupling evidence.
- Ratchet floors upward over time—never weaken a floor to silence a failing check.
