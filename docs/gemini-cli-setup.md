# Gemini CLI setup

Gemini CLI supports persistent context via `GEMINI.md` and custom slash commands via `.gemini/commands/*.toml`. Both work with this pack — **but the slash commands depend on the skills being loaded into context first**, because the commands refer to skills by name, not by embedded content. Install the skills into `GEMINI.md` first, then add the commands.

## Step 1 — Load the skills into GEMINI.md (required)

```bash
git clone https://github.com/machinesoul11/anti-sycophant-ai-agent-skills.git
cat anti-sycophant-ai-agent-skills/skills/*/SKILL.md >> GEMINI.md
```

Or, for a single skill:

```bash
cat anti-sycophant-ai-agent-skills/skills/prove-the-premise/SKILL.md >> GEMINI.md
```

Once the skill content is in `GEMINI.md`, Gemini will auto-trigger on the phrases listed in each skill's `Use when` clause — you don't need the slash commands for the skills to fire.

## Step 2 — Add the slash commands (optional but recommended)

The pack ships two TOML commands:

- `/validate-idea <your idea>` → runs `prove-the-premise` + `one-real-conversation`
- `/reality-check <thing>` → runs `hobby-or-business`

Project-scoped install:

```bash
git clone https://github.com/machinesoul11/anti-sycophant-ai-agent-skills.git
mkdir -p .gemini/commands
cp anti-sycophant-ai-agent-skills/.gemini/commands/*.toml .gemini/commands/
```

Global install (available in every project):

```bash
mkdir -p ~/.gemini/commands
cp anti-sycophant-ai-agent-skills/.gemini/commands/*.toml ~/.gemini/commands/
```

## Native skills (if your Gemini CLI version supports them)

Newer Gemini CLI versions have native skill support that auto-discovers `SKILL.md` files. If yours does:

```bash
gemini skills install ./anti-sycophant-ai-agent-skills/skills/
```

## Verifying

Try:

```
gemini "I want to build a note-taking app, what stack should I use?"
```

If `prove-the-premise` is loaded, Gemini should push back on the premise before recommending a stack. If it doesn't, try the explicit `/validate-idea` command — that confirms the skill content itself is reachable.
