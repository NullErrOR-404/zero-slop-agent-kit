---
name: frontend-data-and-perf
description: Use when building React/Next.js components, shadcn v4 UIs, optimistic mutations, typed frontend-backend data contracts, or auditing Core Web Vitals and client rendering performance.
---

# Frontend Data Architecture, shadcn v4 & Performance

Ship fast, type-safe, resilient React interfaces without render waterfalls or cache drift.

## Progressive References
- **React architecture & rendering best practices:** `references/react-best-practices/SKILL.md`
- **shadcn/ui v4 & Tailwind v4 integration:** `references/shadcn/SKILL.md`
- **Optimistic mutations, rollback & concurrency states:** `references/frontend-optimistic-mutations.md`
- **Frontend/backend schema & data contracts:** `references/frontend-data-contracts.md`
- **Web performance auditing (LCP, INP, CLS, bundles):** `references/web-performance-auditor.md`
- **Systematic performance optimization workflow:** `references/performance-optimization/SKILL.md`

## Non-Negotiable Guardrails
- Never declare `--spacing-*` inside Tailwind v4 `@theme`, and never collide with shadcn's `--color-accent` or `--color-muted`.
- Keep server/client state boundaries explicit: optimistic updates must have deterministic rollback and handle 409 version conflicts cleanly.
- Measure before optimizing: verify Core Web Vitals and bundle impact with real profiling output.
