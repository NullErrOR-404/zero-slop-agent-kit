# Technical Audit: `ComposioHQ/awesome-claude-skills` (`13-awesome-claude-skills`)

## 1. Executive Summary
- **Scale:** **864 local `SKILL.md` directories** (`1,087` text files, `157,544` lines) + `connect-apps-plugin` + `README.md` (`164` catalog bullets: `63` external URLs, `101` local links of which **78 are broken**).
- **Composition:** **836 skills (96.8%)** are locked to Composio's cloud MCP (`Rube` / `connect.composio.dev`), **14 (1.6%)** are exact or stale copies of `05-anthropics-skills`, and only **14 (1.6%)** are standalone community skills.
- **Standalone Quality:** 12 of the 14 standalone skills are pure-prose "Lenny's Newsletter" prompt essays with zero scripts, rubrics, or tooling (several hallucinate scraping/upscaling/WHOIS capabilities); only `langsmith-fetch` and `video-downloader` wrap real CLIs.
- **Gap Coverage:** Fills **0 of 5** open gaps (no multi-tenant RBAC/ABAC, no dense ERP data-grid ergonomics, no Next.js RSC perf, no cross-session memory, no production ERP ops).
- **Verdict:** **DROP / IGNORE.** Zero Must-Keep assets for your Antigravity 2.0 Windows ERP/CRM stack; treat the repo strictly as a marketing funnel for Composio's MCP Gateway with a few outdated Anthropic mirrors.

---

