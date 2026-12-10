# Technical Audit: `anthropics/skills` (`05-anthropics-skills`)

## 1. Executive Summary
- **Scale & Structure:** **19 skills** under `skills/` totaling **4,083 lines** across `SKILL.md` files, **61,093 core lines** (incl. companion `.md`, scripts, templates), and **126,406 total text lines** when including 3× duplicated OOXML `.xsd` bundles (59,190 lines) and `LICENSE.txt`/OFL files (6,123 lines); 56 binary files (54 fonts, 1 PDF, 1 `.tar.gz`).
- **License & Packaging:** 18/19 skills are **Apache 2.0** (including `docx`, `pdf`, `pptx`, `xlsx`, previously source-available); `doc-coauthoring` omits `LICENSE.txt`. `.claude-plugin/marketplace.json` groups them into 5 plugins (`document-skills`, `example-skills`, `claude-api`, `academy-guide`, `discernment-nudge`).
- **Usefulness for Your Stack (ERP/CRM/Web on Windows + Antigravity 2.0):** **Low overall hit rate, high value in 2 surgical pockets.** Over 50% of the repo is `claude-api` (31,018 lines), and most runnable scripts target Linux/macOS containers or `claude -p`.
- **Keep:** `mcp-builder` (TS SDK v2 + FastMCP guides) and selective portable parts of `skill-creator` (`quick_validate.py` + blind eval subagent rubrics); harvest anti-slop/UX-copy snippets from `frontend-design` and `docx-js`/`openpyxl` export gotchas into cold archive.

---

## 2. Architecture & Antigravity 2.0 Portability

### Agent Skills Standard (`spec/` & `template/`)
- `spec/agent-skills-spec.md` is now a 3-line stub redirecting to `https://agentskills.io/specification`; `template/SKILL.md` defines only `name` + `description`.
- Actual enforced frontmatter schema is codified in `skill-creator/scripts/quick_validate.py`: allowed keys `{name, description, license, allowed-tools, metadata, compatibility}`; `name` kebab-case ≤ 64 chars; `description` ≤ 1,024 chars (no `<`/`>`); `compatibility` ≤ 500 chars.
- **Progressive disclosure standard** (directly matches your strict token budget): Tier 1 metadata (≈100 words always loaded) → Tier 2 `SKILL.md` (<500 lines on trigger) → Tier 3 `references/`/`scripts/`/`assets/` on demand.

