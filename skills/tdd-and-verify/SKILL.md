---
name: tdd-and-verify
description: Use when implementing features or bug fixes with red-green-refactor TDD, designing high-signal behavioral tests across pre-agreed seams, and running fresh verification commands before claiming completion.
---

# TDD & Verification Before Completion

No production code without a failing test first; no completion claim without fresh command output.

## Progressive References
- **Red-Green-Refactor discipline:** Read `references/tdd.md`.
- **High-signal, non-brittle test design (test behavior, not implementation):** Read `references/writing-good-tests.md`.
- **Pre-agreed seam rule (agree on injectable seams & boundaries before writing tests):** Read `references/pre-agreed-seams.md`.
- **Strict verification gate before claiming done:** Read `references/verification-before-completion.md`.

## Non-Negotiable Rules
1. Watch the test fail for the expected reason before writing production code.
2. Mock only at pre-agreed external seams (network, clock, third-party APIs) — never mock the unit under test's internal collaborators.
3. Run the exact test/build/lint command fresh *after* your final edit and quote the real exit code and summary before saying "done".
