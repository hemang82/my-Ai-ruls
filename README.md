# `nextjs-ai-rulsbook` — Universal Next.js AI Rule Book

Single source of truth for AI-assisted **Next.js (App Router + TypeScript)** development across **Antigravity, Codex, Claude Code, Cursor, and GitHub Copilot**.

> **Branch:** `nextjs-ai-rulsbook` (repo: `hemang82/my-Ai-ruls`)

---

## What's Inside

```text
.
├── AGENTS.md                        # Master rule book (Workflow + Guardrails + Next.js Rules)
├── CLAUDE.md                        # 1-line pointer -> AGENTS.md
├── .cursorrules                     # 1-line pointer -> AGENTS.md
├── .github/
│   └── copilot-instructions.md      # 1-line pointer -> AGENTS.md
├── skills/
│   ├── setup-new-nextjs/SKILL.md    # Scaffold a brand-new Next.js project
│   ├── onboard-old-nextjs/SKILL.md  # Scan & onboard a legacy Next.js repo safely
│   └── build-nextjs-task/SKILL.md   # Build a task/feature (with or without Figma)
├── templates/
│   ├── TASKS.md                     # Session memory & 5-chat tracking template
│   ├── api-types.ts                 # Standard { success, message, data, meta } types
│   ├── axios.ts                     # SSR-safe Axios client + 401 redirect
│   └── routes.ts                    # Centralized route constants
├── global-setup/
│   ├── auto-ask-nextjs-rules.md     # Global rule: Next.js detect + 48h cooldown
│   └── README.md                    # One-time Antigravity global setup guide
└── README.md                        # This guide & prompt shortcuts
```

---

## Key Highlights
- **6-Step Chat & Task Workflow:** `Understand → Clarify → Plan → Implement → Verify → Handoff`
- **No Unnecessary Builds:** Runs lightweight checks (`typecheck`, `lint`, targeted tests) and asks confirmation before running a full `build`.
- **No Silent `.md` Edits:** Never creates/edits any `.md` or incremental tracking file without explicit confirmation, and reminds you every **5 chats** if `.md` files are stale.
- **Developer-Friendly Guardrails:** Stop-loop rule (2–3 tries), reuse before creating, package install guard, git safety, root-cause bug fixing, review-only mode, auth/401 safety, and non-Next.js scope guard.
- **Legacy Project Safe:** Protects working code; new features go into `features/<module>/`.

---

## How to Add to Any Next.js Project

### Option A — Quick Manual Copy (Project Root)
Copy these 4 files into your Next.js project's root folder (where `package.json` lives):
- `AGENTS.md`
- `CLAUDE.md`
- `.cursorrules`
- `.github/copilot-instructions.md`

### Option B — One-Command Copy
```bash
git clone -b nextjs-ai-rulsbook --depth 1 https://github.com/hemang82/my-Ai-ruls.git /tmp/my-ai-ruls \
  && cp /tmp/my-ai-ruls/AGENTS.md /tmp/my-ai-ruls/CLAUDE.md /tmp/my-ai-ruls/.cursorrules . \
  && mkdir -p .github && cp /tmp/my-ai-ruls/.github/copilot-instructions.md .github/ \
  && rm -rf /tmp/my-ai-ruls
```

### Option C — Global Antigravity Auto-Ask (Recommended)
See [global-setup/README.md](./global-setup/README.md) — detects Next.js projects automatically, skips non-Next.js repos, asks `Yes / No / Never`, and waits **48 hours** before asking again after a `No`.

---

## Copy-Paste Developer Prompt Shortcuts

- **Resume any new chat / switch AI tools:**
  > `Read AGENTS.md and docs/TASKS.md, then continue the next task.`
- **Setup a new Next.js project:**
  > `Use setup-new-nextjs to scaffold this Next.js project.`
- **Onboard an existing / legacy Next.js repo:**
  > `Use onboard-old-nextjs to scan this repo safely (no code edits yet).`
- **Build a feature / page with Figma:**
  > `Use build-nextjs-task to build <feature name>. Figma: <link>`
- **Debug a bug (root cause first):**
  > `Debug root cause only — explain why before making the smallest fix.`
- **Review code without editing:**
  > `Review only (no edits). Group findings by Critical, Important, and Nice-to-have.`
