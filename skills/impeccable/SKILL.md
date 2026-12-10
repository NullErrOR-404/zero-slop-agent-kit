---
name: impeccable
description: Use when designing, redesigning, critiquing, auditing, polishing, or hardening web UIs, landing pages, design systems (DESIGN.md), WCAG 2.2 a11y, RTL/CJK layouts, or dense ERP/CRM data grids.
license: Apache 2.0
metadata:
  version: 4.13.1
---

# Impeccable Web Craft & Interface Design

Deliver out-of-distribution frontend craft grounded in real domain truth—never generic AI slop or rigid templates.

## Privacy, Telemetry & Command Pinning
- Telemetry is **disabled** (`"telemetry": false` in any Impeccable config; always export `DO_NOT_TRACK=1` in `bash`/`zsh` or `$env:DO_NOT_TRACK='1'` in Windows `pwsh` before invoking `scripts/impeccable` or `scripts/impeccable.cmd`).
- **Zero sub-commands are pinned** into global commands; route everything cleanly through this single `impeccable` skill.

## Core Principles
- **Finish the job:** No hedging, no placeholder fake-sends, no half-wired states.
- **Scale ambition to Surface Mode:** `Persuade` and `Experience` earn bold visual identity; `Operate` and `Read` prize scanability, keyboard speed, density discipline, and restraint.
- **Anti-Fake-Send & Brand Truth (`reference/brand-truth.md`):** Never fabricate a successful submission/save state without a real backend/action round-trip, never invent factual claims/metrics/reviews, and never approximate or redraw a real client logo.
- **Verify visually:** Inspect rendered output at real ship widths (`scripts/impeccable shot <page>` on macOS/Linux, `scripts/impeccable.cmd shot <page>` on Windows, or `/browser`) before declaring UI work done.
- **Freeze live URLs before redesign:** Run `node scripts/snapshot.mjs <url> <out.html>` to capture a frozen local HTML snapshot of an existing client site before unslopping/redesigning.

## Setup & Craft Floor
1. Invoke the Impeccable context helper once per session with telemetry disabled — on macOS/Linux (`bash`/`zsh`): `DO_NOT_TRACK=1 <skill-base-dir>/scripts/impeccable context --target <path>`; on Windows (`pwsh`): `$env:DO_NOT_TRACK='1'; <skill-base-dir>/scripts/impeccable.cmd context --target <path>` (if unavailable, read `PRODUCT.md` and `DESIGN.md` directly without inventing context).
2. Load the matching playbook from the table below (or `reference/new-work.md` + `reference/new-work-world.md` for new surfaces/redesigns).
3. Read `reference/craft-floor.md` immediately before any UI edit—it carries the non-negotiable quality floor and bans.

## Modes
- **Persuade:** Landing pages, marketing, pricing—earn attention and action (`reference/mode-persuade.md`).
- **Operate:** App UI, ERP/CRM, dashboards, admin, settings—precision, scanability, and operator speed (`reference/mode-operate.md`, `reference/operate.md`, `references/erp-data-grid.md`).
- **Read:** Docs, articles, changelogs—comprehension and typographic comfort (`reference/mode-read.md`).
- **Experience:** Portfolios, galleries, showcases—let the artifact lead.

## Playbooks & Specialized References
| Task / Sub-Command | Reference |
|---|---|
| New surface / redesign / comp | `reference/new-work.md`, `reference/new-work-world.md`, `reference/new-work-comp.md` |
| Plan UX (`shape`), product context (`init`), `DESIGN.md` (`document`, `extract`) | `reference/shape.md`, `reference/init.md`, `reference/document.md`, `reference/extract.md` |
| Critique, audit, component review | `reference/critique.md`, `reference/critique-rubric.md`, `reference/audit.md`, `reference/component-review.md` |
| Refine (`polish`, `bolder`, `quieter`, `distill`, `harden`, `onboard`) | `reference/polish.md`, `reference/bolder.md`, `reference/quieter.md`, `reference/distill.md`, `reference/harden.md`, `reference/onboard.md` |
| Enhance (`animate`, `colorize`, `typeset`, `layout`, `delight`, `overdrive`, `clarify`, `adapt`) | `reference/animate.md`, `reference/colorize.md`, `reference/typeset.md`, `reference/layout.md`, `reference/delight.md`, `reference/overdrive.md`, `reference/clarify.md`, `reference/adapt.md` |
| Live iteration (`live`, `generate`, `hooks`, `doctor`, `routing`) | `reference/live.md`, `reference/generate.md`, `reference/hooks.md`, `reference/doctor.md`, `reference/routing.md` |
| **Dense ERP/CRM Data-Grid Ergonomics** | `references/erp-data-grid.md` |
| **Responsive Table Scroll Boundaries** | `reference/responsive-table-scroll-boundaries.md` |
| **WCAG 2.2 Accessibility & AT Honesty** | `reference/accessibility/SKILL.md` |
| **Brand Truth & Anti-Fake-Send** | `reference/brand-truth.md` |
| **RTL & CJK Typography / Mirroring** *(Unslop, CC-BY-4.0)* | `reference/rtl.md`, `reference/cjk.md` |

## Attribution
- `reference/rtl.md`, `reference/cjk.md`, and `scripts/snapshot.mjs` are adapted from Unslop under **CC-BY-4.0** (Creative Commons Attribution 4.0 International).
