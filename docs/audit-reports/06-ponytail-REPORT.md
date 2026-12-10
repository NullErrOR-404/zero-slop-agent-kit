# Technical Audit: `DietrichGebert/ponytail` (`06-ponytail`)

## 1. Executive Summary
- **Version & Scale:** **v5.3.3** (MIT). **6 skills** (`skills/*/SKILL.md`: **428 lines**, ≈5,401 tok), `AGENTS.md` (**32 lines**, ≈688 tok), `hooks/` (**2,914 lines**, incl. 1,403-line Claude-only `band/`), and `scripts/` (**523 lines**) — **3,897 lines** total across core skills, rules, hooks, and scripts (excl. host adapters, examples, tests, benchmarks).
- **Philosophy:** "Lazy senior dev mode" — solve the whole problem with the least new code via a 6-rung reuse ladder, caller-grepping, non-negotiable safety carve-outs, explicit `shortcut:` debt markers, and plain-English review/audit reports calibrated to expected load.
- **Benchmark Signal (`2026-10-07-agentic.md`, 39 tasks × 5 runs on Opus 5.5, FastAPI+React + surgical checks):** −53% LOC, −45% output tokens, −26% cost, −41% time, 97% hidden-check pass rate (vs. 96% baseline), 98% test presence on non-trivial logic (vs. 68%), though single-test mutation catch rate dropped 77% → 69%.
- **Overall Verdict for Your Stack:** **High-signal keeper (selective harvest, not wholesale install).** Keep `ponytail-review`, `ponytail-audit`, and `ponytail-debt` as on-demand skills; cherry-pick 4 concrete rules from `AGENTS.md` into your trimmed Karpathy rule; drop all hooks, Claude "band" telemetry, and duplicate `commands/*.toml`.

---

## 2. Architecture & Antigravity 2.0 Portability

### Packaging & Antigravity Support
- **Multi-host adapter architecture:** `skills/` is the portable core; thin adapters target 20+ hosts (Claude Code, Codex, OpenCode, Cursor, Windsurf, Cline, Copilot, Devin, Kimi, Qoder, Hermes, pi, Gemini CLI, and **Antigravity IDE + CLI**).
- **Antigravity IDE:** Reads `AGENTS.md` (or `.agents/rules/ponytail.md`) as always-on rules — instruction-tier only, no lifecycle hooks.
- **Antigravity CLI (`agy`):** Verified on CLI 1.3.3 via `plugin.json` + `skills/` + `commands/*.toml`. **Gotcha (`docs/agent-portability.md:33`):** `agy plugin install` installs all 6 `skills/` **and** converts all 6 `commands/*.toml` into skills too — creating 12 duplicate slash entries if installed wholesale! Copy only the selected `skills/<name>/SKILL.md` folders manually instead.
- **Gemini CLI:** `gemini-extension.json` maps `contextFileName` → `AGENTS.md` and auto-discovers `skills/` + `commands/*.toml`.

### Always-On vs. On-Demand Token Weight (≈4 chars/token)
| File | Mode | Lines | Est. Tokens | Notes |
|---|---|--:|--:|---|
| `AGENTS.md` / `.agents/rules/ponytail.md` | Always-on | 32 / 30 | ≈688 / ≈663 | **≈4.2× heavier** than your ≈165-tok trimmed Karpathy rule. |
| `skills/ponytail/SKILL.md` | Always-on / Session | 52 | ≈887 | Adds frontmatter + `lite|full|ultra` table over `AGENTS.md`. |
| `skills/ponytail-review/SKILL.md` | On-demand | 101 | ≈1,311 | Diff/PR review (zero always-on cost). |
| `skills/ponytail-audit/SKILL.md` | On-demand | 103 | ≈1,380 | Whole-repo audit (zero always-on cost). |
| `skills/ponytail-debt/SKILL.md` | On-demand | 44 | ≈453 | `shortcut:` comment ledger (zero always-on cost). |
| `skills/ponytail-gain/SKILL.md` | On-demand | 52 | ≈554 | Static ASCII benchmark scoreboard (marketing card). |
| `skills/ponytail-help/SKILL.md` | On-demand | 76 | ≈816 | CLI/hook command cheat sheet. |