## 2. Architecture & Antigravity 2.0 Portability
- **Structure & Runtime Dependencies:**
  - `composio-skills/` (**832 skills**, `80,483L`): Pure Markdown `SKILL.md` files with frontmatter `requires: mcp: [rube]`. **732/832** are byte-identical 91-line boilerplate shells calling `RUBE_SEARCH_TOOLS` → `RUBE_MANAGE_CONNECTIONS` → `RUBE_MULTI_EXECUTE_TOOL` against `https://rube.app/mcp`. The other **100** (e.g., `dynamics365-automation` 237L, `netsuite-automation` 231L, `xero-automation` 208L) hardcode Composio tool slugs (`NETSUITE_CREATE_SALES_ORDER`, etc.) but still require Composio's hosted Rube MCP + OAuth broker.
  - `connect/` (156L), `connect-apps/` (80L), `connect-apps-plugin/` (3 files): Composio onboarding/marketing wrappers. `connect-apps-plugin/commands/setup.md` uses Claude-only frontmatter (`allowed-tools: [Bash, Write, AskUserQuestion]`) and writes a plaintext `x-consumer-api-key` into `~/.mcp.json` (`https://connect.composio.dev/mcp`).
  - `document-skills/` + 10 Anthropic mirrors (`14` skills, `~69.8k` lines including massive OOXML `.xsd` schemas in `docx`/`pptx`): Python/Node/Bash scripts copied from `05-anthropics-skills`, many **stale** vs. `05` (e.g., `skill-creator` is 209L vs. `05`'s 485L; `artifacts-builder` uses legacy pre-`web-artifacts-builder` naming and POSIX `.sh` scripts).
  - `14` standalone skills: 13 are pure Markdown; only `video-downloader` ships a script (`scripts/download_video.py`, 145L).
- **Antigravity 2.0 & Windows (`pwsh`) Lock-In:**
  - **Zero Antigravity manifests** (no `.antigravity-plugin/`, no `AGENTS.md`); README mentions Antigravity once in marketing prose (`README.md` L36) while Getting Started only documents `~/.config/claude-code/skills/`.
  - **Broken manifests/links:** `composio-skills/.claude-plugin/marketplace.json` (`107` entries, `654L`) points to `./brand-guidelines` etc. from *inside* `composio-skills/` (broken paths), and all 78 Composio links in `README.md` L230–339 omit the `composio-skills/` prefix.
  - **Windows `pwsh` breakage:** `file-organizer` embeds macOS-only `find ... -exec md5 {} \;` and GNU-only `find -printf`; `invoice-organizer` uses POSIX `find`/`cp`/`mv`; `langsmith-fetch` uses `export`, `$(date +%Y%m%d-%H%M%S)`, `grep`, `~/.bashrc`; `developer-growth-analysis` reads Claude Code's `~/.claude/history.jsonl`; `video-downloader/scripts/download_video.py` defaults to Claude.ai's container path `/mnt/user-data/outputs` and runs `pip install --break-system-packages yt-dlp` (violating `uv` hygiene).
- **Adaptation Effort:** **N/A (Drop)** — **Low** if cherry-picking a single pure-Markdown prompt (none warrant keeping); **High** for `composio-skills/` (requires adopting Composio's cloud MCP) or broken POSIX/Claude.ai scripts.

---

## 3. Complete Skill Catalog Inventory
*All 864 local skills + 1 Claude plugin accounted for (`832` Composio SaaS wrappers grouped in row 1; all `32` other local skills + plugin listed individually).*

| Skill Name & Path | Approx. Lines (SKILL / Dir) | Runtime / Cloud Dependency | Exact What It Does (Specifics from `SKILL.md`) | Overlaps `01`–`12` or Fills a Gap? |
| :--- | :--- | :--- | :--- | :--- |
| `composio-skills/*-automation` (**832 dirs**) | 40–237L ea (avg 96.7L / **80,483L** tot) | **Composio Cloud (`Rube MCP`)** | 732 identical 91L boilerplate wrappers (`active-campaign-automation`, etc.) + 100 richer slug sheets (`dynamics365` 237L, `netsuite` 231L, `xero` 208L) calling `RUBE_SEARCH_TOOLS` / `RUBE_MULTI_EXECUTE_TOOL` on `https://rube.app/mcp`. | Cloud-locked SaaS wrappers; **no gap filled**. |
| `connect` (`connect/`) | 156L / 156L | **Composio Cloud** (`COMPOSIO_API_KEY`) | Marketing/setup guide for `@composio/core` & `pip install composio` Tool Router with UTM signup badge. | Cloud-locked ad; **drop**. |
| `connect-apps` (`connect-apps/`) | 80L / 80L | **Composio Cloud** (`composio-toolrouter`) | 3-step Claude `/plugin install composio-toolrouter` promo page. | Cloud-locked ad; **drop**. |
| `connect-apps-plugin` (`connect-apps-plugin/`) | 42L cmd / 97L | **Claude Code + Composio Cloud** | `.claude-plugin/plugin.json` + `/setup` command writing plaintext `x-consumer-api-key` to `~/.mcp.json`. | Claude-only + secret anti-pattern; **drop**. |
| `developer-growth-analysis` (`developer-growth-analysis/`) | 322L / 322L | **Claude Code + Rube MCP** | Reads `~/.claude/history.jsonl` (24–48h), extracts 3–5 skill gaps, searches HN & DMs report to Slack via `RUBE_*`. | Overlaps `01` `retro`; Claude/Rube-locked. |
| `skill-share` (`skill-share/`) | 80L / 80L | **Composio Cloud (`Rube MCP`)** | Claims to scaffold/validate/zip skills (no scripts bundled) and post announcements via `SLACK_SEND_MESSAGE` on Rube. | Overlaps `05` `skill-creator`; broken/Rube-locked. |
| `artifacts-builder` (`artifacts-builder/`) | 74L / 789L | **Stale Copy of `05`** (Bash `.sh`) | Legacy pre-`web-artifacts-builder` React/Tailwind/shadcn HTML bundler (`init-artifact.sh`, `bundle-artifact.sh`). | **Duplicate/stale** of `05`. |
| `brand-guidelines` (`brand-guidelines/`) | 73L / 275L | **Exact Copy of `05`** | Applies Anthropic's corporate palette (`#d97757`, etc.) and Poppins/Lora fonts. | **Exact duplicate** of `05`. |
| `canvas-design` (`canvas-design/`) | 130L / 2,844L (83f) | **Exact Copy of `05`** | Static PNG/PDF poster design philosophy + 80+ bundled font files. | **Exact duplicate** of `05`. |
| `document-skills/docx` | 197L / 24,674L (59f) | **Diverged Copy of `05`** (Python) | Word `.docx` OOXML redlining/editing + `pack.py`/`unpack.py`/`validate.py` + OOXML `.xsd` schemas. | **Duplicate** of `05` (`05` has newer 92L `SKILL.md`). |
| `document-skills/pdf` | 294L / 1,899L (12f) | **Stale Copy of `05`** (Python) | PDF extraction, merging, form-filling (`fill_fillable_fields.py`, bounding box checks). | **Stale duplicate** of `05` (314L in `05`). |
| `document-skills/pptx` | 484L / 26,452L (56f) | **Diverged Copy of `05`** (Py/JS) | PowerPoint OOXML + `html2pptx.js` + `inventory.py`/`thumbnail.py` + `.xsd` schemas. | **Duplicate** of `05`. |
| `document-skills/xlsx` | 289L / 497L (3f) | **Diverged Copy of `05`** (Python) | Spreadsheet creation/formulas + `recalc.py` (LibreOffice formula recalc). | **Duplicate** of `05`. |
| `internal-comms` (`internal-comms/`) | 32L / 392L (6f) | **Exact Copy of `05`** | Templates for 3P updates, newsletters, FAQs, general internal comms. | **Exact duplicate** of `05`. |
| `mcp-builder` (`mcp-builder/`) | 328L / 4,263L (10f) | **Diverged Copy of `05`** (Py) | FastMCP / TS MCP SDK guide + `connections.py`/`evaluation.py`. | **Duplicate** of locked-in `05` `mcp-builder`. |
| `skill-creator` (`skill-creator/`) | 209L / 889L (5f) | **Stale Copy of `05`** (Python) | Older skill authoring guide + `init_skill.py`/`package_skill.py`/`quick_validate.py`. | **Stale duplicate** (`05` has 485L version). |
| `slack-gif-creator` (`slack-gif-creator/`) | 646L / 6,671L (23f) | **Diverged Copy of `05`** (Python) | Pillow GIF composer/validators + 12 animation templates for Slack emojis. | **Duplicate** of `05`. |
| `template-skill` (`template-skill/`) | 6L / 6L | **Copy of `05` template** | Empty 6-line frontmatter stub (`Replace with description...`). | Boilerplate stub; **drop**. |
| `theme-factory` (`theme-factory/`) | 59L / 451L (13f) | **Exact Copy of `05`** | 10 preset color/font Markdown themes for slides/docs. | **Exact duplicate** of `05`; beaten by `07`/`11`. |
| `webapp-testing` (`webapp-testing/`) | 96L / 512L (6f) | **Exact Copy of `05`** (Python) | Playwright local testing + `with_server.py` helper + 3 tiny examples. | **Exact duplicate** of `05`. |
| `changelog-generator` (`changelog-generator/`) | 104L / 104L | **Standalone** (Markdown only) | Prompt telling agent to read git commits and output emoji sections (New Features/Improvements/Fixes). | Generic no-op; overlaps `10` `shipping-and-launch`. |
| `competitive-ads-extractor` (`competitive-ads-extractor/`) | 293L / 293L | **Standalone** (Markdown only) | Claims to scrape Facebook/LinkedIn Ad Library and save screenshots, then analyze themes — **no scraper/API**. | Fantasy prompt; irrelevant to stack. |
| `content-research-writer` (`content-research-writer/`) | 538L / 538L | **Standalone** (Markdown only) | Long-form blog/newsletter outlining, hook options, citation templates, and section feedback prompts. | Generic prose; beaten by `09` `landing-copy`. |
| `domain-name-brainstormer` (`domain-name-brainstormer/`) | 212L / 212L | **Standalone** (Markdown only) | Claims to brainstorm domains and check live TLD availability/pricing — **no WHOIS/RDAP tool**. | Fantasy prompt; fails no-op test. |
| `file-organizer` (`file-organizer/`) | 433L / 433L | **Standalone** (POSIX/macOS Bash) | Sorts `~/Downloads` or `~/Projects`, finds dupes via macOS `md5` + GNU `find -printf`, proposes folder tree. | Desktop chore; broken on Windows `pwsh`. |
| `image-enhancer` (`image-enhancer/`) | 99L / 99L | **Standalone** (Markdown only) | Claims to upscale blurry screenshots to 4K/retina — **zero scripts or imaging libraries named**. | Fantasy prompt; fails no-op test. |
| `invoice-organizer` (`invoice-organizer/`) | 446L / 446L | **Standalone** (POSIX Bash) | Scans local folder (`find`), renames PDFs/JPGs to `YYYY-MM-DD Vendor - Invoice - Desc.ext`, writes basic 7-col CSV. | Personal tax chore, **not ERP accounting**. |
| `langsmith-fetch` (`langsmith-fetch/`) | 485L / 485L | **Standalone** (`langsmith-fetch` CLI) | CLI flag cheatsheet (`traces`, `trace`, `threads`, `--format json/pretty/raw`) for debugging LangChain/LangGraph. | Stack mismatch (no LangChain); Bash-only. |
| `lead-research-assistant` (`lead-research-assistant/`) | 199L / 199L | **Standalone** (Markdown only) | Generic B2B ICP questionnaire, 1–10 fit score template, and cold outreach bullet outline. | Generic no-op; no CRM schema/API. |
| `meeting-insights-analyzer` (`meeting-insights-analyzer/`) | 327L / 327L | **Standalone** (Markdown only) | Scans local `.vtt`/`.srt`/`.txt` transcripts for conflict avoidance, filler words, and speaking ratios. | Soft-skills coaching; irrelevant to coding. |
| `raffle-winner-picker` (`raffle-winner-picker/`) | 159L / 159L | **Standalone** (Markdown only) | Claims "cryptographically secure" random selection from Google Sheets/CSV — **zero code/script**. | Toy prompt; fails no-op test. |
| `tailored-resume-generator` (`tailored-resume-generator/`) | 345L / 345L | **Standalone** (Markdown only) | Job-description keyword mapping and ATS resume formatting advice. | Job-hunting prompt; irrelevant. |
| `twitter-algorithm-optimizer` (`twitter-algorithm-optimizer/`) | 327L / 327L | **Standalone** (Markdown, AGPL-3.0) | Conceptual rewrite guide referencing 2023 X/Twitter OSS ranking names (`Real-graph`, `SimClusters`, `TwHIN`). | Outdated social copy; AGPL-3.0 license. |
| `video-downloader` (`video-downloader/`) | 99L / 244L (2f) | **Standalone** (Python + `yt-dlp`) | `download_video.py` wraps `yt-dlp` with `-q`/`-f`/`-a` flags, hardcoded to `/mnt/user-data/outputs`. | Utility script; Claude.ai path + `pip` break. |

---

## 4. Deep-Dive on Novel Non-Duplicate Skills & README Links
### A. Assessment of All 14 Standalone Skills Against Gaps #1–#5
- **Zero Engineering, Security, UX, Perf, or Memory Depth:** None of the 14 standalone skills address Gap #1 (multi-tenant RBAC/ABAC), Gap #2 (dense ERP grids), Gap #3 (Next.js App Router/RSC perf), or Gap #4 (cross-session memory).
- **Business/Operations Skills Fail the "No-Op" Test (Gap #5):**
  - `invoice-organizer` (446L) is personal receipt renaming for tax folders (`YYYY-MM-DD Vendor - Invoice - Desc.pdf` + a flat 7-column CSV). It contains **no** double-entry ledger concepts, multi-currency/tax-line validation, idempotent ingestion, or PDF/OCR script — just 300+ lines of padded example trees.
  - `lead-research-assistant` (199L) is a generic Markdown template ("Score 1–10, list decision maker, write conversation starters") with no enrichment pipeline, verification guardrails, or CRM data model.
  - `changelog-generator` (104L) has no conventional-commit parser, semver rules, or breaking-change checks; inferior to `10`'s `shipping-and-launch`.
  - `competitive-ads-extractor` (293L), `image-enhancer` (99L), `domain-name-brainstormer` (212L), and `raffle-winner-picker` (159L) are **"capability theater"**: they promise scraping ad libraries, 4K image upscaling, live domain availability/pricing, and cryptographic randomness with **zero accompanying scripts or tool instructions**, leaving the agent to improvise or fail.
- **Only 2 Real Tool Wrappers (Still Irrelevant):**
  - `langsmith-fetch` (485L) is a solid CLI reference *only* if you build LangChain/LangGraph agents traced in LangSmith Studio (not your FastAPI/Next.js stack).
  - `video-downloader` (244L) is a basic `yt-dlp` CLI wrapper with a broken Linux container default (`-o /mnt/user-data/outputs`) and an unsafe auto-installer (`pip install --break-system-packages yt-dlp`).

### B. Noteworthy External Links in `README.md` (Not Fetched — Worth Awareness Only)
Of the 63 external URLs, most are duplicates of `obra/superpowers` (already audited in `02`), `anthropics/skills` (`05`), or niche utilities. Only **4 external links** touch areas adjacent to your open gaps:
1. **`yvgude/lean-ctx`** (`README.md` L135): MCP server + context runtime claiming session caching and AST-aware compression (adjacent to Gap #4 / token budget).
2. **`omkamal/pypict-claude-skill`** (`README.md` L142): Pairwise Independent Combinatorial Testing (PICT) — genuinely useful technique for testing multi-role ERP **RBAC/ABAC permission matrices** without combinatorial explosion (adjacent to Gap #1).
3. **`avelikiy/great_cto`** (`README.md` L131): Claims a `security-officer` subagent + 13 compliance frameworks (GDPR/PCI-DSS/HIPAA/SOC2/ISO 27001), though likely a heavy Claude-Code multi-agent bundle.
4. **`sanjay3290/ai-skills/tree/main/skills/postgres`** (`README.md` L157): Read-only Postgres SQL execution skill with multi-connection defense-in-depth (adjacent to ERP DB operations).
*(None of the 63 links address dense ERP data-grid ergonomics or Next.js App Router/RSC performance.)*

---

## 5. Bloat, Overlap & Risk Warnings
- **Catastrophic `<skills>` Token Bomb:** Installing `composio-skills/` into `~/.gemini/config/skills/` would inject **832 skill descriptions (≈20k–30k tokens/turn)** into every single Antigravity prompt—destroying your ≈345-token lean rule discipline.
- **Composio / Rube Cloud Lock-In & Secret Hygiene Violation:** 836/864 skills route actions through Composio's external cloud (`rube.app/mcp` / `connect.composio.dev/mcp`). `connect-apps-plugin/commands/setup.md` explicitly instructs the agent to write plaintext API keys into `~/.mcp.json`.
- **Stale Fork Risk vs. `05-anthropics-skills`:** Keeping any of the 14 copied Anthropic skills from this repo risks overwriting newer `05` skills (e.g., `skill-creator` here is less than half the length of `05`'s current version, and `artifacts-builder` uses an outdated name).
- **Zero-Tool "Fantasy" Prompts & Broken Repo Hygiene:** 78 broken relative README links, broken `marketplace.json` paths, macOS/GNU `find` flag collisions (`file-organizer`), Claude.ai `/mnt/user-data/outputs` hardcoding (`video-downloader`), and an AGPL-3.0 license tag on `twitter-algorithm-optimizer`.

---

## 6. Preliminary Recommendation for My Stack
- **Must-Keep Files:** **None.** Zero files beat `01`–`12` or fill Gaps #1–#5.
- **Cold Archive / Reference Only:**
  - `langsmith-fetch/SKILL.md` — *only* if you ever adopt LangChain/LangGraph + LangSmith Studio (adapt Bash snippets to `pwsh` first).
  - External README pointer `omkamal/pypict-claude-skill` (PICT pairwise testing) — worth a future 5-minute check when building ERP RBAC permission-matrix test suites.
- **Drop / Ignore (Entire Repo):**
  - `composio-skills/` (832 skills), `connect/`, `connect-apps/`, `connect-apps-plugin/`, `developer-growth-analysis/`, `skill-share/` — Composio/Rube cloud lock-in, Claude Code coupling, massive token bloat.
  - All 14 `05-anthropics-skills` mirrors (`document-skills/*`, `mcp-builder`, `skill-creator`, `webapp-testing`, `artifacts-builder`, `brand-guidelines`, `canvas-design`, `internal-comms`, `slack-gif-creator`, `template-skill`, `theme-factory`) — already audited directly from canonical `05`.
  - All 12 remaining standalone prose skills + `video-downloader` — generic no-op essays, capability theater with no scripts, or broken Linux/macOS assumptions.
