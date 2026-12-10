---
name: code-review
description: Use when performing a pre-merge code review, auditing PR diffs across architecture and correctness axes, enforcing Ponytail review gates, or responding objectively to review feedback.
---

# Two-Axis Code Review & Review Reception

Evaluate every change on two independent axes—architectural integrity and behavioral correctness—and enforce mechanical review gates before merging.

## Progressive References
- **Two-axis review protocol (design + correctness):** Read `references/two-axis-code-review.md`.
- **Receiving code review without performative agreement or blind compliance:** Read `references/receiving-code-review.md`.
- **Ponytail review gates (scope, invariants, regressions, verification):** Read `references/ponytail-review-gates.md`.

## Rules
- Separate blocking defects (trust boundaries, data corruption, broken invariants, missing tests) from non-blocking polish.
- Never accept or reject feedback blindly—verify every reviewer claim against the actual code and tests.
- Confirm tenant isolation, RBAC checks, idempotency, and money/migration safety on every production PR.
