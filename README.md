<p align="center">
  <img src="assets/banner.svg" alt="Zero-Slop Agent Kit — Grounded Design & Engineering Rules for Antigravity 2.0, Claude Code, and Codex CLI" width="100%">
</p>

<p align="center">
  <img src="assets/badge-antigravity.svg" alt="Antigravity 2.0">&nbsp;&nbsp;
  <img src="assets/badge-claudecode.svg" alt="Claude Code">&nbsp;&nbsp;
  <img src="assets/badge-codex.svg" alt="Codex CLI">
</p>

<p align="center">
  <strong>One canonical library of 21 validated skills + 3 agent-mapped global brains (<code>GEMINI.md</code>, <code>CLAUDE.md</code>, <code>AGENTS.md</code>).</strong><br>
  Works natively across Windows (<code>pwsh</code>), macOS, and Linux (<code>bash</code>/<code>zsh</code>).
</p>

---

## Supported Agents & Global Mapping

All three agents share the exact same 11-rule engineering/design contract and the exact same 21 canonical skills under [`skills/`](./skills/), mapped cleanly to each harness's global discovery path:

| Agent | Brain File (in Kit) | Installed Brain Path | Installed Skills Path |
| :--- | :--- | :--- | :--- |
| **Antigravity 2.0** | [`GEMINI.md`](./GEMINI.md) | `~/.gemini/GEMINI.md` | `~/.gemini/config/skills/` |
| **Claude Code** | [`CLAUDE.md`](./CLAUDE.md) | `~/.claude/CLAUDE.md` | `~/.claude/skills/` |
| **OpenAI Codex CLI** | [`AGENTS.md`](./AGENTS.md) | `~/.codex/AGENTS.md` | `~/.codex/skills/` |

---

## Core Protocols

| Protocol | What It Enforces | Key Scripts & Artifacts |
| :--- | :--- | :--- |
| **Zero-Slop Design & Brand Truth** | Niche-first discovery before stack lock; client assets/copy as ground truth (zero invented stats); APCA OKLCH color contrast instead of eyeballing hex; `PRODUCT.md` + `DESIGN.md` sign-off before coding; strict CSS/a11y floor. | `snapshot.mjs`, `impeccable`, `color.py`, `ui-ux-pro-max/scripts/search.py`, `copy-lint.mjs` |
| **Low-Token Brownfield Mapping** | Maps unfamiliar repos in ~500 tokens (`ponytail-map.js` + manifest/schema/auth/routes instead of bulk reading); code is truth over stale docs; surfaces a Health & Flaw Report (critical sec/data, debt, UI slop) before features. | `ponytail-map.js`, `quality-gate.mjs`, `validate-findings.cjs` |
| **Two-Tier Verification** | **Tier 1 (auto post-UI):** real browser render (`/browser` or `playwright-cli`), `impeccable detect`, motion/interrupt checks.<br>**Tier 2 (on-demand full QA):** multi-role crawl (`-s=admin`/`-s=staff`), reload persistence, zero console/4xx/5xx, failure stress tests, regression tests, QA Proof Matrix. | `playwright-cli`, `impeccable`, `web-frames.mjs`, `frame-diff.mjs` |
| **Safety, Liability & Receipts** | No "done" without fresh command/test output; tenant/org isolation + RLS + server RBAC; idempotent writes/payments; integer/NUMERIC money; reversible migrations; 4-line delivery receipt (`Code \| Docs \| Verified \| Skipped/Risk`). | `quick_validate.py`, `HANDOFF.md`, `docs/decisions/ADR-NNN.md` |

---

## Slash Commands Referenced by the Rules

| Command | When the Agent Recommends It |
| :--- | :--- |
| `/grill-me` | Before coding complex flows — interactive interview to resolve business/schema/UX ambiguity |
| `/plan` | Turning confirmed requirements into a sequenced, verifiable implementation plan |
| `/egm` | Multi-persona architecture, design, style, and readiness review |
| `/boost` | High-stakes coding or research requiring deep thinking and rigorous verification |
| `/swarm` / `/teamwork` | Large parallelizable projects benefiting from coordinated multi-agent execution |
| `/goal` | Long-running tasks that should keep iterating until the end goal is fully verified |
| `/browser` | Live visual inspection, UI testing, and browser interaction |
| `/compact` | Freeing context mid-task (never mid-debug without writing `Tried & Failed` to `HANDOFF.md` first) |
| `/learn` | Persisting a confirmed fix or reusable taste into global or workspace rules |

---

## All 21 Included Skills

