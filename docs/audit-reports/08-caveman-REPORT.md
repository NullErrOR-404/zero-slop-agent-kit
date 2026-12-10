# Technical Audit: `JuliusBrussee/caveman` (`08-caveman`)

## 1. Executive Summary
- **Version & Scale:** **v5.1.0** (Apache 2.0 across the entire repo since v3.0.0; `LICENSING.md`). Massive **≈500k-line Go + TS + Python monorepo**: **22 skills** (`skills/`: 6,578 lines), `src/` hooks/rules/MCP-shrink (**6,764 lines**), `installer/` (**5,000 lines**), plus Go runtime stack (`engine/` 80.9k, `proxy/` 146k, `mcp/` 11.4k, `mem/` 3.7k, `shrink/` 1.7k, `browse/` 3.5k, `packages/` 134.2k).
- **What It Actually Ships:** Two distinct halves — (1) **Output-brevity skills** (`caveman`, `ultracave`, `megacave`, `cavecrew`, `caveman-commit`, `caveman-review`, `caveman-compress`) + 6 mini engineering workflow skills (`native-core.md`, `lean-build`, etc.) + 5 Caveman Cloud telemetry skills; (2) **Real input-compression infrastructure** (`caveman-proxy`, `caveman-mcp`, `caveman-shrink`, `cavemem`).
- **Brutal Eval Reality (`evals/measure.py` + `docs/HONEST-NUMBERS.md`):** Plain `"Answer concisely."` already cuts output **−38%** vs. baseline; loading the 89-line `caveman` skill on top adds only **+3% median** (`ultracave`: +35%, `megacave`: +9%), and external A/Bs show output is ≈0.3% of agent spend — full caveman skill often nets **±0% to net-negative** due to injected input overhead!
- **Verdict for Your Stack:** **Do NOT install the full caveman suite.** Steal 3 tiny high-leverage patterns instead: (1) a **2-line concise-reply + bounded-tool-status rule** in your global `GEMINI.md` (captures the 38% win at ≈40 tokens, keeping plain English for a vibecoder), (2) **`cavecrew-investigator` / `caveman-explore` compressed `path:line` subagent output contract** (cuts real main-context input bloat 3×), and (3) keep `caveman-shrink` (`npx caveman-shrink`) on standby if you ever mount bloated third-party MCP servers.

---

## 2. Architecture & Antigravity 2.0 Portability

### Native Antigravity / Gemini Support
- **Antigravity CLI (`agy`):** Explicitly supported by `installer/install.js --only antigravity-cli` (verified in `tests/installer/antigravity-cli.test.mjs`). Stages a plugin with `plugin.json`, 9 skills (`caveman`, `ultracave`, `megacave`, `caveman-commit`, `caveman-review`, `caveman-help`, `caveman-stats`, `caveman-compress`, `cavecrew`), and `rules/AGENTS.md` (copy of `src/rules/caveman-activate.md`, 20 lines / ≈328 tok), then invokes `agy plugin install`.
- **Gemini CLI:** `gemini-extension.json` points `contextFileName` → `GEMINI.md` (6 `@./skills/*/SKILL.md` imports totaling ≈5,189 tok if loaded always-on!).
- **Hook Limitation on Antigravity 2.0:** Antigravity does **not** run Claude Code `SessionStart`/`SubagentStart`/`UserPromptSubmit`/`SessionEnd` hooks (`src/hooks/*.js`). Mode tracking (`/caveman status`), auto-statuslines, and `/caveman-stats` transcript parsing do not work on Antigravity; `caveman-proxy` (base-URL swap) cannot intercept Antigravity's managed LLM calls either.

