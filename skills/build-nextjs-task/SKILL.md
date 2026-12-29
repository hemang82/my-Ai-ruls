---
name: build-nextjs-task
description: >-
  Implement a Next.js feature, page, UI component (with or without a Figma
  link), or bug fix following the `nextjs-ai-rulsbook` 6-step workflow,
  feature-module structure, reuse checks, lightweight verification, and `.md`
  confirmation rules. Use for day-to-day Next.js development tasks.
---

# Build Next.js Task / Feature / Fix

Follow `AGENTS.md` strictly throughout the task.

## Steps

1. **Understand & Reuse Check**
   - Read the task description, relevant existing files, and `docs/TASKS.md` (if present).
   - Search existing `components/ui/`, `components/layout/`, `lib/`, and `hooks/` before creating anything new.
   - **If a Figma link is provided:** inspect layout, spacing, typography, colors, and component states (default, loading, empty, error, mobile) first. Map elements to existing shared components before writing custom UI.
   - **If this is a bug:** trace and confirm the root cause before planning a patch.

2. **Clarify (Only If Needed)**
   If an API contract, auth behavior, or requirement is missing, ask **at most 2–3 short questions** and stop. Do not guess.

3. **Plan & Preview (Mandatory — No Code Edits Yet)**
   Do **not** modify any project code file yet. Show:
   - What will change and exact files to create or edit (prefer `features/<module>/{components,hooks,services,types.ts,schema.ts}` + thin `app/` route)
   - Concise code/diff preview of the planned changes
   - For UI, page, component, or Figma tasks: a **temporary visual HTML preview** (keep outside project source/git when possible)
   - How it will be verified (lightweight checks)

   **Wait for explicit confirmation (`Yes` / `ok` / `apply`):**
   - Tweaks requested → update **only** the preview and ask again.
   - Declined (`No`) or not confirmed → leave all project code untouched and delete any temporary preview file.

4. **Implement After Confirmation & Clean Up Preview**
   Only after the user confirms (`Yes` / `ok` / `apply`), build in order and keep components focused (~200 lines max):
   1. `types.ts` & `schema.ts` (Zod schemas, `z.infer`, `{ success, message, data, meta }` API types)
   2. `services/` (use existing `lib/axios.ts`)
   3. `hooks/` / `store/` (state & data fetching; safe against SSR hydration issues)
   4. `components/` (Server Components by default; `'use client'` only when needed; Loading, Empty, and Error states; Zod inline validation; responsive + accessible)
   5. Thin `app/` page wiring (use `next/link` with `config/routes.ts` and `next/image` with `alt`)

   **Immediately after applying the real code, delete any temporary preview file** so no leftover mockup/preview remains.

   Stop after **2–3 failed attempts** on the same error — summarize what was tried, likely root cause, and ask before retrying.

5. **Verify (No Automatic Full Build)**
   - Run lightweight checks available (`tsc --noEmit`, `lint`, targeted tests).
   - Do **not** run a full `build` automatically — ask the user first if a build check may be useful.
   - Inspect `git diff` to remove unused imports, leftover `console.log`, dead code, and unrelated formatting churn.
   - Report honestly what passed, failed, and was skipped (and why).

6. **Handoff & `.md` Confirmation**
   - Summarize changes, files touched, root cause (for bugs, 1–2 lines), verification status, and the next step.
   - Ask explicit confirmation before updating `docs/TASKS.md` (or any `.md` file). Never edit `.md` files automatically. If `.md` files have not been updated for 5 chats, remind the user and ask.
