---
name: writing-plans
description: Use when turning a confirmed spec or requirement into a sequenced, verifiable implementation plan with explicit files, tests, and a compaction-safe execution ledger.
---

# Writing & Executing Plans

Use this skill after scope is clear and before modifying code on multi-file or multi-step work.

## Workflow
1. **Write the Implementation Plan** — Read `references/writing-plans-guide.md`. Decompose work into small, independently verifiable tasks with exact file paths, test commands, expected pass/fail outputs, and rollback/migration notes.
2. **Maintain the Compaction Ledger During Execution** — Read `references/executing-plans-ledger.md`. Record one concise ledger line per completed task in the same turn as verification/commit, including any `Ruling: <finding> — <why it stands> — <cost if wrong>` and deferred minor items so context compaction never loses engineering decisions.

## Guardrails
- Never start coding an ambiguous spec — run `grilling-and-domain` first.
- Every task step must specify how it will be verified (command + observable outcome).
- Report all `Ruling:` and `minor (deferred)` entries exhaustively at the end of execution.
