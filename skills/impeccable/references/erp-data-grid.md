# Dense ERP / CRM Data-Grid Ergonomics

Principle-driven guidelines for high-frequency `Operate`-mode business grids (orders, invoices, inventory, dispatch, CRM pipelines, ledgers). Adapt every choice to the operator's real workflow and pressure—never force a boilerplate SaaS table template.

## 1. Edit Surface Decision Matrix

Choose the edit surface from **field count, validation coupling, and operator cadence**—never default blindly to modals or full page loads:

| Dimension | Inline Cell Edit | Side Drawer / Inspector | Dedicated Detail Route (`/entity/:id`) |
|---|---|---|---|
| **Best for** | High-volume triage (status, qty, price, assignee, due date) across 10–100 rows/hr | Medium records (4–12 fields), cross-field validation, activity log preview while keeping list context | Deep multi-tab records (12+ fields, line-item sub-grids, audit history, approvals, file attachments) |
| **Validation** | Single-field sync/async validation; immediate rollback on error | Cross-field rules, server checks, preview diffs before Save | Multi-step state transitions, permissions gates, printable/shareable canonical URL |
| **Operator speed** | Zero navigation cost; Tab/Enter moves to next cell/row | Preserves scroll position, filters, and selection in background grid | Deep-linkable, supports browser back/forward and multi-tab side-by-side work |
| **Anti-pattern** | Inline-editing coupled fields that require a multi-line explanation or approval | Packing nested tables and 30 inputs into a cramped 400px drawer | Forcing full-page round-trips just to change an order status or owner |

## 2. Multi-Filter Chip Bars, URL Sync & Saved Views

- **URL as Source of Truth:** Serialize active filters, sort column/direction, search query, pagination cursor/page, and view ID into URL query params (`?status=open,overdue&owner=me&sort=amount:desc`). Refreshing, sharing a link with finance/ops, or hitting Back must restore the exact grid state.
- **Composable Filter Chip Bar:** Keep a compact single-row toolbar above the grid: quick search input + `+ Filter` popover + removable active chips (`Status: Overdue ×`, `Amount > $5,000 ×`) + explicit `Clear all` (visible only when ≥1 filter is active). Never hide active filters inside a closed accordion where operators forget they are looking at a filtered slice.
- **Saved Views (Personal vs. Shared Team Views):** Support named views (e.g., *My Open Deals*, *Pending Finance Approval*) as preset query/column/sort snapshots. Show a subtle dirty indicator (`Modified`) with `Update view` / `Save as new` / `Reset` whenever an operator tweaks a saved view.
- **Honest Counts:** Display both visible filtered count and total scope (`Showing 42 of 1,284 invoices`), and clearly distinguish client-loaded rows from server-total matches.

## 3. Sticky Bulk-Selection Action Bars & Destructive Safety

- **Scoped Selection Clarity:** Clicking the header checkbox selects the **current page** by default and immediately offers an inline banner: *"50 rows on this page selected. Select all 412 matching filtered rows?"* Never silently mutate 10,000 records when the user thought they selected 25.
- **Sticky Action Bar:** When ≥1 row is selected, pin a high-contrast contextual bar (sticky bottom or replacing the filter toolbar without layout shift) showing exact count (`14 selected`), safe batch actions (`Assign`, `Export CSV`, `Change Status`), and a `Clear` control.
- **Destructive Separation & Recovery:** Isolate destructive actions (`Delete`, `Void`, `Archive`) away from primary actions via `margin-inline-end: auto` (or right-aligned danger zone). Require explicit confirmation stating exact blast radius (*"Void 14 invoices totaling $48,200?"*), or provide an immediate timed **Undo** toast for reversible soft-deletes. Never mix irreversible bulk deletes into a one-click dropdown item.

## 4. Keyboard Navigation, Numeric Alignment, Sticky Chrome & Toolbar Clustering

- **Spreadsheet-Grade Keyboard Flow:** Support `↑`/`↓`/`←`/`→` cell focus (roving `tabindex`), `Enter` or `F2` to enter edit mode, `Esc` to cancel cell edit and restore prior value, `Tab`/`Shift+Tab` to commit and advance horizontally, `Space` to toggle row selection, and `/` to focus quick search. Preserve instant `:focus-visible` rings (≥3:1 contrast) on the active cell without shifting cell dimensions (`outline-offset: -2px`).
- **Numeric & Scannable Typography:** Apply `font-variant-numeric: tabular-nums` and right-alignment to every currency, quantity, percentage, ID, and timestamp column so decimal points and digits align vertically for rapid anomaly scanning. Truncate long text cleanly with `text-overflow: ellipsis` and full-value inspection on focus/hover or drawer open.
- **Sticky Headers & Pinned Columns:** Keep column headers (`position: sticky; top: 0`) and primary identifier/checkbox columns (`position: sticky; inset-inline-start: 0`) pinned inside a bounded scroll container (`overflow-x: auto`, never page-level `100vw` overflow; see `reference/responsive-table-scroll-boundaries.md`). Add subtle edge shadow cues only when scrollable overflow exists.
- **Fitts's Law Toolbar Clustering:** Group controls by operator frequency and intent—left: view switcher + search + filter chips; right: column density/visibility + export + single primary create CTA. Keep destructive and secondary overflow actions separated so rapid clicks never mis-fire.

## 5. Optimistic Concurrency & 409 Conflict Resolution UI

Multi-user ERPs fail silently when two operators edit the same record simultaneously (last-write-wins overwrites). Prevent silent data loss:
- **Version Tokens on Every Mutation:** Send the record's `version` / `updated_at` / `ETag` (`If-Match`) with every inline cell edit, drawer save, and bulk action.
- **Inline 409 Handling (No Blank Error Toasts):** When the server rejects a stale write with `409 Conflict`, revert only the rejected optimistic cell/form to a highlighted conflict state and present a structured diff: **Your value** vs. **Latest saved value (by Actor @ timestamp)** with explicit choices:
  1. **Reload latest** (accept server state)
  2. **Overwrite with mine** (explicit force-retry with new version token, when RBAC allows)
  3. **Review in drawer** (for multi-field conflicts)
- **Bulk Partial-Failure Reporting:** On batch mutations where some rows succeed and others hit 409/403, never roll back into a vague "Error". Report exact counts (*"12 updated, 2 conflicted — click to filter conflicted rows"*) so the operator resolves only the exceptions.
