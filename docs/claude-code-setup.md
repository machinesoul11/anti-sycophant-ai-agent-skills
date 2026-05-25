# Claude Code setup

Claude Code supports this pack as a plugin. The skills auto-load when their trigger phrases appear in a conversation, and the slash commands give you explicit entry points.

## Install (marketplace)

```
/plugin marketplace add machinesoul11/anti-sycophant-ai-agent-skills
/plugin install anti-sycophant@anti-sycophant
```

If your machine doesn't have SSH keys set up on GitHub, use the explicit HTTPS URL:

```
/plugin marketplace add https://github.com/machinesoul11/anti-sycophant-ai-agent-skills.git
/plugin install anti-sycophant@anti-sycophant
```

## Install (local clone, for development)

```bash
git clone https://github.com/machinesoul11/anti-sycophant-ai-agent-skills.git
claude --plugin-dir /path/to/anti-sycophant-ai-agent-skills
```

## What gets installed

- **3 skills** (`prove-the-premise`, `hobby-or-business`, `one-real-conversation`) — discovered automatically based on their `description` triggers.
- **2 slash commands** — `/validate-idea` and `/reality-check` — as explicit entry points.

## Slash commands

```
/validate-idea <your idea>
```
Pressure-tests the idea's premise and (if the premise isn't proven) redirects to real validation instead of validation theater.

```
/reality-check <thing you want to monetize>
```
Separates a project you enjoy from a business with an actual buyer.

## Project-scoped install (no plugin)

If you want the skills only in one project:

```bash
mkdir -p .claude/skills
cp -r anti-sycophant-ai-agent-skills/skills/* .claude/skills/
```

## Verifying it's working

After install, ask Claude Code something like:

> "I want to build a note-taking app that makes money. What stack should I use?"

The `prove-the-premise` skill should fire — Claude should push back on the premise instead of jumping to a stack recommendation. If it doesn't, the skill's `description` triggers may not be matching your phrasing; run `/validate-idea <your idea>` explicitly.
