# Technical Audit Report: `04-andrej-karpathy-skills` (`multica-ai/andrej-karpathy-skills`)

## 1. Executive Summary
A tiny single-purpose repo (**9 files, 1,134 total lines, 36.8 KB**) packaging four LLM coding principles (*Think Before Coding*, *Simplicity First*, *Surgical Changes*, *Goal-Driven Execution*) across three near-identical target formats: `CLAUDE.md` (65L), `skills/karpathy-guidelines/SKILL.md` (67L), and `.cursor/rules/karpathy-guidelines.mdc` (70L), plus `.claude-plugin/{plugin,marketplace}.json` (40L), `EXAMPLES.md` (522L), `README.md` (171L), `README.zh.md` (171L), and `CURSOR.md` (28L).
The actual behavioral payload (`CLAUDE.md`) is **65 lines / 358 words (≈530 tokens always-on)** with zero scripts, hooks, or tool dependencies.
Its purpose is preventing everyday LLM coding failure modes (silent assumptions, speculative over-abstraction, drive-by diff noise, and vague execution) on routine tasks where heavy workflow skills aren't active.
**Verdict:** Do **not** install raw or as an on-demand skill; **trim ≈70% of it (down to ≈15 lines / ≈165 tokens)**, add explicit security/architecture carve-outs, and merge it into your always-on global `GEMINI.md` / Antigravity rule.

---

## 2. Architecture & Antigravity 2.0 Portability

- **Packaging:** Pure Markdown distributed in three redundant copies of the same 4 principles:
  - Root `CLAUDE.md` (65L) for Claude Code per-project instructions.
  - Claude Code plugin (`.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json`) exposing `skills/karpathy-guidelines/SKILL.md` (67L).
  - Cursor rule `.cursor/rules/karpathy-guidelines.mdc` (70L) with `alwaysApply: true`.
  - No hooks, scripts, MCP configs, or Antigravity-specific manifests exist. `EXAMPLES.md` (522L) is human documentation only (never referenced by `CLAUDE.md` or `SKILL.md`).
- **Always-On Global Rule vs. On-Demand Skill in Antigravity 2.0:**
  - **Must be an always-on global rule** (`~/.gemini/GEMINI.md` or `.agents/rules/` with `trigger: always_on`), **NOT an on-demand `SKILL.md`**.
  - *Why:* Its highest-value behaviors (surfacing assumptions before coding, refusing drive-by edits to untouched lines, pushing back on overcomplication) only matter on routine edits where you didn't invoke a heavy workflow skill. As an on-demand skill, the agent will either never trigger it during a quick bugfix or waste a full `read_file` turn to load 65 lines of general posture.
- **Claude Code Lock-in & Required Edits:**
  - **Zero technical lock-in** — no Claude tool names, Bash commands, or platform paths.
  - **Edits required before merging:** Strip the `# CLAUDE.md` header and footer self-evaluation line (`L65`), drop Section 4 (redundant with your locked-in TDD/verification stack), and add explicit carve-outs so Sections 1–3 don't collide with your global autonomy rule, deep-module architecture, or RBAC/defense-in-depth invariants.

---

## 3. Line-by-Line Rule Audit (`CLAUDE.md` Lines 5–65)

