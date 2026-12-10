---
name: meta-and-retro
description: Use when running engineering retrospectives, authoring or refactoring agent skills and instructions, validating skill YAML frontmatter, or setting up blind skill evaluations.
---

# Meta-Engineering, Retros & Skill Authoring

Continuously improve workflows, keep agent instructions lean and empirically verified, and run honest blind evaluations.

## Progressive References
- **Structured engineering retrospectives:** `references/retro.md`
- **Writing concise, high-signal instructions & skills for agents:** `references/writing-for-agents.md` and `references/SKILL-MECHANICS.md`
- **Phase boundaries & workflow handoffs:** `references/PHASE-BOUNDARIES.md`
- **Match the Form to the Failure (bulletproofing guidance without backfiring):** `references/match-the-form.md`
- **Blind-eval subagent prompts:** `references/blind-eval/analyzer.md`, `references/blind-eval/comparator.md`, `references/blind-eval/grader.md`

## Scripts
- `scripts/quick_validate.py` — Validate skill folder structure and YAML frontmatter (`uv run --with pyyaml python scripts/quick_validate.py <skill-dir>`).

## Rules
- Match guidance form to the observed baseline failure—never dump walls of redundant imperatives.
- Keep `SKILL.md` frontmatter `description` concise (<350 chars) with clear trigger terms, and push detailed playbooks into `references/`.
