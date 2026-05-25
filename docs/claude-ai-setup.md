# Claude.ai setup

Claude.ai (web and desktop) doesn't have a plugin system the way Claude Code does, but the skills are plain Markdown and load into a Project just as well.

## Recommended: Add to a Project

1. In Claude.ai, create a new Project or open an existing one where you do product/idea work.
2. Under **Project Knowledge**, click "Add content" → upload the three `SKILL.md` files from `skills/`.
3. In the Project's system prompt (the "Custom Instructions" or "Project Instructions" box), paste:

   ```
   This project uses the anti-sycophant skill pack. When the user's request
   matches a skill's "Use when" triggers, follow the matching skill exactly.
   The three skills cover:

   - prove-the-premise: validating an idea's premise before any build
   - hobby-or-business: separating project enthusiasm from business reality
   - one-real-conversation: rejecting validation theater, pushing toward
     one honest conversation with a qualified human

   Each skill has an explicit off-switch — when the user has already done
   the work the skill exists to prompt, get out of the way.
   ```

Now any new conversation in the Project will have access to the skills.

## Quick one-shot

For a single conversation without setting up a Project: paste the relevant `SKILL.md` contents into the first message with: *"Follow this skill for the rest of this conversation."*

## Why a Project (not the global system prompt)

Claude.ai's global custom instructions apply to *every* conversation. These skills are calibrated to fire only on specific triggers ("how do I build", "how do I monetize"), but in a Project you avoid even the small chance of cross-bleed into unrelated chats.

## Limitations vs. Claude Code

- No slash commands (`/validate-idea`, `/reality-check`) — those are Claude Code only. Use trigger phrases or paste a skill explicitly.
- No automatic skill discovery across chats unless the skills are in your Project Knowledge.