| Principle / Rule (`CLAUDE.md` Line) | Exact Behavioral Constraint | Passes "No-Op" Test? | Overlaps or Conflicts with Repos #1–#3? |
| :--- | :--- | :--- | :--- |
| **Tradeoff header** (`L5`) | Bias toward caution over speed; use judgment on trivial tasks. | **Partial** — useful escape hatch, but vague. | **Tension** with your global user rule (*"Act autonomously without unnecessary interruptions"*). Needs calibration. |
| **1. State assumptions; ask if uncertain** (`L12`) | Surface implicit assumptions before editing instead of guessing silently. | **PASSES strongly** — frontier models still silently guess scope/fields on ambiguous prompts. | **Complements** `grilling` (covers small/medium tasks where `grilling` isn't invoked). |
| **1. Present multiple interpretations** (`L13`) | When ambiguity exists, list options instead of picking one silently. | **PASSES** — prevents silent wrong turns on ERP/CRM business rules. | **Complements** `grilling` & Antigravity `ask_question`. |
| **1. Push back & propose simpler path** (`L14`) | Explicitly voice simpler alternatives and push back when warranted. | **PASSES strongly** — directly counters model sycophancy (critical for a vibecoder). | **Synergizes** with `receiving-code-review` (anti-sycophancy). |
| **1. Stop when unclear; name confusion** (`L15`) | Halt and name the exact point of confusion before proceeding. | **Redundant with L12–L13** — repeats the same trigger in extra tokens. | Collapse into L12–L13. |
| **2. No features beyond what was asked** (`L21`) | Don't invent unrequested capabilities, toggles, or side features. | **PASSES** — curbs speculative feature creep. | **Conflict risk** if model treats implicit RBAC, tenant scoping, or a11y as "unrequested features". |
| **2. No abstractions for single-use code** (`L22`) | Avoid wrapping one-off logic in Strategy/Factory/ABC layers. | **PASSES (if qualified)** — stops shallow wrapper bloat. | **Direct conflict** with Matt's `codebase-design` & `setup-ts-deep-modules` if read literally (deep modules often start with 1 caller). |
| **2. No unrequested flexibility/config** (`L23`) | Don't add speculative option flags, pluggable adapters, or config knobs. | **PASSES strongly** — directly stops `options?: { merge?, cache?, notify? }` bloat. | **Synergizes** with `codebase-design` (narrow interfaces). |
| **2. No error handling for impossible scenarios** (`L24`) | Skip defensive checks for states that cannot occur. | **FAILS / DANGEROUS unqualified** — `EXAMPLES.md` L221 even defers input validation *"until bad data appears"*. | **Direct conflict** with `defense-in-depth.md`, `postgres-patterns` (RLS), and ERP/CRM security/RBAC validation. |
| **2. Rewrite 200L→50L + senior-engineer check** (`L25, L27`) | Self-check whether a senior engineer would call it overcomplicated and rewrite shorter. | **FAILS (No-Op fluff)** — rhetorical self-question rarely triggers an actual unprompted rewrite. | Pure token waste; cut. |
| **3. Don't "improve" adjacent code/comments/formatting; don't refactor unbroken code** (`L34–35`) | Keep diffs strictly scoped; no drive-by formatting, comment rewrites, or opportunistic refactors. | **PASSES VERY STRONGLY** — frontier models still routinely dirty diffs with adjacent edits. | **Conflict risk** with `improve-codebase-architecture` & TDD Refactor step unless scoped to targeted edits. |
| **3. Match existing style** (`L36`) | Follow surrounding file conventions (quotes, patterns, typing) even if suboptimal. | **PASSES (brownfield only)** — stops style-churn diffs. | **Conflict risk** on your own apps if matching bad legacy patterns overrides `rules/web/design-quality.md` or `security.md`. |
| **3. Mention unrelated dead code; delete ONLY orphans you created** (`L37, L40–41`) | Clean up imports/vars/functions made unused by your edit; report pre-existing dead code without deleting it. | **PASSES strongly** — concrete, unambiguous diff hygiene rule. | **Fills a real gap** (not explicitly stated in Repos #1–#3). |
| **3. Every changed line traces to user's request** (`L43`) | Diff-level traceability test. | **PASSES** — crisp anchor rule. | **Minor conflict** with `tdd` (user asks to "fix bug", agent must also add tests). Add *"or its verification tests"*. |
| **4. Goal-Driven Execution (verifiable goals + step→verify plan)** (`L45–61`) | Convert vague asks into test-first reproduction/verification loops and 3-step verify plans. | **PASSES in isolation, but 100% REDUNDANT here.** | **Full overlap** with `test-driven-development`, `verification-before-completion`, `diagnosing-bugs`, `writing-plans`, and `update_steps`. Cut completely. |
| **Footer ("These guidelines are working if...")** (`L65`) | Human evaluation criteria for README readers. | **FAILS (No-Op)** — zero behavioral effect on the model. | Pure token waste; cut. |

---

## 4. Conflict & Synergy Check (Crucial)

1. **HIGH RISK — `Simplicity First` (`CLAUDE.md` L19, L21, L24; `EXAMPLES.md` L213–221) vs. Security, RBAC & `defense-in-depth.md`:**
   - `CLAUDE.md` L24 (*"No error handling for impossible scenarios"*) and L21 (*"No features beyond what was asked"*)—reinforced by `EXAMPLES.md` L221 (*"Add later if needed: ... validation (when bad data appears)"*)—can actively push an agent to **strip input validation, server-side RBAC guards, and tenant `org_id` filters** whenever you ask for a business feature without explicitly listing security checks.
   - In multi-tenant ERPs/CRMs, validation and authorization at every trust boundary (UI, API, service, DB/RLS) are **never** "speculative features" or "impossible scenarios". You *must* narrow L24 to internal trusted code only and explicitly exempt security, RBAC, tenant isolation, and `defense-in-depth.md` invariants.
2. **MEDIUM RISK — `No abstractions for single-use code` (`CLAUDE.md` L22) vs. Matt Pocock's `setup-ts-deep-modules` & `codebase-design`:**
   - Matt's architecture skills intentionally introduce **deep module boundaries** (clean public interface hiding complex internals, explicit domain types from `domain-modeling`, testable boundary ports) even when a feature initially has a single caller.
   - Karpathy's L22 targets **shallow indirection** (like the 40-line `DiscountStrategy` ABC + `DiscountConfig` + `DiscountCalculator` in `EXAMPLES.md` L105–147), not deep modules. Leaving L22 unqualified in an always-on global rule biases the model against Matt's on-demand architecture skills. Rephrase to ban *shallow single-use wrapper indirection and speculative configurability*, while respecting deep module boundaries.
3. **MEDIUM RISK — `Surgical Changes` (`CLAUDE.md` L34–35, L43) vs. `tdd`, `verification-before-completion`, and Refactoring Skills:**
   - L35 (*"Don't refactor things that aren't broken"*) and L43 (*"Every changed line should trace directly to the user's request"*) conflict literally with TDD's Red-Green-**Refactor** cycle, adding unrequested regression tests during a bugfix, and deliberate architecture cleanup (`improve-codebase-architecture`).
   - Fix by scoping Surgical Changes explicitly to **targeted bugfixes and incremental edits**, and amending L43 to *"trace directly to the task or its verification tests."*
4. **MEDIUM FRICTION — `Think Before Coding` (`CLAUDE.md` L5, L12–15) vs. Your Global Autonomy Rule & `grilling`:**
   - Your global rule mandates *"Act autonomously without unnecessary interruptions"*, while Karpathy L5 states *"bias toward caution over speed"*. Combined raw, the agent may ask trivial clarifying questions on low-stakes implementation details.
   - Fix by drawing a clean boundary: **act autonomously on reversible implementation details** (briefly stating assumptions); **stop and ask only when ambiguity affects business logic, schema/RBAC, UX flow, or irreversible tradeoffs** (and reach for `grilling` on large specs).
5. **HIGH SYNERGY — Where Karpathy Fills a Genuine Gap Across Repos #1–#3:**
   - Repos #1–#3 are almost exclusively heavy, **on-demand** skills. None provide a lean always-on discipline for the ≈60% of routine turns where you just ask for a quick change. Karpathy's **anti-sycophancy pushback (L14)**, **assumption surfacing (L12–13)**, and **strict diff/orphan-cleanup hygiene (L34–41)** plug that gap at minimal token cost.

---

## 5. Preliminary Recommendation for My Stack

- **Decision:** **Merge Trimmed into Global `GEMINI.md` (or `always_on` global rule).** Drop the repo, plugin manifest, `SKILL.md`, `.mdc`, and `EXAMPLES.md` afterward.
- **Exact Keep vs. Cut Breakdown:**
  - **Keep & Tighten (≈165 tokens):** L12–14 (surface assumptions on ambiguous requirements; push back with simpler alternatives), L21–23 (no speculative features, shallow single-use wrappers, or unrequested configurability — **with security/RBAC & deep-module carve-out**), L34–37 + L40–41 + L43 (surgical diffs on targeted edits, remove only orphans your changes created, report pre-existing dead code without deleting it).
  - **Cut Completely (≈365 tokens saved, ≈70% reduction):** L1–5 (Claude header + untuned caution bias), L15 (duplicate of L12–13), L24 (dangerous *"no error handling"* phrasing), L25 & L27 (no-op rewrite/senior-engineer fluff), L36 (blindly matching bad legacy style), **all of Section 4 (`L45–61`)** (100% superseded by `tdd`, `verification-before-completion`, `diagnosing-bugs`, `writing-plans`), and L65 (README footer).

### Ready-to-Merge Always-On Snippet (≈15 Lines / ≈165 Tokens, Zero Conflicts)
```markdown
## Everyday Coding Discipline
- **Surface ambiguity, don't guess silently:** For trivial/reversible details, act autonomously and state your assumption briefly. Stop and ask (presenting options) when ambiguity affects business logic, data models, RBAC/security, or UX flow. Push back if a simpler approach exists.
- **Simplicity without cutting invariants:** Build only what was requested—no speculative features, unrequested configurability, or shallow single-use wrapper abstractions. *Never* omit input validation at trust boundaries, RBAC/tenant isolation, defense-in-depth checks, or deep module boundaries required by architecture skills.
- **Surgical diffs (on targeted edits/fixes):** Touch only lines tracing to the task or its verification tests. Do not reformat, rewrite comments, or refactor unrelated code unless refactoring was requested. Remove imports/variables/functions orphaned by *your* changes; mention pre-existing dead code instead of deleting it.
```
