# Technical Audit: `nextlevelbuilder/ui-ux-pro-max-skill` (`07-ui-ux-pro-max-skill`)

## 1. Executive Summary
- **Version & Scale:** Skill **v2.15.0** / CLI **v2.5.0** (MIT). Canonical `src/ui-ux-pro-max/` holds **5,566 lines** of Python (6 stdlib scripts), **1,331 lines** of templates/platform configs (26 platforms), **4,497 lines / 4,426 rows** across **36 CSVs** (13 core + 23 stacks), plus **54,509 lines** (1.3 MB) of validation-only JSONs (`phosphor-icons-upstream.json`, `google-font-licenses.json`); `.claude/skills/` adds 6 extra `claudekit` sub-skills (≈80k lines).
- **Core Mechanism:** Pure-stdlib Python BM25 search engine (`search.py`) + closed decision-rule grammar (`reasoning_contract.py`) that generates a project design system (`--design-system`), exports W3C DTCG/CSS tokens (`--tokens`), writes a static preview (`--preview`), and persists a hierarchical `design-system/<slug>/MASTER.md` + `pages/<page>.md` override tree (`--persist`).
- **Verdict for Your Stack:** **High-value specialized tool for project bootstrapping & visual consistency — NOT a UX psychology brain.** Keep a **manually pruned** copy of the Python engine + web CSVs for palette/font/chart lookup and `MASTER.md` multi-screen ERP governance; pair with ECC's UI/UX Hold bucket (`03`) + Anthropic's anti-slop/microcopy rules (`05`), and keep looking for true behavioral UX psychology.

---

## 2. Architecture & Antigravity 2.0 Portability

### Native Antigravity Support & Install Trap
- **Explicit Antigravity target:** `uipro init --ai antigravity` maps to `templates/platforms/agent.json`, installing into `.agents/skills/ui-ux-pro-max/SKILL.md` with `"quickReference": false` (sparing you the 332-line / 30.6 KB Chinese `quick-reference.md` inlined by `claude.json`). `gemini.json` installs to `.gemini/skills/ui-ux-pro-max/` — never run both `--ai antigravity` and `--ai gemini`/`--ai universal` or you'll duplicate skills.
- **Hidden `uipro init` Bloat Trap (`cli/src/utils/template.ts:231-310`):** Running `uipro init --ai antigravity` silently installs **all 7 sibling skills** (`ui-ux-pro-max`, `banner-design`, `brand`, `design`, `design-system`, `slides`, `ui-styling`), **all 23 tech stacks** (incl. WPF/UWP/WinUI/JavaFX/SwiftUI/Flutter), and **54,509 lines (1.3 MB)** of validation-only JSONs. **Do not run `uipro init`;** copy only the surgical file list in §6.

### Token-Efficiency Mechanism (Live Measured)
- BM25 (`core.py`) queries local CSVs on demand and truncates non-code fields at 300 chars (`search.py:61`). `design_system.py` aggregates `product`, `style`, `color`, `landing`, `typography`, applies deterministic JSON rules from `ui-reasoning.csv` (`reasoning_contract.py`), and formats ASCII/Markdown/JSON/tokens.
- **Measured live via `uv run python search.py "<query>" --design-system -f markdown`:**
  - `"b2b erp inventory management"` → **67 lines (≈839 tokens)**
  - `"b2b crm sales pipeline"` → **67 lines (≈794 tokens)**
  - `"b2b saas analytics landing page"` → **66 lines (≈799 tokens)**