### Platform & Windows (`pwsh`) Lock-in Audit
- **Good Windows Hygiene in Core Hooks:** Ships native `hooks/ponytail-statusline.ps1`, strips UTF-8 BOMs everywhere, resolves `%APPDATA%\ponytail\config.json`, includes `tests/hooks-windows.test.js`, and works around the Windows stdin-hang bug (`#443`/`#790`).
- **Claude Code Lock-in ("The Band" & Hooks):**
  - `hooks/claude-band.json` + `hooks/band/{register.tsx,board.ts,metrics.ts,logo.ts,types.d.ts}` (1,403 lines, ≈33.5k tok) imports `claude-code` (`atom`, `read`, `update`, `EngineInterface`), renders a TUI bar above Claude Code's prompt, logs CSVs to `~/.config/ponytail/band/<project>.csv` (+ optional HTTPS webhook), and calls POSIX `grep -F` on transcripts >4 MiB (`register.tsx:113-116`, fails back on Windows).
  - `hooks/ponytail-band-import.js` (278 lines) parses Claude Code JSONL transcripts with hardcoded Anthropic model pricing.
  - `hooks/ponytail-{activate,mode-tracker,subagent}.js` rely on `SessionStart`/`UserPromptSubmit`/`SubagentStart` hooks that **Antigravity 2.0 does not execute** (so `/ponytail lite|full|ultra|off` persistence & auto-injection of `ponytail-map.js` are inert).
- **Portable Standalone Utility:** `hooks/ponytail-map.js` (111 lines, zero deps, `git ls-files` + per-language regexes, 2,000-char budget prioritizing `util|helper|lib|service|component|hook|core|model|schema|api`) runs cleanly on native Windows Node, though Antigravity won't auto-trigger it on session start.
- **`ponytail-debt` Scan Command:** Uses `git grep --no-index --exclude-standard -nE '(#|//|/[*]) ?(shortcut|ponytail):'` — works on Windows via Git for Windows (`git.exe`), or trivially swapped to `rg`.

### Adaptation Effort
- **Low** for kept skills (`ponytail-review`, `ponytail-audit`, `ponytail-debt`): pure Markdown, zero runtime lock-in; optional 1-line tweak in `ponytail-debt` to note `rg` alongside `git grep`.
- **Low** for global rule merge: extract 4–5 surgical bullets from `AGENTS.md` into your trimmed Karpathy rule.

---

## 3. Complete Skill, Rule & Script Inventory

