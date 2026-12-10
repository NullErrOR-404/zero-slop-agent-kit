# Audit Report: `19-playwright` (`microsoft/playwright` v1.66.0-next)

## 1. Executive Summary
- **Identity & Scale:** Official **`microsoft/playwright` v1.66.0-next** monorepo (Apache-2.0, Node `>=20`) — **2,717 non-binary files, 852,132 lines (≈8.38M tokens)** total, of which **only 23 files (3,157L, ≈29.6K tokens)** are official user-facing agent skills (`packages/playwright-core/src/tools/skills/`), **9 files (821L)** are Playwright Test Agents, **21 files (4,320L)** are internal Playwright-maintainer `.claude/skills/`, and the rest is core runtime/CLI/MCP/tests/docs.
- **Core Value Proposition:** Unifies **`playwright-cli`** (102 terminal commands backed by a persistent daemon that writes accessibility snapshots to disk instead of stdout), **`playwright-trace`** (headless CLI forensics on `.zip` test traces), and **`playwright-component-testing`** (built-in `mount` fixture + Vite gallery) inside standard Playwright (`playwright >= 1.59` / `@playwright/cli`).
- **Gap Coverage:** **Decisively closes Gap 1 (Automated E2E & Multi-Role ERP Verification)** with an 80–95% per-turn token reduction vs. MCP/screenshot loops, native multi-role isolated sessions (`-s=admin`, `-s=tenant-b`, `state-save`/`state-load`, `--isolated-context`), API `route` mocking, and CLI-driven `plan → generate → heal` (`--debug=cli` + `attach`). Does **not** address Gap 2 (ERP data-grid UI ergonomics) or Gap 3 (memory).
- **Verdict:** **`Must-Keep` (2 Official Skills + npm CLI; Drop Monorepo & MCP Server)** — install `@playwright/cli` (or use local `npx playwright cli` + `npx playwright trace`) and copy only `playwright-cli` + `playwright-trace` skills; skip Playwright MCP and all internal `.claude/skills/`.

## 2. Architecture & Antigravity 2.0 Portability

### How It Actually Runs
- **Client → Persistent Daemon → Browser:** `playwright-cli` (`cli-client/`) spawns a detached Node daemon (`cli-daemon/daemon.ts` running `BrowserBackend`) per named session (`-s=<name>`, default `default`). Commands talk to the daemon over IPC (`net.createConnection`), reusing the live browser/context across shell calls with near-zero startup latency. Headless daemons auto-exit after **1 hour idle** (`defaultIdleTimeout = 3600000ms`, configurable via `--idle-timeout`).
- **State, Auth & Artifacts:** Default sessions are in-memory (safe); `--persistent` or `--profile=<dir>` persists user data. `state-save`/`state-load` serialize Playwright `storageState` (cookies + `localStorage`). Every interactive command auto-emits runnable Playwright TypeScript (`getByRole(...)`) and writes YAML accessibility snapshots to `.playwright-cli/page-<ts>.yml` (auto-added to `.gitignore` by `initWorkspace`, bounded by `outputMaxSize` LRU cleanup).
- **Two Separate Runtimes Shipped Here:** (1) **CLI + Skills (`playwright-cli`, `playwright-trace`)** — zero MCP overhead, shell-invoked; (2) **MCP Servers (`run-mcp-server`, `run-test-mcp-server`)** — expose 36–83 `browser_*` + 9 `playwright-test` tools for Claude/Codex/VS Code `init-agents`. **Use (1), skip (2).**

