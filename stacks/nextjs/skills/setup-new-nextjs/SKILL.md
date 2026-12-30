---
name: setup-new-nextjs
description: >-
  Scaffold a brand-new Next.js (App Router + TypeScript + Tailwind CSS) project
  using the fixed `nextjs-ai-rulsbook` folder structure, starter templates, and
  AI tool pointer files. Use when the user asks to create or initialize a new
  Next.js project from scratch.
---

# Setup New Next.js Project

Follow global `AGENTS.md` and `stacks/nextjs/RULES.md` strictly while running this procedure.

## Steps

1. **Confirm Stack Choices (If Missing)**
   Ask at most 3 short questions and wait for confirmation before scaffolding:
   - UI library: `shadcn/ui` or `Ant Design`?
   - Folder root: `src/` (standalone Next.js) or `client/src/` (MERN monorepo)?
   - Package manager / state: confirm `npm` (or `pnpm`) and `Zustand` + `Axios` + `Zod` (check if auth uses HTTP-only cookies or Bearer tokens).

2. **Share Short Plan**
   List the folders, files, and dependencies to install. Wait for user `ok` before creating files or installing packages (per Package Install Guard).

3. **Create Fixed Folder Structure**
   Use `src/` (or `client/src/` if monorepo):
   ```text
   src/
   ├── app/
   │   ├── (auth)/
   │   ├── (dashboard)/
   │   ├── layout.tsx
   │   └── globals.css
   ├── components/
   │   ├── ui/
   │   └── layout/
   ├── features/
   ├── lib/
   │   ├── axios.ts          # Copy from stacks/nextjs/templates/axios.ts
   │   └── api-types.ts      # Copy from stacks/nextjs/templates/api-types.ts
   ├── store/
   └── config/
       └── routes.ts         # Copy from stacks/nextjs/templates/routes.ts
   ```
   Also copy `.env.example` with `NEXT_PUBLIC_API_BASE_URL=` (no real secrets).

4. **Install Only Required Dependencies**
   Check `package.json` first. Install only what is missing and confirmed (`zod`, `axios`, `zustand`, selected UI library).

5. **Add AI Rule Files (With Confirmation)**
   Ask confirmation before creating or editing any `.md` files in the new project:
   - `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`
   - `docs/TASKS.md` (from `core/templates/TASKS.md`)

6. **Verify Setup**
   - Run lightweight checks: typecheck (`npx tsc --noEmit`) and lint (`npm run lint`).
   - Do **not** run a full `npm run build` automatically — ask the user first if they want a full build check.
   - Check `git status` and report clearly what passed, failed, or was skipped.