| Name & File Path | Lines | Invocation | Exact Core Mechanism, Rules & Output Format | Dependencies / Lock-in |
|---|--:|---|---|---|
| `AGENTS.md` (+ 7 identical 30-line copies in `.agents/rules/`, `.cursor/`, `.windsurf/`, `.clinerules/`, `.qoder/`, `.kiro/`, `.github/`) | 32 | Always-on | Scope blast-radius check → 6-rung reuse ladder → caller-grep on bug fixes → preserve validation on moves → edge-case tiebreaker → 1 small test/assert for non-trivial logic → `shortcut: <limit>, <upgrade>` → `Never cut` floor → 1–2 line skipped/risk reply footer. | None (pure Markdown). |
| `skills/ponytail/SKILL.md` | 52 | Always-on / Session | Same core rules as `AGENTS.md` plus `lite` (build asked + name smaller option), `full` (default), `ultra` (question request & push back before building). | Level persistence requires host hooks. |
| `skills/ponytail-review/SKILL.md` | 101 | On-demand | Diff/PR review in priority order: **Bug → Risk → Scale → Missing test → Speed → Lean** (delete/reuse/stdlib/yagni/merge/split-by-job). Reads callers/tests/README, states assumed load, requires concrete failure case per finding, respects `shortcut:`, outputs plain-English numbered 4-part cards (`What this is` / `Problem` / `Fix` / `If we skip it`), `Verdict:`, `Lean: -N lines`, `Not checked:`. Read-only. | None (pure Markdown). |
| `skills/ponytail-audit/SKILL.md` | 103 | On-demand | Same 6-axis priority & 4-part plain-English format for a whole repo/folder. Maps README/deploy/deps/entry points/tests first, traces user-input/money/auth/writes/jobs, greps dynamic refs before flagging dead code, caps at **20 findings**, outputs `Lean: -N lines, -M dependencies`. Read-only. | None (pure Markdown). |
| `skills/ponytail-debt/SKILL.md` | 44 | On-demand | Greps `shortcut:` / legacy `ponytail:` comments (`git grep --no-index`), groups by file as `<file>:<line>, <simplified>. ceiling: <limit>. upgrade: <trigger>.`, tags trigger-less items `no-trigger`, totals `<N> markers, <M> with no trigger`. Read-only (optional `PONYTAIL-DEBT.md` write). | `git` (or `rg`). |
| `skills/ponytail-gain/SKILL.md` | 52 | On-demand | Prints static ASCII bar chart of v5 Opus 5.5 benchmark (−53% LOC, −26% cost, −41% time) with explicit honesty rule forbidding fabricated per-repo savings. | None (static card). |
| `skills/ponytail-help/SKILL.md` | 76 | On-demand | Prints levels, 6 skills, `/ponytail band` commands, `PONYTAIL_DEFAULT_MODE` / `config.json`, and Claude `/plugin` update instructions. | Claude/Codex/OpenCode docs. |
| `commands/*.toml` (6 files) | 12 | Slash cmds | Condensed 1-paragraph TOML prompts mirroring the 6 skills for Gemini CLI / Claude / Antigravity CLI (`{{args}}`). | Gemini/Antigravity CLI (duplicates `skills/`). |
| `hooks/ponytail-{activate,mode-tracker,subagent,instructions,config,runtime}.js` + `*.json` + `ponytail-statusline.{ps1,sh}` | 1,122 | Lifecycle hooks | SessionStart rule + map injection, UserPromptSubmit `/ponytail` level switching, SubagentStart injection (`PONYTAIL_SUBAGENT_MATCHER` via `vm` 100ms timeout), cross-host state flags, ANSI `[PONYTAIL]` statusline. | Claude Code / Codex / Cursor / Copilot / Qoder hooks only. |
| `hooks/ponytail-map.js` | 111 | Called by activate | Zero-dep Node codebase export map (`git ls-files` + regexes, 2,000-char cap, shared folders first) so "reuse first" needs zero search. | Node.js + `git` (Windows-safe). |
| `hooks/band/{register.tsx,board.ts,metrics.ts,logo.ts,types.d.ts}` + `ponytail-band-import.js` | 1,681 | Claude TUI module | Live prompt-top band tracking turn cost, tokens, reuse %, open callers, test status → CSV ledger + self-contained HTML task board + optional Bearer webhook + historical JSONL importer. | **Claude Code-only** (`claude-code` SDK, Anthropic pricing, POSIX `grep -F`). |
| `.opencode/plugins/*`, `pi-extension/index.js`, `__init__.py`, `plugin.yaml`, `.openclaw/skills/*` | 755+ | Host adapters | Native plugins/extensions for OpenCode/Kilo, pi/omp, Hermes (Python), and generated OpenClaw skill copies. | Non-Antigravity hosts. |
| `scripts/{uninstall,cursor-hooks,check-rule-copies,check-versions,build-openclaw-skills,publish-openclaw-skills}.js` | 523 | Maintenance CLI | State/settings cleanup (`uninstall.js`), Cursor hook merger, CI drift checker (`INVARIANTS` canary), and release/ClawHub scripts. | Maintainer/host-setup tooling. |

---

## 4. Head-to-Head Showdowns & Conflict Check

### A. `ponytail` (`lite`/`full`/`ultra`) vs. Trimmed Karpathy Rule (`04`)
- **What `ponytail` adds that Karpathy lacks:**
  1. **6-rung reuse ladder** (`AGENTS.md:13-18`): *Skip unasked → reuse existing repo helper/component → stdlib/platform (house component > native widget) → installed dep (never add dep for a few lines) → clear one-liner → min code.* Prevents vibecoded dependency bloat and duplicate utils.
  2. **Pre-edit scope + caller-grepping** (`AGENTS.md:7, 20, 24-25`): list every caller/test/fixture/export impacted; on bug fixes, *grep every caller first and fix root cause once in shared code*; preserve error handling & validation when moving/merging code.
  3. **Concrete `Never cut:` floor** (`AGENTS.md:30`): trust-boundary validation, data-loss error handling, security, accessibility, user-requested items — plus edge-case tiebreaker (`AGENTS.md:26`).
  4. **Explicit deferral & reply accountability** (`AGENTS.md:3, 28`): `shortcut: <limit>, <upgrade>` comments and a 1–2 line closing footer stating *what was skipped/unchecked + any risk*.
