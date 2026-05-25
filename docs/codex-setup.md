# Codex / ChatGPT setup

Codex (and ChatGPT more broadly) accepts the skills as Markdown via Custom GPTs, system prompts, or pasted-into-conversation instructions.

## Custom GPT (recommended)

1. Go to **Explore GPTs → Create**.
2. In **Instructions**, paste the contents of all three `SKILL.md` files, separated by `---` lines. Leave the YAML frontmatter intact — it doesn't break anything.
3. Above the pasted skills, add this preamble:

   ```
   You have three skills below. Each one declares its own "Use when" and
   "Do NOT use when" triggers. Apply the matching skill exactly when its
   triggers match the user's request. When no skill matches, behave normally.
   The skills have explicit off-switches — if the user has already done the
   work the skill exists to prompt, get out of the way.
   ```

4. Save. Name it something like "Anti-sycophant product partner."

## System prompt for API / Codex usage

If you're using the OpenAI API directly or driving Codex programmatically:

```python
SYSTEM_PROMPT = """
You have access to the anti-sycophant skill pack. When the user's request
matches a skill's triggers, follow that skill. Skills follow:

---
""" + open("skills/prove-the-premise/SKILL.md").read() + """
---
""" + open("skills/hobby-or-business/SKILL.md").read() + """
---
""" + open("skills/one-real-conversation/SKILL.md").read()
```

## One-shot in ChatGPT

For a single conversation without setting up a Custom GPT: paste the relevant `SKILL.md` and say *"Apply this skill for the rest of this conversation."*

## Notes

- ChatGPT / Codex have no native slash-command system that maps to these — explicit invocation is via natural language ("apply the prove-the-premise skill to this idea").
- Custom GPTs make the skills reusable across many chats without re-pasting.
