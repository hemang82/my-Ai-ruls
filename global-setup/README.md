# Global Antigravity Setup (Auto-Ask + 2-Day Cooldown)

Set this up **once** on your local machine so Antigravity automatically detects Next.js projects and offers to add `nextjs-ai-rulsbook` — staying silent on non-Next.js projects and waiting **48 hours (2 days)** before asking again if you say **No**.

## 1. Clone `my-Ai-ruls` (`main`) locally
```bash
git clone https://github.com/hemang82/my-Ai-ruls.git ~/my-ai-ruls
```

## 2. Add the Global Rule to Antigravity
Copy the rule from [auto-ask-nextjs-rules.md](./auto-ask-nextjs-rules.md) into `~/.gemini/config/AGENTS.md` (if the file already exists, append it instead of overwriting), and replace `<MY_AI_RULS_PATH>` with your cloned path (e.g., `~/my-ai-ruls`).

## 3. Register the Reusable Skills Globally (Optional)
Create or update `~/.gemini/config/skills.json` (add one entry per stack pack you use):
```json
{
  "entries": [
    {
      "path": "~/my-ai-ruls/stacks/nextjs/skills"
    }
  ]
}
```

## 4. Keep Rules Updated Anytime
Whenever you update `my-Ai-ruls` on GitHub:
```bash
git -C ~/my-ai-ruls pull
```

> **Note:** Declined projects are tracked outside your repos in `~/.gemini/config/nextjs-ruls-prompts.json`, so saying **No** never adds or modifies any file in your project.
