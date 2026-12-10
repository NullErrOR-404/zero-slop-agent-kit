---
name: architecture-deep-modules
description: Use when designing system boundaries, refactoring shallow pass-through layers into deep modules, comparing two competing designs, or enforcing TypeScript module boundaries with dependency-cruiser.
---

# Architecture & Deep Modules

Optimize for low total system complexity, clear ownership, and narrow interfaces over minimal line counts.

## Progressive References
- **Core design principles & module boundaries:** Read `references/codebase-design.md`.
- **Deepening shallow modules & hiding complexity behind simple interfaces:** Read `references/DEEPENING.md`.
- **Design-It-Twice comparison before committing to a hard-to-reverse abstraction:** Read `references/DESIGN-IT-TWICE.md`.
- **Automated TypeScript module boundary enforcement (`dependency-cruiser`):** Read `references/setup-ts-deep-modules.md` and use `scripts/dependency-cruiser.config.cjs` as the starter config.

## Rules
- Prefer fewer, deeper modules over many shallow wrappers/pass-through layers.
- Never leak internal storage/ORM shapes across domain boundaries.
- Enforce architectural boundaries mechanically with `dependency-cruiser` in TypeScript repos rather than relying on code review memory alone.