### Windows (`pwsh`) & Runtime Lock-in Audit
| Category | Affected Skills & Files | Concrete Failure Mode on Native Windows / Antigravity 2.0 |
|---|---|---|
| **Bash / POSIX Scripts** | `web-artifacts-builder/scripts/{init,bundle}-artifact.sh`; shell steps in `docx`, `pptx`, `skill-creator` | Requires Bash (`sed -i`, `tar`, `du`, `zip -XrDy`, `rm -f`, `grep`, `nohup ... &`, `kill $PID`, macOS `open /tmp/...`). Fails natively in `pwsh`. |
| **Windows Pipe / Process Bugs** | `skill-creator/scripts/run_eval.py:108`; `webapp-testing/scripts/with_server.py:69-99` | `select.select([process.stdout])` raises `WinError 10038` (pipes aren't sockets on Windows). `with_server.py` uses `Popen(..., shell=True)` + `terminate()`, killing `cmd.exe` while orphaning Node/Vite child servers. |
| **Office / Native Binaries** | `docx`, `pptx`, `xlsx`, `pdf` (`scripts/office/soffice.py`, `recalc.py`, `FORMS.md`) | Expects LibreOffice `soffice` on `PATH`, Poppler (`pdftoppm`, `pdftotext`, `pdfimages`), `pandoc`, `qpdf`, `pdftk`, Tesseract, ImageMagick `magick`, plus pip/npm libs (`openpyxl`, `reportlab`, `pypdf`, `pdfplumber`, `python-pptx`, `lxml`, `defusedxml`, `docx`, `pptxgenjs`, `sharp`). `soffice.py` sets Linux `SAL_USE_VCLPLUGIN=svp` and compiles a Linux ELF `LD_PRELOAD` shim via `gcc -ldl` if `AF_UNIX` fails. |
| **Claude CLI / SDK / Container Lock-in** | `claude-api`, `academy-guide`, `skill-creator` (`run_eval.py`, `run_loop.py`, `improve_description.py`), `mcp-builder/scripts/evaluation.py`, `webapp-testing/examples/`, `algorithmic-art`, `web-artifacts-builder` | `run_eval.py` writes `.claude/commands/*.md` and runs `claude -p --output-format stream-json`; `improve_description.py` calls `claude -p`; `mcp-builder/scripts/evaluation.py` hardcodes `anthropic` SDK + stale `claude-3-7-sonnet-20250219`; `webapp-testing/examples/` writes to `/mnt/user-data/outputs/` (Claude.ai container); `algorithmic-art` & `web-artifacts-builder` bake Anthropic branding/single-HTML Claude.ai artifact bundling. |

### Adaptation Effort (Kept / Optional Skills)
- **Low:** `mcp-builder` (keep `SKILL.md` + `reference/{mcp_best_practices,node_mcp_server_v2,python_mcp_server}.md`; drop `evaluation.py`), `skill-creator` portable subset (`quick_validate.py` + `agents/*.md` + `eval-viewer/`), `frontend-design` (pure markdown, zero deps), `doc-coauthoring` (swap `create_file`/`str_replace`/Claude.ai mentions to Antigravity tools/subagents).
- **Medium:** `docx` / `xlsx` / `pdf` / `pptx` if used purely as **in-app ERP export gotcha references** (`docx-js`, `openpyxl`, `pdf-lib`, `pptxgenjs`).
- **High:** Running the full `docx`/`pptx`/`xlsx` local visual-QA/recalc pipelines on native Windows (install LibreOffice + Poppler + Pandoc on `PATH`, replace `zip`/`rm`/`grep` with Python/pwsh, bypass `soffice.py` shim).

---

## 3. Complete Skill Inventory (`skills/` — All 19 Skills)

| Skill Name & Path | Lines (`SKILL.md` + Companion/Scripts) | Runtime Dependencies | Exact Core Mechanism & Concrete Rules | Overlaps Repos #1–#4 or Fills Gap? |
|---|---|---|---|---|
| `academy-guide` (`skills/academy-guide/`) | 147 (0 extra) | Web fetch (`academy.claude.com/assets/data/catalog.json`) | Fetches live JSON catalog (checks `staleAfter`/30d), appends ≤2 Claude Academy course/tutorial links only on learning intent; never hallucinates slugs; treats catalog as untrusted data. | **Dead weight** — Claude product onboarding only. |
| `algorithmic-art` (`skills/algorithmic-art/`) | 405 (+822: `viewer.html`, `generator_template.js`) | Browser + p5.js CDN | 2-step flow: write 4–6 paragraph generative manifesto (`.md`), then fork fixed Anthropic-branded `viewer.html` (Poppins/Lora, seed nav, sliders, PNG export) with inline seeded p5.js sketch. | **Dead weight** — generative art toy, hardcoded Anthropic UI. |
| `brand-guidelines` (`skills/brand-guidelines/`) | 73 (0 extra) | System fonts (Poppins/Lora), `python-pptx` | Hardcodes Anthropic corporate palette (`#141413`, `#faf9f5`, `#d97757`, `#6a9bcc`, `#788c5d`) + Poppins 24pt+ headings / Lora body (Arial/Georgia fallbacks). | **Dead weight** — Anthropic internal brand kit. |
| `canvas-design` (`skills/canvas-design/`) | 130 (+54 `.ttf` fonts + OFL) | Unspecified PDF/PNG renderer + bundled fonts | 2-step poster/art workflow: write visual manifesto → render 90% visual / 10% clinical-type single-page `.pdf`/`.png` using `./canvas-fonts`, then mandatory second refinement pass. | **Drop** — static poster art, irrelevant to web/ERP engineering. |
| `claude-api` (`skills/claude-api/`) | 640 (+25,505 `.md`, +4,873 `.py`/`.mjs`) | Anthropic SDKs (7 langs) + `ant` CLI + Node/Python | Massive Anthropic API/Managed Agents manual (10 subcommands: `migrate`, `prompt-audit`, `harness-audit`, `cost-optimize`, `latency-optimize`, `build-eval`, `hillclimb`, etc.); defaults to `claude-opus-5-5`, adaptive thinking, Managed Agents. | **Drop / Risk** — Anthropic-only; aggressive trigger hijacks generic LLM tasks. |
| `discernment-nudge` (`skills/discernment-nudge/`) | 209 (0 extra) | None (pure prompt) | Appends 2–3 specific, first-person follow-up questions (`A few things worth a second look:`) ≤120 chars once per chat after consequential advice/estimates; explicitly skips executable code & reviews. | **Overlap/Mismatch** — consumer AI literacy; Karpathy + `grilling` cover engineering rigor. |
| `doc-coauthoring` (`skills/doc-coauthoring/`) | 375 (0 extra) | Optional MCP connectors + subagents | 3-stage doc loop: (1) Context dump + 5–10 clarifying Qs → (2) Section-by-section 5–20 brainstorm options, keep/cut curation, surgical edits → (3) Fresh-subagent Reader Testing for blind spots. | **Partial overlap** (`grilling`/`writing-plans`); Stage 3 Reader Testing is a neat pattern. |
| `docx` (`skills/docx/`) | 92 (+4,395 `.py`/`.xml`, +19,730 `.xsd`) | Node (`docx`), Python (`defusedxml`, `lxml`), `pandoc`, LibreOffice, Poppler, `zip` | Create via `docx-js` (DXA dual widths, `ShadingType.CLEAR`, `PositionalTab`, `HeadingLevel`); edit via unpack→`merge_runs.py`→XML edit→`comment.py`→rezip→`validate.py` (XSD + `--author` redline check)→PDF/JPG visual QA. | **Fills niche gap** — `docx-js` gotchas useful for TS/Node ERP quotes/contracts. |
| `frontend-design` (`skills/frontend-design/`) | 71 (0 extra) | None (pure prompt) | Studio design-lead brief: 5 named AI-slop tells (incl. Claude cream/terracotta), 2-pass token/ASCII-wireframe plan + brief critique before code, <80ch prose, 1 orchestrated motion moment, crisp UX microcopy rules. | **Overlaps ECC UI/UX Hold** — shorter & sharper anti-slop + copy rules; harvest, don't duplicate. |
| `internal-comms` (`skills/internal-comms/`) | 32 (+158: 4 `examples/*.md`) | Optional Slack/Drive/Email connectors | Router loading 4 rigid templates: 3P updates (Progress/Plans/Problems, 1–3 sentences each), company newsletters, FAQs, general comms. | **Drop** — corporate comms boilerplate. |
| `mcp-builder` (`skills/mcp-builder/`) | 252 (+3,289 `.md`, +548 `.py`/`.xml`) | Node 20+ (`@modelcontextprotocol/server` v2, Zod 4) or Python (`FastMCP`), `anthropic` (eval only) | 4-phase MCP guide: naming (`{svc}_{act}_{res}`), annotations, pagination + `CHARACTER_LIMIT` halving, TS SDK v2 per-request factory + `requireBearerAuth` + `smoke.ts` self-check, 10-Q XML eval design. | **Fills genuine gap** — best-in-class MCP server reference (TS v2 + Python). |
| `pdf` (`skills/pdf/`) | 314 (+907 `FORMS.md`/`REFERENCE.md`, +588 `.py`) | Python (`pypdf`, `pdfplumber`, `reportlab`, `pypdfium2`, `pdf2image`, `pytesseract`), Node (`pdf-lib`, `pdfjs-dist`), Poppler, `qpdf`, `pdftk`, ImageMagick | Snippets for merge/split/OCR/tables/ReportLab (`<sub>`/`<super>` gotcha) + 2-path PDF form-filling pipeline (AcroForm JSON vs. `extract_form_structure.py`/zoom-crop→`check_bounding_boxes.py`→FreeText annotations). | **Fills niche gap** (cold archive) — useful for PDF ingestion/form filling; overkill for HTML→PDF ERP invoices. |
| `pptx` (`skills/pptx/`) | 271 (+4,888 `.py`/`.js`, +19,730 `.xsd`) | Node (`pptxgenjs`, `react-icons`, `sharp`), Python (`python-pptx`, `Pillow`, `defusedxml`, `lxml`), LibreOffice, Poppler, `zip` | `pptxgenjs` corruption footguns (no `#` hex, no shared mutated options, combo axis IDs, stacked `dataLabelPosition`), structured theme/layout workflow (`apply_theme.js`), XML template editing (`add_slide.py`, `clean.py`), XSD + visual QA. | **Cold archive** — strong only if building programmatic client pitch decks. |
| `skill-creator` (`skills/skill-creator/`) | 485 (+1,129 `.md`, +3,840 `.py`/`.html`) | Python (`pyyaml`, stdlib viewer) + **Claude Code CLI** (`claude -p`) for trigger loop | Full skill authoring + parallel with/without-skill evals, blind A/B comparator/grader/analyzer subagents, local HTML review UI (`generate_review.py`), spec linter (`quick_validate.py`), and `claude -p` train/test description optimizer. | **Overlaps Matt + Superpowers** — keep `quick_validate.py` + `agents/*.md`; drop Claude-locked trigger runner. |
| `slack-gif-creator` (`skills/slack-gif-creator/`) | 254 (+819: `core/*.py`) | Python (`pillow`, `imageio`, `numpy`) | Procedural PIL GIF builder (`GIFBuilder`, easing curves, `frame_composer`, Slack size/FPS/color `validators.py` for 128×128 emoji & 480×480 message GIFs). | **Drop** — zero relevance to ERPs/CRMs/web apps. |
| `theme-factory` (`skills/theme-factory/`) | 59 (+190: 10 `themes/*.md`, +1 PDF) | None (uses Linux `DejaVu Sans` fonts) | 10 preset hex/font slide themes shown via `theme-showcase.pdf` for user selection + custom theme generator. | **Drop** — generic slide palettes; conflicts with intentional design. |
| `web-artifacts-builder` (`skills/web-artifacts-builder/`) | 74 (+376 `.sh`, +`shadcn-components.tar.gz`) | **Bash**, Node 18+, `pnpm`, Vite, Tailwind 3.4.1, Parcel, `html-inline` | Scaffolds React 18 + Tailwind v3 + 40 shadcn/ui components from tarball (`init-artifact.sh`), then bundles everything into one `bundle.html` (`bundle-artifact.sh`) for Claude.ai artifacts. | **Drop** — outdated Tailwind v3 + Bash-only + Claude.ai single-HTML container hack. |
| `webapp-testing` (`skills/webapp-testing/`) | 96 (+214 `.py`) | Python (`playwright` sync API) | Decision tree (static HTML vs. dynamic `networkidle` recon-then-action) + `with_server.py` multi-server launcher + 3 tiny examples writing to `/mnt/user-data/outputs/`. | **Drop** — thin Python wrapper; superseded by Antigravity browser subagent + Repo #19 (`microsoft/playwright`). |
| `xlsx` (`skills/xlsx/`) | 104 (+4,469 `.py`, +19,730 `.xsd`) | Python (`openpyxl`, `pandas`, `markitdown`, `lxml`), LibreOffice (`soffice`) | Formula-first spreadsheets, `recalc.py` (LibreOffice StarBasic macro injecting cached `<v>` values + JSON error scan), Excel-2007/`_xlfn.` formula compatibility rules (bans `XLOOKUP`/`FILTER`), `openpyxl` gotchas, Wall St. financial color/format standards. | **Fills niche gap** (cold archive) — `openpyxl` + formula compatibility rules directly prevent broken ERP Excel exports. |

---

## 4. Targeted Head-to-Head Comparisons & Hidden Gems

1. **`frontend-design` vs. ECC's UI/UX Hold Bucket**
   - **What's actually inside (71 lines):** A crisp studio-lead brief with (a) 5 calibrated AI-slop tells (specifically calling out Anthropic's own `#F4F1EA` cream + `#D97757` terracotta tell, dark+acid-green, broadsheet hairlines, identical SaaS cards, and ALL-CAPS eyebrows / `A · B · C` / `→` chrome), (b) a mandatory 2-pass workflow (write 4–6 hex palette + type roles + ASCII wireframes, critique against generic defaults *before* coding), (c) typography/motion restraint (<80ch lines, 1 orchestrated motion moment, Chanel "remove one accessory"), and (d) an unusually sharp 10-line UX microcopy section ("Save changes" not "Submit", button verb = toast verb, non-apologetic errors that state fix, empty states as action invitations).
   - **Verdict:** Adds **no** deep human-psychology/cognitive-load frameworks (no Hick/Fitts/Gestalt/task-flow analysis) and overlaps ECC's `frontend-design-direction` & `rules/web/design-quality.md`. Do **not** install verbatim; harvest its 5-tell calibration list + 10-line microcopy rules when consolidating your final UI/UX skill.

