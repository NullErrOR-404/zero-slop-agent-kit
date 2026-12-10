# Antigravity 2.0 Setup & Verification Report

**Timestamp:** `2026-12-09 19:27–19:38 (+05:30)`  
**Environment:** Native Windows (`pwsh`), no Docker Desktop  
**Read-Only Source:** `<audit-workspace>/` (verified untouched — 0 modifications, 24 top-level entries intact)  
**Target Global Brain:** `~/.gemini/GEMINI.md`  
**Target Skills Root:** `~/.gemini/config/skills/`  
**Phase 0 Backup Folder:** `~/.gemini/backup-20261209-1927/` (neither `GEMINI.md` nor `config\skills\` existed prior to setup)

---

## 1. Executive Summary (Pass/Fail Matrix)

| Verification Gate | Result | Measured Proof |
|---|---|---|
| Phase 0: Safe Timestamped Backup | **PASS** | Created `~/.gemini/backup-20261209-1927/` |
| Phase 1: Lean Global Brain (`GEMINI.md`) | **PASS** | `2,396 chars` / `248 words` / **`599.0` est. tokens** (`chars / 4`, strictly ≤ 600) |
| Phase 2: 18 Consolidated Skills Assembled | **PASS** | Exactly **18** skill folders, **18 / 18** valid YAML frontmatter (`name` matches dir, all `description` < 350 chars) |
| Phase 2: `quick_validate.py` Schema Gate | **PASS** | **18 / 18** skills passed (`exit=0`, `Skill is valid!`) |
| Phase 2: New `impeccable/references/erp-data-grid.md` | **PASS** | Authored (≈75 lines / 5 sections: edit matrix, chip filters + URL sync, bulk bars, keyboard/tabular/sticky/Fitts, 409 concurrency) |
| Phase 3.1: Win32 `validate-findings.cjs` | **PASS** | `PASS: 0 findings valid` (`exit=0`, zero `O_NOFOLLOW` crashes) |
| Phase 3.1: Win32 `validate-coverage-ledger.cjs` | **PASS** | `PASS: 0 coverage units valid` (`exit=0`, zero `O_NOFOLLOW` crashes) |
| Phase 3.1: First-Party Trusted Repo Clause | **PASS** | Added to `security-audit/SKILL.md` + 3 Strix discovery bullets in `HUNTING.md` |
| Phase 3.2: Win32 `color.py` (`CHROME_PATH` + Win Chrome + PEP 723) | **PASS** | `uv run color.py --help` (`exit=0`); `ocr.swift` excluded (`exists=False`) |
| Phase 3.3: `copy-lint.mjs --help` | **PASS** | `node copy-lint.mjs --help` (`exit=0`, clean usage output) |
| Phase 3.3: `ui-ux-pro-max` `search.py` CRM App-Shell Check | **PASS** | `exit=0`; resolved **`App Shell (Sidebar + Filterable Data Table + Detail Panel)`** (NOT marketing Hero) |
| Phase 3.3: `page_checks.py --help` (`uv run --with ...`) | **PASS** | `exit=0`; Skool footers stripped, `CLAUDE_PLUGIN_ROOT` replaced, `$env:CLAUDE_SEO_LOCAL_TARGETS` documented |
| Phase 3.4: `lean-memory` & `playwright-e2e` Windows Notes | **PASS** | `~/.agent/handoffs` patched; `pwsh` notes (`PLAYWRIGHT_HTML_OPEN='never'`, `--%`) added |
| Phase 3.5: `impeccable` Telemetry Disabled & Zero Pinned Subcommands | **PASS** | `"telemetry": false` + `DO_NOT_TRACK=1` documented in `SKILL.md`; 0 pinned sub-commands; dropped `optimize.md`, `foundations.md`, `ios.md`, `android.md`, `*.native.md` |

---

## 2. Token Budget Audit

### Global Brain (`~/.gemini/GEMINI.md`)
- **Characters:** `2,396`
- **Words:** `248`
- **Estimated Tokens (`chars / 4`):** **`599.0` tokens** (Target: `~450–600 tokens max` — **PASS**)

### Installed Skills Metadata (`<skills>` Index Weight)
- **Skill Folder Count:** `18` (Target: exactly `18` — **PASS**)
- **Total `<skills>` Metadata Characters (`- <name> (<path>): <description>`):** `5,028 chars`
- **Estimated `<skills>` Metadata Tokens (`chars / 4`):** **`1,257.0` tokens**
- **Combined Always-On Budget (`GEMINI.md` + `<skills>` metadata):** **`1,856.0` est. tokens**

| # | Skill Folder | Frontmatter `name` | `description` Chars (<350) | `quick_validate.py` | Files |
|---|---|---|---|---|---|
| 1 | `architecture-deep-modules` | `architecture-deep-modules` | 196 | PASS (`exit=0`) | 6 |
| 2 | `backend-db-api` | `backend-db-api` | 185 | PASS (`exit=0`) | 50 |
| 3 | `code-review` | `code-review` | 183 | PASS (`exit=0`) | 4 |
| 4 | `debugging` | `debugging` | 183 | PASS (`exit=0`) | 7 |
| 5 | `frontend-data-and-perf` | `frontend-data-and-perf` | 181 | PASS (`exit=0`) | 70 |
| 6 | `grilling-and-domain` | `grilling-and-domain` | 235 | PASS (`exit=0`) | 6 |
| 7 | `impeccable` | `impeccable` | 191 | PASS (`exit=0`) | 63 |
| 8 | `landing-and-seo` | `landing-and-seo` | 185 | PASS (`exit=0`) | 44 |
| 9 | `lean-memory` | `lean-memory` | 203 | PASS (`exit=0`) | 5 |
| 10 | `meta-and-retro` | `meta-and-retro` | 174 | PASS (`exit=0`) | 10 |
| 11 | `motion-and-ui-resilience` | `motion-and-ui-resilience` | 212 | PASS (`exit=0`) | 23 |
| 12 | `playwright-e2e` | `playwright-e2e` | 180 | PASS (`exit=0`) | 13 |
| 13 | `production-ops` | `production-ops` | 179 | PASS (`exit=0`) | 18 |
| 14 | `prototype` | `prototype` | 192 | PASS (`exit=0`) | 4 |
| 15 | `repo-audit-and-debt` | `repo-audit-and-debt` | 171 | PASS (`exit=0`) | 7 |
| 16 | `security-audit` | `security-audit` | 187 | PASS (`exit=0`) | 31 |
| 17 | `tdd-and-verify` | `tdd-and-verify` | 204 | PASS (`exit=0`) | 5 |
| 18 | `writing-plans` | `writing-plans` | 165 | PASS (`exit=0`) | 3 |

---

## 3. Live Windows Patch Smoke Test Outputs

### 3.1 `security-audit` Win32 Validators (`O_NOFOLLOW` Patched)
```text
$ node "~/.gemini/config/skills/security-audit\scripts\validate-findings.cjs" "$scratch\findings.json"
PASS: 0 findings valid
exit=0

$ node "~/.gemini/config/skills/security-audit\scripts\validate-coverage-ledger.cjs" "$scratch\coverage-ledger.json"
PASS: 0 coverage units valid
exit=0
```

### 3.2 `landing-and-seo` — `copy-lint.mjs --help`
```text
$ node "~/.gemini/config/skills/landing-and-seo\scripts\copy-lint.mjs" --help
usage: copy-lint.mjs <page.html | folder | .md | .txt> [more] [--kind tech|software|gaming|product|place|service] [--json] [--year 2026]
exit=0
```

### 3.3 `landing-and-seo` — `ui-ux-pro-max/scripts/search.py` (App Shell Verification)
```text
$ uv run python "~/.gemini/config/skills/landing-and-seo\ui-ux-pro-max\scripts\search.py" "b2b crm sales pipeline" --design-system -f markdown
## Design System: B2B CRM SALES PIPELINE

### Pattern
- **Name:** App Shell (Sidebar + Filterable Data Table + Detail Panel)
- **Conversion Focus:** Internal application workflow — optimize for scan speed, keyboard navigation, and data density rather than marketing conversion.
- **CTA Placement:** Toolbar action buttons (no marketing hero or trial CTA)
- **Color Strategy:** High-contrast neutral surfaces, crisp 1px borders, semantic status badges
- **Sections:** Sidebar / Top Navigation > Filter & Search Bar > KPI / Status Strip > Primary Data Table > Detail Panel
...
exit=0
```
Confirmed: Adding `"crm"`, `"billing"`, `"inventory"` to `_INTERNAL_TOOL_QUERY_MARKERS` routes `"b2b crm sales pipeline"` cleanly to **App Shell**, NOT a marketing Hero.

### 3.4 `motion-and-ui-resilience` — `color.py --help`
```text
$ uv run "~/.gemini/config/skills/motion-and-ui-resilience\scripts\color.py" --help
usage: color.py [-h] {measure,sample,palette,contrast,recolor,shot} ...
...
positional arguments:
  {measure,sample,palette,contrast,recolor,shot}

options:
  -h, --help            show this help message and exit
exit=0
```
*(Patched with `import os`, `os.environ.get("CHROME_PATH")`, `C:\Program Files\Google\Chrome\Application\chrome.exe`, PEP 723 inline deps `["numpy", "pillow"]`, and `ocr.swift` excluded.)*

### 3.5 `landing-and-seo` — `page_checks.py --help`
```text
$ uv run --with beautifulsoup4 --with requests --with lxml --with idna python "~/.gemini/config/skills/landing-and-seo\scripts\page_checks.py" --help
usage: page_checks.py [-h] (--url URL | --file FILE) [--base-url BASE_URL]
                      [--headers-json HEADERS_JSON] [--timeout TIMEOUT]
                      [--json]

Deterministic single-page on-page checks. JSON on stdout.
...
exit=0
```

---

## 4. Windows `PATH` Tooling Status

| Tool | Status | Location / 1-Line Install Command |
|---|---|---|
| `node` | **FOUND** | `C:\Program Files\nodejs\node.exe` |
| `pnpm` | **FOUND** | `<npm-global-bin>/pnpm.ps1` |
| `uv` | **FOUND** | `<winget-packages>/astral-sh.uv_...\uv.exe` |
| `rg` | **FOUND** | `<winget-packages>/BurntSushi.ripgrep.MSVC_...\rg.exe` |
| `playwright-cli` | **FOUND** | `0.1.25` at `<pnpm-global-bin>/playwright-cli.ps1` (`exit=0`) |
| `ffmpeg` | **FOUND** | `9.1-full_build-www.gyan.dev` at `<winget-packages>/Gyan.FFmpeg_...\ffmpeg-9.1-full_build\bin\ffmpeg.exe` (`exit=0`) |

---

## 5. Installed Directory Tree (`~/.gemini/config/skills/`)

```text
~/.gemini/config/skills/
├── architecture-deep-modules/
│   ├── SKILL.md
│   ├── references/ (codebase-design.md, DEEPENING.md, DESIGN-IT-TWICE.md, setup-ts-deep-modules.md)
│   └── scripts/ (dependency-cruiser.config.cjs)
├── backend-db-api/
│   ├── SKILL.md
│   └── references/ (atomic-idempotency-keys.md, stripe-supabase-billing-guard.md,
│       supabase-edge-function-caller-auth.md, api-design/, database-migrations/,
│       fastapi-patterns/, prisma-patterns/, supabase/, supabase-postgres-best-practices/)
├── code-review/
│   ├── SKILL.md
│   └── references/ (two-axis-code-review.md, receiving-code-review.md, ponytail-review-gates.md)
├── debugging/
│   ├── SKILL.md
│   └── references/ (diagnosing-bugs.md, systematic-debugging.md, root-cause-tracing.md,
│       defense-in-depth.md, condition-based-waiting.md, condition-based-waiting-example.ts)
├── frontend-data-and-perf/
│   ├── SKILL.md
│   └── references/ (frontend-data-contracts.md, frontend-optimistic-mutations.md,
│       web-performance-auditor.md, performance-optimization/, react-best-practices/, shadcn/)
├── grilling-and-domain/
│   ├── SKILL.md
│   └── references/ (grilling.md, domain-modeling.md, GLOSSARY-FORMAT.md, ADR-FORMAT.md, builder-check.md)
├── impeccable/
│   ├── SKILL.md (telemetry disabled, 0 pinned subcommands, CC-BY-4.0 credit)
│   ├── reference/ (web craft playbooks + rtl.md, cjk.md, brand-truth.md,
│   │   responsive-table-scroll-boundaries.md, accessibility/SKILL.md [AT-honesty], degraded/;
│   │   excluded: optimize.md, foundations.md, ios.md, android.md, *.native.md)
│   ├── references/ (erp-data-grid.md — newly authored dense ERP/CRM grid ergonomics)
│   └── scripts/ (impeccable.cmd, live-browser*.js, data/)
├── landing-and-seo/
│   ├── SKILL.md
│   ├── references/copy/ (copy*.md, 10-job-anatomy.md)
│   ├── references/seo/ (seo-page/, seo-technical/, seo-schema/, seo-geo/, schema-types.md)
│   ├── schema/ (templates.json)
│   ├── scripts/ (copy-lint.mjs, page_checks.py, parse_html.py, fetch_page.py,
│   │   metadata_template.py, url_safety.py, sitemap_discovery.py, transport_check.py, schema_generate.py)
│   └── ui-ux-pro-max/ (scripts/{search,core,design_system,reasoning_contract,preview}.py,
│       data/{8 core CSVs + stacks/{react,nextjs,html-tailwind,shadcn}.csv})
├── lean-memory/
│   ├── SKILL.md (Claude-Mem steals: Tried & Failed, Current Theory, Files in Play, 5 tags, rg lookup, redaction, repo@sha, .gitignore guard)
│   └── references/ (memory-handoff/ [Win ~ patched], agent-memory-discipline/)
├── meta-and-retro/
│   ├── SKILL.md
│   ├── references/ (retro.md, writing-for-agents.md, SKILL-MECHANICS.md, PHASE-BOUNDARIES.md,
│   │   match-the-form.md, blind-eval/{analyzer,comparator,grader}.md)
│   └── scripts/ (quick_validate.py)
├── motion-and-ui-resilience/
│   ├── SKILL.md
│   ├── references/ (color-analysis.md, color-principles.md,
│   │   emil/{animate [+3 Next.js rules], animation-performance, choreograph, gestures,
│   │   interrupt-ui, break-ui, fix-layout-shift, ask-sonner} [Initial Response stripped])
│   └── scripts/ (web-frames.mjs, frame-diff.mjs, edges.mjs, lib.mjs, color.py [Win32 Chrome + PEP 723], dom_colors.js; ocr.swift excluded)
├── playwright-e2e/
│   ├── SKILL.md (+ pwsh notes)
│   └── references/ (playwright-cli/ [+ pwsh notes], playwright-trace/)
├── production-ops/
│   ├── SKILL.md
│   └── references/ (observability-and-instrumentation/, shipping-and-launch/, mcp-builder/)
├── prototype/
│   ├── SKILL.md
│   └── references/ (prototype-guide.md, LOGIC.md, UI.md)
├── repo-audit-and-debt/
│   ├── SKILL.md
│   ├── references/ (ponytail-audit.md, ponytail-debt.md, constraint-driven-development.md, floor-guard.md)
│   └── scripts/ (ponytail-map.js, quality-gate.mjs)
├── security-audit/
│   ├── SKILL.md (+ First-Party Trusted Repo clause)
│   ├── references/ (RECONNAISSANCE.md, HUNTING.md [+3 Strix discovery bullets], VALIDATION-AND-REPORTING.md,
│   │   report-schema.json, domains/{9 Cloudflare refs, excl. MEMORY-SAFETY & DESKTOP-MOBILE},
│   │   strix/{9 ERP/stack playbooks}, owasp-2025-perimeter/, web-security-rules.md,
│   │   hunt-nextjs.md, abuse-and-bills.md, privacy.md, supply-chain-and-realpath.md)
│   └── scripts/ (validate-findings.cjs [Win32 patched], validate-coverage-ledger.cjs [Win32 patched])
├── tdd-and-verify/
│   ├── SKILL.md
│   └── references/ (tdd.md, writing-good-tests.md, verification-before-completion.md, pre-agreed-seams.md)
└── writing-plans/
    ├── SKILL.md
    └── references/ (writing-plans-guide.md, executing-plans-ledger.md)
```
