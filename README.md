<div align="center">

# Zero-Slop Agent Kit

**Grounded design, engineering, verification, and memory rules for coding agents.**

<p>
  <img src="assets/icons/antigravity.svg" alt="Google Antigravity" width="20" height="20" align="absmiddle">&nbsp;<strong>Antigravity 2.0</strong>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <img src="assets/icons/claude.svg" alt="Claude" width="20" height="20" align="absmiddle">&nbsp;<strong>Claude Code</strong>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <img src="assets/icons/openai.svg" alt="OpenAI" width="20" height="20" align="absmiddle">&nbsp;<strong>Codex CLI</strong>
</p>

<p>
  <code>21 validated skills</code> &middot; <code>3 agent-mapped brains</code> &middot; <code>~2,566 est. startup tokens</code> &middot; <code>Windows (pwsh) / macOS / Linux</code>
</p>

</div>

---

## Why This Kit Exists: Token Discipline, Output Quality & Context-Rot Defense

Most agent setups fail in three predictable ways: they bloat every prompt with tens of thousands of tokens of prose, they lose debugging state when context compacts, and they ship generic AI-slop UIs without verifying real rendered output.

This kit replaces sprawling prompt walls with one **3.76 KB compressed global brain** (`GEMINI.md` / `CLAUDE.md` / `AGENTS.md`), **21 progressive-disclosure skills** whose references load strictly on demand, **deterministic CLI scripts** for repo mapping and UI auditing, and a **file-backed handoff protocol** that survives `/compact` and fresh chats.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/token-footprint-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/token-footprint-light.png">
  <img src="assets/token-footprint-light.png" alt="Measured token footprint: progressive disclosure keeps always-on startup load at ~2,566 tokens vs. ~19,470 tokens eager-loaded, and ponytail-map.js maps brownfield repos in 146 to 516 tokens." width="100%">
</picture>

### Honest Comparison: Default Setup vs. Zero-Slop Agent Kit

| Dimension | Typical / Unstructured Prompting | Zero-Slop Agent Kit |
| :--- | :--- | :--- |
| **Always-on startup load** | Long system prompts or eager-loading every skill (`~19,470` est. tokens for 21 `SKILL.md` files alone). | **`~2,566` est. tokens** (`3.76 KB` brain + `6.50 KB` YAML headers) — **7.6× smaller** at startup, while keeping `7.83 MB` (`496` files) available on demand. |
| **Brownfield onboarding** | Reads dozens of files blindly, burning tens of thousands of tokens before understanding the architecture. | Runs `ponytail-map.js` (`~146–516` est. tokens on real 61–325 file repos) + manifest/schema/auth/routes, then delivers a **Health & Flaw Report** before writing features. |
| **Compaction & context rot** | Mid-debug `/compact` drops dead ends; next turn repeats failed fixes and drifts from the current git commit. | Enforces `HANDOFF.md` stamped with `repo@sha`, `Current Theory`, `Tried & Failed (Why)`, and 5 canonical tags, recalled progressively via `rg` instead of dumping logs. |
| **Memory hygiene & safety** | Auto-memory dumps accumulate stale noise or accidentally persist `.env` secrets inside tracked folders. | Fail-closed `.gitignore` guard on `.agent/`, automatic `<redacted type="..."/>` secret-shape stripping, and `<private>` exclusion before writing handoffs. |
| **Design, icons & output** | Eyeballed hex codes, invented metrics, neon-glow SVG slop, hand-drawn fake brand logos, untested CSS. | Client assets as truth, APCA OKLCH contrast (`color.py`), `DESIGN.md` sign-off, official vendor/Simple Icons only, `copy-lint.mjs`, and **Two-Tier visual + multi-role QA**. |

### Compaction, Handoff & Context-Rot Defense Loop

```mermaid
flowchart LR
    A["Active Session<br/>(Brain ~940 tok + 21 headers)"] --> B{"Context High or<br/>Task Switch?"}
    B -- "No" --> C["Load Only Needed Skill<br/>& Targeted Reference"]
    C --> A
    B -- "Yes" --> D["Write HANDOFF.md<br/>repo@sha + Current Theory<br/>+ Tried & Failed + Redaction"]
    D --> E["/compact or Fresh Chat<br/>(Zero Context Rot)"]
    E --> F["Index-First rg Lookup<br/>Read Only Targeted Lines"]
    F --> G["Resume Mid-Thought<br/>(Zero Repeated Dead Ends)"]
```