### Token Economics (Measured from Source)
| Mode | Always-On Schema / Metadata | Per-Action Output | Snapshot Mechanism |
| --- | --- | --- | --- |
| **`playwright-cli` + `playwright-trace` Skills** | **≈80 tokens** (2 skill frontmatter lines; zero MCP tools) + **4,220 tok** on-demand (`SKILL.md`) | **≈30–120 tokens** (page URL/title + generated TS + `.playwright-cli/page-*.yml` file link) | `backend/response.ts` (`skillMode: true`) writes full YAML ARIA tree to disk; agent reads only needed slices via `find "text"` (3-line grep context), `snapshot --depth=4`, `snapshot "#main"`, or `--raw` |
| **Playwright MCP (`run-mcp-server` + `run-test-mcp-server`)** | **≈6,000–14,000 tokens** always-on (**36 core** to **83 total** `browser_*` tools + **9** `playwright-test` tools) | **≈1,500–8,000+ tokens** when inline YAML snapshots/DOM return per tool call | Returns full ARIA snapshots inline in MCP tool responses by default |
| **Antigravity Built-In `browser` Subagent** | **0 tokens** (delegated subagent) | Isolated subagent context, but burns vision tokens on screenshots + subagent turn latency | Visual/DOM subagent loop; cannot natively run `npx playwright test --debug=cli` or emit Playwright TS locators |

### Native Windows (`pwsh`) Compatibility
- **First-Class Windows Engine Support:**
  - **IPC:** Uses native Windows Named Pipes (`\\.\pipe\pw-<userHash>-<domain>-<name>` in `packages/utils/fileUtils.ts:161`) instead of Unix sockets.
  - **Session Registry & Spawn:** Stores daemon metadata in `%LOCALAPPDATA%\ms-playwright\daemon` (`cli-client/registry.ts:154-155`) and spawns daemons with `windowsHide: true` (`cli-client/session.ts:160`).
  - **Browser Detection:** `findOrInstallDefaultBrowser()` (`cli-daemon/program.ts:150-162`) detects installed system **Chrome** then **Edge (`msedge`)** before falling back to downloading Chromium.
  - **Process Cleanup:** `playwright-cli kill-all` runs native PowerShell `Get-CimInstance Win32_Process | Where-Object { $_.CommandLine -like '*cliDaemon.js*' ... } | Stop-Process -Force` (`cli-client/program.ts:376-395`).
  - **Antigravity Skill Path:** `utils/installSkills.ts:28-37` natively supports `--init-skills agents` → `.agents/skills/<skill>` (and `--init-skills-global agents` → `~/.agents/skills/<skill>`).
  - **URL `&` Escaping:** `playwright-cli/SKILL.md:326-336` explicitly documents PowerShell `playwright-cli --% goto "https://...?a=1&b=2"`.
- **Minor POSIX Friction Inside Docs (Easy Fix):**
  - `SKILL.md` frontmatter has Claude-style `allowed-tools: Bash(...)` (ignored harmlessly by Antigravity, or strip it).
  - Reference docs (`playwright-tests.md`, `test-generation.md`, `session-management.md`, `tracing.md`) show POSIX syntax (`PLAYWRIGHT_HTML_OPEN=never npx playwright test`, `export PLAYWRIGHT_CLI_SESSION=...`, `find ... -mtime +7 -delete`, `diff`). In `pwsh`, use `$env:PLAYWRIGHT_HTML_OPEN='never'; npx playwright test`.
- **Adaptation Effort:** **Low** — add a 5-line Windows `pwsh` note (`$env:PLAYWRIGHT_HTML_OPEN='never'`, `--%` for `&` URLs) and remove the `allowed-tools: Bash(...)` header if desired.

