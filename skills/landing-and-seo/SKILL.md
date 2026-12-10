---
name: landing-and-seo
description: Use when writing conversion-focused landing copy, linting copy tells, auditing technical/on-page/GEO SEO, generating JSON-LD schema, or querying the BM25 UI/UX design-system CSV engine.
---

# Landing Copy, Public SEO & BM25 UI Engine

Combine sharp human landing copy with verifiable technical SEO, valid JSON-LD schema, and fast offline design-system retrieval.

## 1. Landing Copy & Close Anatomy
- **Copy voice, registers, moves & AI-tell avoidance:** `references/copy/copy.md`, `copy-voice.md`, `copy-registers.md`, `copy-moves.md`, `copy-tells.md`
- **10-Job page anatomy & close table:** `references/copy/10-job-anatomy.md`
- **Automated copy linter:** `node scripts/copy-lint.mjs --help`

## 2. Public Technical, On-Page, Schema & GEO SEO (Cross-Platform `uv`)
- **Playbooks:** `references/seo/seo-page/SKILL.md`, `references/seo/seo-technical/SKILL.md`, `references/seo/seo-schema/SKILL.md`, `references/seo/seo-geo/SKILL.md`, `references/seo/schema-types.md`
- **Pure-HTTP Python Scripts (`scripts/`):** `page_checks.py`, `parse_html.py`, `fetch_page.py`, `metadata_template.py`, `url_safety.py`, `sitemap_discovery.py`, `transport_check.py`, `schema_generate.py` (with `schema/templates.json`).
- **Invocation (explicitly allowlist localhost for local dev targets):**
  ```bash
  # macOS / Linux (bash/zsh)
  CLAUDE_SEO_LOCAL_TARGETS="localhost:3000" \
    uv run --with beautifulsoup4 --with requests --with lxml --with idna python scripts/page_checks.py --url http://localhost:3000
  ```
  ```powershell
  # Windows (pwsh)
  $env:CLAUDE_SEO_LOCAL_TARGETS="localhost:3000"
  uv run --with beautifulsoup4 --with requests --with lxml --with idna python scripts/page_checks.py --url http://localhost:3000
  ```

## 3. BM25 UI/UX Design-System CSV Engine (`ui-ux-pro-max/`)
- **Run via `uv` (cross-platform; avoids missing `python3` shims on Windows):**
  ```bash
  uv run python ui-ux-pro-max/scripts/search.py "b2b crm sales pipeline" --design-system -f markdown
  ```
- Includes 8 core CSVs (`styles`, `colors`, `charts`, `landing`, `products`, `ux-guidelines`, `typography`, `ui-reasoning`) and 4 web stack CSVs (`react`, `nextjs`, `html-tailwind`, `shadcn`). Internal-tool markers (`crm`, `billing`, `inventory`, `erp`, `admin`, etc.) automatically resolve to dense App-Shell patterns instead of marketing Heroes.