---

## Supported Agents & Global Mapping

All three agents share the exact same 11-rule engineering contract and the exact same 21 canonical skills under [`skills/`](./skills/), mapped cleanly to each agent's global discovery path:

| Agent | Brain File (in Kit) | Installed Brain Path | Installed Skills Path |
| :--- | :--- | :--- | :--- |
| <img src="assets/icons/antigravity.svg" alt="" width="16" height="16" align="absmiddle">&nbsp;**Antigravity 2.0** | [`GEMINI.md`](./GEMINI.md) | `~/.gemini/GEMINI.md` | `~/.gemini/config/skills/` |
| <img src="assets/icons/claude.svg" alt="" width="16" height="16" align="absmiddle">&nbsp;**Claude Code** | [`CLAUDE.md`](./CLAUDE.md) | `~/.claude/CLAUDE.md` | `~/.claude/skills/` |
| <img src="assets/icons/openai.svg" alt="" width="16" height="16" align="absmiddle">&nbsp;**OpenAI Codex CLI** | [`AGENTS.md`](./AGENTS.md) | `~/.codex/AGENTS.md` | `~/.codex/skills/` |

---

## Core Protocols

| Protocol | What It Enforces | Key Scripts & Artifacts |
| :--- | :--- | :--- |
| **Zero-Slop Design & Brand Truth** | Niche-first discovery before stack lock; client assets/copy as ground truth (zero invented stats); APCA OKLCH contrast via `color.py`; `PRODUCT.md` + `DESIGN.md` sign-off pre-code; official vendor/Simple Icons only (zero hand-drawn fake marks or neon SVG banners). | `snapshot.mjs`, `impeccable`, `color.py`, `ui-ux-pro-max/scripts/search.py`, `copy-lint.mjs` |
| **Low-Token Brownfield Mapping** | Maps unfamiliar repos via `ponytail-map.js` + manifest/schema/auth/routes; treats code as truth over stale docs; surfaces a Health & Flaw Report (critical sec/data, debt, UI slop) before features. | `ponytail-map.js`, `quality-gate.mjs`, `validate-findings.cjs` |
| **Two-Tier Verification** | **Tier 1 (auto post-UI & READMEs):** real browser render (`/browser` or `playwright-cli`), `impeccable detect`, motion/interrupt checks, and live GitHub README visual inspection (light + dark).<br>**Tier 2 (on-demand full QA):** multi-role crawl (`-s=admin`/`-s=staff`), reload persistence, zero console/4xx/5xx, failure stress tests, regression tests, QA Proof Matrix. | `playwright-cli`, `impeccable`, `web-frames.mjs`, `frame-diff.mjs` |
| **Safety, Liability & Receipts** | No "done" without fresh command/test output; tenant/org isolation + RLS + server RBAC; idempotent writes/payments; integer/NUMERIC money; reversible migrations; 4-line delivery receipt (`Code \| Docs \| Verified \| Skipped/Risk`). | `quick_validate.py`, `HANDOFF.md`, `docs/decisions/ADR-NNN.md` |

---

## Slash Commands Referenced by the Rules

| Command | When the Agent Recommends It |
| :--- | :--- |
| `/grill-me` | Before coding complex flows — interactive interview to resolve business, schema, or UX ambiguity |
| `/plan` | Turning confirmed requirements into a sequenced, verifiable implementation plan |
| `/egm` | Multi-persona architecture, design, style, and implementation-readiness review |
| `/boost` | High-stakes coding or research requiring deep thinking and rigorous verification |
| `/swarm` / `/teamwork` | Large parallelizable projects benefiting from coordinated multi-agent execution |
| `/goal` | Long-running tasks that should keep iterating until the end goal is fully verified |
| `/browser` | Live visual inspection, UI testing, README visual verification, and browser interaction |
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
| **Design, Motion & E2E** | `impeccable` | Out-of-distribution UI craft, `DESIGN.md`, brand truth, WCAG 2.2 a11y, RTL/CJK, ERP/CRM grids |
| | `motion-and-ui-resilience` | Purposeful UI animations, gesture physics, Sonner toasts, CLS fixes, `color.py` & `frame-diff.mjs` |
| | `landing-and-seo` | Conversion landing copy, `copy-lint.mjs`, technical/on-page/GEO SEO, JSON-LD, BM25 UI/UX search |
| | `playwright-e2e` | Multi-role browser E2E testing, API mocking, visual snapshots, Trace Viewer debugging |
| **Memory & Meta** | `lean-memory` | Cross-CLI `HANDOFF.md`, `Tried & Failed` preservation, progressive `rg` recall, secret redaction |
| | `meta-and-retro` | Engineering retrospectives, authoring/refactoring skills, `quick_validate.py`, blind evals |
| **Document ETL** | `xlsx` | Deterministic spreadsheet parsing, formula recalculation, cleaning, and Excel generation |
| | `docx` | Word document generation, redlining, tracked changes, templates, and XML validation |
| | `pdf` | PDF text/table extraction, form filling, merging/splitting, image rendering, and OCR |