## 3. Complete Skill, Command & Tool Inventory
| Name & File Path | Lines & Est. Tokens | Trigger / Runtime | Exact Concrete Capabilities, Commands & Rules | Overlaps Existing Stack (`01`–`18` / Antigravity `browser`) or Fills a Gap? |
| --- | --- | --- | --- | --- |
| **`playwright-cli`** (`packages/playwright-core/src/tools/skills/playwright-cli/SKILL.md` + 10 `references/*.md`) | 510L entry / 2,331L total (≈4.2K / ≈18.7K tok) | On-demand skill + `playwright-cli` or `npx playwright cli` (`>=1.59`) | **102 CLI commands:** Core (`open`, `goto`, `click`, `fill --submit`, `drag`, `drop`, `upload`, `select`, `check`, `dialog-accept`), Snapshots (`snapshot --depth=4 --boxes "#sel"`, `find --regex`, `eval`, `generate-locator --raw`), Sessions (`-s=<name>`, `tab-new --isolated-context=<id>`, `attach --extension=chrome\|msedge`, `attach --cdp=...`, `list --all`, `close-all`, `kill-all`), State (`state-save`/`state-load`, `cookie-*`, `localstorage-*`, `sessionstorage-*`), Emulation (`set-color-scheme`, `set-reduced-motion`, `set-forced-colors`, `--mobile`, `--device`), Network (`route --status/--body/--body-file/--abort/--upstream`, `requests`, `request <id>`), DevTools (`console`, `run-code`, `tracing-start/stop`, `recording-start/stop`, `video-start`/`video-chapter`/`video-show-actions`, `show --annotate` interactive user markup, `highlight`, `webmcp-list`/`webmcp-call`), PR media (`gh pr comment --attach`), and **`test-generation.md` (`plan → generate → heal` via `npx playwright test --debug=cli` + `attach tw-XXXX`)**. | **Fills Gap 1 (Primary E2E & Token-Lean Browser Verification)**; cleanly outperforms `05` `webapp-testing` and avoids Playwright MCP bloat. |
| **`playwright-trace`** (`packages/playwright-core/src/tools/skills/playwright-trace/SKILL.md` + `tools/trace/*.ts`) | 201L (≈1.7K tok) | On-demand skill + `npx playwright trace` | Zero-browser CLI forensics on `.zip` test traces: `open`/`close`, `summary --json` (metadata, action/network/console/pageError counts), `actions --errors-only --grep`, `action <id>`, `requests --failed --method --grep`, `request <id>` (headers/body/timing), `console --errors-only --browser --stdio`, `errors` (stacks), `snapshot <id> --phase before\|action\|after -- eval\|screenshot`, `attachments`/`attachment <n>`. | **Fills Gap 1 (CI & Local E2E Trace Forensics)**; zero overlap with `01`–`18` or `browser` subagent. |
| **`playwright-component-testing`** (`packages/playwright-core/src/tools/skills/playwright-component-testing/SKILL.md` + 5 refs + React/Vue templates) | 136L entry / 625L total (≈2.6K / ≈9.2K tok) | On-demand skill + `@playwright/test` built-in `mount` fixture | Replaces deprecated `@playwright/experimental-ct-react` with plain Playwright E2E against a Vite story gallery (`*.story.tsx`, `window.mount`/`unmount`, `component.update(newProps)` without remount, hidden-form state capture for callbacks, `reuseContext: true`, `serviceWorkers: 'block'`, `toHaveScreenshot()` on root locator). Next.js requires a standalone Vite dev server config. | **Optional / Situational** (Strong for isolated ERP grid/form component specs; complements `17` `break-ui` & `18` `state-machine`). |
| **Playwright Test Agents** (`packages/playwright/src/agents/*.agent.md`, `*.prompt.md`, `generateAgents.ts`) | 9 files, 821L (≈7.7K tok) | `npx playwright init-agents --loop=claude\|codex\|vscode` + `run-test-mcp-server` | Planner (74L), Generator (88L), Healer (56L) subagent definitions wired to `playwright-test` MCP (`planner_setup_page`, `generator_setup_page`, `generator_read_log`, `generator_write_test`, `test_list`, `test_run`, `test_debug` + `browser_*` tools). | **Redundant with `playwright-cli/references/test-generation.md`** (CLI `plan → generate → heal` gives the identical workflow without MCP schema bloat or Claude/Codex lock-in). |
| **Playwright MCP Servers** (`packages/playwright-core/src/tools/mcp/*`, `packages/playwright/src/mcp/test/*`) | 20 files, 2,869L | `npx playwright run-mcp-server` / `run-test-mcp-server` | Exposes 36 core (83 total) `browser_*` tools + 9 `playwright-test` tools over stdio/HTTP MCP. | **Drop** (High always-on token cost; superseded by `playwright-cli` + Antigravity `browser` subagent). |
| **Internal Contributor Skills** (`.claude/skills/*`: `api-review`, `playwright-audit-deps`, `playwright-bisect-chromium`, `playwright-cherry-pick`, `playwright-dev`, `playwright-devops`, `playwright-release-notes`, `playwright-test-results`) | 21 files, 4,320L (≈46.7K tok) | Playwright core maintainers only | Bisecting Chromium rolls, reviewing Playwright public APIs, cutting releases, auditing Playwright monorepo deps. | **Drop** (100% Playwright-internal maintenance). |

