# Technical Audit: `Leonxlnx/taste-skill` (`09-taste-skill`)

## 1. Executive Summary
- **Version & Scale:** **v2.5.1** (MIT). **1 skill** (`skills/taste-skill/`, frontmatter name `design-taste-frontend`) — all older v1 sub-skills (`redesign-skill`, `minimalist-skill`, `soft-skill`, `output-skill`) and v1 dial knobs (`DESIGN_VARIANCE`/`MOTION_INTENSITY`/`VISUAL_DENSITY`) are **gone** (`0 hits`). Total inside `skills/taste-skill/`: **522 text files / 123,319 lines** (`SKILL.md`: 381 lines / ≈7.8k tok; 22 `references/`: 5,485 lines / ≈103k tok; 12 `scripts/`: 18,699 lines; 2 `library/*.json`: 3,569 lines; 485 `assets/`: 95,185 lines).
- **Core Philosophy:** A monolithic, deterministic **public marketing-website production kit** (bar: `figma.com` & `x.ai`) built on vanilla HTML + custom `system.css`/`system.js`, randomized layout/palette "dealers" (`start.mjs`), and an 11,485-line headless-Chrome finish gate (`consistency.mjs` + `gate.mjs`).
- **Overall Verdict for Your Stack:** **Drop the 522-file HTML/CSS site kit (incompatible with Tailwind v4/shadcn/Next.js apps and actively hostile to ERPs/CRMs), BUT harvest its extraordinary hidden gem:** the 5-file **Landing-Page Copy Layer (`references/copy*.md`) + zero-dep `scripts/copy-lint.mjs`** (best anti-slop copy & buyer-awareness system across Repos #1–#9, verified live on Windows Node).

---

## 2. Architecture & Antigravity 2.0 Portability
- **Packaging & Antigravity Support:** Ships `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`, and Bash-only `install.sh` (`--claude`/`--codex` symlinks/junctions only; no Antigravity flag). `SKILL.md:14-19` embeds a **Claude Code-only POSIX Bash `Stop` hook** executing `gate.mjs --hook claude` (inert on Antigravity 2.0).
- **Stack Assumptions (Complete Mismatch with Your Web App Stack):**
  - Built for **static vanilla HTML + custom `system.css` (1,328 lines) + `system.js` (604 lines)** (`SKILL.md:160-164`).
  - Zero integration with **Tailwind v4** (`1` mention in frontmatter only), **shadcn/ui** (`0` hits), or **`motion/react`** (`0` hits; uses custom `assets/motion/motion.js` + WebGL shaders).
  - For Next.js, literally forces static export (`output: 'export'`) and loading its raw kit from `public/assets` (`SKILL.md:163`).
- **Runtime & Windows (`pwsh`) Compatibility:** All 10 `.mjs` scripts use pure **Node 22+ stdlib** (zero npm deps); browser scripts (`consistency.mjs`, `gate.mjs`, `shoot.mjs`, `perf.mjs`) include Windows Chrome/Edge path detection. Verified `scripts/copy-lint.mjs` (pure `node:fs` + `node:path`) executes cleanly on your native Windows Node v26.14.0 in <1s.
- **Adaptation Effort:**
  - **High** for the full kit (conflicts with React/Next.js/Tailwind/shadcn architecture and Antigravity's built-in browser subagent).
  - **Low** to extract the standalone **Landing-Page Copy & Linter subset** (`scripts/copy-lint.mjs` + `references/copy*.md` — drop-in on Windows `pwsh`, zero edits needed).

---

## 3. Complete Skill & File Inventory

| Name & File Path (`skills/taste-skill/` unless noted) | Lines & Est. Tokens | Target Use Case | Exact Concrete Rules, Dials & Bans | Overlaps Hold Bucket (`03`/`05`/`07`) or Fills Gap? |
|---|--:|---|---|---|
| `SKILL.md` (`design-taste-frontend`) | 381 (≈7.8k tok) | Public company/marketing websites only (6 kinds: `software`, `gaming`, `tech`, `product`, `service`, `place`) | 9 House Rules (no captions under visuals, 1 section per `100svh` screen, equal edges, 2px hover lift, real icons, shaders tech-only, `.example` contacts); randomized dealer CLI (`start.mjs`/`deal.mjs`/`moments.mjs`); bans scroll fade-ins, violet/lavender, stock-as-real, invented proof; Claude `Stop` hook. | **Conflicts with ERP stack**; overlaps ECC `03` + Anthropic `05` on landing visual polish. |
| `references/copy.md`, `copy-tells.md`, `copy-voice.md`, `copy-moves.md`, `copy-registers.md` | 790 (≈13.6k tok across 5 files) | **Public landing pages** (B2B SaaS, products, services, places) | **11-field Fact Sheet** + buyer awareness funnel (*unaware → problem-aware → comparing → brand-aware*) + 5+ voice registers + **2nd-gen AI-slop tells (Nov 2026)** (virtue words `honest`/`calm`/`quiet`, default cast `Priya`/`Okafor`/`Kestrel`/`Halcyon`, capped 2-fragment headings/contrast frames/negation runs, fake stat strips, over-correction counter table) + strict anti-fabrication rules. | **FILLS HUGE GAP** — far sharper than Anthropic `05`'s 10-line microcopy & `07`'s `landing.csv` for real landing-page conversion copy. |
| `scripts/copy-lint.mjs` | 463 (≈10.5k tok) | Deterministic copy linter for `.html` & `.md` drafts | Zero-dep Node CLI (`--kind`, `--json`, `--year`): counts 1st/2nd-gen slop words, stock lines, chatbot residue, over-budget contrast/fragment/virtue tics, default-cast names, stale copyright years; skips code/UI mocks. Exit 1 on FAIL. | **FILLS HUGE GAP** — automated, zero-browser anti-slop gate for landing pages. |
| `references/layout-v4.md`, `sections.md`, `sections-library.md`, `cards.md`, `system.md`, `motion.md`, `gate.md`, `perf.md`, `photos.md`, `icons.md`, `backgrounds.md`, `diagrams.md`, `moments.md`, `scenes.md`, `effects-*.md` (17 files) | 4,695 (≈89.6k tok) | Static HTML marketing site kit | `height: calc(var(--h,1) * 100svh)` fixed-screen judge tiles; bans popups/modals/sticky bars/scroll-snap; explicit `system.css` class recipes (`.wrap`, `.g2`, `data-enter`, `data-assumed`, `fx-*`, WebGL shaders, photo-chapters). | **Drop** — tightly coupled to proprietary static `system.css` kit; unusable in Tailwind/shadcn apps. |
| `scripts/consistency.mjs`, `gate.mjs`, `shoot.mjs`, `perf.mjs`, `start.mjs`, `photos.mjs`, `icons.mjs`, `moments.mjs`, `effects.mjs` + 2 HTML templates | 18,236 (≈384k tok) | Headless Chrome checker, palette/layout dealer, asset fetchers | 11,485-line `consistency.mjs` enforces `100svh` section heights, empty-area %, tap-size, contrast, `kit-edited` hash check, `checker-gaming` anti-cheat, 3-round `.taste-skill/gate.json` + `waivers.json`. | **Drop** — hardcoded to `taste-skill` HTML markup/metas/kit files. |
| `library/palettes.json`, `library/type.json` | 3,569 (≈17.4k tok) | Trade-scoped color & font dealer tables | Curated palettes & font pairings dealt randomly by `start.mjs` (bans violet/lavender). | **Overlaps `07` (`ui-ux-pro-max`)** — `07`'s 194 semantic palettes + 74 pairings are cleaner for shadcn/Tailwind. |
| `assets/` (485 files: `starter.html`, `system.css`, `system.js`, `components/fx-*`, `ui/*`, `effects/*`, `moments/*`, `scenes/*`, `diagrams/*`) | 95,185 (≈1.24M tok) | Vanilla HTML/CSS/JS/WebGL marketing templates | Static CSS tokens, JS hover/loop animations, 20 `fx-*` creative widgets, UI mockup fragments, WebGL backgrounds. | **Drop** — parallel non-React/non-Tailwind frontend framework. |
| `install.sh` + `tests/*.mjs` | 448 | Installer & CI checks | Bash symlink/junction installer for Claude/Codex only (`install.sh`); frontmatter/UTF-8 tests. | **Drop** — Bash-only, no Antigravity target. |

---

## 4. Deep-Dive on ERP/CRM Fit, UX Psychology & Showdown vs. Hold Bucket

### A. Configurable Dials & Anti-Slop Rigor
- **Dials are gone:** v2.5.1 replaced the v1 `DESIGN_VARIANCE`/`MOTION_INTENSITY`/`VISUAL_DENSITY` knobs with **deterministic randomized "dealers"** (`start.mjs deal`, `deal.mjs`, `moments.mjs pick`) tracked in `.taste-skill/history.json` so consecutive sites never repeat the same layout/palette/nav/footer.
- **Anti-Slop Rigor:** **Dramatically sharper than ECC (`03`) and Anthropic (`05`) for marketing copy & visual verification.** Enforces mechanical checks (`copy-lint.mjs` catches 2nd-gen AI tells like virtue words, default cast names `Priya`/`Kestrel`/`Halcyon`, contrast-frame tics, and over-correction habits), hard-bans scroll fade-in cards, violet/lavender tints, captions under images, and invented testimonials/stats.

### B. ERP / CRM / Operational Dashboards vs. Public Landing Pages
- **Verdict: Strictly Landing Pages ONLY — actively harmful for ERPs/CRMs.**
- `SKILL.md` explicitly excludes real app UI (`SKILL.md:112`: *"never a generic dashboard"*). Its core layout rules (`layout-v4.md:29-37`) mandate `height: calc(var(--h,1) * 100svh)` per section, ban modals/popups/sticky bars/scroll-inside-page tricks, cap screens at 60–80 words, and enforce marketing section recipes. Applying `taste-skill` to a multi-tenant ERP table, modal form, or CRM pipeline would break basic operational ergonomics.

### C. Human Psychology & UX Depth
- **Keyword scan across all 23 Markdown files (5,866 lines):** `fitts`: **0**, `miller`: **0**, `gestalt`: **0**, `cognitive`: **0**, `progressive disclosure`: **0**, `mental model`: **0**, `loss aversion`: **0**, `anchoring`: **0**, `rbac`: **0**, `hick`: **2** (minor mention).
- **HOWEVER — Genuine Conversion & Reader Psychology in `copy-voice.md` & `copy-moves.md`:** Even without academic citations, `copy-voice.md:31-100` encodes real **buyer-awareness conversion psychology**:
  - Maps page opening to reader awareness stage (*don't know problem → open on recognizable moment*; *know problem → name pain in customer words*; *comparing → lead with mechanism*; *know client → product, price, action*).
  - Demands an **11-field Fact Sheet** including *"For whom, and NOT for whom"*, *"What they do today instead"*, *"A limit (one admission per page)"*, and *"An enemy (a habit/category, never the reader)"*.
  - Concrete UX trust rule (`copy-voice.md:86-87`): *"The hero and the story carry the most voice. Prices, the FAQ, booking and forms go plain: readers there are anxious. Errors and confirmations are short and kind."*
- **Still Missing:** Cognitive ergonomics for **dense ERP/CRM workflows** (progressive disclosure in multi-step forms, table scan hierarchy, bulk-edit safety, Hick/Fitts/Gestalt for operational UI).

### D. Direct Showdown vs. ECC (`03`) + Anthropic (`05`) + `ui-ux-pro-max` (`07`)
- **Where `taste-skill` wins outright:** (1) **2nd-gen AI-slop copy detection & deterministic linter** (`copy-tells.md` + `copy-lint.mjs`) — crushes Anthropic's 10-line copy rules and `07`'s `landing.csv`; (2) **buyer-awareness landing-page copywriting** (`copy-voice.md`/`copy-moves.md`); (3) **anti-fabrication discipline** (no invented testimonials, stats, logos, or default cast names); (4) **strict anti-scroll-fade-in / anti-violet / real-product-UI hero rules**.
- **Where ECC (`03`) + `07` strictly win:** Everything for **React/Next.js/Tailwind v4/shadcn/ui apps & ERPs** — 6-state component contract (`Permission` state), `motion/react` SSR springs, `tabular-nums`/concentric radii, `MASTER.md` multi-screen token persistence, `charts.csv`, and modern Next 16/React 19/Tailwind 4/shadcn 4 guidelines.
- **Direct Conflicts:** `taste-skill` forces vanilla `system.css` + static export (conflicts with Next.js App Router + Tailwind v4 + shadcn), bans modals/sticky toolbars (conflicts with ERPs), and uses `assets/motion/motion.js` (conflicts with ECC's `motion/react`).

---

## 5. Bloat, Overlap & Risk Warnings
- **Extreme Monorepo Weight:** 123,319 lines across 522 files; `SKILL.md` alone is ≈7,838 tokens and tells the agent to *"Read `copy.md`, `copy-voice.md`, `system.md`, `layout-v4.md` and `sections.md` in full before the first page"* (**≈33,500 tokens before writing one line of HTML!**).
- **Over-Opinionated Marketing Constraints:** Hard-banning violet/lavender (even if a client's brand uses purple!), forcing `100svh` fixed-height screens, and banning all modals/sticky toolbars will break client-branded apps and ERPs.
- **Claude-Only Hook & Bash Installer:** `SKILL.md`'s `Stop` hook is POSIX Bash targeting Claude Code env vars; `install.sh` skips Antigravity.
- **Zero App/ERP Stack Support:** Does not generate idiomatic Tailwind v4, shadcn/ui, or `motion/react` components.

---

## 6. Preliminary Recommendation for My Stack

### Must-Keep Files (Scoped Strictly to Public Landing Pages — Standalone Copy Skill + Linter)
Extract these **6 self-contained files (≈1,253 lines total, zero npm deps, Windows-verified)** into a focused on-demand `landing-copy` skill (triggered **only** on public landing/marketing pages):
- `skills/taste-skill/scripts/copy-lint.mjs` *(463 lines — instant, zero-browser, Windows-safe anti-slop linter for `.html` & `.md` drafts)*
- `skills/taste-skill/references/copy-tells.md` *(126 lines — 1st & 2nd-gen AI-slop tells + over-correction counter table)*
- `skills/taste-skill/references/copy-voice.md` *(179 lines — 11-field Fact Sheet + buyer awareness funnel + voice-vs-anxiety tone rule)*
- `skills/taste-skill/references/copy-moves.md` *(138 lines — hero category formulas, verb-led mechanism steps, anti-pillar About rules)*
- `skills/taste-skill/references/copy-registers.md` *(154 lines — 5+ distinct brand voice registers so sites don't sound identical)*
- `skills/taste-skill/references/copy.md` *(193 lines — 5 hard copy rules + strict anti-fabrication/no-fake-proof rules; trim `.example`/tasteskill-kit footer lines)*

### Harvest Snippets Only (Merge into Final Consolidated UI/Landing Skill)
- From `SKILL.md` (5 lines): *No captions under visuals; never fade-in every card/section on scroll; show real product UI (e.g., actual workflow/diff/table) in software heroes rather than abstract blobs; never invent testimonials/stats/logos/default cast names; verb+object CTAs (never "Learn more"/"Explore").*

### Drop / Ignore
- `skills/taste-skill/SKILL.md` (verbatim), `assets/` (485 vanilla HTML/CSS/WebGL kit files), `scripts/{consistency,gate,shoot,perf,start,photos,icons,moments,effects}.mjs` & `*.template.html` (coupled to `system.css` static HTML kit + Claude `Stop` hook), `library/{palettes,type}.json` (superseded by pruned `07` `ui-ux-pro-max`), the 17 layout/visual/effects `references/*.md` files, and `install.sh`.
