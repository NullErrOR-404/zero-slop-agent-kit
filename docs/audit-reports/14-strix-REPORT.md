# Technical Audit: `usestrix/strix` (`14-strix`)

## 1. Executive Summary
- **Identity & Scale:** `strix-agent` `v1.8.0` (**Apache 2.0**), Python `>=3.12` + Go Bubble Tea TUI + React viewer + Kali Linux Docker sandbox (`561` text files / `136,744` lines: `~72k` engine/viewer, `42.3k` tests, `15.3k` internal playbooks/prompts [`78` playbooks in `strix/skills/` + `606L` Jinja prompts], `1,025L` across `9` top-level `skills/*/SKILL.md` CLI wrappers).
- **What It Actually Is:** An external multi-agent autonomous DAST/SAST penetration testing CLI (local Docker + BYOK LLM) with a paid managed cloud (`strix cloud` at `app.strix.ai`)—**not** an MCP server or native Antigravity plugin.
- **Native Windows (No-Docker) Fit:** Local OSS execution is **blocked** on your no-Docker Windows setup (`strix/runtime/backends.py` only ships `"docker"` with a `kalilinux/kali-rolling` container). Running it requires either GitHub Actions `ubuntu-latest` + BYOK API keys or paid Strix Cloud.
- **Hidden Gem (Gap #1 Breakthrough):** Its **78 internal Apache-2.0 playbooks (`strix/skills/`)** are remarkably deep, 2025/2026-current, and tool-agnostic—directly nailing multi-tenant ERP RBAC/BFLA, IDOR/BOLA, business logic, mass assignment, race conditions, Next.js 16, FastAPI, and Supabase RLS.
- **Verdict:** **SKIP local CLI runtime; HARVEST 12 internal playbooks (`~2,295L`)** into a single consolidated on-demand Antigravity security skill (after cross-checking Repo #15).

---

## 2. Architecture, Cost & Native Windows (`pwsh`) Portability
- **How It Actually Runs:**
  - **Local OSS Mode (`strix -n -t ...`):** Orchestrates a multi-agent graph via `openai-agents` + `litellm`, spawning a `kalilinux/kali-rolling` Docker container (`containers/Dockerfile`, 333L) preloaded with **25+ offensive binaries**: `caido-cli 0.56.0` (MITM proxy), `nuclei`, `nmap`, `sqlmap`, `ffuf`, `katana`, `httpx`, `subfinder`, `naabu`, `interactsh`, `opengrep 1.31.0` (+ offline rules), `trivy 0.76.1`, `gitleaks`, `trufflehog`, `ast-grep`, `tree-sitter`, `agent-browser` + Chromium, `jwt_tool`, `arjun`, `dirsearch`, `wafw00f`, `wapiti`, `bandit`, and `retire`.
  - **External Billing / BYOK Required:** Local runs require an external LLM key (`STRIX_LLM` + `LLM_API_KEY` via OpenRouter, Vercel AI Gateway, OpenAI, Anthropic, Vertex, Bedrock, or local Ollama) or ChatGPT Plus/Pro OAuth (`strix auth login chatgpt`)—**separate billing outside Antigravity**.
  - **Cloud Mode (`strix cloud`):** Runs on `app.strix.ai` with zero Docker/LLM key, using paid credits (`strix cloud billing topup` / Stripe), uploading local source (`--source .`) or scanning DNS-verified staging domains.
- **Antigravity 2.0 Integration:**
  - Ships **no MCP server** (Strix is an MCP *client* reading `~/.strix/mcp-servers.json`) and no `.antigravity-plugin/`.
  - Ships **9 top-level `skills/*/SKILL.md`** (`npx skills add usestrix/strix`), all thin launchers instructing a coding agent to invoke `strix -n` or `strix cloud` and parse `strix_runs/<run>/findings.sarif` / `vulnerabilities.json`. Useless on a no-Docker machine unless paying for Strix Cloud.
- **Native Windows (`pwsh`) Compatibility:**
  - **Hard Blocker (Docker Required):** `strix/runtime/backends.py` only registers `"docker"`. `strix/runtime/docker_client.py` injects Linux `NET_ADMIN`/`NET_RAW` caps (for `nmap -sS`), runs `containers/docker-entrypoint.sh` to boot `caido-cli`, and maps `host.docker.internal:host-gateway` to reach host dev servers. On native Windows without Docker Desktop/WSL2, local scans exit `1` immediately.
  - **Installer & Tooling:** Quickstart uses `curl -sSL https://strix.ai/install | bash` (though `uv tool install strix-agent` works on Python 3.12+ for `strix cloud` and `strix view`). `pyproject.toml` pins `pythonPlatform = "Linux"` for Pyright and bundles a Go TUI sidecar (`strix/interface/tui/`).
- **Setup / Operational Effort:** **High** for local Windows execution (requires Docker Desktop + WSL2 + BYOK LLM billing); **Low** for harvesting `strix/skills/*.md` into Antigravity (pure Apache-2.0 Markdown; only 2 files need 6–25 lines of Jinja `{% if coverage_tools %}` stripped).

---

## 3. Inventory of Prompts, Vulnerability Modules & Tools
*Grouped cleanly by runtime layer and playbook category; every high-signal Gap #1 & stack module itemized.*

| Component / Vulnerability Module & Path | Approx. Lines | What It Actually Tests / Enforces (Specifics, no fluff) | Relevance to Multi-Tenant ERPs / CRMs / Web Apps |
| :--- | :--- | :--- | :--- |
| **Core Engine & Sandbox** (`strix/{core,agents,runtime,llm,tools}/`, `containers/Dockerfile`) | ≈72k L (`333L` Dockerfile) | Multi-agent graph (`openai-agents`/`litellm`), Docker Kali sandbox (`NET_ADMIN`/`NET_RAW`, `caido-cli`, `nuclei`, `opengrep`, `agent-browser`), threat-model/coverage/reporting tools, `strix view` local UI, `strix cloud` REST CLI. | Blocked locally (no Docker); situational only in Linux CI (`ubuntu-latest`) or Cloud. |
| **Agent Prompts** (`strix/agents/prompts/{system_prompt,scope}.jinja`) | 606L (572 + 34) | Root pentest orchestration prompt + permissive scope declaration (`scope.jinja` L2–7 trusts all user targets without confirmation). | Internal engine prompt only; **do not harvest** `scope.jinja`. |
| **Top-Level CLI Skills** (`skills/*/SKILL.md` — 9 dirs) | 1,025L total (54–330L ea) | Wrappers (`penetration-testing-with-strix`, `api-security-testing`, `web-app-penetration-testing`, `owasp-top-10-testing`, `managed-pentesting-with-strix`, `ci-security-scanning-with-strix`, `fix-security-vulnerabilities-with-strix`, `application-security-testing`, `find-security-vulnerabilities-in-code`) driving `strix -n` / `strix cloud`. | **Drop** unless you adopt Strix CI/Cloud (`api-security-testing` has a crisp multi-tenant input checklist). |
| `strix/skills/vulnerabilities/broken_function_level_authorization.md` | 154L | **BFLA:** Actor × Action matrix, vertical priv-esc, feature gates enforced only in UI/edge, verb drift (`X-HTTP-Method-Override`), gateway header trust (`X-Role`), **background jobs/webhooks finalize/approve missing re-auth**, cross-tenant admin selector swaps. | **CRITICAL (Gap #1)** — exact ERP RBAC failure modes. |
| `strix/skills/vulnerabilities/idor.md` | 219L | **IDOR/BOLA:** Subject × Object × Action, cross-tenant selectors, **bulk/batch mid-array validation skips**, export/job IDs, projection/expansion bypass (`fields`/`include`/`expand`), signed URL reuse, parser duplicate-key precedence, blind `ETag`/timing diffs. | **CRITICAL (Gap #1)** — #1 multi-tenant ERP/CRM risk. |
| `strix/skills/vulnerabilities/business_logic.md` | 178L | **Domain Invariants:** Ledger conservation, pricing/tax/currency rounding arbitrage, double-refunds, **seat licensing/quota races**, stale privileges after role downgrade, step-skipping/replays, saga/outbox idempotency, missing `tenant_id` in counter updates. | **CRITICAL (Gap #1)** — ERP invoicing/billing/workflows. |
| `strix/skills/vulnerabilities/mass_assignment.md` | 153L | **BOPLA / Field Binding:** Sensitive-field dictionary (`role`, `tenantId`, `seatCount`, `creditBalance`), **Prisma `select:false` doesn't block writes**, nested relation writes, bulk array allowlist bypass, JSON Patch/Merge Patch, content-type switching. | **CRITICAL (Gap #1)** — REST/Next.js/FastAPI DTOs & Prisma. |
| `strix/skills/vulnerabilities/authentication_jwt.md` | 166L | **JWT/OIDC:** RS256→HS256, `alg:none`, `kid`/`jku`/`x5u`/`jwk` injection, `iss`/`aud`/`typ` access-vs-ID token swap, JWKS rollover races, missing refresh-token rotation/reuse detection, `localStorage` vs cookie flags. | **HIGH (Gap #1)** — SSO/JWT/multi-service auth. |
| `strix/skills/vulnerabilities/race_conditions.md` | 181L | **Concurrency/TOCTOU:** Read-modify-write, idempotency key scoped to path not principal, `READ COMMITTED` anomalies, unique-index vs pre-check races, Redis lock without fencing, HTTP/2 last-byte sync, one-time token concurrent consume. | **HIGH (Gap #1)** — ERP inventory, credits, approvals. |
| `strix/skills/frameworks/nextjs.md` | 235L | **Next.js 16/App Router:** `proxy.ts`/`middleware.ts` bypass (`x-middleware-subrequest` CVE-2025-29927), **React2Shell (CVE-2025-55182)**, `use cache`/`cacheTag` tenant leaks, Server Actions (`Next-Action`) auth/IDOR, Edge vs Node drift, `/_next/image` & `next/og` advisories (Aug 2026), `__NEXT_DATA__` over-fetching. | **CRITICAL** — exact frontend/BFF stack; 2026-current. |
| `strix/skills/frameworks/fastapi.md` | 197L | **FastAPI/Starlette:** `Depends` vs `Security` scope bypass, `OAuth2PasswordBearer` presence-only trap, Pydantic `extra="allow"` & coercion, `BackgroundTasks` IDOR, mounted sub-app middleware skip, Starlette URL/form/spooling advisories, missing CSRF, WebSocket handshake-only auth. | **CRITICAL** — exact Python API stack. |
| `strix/skills/technologies/supabase.md` | 275L | **Supabase:** `sb_publishable_`/`sb_secret_` vs legacy `anon`/`service_role` revocation, Edge Function `verify_jwt` traps, `/auth/v1/.well-known/jwks.json`, PostgREST `Prefer: count=exact` & `or=(org_id.eq.other,org_id.is.null)`, `SECURITY DEFINER` + `search_path`, Storage & Realtime RLS gaps. | **CRITICAL** — exact Postgres/Supabase BaaS stack. |
| `strix/skills/analysis/{source_aware_discovery,counterevidence,severity_calibration}.md` (+ `fix_verification.md` 429L) | 966L (216+191+130+429) | **Audit Discipline:** "One root cause ≠ one candidate", "safe sibling proves nothing", "validated-vs-consumed mismatch", 3-state closure (`confirmed` / `ruled_out` / `open_proof_gap`), named-control proof at `file:line`, "argue the other side" pass, realistic severity rubric. | **CRITICAL** — dramatically upgrades static code audits (fixes false positives & silent skips). |
| **Other Vuln Playbooks** (`strix/skills/vulnerabilities/` — 24 remaining files: `sql_injection`, `ssrf`, `xss`, `csrf`, `insecure_file_uploads`, `path_traversal_lfi_rfi`, `llm_prompt_injection`, `agentic_system_security`, `semantic_confusion`, `nosql_injection`, `rce`, `ssti`, `xxe`, `prototype_pollution`, etc.) | 4,925L | Deep exploitation & validation playbooks for classic web/API/LLM classes (142–289L each). | **Optional / Reference** (`insecure_file_uploads`, `ssrf`, `sql_injection`, `csrf` overlap `03` perimeter audit but go deeper). |
| **Other Stack/Cloud/Tooling/Modes** (`frameworks/{django,nestjs,springboot}`, `protocols/{oauth,graphql}`, `cloud/{aws,azure,gcp,k8s}`, `technologies/{auth0,firebase,llm_applications,active_directory,electron,grafana}`, `custom/{source_aware_sast,dependency_cve_scanning,npx_confusion,api_spec_testing}`, `reconnaissance/*`, `tooling/*`, `scan_modes/*`, `coordination/*`) | 6,419L | Stack-specific playbooks (`oauth.md` 190L, `graphql.md` 281L, `npx_confusion.md` 233L), Kali CLI cheatsheets (`ffuf`, `nuclei`, `opengrep`, `agent_browser`), and Strix scan-mode configs. | **Mostly irrelevant** (`oauth.md` 190L & `npx_confusion.md` 233L are nice optional references). |

---

## 4. Deep-Dive on Gap #1 (RBAC, IDOR/BOLA, Multi-Tenant & Prompt Harvest Value)
### A. Dynamic Pentesting vs. Source-Code Auditing
- Static skills (`03` `web-perimeter-owasp-2025-audit`, `06` `ponytail-audit`, `10` semgrep/quality-gate) catch missing middleware, unsafe SQL strings, and obvious header gaps—but **cannot observe runtime behavior**: CDN/Next.js `use cache` cross-tenant collisions, `x-middleware-subrequest` proxy interaction, PostgREST `Prefer: count=exact` blind row leaks, parser differentials (`JSON` vs `form-urlencoded` hitting different FastAPI/Next validators), or HTTP/2 last-byte TOCTOU races on ERP credit/inventory balances.
- Conversely, pure black-box DAST misses unlinked admin routes, `BackgroundTasks` IDOR, and `SECURITY DEFINER` SQL functions. Strix's strongest mode is **grey-box (`-t ./repo -t https://staging...` + 2 tenant tokens + admin token)**, which combines source tracing with live exploit PoCs.

### B. Multi-Tenant RBAC / BOLA / Business-Logic Depth
- Far deeper than anything in Repos `01`–`13`. Concrete ERP/CRM checks explicitly encoded in Strix's playbooks:
  - **BFLA (`broken_function_level_authorization.md`):** Explicit Actor × Action matrices; testing approve/void/refund/impersonate/export/seat-change actions across transports; **batch job create vs. finalize/approve auth drift**; trusting `X-Role`/`X-Organization` headers over JWT claims; client-only feature-flag gates.
  - **IDOR/BOLA (`idor.md`):** Multi-tenant selector swaps (subdomain vs. header vs. path vs. JWT org); **mid-array cross-tenant IDs in bulk update/delete endpoints** (which often validate only `items[0]`); `fields`/`include`/`expand` relation projection leaks; background job result downloads (`export/{jobId}/download`).
  - **Business Logic (`business_logic.md`):** Ledger balance conservation, cross-currency/rounding arbitrage, double-refunds (UI + support tool), **seat-licensing race conditions**, **retaining admin/premium endpoints after role downgrade**, and tenant-scoped counters missing `WHERE tenant_id = ...`.
  - **Stack-Exact Traps (`nextjs.md`, `fastapi.md`, `supabase.md`):** Next.js 16 `proxy.ts`/`use cache` tenant leakage, Server Action `Next-Action` bypasses, FastAPI `Depends` vs. `Security` scopes & `OAuth2PasswordBearer` misuse, Supabase `SECURITY DEFINER` + `search_path` bypasses and `or=(org_id.eq.other,org_id.is.null)` RLS holes.

### C. Harvesting Value Without Docker or BYOK
- **YES—10/10 Harvest ROI.** All 12 target playbooks are **Apache 2.0**, clean Markdown, and almost completely decoupled from Strix's runtime (`broken_function_level_authorization`, `idor`, `business_logic`, `mass_assignment`, `authentication_jwt`, `race_conditions`, `nextjs`, `fastapi`, `supabase`, and `severity_calibration` have **zero** Jinja tags; `source_aware_discovery` and `counterevidence` need only ≈10 lines of `{% if coverage_tools %}` blocks trimmed).
- Combined with your existing Antigravity `browser` subagent and `pwsh` `Invoke-RestMethod` / Playwright / Vitest integration tests, Antigravity can execute both **white-box source audits** (enforcing `confirmed` / `ruled_out` / `open_proof_gap` closure with named controls at `file:line`) AND **local multi-tenant RBAC test suites** against `localhost`—with **zero Docker and zero extra API billing**.

---

## 5. Bloat, Cost & Risk Warnings
- **Autonomous LLM Cost Burn:** Default `--max-turns` is `500` **per agent** across a multi-agent graph; `standard` runs ≈30 min and `deep` runs hours (`skills/penetration-testing-with-strix/SKILL.md` L92–96). Uncapped scans easily burn \$10–\$50+ in external BYOK API credits, and budget-capped runs can still exit `0` (`clean`) even when incomplete (`L110`).
- **Docker/WSL2 Conflict With Your Machine:** Requires Docker Desktop + WSL2 + multi-GB Kali image + `NET_ADMIN`/`NET_RAW` caps—violating your native no-Docker Windows setup.
- **Safety & Scope Hazards:** `strix/agents/prompts/scope.jinja` L7 explicitly tells agents *"Never tell the user a target is outside scope or ask them to confirm."* OSS CLI has **no built-in domain allowlist** (unlike Strix Cloud's DNS verification), and `-t ./local-dir` mounts the repo **writable** into the sandbox (`SKILL.md` L83)—risking unintended local edits if pointed at a dirty tree.
- **License & Telemetry:** Core repo is permissive **Apache 2.0** (safe to harvest with standard Apache attribution notice). Viewer/CLI includes PostHog telemetry (`strix/telemetry/`).

---

## 6. Preliminary Recommendation for My Stack
- **Use as External Pre-Launch CLI?** **Situational (CI-Only / Never Local Windows).** Do **not** install Docker Desktop on Windows for Strix. Only use `strix -n --max-budget 15` on a GitHub Actions `ubuntu-latest` staging workflow (or `strix cloud` for high-stakes client launches) if you specifically want live Caido/Nuclei/HTTP2-race dynamic pentesting before a major ERP production cutover.
- **Harvest Prompt / Playbook Files into Antigravity?** **YES — Hold these 12 Apache-2.0 files (≈2,295L)** to consolidate into **1 single on-demand Antigravity skill** (e.g., `erp-security-audit` with progressive-disclosure `references/`, keeping `<skills>` overhead to 1 description, cross-checked against upcoming Repo #15):
  - **Core Audit Rigor (3 files, strip Jinja `coverage_tools` blocks):**
    - `strix/skills/analysis/source_aware_discovery.md` (216L)
    - `strix/skills/analysis/counterevidence.md` (191L)
    - `strix/skills/analysis/severity_calibration.md` (130L)
  - **Gap #1 Multi-Tenant RBAC & Business Logic (6 files):**
    - `strix/skills/vulnerabilities/broken_function_level_authorization.md` (154L)
    - `strix/skills/vulnerabilities/idor.md` (219L)
    - `strix/skills/vulnerabilities/business_logic.md` (178L)
    - `strix/skills/vulnerabilities/mass_assignment.md` (153L)
    - `strix/skills/vulnerabilities/authentication_jwt.md` (166L)
    - `strix/skills/vulnerabilities/race_conditions.md` (181L)
  - **Exact Stack Playbooks (3 files):**
    - `strix/skills/frameworks/nextjs.md` (235L)
    - `strix/skills/frameworks/fastapi.md` (197L)
    - `strix/skills/technologies/supabase.md` (275L)
  - *(Optional situational refs: `strix/skills/protocols/oauth.md` 190L, `strix/skills/custom/npx_confusion.md` 233L.)*
- **Drop / Ignore:** All 9 top-level `skills/*/SKILL.md` CLI/Cloud wrappers, the Python/Go/Docker runtime (`strix/{core,runtime,interface}/`, `containers/`), `scope.jinja`, and the 64 non-stack/Kali-tool playbooks (`django`, `springboot`, `active_directory`, `electron`, `ffuf`, `nmap`, etc.).
