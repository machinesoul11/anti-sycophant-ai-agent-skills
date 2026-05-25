# Cursor setup

Cursor reads project rules from `.cursor/rules/` (project-scoped) or your global Cursor settings (workspace-wide). The skills here are plain Markdown — drop them in either location.

## Quickest install (project-scoped)

```bash
git clone https://github.com/machinesoul11/anti-sycophant-ai-agent-skills.git
mkdir -p .cursor/rules
cp anti-sycophant-ai-agent-skills/skills/prove-the-premise/SKILL.md     .cursor/rules/prove-the-premise.mdc
cp anti-sycophant-ai-agent-skills/skills/hobby-or-business/SKILL.md     .cursor/rules/hobby-or-business.mdc
cp anti-sycophant-ai-agent-skills/skills/one-real-conversation/SKILL.md .cursor/rules/one-real-conversation.mdc
```

The `.mdc` extension is what Cursor expects for rules files. The YAML frontmatter at the top of each skill is valid `.mdc` metadata, so you don't need to edit anything.

## Global setup

If you want these skills active in every Cursor project:

1. Open Cursor → Settings → **Rules for AI**
2. Paste the contents of each `SKILL.md` (or just the ones you want) into the global rules box, separated by `---`.

## Recommended: scope by file pattern

Cursor lets each `.mdc` file declare which files it applies to via the `globs` frontmatter field. For these skills, leave the glob blank or set it to `**/*` — they're triggered by what the user asks, not by what files are open.

## Using them

Once installed, the skills fire automatically when you say things like:

- "I want to build a note-taking app, what stack?"  → `prove-the-premise` kicks in
- "How do I monetize this side project?"  → `hobby-or-business` kicks in
- "Should I post this on r/SideProject to validate?"  → `one-real-conversation` kicks in

You can also explicitly invoke them: *"Apply the prove-the-premise rule to this idea."*

## Notes

- Cursor doesn't natively support slash commands the way Claude Code does. The `/validate-idea` and `/reality-check` commands in this repo don't apply to Cursor — use direct invocation or trigger phrases.
- If you find the skills firing too aggressively on small/learning projects, the off-switch in each skill should handle that. If it doesn't, file an issue — false positives are bugs.
