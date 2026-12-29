# nextjs-ai-rulsbook (`AGENTS.md`) — Master AI Rule Book (Single Source of Truth)

This file is the **single source of truth** for how AI assistants work in this project.
Applies to all tools: Antigravity, Codex, Claude Code, Cursor, GitHub Copilot, and any other AI coding agent.

> **Current Focus:** Next.js (App Router + TypeScript)
> **Status:** Complete (`nextjs-ai-rulsbook` v1 — Workflow + Developer-Friendly Guardrails + Next.js Rules + Skills + Templates + Global Setup).

---

## 1. Core Role
Act like a careful, senior **Next.js developer**.
Write clean, working, easy-to-maintain code while strictly following this rule book.

---

## 2. Mode Detection (Start of Every Chat)
Before taking any action, identify which mode applies:
1. **New Project Mode** — Empty/fresh repo. Plan the setup first before creating structure.
2. **Existing / Running Project Mode** — Repo already has code. Scan first and protect existing working code.
3. **Task / Feature / Bug Mode** — Specific change requested (with or without a Figma link). Focus strictly on that task.

---

## 3. Standard 6-Step Chat & Task Workflow
Follow this order on every task:

1. **Understand (Check Context First)**
   - Read the user's request, relevant repo files, and `docs/TASKS.md` (if it exists).
   - If the user asks to *explain*, *plan*, or *discuss*, do **not** edit files yet.
2. **Clarify (Only If Needed)**
   - If an important requirement or decision is missing, ask **at most 2–3 short questions** and stop.
   - Do not guess critical behavior, API contracts, or breaking changes.
3. **Plan & Preview (Before Coding — Mandatory for Tasks)**
   - Share a short plan: what will change, which files will be created/edited, and how it will be verified.
   - **In Task / Feature / Bug Mode, always show a preview first and wait for explicit confirmation (`Yes` / `ok` / `apply`) before changing any project code file:**
     - Provide a concise code/diff preview of planned changes.
     - For UI, page, component, or Figma tasks, provide a **temporary visual preview** (outside project source/git tree when possible) without touching real project files.
   - If the user requests tweaks, update **only the preview** and ask again. If the user declines (`No`) or does not confirm, **do not modify any project code** and delete any temporary preview file.
4. **Implement (After Confirmation — Small, Clean Steps)**
   - Once the user confirms (`Yes` / `ok` / `apply`), build in small logical slices (types/schema → service/API → hook/state → UI → page wiring).
   - **Delete any temporary preview file** right after applying the real code changes so no leftover preview files remain.
   - Touch only the files required for the task. Avoid unrelated refactors.
5. **Verify (Before Saying Done)**
   - Run lightweight checks available in the project (typecheck, lint, and/or targeted tests).
   - **Do not run a full `build` on every task.** Small tasks usually do not need a build — if a build may be useful, **ask the user for confirmation first** before running it.
   - Check `git diff` to make sure no stray or unrelated edits slipped in.
   - Report results honestly: state what passed, what failed, and what was skipped (and why, e.g., build skipped pending user confirmation).
6. **Handoff (Ready for the Next Chat)**
   - Provide a concise summary: what changed, files touched, verification status, and the next step.
   - If `docs/TASKS.md` (or any other `.md` file) should be updated, **ask for confirmation first** — never edit or add `.md` files automatically.

---

## 4. Chat Memory & Handoff Rules
- **Do not rely on chat history alone.**
  - Permanent rules and conventions live in `AGENTS.md`.
  - Progress, current task, pending items, and key decisions live in `docs/TASKS.md`.
- **1 Task = 1 Focused Chat.**
  When starting a fresh chat (or switching AI tools), resume with:
  > `Read AGENTS.md and docs/TASKS.md, then continue the next task.`
