---
name: onboard-old-nextjs
description: >-
  Safely scan an existing or legacy Next.js project without refactoring or
  breaking working code, summarize its current architecture, and prepare a safe
  onboarding plan for adopting `nextjs-ai-rulsbook` rules on new features only.
  Use when connecting or onboarding an already-running Next.js repository.
---

# Onboard Existing / Legacy Next.js Project

Follow global `AGENTS.md` and `stacks/nextjs/RULES.md` strictly. **Do NOT refactor, move, or delete existing working code.**

## Steps

1. **Read-Only Repository Scan**
   Inspect without editing any file:
   - `package.json` (verify `next` version, App Router vs Pages Router, UI lib, state manager, validation, HTTP client, scripts)
   - `next.config.*` and `tsconfig.json` (aliases like `@/*`)
   - Folder layout (`src/` vs `app/` vs `pages/`, existing `components/`, `lib/`, `hooks/`, `services/`)
   - Existing AI instruction files (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`, `docs/TASKS.md`)
   - `.env.example` (never read or print secret values from `.env`)

2. **Present a Concise Scan Summary**
   Report in short bullets:
   - Next.js version & router type (`App Router` or `Pages Router`)
   - Installed UI library, HTTP client, validation, and state library
   - Available scripts (`dev`, `lint`, `typecheck`, `test`, `build`)
   - Any existing AI/rule files found (warn against overwriting them)
   - Risks or mismatches with `nextjs-ai-rulsbook`

3. **Propose Safe Adoption Strategy (Strangler Approach)**
   - Keep all existing working folders and code untouched.
   - Apply minimum targeted fixes when editing old files.
   - Place **new** features under `features/<module>/` (matching the repo's existing root, e.g., `src/` or `client/src/`).
   - Never overwrite existing `AGENTS.md` / `CLAUDE.md` — propose merging project-specific facts instead.

4. **Ask Confirmation Before Creating/Editing `.md` Files**
   Ask explicit confirmation before creating or updating:
   - `AGENTS.md` (with a short "Project Facts" section for this repo)
   - Pointer files (`CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`)
   - `docs/TASKS.md` (from `core/templates/TASKS.md`)
   If the user declines, leave all `.md` files untouched.

5. **Handoff**
   Confirm onboarding status, list any files added (if approved), and ask what the first task should be. Do not run a full `build` unless the user requests it.
