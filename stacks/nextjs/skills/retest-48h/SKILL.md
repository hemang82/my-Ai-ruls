---
name: retest-48h
description: >-
  Run first-time baseline verification for newly added Next.js pages/features
  and detect/re-test pages whose 48-hour (2-day) `nextDueAt` re-test window has
  expired, keeping live projects protected from regressions. Use when onboarding
  a new feature's testing baseline, opening a project after 2+ days, or when
  asked to run the 48h re-test.
---

# First-Time Baseline & 48-Hour (2-Day) Regression Re-Test

Follow global `AGENTS.md` and `stacks/nextjs/RULES.md`.
**Protect live projects without spamming the developer:** run only lightweight/relevant checks first, never run an unconfirmed full `build`, and never edit tracker `.md` files without explicit confirmation.

## Two Triggers

1. **First-Time Baseline (New Page / Feature Added):**
   - Run the page-wise unified flow on the newly added page(s):
     - `functional-test` (Smoke → Functionality → UI & Theme Sync for each state)
     - `seo-audit-test` (page-wise SEO report + ranking suggestions for public pages; `noindex` check for private pages)
   - Propose setting `lastTestedAt` = now (ISO timestamp) and `nextDueAt` = now + **48 hours** in the 3 trackers (`docs/ui-tracker.md`, `docs/functionality-tracker.md`, `docs/seo-tracker.md`).

2. **48-Hour (2-Day) Re-Test Check (Project Reopened / Scheduled Review):**
   - Read `docs/ui-tracker.md`, `docs/functionality-tracker.md`, and `docs/seo-tracker.md` (if present).
   - Compare each page's `nextDueAt` against the current time.
   - Collect all pages that are:
     - **Overdue** (`current time >= nextDueAt`)
     - **`Fail`**, **`Needs Sync`**, or **`Untested`**
   - If **nothing is overdue/failing:** stay quiet (or report a 1-line "All pages within 48h window ✅" only if asked).
   - If **pages are overdue/failing:** show the short overdue list and ask **`Yes / No`** to run the re-test now.

## Re-Test Execution (After `Yes`)

1. Run **one page at a time** (do not dump dozens of unrelated failures at once):
   - Smoke load + key functional flows (`functional-test`)
   - UI & end-to-end theme sync for those flows (`ui-audit-test`)
   - Page-wise SEO audit + updated improvement suggestions (`seo-audit-test`, public pages only)
   - Check console/network logs and Playwright smoke tests if configured (`tests/e2e/`).
2. Output the **Unified Developer-Friendly Report Table** plus a short **Overdue / Regression Summary**:
   | Page (Route) | Functionality | Func | UI Sync | SEO | Regressed? | Error / Suggestion |
   | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
   | `<route>` | `<flow>` | `Pass/Fail` | `Pass/Fail` | `Pass/Fail/noindex` | `Yes/No` | `<detail or ->` |
3. For any regression or bug:
   - Identify root cause (1–2 lines) and propose a **Preview-First** fix — never auto-edit code.
   - Stop after **2–3 failed attempts** on the same error.
4. **Update Trackers (Confirmation Required):**
   - Show the exact diff for `docs/ui-tracker.md`, `docs/functionality-tracker.md`, and `docs/seo-tracker.md` (resetting `lastTestedAt` and `nextDueAt = +48h` only for checks that actually ran and passed).
   - Ask explicit **`Yes / No`** before editing any `.md` file.
5. **No Cloud Auto-Run:** Do **not** configure scheduled cloud/CI auto-checks unless the user explicitly asks — keep re-testing triggered on chat open with user confirmation (`Yes / No`).
