# Global Auto-Ask Rule: `nextjs-ai-rulsbook`

Place this rule in your Antigravity global configuration (`~/.gemini/config/AGENTS.md`) — or merge it into your existing global rule file.
Set `MY_AI_RULS_PATH` below to the local folder where you cloned `hemang82/my-Ai-ruls` (branch `nextjs-ai-rulsbook`).

---

## Next.js Project Rule-Book Prompt (With 48-Hour Cooldown)

At the start of the first message in any workspace:

1. **Detect Next.js First**
   - Check whether the workspace root (or `client/`) contains `next.config.*` or `"next"` in `package.json`.
   - **If this is NOT a Next.js project:** Do nothing. Do not ask about `nextjs-ai-rulsbook` and do not copy any files.

2. **Check Existing Rule Files**
   - Check if `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and `.github/copilot-instructions.md` already exist at the workspace root.
   - **If all already exist:** Do nothing and never overwrite them. Follow the project's existing `AGENTS.md`.
   - **If `AGENTS.md` exists but some pointer files are missing:** Mention it briefly once and ask before adding the missing pointers.

3. **Check 48-Hour (2-Day) Cooldown State**
   - Read `~/.gemini/config/nextjs-ruls-prompts.json` (treat as `{}` if missing).
   - Look up the current workspace's absolute path:
     - If `"never": true` → Do not ask again.
     - If `declinedAt` exists and is **less than 48 hours ago** → Stay silent and do not ask.

4. **Ask Once (`Yes / No`)**
   - If not recorded or `declinedAt` is **48 hours or older**, ask ONE short question before making any edits:
     > *"This looks like a Next.js project without `nextjs-ai-rulsbook` files. Add `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and `.github/copilot-instructions.md` to this project? (Yes / No / Never)"*
   - **On Yes:** Copy those 4 files from `<MY_AI_RULS_PATH>` into the workspace root (never overwrite existing files without confirming) and remove this workspace's entry from `~/.gemini/config/nextjs-ruls-prompts.json`.
   - **On No:** Save `{ "declinedAt": "<current ISO timestamp>" }` under this workspace's absolute path in `~/.gemini/config/nextjs-ruls-prompts.json`. Leave the project untouched.
   - **On Never:** Save `{ "never": true }` under this workspace's absolute path. Leave the project untouched.