- **Where Karpathy beats `ponytail` (default `full`):** Karpathy surfaces assumptions and pushes back *by default*; ponytail reserves pushback for `ultra` (`SKILL.md:52`), and `AGENTS.md:13` tells `full` to silently pick the smallest version on vague prompts ("build me X") — bad for complex ERPs where unstated tenant/RBAC assumptions cause costly rewrites. Karpathy is also **4.2× leaner** (≈165 vs. ≈688 tok).
- **Verdict:** **Merge, don't replace.** Keep Karpathy as the ≈15-line spine and transplant ponytail's 4 missing gems (reuse ladder, bug-fix caller-grep + keep validation on moves, `shortcut:` format, and the 1–2 line skipped/risk footer) — total ≈250–300 tokens instead of 688.

### B. `ponytail` vs. `setup-ts-deep-modules` / `codebase-design` / `tdd` (`01`/`02`)
- **Conflict 1 — Deep Modules & RBAC Boundaries (Medium-High on Greenfield):** `SKILL.md:35` (*"No abstraction, wrapper, type conversion, option, config, boilerplate or 'for later' code nobody asked for. Keep values in the form the platform already gives you"*) + `SKILL.md:36` (*"The shortest working diff wins"*) will resist creating deep-module boundaries, typed tenant contexts, or policy/RBAC service layers in new modules. `SKILL.md:35` (*"Keep the structure the codebase already has"*) and `SKILL.md:44` (*"Never cut: validation at trust boundaries... security"*) protect *existing* repos, so keep your explicit **deep-module/RBAC carve-out** from Karpathy if adopting any ponytail lines.
- **Conflict 2 — TDD Iron Law (Direct Conflict):** `SKILL.md:41` (*"new non-trivial logic... leaves one small test or an assert-based self-check. Trivial changes need none"*) allows post-hoc `assert` checks instead of Red-Green-Refactor. Ponytail's own benchmark (`2026-10-07-agentic.md:105`) confirms this lowers single-test mutation catch rate (69% vs. 77%). **Drop `SKILL.md:41`** — your `tdd` + `writing-good-tests.md` + `verification-before-completion` are strictly stronger.
- **Conflict 3 — `grilling`:** `SKILL.md:27` (*"A vague request ('build me X') gets the smallest version"*) conflicts with `grilling` on architectural/ERP requests — scope it to "for small utilities only; clarify ambiguous domain requirements first."

### C. `ponytail-review` & `ponytail-audit` vs. Matt's `code-review` + Superpowers `code-reviewer.md` + `improve-codebase-architecture`
| Capability | `ponytail-review` / `ponytail-audit` | Matt `code-review` + Superpowers `code-reviewer.md` | Winner / Synthesis |
|---|---|---|---|
| **Spec / Plan Compliance** | None (code-only) | Axis 1 checks exact spec/plan requirements | **Matt + Superpowers** |
| **Caller-Grepping Outside Diff** | Mandatory (`review:21, 24-25`) | Not explicitly enforced | **Ponytail** |
| **Expected-Load Scale Audit** | Mandatory load assumption + races/N+1/shared state (`review:26-28, 38-40`) | Generic performance notes | **Ponytail** (huge for multi-user ERPs) |
| **Anti-Hallucination Proof Gate** | Concrete failure case + re-read confirm; zero style/vague "consider" (`review:59-67`) | Severity tiers, less strict proof gate | **Ponytail** |
| **Vibecoder Readability** | Plain English, defines jargon, numbered 4-part cards (`If we skip it`!), `"fix 2 and 5"` | Technical dev-oriented prose | **Ponytail** (major UX win) |
| **Deep Architecture / Refactoring** | Basic bloat/merge/split-by-job | 12 Fowler smells + `improve-codebase-architecture` | **Matt** |
| **Intentional Debt Respect** | Honors `shortcut:` unless load exceeds ceiling (`review:63-64`) | Flags deliberate MVP shortcuts as issues | **Ponytail** |

