# Other agents (Windsurf, OpenCode, Copilot, anything else)

The skills are plain Markdown with YAML frontmatter. Any tool that accepts a system prompt, a rules file, or an instructions file can use them.

## The universal recipe

Every coding agent has *some* place to put persistent instructions. Find it, paste the skill(s) in, and you're done.

| Tool | Where instructions go |
|---|---|
| Windsurf | `.windsurfrules` at project root, or workspace settings |
| OpenCode | `AGENTS.md` at project root, plus `skills/` directory if it supports skill auto-discovery |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Continue.dev | `.continuerules` or `~/.continue/config.json` |
| Aider | `CONVENTIONS.md` referenced via `--read` flag |
| Cline | `.clinerules` at project root |
| Roo Code | `.roo/rules/` directory |
| Kiro | `.kiro/skills/` directory |
| Anything else | Look for "system prompt," "rules," "instructions," or "context" in settings |

## What to paste

Open `skills/<skill-name>/SKILL.md` and copy the whole file — frontmatter and all. Most tools ignore the YAML, the ones that don't will treat it as metadata.

If you want all three skills:

```bash
cat skills/*/SKILL.md
```

Pipe that into your tool's rules file.

## Loading all three vs. just one

Load all three if you want general coverage. They're trigger-based, so they stay silent until something in the conversation matches. Total weight is ~6,000 words combined — small enough that context budget is rarely the issue.

Load just one if your project has a specific need (e.g., you keep getting the AI to invent monetization for a thing — load `hobby-or-business` only).

## If your tool has no rules file at all

Paste the skill into your first message of every conversation. Tedious but it works. This is also the fallback for any web-based chat interface that doesn't support persistent context.

## Adding slash-command-style entry points

If your tool supports custom commands (Cline, Aider, etc.), you can wrap each skill in a one-line trigger. Example for Aider:

```bash
aider --message "Apply prove-the-premise to: $1" file_to_review
```

For tools without command systems, the trigger phrases in each skill's `description` field do the job — say *"how do I monetize my X"* and `hobby-or-business` fires.

## When in doubt

The skills are designed so that pasting the body into any LLM prompt produces the right behavior. If a specific tool isn't behaving as expected, the most common fix is to add one line above the pasted skill:

```
Apply the following skill exactly when its "Use when" triggers match the user's request.
```