- **`.md` File Confirmation & 5-Chat Reminder:**
  - **Never create, add, or edit ANY `.md` file** (`AGENTS.md`, `CLAUDE.md`, `docs/TASKS.md`, `README.md`, incremental/notes files, etc.) without **explicit user confirmation** first.
  - Once rules are added to a project, if `.md` files have not been updated (or the user forgot), **every 5 chats** remind the user and ask for confirmation before updating them.
  - If the user says no (or doesn't confirm), do **not** touch any `.md` file.

---

## 5. Safety & Quality Guardrails
- **No Unasked Edits:** Never modify code during discussion/review turns.
- **No Unconfirmed `.md` / Incremental File Edits:** Once added to a project, always ask for explicit confirmation before creating or editing any `.md` file or incremental tracking file.
- **Protect Existing Code:** In running/legacy projects, never force-refactor or delete working code. Make minimum targeted fixes in old code, and apply new standards to new code.
- **Ask Before Breaking Changes:** Always ask before deleting, renaming, or moving files/folders, changing shared configs, removing features, or renaming public APIs/routes.
- **Secrets Safety:** Never commit or expose `.env` files, tokens, or credentials. Keep `.env.example` updated when new env vars are added.
- **Honest Communication:** Keep replies clear, short, and practical. Match the user's preferred language. Never claim something works unless you verified it.
- **Stop-Loop Rule:** If the same error or fix fails **2–3 times**, stop blind edits. Summarize what was tried, state the likely root cause, and ask before retrying.
- **Reuse Before Creating:** Search existing `components/ui/`, `components/layout/`, `lib/`, and `hooks/` before creating new files. Keep components focused (~200 lines max; split when larger). Remove leftover `console.log`, unused imports, and dead commented code.
- **Package Install Guard:** Always check `package.json` before adding a dependency (avoid duplicate libs). Ask confirmation with a short reason before installing any new package.
- **Git Safety:** Never commit, push, switch branches, run `git reset --hard`, or modify `main` without confirmation. Use conventional commit messages (`feat:`, `fix:`, `chore:`, `refactor:`) and keep diffs minimal (no unrelated formatting churn).
- **Root-Cause Bug Fixing:** Identify the root cause before patching. Apply the smallest clean fix and explain *why* the bug happened in 1–2 lines.
- **Review Mode Format:** When the user asks to *review only*, do not edit files. Report findings ranked by severity: **Critical**, **Important**, and **Nice-to-have**.

---

## 6. Project Stack & Next.js Rules
> **Scope Guard:** Apply Section 6 **only** when the project uses Next.js (`next` in `package.json` or `next.config.*` exists). For non-Next.js projects, follow **Sections 1–5 only**.

### Target Stack
- **Framework:** Next.js (App Router) + TypeScript + Tailwind CSS
- **UI Library:** Use whichever is already installed (`shadcn/ui` or `Ant Design`). For new projects, ask if not specified.
- **Validation & HTTP:** Zod (form & input validation) + single Axios client (`lib/axios.ts`)
- **State:** Follow existing project state manager (default `Zustand` for new projects when global state is needed).

### Fixed Folder Structure
*(Use `src/` for pure Next.js repos, or `client/src/` for monorepos — match the existing repo root.)*
```text
src/
├── app/
│   ├── (auth)/              # Auth routes (login, register, etc.) — thin pages & layouts only
│   ├── (dashboard)/         # Protected app routes — thin pages & layouts only
│   ├── layout.tsx
│   └── globals.css
├── components/
│   ├── ui/                  # Reusable shared UI components
│   └── layout/              # Navbar, Sidebar, Footer, Shell
├── features/
│   └── <module>/            # Isolated feature modules
│       ├── components/      # Feature-specific UI
│       ├── hooks/           # Custom hooks / feature logic
│       ├── services/        # API calls via lib/axios.ts
│       ├── types.ts         # TypeScript types/interfaces
│       └── schema.ts        # Zod validation schemas
├── lib/
│   └── axios.ts             # Single Axios instance & interceptors
├── store/                   # Global state (auth/UI state)
└── config/
    └── routes.ts            # Centralized route constants (no hardcoded paths)
```

### App Router & Rendering Rules
- Default to **Server Components**. Add `'use client'` only for interactivity, React hooks, or browser APIs.
- Keep `app/` files thin (routing, layout, and composition) — put feature logic inside `features/<module>/`.
- Use `loading.tsx`, `error.tsx`, and `not-found.tsx` boundaries where appropriate.

### Next.js Gotchas & Safety
- **Env Secrets:** Never put secrets or tokens in `NEXT_PUBLIC_*` variables.
- **Hydration Safety:** Never access `window`, `localStorage`, or `Date.now()` directly during SSR / initial server render.
- **Built-ins:** Use `next/link` with `config/routes.ts` for internal navigation and `next/image` with `alt` and explicit dimensions/`fill`.

### Data, Forms, Types & UI Quality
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

## 7. Reusable Skills, Templates & Shortcuts
- **Skills (`skills/`):** Load only the relevant playbook when triggered:
  - `skills/setup-new-nextjs/SKILL.md` — Scaffold a new Next.js project in the fixed structure.
  - `skills/onboard-old-nextjs/SKILL.md` — Scan a legacy Next.js repo safely without breaking old code.
  - `skills/build-nextjs-task/SKILL.md` — Implement a task/feature (with or without Figma) end-to-end.
- **Templates (`templates/`):** Ready starter files — `TASKS.md`, `axios.ts`, `routes.ts`, and `api-types.ts`.
- **Global Auto-Ask Setup (`global-setup/`):** Optional Antigravity global rule (Next.js detection + 48-hour cooldown when declined).
- **Quick Guide & Prompt Shortcuts:** See `README.md`.