- **Savings:** ≈800 tokens per design-system query vs. ≈7,800 tokens for `SKILL.md` alone (≈15.4k with Claude's `quick-reference.md`) or >1M tokens for static catalogs.

### Windows (`pwsh`) Compatibility Audit
- **External Dependencies:** **Zero pip packages** — 100% Python 3 stdlib (`csv`, `json`, `re`, `math`, `pathlib`, `argparse`, `difflib`, `unicodedata`). Verified working cleanly on your native Windows machine via `uv run python`.
- **UTF-8 / `cp1252` Safety:** Already patched! Both `search.py:56-59` and `design_system.py:33-36` wrap `sys.stdout`/`sys.stderr` with `io.TextIOWrapper(..., encoding='utf-8')`, and every `open()` across all 6 scripts specifies explicit `encoding='utf-8'` (0 unsafe `open()` calls). `search.py:50` also patches `sys.path` for embedded Windows Python builds.
- **Remaining Windows Friction:**
  1. `SKILL.md` hardcodes `python3 {{SCRIPT_PATH}}` in every command (fails on native Windows `pwsh`, where `python` isn't even on `PATH` if managed by `uv`).
  2. `skill-content.md:356-359` contains untranslated Chinese icon instructions; `skill-content.md:349-462` appends 113 lines of iOS/Android mobile App UI rules (`44pt`/`48dp`, safe areas, Dynamic Type) to every web prompt; `skill-content.md:140` references `../design-system/scripts/generate-tokens.cjs` (missing if you don't install the sibling `design-system` skill).

### Adaptation Effort: **Low**
1. Copy only the pruned `scripts/` + web `data/` files from §6 into `.agents/skills/ui-ux-pro-max/`.
2. Replace `python3 {{SCRIPT_PATH}}` with `uv run python <skill-path>/scripts/search.py` in `SKILL.md`.
3. Trim `skill-content.md` lines 349–462 (mobile App UI bloat + Chinese lines) and drop the broken `generate-tokens.cjs` reference.
4. *(Recommended 1-line patch)* Add `"crm"`, `"billing"`, `"inventory"` to `_INTERNAL_TOOL_QUERY_MARKERS` in `design_system.py:183-187` so CRM queries default to App Shell instead of a marketing hero page.

---

## 3. Complete Asset & Data Catalog Inventory

| File / Data Catalog (`src/ui-ux-pro-max/` unless noted) | Lines / Rows | Columns / Purpose | Concrete Quality Assessment |
|---|--:|---|---|
| `templates/base/skill-content.md` | 462 lines (≈7.8k tok) | Canonical `SKILL.md` workflow, query contract, dials (`--variance`/`--motion`/`--density`), `--persist`/`--tokens`/`--preview`, mobile checklist | **Mixed:** Query contract & `--persist` workflow are sharp; 113-line mobile App UI section + Chinese snippet are pure bloat for web ERPs. |
| `templates/base/quick-reference.md` | 332 lines (≈7.6k tok) | Priority 1–10 UI rules table (mostly Chinese prose) | **Drop:** Already excluded by `agent.json` (`quickReference: false`). |
| `scripts/search.py` | 292 lines | CLI entrypoint, arg validation, UTF-8 stdout wrapper, `--design-system`/`--domain`/`--stack`/`--tokens`/`--preview` | **High-signal:** Clean, stdlib-only, Windows UTF-8 safe. |
| `scripts/core.py` | 1,223 lines | BM25 index, auto-domain detection, RTL filter, stack version metadata (`Next 16`, `React 19`, `Tailwind 4`), fuzzy term suggestions | **High-signal:** Surprisingly well-engineered search + freshness tracking. |
| `scripts/design_system.py` | 2,257 lines | Aggregator, `MASTER.md`/`pages/*.md` persister, DTCG/CSS token exporter, dark-mode WCAG luminance resolver, dense App-Shell coherence guard | **High-signal:** App-shell coherence & WCAG dark-mode alignment solve real multi-screen drift. |
| `scripts/reasoning_contract.py` | 123 lines | Closed non-executable JSON grammar (`CONDITION_SIGNALS` → `constraint`/`style`/`pattern`/`mode`) | **High-signal:** Deterministic & safe (no `eval`). |
| `scripts/preview.py` | 568 lines | Generates self-contained static `preview.html` showing palette, typography, components | **Useful optional:** Zero-server visual sanity check before coding. |
| `scripts/validate_data.py` | 1,103 lines | Repo CI validator checking CSV schemas, provenance hashes, font licenses | **Drop (dev-only):** Only script that reads the 1.3 MB JSONs. |
| `cli/src/*` (11 TS files) | 1,945 lines | `uipro` installer CLI (`init`, `update`, `uninstall`, 26 platform configs) | **Drop:** Over-installs 7 skills + 23 stacks + 1.3 MB JSONs. |
| `.claude/skills/{banner-design,brand,design,design-system,slides,ui-styling}` | 196 files (≈80k lines) | Extra `claudekit` skills for marketing banners, logos, brand voice, HTML slides, generic shadcn/Tailwind | **Drop:** Heavy overlap with ECC (`03`); marketing/logo bloat. |
| `data/products.csv` | 195 / 194 rows | Product Type → Primary/Secondary Style, Landing Pattern, Dashboard Style, Color Focus, `rtl_level` | **High-signal:** Covers CRM, Inventory, Invoice/Billing, Financial, Analytics, B2B. |
| `data/colors.csv` | 195 / 194 rows | 16 semantic tokens (`Primary`, `On Primary`, `Card`, `Muted`, `Border`, `Destructive`, `Ring`) per industry | **High-signal:** Ready-to-wire shadcn/Tailwind semantic token sets (verify contrast on accents). |
| `data/ui-reasoning.csv` | 195 / 194 rows | Industry → Recommended Pattern, Style Priority, Mood, JSON Decision Rules, Anti-Patterns | **High-signal:** Drives `--design-system`; watch generic `SaaS (General)` glassmorphism. |
| `data/styles.csv` | 90 / 89 rows (80 searchable) | Visual styles w/ Light/Dark flags, Performance, A11y risk, CSS keywords, `Design System Variables`, `rtl_level` | **Medium-High:** Good breadth, but mixes gimmicks (Neumorphism, Claymorphism, Glassmorphism) with clean styles. |
| `data/typography.csv` | 75 / 74 rows | Curated Heading+Body Google Font pairings, CSS imports, Tailwind config, Mood | **High-signal:** Fast, curated typography starting points. |
| `data/google-fonts.csv` | 1,935 / 1,934 rows | Full Google Fonts catalog (category, variable axes, subsets, popularity rank) | **Optional:** Useful for variable/multilingual font lookup; 747 KB on disk (0 prompt cost). |
| `data/charts.csv` | 26 / 25 rows | Data Type → Best Chart, Secondary, When NOT to Use, Volume Threshold, A11y Risk & Keyboard/Table Fallback, Libs | **High-signal:** Strongest single CSV for ERP/BI dashboards (explicit keyboard & table a11y fallbacks). |
| `data/landing.csv` | 35 / 34 rows | Landing patterns (Section Order, CTA Placement, Color Strategy, Conversion Optimization) | **Medium:** Solid layout blueprints + WCAG motion/contrast notes; thin on real persuasion psychology. |
| `data/ux-guidelines.csv` | 142 / 141 rows | Category, Issue, Platform, Description, Do/Don't, Good/Bad Code, Severity | **Medium (misnamed):** Good web/WCAG/form hygiene checklist, **not** behavioral UX psychology. |
| `data/icons.csv` | 106 / 105 rows | Curated Phosphor/Lucide icons with `Import Code`, `Semantic Role`, `Allowed Contexts` | **Low-Medium:** Small curated set; model already knows Lucide/Phosphor. |
| `data/motion.csv` | 21 / 20 rows | GSAP animation skeletons by Subtle/Standard/Complex tier (`gsap.to`, ScrollTrigger, Flip, SplitText) | **Low for your stack:** 100% GSAP-locked; overlaps/conflicts with ECC's `motion/react` (`03`). |
| `data/react-performance.csv` | 45 / 44 rows | Async waterfalls, bundle size, rerenders, memoization, JS perf, server perf | **Medium (overlaps ECC):** Decent checklist, overlaps `react`/`nextjs` stack CSVs. |
| `data/app-interface.csv` | 33 / 32 rows | Mobile app a11y/touch/safe-area rules (iOS/Android/React Native) | **Drop:** Mobile-native only. |
| `data/stacks/{nextjs,react,html-tailwind,shadcn}.csv` | 258 / 253 rows | Stack guidelines verified `2026-08-13`: **Next.js 16.2**, **React 19.2**, **Tailwind 4.3**, **shadcn CLI 4** | **High-signal (fresh!):** Zero legacy Tailwind v3 / Pages Router cruft; clean modern reference. |
| `data/stacks/{19 other stacks}.csv` | 1,115 / 1,093 rows | `angular`, `astro`, `avalonia`, `flutter`, `javafx`, `jetpack-compose`, `laravel`, `nuxt-ui`, `nuxtjs`, `pyside6-qss`, `react-native`, `svelte`, `swiftui`, `threejs`, `uno`, `uwp`, `vue`, `winui`, `wpf` | **Drop:** Completely outside your TypeScript/React/Next.js/Tailwind/shadcn stack. |
| `data/*.json` (4 files) | 54,509 lines (1.3 MB) | `phosphor-icons-upstream.json` (32.6k), `google-font-licenses.json` (20.2k), `data-provenance.json`, `catalog-summary.json` | **Drop:** Never read at runtime (`validate_data.py` only). |

---

## 4. Deep-Dive on UX Psychology, ERP/CRM Fit & Comparison vs. UI/UX Hold Bucket

### A. Human Psychology & UX Depth
- **Keyword audit across all 141 rows of `ux-guidelines.csv`:** `hick`: **0**, `fitts`: **0**, `miller`: **0**, `gestalt`: **0**, `progressive disclosure`: **0**, `mental model`: **0**, `loss aversion`: **0**, `social proof`: **0**, `anchoring`: **0**, `chunking`: **0**, `visual hierarchy`: **0**, `density`: **0**, `cognitive`: **1** (WCAG 3.3.8 passwordless/paste auth), `table`: **5**.
- **What it actually contains:** Practical web/a11y/form fundamentals — e.g. `[Forms] Error Placement` (*"Each invalid field needs an inline error connected to that field"*), `[Interaction] Loading Buttons` (*"Disable button and show loading state"*), `[Interaction] Confirmation Dialogs` (*"Confirm before delete/irreversible actions"*), `[Feedback] Loading Indicators` (*"avoid flashing for near-instant work"*), `[Data Entry] Bulk Actions` (*"Editing one by one is tedious"*).
- **Landing & Charts:** `landing.csv` focuses on section ordering + accessibility mechanics (e.g. `Hero + Testimonials + CTA`: *"Social proof before CTA... provide previous/next and pause controls; stop rotation on focus, hover, and reduced motion"*) rather than deep conversion psychology (objection handling, risk reversal, framing). `charts.csv` is the standout: 25 chart types with `When NOT to Use`, `Data Volume Threshold`, and explicit keyboard + visible-table `A11y Fallback` (e.g. Scatter Plot: *"labeled start/end range inputs replace brush dragging"*).

### B. ERP / CRM / Dashboard Utility vs. Landing-Page Flash
- **Multi-Screen Consistency (`MASTER.md` + `pages/<page>.md`):** Genuinely useful for 30+ screen ERPs. `--persist --tokens css --preview` creates a single source of truth (`MASTER.md` + `tokens.css` + `preview.html`) plus per-page override files (`pages/invoices.md`, `pages/dispatch.md`) so agents stop drifting colors/radii/spacing across sessions.
- **Smart App-Shell Guard (`design_system.py:180-280`) — with One CRM Blind Spot:**
  - Live test `"b2b erp inventory management"` matched `"erp"` in `_INTERNAL_TOOL_QUERY_MARKERS` → automatically output **App Shell (`Sidebar / Top Navigation > Filter & Search Bar > KPI / Status Strip > Primary Data Table > Detail Panel`)**, **Flat Design** (explicitly excluding glass/blur styles), and clean Slate/Emerald (`#334155` / `#059669` / `#F8FAFC`).
  - **Blind spot:** `"crm"` is **not** in `_INTERNAL_TOOL_QUERY_MARKERS`. Live test `"b2b crm sales pipeline"` picked Flat Design + `#2563EB` blue, **but** routed the layout to marketing pattern `Product Demo + Features` (*"Hero > Product video/mockup > CTA"*)! Passing `--density 8` fixes it immediately (forces App Shell + 8–32px dense spacing).
  - **Landing-page cliché risk:** Live test `"b2b saas analytics landing page"` routed to **Glassmorphism** + generic Tailwind blue (`#2563EB`) + orange (`#EA580C`), proving you must still run ECC/Anthropic anti-slop review on marketing outputs.

### C. Head-to-Head vs. ECC Hold Bucket (`03`) & Anthropic (`05`)
| Dimension | `ui-ux-pro-max` (`07`) | ECC Hold Bucket (`03`) + Anthropic (`05`) | Winner / How to Pair |
|---|---|---|---|
| **Color / Font / Chart Lookups** | 194 semantic palettes, 74 font pairings, 25 chart types w/ a11y fallbacks | Principles only — no concrete curated tables | **`07` wins** (use as lookup DB) |
| **Multi-Screen Design Persistence** | `MASTER.md` + `pages/*.md` + DTCG/CSS tokens + `preview.html` | No built-in token/preview generator | **`07` wins** (bootstrap once per ERP) |
| **ERP Component States & Craft** | Basic loading/empty/error checklist | ECC 6-state contract (incl. **`Permission` state**), concentric radii, `tabular-nums`, optical alignment | **ECC (`03`) wins** |
| **Anti-Slop Aesthetic & Microcopy** | Still recommends Glassmorphism & `#2563EB` on generic SaaS | ECC `design-quality.md` + Anthropic 5 AI-slop tells + 10-line UX copy rules | **ECC + Anthropic (`03`/`05`) win** |
| **Motion Stack** | 100% **GSAP** (`motion.csv`) | ECC `motion-foundations` (`motion/react` SSR-safe springs) | **ECC (`03`) wins** for Next.js/React |
| **Stack Freshness (Next/TW/shadcn)** | Verified Aug 2026: **Next 16.2, React 19.2, Tailwind 4.3, shadcn CLI 4** | Broader engineering focus | **`07` adds fresh UI stack lookup** |
| **Behavioral UX Psychology** | Near-zero (0 Hick/Fitts/Miller/Gestalt/progressive disclosure hits) | Light (mostly visual craft & a11y) | **Still an open gap** for later repos |

---

## 5. Bloat, Overlap & Risk Warnings
- **Prompt & Disk Bloat:** Full `uipro init` dumps 7 skills (≈260 files), 19 irrelevant stacks (WPF/JavaFX/SwiftUI/etc.), and 1.3 MB of validation-only JSONs. Even `agent.json`'s `SKILL.md` is 462 lines (≈7.8k tok) with 113 lines of iOS/Android App UI rules and Chinese Phosphor instructions.
- **Cliché/Gimmick Routing:** Generic `"saas"` queries trigger `Glassmorphism` (`products.csv:1`) and generic Tailwind blue (`#2563EB`); `"crm"` without `--density 8` emits a marketing Hero layout instead of an App Shell.
- **Contrast Audit Note:** Live outputs paired `#FFFFFF` on `#334155` cleanly, but also emitted `On Secondary: #000000` on `#3B82F6` and `On Accent: #000000` on `#059669` / `#EA580C` — always verify button text contrast in `preview.html` rather than trusting `On Accent` blindly.
- **Overlap & Mismatch:** `motion.csv` pushes GSAP (conflicts with ECC `motion/react`); `ux-guidelines.csv` overlaps ECC `accessibility` + `make-interfaces-feel-better`; `python3` in `SKILL.md` breaks on native Windows `pwsh`.

---

## 6. Preliminary Recommendation for My Stack

### Must-Keep Files (Manual Pruned Copy — Do NOT Run `uipro init`)
Copy into `.agents/skills/ui-ux-pro-max/` (total ≈18 files, zero external deps, ≈800 tok per query):
- **Core Engine (`src/ui-ux-pro-max/scripts/`):** `search.py`, `core.py`, `design_system.py` *(add `"crm"` to `_INTERNAL_TOOL_QUERY_MARKERS`)*, `reasoning_contract.py`, `preview.py`.
- **Lean `SKILL.md`:** Render from `src/ui-ux-pro-max/templates/base/skill-content.md` using `agent.json` (`quickReference: false`), delete lines 349–462 (mobile App UI bloat + Chinese lines), replace `python3 {{SCRIPT_PATH}}` with `uv run python .agents/skills/ui-ux-pro-max/scripts/search.py`, and remove the `generate-tokens.cjs` reference.
- **Core Catalogs (`src/ui-ux-pro-max/data/`):** `products.csv`, `colors.csv`, `styles.csv`, `ui-reasoning.csv`, `typography.csv`, `charts.csv`, `landing.csv`, `ux-guidelines.csv`.
- **Web Stack Catalogs (`src/ui-ux-pro-max/data/stacks/`):** `nextjs.csv`, `react.csv`, `html-tailwind.csv`, `shadcn.csv`.

### Optional / Scoped Use
- **Primary role:** Run **once at project kickoff** (`--design-system --persist --tokens css --preview --density 8` for ERPs/CRMs; `--density 3` for landing pages) to lock `design-system/<slug>/MASTER.md` + `pages/<page>.md`, and query `--domain chart` / `--domain typography` / `--stack shadcn|nextjs|html-tailwind` on demand. Let ECC (`03`) + Anthropic (`05`) govern day-to-day component craft, 6-state contracts (`Permission`), `motion/react`, and anti-slop critique.
- **Optional CSVs (keep only if needed):** `data/google-fonts.csv` (1,934 fonts for non-Latin/variable lookup), `data/react-performance.csv` (if not already covered by ECC), `data/icons.csv`.

### Drop / Ignore
- `cli/` (`uipro` installer — over-installs 7 skills & 23 stacks), `.claude/skills/{banner-design,brand,design,design-system,slides,ui-styling}` (6 extra `claudekit` skills), `templates/base/quick-reference.md` (332-line Chinese table), `scripts/validate_data.py`, `data/*.json` (54,509 lines of validation-only JSONs), `data/motion.csv` (GSAP-only), `data/app-interface.csv` (mobile-native), and all **19 non-web/non-React `data/stacks/*.csv`** files (`angular`, `astro`, `avalonia`, `flutter`, `javafx`, `jetpack-compose`, `laravel`, `nuxt*`, `pyside6-qss`, `react-native`, `svelte`, `swiftui`, `threejs`, `uno`, `uwp`, `vue`, `winui`, `wpf`).