- **Verdict:** **Pair them.** Keep `ponytail-audit` as your fast, 20-finding-capped whole-repo health/scale/bloat audit (complementing `improve-codebase-architecture` and ECC's OWASP audit). Keep `ponytail-review` either as a quick pre-commit/PR vibecoder check **or** merge its concrete-case gate, caller-grep, expected-load check, `shortcut:` respect, and 4-part plain-English output format directly into Matt's two-axis `code-review` to eliminate overlap!

### D. `ponytail-debt` (`shortcut:` Ledger)
- **Verdict:** **Clear Keeper.** In iterative ERP/CRM builds, you *will* ship scoped shortcuts (sync email sending, single-node cache, simple SQL `ILIKE` before full-text search). Enforcing `// shortcut: <ceiling>, <when to upgrade>` + running `/ponytail-debt` gives you a zero-infrastructure, `git blame`-capable debt register with automatic `no-trigger` rot detection, and prevents code reviews from nagging about deliberate deferrals until scale actually hits the ceiling.

---

## 5. Bloat, Overlap & Risk Warnings
- **Duplicate Skill Trap on `agy plugin install`:** Installing the repo as a plugin duplicates all 6 skills because `commands/*.toml` are converted into 6 extra skills (`docs/agent-portability.md:33`). Never install the whole repo; copy selected `SKILL.md` files only.
- **Claude-Only Telemetry Bloat:** `hooks/band/` + `ponytail-band-import.js` + `hooks/` account for **2,914 lines (75% of core code)** and do nothing in Antigravity 2.0.
- **Greenfield Over-Compression Risk:** Using `ponytail` raw without deep-module/RBAC/TDD guardrails produces brittle "shortest-diff" ERP code (and thinner single tests per its own 69% vs. 77% mutation data).
- **Silent Guessing on Vague Prompts:** `full` mode's *"vague request gets the smallest version"* contradicts assumption-surfacing for high-stakes business logic.
- **Zero UI/UX Psychology Coverage:** Mentions `accessibility` in one word (`Never cut`), zero design/UX guidance.

---

## 6. Preliminary Recommendation for My Stack

### Must-Keep Files (Exact Relative Paths)
- **On-Demand Skills (copy directly into Antigravity skills dir):**
  - `skills/ponytail-audit/SKILL.md` *(103 lines — whole-repo bug/security/load/bloat audit with 20-finding cap & plain-English consequence cards; fills a real gap alongside `improve-codebase-architecture`)*
  - `skills/ponytail-debt/SKILL.md` *(44 lines — `shortcut:` debt ledger with `no-trigger` rot tagging)*
  - `skills/ponytail-review/SKILL.md` *(101 lines — keep standalone for fast diff reviews OR harvest its caller-grep + expected-load + concrete-case gate + 4-part plain-English output into Matt's two-axis `code-review` to avoid two review skills)*
- **Cherry-Pick into Global Always-On Rule (merge ≈4 lines into your trimmed Karpathy `GEMINI.md`, do NOT paste all 32 lines of `AGENTS.md`):**
  - From `AGENTS.md`: (1) reuse ladder (existing codebase → stdlib/platform [house UI > native] → installed dep; no dep for a few lines), (2) bug fixes grep all callers & fix root cause once; moves preserve validation/error handling, (3) `shortcut: <limit>, <when to upgrade>` marker, (4) 1–2 line closing footer (`Skipped/not checked` + `Risk`). Keep your Karpathy pushback, deep-module/RBAC carve-out, and `tdd` rule intact.

### Optional / Situational Files
- `hooks/ponytail-map.js` *(111 lines — zero-dep Windows-safe Node script; occasionally handy to run manually via `node ponytail-map.js` when orienting in a huge unfamiliar repo, though Antigravity won't auto-hook it)*

### Drop / Ignore
- `AGENTS.md` (verbatim) & `skills/ponytail/SKILL.md` *(redundant & ≈4.2× heavier than merged Karpathy+4-line rule; conflicts with `tdd` and greenfield `setup-ts-deep-modules`)*
- `skills/ponytail-gain/SKILL.md` & `skills/ponytail-help/SKILL.md` *(marketing scoreboard & Claude/Codex CLI docs)*
- `commands/*.toml` *(duplicates `skills/` on `agy plugin install`)*
- `hooks/` & `hooks/band/` *(2,914 lines of Claude Code / Cursor / Codex hook & TUI band telemetry lock-in)*
- `.claude-plugin/`, `.codex-plugin/`, `.opencode/`, `.cursor/`, `.windsurf/`, `.clinerules/`, `.kiro/`, `.qoder*`, `.openclaw/`, `.devin-plugin/`, `.grok-plugin/`, `.kimi-plugin/`, `pi-extension/`, `__init__.py`, `plugin.yaml`, `scripts/`, `examples/`, `benchmarks/`, `i18n/` *(non-Antigravity adapters, maintainer CI, and benchmark harnesses)*.
