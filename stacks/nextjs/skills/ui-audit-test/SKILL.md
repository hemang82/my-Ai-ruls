---
name: ui-audit-test
description: >-
  Audit a Next.js page or feature for end-to-end theme token sync, `next/font`
  consistency, spacing, responsive layouts (375/768/1280/1440), interactive UI
  states (Loading, Empty, Error, Disabled), accessibility, and hydration
  warnings. Use when testing UI after a functionality check, adding a new
  page/theme, or when the user asks for a UI audit.
---

# Next.js UI & End-to-End Theme Sync Audit

Follow global `AGENTS.md`, `stacks/nextjs/RULES.md`, and `stacks/nextjs/standards/ui-theme-sync.md`.
**Read-only audit first:** Do not edit code or `.md` files automatically — use **Preview-First** for fixes and ask confirmation before updating `docs/ui-tracker.md`.

## Steps

1. **Check Scope & Global Theme Baseline**
   - Identify the target page(s)/feature(s) (finish **one page completely** before moving to the next).
   - Confirm `src/app/globals.css` tokens (or Ant Design `ConfigProvider` tokens) and `next/font` in `src/app/layout.tsx` exist.
   - If missing or competing theme styles exist → stop and trigger the **`Yes / No` Pre-Work Standard-Sync Gate**.

2. **Check Code-Level Theme & Font Sync (Static)**
   For the target page and every component/modal/drawer/form/table it renders:
   - Flag hardcoded `#hex`, `rgb()`, `hsl()`, or inline color styles where semantic tokens should be used.
   - Flag external `<link>` font tags or stray `fontFamily` overrides bypassing `next/font`.
   - Check reuse of `components/ui/`, `components/layout/`, and `components/shared/` (flag duplicate UI primitives).
   - Check component hygiene (focused ~200 lines max, no leftover `console.log`).

3. **Check UI Sync for Every Functionality State**
   Verify the page's UI matches the active theme end-to-end in:
   - `Loading` (skeleton/spinner prevents layout jump)
   - `Empty` (clear message + helpful action CTA)
   - `Error` (human-friendly message + retry action)
   - `Disabled / Submitting` (prevents double-submit)
   - Modals, drawers, dropdowns, toasts, and inline Zod error messages

4. **Check Responsive & Runtime Visuals (When Browser / Playwright Available)**
   Test at **`375px`**, **`768px`**, **`1280px`**, and **`1440px`**:
   - No horizontal overflow, clipped text, overlapping elements, or broken alignment.
   - Mobile touch targets ≥ `40px`.
   - Check light/dark mode contrast (`≥ 4.5:1` body text target) if both modes exist.
   - Check accessibility basics (`<label>` wired to inputs, semantic `<button>`/`<Link>`, visible focus ring, `next/image` `alt`).
   - Check console for React hydration warnings or UI errors.
   *(If no browser/Playwright/running URL is available, mark visual/runtime checks honestly as **`Skipped / Pending Live URL`** — never fake a `Pass`.)*

5. **Output Clean Page-Wise Report**
   | Page (Route) | Area / State | Theme Sync | Font Sync | Responsive | A11y / Console | Status | Issue / Root Cause |
   | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
   | `<route>` | `<state>` | `Pass/Fail` | `Pass/Fail` | `Pass/Fail/Skipped` | `Pass/Fail` | `Pass/Fail/Blocked` | `<short detail or ->` |

6. **Next Actions (Strict Safety)**
   - If issues are found: propose **root-cause + Preview-First fixes** for that page (no automatic edits; stop after 2–3 failed fix attempts).
   - Ask explicit **`Yes / No` confirmation** before updating `docs/ui-tracker.md` (`lastTestedAt`, `nextDueAt = +48h`).
