---
name: motion-and-ui-resilience
description: Use when building purposeful UI animations, gesture physics, toast flows (Sonner), fixing CLS layout shifts, stress-testing interruptible/broken UI states, or running frame-diff and color-contrast polish scripts.
---

# Motion, Gestures, UI Resilience & Visual Polish

Craft crisp, interruptible, GPU-friendly motion and stress-test UI resilience against real-world layout shifts and color contrast bugs.

## Progressive References — Motion & Resilience (Emil Kowalski)
- **Motion craft & Next.js SSR rules:** `references/emil/animate/SKILL.md` (+ `RECIPES.md`)
- **60/120fps animation performance:** `references/emil/animation-performance/SKILL.md`
- **Multi-element choreography:** `references/emil/choreograph/SKILL.md` (+ `RECIPES.md`)
- **Pointer/drag gesture physics:** `references/emil/gestures/SKILL.md`
- **Interruptible UI states:** `references/emil/interrupt-ui/SKILL.md`
- **Stress-testing UI breakage:** `references/emil/break-ui/SKILL.md` (+ `CATALOG.md`)
- **Diagnosing & eliminating CLS layout shifts:** `references/emil/fix-layout-shift/SKILL.md` (+ `CATALOG.md`)
- **Toast & feedback ergonomics (Sonner):** `references/emil/ask-sonner/SKILL.md` (+ `API.md`)

## Visual & Color Polish Scripts
- **Frame-by-frame motion & edge capture:** `scripts/web-frames.mjs`, `scripts/frame-diff.mjs`, `scripts/edges.mjs`, `scripts/lib.mjs`
- **Color & contrast analysis (cross-platform Chrome lookup for Windows, macOS, and Linux):** Read `references/color-analysis.md` & `references/color-principles.md`; run `uv run scripts/color.py --help` (or `uv run --with numpy --with pillow python scripts/color.py --help`; uses `scripts/dom_colors.js`; macOS-only `ocr.swift` excluded).

## Non-Negotiable Next.js / React Motion Rules
1. Always add `"use client"` to any file importing from `motion/react` (never mix `framer-motion`).
2. Match SSR output on `initial` (use `AnimatePresence` or client mount guard to prevent hydration mismatches).
3. Never access `window` or `navigator` at module scope; honor `prefers-reduced-motion: reduce`.
