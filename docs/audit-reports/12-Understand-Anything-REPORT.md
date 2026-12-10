# Technical Audit: `Egonex-AI/Understand-Anything` (`v2.9.8`)

## 1. Executive Summary
- **Version & Stack:** `v2.9.8` (MIT; `packages/mcp` `v2.9.7`). Node.js `>=22` + `pnpm >=10` monorepo + **Python 3** (5 graph-merge/parser scripts) + `web-tree-sitter` (WASM, 14 languages) + `Fuse.js` + `graphology` (Louvain) + React 19 / React Flow / Tailwind v4 dashboard + `@modelcontextprotocol/sdk` stdio MCP server.
- **Scale Breakdown:** 514 non-binary files / 132,915 lines total — **Agent prompts/skills/hooks:** 9 `SKILL.md` (1,755L, ≈323 always-on `<skills>` tokens if all installed) + 12 agents (2,454L) + 4 hooks (282L) + 32 lang/framework/locale addendums (≈1,450L); **Core engine/scripts/MCP:** `packages/core` (15,895L) + pipeline scripts (≈9,300L) + `src/` builders (711L) + `packages/mcp` (910L); **Web UI/Viewer:** `packages/dashboard` (18,121L) + `packages/viewer` (501L); remaining ≈81k lines are vendored Dart/Swift WASM grammars (63.9kL), docs (33.7kL), tests (16kL), homepage (2.7kL).
- **Core Mechanism:** Hybrid **deterministic `web-tree-sitter` AST extraction + heavy multi-agent LLM enrichment** (6+ subagents across 7 phases writing `.ua/knowledge-graph.json`, tours, and `code-lessons.json`), with AST-fingerprint incremental updates and a token-gated local React Flow dashboard.
- **Verdict for Your Stack:** **DO NOT install into Antigravity's daily coding workflow.** It is a **9/10 human visual onboarding/learning dashboard** (great for brownfield handoffs or client demos), but a **net-negative token sink (3/10) for active 15–50+ file ERP development**—initial indexing burns ≈250k–500k+ LLM tokens, `install.ps1` has 2 broken Antigravity paths, and every `SKILL.md` is packed with POSIX Bash + Python calls. Park completely off-path for occasional brownfield visualization only.

---

## 2. Architecture & Antigravity 2.0 Portability