### Token Math (Cost vs. Real Savings)
| Mechanism | Always-On Input Cost | What It Compresses | Net Effect for Your Stack |
|---|--:|---|---|
| `skills/caveman/SKILL.md` (89 lines) | ≈1,170 tok | Output prose only (0% input) | **Poor ROI:** only +3% median output cut over `"Answer concisely."` (`evals/measure.py`). |
| `src/rules/caveman-activate.md` (20 lines) | ≈328 tok | Output prose only | Still **2× heavier** than your Karpathy core for minimal gain over 2-line conciseness. |
| `skills/ultracave/SKILL.md` (63 lines) | ≈628 tok | Output prose (+35% over terse) | Real output cut, **bad UX** for vibecoder decisions (fragments). |
| `cavecrew-investigator` / `caveman-explore` | 0 tok (subagent) | **Main-context input** (subagent results) | **High ROI:** replaces ≈2k-tok prose exploration replies with `path:line` tables. |
| `caveman-shrink` (MCP stdio proxy) | 0 tok | **Input** (`tools/list` descriptions) | **High ROI** if wrapping verbose 30+ tool MCP servers; unneeded for lean MCPs. |
| `caveman-compress` (`compress.py`) | 0 tok (CLI) | **Input** (`.md` memory/rules: −33.2%) | **Unneeded / risky** on an already-trimmed ≈275-tok global rule. |
| `caveman-proxy` (`proxy/` + `engine/`) | 0 tok (external) | **Input** (history, `trim2`, `pixel`, TOON) | **Incompatible** with Antigravity 2.0's managed backend (BYOK CLI agents only). |

