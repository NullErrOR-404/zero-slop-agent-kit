# Antigravity 2.0 Starter Kit

A portable, cross-platform global ruleset (`GEMINI.md`) and 21 modular skills for Google Antigravity 2.0 across Windows (`pwsh`), macOS, and Linux (`bash`/`zsh`).

## What This Kit Gives You

- **Zero-Slop Design & Brand Truth**: Niche-first discovery before stack lock, real client assets as source of truth (`PRODUCT.md` + `DESIGN.md` sign-off), APCA OKLCH color contrast via `color.py`, Impeccable craft floor & anti-fake-send rules, BM25 UI/UX design-system search, and automated landing-copy linting (`copy-lint.mjs`).
- **Low-Token Brownfield Onboarding**: Maps unfamiliar repositories in ~500 tokens (`ponytail-map.js` + manifest/schema/auth/routes instead of bulk reading), treats code as truth over stale docs, and surfaces a Health & Flaw Report (security/data, debt, UI slop) before new features.
- **Two-Tier Verification**:
  - *Tier 1 (Automatic post-UI)*: Real browser render (`/browser` or `playwright-cli`), `impeccable detect`, and motion/interrupt verification (`web-frames.mjs` / `frame-diff.mjs`).
  - *Tier 2 (On-Demand full QA)*: Multi-role crawling (`-s=admin`, `-s=staff`), reload persistence, zero console/4xx/5xx checks, failure-state stress tests, root-cause fixes, regression tests, and a QA Proof Matrix.
- **Slash Commands & 21 Skills**: Rules guide the agent to recommend `/grill-me`, `/plan`, `/egm`, `/boost`, `/swarm`, `/teamwork`, `/goal`, `/browser`, `/compact`, and `/learn` at the right moments, backed by 21 progressive-disclosure skills:
  - *Planning & Architecture*: `grilling-and-domain`, `writing-plans`, `architecture-deep-modules`, `prototype`
  - *Engineering & Quality*: `tdd-and-verify`, `debugging`, `code-review`, `repo-audit-and-debt`, `security-audit`, `backend-db-api`, `frontend-data-and-perf`, `production-ops`
  - *Design, Motion, SEO & E2E*: `impeccable`, `motion-and-ui-resilience`, `landing-and-seo`, `playwright-e2e`
  - *Session Memory & Meta*: `lean-memory`, `meta-and-retro`
  - *Document ETL & Generation*: `xlsx`, `docx`, `pdf`

## 3-Step Quickstart

1. **Install Prerequisites**: Install `uv`, `node`, `playwright-cli`, and `ffmpeg` using the copy-paste commands for your OS in [`PREREQUISITES.md`](./PREREQUISITES.md).
2. **Bootstrap with Your Agent**: Open this folder in Antigravity, start a new chat, and paste the prompt from [`BOOTSTRAP_PROMPT.md`](./BOOTSTRAP_PROMPT.md). Your agent will back up any existing config, install `GEMINI.md` into `~/.gemini/GEMINI.md` and all 21 skills into `~/.gemini/config/skills/`, verify prerequisites, and run validation + smoke tests.
3. **Restart Antigravity**: Restart Antigravity once the bootstrap report prints `PASS (exit 0)` so the new global rules and skills take effect.

## Repository Layout

```text
antigravity-starter-kit/
├── GEMINI.md              # Compact global Antigravity ruleset
├── README.md              # Overview & 3-step quickstart
├── PREREQUISITES.md       # Cross-platform CLI install commands
├── BOOTSTRAP_PROMPT.md    # Self-contained agent installation prompt
└── skills/                # 21 self-contained Antigravity skills
```

## Licenses & Attributions

All upstream open-source licenses (`Apache-2.0`, `CC-BY-4.0`, and per-skill `LICENSE` / `LICENSE.txt` files) and author attributions inside `skills/` are preserved intact.
