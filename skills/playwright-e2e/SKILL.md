---
name: playwright-e2e
description: Use when running multi-role browser E2E tests, mocking network APIs, capturing visual regression screenshots, or debugging failures with playwright-cli and Playwright Trace Viewer.
---

# Playwright E2E, Multi-Role Verification & Trace Debugging

Drive real browser workflows deterministically across multiple authenticated roles, network mocks, and trace recordings.

## Progressive References
- **Playwright CLI workflows & multi-session automation:** `references/playwright-cli/SKILL.md` (plus its `references/` subfolder).
- **Trace capture, inspection & failure triage:** `references/playwright-trace/SKILL.md`.

## Cross-Platform Operating Notes (Windows `pwsh` / macOS / Linux)
- Prevent HTML report servers from hanging your shell: `PLAYWRIGHT_HTML_OPEN=never` (`bash`/`zsh`) or `$env:PLAYWRIGHT_HTML_OPEN='never'` (Windows `pwsh`).
- Pass URLs containing `&` query strings safely: single-quote them in `bash`/`zsh` and PowerShell 7 (`'https://host/path?a=1&b=2'`), or use `--%` (stop-parsing token) in PowerShell.
- Use separate storage states / named sessions (`-s=admin`, `-s=tenant_b`) to verify cross-tenant RBAC and isolation without cookie bleed.
- Never hardcode `waitForTimeout()` sleeps — wait on deterministic locators, network responses, or URL state.
- Run targeted single-spec verifications during iteration, then run the full impacted suite before claiming done.