## 4. Deep-Dive: ERP/CRM Verification Fit & Showdown vs. Built-In Browser Tools

### A. `playwright-cli` vs. Antigravity's Built-In `browser` Subagent & Playwright MCP
- **When `playwright-cli` Wins Decisively:**
  1. **Multi-Role & Multi-Tenant ERP Testing:** Run `-s=admin`, `-s=staff`, and `-s=tenant-b` simultaneously (or `tab-new --isolated-context=user-b`), save reusable role auth cookies once via `state-save .auth/admin.json` + `state-load`, and verify RBAC/RLS isolation deterministically without re-logging in.
  2. **Deterministic API Fault & Edge-Case Injection:** `playwright-cli route "**/api/invoices" --resource-type=fetch --status=500` or `--abort=timedout` lets you test optimistic rollback, 409 conflict UI, and empty/error states in 1 command—impossible in the visual `browser` subagent.
  3. **Zero-Fluff Network/Console/DOM Inspection:** `playwright-cli requests`, `request 5` (full payload/headers), `console warning`, `eval`, and `find --regex` inspect dense ERP tables in <100 tokens instead of streaming multi-MB screenshots.
  4. **Token Efficiency vs. Playwright MCP:** Zero always-on tool schemas (saves ≈6K–14K tokens/turn) and file-backed ARIA snapshots (`.playwright-cli/page-*.yml`) avoid blowing up conversation context on 200-row ERP data grids.
- **When Antigravity's Built-In `browser` Subagent Still Wins:** Ad-hoc visual exploration of live external websites, interactive user login/MFA/CAPTCHA handoff in the IDE browser pane, and visual polish checks where seeing the rendered pixels is the primary task. **Use both cleanly:** `browser` subagent for visual/user-in-the-loop browsing; `playwright-cli` + `playwright-trace` for headless ERP verification, API mocking, multi-role testing, and E2E suite engineering.

### B. Multi-Role ERP E2E Testing & Debugging (Not Just Interactive Browsing!)
- Unlike generic agent browsers, `playwright-cli` is a **full Playwright Test authoring & healing loop**:
  - Every CLI click/fill prints the exact semantic locator TypeScript (`await page.getByRole('textbox', { name: 'Email' }).fill(...)`), and `generate-locator e5 --raw` emits resilient assertion locators.
  - **`--debug=cli` + `attach tw-XXXX`** (`references/test-generation.md`) pauses a real `npx playwright test` run (using your `tests/seed.spec.ts` auth fixtures!), lets the agent step through/probe/rehearse fixes live, enforces semantic locators + web-first assertions (`toMatchAriaSnapshot`, `toHaveValue`), bans `networkidle` and sleeps, and reconciles failing tests against `specs/<feature>.plan.md` (asking the user when spec vs. regression is ambiguous).
  - **`playwright-trace`** lets Antigravity diagnose failing CI or local `trace.zip` artifacts purely via CLI (`trace summary --json` → `actions --errors-only` → `requests --failed` → `snapshot <id>`) without launching a GUI trace viewer.
  - **`show --annotate`** launches a local dashboard where you draw boxes and comments on a live ERP screen and Antigravity receives the exact annotated screenshot + region snapshot + notes.

### C. Overlap Check vs. `11-impeccable`, `17-emilkowalski`, and `05` (`webapp-testing`)
- **`11-impeccable` (`detect --cdp` / `shot` / `motion-capture`):** Complementary. `impeccable` runs its 62-rule Rust aesthetic/slop DOM auditor and design-critique screenshots; `playwright-cli` handles functional flows, RBAC auth states, API mocking, and E2E test authoring.
- **`17-emilkowalski` (`fix-layout-shift/scripts/shifts.cjs`):** Complementary. Keep `shifts.cjs` for automated CLS measurement across viewports; `playwright-cli` doesn't compute CLS scores out of the box.
- **`05` (`webapp-testing`):** **Strictly Superseded — Drop `05` `webapp-testing` if held.** `playwright-cli` + `playwright-trace` completely replace ad-hoc Python Playwright wrapper scripts with native TS/Node CLI sessions, semantic locators, and trace forensics.