| Category | Skill | What It Covers |
| :--- | :--- | :--- |
| **Discovery & Planning** | `grilling-and-domain` | Feature scoping, client business flows, domain glossaries, ADRs, builder-check feasibility |
| | `writing-plans` | Sequenced implementation plans with explicit files, tests, and compaction-safe ledgers |
| | `architecture-deep-modules` | System boundaries, deep modules over pass-through layers, `dependency-cruiser` enforcement |
| | `prototype` | Rapid throwaway or branch-isolated validation of uncertain algorithms, state machines, or UI |
| **Engineering & Quality** | `tdd-and-verify` | Red-green-refactor TDD, high-signal seam tests, fresh verification before claiming done |
| | `debugging` | Root-cause tracing, condition-based waiting, defense-in-depth fixes, 3-Fix Breaker |
| | `code-review` | Pre-merge diff audits across architecture & correctness axes, Ponytail review gates |
| | `repo-audit-and-debt` | Low-token codebase mapping (`ponytail-map.js`), technical debt catalogs, quality floors |
| | `security-audit` | OWASP/ERP/SaaS vulnerability audits, tenant/RBAC isolation, schema-validated findings |
| | `backend-db-api` | Postgres/Supabase schemas, RLS policies, Prisma, reversible migrations, Stripe & idempotency |
| | `frontend-data-and-perf` | React/Next.js components, shadcn v4, optimistic mutations, typed contracts, Core Web Vitals |
| | `production-ops` | Structured logs/metrics/traces, launch & rollback checklists, MCP server engineering |
| **Design, Motion & E2E** | `impeccable` | Out-of-distribution UI craft, `DESIGN.md`, WCAG 2.2 a11y, RTL/CJK, dense ERP/CRM data grids |
| | `motion-and-ui-resilience` | Purposeful UI animations, gesture physics, Sonner toasts, CLS fixes, `color.py` & `frame-diff.mjs` |
| | `landing-and-seo` | Conversion landing copy, `copy-lint.mjs`, technical/on-page/GEO SEO, JSON-LD, BM25 UI/UX search |
| | `playwright-e2e` | Multi-role browser E2E testing, API mocking, visual snapshots, Trace Viewer debugging |
| **Memory & Meta** | `lean-memory` | Cross-CLI `HANDOFF.md`, `Tried & Failed` preservation, progressive `rg` recall, secret redaction |
| | `meta-and-retro` | Engineering retrospectives, authoring/refactoring skills, `quick_validate.py`, blind evals |
| **Document ETL** | `xlsx` | Deterministic spreadsheet parsing, formula recalculation, cleaning, and Excel generation |
| | `docx` | Word document generation, redlining, tracked changes, templates, and XML validation |
| | `pdf` | PDF text/table extraction, form filling, merging/splitting, image rendering, and OCR |

---

## Quickstart: Copy-Paste One Prompt

> [!IMPORTANT]
> **Windows UAC / Elevated Terminal & Agent Autonomy Notice**
> - **Enable full autonomy** before pasting so installs and verification run cleanly without stalling:
>   - **Antigravity 2.0**: Turn on **Turbo Mode** (auto-approve terminal commands)
>   - **Claude Code**: Start with `claude --dangerously-skip-permissions`
>   - **OpenAI Codex CLI**: Start with `codex --dangerously-bypass-approvals-and-sandbox`
> - **Windows users**: Run your terminal/agent **as Administrator** (or temporarily lower UAC) so `winget` installs (`uv`, `node`, `ffmpeg`) do not hang on an unseen UAC prompt.
> - Prefer manual CLI setup first? See [`PREREQUISITES.md`](./PREREQUISITES.md).

Clone or unzip this folder, open it in **Antigravity 2.0**, **Claude Code**, or **Codex CLI**, and paste this single prompt (also saved in [`BOOTSTRAP_PROMPT.md`](./BOOTSTRAP_PROMPT.md)):

```text
Install, configure, and verify the Zero-Slop Agent Kit from this workspace across my installed coding agents (Antigravity 2.0, Claude Code, and/or OpenAI Codex CLI). Detect my OS and shell (Windows `pwsh`, macOS, or Linux `bash`/`zsh`) and run every step below in order:

1. **Pre-Flight Check**:
   - Confirm whether this session can execute shell commands autonomously without stalling (remind me to enable Antigravity Turbo Mode, `claude --dangerously-skip-permissions`, or `codex --dangerously-bypass-approvals-and-sandbox` if commands require manual approval).
   - On Windows, check whether the shell is elevated (Administrator); if any `winget` install is needed and the shell is not elevated, warn me that Windows UAC may prompt or ask me to re-run from an elevated terminal / temporarily lower UAC.

2. **Auto-Detect & Install Missing Dependencies**:
   - Check `PATH` for: `uv`, `node`, `npm`, `playwright-cli`, and `ffmpeg`.
   - Automatically install any missing tool using the native package manager for my OS (matching `./PREREQUISITES.md`):
     - **Windows (`pwsh`)**: `winget install --id astral-sh.uv -e --accept-source-agreements --accept-package-agreements`, `winget install --id OpenJS.NodeJS.LTS -e --accept-source-agreements --accept-package-agreements`, `winget install --id Gyan.FFmpeg -e --accept-source-agreements --accept-package-agreements`, then refresh `PATH` from Machine + User environment variables and run `npm install -g @playwright/cli`.
     - **macOS (`zsh`/`bash`)**: `brew install uv node ffmpeg`, then `npm install -g @playwright/cli`.
     - **Linux (`bash`/`zsh`)**: install `uv` via `curl -LsSf https://astral.sh/uv/install.sh | sh`, install `nodejs`, `npm`, and `ffmpeg` via `apt-get` (Debian/Ubuntu) or `dnf` (Fedora/RHEL), refresh `PATH`, then `npm install -g @playwright/cli`.
   - Print the verified version of all 5 tools (`uv`, `node`, `npm`, `playwright-cli`, `ffmpeg`).

