# Antigravity Starter Kit — Bootstrap Prompt

Open this `antigravity-starter-kit/` folder in Antigravity and paste the entire prompt block below into a new chat.

---

```text
Install and verify the Antigravity Starter Kit from this workspace into my global Antigravity 2.0 setup. Detect my OS and shell (Windows `pwsh`, macOS, or Linux `bash`/`zsh`) and execute every step below in order:

1. **Back Up & Install Global Config**:
   - Create a timestamped backup directory under `~/.gemini/backup-YYYYMMDD-HHMMSS/`.
   - If `~/.gemini/GEMINI.md` already exists, copy it into the backup directory.
   - If `~/.gemini/config/skills/` already exists, copy it into the backup directory.
   - Ensure `~/.gemini/config/skills/` exists, then copy `./GEMINI.md` to `~/.gemini/GEMINI.md` and copy all 21 skill folders from `./skills/` into `~/.gemini/config/skills/` (overwriting cleanly without leaving stale files behind).

2. **Check Prerequisites**:
   - Check whether `uv`, `node`, `playwright-cli`, and `ffmpeg` are available on `PATH` and print their detected versions.
   - For any missing tool, print the exact install command for my OS from `./PREREQUISITES.md` (do not silently skip missing tools).

3. **Validate All 21 Installed Skills & Smoke-Test Utility Scripts**:
   - Run `quick_validate.py` via `uv run` against every skill directory inside `~/.gemini/config/skills/` (set `PYTHONDONTWRITEBYTECODE=1` so no `__pycache__` clutter is left behind) and confirm all 21 pass with `exit 0`.
   - Smoke-test the installed utility scripts (with telemetry disabled: `DO_NOT_TRACK=1` / `$env:DO_NOT_TRACK='1'`) and confirm `PASS (exit 0)` for every check:
     - `node ~/.gemini/config/skills/landing-and-seo/scripts/copy-lint.mjs --help`
     - `uv run --with numpy --with pillow python ~/.gemini/config/skills/motion-and-ui-resilience/scripts/color.py --help`
     - `uv run python ~/.gemini/config/skills/landing-and-seo/ui-ux-pro-max/scripts/search.py --help`
     - `node ~/.gemini/config/skills/repo-audit-and-debt/scripts/ponytail-map.js ~/.gemini/config/skills/writing-plans`
     - On macOS/Linux: `DO_NOT_TRACK=1 ~/.gemini/config/skills/impeccable/scripts/impeccable --version`
       On Windows (`pwsh`): `$env:DO_NOT_TRACK='1'; & "$HOME/.gemini/config/skills/impeccable/scripts/impeccable.cmd" --version`
     - Syntax checks: `node -c` on `web-frames.mjs`, `frame-diff.mjs`, and `snapshot.mjs` inside `~/.gemini/config/skills/`.
   - Report a compact PASS/FAIL table showing backup location, installed skill count (21/21), prerequisite status, and smoke-test results.

4. **Finish**:
   - Once validation passes, tell me clearly to **restart Antigravity** (reload the window / restart the app) so the new global `GEMINI.md` rules and all 21 skills are loaded into future sessions.
```
