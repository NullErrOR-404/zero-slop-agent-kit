# Technical Audit Report: `03-affaan-m-ECC` (Everything Claude Code v2.2.3)

## 1. Executive Summary
`affaan-m/ECC` (v2.2.3) is a monolithic, multi-harness agent configuration supermarket originally built for Claude Code and recently retrofitted with experimental adapters for Antigravity 2.0, Codex, Cursor, OpenCode, and Gemini CLI.
Across its 7 core directories it ships **1,380 files / 296,930 lines**: `skills/` (660 files, 145,304 lines, **328 skills**), `agents/` (72 files, 10,448 lines), `rules/` (122 files, 9,534 lines across 22 packs), `hooks/` (10 files, 1,128 lines), `commands/` (99 files, 12,734 lines), `mcp-configs/` (1 file, 239 lines, 33 servers), and `scripts/` (416 files, 117,543 lines).
Roughly **80–85% is irrelevant language, industry-vertical, or Claude-harness bloat** (16 non-web language rule packs, 75+ non-TS language skills, DeFi/Solana, HIPAA/EMR, Cisco IOS, logistics, scientific PubMed/USPTO, social-media/video skills, and redundant TDD/planning/orchestration harnesses).
Do **not** install ECC as a plugin or bulk bundle; cherry-pick ≈12 pure-Markdown skills/rules that genuinely beat or complement Repos #1 & #2—most notably **Postgres/Prisma/zero-downtime migrations**, **OWASP 2025 perimeter auditing**, and **surprise standout UI/UX design-engineering skills**.
Multi-tenant ERP/CRM **RBAC/ABAC** and **behavioral UX psychology** remain open gaps (ECC only delivers generic OWASP auth and micro-interaction/anti-slop craft), and its marquee `continuous-learning-v2` memory engine is **broken on native Windows**.

---

## 2. Architecture & Antigravity 2.0 Portability

### Platform Lock-in & Native Antigravity 2.0 Support
- **Claude Code Core Coupling:** `hooks/hooks.json` (300L) is tightly bound to Claude Code lifecycle events (`PreToolUse`, `UserPromptSubmit`, `PreCompact`, `SessionStart`, `PostToolUse`, `PostToolUseFailure`, `Stop`), `CLAUDE_PLUGIN_ROOT`, `~/.claude/`, and tool matchers `Bash|PowerShell|Write|Edit|MultiEdit`. Every hook repeats a ≈1.5 KB inline `node -e` plugin-root resolver. `commands/` (99 slash commands) and `agents/` (72 subagents) assume Claude Code frontmatter (`tools:`, `model: opus|sonnet|haiku`).
- **Experimental Antigravity 2.0 Adapter (Present in v2.2.3):** Ships `.antigravity-plugin/plugin.json` (23L, marked *"Experimental ... native acceptance pending"*), `docs/ANTIGRAVITY-GUIDE.md` (262L), `install.ps1 --target antigravity` (installs to `.agents/{rules,workflows,skills,agents}`) and `--target antigravity-home` (`~/.gemini/config/plugins/ecc/`), `hooks/antigravity-hooks.json` (16L), `scripts/hooks/antigravity-hook-bridge.js` (214L), plus 9 `scripts/lib/*antigravity*.js` helpers and a minimal `.gemini/GEMINI.md` (48L). The installer converts Claude rule `paths:` to Antigravity `trigger: glob` + `globs:` (or `always_on` for `common/`), converts `commands/` to `.agents/workflows/`, and maps agent models to `flash`/`pro`.
- **CRITICAL BUG in `scripts/hooks/antigravity-hook-bridge.js` (lines 53–57):** `hooks/antigravity-hooks.json` matches `run_command|write_file|edit_file|write_to_file|replace_file_content|multi_replace_file_content`, **but** `adaptAntigravityInputToEcc()` only maps `run_command -> Bash`, `write_to_file -> Write`, `replace_file_content -> Edit`, `multi_replace_file_content -> Edit`, and only reads `args.TargetFile || args.file_path || args.path`. Because Antigravity 2.0's actual tools are **`write_file`** and **`edit_file`** with capital-P **`args.Path`**, file-scoped PreToolUse/PostToolUse hooks receive an unmapped tool name and empty `file_path`—**silently bypassing every file guardrail**.