3. **Auto-Detect Installed Agents, Back Up & Install Kit**:
   - Detect every supported agent present on this machine:
     - **Antigravity 2.0** if `~/.gemini` exists (or if I am running inside Antigravity) → install `./GEMINI.md` to `~/.gemini/GEMINI.md` and all 21 folders from `./skills/` to `~/.gemini/config/skills/`.
     - **Claude Code** if `~/.claude` exists or `claude` is on `PATH` (or if I am running inside Claude Code) → install `./CLAUDE.md` to `~/.claude/CLAUDE.md` and all 21 folders from `./skills/` to `~/.claude/skills/`.
     - **OpenAI Codex CLI** if `~/.codex` exists or `codex` is on `PATH` (or if I am running inside Codex CLI) → install `./AGENTS.md` to `~/.codex/AGENTS.md` and all 21 folders from `./skills/` to `~/.codex/skills/`.
   - Before overwriting any detected agent target, back up its existing brain file (`GEMINI.md` / `CLAUDE.md` / `AGENTS.md`) and existing `skills/` directory into a timestamped folder (e.g., `<agent-home>/backup-YYYYMMDD-HHMMSS/`).
   - Copy all 21 skill folders cleanly (excluding `__pycache__`, `*.pyc`, and `.env*`).

4. **Self-Verify (21/21 Skills + All 8 Utility Scripts)**:
   - Set `PYTHONDONTWRITEBYTECODE=1` and `DO_NOT_TRACK=1` (`$env:PYTHONDONTWRITEBYTECODE='1'; $env:DO_NOT_TRACK='1'` on Windows `pwsh`).
   - For EVERY installed agent target, run `uv run <skills-dir>/meta-and-retro/scripts/quick_validate.py <skill-dir>` across all 21 installed skills and confirm `21 passed, 0 failed (exit 0)`.
   - Smoke-test all 8 utility scripts against the primary installed `<skills-dir>` and confirm `PASS (exit 0)` for every check:
     1. `node <skills-dir>/landing-and-seo/scripts/copy-lint.mjs --help`
     2. `uv run --with numpy --with pillow python -B <skills-dir>/motion-and-ui-resilience/scripts/color.py --help`
     3. `uv run python -B <skills-dir>/landing-and-seo/ui-ux-pro-max/scripts/search.py --help`
     4. `node <skills-dir>/repo-audit-and-debt/scripts/ponytail-map.js <skills-dir>/writing-plans`
     5. macOS/Linux: `DO_NOT_TRACK=1 <skills-dir>/impeccable/scripts/impeccable --version` | Windows (`pwsh`): `$env:DO_NOT_TRACK='1'; & "<skills-dir>/impeccable/scripts/impeccable.cmd" --version`
     6. `node -c <skills-dir>/motion-and-ui-resilience/scripts/web-frames.mjs`
     7. `node -c <skills-dir>/motion-and-ui-resilience/scripts/frame-diff.mjs`
     8. `node -c <skills-dir>/impeccable/scripts/snapshot.mjs`
   - Print a compact PASS/FAIL summary table (dependencies, backup paths, detected/installed agents, 21/21 validation, 8/8 smoke tests), then tell me clearly to **restart my agent(s)** so the new global brain rules and skills activate.
```

---

## Repository Layout

```text
antigravity-starter-kit/
├── GEMINI.md              # Global brain for Antigravity 2.0 (~/.gemini/GEMINI.md)
├── CLAUDE.md              # Global brain for Claude Code (~/.claude/CLAUDE.md)
├── AGENTS.md              # Global brain for OpenAI Codex CLI (~/.codex/AGENTS.md)
├── README.md              # Overview, protocols, skill index & one-prompt quickstart
├── PREREQUISITES.md       # Cross-platform CLI install reference
├── BOOTSTRAP_PROMPT.md    # Standalone copy-paste bootstrap prompt
├── assets/                # Custom high-contrast SVG banner & agent badges
└── skills/                # 21 canonical, validated Antigravity/Claude/Codex skills
```

## Licenses & Attributions

All upstream open-source licenses (`Apache-2.0`, `CC-BY-4.0`, and per-skill `LICENSE` / `LICENSE.txt` files) and author attributions inside [`skills/`](./skills/) are preserved intact.
