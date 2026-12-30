# Next.js Stack Rules (`stacks/nextjs/RULES.md`)

> **Scope Guard:** Apply these rules **only** when the project (or monorepo sub-app such as `client/`) uses Next.js (`next` in `package.json` or `next.config.*` exists). Always follow the global `AGENTS.md` alongside this file.

---

## 0. Pre-Work Standard-Sync Gate (`Yes / No` Before Working)
Before starting feature or UI work on a Next.js project (or integrating any external theme/template), verify all **4 core standards**:
1. **Our Rules:** `AGENTS.md` + pointer files present and aligned with `stacks/nextjs/RULES.md`
2. **Our Folder Structure:** Matches `stacks/nextjs/standards/folder-structure.md`
3. **Our Theme & Font Setup:** Single source of tokens (`globals.css` / `theme-tokens.css` + `next/font`, synced end-to-end across all UI)
4. **Our SEO Manager:** `src/lib/seo.ts`, `src/config/site.ts`, `src/app/sitemap.ts`, and `src/app/robots.ts`

- **If ANY of the 4 is missing or out of sync:**
  1. **Stop before editing code** and list the exact gaps.
  2. Ask explicit **`Yes / No` confirmation** to sync them to **our** standards first (naming/renaming/moving existing files or editing `.md` files still requires confirmation).
  3. **On `Yes`:** Sync rules, folder structure, theme setup, and SEO manager first → verify → *then* proceed with the user's task.
  4. **On `No`:** Do **NOT** modify or force-sync those existing files — respect the user's decision.

---

## 1. Target Stack
- **Framework:** Next.js (App Router) + TypeScript + Tailwind CSS
- **UI Library:** Use whichever is already installed (`shadcn/ui` or `Ant Design`). For new projects, ask if not specified.
- **Validation & HTTP:** Zod (form & input validation) + single Axios client (`lib/axios.ts`)
- **State:** Follow existing project state manager (default `Zustand` for new projects when global state is needed).

---

## 2. Fixed Folder Structure
*(Use `src/` for pure Next.js repos, or `client/src/` for monorepos. Create optional folders only when needed — full placement guide & boundary rules live in `stacks/nextjs/standards/folder-structure.md`.)*
```text
src/
├── app/                 # (public)/, (auth)/, (dashboard)/, api/, sitemap.ts, robots.ts (thin!)
├── features/<module>/   # components/, hooks/, services/, types.ts, schema.ts, constants.ts, index.ts
├── components/          # ui/ (atomic), layout/ (shell), shared/ (DataTable, EmptyState, ErrorState)
├── integrations/        # ALL third-party SDK wrappers (analytics, monitoring, payments, storage, maps)
├── services/            # Cross-cutting API services used by 3+ features (optional)
├── providers/           # Client context providers (Theme, QueryClient, Auth, Toast)
├── store/               # Global client state only (Zustand — UI/session, not API lists)
├── lib/                 # axios.ts, api-types.ts, seo.ts, logger.ts, format.ts, utils.ts
├── config/              # env.ts (Zod), routes.ts, site.ts, feature-flags.ts (optional)
├── hooks/ & types/      # Shared generic hooks and global TS types
├── server/              # Server-only code (optional)
└── proxy.ts             # Auth redirects / headers (or middleware.ts per Next.js version)

tests/                   # e2e/ (Playwright), unit/ — outside src/
```

---

## 3. App Router & Rendering Rules
- Default to **Server Components**. Add `'use client'` only for interactivity, React hooks, or browser APIs.
- Keep `app/` files thin (routing, layout, and composition) — put feature logic inside `features/<module>/`.
- Use `loading.tsx`, `error.tsx`, and `not-found.tsx` boundaries where appropriate.

---

## 4. Next.js Gotchas & Safety
- **Env Secrets:** Never put secrets or tokens in `NEXT_PUBLIC_*` variables.
- **Hydration Safety:** Never access `window`, `localStorage`, or `Date.now()` directly during SSR / initial server render.
- **Built-ins:** Use `next/link` with `config/routes.ts` for internal navigation and `next/image` with `alt` and explicit dimensions/`fill`.

---

## 5. Data, Forms, Types & UI Quality
- **Strict TypeScript:** Avoid `any`; prefer `unknown`, proper types, and `z.infer<typeof schema>`.
- **API Contract:** Type standard responses cleanly (`{ success, message, data, meta }`).
- **Forms:** Validate with Zod and show clear inline validation messages.
- **UI States:** Handle **Loading**, **Empty**, and **Error** states for every data-fetching view.
- **Responsive & Accessible:** Mobile-friendly layouts, semantic elements (`button`, `label`), keyboard focus, and meaningful `alt` text.
- **Figma Workflow (when link provided):** Inspect layout, spacing, typography, and states first → reuse `components/ui/` & `components/layout/` → implement cleanly inside `features/<module>/`.
- **Legacy Next.js Projects:** Never force-refactor old folders. Place **new** features in `features/<module>/` and keep fixes in old code minimal and targeted.
- **Naming Convention:** Keep naming consistent with the existing repo (default for new files: folders/files `kebab-case`, React components `PascalCase`, hooks `useXxx.ts`, constants `UPPER_SNAKE_CASE`). **Before renaming, moving, or changing any existing file or folder name/structure, always ask for user confirmation first — never do it directly.**
- **Auth & 401 Safety:** Redirect cleanly to the login route on `401` (via `config/routes.ts`). Never store auth tokens in `localStorage` when using HTTP-only cookies.

---

## 6. Next.js Assets in This Stack
- **Standards:** `stacks/nextjs/standards/` (`folder-structure.md`, `ui-theme-sync.md`, `seo-structure.md`)
- **Build Skills:** `stacks/nextjs/skills/` (`setup-new-nextjs`, `onboard-old-nextjs`, `build-nextjs-task`)
- **Testing & 48h Skills:** `stacks/nextjs/skills/` (`ui-audit-test`, `seo-audit-test`, `functional-test`, `retest-48h`)
- **Code Templates:** `stacks/nextjs/templates/` (`api-types.ts`, `axios.ts`, `routes.ts`, `theme-tokens.css`, `seo-helpers.ts`)
- **Page-Wise Tracker Templates:** `stacks/nextjs/templates/` (`ui-tracker.md`, `functionality-tracker.md`, `seo-tracker.md`)
- **Shared Memory Template:** `core/templates/TASKS.md`
- **Global Auto-Ask & 48h Alert:** `global-setup/auto-ask-nextjs-rules.md`
