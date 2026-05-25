# Getting started

anti-sycophant is a small pack of skills that get an AI assistant to stop agreeing with bad product ideas by default. The skills work with any LLM or agent that accepts Markdown instructions in a system prompt, rules file, or conversation context.

## What's in the pack

Three skills, each independent:

| Skill | What it does | Trigger phrases |
|---|---|---|
| [prove-the-premise](../skills/prove-the-premise/SKILL.md) | Pressure-tests the premise behind an idea before any code or planning. | "I want to build…", "help me make an app that…", "what stack should I use for my…" |
| [hobby-or-business](../skills/hobby-or-business/SKILL.md) | Separates a project the user enjoys from a business with an actual buyer. | "how do I make this profitable", "how can I monetize this", "should I add subscriptions" |
| [one-real-conversation](../skills/one-real-conversation/SKILL.md) | Rejects validation theater (upvotes, polls, AI-simulated customers) and pushes toward one honest conversation with a qualified human. | "how do I validate this", "should I post this on Reddit", "let me put up a landing page" |

Each skill has an **off-switch**. If the user has already done the work the skill exists to prompt, the skill gets out of the way.

## Pick your tool

- **Claude Code** → [claude-code-setup.md](claude-code-setup.md)
- **Claude.ai (web/desktop)** → [claude-ai-setup.md](claude-ai-setup.md)
- **Gemini CLI** → [gemini-cli-setup.md](gemini-cli-setup.md)
- **Cursor** → [cursor-setup.md](cursor-setup.md)
- **Codex / ChatGPT** → [codex-setup.md](codex-setup.md)
- **Other agents (Windsurf, OpenCode, Copilot, anything that takes Markdown)** → [other-agents.md](other-agents.md)

## Universal approach (works with any LLM)

If your tool isn't listed above, the skills are just Markdown. Two universal ways to use them:

### 1. Drop the file into the system prompt

Open the relevant `SKILL.md`, paste its contents into your system prompt or rules file, and the assistant will follow it. Frontmatter is fine to leave in — most assistants ignore it.

### 2. Reference them in a conversation

Paste the skill body into the chat and tell the assistant: *"Follow this guidance for the rest of this conversation."* Works in any chat interface.

## How to actually use the skills

These are not skills you load and then forget. They're triggered by *what the user says*, not by what the assistant decides to do. Three concrete patterns:

**Pattern 1: As an always-on rules file**
Load all three skills into your assistant's persistent rules. They'll only fire on matching triggers (asking for a stack pick on an unvalidated idea, asking how to monetize something, etc.) and stay silent otherwise. This is the recommended setup.

**Pattern 2: As slash-command entry points**
The pack includes `/validate-idea` and `/reality-check` for Claude Code and Gemini CLI. Use them when you want to explicitly invoke the framework on a specific idea instead of waiting for trigger phrases.

**Pattern 3: One-shot in conversation**
When you catch yourself asking an AI to invent demand for an idea you've already decided to build, paste `prove-the-premise/SKILL.md` and re-ask the question. The skill will redirect.

## What the skills will and won't do

**They will:**

- Refuse to help execute (code, design, naming) on a clearly unvalidated idea.
- Name the missing buyer when one hasn't been identified.
- Reject "validate by upvotes" and point at one honest conversation instead.
- Get out of the way when the user has already done the work, or when the project is explicitly a learning/portfolio build.

**They won't:**

- Validate your idea for you. They can't. Nothing can, except a real conversation with a real buyer.
- Pretend every idea is doomed. They block when blocking is honest and help when helping is.
- Replace the part where you do the uncomfortable thing.
