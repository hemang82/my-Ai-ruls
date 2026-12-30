# Page-Wise Functionality Tracker (`docs/functionality-tracker.md`)

> **Rule:** Never create or edit this file without explicit user confirmation. If stale, remind the user every **5 chats**.
> **Core Gate:** Every user flow, validation, API state, auth redirect, and edge case must pass on **first add**, then be re-tested every **48 hours (2 days)** to prevent live regressions.

---

## Global Functional Baseline
- **API Client Synced** (`src/lib/axios.ts` + `src/lib/api-types.ts`): `[ ] Pass / [ ] Drift`
- **Env Validated** (`src/config/env.ts` — Zod, no secrets in `NEXT_PUBLIC_*`): `[ ] Pass / [ ] Drift`
- **Routes Centralized** (`src/config/routes.ts`): `[ ] Pass / [ ] Drift`
- **Auth & 401 Handler Active:** `[ ] Pass / [ ] Drift / [ ] N/A`
- **Last Global Smoke Check:** `<YYYY-MM-DDTHH:mmZ>` | **Next Due (+48h):** `<YYYY-MM-DDTHH:mmZ>`

---

## Page-Wise Functionality Summary

| Page / Module | Route | Happy Path | Validation (Zod) | API & Errors | Auth / 401 | Edge Cases | Console / Net | Status | Last Tested | Next Due (+48h) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `<Login>` | `/login` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `-` | `-` |
| `<Dashboard>` | `/dashboard` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `-` | `-` |
| `<Feature>` | `/dashboard/<mod>` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `-` | `-` |

*Allowed Status values:* `Pass` | `Fail` | `Blocked` | `Untested` | `N/A`

---

## Exact Pass Conditions (Per Page — Copy Block for Each New Page)

### Page: `<Page Name>` (`<route>`)
- **Feature Folder:** `src/features/<module>/`
- **APIs Used:** `<GET /api/..., POST /api/...>`
- **Status:** `Untested` | **Last Tested:** `-` | **Next Due (+48h):** `-`
- **Conditions (ALL applicable items required for `Pass`):**
  - [ ] **Primary User Flow (Happy Path):** Core action works end-to-end (create / read / update / delete / filter / search / paginate)
  - [ ] **Form & Zod Validation:** Invalid, empty, and boundary inputs blocked with clear inline error messages (no silent failure)
  - [ ] **API Contract & Error Handling:** Handles `{ success, message, data, meta }`; shows readable error message & retry on `4xx` / `5xx` / timeout / offline
  - [ ] **Double-Submit Protection:** Action buttons disable while submitting; no duplicate requests fired
  - [ ] **Auth & 401 Safety:** Protected route blocks unauthenticated users; `401` redirects cleanly to login via `config/routes.ts`; no auth token in `localStorage` if using HTTP-only cookies
  - [ ] **Role / Permission Check:** Unauthorized roles cannot see or trigger restricted actions *(mark `N/A` if single-role)*
  - [ ] **Edge Cases Covered:**
    - [ ] Empty data list / zero search results
    - [ ] Invalid URL param / missing record ID (clean `404` / error state)
    - [ ] Full browser refresh preserves expected URL/query/session state
    - [ ] Slow response shows loading state without flickering or crashing
  - [ ] **Navigation & Links:** Internal links use `next/link` + `config/routes.ts`; zero `404` or dead clicks
  - [ ] **Third-Party Integrations:** Wrapped via `src/integrations/<vendor>/`; failure degrades gracefully without crashing the page *(mark `N/A` if none)*
  - [ ] **Zero Runtime Errors:** No uncaught JS exceptions, hydration errors, or unexpected `4xx/5xx` network calls in console/network log
- **Notes / Known Bugs:** `-`