---

## Upstream Provenance: What We Distilled From 23 Audited Repos

Instead of installing 23 overlapping skill repositories (which would inject duplicate rules and burn context), we audited every repo, cherry-picked its highest-signal patterns and deterministic scripts, and consolidated them into 21 non-overlapping skills:

| Upstream Repository | What We Took Into This Kit | Target Skill / Rule |
| :--- | :--- | :--- |
| [`mattpocock/skills`](https://github.com/mattpocock/skills) | Relentless `/grill-me` scoping interview, domain glossary modeling, `DEEPENING.md`, `DESIGN-IT-TWICE.md`, seam-based TDD. | `grilling-and-domain`, `architecture-deep-modules`, `tdd-and-verify` |
| [`obra/superpowers`](https://github.com/obra/superpowers) | Root-cause tracing, condition-based waiting, defense-in-depth, 3-Fix Breaker, `verification-before-completion.md`, compaction-safe plan ledgers. | `debugging`, `tdd-and-verify`, `code-review`, `writing-plans` |
| [`affaan-m/ECC`](https://github.com/affaan-m/ECC) | API design, reversible database migrations, FastAPI/Prisma patterns, optimistic mutations, typed contracts, fail-closed `.gitignore` guard. | `backend-db-api`, `frontend-data-and-perf`, `lean-memory` |
| [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) | Surgical diffs, dropping own orphans, pushing back when a simpler path exists, avoiding speculative abstractions. | Global brain Rule 2 (`GEMINI.md` / `CLAUDE.md` / `AGENTS.md`) |
| [`anthropics/skills`](https://github.com/anthropics/skills) | Complete `xlsx`, `docx`, and `pdf` ETL + XML validation scripts, `mcp-builder` server references, and `quick_validate.py` frontmatter validator. | `xlsx`, `docx`, `pdf`, `production-ops`, `meta-and-retro` |
| [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) | `ponytail-map.js` (~150–520 token brownfield mapper), audit & debt playbooks, and pre-merge Ponytail review gates. | `repo-audit-and-debt`, `code-review` |
| [`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Offline BM25 UI/UX design-system CSV search engine across 8 core + 4 web-stack CSVs (resolving ERP/CRM markers to dense app shells). | `landing-and-seo` |
| [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) | Compressed-token rule encoding that packs all 11 global operating rules into `3.76 KB` (~940 est. tokens) with zero prose bloat. | Global brain (`GEMINI.md` / `CLAUDE.md` / `AGENTS.md`) |
| [`Leonxlnx/taste-skill`](https://github.com/Leonxlnx/taste-skill) | High-craft CSS invariants (`overflow-x: clip`, `minmax(0,1fr)`, optical icon alignment, `:focus-visible >= 3:1`, zero template slop). | Global brain Rule 8, `impeccable` |
| [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) | Core Web Vitals & performance-optimization references, production observability/launch checklists, and two-axis code review rubric. | `frontend-data-and-perf`, `production-ops`, `code-review` |
| [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable) | Surface Modes (`Persuade`/`Operate`/`Read`/`Experience`), `DESIGN.md` workflows, `craft-floor.md`, and the `impeccable` CLI + `detect` checks. | `impeccable` |
| [`Egonex-AI/Understand-Anything`](https://github.com/Egonex-AI/Understand-Anything) | Codebase mental-model mapping and architecture discovery heuristics for brownfield onboarding. | `grilling-and-domain`, `repo-audit-and-debt` |
| [`ComposioHQ/awesome-claude-skills`](https://github.com/ComposioHQ/awesome-claude-skills) & [`sickn33/agentic-awesome-skills`](https://github.com/sickn33/agentic-awesome-skills) | Cross-CLI `memory-handoff` protocol (`WyattAu/memory-handoff-skill`, Apache-2.0), memory discipline, Supabase/Postgres & Stripe billing/idempotency patterns. | `lean-memory`, `backend-db-api` |
| [`usestrix/strix`](https://github.com/usestrix/strix) | Offensive framework-specific vulnerability hunting checklists (`references/strix/*`). | `security-audit` |
| [`cloudflare/security-audit-skill`](https://github.com/cloudflare/security-audit-skill) | 6-phase codebase pen-test methodology, write isolation, `report-schema.json`, `validate-findings.cjs`, and `validate-coverage-ledger.cjs`. | `security-audit` |
| [`nutlope/hallmark`](https://github.com/nutlope/hallmark) | `brand-truth.md` (mechanical brand extraction, "memory hex = fail", never redraw logos), `builder-check.md`, `floor-guard.md`, `quality-gate.mjs`. | `impeccable`, `grilling-and-domain`, `repo-audit-and-debt` |
| [`emilkowalski/skills`](https://github.com/emilkowalski/skills) | 8 motion & resilience playbooks (`animate`, `animation-performance`, `choreograph`, `gestures`, `interrupt-ui`, `break-ui`, `fix-layout-shift`, `ask-sonner` + `shifts.cjs`). | `motion-and-ui-resilience` |
| [`microsoft/playwright`](https://github.com/microsoft/playwright) | `playwright-cli` multi-session (`-s=admin`/`-s=staff`) browser automation and `playwright-trace` debugging workflows. | `playwright-e2e` |
| [`LemonFace0309/charles-skills`](https://github.com/LemonFace0309/charles-skills) | `color.py` APCA OKLCH contrast analyzer, `web-frames.mjs`, `frame-diff.mjs`, `edges.mjs`, `copy-lint.mjs` AI-tell linter, and 10-Job landing anatomy. | `motion-and-ui-resilience`, `landing-and-seo` |
| [`heydamir/unslop`](https://github.com/heydamir/unslop) | `snapshot.mjs` live URL freezer plus `rtl.md` and `cjk.md` mirroring/typography playbooks (CC-BY-4.0). | `impeccable` |
| [`AgriciDaniel/claude-seo`](https://github.com/AgriciDaniel/claude-seo) | Technical, on-page, schema, and GEO SEO playbooks plus pure-HTTP Python audit and JSON-LD generation scripts. | `landing-and-seo` |
| [`thedotmack/claude-mem`](https://github.com/thedotmack/claude-mem) | `HANDOFF.md` 4 required sections (`Current Theory`, `Tried & Failed (Why)`, `Files in Play`, 5 canonical tags), index-first `rg` recall, and `<private>` / secret-shape redaction. | `lean-memory` |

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
zero-slop-agent-kit/
├── GEMINI.md                     # Global brain for Antigravity 2.0 (~/.gemini/GEMINI.md)
├── CLAUDE.md                     # Global brain for Claude Code (~/.claude/CLAUDE.md)
├── AGENTS.md                     # Global brain for OpenAI Codex CLI (~/.codex/AGENTS.md)
├── README.md                     # Overview, measured metrics, provenance & quickstart
├── PREREQUISITES.md              # Cross-platform CLI install reference
├── BOOTSTRAP_PROMPT.md           # Standalone copy-paste bootstrap prompt
├── assets/
│   ├── icons/                    # Official vendor SVGs (Google Antigravity, Claude, OpenAI)
│   ├── token-footprint-light.png # Measured token chart (GitHub light theme)
│   └── token-footprint-dark.png  # Measured token chart (GitHub dark theme)
└── skills/                       # 21 canonical, validated Antigravity/Claude/Codex skills
```

## Licenses & Attributions

- All upstream open-source licenses (`Apache-2.0`, `CC-BY-4.0`, and per-skill `LICENSE` / `LICENSE.txt` files) and author attributions inside [`skills/`](./skills/) are preserved intact.
- Official product icons in [`assets/icons/`](./assets/icons/) are unmodified marks fetched directly from `antigravity.google`, Simple Icons (`claude`), and `openai.com`; all trademarks belong to their respective owners.
