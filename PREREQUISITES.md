# Prerequisites

This starter kit relies on four lightweight CLI tools: **`uv`**, **`node`**, **`playwright-cli`**, and **`ffmpeg`**.

## Windows (`pwsh` + `winget` / `npm`)

```powershell
# 1. uv (Python runtime & script runner)
winget install --id astral-sh.uv -e

# 2. Node.js LTS (includes npm)
winget install --id OpenJS.NodeJS.LTS -e

# 3. ffmpeg (frame extraction & motion-diff verification)
winget install --id Gyan.FFmpeg -e
```

Restart your terminal so `PATH` refreshes, then install `playwright-cli`:

```powershell
# 4. playwright-cli (multi-role browser automation & QA)
npm install -g @playwright/cli
```

## macOS (`brew` / `npm`)

```bash
# 1–3. uv, Node.js LTS, and ffmpeg
brew install uv node ffmpeg

# 4. playwright-cli
npm install -g @playwright/cli
```

## Linux (`bash`/`zsh`)

### Debian / Ubuntu

```bash
# 1. uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Node.js LTS (via NodeSource or nvm) & ffmpeg
sudo apt-get update && sudo apt-get install -y ffmpeg nodejs npm

# 3. playwright-cli
npm install -g @playwright/cli
```

### Fedora / RHEL

```bash
# 1. uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Node.js & ffmpeg
sudo dnf install -y nodejs npm ffmpeg

# 3. playwright-cli
npm install -g @playwright/cli
```

## Verify Installation

Run these commands in your terminal (`pwsh`, `bash`, or `zsh`) — all four should print a version and exit `0`:

```bash
uv --version
node --version
playwright-cli --version
ffmpeg -version
```

> **Optional (Document Skills):** If you plan to use the `docx`, `xlsx`, or `pdf` skills for legacy `.doc`/`.xls` conversion or formula recalculation, also install LibreOffice (`soffice`):
> - Windows: `winget install --id TheDocumentFoundation.LibreOffice -e`
> - macOS: `brew install --cask libreoffice`
> - Linux (Debian/Ubuntu): `sudo apt-get install -y libreoffice`