### Native Antigravity / Gemini Support
- **Manifests:** Ships `.claude-plugin/`, `.cursor-plugin/`, and `.copilot-plugin/` only — **no `.antigravity-plugin/`, root `plugin.json`, or `gemini-extension.json`**.
- **Broken Antigravity Installer (`install.ps1` L36):** Maps `antigravity` to `$HOME\.gemini\antigravity\skills` with `Style = 'folder'` (junctioning `skills/understand-anything/understand/SKILL.md`). Both are broken for Antigravity 2.0, which discovers skills 1 level deep at `~/.gemini/config/skills/<skill-name>/SKILL.md`. Also, `install.ps1` never runs `pnpm install && pnpm -r build` (required before any script or MCP tool works).
- **Claude/Devin Coupling:** `hooks/hooks.json` uses `${CLAUDE_PLUGIN_ROOT}` and matcher `^(Bash|exec)$` (misses Antigravity's `run_command`); all `SKILL.md` files use Claude Code tool names (`Grep`, `Read`, `Bash`, `$ARGUMENTS`, `Agent`).
- **MCP Server (`packages/mcp`):** Standard stdio JSON-RPC server exposing 6 **read-only** query tools (`understand_status`, `understand_search`, `understand_explain`, `understand_diff`, `understand_onboard`, `understand_dashboard`). Works cleanly with Antigravity `mcp_config.json` once built, **but cannot build/update graphs** (still requires running the LLM `/understand` pipeline).

### How Graph Building Actually Works (AST vs. LLM & Incrementality)
- **NOT Pure AST — Heavy 7-Phase Multi-Agent LLM Pipeline:**
  - *Deterministic layer (`web-tree-sitter` WASM):* `scan-project.mjs`, `extract-import-map.mjs`, `extract-structure.mjs`, and `build-fingerprints.mjs` extract file inventory, resolved imports, functions/classes/exports/call graphs, and structural AST fingerprints.
  - *LLM layer (the bulk of runtime & cost):* `/understand` dispatches **up to 6 distinct LLM subagent roles**: (1) `project-scanner` (`SKILL.md` L946 notes Phase 1 alone costs **≈157k tokens / ≈158s**!), (2) `file-analyzer` (up to **5 concurrent subagents**, 20–30 files/batch, reading extracted structure/source to write summaries, tags, complexity, semantic edges), (3) `assemble-reviewer` (whole-graph LLM review on full runs), (4) `architecture-analyzer` + `container-namer` (fed ALL file nodes + ALL edges), (5) `tour-builder` + `code-lesson-writer` (batches of ≤12 files), and (6) optional `--review` `graph-reviewer`.
- **Incremental Updates (`prepare-incremental.mjs` + `change-classifier.ts`):** Genuinely well-engineered 4-tier AST-fingerprint gate on `git diff --name-status -z`:
  - `SKIP`: cosmetic/non-structural edits → **0 LLM tokens**.
  - `PARTIAL_UPDATE`: 1–10 structurally changed files, same top-level directories → re-dispatches `file-analyzer` only for changed files, deterministic merge + symbol-loss check (`validate-incremental-symbols.mjs`, 1 auto-retry), skips architecture/tour/lessons.
  - `ARCHITECTURE_UPDATE`: `>10` structural files **or any new/deleted top-level directory** → reruns `file-analyzer` + `architecture-analyzer` + `tour-builder` + `code-lesson-writer`.
  - `FULL_UPDATE`: `>30` structural files **or `>50%` of total files** → full 7-phase rebuild.

### Windows (`pwsh`) Compatibility
- **Good:** `packages/core` uses **`web-tree-sitter` (WASM)** instead of native C++ bindings (avoids `node-gyp` failures on Windows), `prepare-incremental.mjs` normalizes `\` → `/` and uses NUL-delimited `git -z`, and `packages/mcp` + `packages/viewer` are pure Node ESM.
- **Broken / High Friction on Native `pwsh`:**
  1. **Every `SKILL.md` embeds raw POSIX Bash** (`COMMON_DIR=$(...)`, `if [ -d ... ]; then`, `realpath`/`readlink -f`, `find -maxdepth 2`, `date +%s`, `cat << 'ENDJSON'`, `node - <<'NODE'`, `mv`, `rm -rf`). On native Windows `pwsh`, the agent must manually translate every phase block or shell out to Git Bash.
  2. **Hard Python 3 Dependency:** Core merge (`merge-batch-graphs.py`, 1,396L), subdomain merge, domain scan, and knowledge-wiki scripts invoke `python` / `python3` directly.
  3. **Install Build Footprint:** Root `package.json` `onlyBuiltDependencies` lists `sharp` + 12 `tree-sitter-*` packages alongside `pnpm >=10` and `Node >=22`.

### Adaptation Effort: **High** (for full pipeline on Antigravity Windows) / **Low** (for standalone `packages/viewer` + `packages/mcp` on an existing graph)
- Full native Antigravity Windows porting requires: fixing `install.ps1` target to `~/.gemini/config/skills/` (`per-skill`), building the `pnpm` workspace, rewriting all POSIX Bash blocks in `SKILL.md` for `pwsh` (or wrapping in Node), ensuring `python` is on PATH, and mapping the 12 `agents/*.md` files to `invoke_subagent` calls.

---

## 3. Complete Skill, Agent, Command & Tool Inventory

| Name & File Path | Lines | Trigger / Runtime | Exact Core Mechanism, Inputs & Outputs | Dependencies / Lock-in |
|---|---:|---|---|---|
| `understand` (`skills/understand/SKILL.md` + 15 `.mjs`/`.py` helpers + 32 lang/fw/locale addendums) | 1,024 (+8,619) | `/understand [path] [--full\|--auto-update\|--review\|--language\|--exclude]` | 7-phase orchestrator: worktree redirect → `.understandignore` → Phase 1 scan (`scan-project.mjs` + `project-scanner`) → Phase 1.5 Louvain/semantic batching (`compute-batches.mjs`) → Phase 2 parallel `file-analyzer` (5 concurrent) + `merge-batch-graphs.py` + `validate-incremental-symbols.mjs` → Phase 3 `assemble-reviewer` → Phase 4/4.5 layers/containers → Phase 5 `tour-builder` + `normalize-tour.mjs` + `code-lesson-writer` → Phase 6 inline Node validate (or `--review`) → Phase 7 save `.ua/knowledge-graph.json`, `code-lessons.json`, `fingerprints.json`, `meta.json` + auto-launch dashboard. | Heavy POSIX Bash, Python 3, Node ≥22, `pnpm` build, 6+ subagent dispatches. |
| `understand-dashboard` (`skills/understand-dashboard/SKILL.md`) | 162 | `/understand-dashboard [path]` | Resolves plugin root, tries prebuilt `npx understand-anything-viewer.tgz` fast path (downloads from GitHub Releases) or falls back to `vite --host 127.0.0.1`, prints token-gated `http://127.0.0.1:<port>?token=<hex>`. | POSIX Bash resolution; Node ≥18 for viewer. |
| `understand-chat` (`skills/understand-chat/SKILL.md` + `src/context-builder.ts`) | 70 (+147) | `/understand-chat [query]` | Checks git freshness (`-- .`), tells agent to `Grep` `.ua/knowledge-graph.json` for matching names/summaries/tags + 1-hop edges + layers, answers from subgraph. (`src/` uses `Fuse.js` + 1-hop expansion for MCP.) | POSIX freshness snippet; requires existing graph. |
| `understand-diff` (`skills/understand-diff/SKILL.md` + `src/diff-analyzer.ts`) | 85 (+198) | `/understand-diff` | Reads `git diff --name-only`, checks freshness, maps changed files → nodes + `contains` children → **1-hop** affected neighbors & layers → risk heuristics (`complex`, >1 layer, >5 affected), writes `.ua/diff-overlay.json`. | POSIX Bash; 1-hop only; stale if graph lags. |
| `understand-explain` (`skills/understand-explain/SKILL.md` + `src/explain-builder.ts`) | 73 (+196) | `/understand-explain [file[:fn]]` | Greps target node + 1-hop incoming/outgoing edges + layer from graph JSON, then reads actual source file to explain role, connections, data flow. | POSIX Bash; requires existing graph. |
| `understand-onboard` (`skills/understand-onboard/SKILL.md` + `src/onboard-builder.ts`) | 70 (+124) | `/understand-onboard` | Reads metadata, layers, tour, file-level nodes & complexity hotspots from graph JSON; outputs markdown guide, offers saving to `docs/UA_ONBOARDING.md`. | POSIX Bash; requires existing graph. |
| `understand-domain` (`skills/understand-domain/SKILL.md` + `extract-domain-context.py`) | 165 (+435) | `/understand-domain [--full]` | Derives business domains/flows/steps from existing graph OR runs `extract-domain-context.py` (entry points + signatures) → dispatches `domain-analyzer` → writes `.ua/domain-graph.json` + launches dashboard. | POSIX Bash + Python 3 + subagent. |
| `understand-figma` (`skills/understand-figma/SKILL.md` + `figma-scan.mjs`, `figma-merge.mjs`) | 69 (+148) | `/understand-figma <url-or-key>` | Fetches Figma REST API via `FIGMA_TOKEN`, batches ≈15 nodes to 5 concurrent `design-analyzer` agents, merges `kind: "design"` graph. | Outbound `api.figma.com` + `FIGMA_TOKEN` + POSIX Bash. |
| `understand-knowledge` (`skills/understand-knowledge/SKILL.md` + 2 `.py` scripts) | 137 (+989) | `/understand-knowledge [wiki-dir]` | Parses Karpathy-pattern LLM wiki (`index.md` + `[[wikilinks]]`) via Python → dispatches 3 concurrent `article-analyzer` agents for implicit entities/claims → `merge-knowledge-graph.py` → force-directed graph. | Python 3 (`python3`) + POSIX Bash + subagents. |
| **12 Subagent Prompts** (`agents/*.md`) | 2,454 | Dispatched by skills | `project-scanner` (250L), `file-analyzer` (529L), `assemble-reviewer` (96L), `architecture-analyzer` (481L), `container-namer` (43L), `tour-builder` (335L), `code-lesson-writer` (113L), `graph-reviewer` (240L), `domain-analyzer` (124L), `design-analyzer` (51L), `article-analyzer` (92L), `knowledge-graph-guide` (100L). | `file-analyzer` uses POSIX `cat << 'ENDJSON'` + `test -s`. |
| **Auto-Update Hooks** (`hooks/hooks.json`, `post-tool-use-auto-update.mjs`, `session-start-stale-check.mjs`, `auto-update-prompt.md`) | 282 | `PostToolUse` on `git commit/merge/rebase` + `SessionStart` | When `config.autoUpdate === true`, forces agent to run incremental pipeline **without asking confirmation** on every commit or stale session start. | Claude Code / Devin only (`CLAUDE_PLUGIN_ROOT`, `^(Bash|exec)$`). |
| **MCP Server** (`packages/mcp/bin/understand-anything-mcp.mjs` + `lib/`) | 910 | Stdio JSON-RPC (`node ...`) | Exposes 6 read-only tools: `understand_status`, `understand_search`, `understand_explain`, `understand_diff`, `understand_onboard`, `understand_dashboard`. | Pure Node ≥22 ESM; requires built `core`/`skill`/`viewer`. |
| **Core Engine** (`packages/core/src/`) | 15,895 | Imported by scripts/MCP/UI | `web-tree-sitter` WASM parser (14 langs), `SearchEngine` (`Fuse.js` OR-token fuzzy search), `fingerprint.ts`, `change-classifier.ts`, Zod graph schema, `persistence`, `figma` parser, Louvain clustering. | Pure Node/TS + WASM (browser-safe subpaths). |
| **Dashboard & Viewer** (`packages/dashboard` + `packages/viewer`) | 18,622 | Local HTTP (`127.0.0.1` + `?token=`) | Interactive React Flow graph, layer/domain/diff overlays, Persona UI (junior/PM/power), Prism code viewer (allowlisted ≤1MB), right-hand `code-lessons.json` line-highlight panel. | Viewer needs Node ≥18 only; read-only local server. |

---

## 4. Deep-Dive on Token ROI, ERP Scaling & Comparison vs. Existing Tools

### A. Token Cost vs. Token Savings (Why It Explodes Token Spend on Active ERPs)
- **Upfront Indexing Cost on a 50-File ERP (≈10k LOC):**
  - Phase 1 `project-scanner` alone is cited in `SKILL.md` L946 as **≈157k tokens / ≈158s** when run! Add 2–3 `file-analyzer` batches (529L system prompt + extracted AST + neighborMap + JSON output per batch ≈ 60–120k), `assemble-reviewer` (30–50k), `architecture-analyzer` (30–50k), `tour-builder` (25–40k), and `code-lesson-writer` (30–60k) → **≈300k–500k+ tokens upfront**.
  - **The Paradox:** The *entire raw source code* of a 50-file ERP is only ≈80k–100k tokens. You spend 3×–5× the entire repo's token size just to generate lossy natural-language JSON summaries of it.
- **Ongoing Drift & Re-Index Tax:** While `SKIP` (0 tokens) and `PARTIAL_UPDATE` (1–10 files) are well designed, an actively built ERP constantly adds new module folders (`src/modules/invoices`, `src/modules/payroll`) or refactors >10 files in a sprint — triggering `ARCHITECTURE_UPDATE` (rerunning architecture + tour + code lessons) or `FULL_UPDATE` (>50% of a 25–40 file app).
- **Query Savings Reality:** Each `understand_search`/`diff` query returns ≈1.5k–4k tokens of summary markdown. To recoup a 350k-token build + periodic `ARCHITECTURE_UPDATE`s, you would need **100–200+ read-only architecture queries on a frozen codebase** — which almost never happens while actively vibecoding a greenfield/evolving ERP.

### B. Agent Utility vs. Human Onboarding Utility
- **Human Learning & Client Visualization (9/10):** This is where Understand-Anything genuinely shines. If you inherit a 300-file messy brownfield ERP, want to visually verify your own growing system's domain flows (`understand-domain`), or want to walk a client/new dev through guided tours + highlighted code lessons via `understand-anything-viewer.tgz`, it is awesome.
- **Active Coding-Agent Editing Safety (3/10):** Weak for preventing real cross-module breakages:
  1. `diff-analyzer.ts` (L53–72) only walks **1-hop** neighbors — it misses 2-hop/3-hop transitive ripple effects (e.g., changing a Prisma schema → repository → service → API route → React hook).
  2. `SearchEngine` (`search.ts` L14–47) is just `Fuse.js` OR-token fuzzy matching over LLM-written summaries (`threshold: 0.4`), which misses exact symbol call-sites and type signatures that live grep/TS compiler catch immediately.
  3. Because the graph snapshots a past commit, editing 3 files mid-feature immediately renders `.ua/knowledge-graph.json` stale until you pay to re-index.

### C. Head-to-Head vs. Your Locked-In Navigation & Architecture Stack

| Capability | `Understand-Anything` (`v2.9.8`) | Your Locked-In Stack (`Antigravity` + `01` + `06`) | Winner |
|---|---|---|---|
| **Finding symbols & call sites** | `Fuse.js` over LLM summaries (stale between commits; 300k+ upfront tokens) | Antigravity native `grep_search`/`find_by_name` + `research` subagent (`path:START-END — symbol — ≤6w`, 0 upfront cost, 100% live) | **Locked-in Stack** |
| **Fast repo export map** | `.ua/knowledge-graph.json` (needs Node + Python + 6 LLM agents) | `06` `ponytail-map.js` (111L zero-dep Node, <1s, 0 LLM tokens, always fresh) | **Locked-in Stack** |
| **Preventing cross-module ERP coupling** | Passive visualization (`architecture-analyzer` + 1-hop `diff-analyzer`) | `01` `setup-ts-deep-modules` (`dependency-cruiser` hard build gate) + `domain-modeling` (`GLOSSARY-MAP.md`) + `10` `CONSTRAINTS.md` | **Locked-in Stack** |
| **Interactive visual onboarding / tours** | React Flow graph, layer/domain/diff views, guided tours, `code-lessons.json`, standalone viewer | `01` `improve-codebase-architecture` (static HTML report only) | **`Understand-Anything`** (human visual UX) |

---

## 5. Bloat, Overlap & Risk Warnings
- **Auto-Update Silent Token Bomb:** Never enable `--auto-update` (`hooks/`). `post-tool-use-auto-update.mjs` and `session-start-stale-check.mjs` explicitly command the agent: *"Do not ask the user for confirmation — just do it"* on every `git commit` or stale session start, silently triggering multi-agent LLM rebuilds.
- **9-Skill `<skills>` Tax + Generic Trigger Overlap:** Linking all 9 skills adds ≈323 always-on tokens to `<skills>` with broad trigger descriptions (`understand-chat`: *"ask questions about a codebase"*; `understand-diff`: *"analyze git diffs or PRs"*; `understand-explain`: *"explain a file/function"*) that can hijack normal Antigravity code-reading/review tasks and demand a `.ua/knowledge-graph.json` that doesn't exist.
- **Staleness & Repo Bloat Risk:** Committing `.ua/*.json` (often multi-MB; README suggests `git-lfs` at 10MB+) pollutes PR diffs unless disciplined; gitignoring it means teammates/fresh clones must re-pay the 300k–500k token index cost.
- **Security / Supply-Chain Notes:** `understand-dashboard` fast-path runs `npx --yes https://github.com/.../understand-anything-viewer.tgz` (remote tarball execution); `understand-figma` sends outbound requests with `FIGMA_TOKEN`; the local viewer itself has good security hygiene (`127.0.0.1` bind, one-time `?token=`, graph-derived path allowlist, ≤1MB file cap). Note also the cute prompt-injection Easter egg in `README.md` L436–449 (`__wawawa__` PR detector).

---

## 6. Preliminary Recommendation for My Stack

### Must-Keep Files / Components
- **None.** Nothing in `12-Understand-Anything` fills any of your remaining open gaps (**Gap #1 Multi-tenant RBAC/ABAC**, **remaining ≈15% of Gap #2 ERP data-grid ergonomics**, **remaining ≈35% of Gap #3 Next.js App Router/RSC perf**, **Gap #4 Lean cross-session memory**), and its daily coding-agent navigation is outperformed on freshness, accuracy, and token ROI by your existing stack (`research` subagent + `ponytail-map.js` + `dependency-cruiser`).

### Optional / Situational Use (Keep Out of Always-On Antigravity Discovery)
- **Standalone Brownfield / Milestone Visualization Only:** Keep this repo cloned offline outside `~/.gemini/config/skills/`. If you ever inherit a large unfamiliar codebase (150+ files) or want a visual interactive map/tour for a finished ERP milestone or client walkthrough:
  - Run the pipeline once manually on demand (or point `understand-anything-viewer` at a committed `.ua/` graph: `packages/viewer/bin/viewer.mjs`).
  - If you ever analyze a Karpathy-style markdown wiki, `skills/understand-knowledge/` (`parse-knowledge-base.py` + `merge-knowledge-graph.py`) is a neat standalone visualizer.
  - If you *do* generate a graph for a huge brownfield repo, wire **`packages/mcp/bin/understand-anything-mcp.mjs`** temporarily in project-local MCP config instead of installing the 9 Bash-heavy `SKILL.md` files.

### Drop / Ignore
- **Drop `install.ps1` (`antigravity` target is broken for Antigravity 2.0).**
- **Drop all 9 `skills/understand*/SKILL.md` from global `~/.gemini/config/skills/`** (prevents ≈323t description overhead, generic trigger hijacking on normal diffs/explanations, and POSIX Bash/Python friction on Windows `pwsh`).
- **Drop `hooks/`** (Claude/Devin-only and silent auto-update token-burn hazard).
- **Drop all 12 `agents/*.md`** (only needed inside `/understand`'s expensive multi-agent batch pipeline).
