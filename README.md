# `my-Ai-ruls` — Global Multi-Stack AI Rule Book

Single source of truth for AI-assisted development across **Antigravity, Codex, Claude Code, Cursor, and GitHub Copilot** — built as a **Global Core + Isolated Stack Packs** architecture.

> **Repo:** `hemang82/my-Ai-ruls` (`main`)
> **Active Stack Pack:** `stacks/nextjs/` ([RULES.md](./stacks/nextjs/RULES.md)) — *Future stacks plug in via `stacks/_template/`.*

---

## What's Inside

```text
.
├── AGENTS.md                            # Global Core (workflow, Preview-First, safety — all stacks)
├── CLAUDE.md                            # 1-line pointer -> AGENTS.md
├── .cursorrules                         # 1-line pointer -> AGENTS.md
├── .github/
│   └── copilot-instructions.md          # 1-line pointer -> AGENTS.md
├── core/
│   └── templates/
│       └── TASKS.md                     # Shared session memory & 5-chat tracking template
├── stacks/
│   ├── nextjs/                          # Stack 1 — Next.js (100% isolated)
│   │   ├── RULES.md                     # Standard-Sync Gate (Yes/No) + Next.js rules
│   │   ├── standards/
│   │   │   ├── folder-structure.md      # 10k+ users/day modular layout + quick placement table
│   │   │   ├── ui-theme-sync.md         # End-to-end tokens, next/font, 4 BP, UI states
│   │   │   └── seo-structure.md         # Metadata API, canonical, sitemap, robots, JSON-LD
│   │   ├── skills/
│   │   │   ├── setup-new-nextjs/SKILL.md
│   │   │   ├── onboard-old-nextjs/SKILL.md
│   │   │   ├── build-nextjs-task/SKILL.md   # Full pipeline: Sync → Preview → Build → Tests → Trackers
│   │   │   ├── ui-audit-test/SKILL.md       # Theme, font, responsive, state & a11y audit
│   │   │   ├── seo-audit-test/SKILL.md      # Page-wise SEO audit + ranking suggestions
│   │   │   ├── functional-test/SKILL.md     # Page-wise flow-first testing + unified table
│   │   │   └── retest-48h/SKILL.md          # First-time baseline + 48h regression re-test
│   │   └── templates/
│   │       ├── api-types.ts             # Standard { success, message, data, meta } types
│   │       ├── axios.ts                 # SSR-safe Axios client + 401 redirect
│   │       ├── routes.ts                # Centralized route constants
│   │       ├── theme-tokens.css         # Light/dark CSS theme tokens
│   │       ├── seo-helpers.ts           # buildPageMetadata() + safeJsonLd()
│   │       ├── ui-tracker.md            # Page-wise UI & theme sync tracker (+48h due)
│   │       ├── functionality-tracker.md # Page-wise functionality tracker (+48h due)
│   │       └── seo-tracker.md           # Page-wise SEO tracker + ranking suggestions (+48h due)
│   └── _template/
│       └── README.md                    # Blueprint to add future stacks in minutes
├── global-setup/
│   ├── auto-ask-nextjs-rules.md         # Multi-stack detect + 48h cooldown + 48h re-test alert
│   └── README.md                        # One-time Antigravity global setup guide
└── README.md                            # This guide & prompt shortcuts
```

---

## Key Highlights
- **Global Multi-Stack Architecture:** Common rules in root [AGENTS.md](./AGENTS.md); stack rules isolated in [stacks/nextjs/RULES.md](./stacks/nextjs/RULES.md) (zero cross-stack leakage).
- **Pre-Work Standard-Sync Gate (`Yes / No`):** Checks our rules, folder structure, end-to-end theme/font setup, and SEO manager before building; asks `Yes / No` before syncing anything.
- **6-Step Workflow + Preview-First (Task Mode):** `Understand → Clarify → Plan & Preview → Implement (delete preview) → Verify → Handoff`.
- **No Unnecessary Builds / No Silent `.md` or Rename Edits:** Asks confirmation before full `build`, renaming/moving files/folders, installing packages, git push/commit, or editing any `.md` / incremental tracker (with a **5-chat reminder** if stale).
- **Page-Wise Testing + SEO Growth:** `Smoke → Functionality → UI Sync for each state → Page-wise SEO + Ranking Suggestions` in one unified table, plus **48h re-test alerts**.

---

## How to Use

### Option A — Quick Manual Copy (Project Root)
Copy `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and `.github/copilot-instructions.md` into your project root (plus follow [stacks/nextjs/RULES.md](./stacks/nextjs/RULES.md) for Next.js repos).

### Option B — One-Command Copy
```bash
git clone --depth 1 https://github.com/hemang82/my-Ai-ruls.git /tmp/my-ai-ruls \
  && cp /tmp/my-ai-ruls/AGENTS.md /tmp/my-ai-ruls/CLAUDE.md /tmp/my-ai-ruls/.cursorrules . \
  && mkdir -p .github && cp /tmp/my-ai-ruls/.github/copilot-instructions.md .github/ \
  && rm -rf /tmp/my-ai-ruls
```

### Option C — Global Antigravity Auto-Ask (Recommended)
See [global-setup/README.md](./global-setup/README.md) — auto-detects matching stacks, stays silent on non-matching repos, waits **48 hours** after a `No`, and alerts when tracked pages are overdue for their **48h re-test**.

---

## Copy-Paste Developer Prompt Shortcuts

- **Resume any new chat / switch AI tools:**
  > `Read AGENTS.md and docs/TASKS.md, then continue the next task.`
- **Setup a new Next.js project:**
  > `Use setup-new-nextjs to scaffold this Next.js project.`
- **Onboard an existing / legacy Next.js repo:**
  > `Use onboard-old-nextjs to scan this repo safely (no code edits yet).`
- **Build a feature / page (with Figma or reference):**
  > `Use build-nextjs-task to build <feature name>. Reference: <Figma/URL>`
- **Run UI & end-to-end theme audit:**
  > `Use ui-audit-test on <route/page>.`
- **Run page-wise SEO audit + ranking suggestions:**
  > `Use seo-audit-test on <route/page> and include ranking improvement suggestions.`
- **Run page-wise functional testing (flow-first):**
  > `Use functional-test on <route/page>.`
- **Run 48-hour (2-day) regression re-test:**
  > `Use retest-48h to check overdue pages and re-test.`
- **Debug a bug (root cause first):**
  > `Debug root cause only — explain why before making the smallest fix.`
- **Review code without editing:**
  > `Review only (no edits). Group findings by Critical, Important, and Nice-to-have.`
