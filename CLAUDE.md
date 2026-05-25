# anti-sycophant

This repo is a pack of skills designed to get AI assistants — including Claude — to stop agreeing with bad product ideas by default. The skills install as a Claude Code plugin, but the underlying `SKILL.md` files are portable Markdown and work with any LLM.

## What's in here

```
skills/
  prove-the-premise/     SKILL.md   Pressure-test an idea's premise before any build.
  hobby-or-business/     SKILL.md   Separate project enthusiasm from business reality.
  one-real-conversation/ SKILL.md   Reject validation theater; demand one honest human conversation.

.claude/commands/        Two slash commands: /validate-idea, /reality-check
.gemini/commands/        Same two, as Gemini CLI TOML
docs/                    Per-tool setup guides (Claude Code, Claude.ai, Cursor, Gemini, Codex, others)
.claude-plugin/          Claude Code plugin + marketplace manifests
```

## Conventions

- One skill per directory: `skills/<kebab-case-name>/SKILL.md`. The directory name must match the `name:` frontmatter field exactly.
- Every skill has YAML frontmatter with `name` and `description`. The description must include both *what* the skill does and explicit `Use when` / `Do NOT use when` clauses — the model decides whether to load the skill purely from the description.
- Every skill has an off-switch. A skill without one becomes a nag and gets ignored.
- Skills are short by default in the *output* they produce, even when the skill body itself is long. "Lead with the verdict, two or three points, offer to expand" is the response shape.

## When working in this repo

- New skills go in `skills/<name>/SKILL.md` only. No `scripts/` directory unless the skill actually ships a runnable helper.
- Don't add hooks, validation pipelines, or test infrastructure unless asked. The repo is intentionally minimal.
- Don't soften the tone of existing skills. Bluntness is the point. But never cruelty — that's a tone bug, not toughness.
- Cross-reference skills by name rather than duplicating content (e.g. "see `one-real-conversation` for validation theater").
- See `docs/skill-anatomy.md` for the full format spec and `CONTRIBUTING.md` for the quality bar.
