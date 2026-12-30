# Page-Wise UI & Theme Sync Tracker (`docs/ui-tracker.md`)

> **Rule:** Never create or edit this file without explicit user confirmation. If stale, remind the user every **5 chats**.
> **Core Gate:** Every page, modal, drawer, form, table, and state (`Loading`, `Empty`, `Error`) MUST stay **100% synced end-to-end** with the project's theme tokens (`globals.css` / `theme-tokens.css`) and fonts (`next/font`).
> **Re-Test Cadence:** Full check on **first add**, then re-test every **48 hours (2 days)**.

---

## Global Theme & Structure Sync Baseline
- **Folder Structure Synced** (`stacks/nextjs/standards/folder-structure.md`): `[ ] Pass / [ ] Drift (ask Yes/No)`
- **Theme Token Source:** `src/app/globals.css` *(or `ConfigProvider` token map if Ant Design)*
- **Font Source (`next/font`):** `src/app/layout.tsx` (`--font-sans`, `--font-mono`)
- **UI Library:** `<shadcn/ui | Ant Design>`
- **Light / Dark Mode Synced:** `[ ] Yes / [ ] Light Only`
- **Last Global Theme Audit:** `<YYYY-MM-DDTHH:mmZ>` | **Next Due (+48h):** `<YYYY-MM-DDTHH:mmZ>`

---

## Page-Wise UI Summary

| Page / Module | Route | Design Ref | Theme Sync | Font Sync | Responsive (4 BP) | States (L/E/Err) | Status | Last Tested | Next Due (+48h) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `<Home>` | `/` | `<Figma/URL>` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `-` | `-` |
| `<Login>` | `/login` | `<Figma/URL>` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `-` | `-` |
| `<Dashboard>` | `/dashboard` | `<Figma/URL>` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `-` | `-` |

*Allowed Status values:* `Pass` | `Fail` | `Blocked` | `Untested` | `Needs Sync`

---

## Exact Pass Conditions (Per Page — Copy Block for Each New Page)

### Page: `<Page Name>` (`<route>`)
- **Reference:** `<Figma link / screenshot / none>`
- **Status:** `Untested` | **Last Tested:** `-` | **Next Due (+48h):** `-`
- **Conditions (ALL required for `Pass`):**
  - [ ] **Folder Match:** Page is thin in `app/`, UI/logic lives under `features/<module>/` (or shared `components/`)
  - [ ] **Theme Tokens Only:** Zero hardcoded hex/RGB colors or random overrides; uses semantic tokens end-to-end (`bg-background`, `text-foreground`, `bg-primary`, `border-border`, etc.)
  - [ ] **Font Sync:** Uses root `next/font` CSS variables everywhere (headings, body, inputs, buttons, modals, tables)
  - [ ] **Shared UI Reuse:** Reuses `components/ui/`, `components/layout/`, `components/shared/` (no duplicate buttons/cards/modals)
  - [ ] **Spacing & Alignment:** Consistent grid, padding, gaps, border radius, and visual hierarchy matching reference
  - [ ] **Responsive Breakpoints (no horizontal overflow / clipping):**
    - [ ] `375px` (Mobile — touch targets ≥ `40px`)
    - [ ] `768px` (Tablet)
    - [ ] `1280px` (Laptop)
    - [ ] `1440px` (Desktop)
  - [ ] **UI States Covered:**
    - [ ] `Loading` (skeleton/spinner prevents layout jump)
    - [ ] `Empty` (clear message + next action CTA)
    - [ ] `Error` (user-friendly message + retry action)
    - [ ] `Disabled / Submitting` (prevents double-click/submit)
  - [ ] **Light / Dark Sync:** Readable contrast (`≥ 4.5:1` body text) in every active theme mode
  - [ ] **Accessibility & Images:** `<label>` on inputs, semantic `<button>`/`<Link>`, visible focus ring, `next/image` with `alt`
  - [ ] **Zero Console / Hydration Warnings:** No React hydration mismatch or UI console errors
- **Notes / Open Issues:** `-`