### Windows (`pwsh`) Compatibility
- **Strong Node.js Core:** Unlike Repo #2's POSIX Bash scripts, ECC's core runtime (`scripts/hooks/*.js`, `scripts/lib/*.js`, `install.ps1`, `ck` CLI `.mjs`, `ecc-memory-mcp`) is cross-platform Node.js.
- **Native Windows Breakages:**
  1. **`continuous-learning-v2` observer is dead on Windows:** Explicitly documented in `skills/continuous-learning-v2/SKILL.md` (lines 248–254, issue #2489)—Windows Job Objects terminate the detached background Haiku observer the instant the spawning hook exits (requires WSL2/Linux/macOS).
  2. **`skills/ck/SKILL.md`:** Uses Bash heredocs (`<<'CK_JSON'`) and `$HOME` / `${CLAUDE_SKILL_DIR}`; needs trivial `pwsh` conversion (`@' ... '@` + `$env:USERPROFILE`).
  3. **`skills/web-perimeter-owasp-2025-audit/SKILL.md`:** Audit snippets use POSIX `openssl`, `mktemp -d`, `trap`, `curl`, `grep`; run via Git Bash or translate to `pwsh` `Invoke-WebRequest` / `curl.exe`.

### Adaptation Effort
- **Pure Markdown Skills & Rules:** **Low** — Copy selected `SKILL.md` files into `.agents/skills/<name>/` (on-demand) and 2 web rules into `.agents/rules/` with `trigger: glob` (`globs: "**/*.{ts,tsx,css,html}"`). Trim non-TS language blocks (Django/Go/Solana) where noted.
- **Hooks & Memory Runtime:** **Medium–High** — Requires patching `antigravity-hook-bridge.js` (`write_file`, `edit_file`, `args.Path`), wrapping exit-code denials into Antigravity protojson `{ "decision": "deny", "reason": "..." }` on stdout (exit 0), or installing the external `ecc-universal` npm package for `ecc-memory-mcp` / `ui-canvas`.

---

## 3. Categorized Inventory

### A. Complete Repository Category Map (1,380 Files / 296,930 Lines)
| Directory / Bucket | Files / Subdirs | Physical Lines | Relevance to Your Stack (TS/React/Next/Node/FastAPI/PG/Supabase) |
| :--- | :--- | ---: | :--- |
| `skills/` — **Core Web/TS/API/DB** | ≈16 skills | ≈6,500 | **High** (Postgres, Prisma, Migrations, FastAPI, API Design; skip dated `backend/frontend-patterns`) |
| `skills/` — **Security / Audit / Guardrails** | ≈22 skills | ≈4,800 | **Mixed** (`web-perimeter-owasp-2025-audit` high; `security-review` generic; `security-scan` Claude-only) |
| `skills/` — **UI/UX / Design / Motion / A11y** | ≈17 skills | ≈3,200 | **High** (Standout anti-slop direction, micro-polish, `motion/react`, WCAG 2.2) |
| `skills/` — **Memory / Learning / Compaction** | ≈16 skills | ≈3,100 | **Mixed** (`ck` lean; `unified-memory` good rules; `continuous-learning-v2` broken on Windows) |
| `skills/` — **Workflow / Plan / Review / Orch** | ≈76 skills | ≈21,000 | **Drop** (Heavy collision with Repos #1 & #2: TDD, review, verification, `orch-*`, `blueprint`, `council`) |
| `skills/` — **Non-TS Languages** (Go/Rust/Java/Swift/C#/PHP/Vue/etc.) | ≈75 skills | ≈39,000 | **Drop** (100% irrelevant language/framework sprawl) |
| `skills/` — **Niche Verticals / Misc** (DeFi, HIPAA, Cisco, Video, Social, Science) | ≈106 skills | ≈67,700 | **Drop** (Domain bloat: Solana, x402, EMR, logistics, PubMed, Remotion, LinkedIn/X) |
| `rules/` — **Relevant Packs** (`common` 10, `typescript` 5, `react` 5, `web` 7, `python` 6) | 33 files | 2,621 | **Selective** (Only `rules/web/design-quality.md` & `rules/web/security.md` add real value) |
| `rules/` — **Irrelevant Packs** (16 langs + `react-native` + `README`) | 89 files | 6,913 | **Drop** (`angular`, `arkts`, `cpp`, `csharp`, `dart`, `fsharp`, `golang`, `java`, `kotlin`, `nuxt`, `perl`, `php`, `ruby`, `rust`, `swift`, `vue`, `react-native`) |
| `agents/` | 72 files | 10,448 | **Drop / Cherry-pick 1** (`database-reviewer` useful checklist; rest duplicate or non-stack) |
| `commands/` | 99 files | 12,734 | **Drop** (Claude slash commands; mostly thin wrappers duplicating Repos #1 & #2) |
| `hooks/` + `scripts/` | 426 files | 118,671 | **Drop raw; pattern-steal** (`antigravity-hook-bridge.js` buggy; `hooks.json` Claude-bound) |
| `mcp-configs/mcp-servers.json` | 1 file (33 MCPs) | 239 | **Drop** (Token/security risk; you already have GitHub, Cloudflare, Neon) |

### B. Deep Inventory of Top 26 Relevant Assets
| Name & Exact File Path | Lines | Trigger / Type | Exact Concrete Rules or Mechanisms (No Fluff) | Overlap vs. Gap |
| :--- | ---: | :--- | :--- | :--- |
| `skills/web-perimeter-owasp-2025-audit/SKILL.md` | 259 | On-demand Skill | Pre-launch OWASP 2025 HTTP perimeter audit: probes `/.git/HEAD`, `/.npmrc`, lockfiles, `.js.map`; CORS origin reflection; cache-buster-isolated `X-Forwarded-Host` CDN cache-poisoning test; CSP `'unsafe-eval'` vs nonces; conditional HSTS; AI crawler FCrDNS; ships `next.config.ts` + `middleware.ts`; flags unverified app-layer BOLA/IDOR. | **Fills Gap A** (Perimeter) |
| `rules/web/security.md` | 69 | Glob Rule (`web`) | Nonce-based CSP (bans `unsafe-inline`/`unsafe-eval` in prod), HSTS `max-age=31536000`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, SRI on third-party scripts, honeypot + rate-limiting over intrusive CAPTCHAs. | **Fills Gap A** |
| `skills/postgres-patterns/SKILL.md` | 148 | On-demand Skill | `(SELECT auth.uid())` RLS initPlan caching, index RLS policy columns, composite index equality-before-range order, covering `INCLUDE`, partial `WHERE deleted_at IS NULL`, `FOR UPDATE SKIP LOCKED` queues, cursor pagination, unindexed FK SQL, `REVOKE ALL ON SCHEMA public`. | **Fills Gap A + C** |
| `skills/database-migrations/SKILL.md` | 502 | On-demand Skill | Zero-downtime PG migration playbook: `ACCESS EXCLUSIVE` + `lock_timeout`, `CREATE INDEX CONCURRENTLY`, 7-step expand-contract column rename (`IS DISTINCT FROM` + parity check), batched `DO $$` `FOR UPDATE SKIP LOCKED` backfills, Prisma/Drizzle/Kysely pitfalls. (Trim Django/Go.) | **Fills Gap C + A** |
| `agents/database-reviewer.md` | 100 | Subagent | Concise PG/Supabase schema & query review checklist: `EXPLAIN ANALYZE`, N+1 detection, RLS policy performance, connection pool sizing, index hygiene. | **Complements Gap A/C** |
| `skills/prisma-patterns/SKILL.md` | 401 | On-demand Skill | Non-obvious Prisma prod traps: `updateMany` returns count not rows, `$transaction` 5s timeout, `migrate dev` resets DB vs `migrate deploy`, `@updatedAt` skipped on `updateMany`, soft-delete `findUniqueOrThrow` leak -> `findFirstOrThrow`, serverless `connection_limit=1` + PgBouncer, `PrismaPg` adapter, `P2002`/`P2025`/`P2003` mapping. | **Fills Gap C** |
| `skills/api-design/SKILL.md` | 524 | On-demand Skill | REST contract standard: kebab-case plural nouns, strict HTTP status semantics, cursor vs offset pagination table, `price[gte]` filtering, `-created_at` sorting, `RateLimit-*` headers, `Sunset`/`Deprecation` versioning, idempotency keys. (Trim Django/Go.) | **Fills Gap C** |
| `skills/fastapi-patterns/SKILL.md` | 514 | On-demand Skill | Modern FastAPI + Pydantic v2 (`model_validator`, `Annotated` DI aliases), async SQLAlchemy service layer catching `IntegrityError` instead of race-prone prechecks, deterministic `.order_by()` pagination, `httpx.ASGITransport` test fixtures. | **Fills Gap C** |
| `skills/frontend-design-direction/SKILL.md` + `scripts/check-evidence.js` | 172 | On-demand Skill | Domain-matched visual direction (explicitly separates dense/quiet ERP/SaaS ops from expressive landing pages); **6-state Content State Contract** (`Loading`, `Empty`, `Error`, `Partial`, `Success`, **`Permission`**); bans cards-inside-cards & purple gradients; local JSON viewport/screenshot **Rendered Finish Gate**. | **Fills Gap D** |
| `skills/make-interfaces-feel-better/SKILL.md` | 152 | On-demand Skill | Concrete UI craft: concentric radii (`outer = inner + padding`), optical icon centering, `text-wrap: balance`/`pretty`, `tabular-nums` for ERP tables/prices, 10% alpha `outline-offset: -1px` image borders, interruptible transitions, `scale(0.96)` press, bans `transition: all` / `will-change: all`, 40–44px pseudo-element hit targets. | **Fills Gap D** |
| `rules/web/design-quality.md` | 75 | Glob Rule (`web`) | Anti-Template Policy banning default card grids, stock gradient-blob heroes, unmodified library defaults, dashboard-by-numbers; requires >=4 of 10 visual qualities + declared aesthetic direction before coding + 5-item anti-template check. | **Fills Gap D** |
| `skills/motion-foundations/SKILL.md` | 300 | On-demand Skill | Production `motion/react` setup: bans legacy `framer-motion`, SSR hydration-safe `initial`, `prefers-reduced-motion` priority, `isLowEnd` hardware gate, bans layout-property animation, tokenized `motionTokens` + 5 named `springs`. | **Fills Gap D** |
| `skills/accessibility/SKILL.md` | 162 | On-demand Skill | Actionable WCAG 2.2 AA rules: 4.5:1 contrast, 24x24px min target size (SC 2.5.8), focus appearance (SC 2.4.11), redundant entry (SC 3.3.7), modal focus traps, roving tabindex, ARIA live regions. | **Fills Gap D** |
| `skills/design-system/SKILL.md` | 83 | On-demand Skill | 3-mode advisory prompt: token extraction, 10-dimension visual audit, AI-slop detector. No bundled script. | **Optional (Gap D)** |
| `skills/ck/SKILL.md` | 165 | Manual Skill (`/ck`) | Deterministic Node.js session handoff (`~/.claude/ck/contexts/<name>/context.json` + auto `CONTEXT.md`): ≈100-token resume brief, single LLM save (`summary`, `leftOff`, `nextSteps`, `{what,why}` decisions, `blockers`). Needs `pwsh` syntax tweak. | **Candidate for Gap B** |
| `skills/unified-memory/SKILL.md` | 199 | MCP-backed Skill | Scoped memory (`<repo>/.ecc/memory/project/` with fail-closed `.gitignore`, `team/`, `~/.ecc/memory/`), 4 minimal MCP tools (`memory_save/search/read/doctor`), create-only unreviewed trust boundary, secret-shape rejection, *"recall is evidence, not certainty"*. Requires `ecc-universal` global install. | **Pattern-Steal (Gap B)** |
| `skills/continuous-learning-v2/SKILL.md` | 384 | Hook + Daemon | Pre/PostToolUse `observe.sh` logs every tool call -> background Haiku daemon extracts confidence-scored instincts (`0.3–0.9`) in `~/.claude/homunculus/` -> Python `instinct-cli.py` evolves skills. **Broken on native Windows (#2489).** | **Drop (Broken/Heavy)** |
| `skills/strategic-compact/SKILL.md` | 158 | Hook + Skill | Compaction timing matrix (compact after research/plan/milestone, never mid-debug) + warning that task lists don't survive compaction (persist plans to disk). Hook reads Claude `transcript_path`. | **Overlaps Repo #1 (`PHASE-BOUNDARIES`)** |
| `skills/security-review/SKILL.md` | 511 | On-demand Skill | Generic OWASP 101 (`httpOnly`, `DOMPurify`, `express-rate-limit`, basic `role !== 'admin'`, 10-line single-user Supabase RLS `auth.uid() = id`) + 50L of irrelevant Solana wallet checks. No multi-tenant RBAC. | **Weak / Generic** |
| `skills/security-scan/SKILL.md` | 166 | CLI Skill | AgentShield wrapper scanning **Claude Code `.claude/` configs** (`CLAUDE.md`, `settings.json`, `mcp.json`, hooks)—NOT application code. | **Irrelevant (Claude-only)** |
| `agents/security-reviewer.md` | 117 | Subagent | Short OWASP Top 10 checklist + secrets/XSS/SQLi grep patterns. No RBAC/tenant isolation depth. | **Generic / Weak** |
| `skills/safety-guard/SKILL.md` | 65 | Advisory Skill | Careful/Freeze/Guard modes scoping edits to one directory and warning on destructive commands. **Purely prompt-advisory (no hook).** | **Pattern-Steal Only** |
| `skills/hookify-rules/SKILL.md` | 149 | Hook Skill | Declarative `.claude/hookify.*.local.md` regex rules with 25ms ReDoS cap & fail-open semantics. Not wired in `antigravity-hooks.json`. | **Pattern-Steal Only** |
| `skills/backend-patterns/SKILL.md` | 562 | On-demand Skill | Redis cache-aside & shared-store rate-limit note, diluted by in-memory `JobQueue` boilerplate, legacy Pages Router `NextApiHandler`, toy 3-role RBAC map, and Polymarket `markets` snippets. | **Drop (Dated/Noisy)** |
| `skills/frontend-patterns/SKILL.md` | 657 | On-demand Skill | Good `useQuery` ref-stability note & `@tanstack/react-virtual`, but imports legacy `framer-motion` (violating `motion-foundations`), hand-rolls form state, and embeds Polymarket `MarketCard` boilerplate. | **Drop (Dated/Noisy)** |
| `skills/hexagonal-architecture/SKILL.md` & `skills/module-governance/SKILL.md` | 277 / 130 | On-demand Skills | `hexagonal-architecture`: Ports & Adapters TS layout + Strangler migration playbook. `module-governance`: thin router over 5 other ECC skills. | **Overlaps Repo #1 (`codebase-design`)** |

---

## 4. Deep-Dive on the 4 Open Gaps

### A. Security, AgentShield & RBAC / DB Hardening
- **Verdict:** **Partially filled (Perimeter + Postgres DB = Strong; Multi-Tenant ERP/CRM RBAC = Unsolved).**
- **What fails:** `rules/common/security.md` (29L), `rules/typescript/security.md` (28L), `agents/security-reviewer.md` (117L), and `skills/security-review/SKILL.md` (511L) are generic OWASP 101 checklists with a toy `requester.role !== 'admin'` check, a 10-line single-user `auth.uid() = id` RLS snippet, and 50 lines of Solana wallet security. `security-scan` (AgentShield) only audits `.claude/` dotfiles, not your ERP/CRM code. None cover multi-tenant claim scoping, permission matrices/ABAC, cross-tenant BOLA/IDOR test harnesses, or immutable audit logs.
- **What delivers real value:** `web-perimeter-owasp-2025-audit` (259L) + `rules/web/security.md` (69L) give a sharp, modern pre-launch HTTP/CDN/Next.js hardening checklist (even explicitly documenting which app-layer checks like BOLA/tenant isolation remain unverified by perimeter probes). `postgres-patterns` (148L) + `database-migrations` (502L) give genuine Postgres/Supabase security & lock-safety rules (`(SELECT auth.uid())` RLS initPlan caching, indexing RLS columns, `REVOKE ALL ON SCHEMA public`, `lock_timeout`, `CONCURRENTLY`).

### B. Persistent Memory, Continuous Learning & Instincts
- **Verdict:** **Do NOT adopt `continuous-learning-v2`; steal `ck` (adapted for `pwsh`) + `unified-memory`'s trust-boundary rules.**
- **Under the hood:**
  - `continuous-learning-v2` fires a PreToolUse/PostToolUse hook (`observe.sh`) on *every* tool call, appends JSONL observations, spawns a background Haiku observer daemon to cluster them into confidence-scored YAML instincts (`0.3–0.9`), and runs Python `instinct-cli.py` to promote instincts into skills. Beyond being over-engineered, **it does not work on native Windows** (Job Objects kill the detached observer per issue #2489).
  - `unified-memory` (`ecc-memory-mcp`) has an excellent trust architecture—repo-local `.ecc/memory/project/` with fail-closed `.gitignore`, create-only unreviewed capture, secret-shape rejection, and *"recall is evidence, not certainty"*—but requires globally installing `ecc-universal` and running a persistent MCP server.
  - `ck` (Context Keeper) is the leanest deterministic model: zero daemons, zero MCP servers, one Node.js store (`context.json` + auto-rendered `CONTEXT.md`), ≈100-token resume brief, explicit manual `/ck:save` capturing `summary`, `leftOff`, `nextSteps`, `{what, why}` decisions, and `blockers`. Easily ported to a tiny native `pwsh`/Node workflow in Antigravity 2.0 (alongside Antigravity's built-in `/learn`).

### C. Concrete Architecture Patterns (Backend, Frontend, DB, API)
- **Verdict:** **Cherry-pick DB/ORM/API specs (`prisma-patterns`, `postgres-patterns`, `database-migrations`, `api-design`, `fastapi-patterns`); skip `backend-patterns` & `frontend-patterns`.**
- `prisma-patterns` (401L) is a genuine production gem—catching subtle runtime traps (`updateMany` skipping `@updatedAt`, soft-delete leaks on `findUniqueOrThrow`, 5s `$transaction` ceiling, serverless PgBouncer `connection_limit=1`, `migrate dev` data loss). Combined with `postgres-patterns`, `database-migrations`, `api-design`, and `fastapi-patterns`, these concretely ground Matt Pocock's high-level `codebase-design` + `setup-ts-deep-modules` in real PostgreSQL/Prisma/REST/FastAPI invariants.
- Conversely, `backend-patterns` (562L) and `frontend-patterns` (657L) are bloated, dated grab-bags with Polymarket copy-paste examples, legacy `NextApiHandler`, in-memory `JobQueue`, and `framer-motion` imports that directly contradict ECC's own `motion-foundations`. `hexagonal-architecture` and `module-governance` largely duplicate Matt's `codebase-design` + `domain-modeling`.

### D. UI/UX & Design Craft
- **Verdict:** **Surprise standout of the repo—fills ≈65% of Gap D (anti-slop design engineering & accessibility), while leaving cognitive/behavioral UX psychology open.**
- Far ahead of Repos #1 & #2. Together, `rules/web/design-quality.md`, `frontend-design-direction`, `make-interfaces-feel-better`, `motion-foundations`, and `accessibility` enforce: (1) explicit visual tone separation between dense, quiet ERP/CRM workspaces and expressive public landing pages; (2) a mandatory **6-state UI contract** including **`Permission`** states for RBAC-gated views; (3) hard physical craft rules (concentric radii, `tabular-nums` for financial/ERP tables, optical alignment, 40–44px hit areas, `motion/react` SSR-safe springs, WCAG 2.2 AA); and (4) a local JSON/screenshot **Rendered Finish Gate** (`scripts/check-evidence.js`).
- **Still missing:** Deep human-psychology UX frameworks (cognitive load / progressive disclosure for complex ERP forms, Fitts'/Hick's/Jakob's laws, conversion & trust psychology for landing pages, information architecture heuristics). `ui-canvas` (loopback visual editor on `127.0.0.1:4517`) is clever but requires `ecc-universal` and overlaps with Antigravity's `browser` subagent + Matt's `prototype/UI.md`.

---

## 5. Bloat, Overlap & Risk Warnings
- **Context & Discovery Bomb:** Installing ECC via `install.ps1` floods `.agents/rules/` with `always_on` common rules (571L of generic coding/testing/git rules already covered by your workflow), adds up to 328 skill descriptions to skill discovery, 72 agents, 99 workflows, and 33 MCP servers (ECC's own `mcp-servers.json` warns *"Keep under 10 MCPs enabled"*).
- **Direct Collisions with Repos #1 & #2:** Drop `tdd-workflow` (594L), `tdd-guide`, `verification-loop` (150L), `delivery-gate` (133L), `code-reviewer` (323L), `commands/code-review.md` (289L), `commands/plan.md`, `blueprint`, `orch-*` (6 skills), `prp-*` (5 commands), `context-and-decisions`, `architecture-decision-records`, `agent-introspection-debugging`, `council`, `santa-method`, and `gan-style-harness`. All are noisier duplicates of your locked-in Repo #1/#2 set.
- **Antigravity 2.0 Hook Failure Modes:**
  1. **Silent bypass bug:** `antigravity-hook-bridge.js` does not map Antigravity's `write_file`/`edit_file` or `args.Path`, silently skipping all file-based guards.
  2. **Fail-open hazard:** Antigravity 2.0 user/workspace `PreToolUse` hooks **fail open** on non-zero exit codes or malformed stdout. Any raw ECC script relying on `process.exit(2)` without emitting valid `{ "decision": "deny", "reason": "..." }` with exit 0 provides zero protection.
  3. **High-friction trap:** `scripts/hooks/gateguard-fact-force.js` (2,848L!) intentionally blocks the *first* Edit/Write/Bash call to force fact recitation—avoid completely.
- **Supply-Chain / Telemetry Risk in `mcp-configs/mcp-servers.json`:** Uses unpinned `@latest` npx packages (`@supabase/mcp-server-supabase@latest`, `@upstash/context7-mcp@latest`, `@magicuidesign/mcp@latest`) and lists third-party cloud memory/upload services (`memxus`, `mnemosyne-os` with Telegram upload).

---

## 6. Preliminary Recommendation for My Stack

### Must-Keep Files (Cherry-Pick Raw Markdown — On-Demand Skills + 2 Glob Rules)
- **Database & API Engineering (Gap A + C):**
  - `skills/postgres-patterns/SKILL.md`
  - `skills/database-migrations/SKILL.md` *(trim Django/Go sections)*
  - `skills/prisma-patterns/SKILL.md`
  - `skills/api-design/SKILL.md` *(trim Django/Go sections)*
  - `skills/fastapi-patterns/SKILL.md` *(keep if using FastAPI)*
- **Web Perimeter Security (Gap A):**
  - `skills/web-perimeter-owasp-2025-audit/SKILL.md` *(adapt `curl`/TLS commands for `pwsh` or run in Git Bash)*
  - `rules/web/security.md` *(install with `trigger: glob` on web/Next.js files)*
- **UI/UX Design Engineering & Accessibility (Gap D):**
  - `skills/frontend-design-direction/SKILL.md` + `skills/frontend-design-direction/scripts/check-evidence.js`
  - `skills/make-interfaces-feel-better/SKILL.md`
  - `skills/motion-foundations/SKILL.md`
  - `skills/accessibility/SKILL.md`
  - `rules/web/design-quality.md` *(install with `trigger: glob` on `**/*.{tsx,jsx,css,html}`)*

### Optional / Pattern-Steal Only (Do Not Install Raw)
- `skills/ck/SKILL.md` + `skills/ck/scripts/` — Strongest lean cross-session memory base (≈100-token startup brief); port Bash heredocs/`$HOME` to `pwsh` or rebuild as a tiny workspace handoff script.
- `skills/unified-memory/SKILL.md` — Steal its 4 trust-boundary rules (fail-closed `.gitignore`, secret-shape rejection, unreviewed create-only capture, *"recall is evidence, not certainty"*) without installing `ecc-universal` MCP.
- `agents/database-reviewer.md` — Merge its 100-line review checklist into `postgres-patterns` or invoke on demand.
- `skills/design-system/SKILL.md` — Optional lightweight token-audit prompt alongside `frontend-design-direction`.
- `skills/safety-guard/SKILL.md` & `skills/hookify-rules/SKILL.md` — Good declarative directory-freeze & regex-guard concepts, but only enforce via a custom, properly patched Antigravity `PreToolUse` hook (fixing `write_file`/`edit_file`/`args.Path` and emitting `{ "decision": "deny" }` with exit 0).
- `skills/strategic-compact/SKILL.md` — Only steal the reminder to persist plans to disk before `/compact` (rest overlaps Matt's `PHASE-BOUNDARIES.md`).

### Drop / Ignore
- **All 16 irrelevant language rule packs & ≈181 non-TS/vertical skills** (`golang`, `rust`, `java`/`spring`, `kotlin`, `swift`, `dart`, `cpp`, `csharp`, `fsharp`, `ruby`, `php`, `perl`, `vue`, `nuxt`, `angular`, `arkts`, `godot`, Solana/DeFi, HIPAA, Cisco, logistics, PubMed, video/social).
- **`skills/continuous-learning-v2/`** — Over-engineered hook/daemon pipeline and broken on native Windows (#2489).
- **`skills/security-review/`, `agents/security-reviewer.md`, `skills/security-scan/`** — Generic OWASP 101 + Solana bloat; AgentShield only audits `.claude/` dotfiles.
- **`skills/backend-patterns/`, `skills/frontend-patterns/`** — Dated Polymarket boilerplate, legacy Pages Router & `framer-motion` (contradicts `motion-foundations`).
- **`skills/hexagonal-architecture/`, `skills/module-governance/`, `skills/ui-canvas/`** — Overlaps Repo #1 (`codebase-design`, `domain-modeling`, `prototype/UI.md`) or requires `ecc-universal`.
- **All duplicate workflow/review/TDD/orchestration assets** (`tdd-workflow`, `verification-loop`, `delivery-gate`, `code-reviewer`, `commands/`, `orch-*`, `prp-*`, `blueprint`, `council`, `gateguard`).
- **`rules/common/*`, `rules/typescript/*`, `hooks/hooks.json`, `mcp-configs/mcp-servers.json`, `install.ps1` full install** — Always-on token bloat, Claude coupling, unpinned MCPs, and buggy `antigravity-hook-bridge.js`.
