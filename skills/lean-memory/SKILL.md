---
name: lean-memory
description: Use when writing session HANDOFF.md files, preserving failed debugging hypotheses before compacting or switching chats, searching past project memory progressively with rg, or enforcing secret redaction.
---

# Lean Session Memory, Handoffs & Progressive Recall

Keep context sharp across long builds and fresh chats without bloated auto-memory dumps or leaked secrets.

## Progressive References
- **Structured session handoff workflow:** `references/memory-handoff/SKILL.md`
- **Memory discipline & signal hygiene:** `references/agent-memory-discipline/SKILL.md`

## Cross-Platform Storage & Guardrails
- Store project handoffs at `<workspace>/.agent/HANDOFF.md` (or global cross-project handoffs under `~/.agent/handoffs/`).
- **Fail-Closed `.gitignore` Guard:** Before writing local agent memory or handoffs inside a repo, verify `.agent/` (or `.ecc/memory/project/`) is listed in `.gitignore`. Fail closed if a local-only memory directory is tracked by Git.
- **Exact Revision Stamp (`repo@sha`):** Stamp every `HANDOFF.md` with `<repo-name>@<short-sha>` plus `dirty`/`clean` status so the next session immediately detects drift.

## Required `HANDOFF.md` Sections (Claude-Mem Pattern Steals)
1. **Current Theory:** Active hypothesis and why it fits the observed evidence.
2. **Tried & Failed (Why):** Exact approaches attempted and *why* each failed (mandatory before `/compact` or switching chats mid-debug so the next session never repeats dead ends).
3. **Files in Play:** Exact file paths + line numbers currently under active modification or investigation.
4. **Tagged Notes (5 Canonical Tags):** Prefix every durable note with exactly one tag: `[decision]`, `[bugfix]`, `[discovery]`, `[feature]`, or `[change]`.

## Index-First Progressive Lookup & Fail-Closed Redaction
- **Progressive `rg` Lookup:** Never dump whole memory logs into context. First list headings/tags with `rg -n "^## |\[(decision|bugfix|discovery|feature|change)\]" <memory-path>`, then read only the targeted line range.
- **Secret-Shape Redaction & `<private>` Exclusion:** Never persist raw tokens, API keys, passwords, cookies, or database URLs. Replace secret-shaped values with `<redacted type="<kind>"/>` and strip anything wrapped in `<private>...</private>` before writing handoffs or memory notes.