## 5. Bloat, Security & Risk Warnings
- **Live Personal Browser Profile Exposure (`attach --extension` / `--cdp`):** Attaching to your everyday Chrome/Edge profile exposes real logged-in cookies, banking/cloud tabs, and tokens to agent commands. **Guardrail:** Default to isolated in-memory `playwright-cli open` + synthetic test accounts; only use `attach --extension` when explicitly requested, and always run `detach --close-tabs` afterward.
- **Credential Leakage in Disk Artifacts:** `.playwright-cli/` snapshots, traces (`trace.network` headers/bodies), and `state-save auth.json` contain live JWTs/session cookies. Verify `.playwright-cli/` and `*.auth-state.json` are in `.gitignore` (and delete auth JSONs after runs).
- **Orphaned Chromium Processes on Windows:** Because `monitorSocketPath()` is skipped on `win32` (`daemon.ts:50-51`), a force-killed daemon (`kill-all` targets `cliDaemon.js` PIDs, not child `chrome.exe` PIDs) or a **headed** session (which disables the 1-hour idle timer!) can leave `chrome.exe` running. Always prefer `playwright-cli close` / `close-all` over `kill-all`, and reserve `--headed` for explicit debugging.
- **Snapshot Token Spikes on Huge Grids:** Calling `read_file` on an unfiltered `.playwright-cli/page-*.yml` from a 500-row ERP table can still dump 10K+ tokens. Always prefer `playwright-cli find "<text>"`, `snapshot --depth=4`, or `snapshot "#table-id"` first.
- **Version Drift Note:** Repo #19 is `1.66.0-next` (bleeding edge). Some newest flags (`show --annotate`, `webmcp-*`, `playwright-component-testing` built-in `mount`) require recent Playwright (`>=1.59` for `npx playwright cli`, latest `@playwright/cli` for newest subcommands); verify installed CLI flags with `playwright-cli --help`.

## 6. Preliminary Recommendation for My Stack

### Must-Keep Files / CLI Setup
1. **CLI Runtime (npm, not the monorepo):**
   - Global CLI: `pnpm add -g @playwright/cli@latest` (or per-project `npx playwright cli` + `npx playwright trace` in any project with `@playwright/test >= 1.59`).
2. **Skills (copy directly to `~/.agents/skills/` or install via `playwright-cli install --skills=agents -g`):**
   - `packages/playwright-core/src/tools/skills/playwright-cli/` (`SKILL.md` + `references/*.md` — **add 5-line Windows `pwsh` note** for `$env:PLAYWRIGHT_HTML_OPEN='never'` and `--%` URL escaping).
   - `packages/playwright-core/src/tools/skills/playwright-trace/SKILL.md` (201L — zero-browser trace forensics).

### Optional / Situational Use
- `packages/playwright-core/src/tools/skills/playwright-component-testing/` (`SKILL.md` + `references/gallery-spec.md`, `react.md`, `typing.md`, `templates/react/*` — drop `vue.md`/`migration.md` unless needed): keep in cold archive for isolated component visual/interaction testing of complex ERP data-grid/calendar/modal widgets.

### Drop / Ignore
- **Entire `19-playwright` monorepo checkout** (2,717 files; install via npm instead).
- **Playwright MCP (`run-mcp-server` / `run-test-mcp-server`) & `packages/playwright/src/agents/`** (6K–14K always-on token overhead; fully duplicated by `playwright-cli` + `references/test-generation.md`).
- **All `.claude/skills/*` at root** (21 internal Microsoft Playwright-contributor skills).
- **Drop `05` `webapp-testing`** (if still in hold bucket — fully beaten by `playwright-cli` + `playwright-trace`).
