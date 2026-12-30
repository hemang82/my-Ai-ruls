# New Stack Pack Blueprint (`stacks/_template/`)

Copy this folder to `stacks/<new-stack>/` (for example: `stacks/express/`, `stacks/react-vite/`, `stacks/flutter/`, `stacks/python/`) whenever you want to add support for another stack without changing global `AGENTS.md` or existing stacks.

## Recommended Layout
```text
stacks/<new-stack>/
├── RULES.md            # Stack-only rules (with a Scope Guard at the top!)
├── standards/          # Fixed folder structure, style/architecture, quality checklists
├── skills/             # Stack-specific SKILL.md playbooks (setup, onboard, build, audit)
│   └── <skill-name>/
│       └── SKILL.md
└── templates/          # Ready starter code & page/module tracker templates
```

## 3 Steps to Wire a New Stack
1. Create `stacks/<new-stack>/RULES.md` with a **Scope Guard** stating exactly how to detect the stack (e.g., `express` in `package.json`, `pubspec.yaml`, `pyproject.toml`).
2. Add a 1-line link in root `AGENTS.md` (`Section 6 — Stack Packs`).
3. Add a detection row in `global-setup/auto-ask-nextjs-rules.md` (or multi-stack auto-ask rule) and register `~/my-ai-ruls/stacks/<new-stack>/skills` in `~/.gemini/config/skills.json`.

*(Common workflow, Preview-First, `.md` confirmation + 5-chat reminder, build confirmation, rename guard, git safety, and `core/templates/TASKS.md` are automatically inherited from root `AGENTS.md`.)*
