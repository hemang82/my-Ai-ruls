---
name: functional-test
description: >-
  Run developer-friendly, page-wise Next.js testing in flow order: page smoke
  load, page functionality/API/Zod/401/edge-case testing, then UI & theme sync
  checks for each functionality state — reporting all results in one clean
  table. Use after implementing a page/feature or when asked to run functional
  testing.
---

# Next.js Page-Wise Functional Testing (Flow-First)

Follow global `AGENTS.md` and `stacks/nextjs/RULES.md`.
**Finish one page completely before moving to the next** so developers never drown in scattered error dumps. Do not modify code or `.md` files automatically.

## Per-Page Testing Order

For **each target page/route**:

1. **Step 1 — Page Smoke & Load**
   - Page opens cleanly (`200` on valid route, `404` via `notFound()` on invalid ID/slug).
   - Zero uncaught JS exceptions, hydration mismatches, or unexpected `4xx/5xx` network requests.

2. **Step 2 — Functionality & Flow Tests**
   Verify every feature present on this page:
   - **Happy Path:** Core actions work end-to-end (create, read, update, delete, search, filter, sort, paginate).
   - **Form & Zod Validation:** Empty, invalid, and boundary inputs blocked with clear inline errors.
   - **Double-Submit Guard:** Submit buttons disable while in-flight; no duplicate API calls.
   - **API Contract & Errors:** Handles `{ success, message, data, meta }` properly; shows readable error + retry on `4xx`/`5xx`/timeout/offline.
   - **Auth & `401` Safety:** Protected routes block guests; `401` redirects cleanly to login via `config/routes.ts`; no token in `localStorage` when using HTTP-only cookies.
   - **Role/Permission Guard:** Restricted controls hidden/blocked for unauthorized roles *(or `N/A`)*.
   - **Edge Cases:** Empty list, zero search hits, invalid URL param, slow response, and full browser refresh state persistence.
   - **Links & Integrations:** Internal links use `next/link` + `config/routes.ts`; third-party SDK wrappers in `src/integrations/` degrade gracefully on failure.

3. **Step 3 — UI & Theme Sync for Each Tested Functionality State**
   Without reopening the page separately, verify via `ui-audit-test` criteria:
   - Each tested state (`Loading`, `Empty`, `Error`, `Disabled`, `Success toast`, modals/drawers/inline validation) uses project theme tokens and `next/font` consistently — zero hardcoded `#hex` or layout overflow (`375/768/1280/1440`).

4. **Step 4 — Quick SEO Hook**
   - Private/auth page: verify `noindex` & excluded from sitemap.
   - Public page: run or schedule `seo-audit-test` so its page-wise SEO report & ranking suggestions stay updated.

5. **Execution Mode (Honest Reporting)**
   - Prefer **Playwright / browser tooling** when available and a dev/staging URL is reachable.
   - If Playwright/live URL is unavailable, perform **static code & contract verification** (schemas, handlers, error paths, routes) and clearly mark browser-only checks as **`Skipped / Pending Live URL`**. Never fake a `Pass`.

## Unified Developer-Friendly Report Table

| Page (Route) | Functionality / Flow | Func | UI Sync | SEO | Error / Root Cause |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `<route>` | `<feature / flow>` | `Pass/Fail/Blocked` | `Pass/Fail/Skipped` | `Pass/Fail/noindex` | `<concise root cause or ->` |

## Failure & Handoff Rules
- **One Page at a Time:** If a page fails, report the root cause concisely (1–2 lines) and propose a **Preview-First** fix before editing code.
- **Stop-Loop Rule:** After **2–3 failed fix attempts** on the same error, stop and ask the user.
- **No Auto Full `build`:** Ask confirmation before running `build`.
- **`.md` Confirmation:** Ask explicit **`Yes / No`** before updating `docs/functionality-tracker.md` (and `docs/ui-tracker.md` / `docs/seo-tracker.md`) with `lastTestedAt` and `nextDueAt = +48h`.
