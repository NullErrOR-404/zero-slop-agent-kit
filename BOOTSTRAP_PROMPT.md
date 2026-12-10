# Zero-Slop Agent Kit — Universal Bootstrap Prompt

> [!IMPORTANT]
> **Before you paste this prompt (or hand this GitHub URL to your agent):**
> 1. **Enable full autonomy** so the agent can install tools and run validation without stalling on every shell approval:
>    - **Antigravity 2.0**: Enable **Turbo Mode** (auto-approve terminal commands)
>    - **Claude Code**: Launch with `claude --dangerously-skip-permissions`
>    - **OpenAI Codex CLI**: Launch with `codex --dangerously-bypass-approvals-and-sandbox`
> 2. **Windows users**:
   - Open your agent or terminal **as Administrator** (or temporarily lower UAC) so `winget` installs do not stall on a hidden UAC dialog.
   - If PowerShell blocks `.ps1` shims (`npm`, `playwright-cli`), run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
   - If Windows Defender or third-party antivirus/EDR blocks agent-spawned PowerShell commands or downloads, **allow/whitelist the agent & install folders** (or temporarily pause real-time scanning only during installation and re-enable right after — never delete your antivirus).

You can either **paste just the GitHub URL** (`https://github.com/NullErrOR-404/zero-slop-agent-kit`) with *"Install and set up my machine using this repo's README"*, OR paste the self-contained prompt below directly into **Antigravity 2.0**, **Claude Code**, or **Codex CLI**:

---

```text
Install, configure, and verify the Zero-Slop Agent Kit (https://github.com/NullErrOR-404/zero-slop-agent-kit) on this machine so my coding agent(s) are 100% ready for autonomous end-to-end work. Detect my OS and shell (Windows `pwsh`, macOS, or Linux `bash`/`zsh`) and run every step below in order:

1. **Pre-Flight Autonomy, Elevation & Source Check**:
   - If this repo is not already open locally as the current workspace, clone `https://github.com/NullErrOR-404/zero-slop-agent-kit.git` into a clean local folder (e.g., `./zero-slop-agent-kit/`) and work from there.
   - Confirm whether this session can execute shell commands autonomously without stalling (remind me to enable Antigravity Turbo Mode, `claude --dangerously-skip-permissions`, or `codex --dangerously-bypass-approvals-and-sandbox` if commands require manual approval).
   - On Windows, check:
     - **Elevation**: whether the shell is Administrator (if `winget` installs are needed and not elevated, warn about UAC).
     - **PowerShell ExecutionPolicy**: run `Get-ExecutionPolicy`; if `Restricted` or `AllSigned`, prompt/run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` so `.ps1` shims (`npm`, `playwright-cli`) work cleanly.
     - **Antivirus / EDR blocks**: if any PowerShell command or `winget`/`uv`/`node` download is blocked or quarantined by Windows Defender or third-party antivirus, stop and ask me to **allow/whitelist the agent and install paths** (or temporarily pause real-time protection during setup and re-enable it immediately afterward, or run the printed install commands manually in my own terminal — never tell me to delete my antivirus).

2. **Autonomous Machine Readiness — Ask Prior About CLIs & MCP Servers**:
   - First audit which developer CLIs and MCP servers are already installed and authenticated on this machine (e.g., `git`, `gh auth status`, `rg`, `jq`, `wrangler`/`cf`, `vercel`, `netlify`, `neonctl`, `supabase`, plus active MCP servers/plugins in my agent settings).
   - **Before installing optional cloud tooling, ask me first** which services I want connected for autonomous end-to-end workflows:
     - Git hosting (`gh` CLI + GitHub MCP)
     - Deployment / hosting (Cloudflare `wrangler`/`cf` + MCP, Vercel CLI + MCP, or Netlify CLI + MCP)
     - Database (Neon `neonctl` + MCP, Supabase CLI + MCP, or local Postgres/SQLite)
     - Optional productivity/docs MCPs (Chrome DevTools MCP, Context7, Stripe, Figma, Linear, Notion)
   - For every CLI or MCP I choose that is missing or signed out, install the CLI (or print the exact MCP/plugin connection command) and walk me through authenticating (`gh auth login`, `wrangler login`, `neonctl auth`, or connecting the MCP in my agent's Plugins/MCP settings) so the machine is completely ready before we finish.

3. **Auto-Detect & Install Core Local Prerequisites**:
   - Check `PATH` for: `uv`, `node`, `npm`, `playwright-cli`, and `ffmpeg`.
   - Automatically install any missing core tool using the native package manager for my OS (matching `./PREREQUISITES.md`):
     - **Windows (`pwsh`)**: `winget install --id astral-sh.uv -e --accept-source-agreements --accept-package-agreements`, `winget install --id OpenJS.NodeJS.LTS -e --accept-source-agreements --accept-package-agreements`, `winget install --id Gyan.FFmpeg -e --accept-source-agreements --accept-package-agreements`, then refresh `PATH` from Machine + User environment variables and run `npm install -g @playwright/cli`.
     - **macOS (`zsh`/`bash`)**: `brew install uv node ffmpeg`, then `npm install -g @playwright/cli`.
     - **Linux (`bash`/`zsh`)**: install `uv` via `curl -LsSf https://astral.sh/uv/install.sh | sh`, install `nodejs`, `npm`, and `ffmpeg` via `apt-get` (Debian/Ubuntu) or `dnf` (Fedora/RHEL), refresh `PATH`, then `npm install -g @playwright/cli`.
   - Print the verified version of all 5 tools (`uv`, `node`, `npm`, `playwright-cli`, `ffmpeg`).