2. **`pdf` / `xlsx` / `docx` / `pptx` for Business ERPs & CRMs**
   - **Verdict:** **90% local agent Office-manipulation machinery, 10% pure gold for in-app ERP exports.** The bundled `scripts/office/` validation/LibreOffice/Poppler pipelines are designed for an AI agent editing uploaded local files, not a Next.js/FastAPI production server.
   - **What IS genuinely useful for ERP/CRM code:**
     - `docx/SKILL.md` lines 19–35 (`docx-js` gotchas): DXA dual cell/column widths (so Google Docs doesn't break), `ShadingType.CLEAR`, `PositionalTab`, `HeadingLevel`, `PageBreak` inside `Paragraph` — directly prevents bugs in TypeScript/Node quote/contract `.docx` exports.
     - `xlsx/SKILL.md` lines 60–100 (`openpyxl` & formula rules): banning dynamic-array functions (`XLOOKUP`/`FILTER`/`UNIQUE` break without Excel spill metadata), `_xlfn.` prefixes for `IFS`/`MAXIFS`/`TEXTJOIN`, `data_only=True` trap, explicit `number_format`, and chart `.overlay = False` — directly prevents corrupted FastAPI Excel financial exports.
     - `pdf`: For ERP invoices/statements, HTML→PDF (Playwright/React-PDF) beats raw `reportlab`/`pdf-lib` coordinate drawing. Keep `pdf` only in cold archive for PDF ingestion (`pdfplumber` tables) or filling government/client PDF forms (`FORMS.md`).

3. **`mcp-builder`**
   - **Verdict:** **Hidden gem — sharpest engineering skill in the entire repo.** `reference/node_mcp_server_v2.md` (747 lines) is production-grade: explicitly separates MCP TS SDK **v2** (`@modelcontextprotocol/server`) from legacy v1 (`@modelcontextprotocol/sdk`), requires Zod `^4.2.0` (`zod/v4`), catches the subtle concurrency crash of returning a shared `McpServer` from `createServer()` (`-32603`), shows `createMcpExpressApp()` Host/Origin DNS rebinding protection + `requireBearerAuth` with `expectedResource`, `AbortSignal.any([ctx.mcpReq.signal, AbortSignal.timeout(30_000)])`, `CHARACTER_LIMIT` halving that keeps `next_offset` & `structuredContent` consistent, and includes a runnable `smoke.ts` verification script. `python_mcp_server.md` (`FastMCP` + Pydantic `extra='forbid'`) is also clean. **Cut** `node_mcp_server.md` (v1) and `scripts/evaluation.py` (Anthropic-only, stale `claude-3-7-sonnet-20250219`).

4. **`skill-creator` vs. Matt's `writing-for-agents` + Superpowers' `writing-skills`**
   - **Prose:** Overlaps Matt + Superpowers (progressive disclosure <500 lines, imperative phrasing, explain "why" over ALL-CAPS MUSTs). Note one philosophical friction: Anthropic recommends slightly "pushy" descriptions to fight undertriggering, whereas Superpowers enforces strict trigger-only descriptions to avoid overtriggering/token bloat.
   - **Real value-add (portable):** (1) `scripts/quick_validate.py` (103-line zero-lock-in frontmatter spec validator), (2) `agents/grader.md` (checks implicit claims + critiques weak assertions), `agents/comparator.md` (blind A/B content+structure rubric), `agents/analyzer.md` (post-hoc transcript diffing + benchmark anomaly notes) — all 3 work cleanly with Antigravity subagents, (3) `eval-viewer/generate_review.py` + `viewer.html` (stdlib-only human review UI with `--static` mode).
   - **Locked/broken:** `run_eval.py`, `run_loop.py`, `improve_description.py` are unusable on Antigravity/Windows (`claude -p` + `.claude/commands/` + POSIX `select.select()` pipe crash).

5. **`webapp-testing` vs. Upcoming Repo #19 (`microsoft/playwright`)**
   - **Verdict:** **Skip completely.** It's a 96-line prompt + a 106-line `with_server.py` (which leaks server processes on Windows due to `shell=True`) + 3 toy Python sync Playwright scripts with hardcoded `/mnt/user-data/outputs/` paths. Offers nothing over Antigravity's built-in browser subagent and will be dwarfed by `microsoft/playwright` (TypeScript-native, trace viewer, locators, fixtures).

6. **`discernment-nudge` & `doc-coauthoring`**
   - **`discernment-nudge`:** **Not** an anti-sycophancy engineering skill. It literally says *"Skip it when... writing code they will run... or already asked you to check/review."* It's a consumer AI Fluency feature for health/finance/strategy chat. Redundant with your Karpathy rule + `grilling`; drop.
   - **`doc-coauthoring`:** Heavyweight (375 lines) and overlaps `grilling` + `writing-plans` for technical design, with Claude.ai artifact/connector boilerplate. **One hidden gem:** Stage 3 (**Fresh-Subagent Reader Testing** — spawn a zero-context subagent with only the draft + 5–10 predicted reader questions to catch hidden assumptions/ambiguity before sharing). Worth adopting for client ERP proposals/PRDs.

---

## 5. Bloat, Overlap & Risk Warnings
- **Extreme Token & Disk Bloat:** `claude-api` alone is **31,018 lines** (50.8% of core repo). `docx`, `pptx`, and `xlsx` each bundle an identical copy of `scripts/office/` (≈3,700 lines of Python + 19,730 lines of OOXML `.xsd` schemas = **59,190 lines of duplicated XSD**, including `pptx.py` validators sitting inside `xlsx/` and `docx/`!).
- **Aggressive Trigger-Hijack Risk (`claude-api`):** Its frontmatter instructs the agent to trigger whenever *"the task is LLM-shaped with provider unstated"* and forces `claude-opus-5-5` + Anthropic Managed Agents. Installing it in a multi-provider / Antigravity environment will actively sabotage Gemini/OpenAI/provider-neutral code.
- **Claude-Specific Dead Weight:** `claude-api`, `academy-guide`, `brand-guidelines`, `slack-gif-creator`, `algorithmic-art`, `web-artifacts-builder`, `internal-comms`, `theme-factory`, `canvas-design` (9 of 19 skills).
- **Windows Breakage Traps:** `select.select()` on pipes (`run_eval.py`), Linux `gcc`/`LD_PRELOAD` shim (`soffice.py`), `shell=True` orphan processes (`with_server.py`), Bash `.sh` scripts (`web-artifacts-builder`), `/mnt/user-data/outputs/` & `/tmp/` paths, and missing POSIX CLI tools (`zip`, `grep`, `nohup`, `open`, `pdftoppm`, `soffice`).

---

## 6. Preliminary Recommendation for Your Stack

### Must-Keep Files (Exact Relative Paths Inside `skills/`)
- **MCP Server Engineering (on-demand skill — fills a real gap):**
  - `skills/mcp-builder/SKILL.md` *(trim Phase 4 `evaluation.py` reference)*
  - `skills/mcp-builder/reference/mcp_best_practices.md`
  - `skills/mcp-builder/reference/node_mcp_server_v2.md`
  - `skills/mcp-builder/reference/python_mcp_server.md`
- **Skill Authoring & Eval Add-ons (pair with Matt + Superpowers):**
  - `skills/skill-creator/scripts/quick_validate.py` *(portable Agent Skills spec linter)*
  - `skills/skill-creator/agents/grader.md`, `skills/skill-creator/agents/comparator.md`, `skills/skill-creator/agents/analyzer.md` *(portable blind-eval subagent prompts)*
- **Cherry-Pick Snippets Only (merge into existing Hold/workflow skills, don't keep standalone):**
  - `skills/frontend-design/SKILL.md` *(5 AI-slop tells lines 38–44 + UX microcopy rules lines 61–71 → merge into UI/UX consolidation)*
  - `skills/doc-coauthoring/SKILL.md` *(Stage 3 Fresh-Subagent Reader Testing pattern lines 242–287)*

### Optional / Situational Files (Cold Archive — Pull Only When Needed)
- `skills/docx/SKILL.md` *(lines 19–35 `docx-js` gotchas when building TS/Node Word quote/contract exports)*
- `skills/xlsx/SKILL.md` *(lines 60–100 `openpyxl` + Excel formula/formatting gotchas when building FastAPI Excel reports)*
- `skills/pdf/SKILL.md`, `skills/pdf/FORMS.md`, `skills/pdf/REFERENCE.md`, `skills/pdf/scripts/*.py` *(only when a project requires PDF form-filling or `pdfplumber` table extraction)*
- `skills/pptx/SKILL.md` *(only if generating programmatic decks via `pptxgenjs`)*
- `skills/skill-creator/eval-viewer/{generate_review.py,viewer.html}` + `scripts/aggregate_benchmark.py` *(if running multi-trial human skill evals)*
- `skills/doc-coauthoring/SKILL.md` *(if co-authoring long client RFCs/proposals)*

### Drop / Ignore
- **Anthropic/Claude lock-in or consumer toys:** `claude-api`, `academy-guide`, `brand-guidelines`, `algorithmic-art`, `canvas-design`, `slack-gif-creator`, `theme-factory`, `internal-comms`, `discernment-nudge`.
- **Broken/superseded on Windows + Antigravity:** `web-artifacts-builder` (Bash + Tailwind v3 + Claude.ai HTML container), `webapp-testing` (thin Python Playwright + `/mnt/user-data/outputs/` + Windows orphan-process bug; wait for Repo #19), `mcp-builder/reference/node_mcp_server.md` (v1 legacy) & `mcp-builder/scripts/evaluation.py` (Anthropic-locked/stale model), `skill-creator/scripts/{run_eval,run_loop,improve_description}.py` (Claude CLI + Windows `select` crash), and the 3× duplicated `scripts/office/` XSD bundles in `docx`/`pptx`/`xlsx`.
