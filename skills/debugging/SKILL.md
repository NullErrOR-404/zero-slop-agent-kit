---
name: debugging
description: Use when diagnosing bugs, flaky tests, race conditions, or production regressions. Enforces root-cause tracing, condition-based waiting, defense-in-depth fixes, and the 3-Fix Breaker.
---

# Systematic Debugging & Root-Cause Analysis

Find and fix the root cause once — never patch symptoms or guess blindly.

## Progressive References
- **Hypothesis-driven bug diagnosis & caller sweep:** Read `references/diagnosing-bugs.md`.
- **4-phase systematic debugging & 3-Fix Breaker:** Read `references/systematic-debugging.md`.
- **Tracing bad values backward to their origin:** Read `references/root-cause-tracing.md`.
- **Multi-layer validation so the bug class cannot recur:** Read `references/defense-in-depth.md`.
- **Replacing arbitrary `sleep()` with event/condition waits:** Read `references/condition-based-waiting.md` and `references/condition-based-waiting-example.ts`.

## Core Rules
- **Caller Sweep:** Once you locate a root cause, `rg` all callers and siblings so the entire bug class is fixed in one pass.
- **3-Fix Breaker:** If 3 consecutive fix attempts fail, STOP patching immediately. Question the underlying architecture/assumption, record `Tried & Failed (Why)` in `HANDOFF.md`, and escalate with evidence.
- **No Blind Sleeps:** Replace flaky timeouts with condition-based polling/events.