4. **Auto-Detect Installed Agents, Back Up & Install Kit**:
   - Detect every supported agent present on this machine:
     - **Antigravity 2.0** if `~/.gemini` exists (or if I am running inside Antigravity) → install `./GEMINI.md` to `~/.gemini/GEMINI.md` and all 21 folders from `./skills/` to `~/.gemini/config/skills/`.
     - **Claude Code** if `~/.claude` exists or `claude` is on `PATH` (or if I am running inside Claude Code) → install `./CLAUDE.md` to `~/.claude/CLAUDE.md` and all 21 folders from `./skills/` to `~/.claude/skills/`.
     - **OpenAI Codex CLI** if `~/.codex` exists or `codex` is on `PATH` (or if I am running inside Codex CLI) → install `./AGENTS.md` to `~/.codex/AGENTS.md` and all 21 folders from `./skills/` to `~/.codex/skills/`.
   - Before overwriting any detected agent target, back up its existing brain file (`GEMINI.md` / `CLAUDE.md` / `AGENTS.md`) and existing `skills/` directory into a timestamped folder (e.g., `<agent-home>/backup-YYYYMMDD-HHMMSS/`).
   - Copy all 21 skill folders cleanly (excluding `__pycache__`, `*.pyc`, and `.env*`).

5. **Self-Verify (21/21 Skills + All 8 Utility Scripts)**:
   - Set `PYTHONDONTWRITEBYTECODE=1` and `DO_NOT_TRACK=1` (`$env:PYTHONDONTWRITEBYTECODE='1'; $env:DO_NOT_TRACK='1'` on Windows `pwsh`).
   - For EVERY installed agent target, run `uv run <skills-dir>/meta-and-retro/scripts/quick_validate.py <skill-dir>` across all 21 installed skills and confirm `21 passed, 0 failed (exit 0)`.
   - Smoke-test all 8 utility scripts against the primary installed `<skills-dir>` and confirm `PASS (exit 0)` for every check:
     1. `node <skills-dir>/landing-and-seo/scripts/copy-lint.mjs --help`
     2. `uv run --with numpy --with pillow python -B <skills-dir>/motion-and-ui-resilience/scripts/color.py --help`
     3. `uv run python -B <skills-dir>/landing-and-seo/ui-ux-pro-max/scripts/search.py --help`
     4. `node <skills-dir>/repo-audit-and-debt/scripts/ponytail-map.js <skills-dir>/writing-plans`
     5. macOS/Linux: `DO_NOT_TRACK=1 <skills-dir>/impeccable/scripts/impeccable --version` | Windows (`pwsh`): `$env:DO_NOT_TRACK='1'; & "<skills-dir>/impeccable/scripts/impeccable.cmd" --version`
     6. `node -c <skills-dir>/motion-and-ui-resilience/scripts/web-frames.mjs`
     7. `node -c <skills-dir>/motion-and-ui-resilience/scripts/frame-diff.mjs`
     8. `node -c <skills-dir>/impeccable/scripts/snapshot.mjs`
   - Print a compact PASS/FAIL summary table (core dependencies, connected CLIs/MCPs, backup paths, installed agents, 21/21 validation, 8/8 smoke tests), then tell me clearly to **restart my agent(s)** so the new global brain rules and skills activate.
```
