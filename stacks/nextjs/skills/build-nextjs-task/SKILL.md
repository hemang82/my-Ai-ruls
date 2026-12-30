---
name: build-nextjs-task
description: >-
  Run the full end-to-end Next.js task pipeline: Task + Reference →
  Standard-Sync Gate (Yes/No) → Preview-First → Implement & Delete Preview →
  First-Time Page-Wise Tests (Functionality → UI & Theme Sync → SEO + Ranking
  Suggestions) → Ask to update page-wise trackers (+48h due). Use for
  day-to-day Next.js features, pages, Figma tasks, and bug fixes.
---

# Build Next.js Task / Feature / Fix (Full Pipeline)

Follow global `AGENTS.md`, `stacks/nextjs/RULES.md`, and `stacks/nextjs/standards/` strictly.

```text
Task + Reference
  → Standard-Sync Gate (Yes/No)
  → Preview-First (no code edits yet)
  → Confirm → Implement & Delete Preview
  → Lightweight Verify + First-Time Page-Wise Tests (Func → UI Sync → SEO + Suggestions)
  → Ask to Update Trackers (+48h due) & TASKS.md
```

## Steps

1. **Understand, Reference Check & Standard-Sync Gate (`Yes / No`)**
   - Read the task, reference (Figma / URL / screenshot), relevant files, and `docs/TASKS.md` (if present).
   - Search existing `components/ui/`, `components/layout/`, `components/shared/`, `integrations/`, `lib/`, and `hooks/` before creating anything new.
   - **Check our 4 core standards (`stacks/nextjs/RULES.md` Section 0):**
     1. Our Rules (`AGENTS.md` + pointers)
     2. Our Folder Structure (`standards/folder-structure.md`)
     3. Our Theme & Font Setup (`globals.css` / `theme-tokens.css` + `next/font`, end-to-end sync)
     4. Our SEO Manager (`lib/seo.ts`, `config/site.ts`, `sitemap.ts`, `robots.ts`)
   - If any of the 4 is missing or out of sync → **stop**, list the exact gaps, and ask **`Yes / No`** to sync them first (rename/move & `.md` edits still require confirmation). On `No`, do not force-sync existing files.
   - **If a bug:** trace and confirm the root cause before planning a patch.

2. **Clarify (Only If Needed)**
   If an API contract, auth behavior, or requirement is missing, ask **at most 2–3 short questions** and stop. Do not guess.

3. **Plan & Preview (Mandatory — No Code Edits Yet)**
   Do **not** modify any project code file yet. Show:
   - What will change and exact files to create or edit (`features/<module>/` + thin `app/` route + `integrations/` if third-party SDK)
   - Concise code/diff preview of the planned changes
   - For UI, page, component, or Figma tasks: a **temporary visual HTML preview** (keep outside project source/git when possible)
   - Planned verification checks

   **Wait for explicit confirmation (`Yes` / `ok` / `apply`):**
   - Tweaks requested → update **only** the preview and ask again.
   - Declined (`No`) or not confirmed → leave all project code untouched and delete any temporary preview file.

4. **Implement After Confirmation & Clean Up Preview**
   Only after the user confirms (`Yes` / `ok` / `apply`), build in clean slices (~200 lines max per component):
   1. `types.ts` & `schema.ts` (Zod schemas, `z.infer`, `{ success, message, data, meta }` API types)
   2. `services/` (use `lib/axios.ts`; wrap third-party SDKs in `integrations/<vendor>/`)
   3. `hooks/` / `store/` (hydration-safe state & data fetching)
   4. `components/` (Server Components default; `'use client'` leaf only; theme tokens + `next/font` only; `Loading/Empty/Error/Disabled` states; Zod inline validation; responsive 4 BP + accessible)
   5. Thin `app/` page wiring (`next/link` + `config/routes.ts`, `next/image` + `alt`, `buildPageMetadata()` / `generateMetadata()` for public pages or `noindex` for private pages)

   **Immediately after applying the real code, delete any temporary preview file.**
   Stop after **2–3 failed attempts** on the same error — summarize what was tried, likely root cause, and ask before retrying.

5. **Verify & First-Time Page-Wise Tests (No Auto Full Build)**
   - Run lightweight checks (`tsc --noEmit`, `lint`, targeted tests) and inspect `git diff` (remove unused imports, `console.log`, dead code, unrelated churn).
   - Do **not** run a full `build` automatically — ask confirmation first if useful.
   - Run **first-time page-wise tests** on the created/changed page(s):
     1. **Functionality + UI Sync** (`functional-test` + `ui-audit-test`): Smoke Load → Functionality flows (Zod, API, `401`, edge cases) → UI & end-to-end theme sync for each tested state.
     2. **Page-Wise SEO + Ranking Suggestions** (`seo-audit-test`): `noindex` check for private pages; full audit + **High / Medium / Low ranking suggestions** for public pages.
   - Present **one unified report table** (`Page | Functionality | Func | UI Sync | SEO | Error / Suggestion`). Report `Skipped / Pending Live URL` honestly when no browser/live server is available.

6. **Handoff & Tracker Confirmation (`+48h` Due)**
   - Summarize changes, files touched, root cause (for bugs, 1–2 lines), verification status, and next step.
   - Ask explicit **`Yes / No` confirmation** before updating any `.md` file:
     - `docs/ui-tracker.md`, `docs/functionality-tracker.md`, `docs/seo-tracker.md` (with `lastTestedAt`, **`nextDueAt = +48h`**, and per-page SEO ranking suggestions)
     - `docs/TASKS.md`
   - Never edit `.md` files automatically. If stale, remind the user every **5 chats**.