### Windows (`pwsh`) Compatibility Audit
- **Strong Windows engineering overall:** Ships native `install.ps1`, `src/hooks/caveman-statusline.ps1`, `src/hooks/{install,uninstall}.ps1`, `tests/installer/windows-source-install.test.mjs`, `mcp-shrink-windows.test.mjs`, and `scripts/test-windows-compat.mjs`.
- **Specific Windows details:**
  - `skills/caveman-compress/scripts/compress.py` & `cli.py`: pure Python 3 stdlib, uses `msvcrt` locking on Windows, stores backups in `%LOCALAPPDATA%\caveman-compress\backups\`, and reconfigures `stdout`/`stderr` to UTF-8 (`errors="replace"`) to prevent `cp1252` emoji crashes. **Gotcha:** `SKILL.md:29` writes `python3 -m scripts` (needs `uv run python` on Windows `pwsh`), and calls external providers (`claude` CLI, `ANTHROPIC_API_KEY`, `codex`, `opencode`, `openai-compat`).
  - `.claude-plugin/plugin.json` hooks use POSIX `command -v node` + `sed` (`Git Bash` syntax) — irrelevant on Antigravity since hooks don't run anyway.
  - `caveman-shrink` / `caveman-mcp` / `cavemem`: prebuilt Windows Go binaries auto-downloaded & SHA-256 checksum-verified by `npx` launcher into `~/.caveman/bin` (plus pure-Node `src/mcp-servers/caveman-shrink/`).

### Adaptation Effort: **Low**
Do not run `caveman-install` (it dumps 9 skills + 328-tok always-on caveman voice). Copy zero runtime binaries unless you want `caveman-shrink`; instead paste 2–3 lines into global `GEMINI.md` and adopt the `path:line` subagent output contract.

---

## 3. Complete Skill, Hook & Script Inventory

| Name & File Path | Lines | Invocation | Exact Core Mechanism, Modes & Concrete Rules | Dependencies / Lock-in |
|---|--:|---|---|---|
| `src/rules/caveman-activate.md` | 20 (≈328 tok) | Always-on (Antigravity/Cursor) | 9 compressed rules (answer first, kill ceremony, short word, articles optional, ASD-STE100 ≤20-word floor, payload verbatim, bounded tool status, user's language, never perform caveman) + Auto-Clarity bypass list. | None (Markdown). |
| `skills/caveman/SKILL.md` | 89 (≈1,170 tok) | Session / On-demand | Full caveman voice + persistence + 7 Auto-Clarity triggers (security, irreversible ops, step order, user confused, persisted artifacts, harness status, **questions/options to user**) + 4-item Pre-send check. | Hooks needed for `/caveman status` tracking. |
| `skills/ultracave/SKILL.md` | 63 (≈628 tok) | Explicit `/ultracave` | Grammar stripped (`disable-model-invocation: true`): fragments, 1-word replies, each fact once, 1-line-in/1-line-out tool runs; keeps Auto-Clarity & negation floor. | None. |
| `skills/megacave/SKILL.md` | 65 (≈714 tok) | Explicit `/megacave` | Classical Chinese (`文言文`) register (`disable-model-invocation: true`); own prose admits *"Token savings are small and noisy; never claim them."* | None (gimmick/niche). |
| `skills/caveman-compress/` (`SKILL.md` + 7 `.py` scripts) | 114 + 2,242 `.py` | On-demand CLI | Compresses `.md`/`.txt` files via LLM (`claude`/`anthropic`/`codex`/`opencode`/`openai-compat`), strips/restores YAML frontmatter, hard-refuses `.env`/secrets + 10 credential regexes, validates URLs/paths/code-blocks/numbers (`validate.py`), retries 2×, keeps out-of-tree backup. | Python 3 stdlib + external LLM CLI/API key. |
| `skills/caveman-commit/SKILL.md` | 63 (≈593 tok) | On-demand | Terse Conventional Commits (`≤50` subj, hard cap 72, no AI attribution, why-over-what); Auto-Clarity mandates body for breaking/security/migration/revert commits. Output-only (no `git commit`). | None. |
| `skills/caveman-review/SKILL.md` | 53 (≈642 tok) | On-demand | One-line PR comments (`file:L42: 🔴 bug: <problem>. <fix>.`), 4 tiers (`🔴`/`🟡`/`🔵`/`❓`), drops throat-clearing; Auto-Clarity drops terse for CVE security/arch/onboarding. | None. |
| `skills/cavecrew/SKILL.md` + `agents/cavecrew-{investigator,builder,reviewer}.md` | 85 + 149 | Subagent pattern | 3 ultracave subagent contracts to shrink main-context injection: `investigator` (`path:line — symbol — ≤6w`), `builder` (≤2 files, refuses `too-big.`), `reviewer` (1-line findings + totals). | Claude `agents/` format (easily adapted to Antigravity subagent prompts). |
| `skills/caveman-explore/SKILL.md` | 45 (≈504 tok) | Subagent (`context: fork`) | `FastContext` parallel read-only explorer (`Glob`+`Grep`+`Read` fan-out) returning **only** `path:START-END  reason` lines or `no relevant locations found`. | Claude frontmatter (`model: haiku`, `context: fork`). |
| `skills/native/native-core.md` + 6 mini skills (`investigate-first`, `lean-build`, `migration`, `safe-refactor`, `surgical-patch`, `verify-and-stop`) | 16 + 99 | Core rule + On-demand | Architecture-first simplicity kernel (*"Optimize total system complexity, clarity, and ownership—not lines or files changed"*) + 6 ultra-lean 16–18-line task discipline cards (expand-migrate-verify-contract, etc.). | None (pure Markdown; hidden gems!). |
| `skills/caveman-learn/SKILL.md` | 176 (≈2,879 tok) | On-demand | Consent-gated workflow acting on `caveman learn report --json` token sinks (heavy `CLAUDE.md`, `cavemem` offload, skill holdout A/B, memory doctor). | Requires `@caveman-ai/cli` + `cavemem`. |
| `skills/caveman-{discover,evidence-review,manage,optimize,setup}/SKILL.md` | 702 total | On-demand | 5 operator skills for **Caveman Cloud** (commercial hosted LLM spend observability & experiment gateway). | Caveman Cloud + `caveman` CLI/MCP. |
| `skills/caveman-{help,stats}/SKILL.md` | 62 + 17 | On-demand | Mode cheat-sheet & Claude Code session-log stats viewer (`caveman-stats.js`). | Claude Code transcripts. |
| `src/hooks/*.js` + `*.{sh,ps1}` + `hooks/hooks-cursor.json` | 3,900+ | Host hooks | Claude/Codex/Cursor/OpenCode SessionStart, SubagentStart, UserPromptSubmit, SessionEnd stats, statusline (`[CAVEMAN]`). | **Locked** to Claude/Codex/Cursor/OpenCode. |
| `src/mcp-servers/caveman-shrink/` + `shrink/` | 1,128 JS + 1,720 Go | Stdio MCP proxy / CLI | Intercepts MCP `tools/list` (and `prompts/list`, `resources/list`), shrinks prose `description` fields while keeping schemas/`tools/call` untouched; reversible via `~/.caveman/ccr.db`. | Node (`npx caveman-shrink`) or signed Go binary. |
| `mcp/` (`caveman-mcp`) + `mem/` (`cavemem`) | 11.4k + 3.7k Go | Stdio MCP / CLI | Local-only Go compression MCP (5 tools: compress/retrieve/stats/TOON) and SQLite+BM25 agent memory (`remember`/`recall` ≤2k tok/`supersede`/`history`). | Signed Go binaries (`npx -y caveman-mcp`). |
| `proxy/` + `engine/` + `browse/` + `extension/` + `packages/` | ≈368k Go/TS | Proxy / SDK / Browser | Base-URL HTTP reverse proxy (`127.0.0.1:8787`), `trim2` ML line trimmer, `pixel` history-to-PNG encoder, chromedp browser, Chrome ext, JS/Py middleware SDKs. | BYOK proxy / Go runtime (not usable with Antigravity's managed backend). |

---

## 4. Deep-Dive on Token Efficiency, Reasoning Safety & Vibecoder Clarity

### A. Output Compression (`caveman` / `ultracave` / `megacave`)
- **Thoughtful Safety Rails (Credit Where Due):** Unlike naive "be brief" hacks, Caveman v5 explicitly enforces **ASD-STE100** clarity floor (≤20 words/sentence, active voice, one term per thing, never drop `not`/`never`/`no`/`only`/`except`), verbatim payload/comments, and **7 Auto-Clarity bypasses** (`skills/caveman/SKILL.md:72-82`): plain prose for (1) security warnings, (2) irreversible confirmations, (3) step order a fragment could scramble, (4) user confused, (5) anything persisted outside chat, (6) harness status, and **(7) questions/options asked to the user**.
- **Why It Still Loses for a Vibecoder:**
  1. **Negligible gain over plain conciseness:** Caveman's own `evals/measure.py` proves plain `"Answer concisely."` gets **−38%** output tokens, while 89 lines of `caveman` (≈1,170 input tokens!) add just **+3% median**!
  2. **Vibecoder comprehension tax:** `ultracave` (*"Inline object prop, new ref, re-render. `useMemo`."*) achieves +35% over terse, **but** forces a vibecoder to decode telegraphic fragments on architectural/RBAC/UX trade-offs — causing follow-up clarification turns that *increase* total input tokens!
  3. **No fidelity proof committed:** `evals/README.md:191-193` explicitly warns *"No fidelity snapshot is committed yet... publish no quality-equivalence claim."*

### B. Input / File / Memory Compression (`caveman-compress` & `cavemem`)
- **`caveman-compress`:** Genuinely well-engineered (1,331-line `compress.py` + 563-line `validate.py`, refuses secrets/credentials, protects code blocks/frontmatter/numbers/URLs, backs up out-of-tree). **However:** (1) it saves ≈33% on bloated prose docs, whereas your always-on global rule is already hand-trimmed to ≈275 tokens — compressing it further risks breaking subtle carve-outs (e.g., RBAC/deep-module exceptions) for <90 tokens saved; (2) it transmits the entire file to an external LLM CLI/API (`claude`/`openai-compat`).
- **`cavemem` / `caveman-shrink`:** `caveman-shrink` is the one genuinely clean input-side win on Antigravity (compresses verbose third-party MCP `tools/list` descriptions at zero code/prompt risk, with `tools/call` untouched).

### C. Overlaps & Conflicts with Repos #1–#7
- **vs. `ponytail-review` / `ponytail-audit`:** `caveman-review` (`L42: 🔴 bug: user can be null...`) is strictly **worse for a vibecoder** than `ponytail-audit`'s 4-part plain-English cards (`What this is` / `Problem` / `Fix` / `If we skip it`) and Matt's two-axis `code-review` (which checks spec compliance + Fowler smells). Drop `caveman-review`.
- **vs. `grilling` & `wait-what`:** Active `caveman`/`ultracave` voice fights nuanced design interviews (Auto-Clarity #7 tries to bypass for questions, creating constant mode-switching friction).
- **vs. `writing-for-agents` & ≈275-tok Global Rule:** Adding `caveman-activate.md` (+328 tok) would **more than double** your always-on rule budget for ≈3% extra output savings.
- **Hidden Gem Check (`skills/native/native-core.md`):** Its line *"Optimize total system complexity, clarity, and ownership—not lines or files changed. Coherent wider change beats cramped patch, duplicated guard, or misplaced logic"* directly reconciles Ponytail's "shortest diff" rule with Matt's `setup-ts-deep-modules`!

---

## 5. Bloat, Overlap & Risk Warnings
- **Net-Negative Token Trap:** Confirmed by Caveman's own `docs/HONEST-NUMBERS.md` (LemonCrow: +0.06% total cost; edubraqd: output = 0.3% of spend; Cursor #550: 4.3M vs. 1M tokens from retries/re-injection). Output brevity rules do not fix input-dominated agent bills.
- **Monorepo Dead Weight:** ≈98% of the 500k-line repo is Go proxy/engine/pixel/Cloud/browser/multi-host installer infrastructure unusable or redundant in Antigravity 2.0.
- **Gimmick & Cloud Noise:** `megacave` (Classical Chinese, explicitly *"small and noisy"*), 5 Caveman Cloud skills (`discover`, `evidence-review`, `manage`, `optimize`, `setup`), `caveman-stats` (Claude transcripts only), and `caveman-help`.
- **Duplicate Workflow Skills:** The 6 mini workflow skills (`investigate-first`, `lean-build`, `migration`, `safe-refactor`, `surgical-patch`, `verify-and-stop`) overlap your locked-in Superpowers/Matt stack (`diagnosing-bugs`, `database-migrations`, `verification-before-completion`).

---

## 6. Preliminary Recommendation for My Stack

### Must-Keep Files (Zero Full Skills — Pattern-Steal Only!)
- **None of the caveman voice skills should be installed always-on.** Instead, steal **3 surgical, zero-bloat patterns** (≈60 tokens total):
  1. **Add 2 lines to your global `GEMINI.md` (≈45 tok)** (from `skills/caveman/SKILL.md` rules 1, 2, 7 & Auto-Clarity):
     - *"Answer first, concisely, zero filler/pleasantries/recaps; no narration between routine tool calls (1 line before multi-step work, 1 line on phase change/result). Always use clear plain English for architecture/UX trade-offs, security warnings, confirmations, and questions."*
  2. **Add 1 line to your global `GEMINI.md` (≈25 tok)** (from `skills/native/native-core.md:10` to patch Ponytail's greenfield shortest-diff bias):
     - *"Optimize total system complexity and clear ownership over minimal line count; never use a cramped local patch where a coherent module boundary belongs."*
  3. **Adopt the subagent `path:line` return contract** (from `skills/caveman-explore/SKILL.md` & `agents/cavecrew-investigator.md`) in your read-only `research` subagent prompts (`"Return only path:START-END — symbol — ≤6 word note; no prose"`) to slash main-context input tokens ≈3× without hurting user-facing clarity.

### Optional / Situational Files (Cold Archive)
- `skills/caveman-commit/SKILL.md` *(63 lines — crisp Conventional Commits rule with security/migration body Auto-Clarity; handy on-demand if you don't already have a commit skill)*
- `npx caveman-shrink` (`src/mcp-servers/caveman-shrink/` or `shrink/`) *(keep in mind as a zero-prompt-cost stdio wrapper ONLY if you later attach a bloated 30+ tool MCP server)*
- `skills/native/native-core.md` + `skills/migration/SKILL.md` *(16–17 lines each — compact expand-migrate-verify-contract checklist reference)*

### Drop / Ignore
- `skills/caveman/SKILL.md`, `skills/ultracave/SKILL.md`, `skills/megacave/SKILL.md`, `src/rules/caveman-activate.md` *(poor token ROI vs. 2-line conciseness; degrades vibecoder clarity; `megacave` is a gimmick)*
- `skills/caveman-review/SKILL.md` *(strictly inferior to `ponytail-audit` + Matt's two-axis `code-review`)*
- `skills/caveman-compress/` *(unneeded on an already-lean ≈275-tok rule; sends files to external LLM; risks subtle rule distortion)*
- `skills/caveman-{discover,evidence-review,manage,optimize,setup,learn,help,stats}/` *(Caveman Cloud / Claude transcript lock-in)*
- `src/hooks/`, `installer/`, `proxy/`, `engine/`, `mem/`, `mcp/`, `browse/`, `extension/`, `packages/`, `supabase/` *(Claude/BYOK proxy/monorepo infrastructure incompatible with or overkill for Antigravity 2.0)*.
