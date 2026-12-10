# Prerequisites & Autonomous Tooling

## 1. Core Local CLI Prerequisites (Required)

This starter kit relies on four lightweight local tools: **`uv`**, **`node` (with `npm`)**, **`playwright-cli`**, and **`ffmpeg`**.

### Windows (`pwsh` + `winget` / `npm`)

If PowerShell blocks `.ps1` shims (`npm.ps1`, `playwright-cli.ps1`) with an execution-policy error, allow local/signed scripts for your user first:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

> **Windows UAC & Antivirus Note:** Run your terminal as Administrator so `winget` installs do not hang on a UAC prompt. If Windows Defender or a third-party antivirus/EDR blocks automated PowerShell execution or newly installed binaries (`uv`, `node`, `winget`), add an exclusion/allowlist for your agent and install folders — or pause real-time scanning only during setup and re-enable it immediately after (never uninstall your antivirus).

```powershell
# 1. uv (Python runtime & script runner)
winget install --id astral-sh.uv -e --accept-source-agreements --accept-package-agreements

# 2. Node.js LTS (includes npm)
winget install --id OpenJS.NodeJS.LTS -e --accept-source-agreements --accept-package-agreements

# 3. ffmpeg (frame extraction & motion-diff verification)
winget install --id Gyan.FFmpeg -e --accept-source-agreements --accept-package-agreements
```

Refresh `PATH` (or restart your terminal), then install `playwright-cli`:

```powershell
# 4. playwright-cli (multi-role browser automation & QA)
npm install -g @playwright/cli
```

### macOS (`brew` / `npm`)

```bash
# 1–3. uv, Node.js LTS, and ffmpeg
brew install uv node ffmpeg

# 4. playwright-cli
npm install -g @playwright/cli
```

### Linux (`bash`/`zsh`)

**Debian / Ubuntu:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
sudo apt-get update && sudo apt-get install -y ffmpeg nodejs npm
npm install -g @playwright/cli
```

**Fedora / RHEL:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
sudo dnf install -y nodejs npm ffmpeg
npm install -g @playwright/cli
```

### Verify Core Tools

```bash
uv --version
node --version
npm --version
playwright-cli --version
ffmpeg -version
```

---

## 2. Autonomous Capability: CLIs & MCP Servers (Ask User Prior)

To work end-to-end autonomously (creating repos, branching databases, configuring secrets, deploying previews, and inspecting live apps), the agent should **ask the user first** which services they use and verify/connect only those:

| Capability | CLI Install & Auth Check | MCP Server / Plugin |
| :--- | :--- | :--- |
| **Git & GitHub** | `gh --version` · `gh auth status` (`gh auth login`)<br>Win: `winget install --id GitHub.cli -e` · macOS: `brew install gh` | GitHub MCP (`github`) |
| **Hosting / Edge** *(pick what you use)* | **Cloudflare:** `npm i -g wrangler` (`wrangler whoami`)<br>**Vercel:** `npm i -g vercel` (`vercel whoami`)<br>**Netlify:** `npm i -g netlify-cli` (`netlify status`) | Official Cloudflare, Vercel, or Netlify MCP/plugin |
| **Managed Postgres** *(pick what you use)* | **Neon:** `npm i -g neonctl` (`neonctl me`)<br>**Supabase:** `npm i -g supabase` (`supabase status`) | Official Neon or Supabase MCP/plugin |
| **Live Browser & Perf** | `playwright-cli --version` (installed above) | Chrome DevTools MCP or Antigravity built-in `/browser` |
| **Optional Integrations** | `stripe --version` (billing), `rg --version` (fast code search), `jq --version` | Context7 (live docs), Stripe, Figma, Linear, or Notion MCP |

> **Optional (Document ETL Skills):** If you use the `docx`, `xlsx`, or `pdf` skills for legacy `.doc`/`.xls` conversion or Excel formula recalculation, also install LibreOffice (`soffice`):
> - Windows: `winget install --id TheDocumentFoundation.LibreOffice -e`
> - macOS: `brew install --cask libreoffice`
> - Linux (Debian/Ubuntu): `sudo apt-get install -y libreoffice`
