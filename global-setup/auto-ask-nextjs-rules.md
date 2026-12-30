# Global Auto-Ask Rule: Multi-Stack Detection, React → Next.js Prompt, First-Time Checklist & 48h Re-Test Alert

Place this rule in your Antigravity global configuration (`~/.gemini/config/AGENTS.md`) — or merge it into your existing global rule file.
Set `<MY_AI_RULS_PATH>` to the local folder where you cloned `hemang82/my-Ai-ruls` (`main` branch, e.g., `~/my-ai-ruls`).

---

## Stack Detection Table
*(Add 1 row here whenever you add a new pack under `stacks/<stack>/`. In monorepos, check each sub-app folder independently — e.g., `client/` and `server/`.)*

| Stack Pack | Detection Signal | Stack Rules File | Skills Folder |
| :--- | :--- | :--- | :--- |
| **`nextjs`** *(Active)* | `"next"` in `package.json` or `next.config.*` (root or `client/`) | `stacks/nextjs/RULES.md` | `stacks/nextjs/skills/` |
| **`react-js` → Offer Convert** | `"react"` in `package.json` (Vite/CRA) **and NO `"next"`** | Ask to convert to `nextjs` (`Yes / No / Never`) | — |
| *`express` (Future)* | `"express"` in `package.json` (root or `server/`) | `stacks/express/RULES.md` | `stacks/express/skills/` |
| *`flutter` (Future)* | `pubspec.yaml` exists | `stacks/flutter/RULES.md` | `stacks/flutter/skills/` |
| *`python` (Future)* | `pyproject.toml` or `requirements.txt` exists | `stacks/python/RULES.md` | `stacks/python/skills/` |

---

## Workspace Startup Check (With 48-Hour Cooldown)

At the start of the first message in any workspace:

1. **Detect Matching Stack(s)**
   - Match the workspace against active rows in the **Stack Detection Table** above.
   - **If it is a plain React.js project (no `"next"`):**
     - First check cooldown state (Step 3). If not declined within 48h and not `"never": true`, ask ONE short question:
       > *"This looks like a React.js project. Convert it to Next.js (App Router + TypeScript) and set up our rules + folder structure? (Yes / No / Never)"*
     - **On `No` / `Never`:** Save `declinedAt` (or `"never": true`) in `~/.gemini/config/nextjs-ruls-prompts.json` and leave the React project **100% untouched** (do NOT convert, do NOT add Next.js rules).
     - **On `Yes`:** Remove cooldown entry and run the **First-Time Onboarding Checklist** below (converting safely with Preview-First + confirmation before moving files, installing packages, editing `.md` files, or running `build` — then organizing into `stacks/nextjs/standards/folder-structure.md`).
   - **If no active stack matches:** Do nothing. Stay silent and do not copy any files.

2. **Check Existing Rule Files (For Next.js Projects)**
   - Check if `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and `.github/copilot-instructions.md` exist at the workspace root.
   - **If all already exist:** Do nothing and never overwrite them. Follow the project's `AGENTS.md` + `stacks/nextjs/RULES.md`, then check **Step 5 (48h Re-Test Alert)** and **Step 6 (Global `.md` Update Sync)**.
   - **If `AGENTS.md` exists but pointer files are missing:** Mention briefly once and ask before adding the missing pointers.

3. **Check 48-Hour (2-Day) Cooldown State**
   - Read `~/.gemini/config/nextjs-ruls-prompts.json` (treat as `{}` if missing).
   - Look up the workspace's absolute path:
     - If `"never": true` → Do not ask again.
     - If `declinedAt` exists and is **less than 48 hours ago** → Stay silent and do not ask.

4. **Ask Once (`Yes / No / Never`)**
   - If not recorded or `declinedAt` is **48 hours or older**, ask ONE short question before making any edits:
     > *"Detected `<stack>` project without `my-Ai-ruls` files. Add `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and `.github/copilot-instructions.md` to this project? (Yes / No / Never)"*
   - **On Yes:** Copy those 4 root files from `<MY_AI_RULS_PATH>` into the workspace root (never overwrite existing files without confirming), remove this workspace's entry from `~/.gemini/config/nextjs-ruls-prompts.json`, and offer the **First-Time Onboarding Checklist** below.
   - **On No:** Save `{ "declinedAt": "<current ISO timestamp>" }` under this workspace's absolute path. Leave the project untouched.
   - **On Never:** Save `{ "never": true }` under this workspace's absolute path. Leave the project untouched.

5. **48-Hour (2-Day) Re-Test Alert (For Onboarded Projects)**
   - If `docs/ui-tracker.md`, `docs/functionality-tracker.md`, or `docs/seo-tracker.md` exists in the workspace, check each page's `nextDueAt` timestamp.
   - If **any page is overdue (`current time >= nextDueAt`, i.e., ≥ 48 hours passed)** or marked `Fail` / `Needs Sync`, show a concise list of overdue pages and ask ONE short question:
     > *"These pages are due for their 48h re-test: `<routes>`. 48h re-test run karu? (Yes / No)"*
   - **On Yes:** Run `retest-48h` (page-wise `Func → UI Sync → SEO + Suggestions`, no auto full `build`, confirm before editing trackers).
   - **On No:** Stay silent for the rest of this chat and do not modify any tracker or code file.

6. **Global `.md` Update Sync (Only Changed File — Single Option: `Yes`)**
   - After you pull updated rules from Git into `<MY_AI_RULS_PATH>`, compare the project's synced rule `.md` file(s) (e.g., `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, or a copied `RULES.md`) individually against `<MY_AI_RULS_PATH>` (ignoring any `## Project Facts` / project-specific block if present).
   - **If no file changed:** Stay silent.
   - **If specific `.md` file(s) changed:** List **only the changed file(s)** and ask ONE short prompt with a single option (**`Yes`**):
     > *"Global update available for: `<changed-file(s)>`. Update only these `.md` file(s) in this project? (`Yes`)"*
   - **On `Yes`:** Update **only** those changed `.md` file(s) (preserving any `## Project Facts` section). Never touch unchanged `.md` files.
   - **Without `Yes`:** Do **not** modify any `.md` file.

---

## First-Time Onboarding Checklist (Every Requirement Confirmed in Order)
When onboarding a project for the **first time** (or after confirming React → Next.js conversion), call each step **in order with explicit `Yes / No` confirmation** — never skip or run silently:

1. **Stack Confirm:** Confirm Next.js (or convert React.js → Next.js with safe plan & Preview-First).
2. **Rule Files Confirm:** Add `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`.
3. **Standard-Sync Gate (`Yes / No`):** Check our folder structure (`folder-structure.md`), end-to-end theme & `next/font` setup (`ui-theme-sync.md`), and SEO manager (`seo-structure.md`); list gaps and sync only on `Yes`.
4. **Packages & File Moves Confirm:** Ask before installing any new dependency (`package.json` checked first) or renaming/moving any existing file/folder.
5. **Trackers & First-Time Baseline Confirm:** Ask before creating `docs/TASKS.md`, `docs/ui-tracker.md`, `docs/functionality-tracker.md`, and `docs/seo-tracker.md` → run first-time page-wise tests (`Func → UI Sync → SEO + Lightweight + Ranking Suggestions`) → ask before writing results (`nextDueAt = +48h`).
6. **Full `build` Confirm (Optional):** Never run `build` automatically — ask first if a build check is desired.
