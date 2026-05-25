---
name: False positive (skill fired when it shouldn't)
about: A skill lectured a user who had already done the work, or fired on an unrelated prompt.
title: "[False positive] "
labels: bug, false-positive
---

## Which skill fired?

<!-- e.g. `prove-the-premise`, `hobby-or-business`, `one-real-conversation` -->

## What did the user say?

<!-- Paste the prompt that triggered the skill verbatim. -->

```
<user prompt here>
```

## Why was firing wrong?

<!--
The skill's off-switch should have prevented this. Tell us which of these
applies — and quote the section of the SKILL.md you think should have caught it.

- User had already done the work the skill exists to prompt (talked to customers,
  has paying users, has clear demand evidence, etc.)
- It's a learning project / portfolio piece / weekend hack and the skill should
  have backed off.
- The trigger phrase matched but the actual content of the request was unrelated.
- Something else — explain.
-->

## What did the assistant actually say?

<!-- Paste the response or a representative excerpt. -->

## What should it have said instead?

<!-- One or two sentences is fine. -->

## Tool / model

<!-- e.g. Claude Code (Claude 4.7), Gemini CLI, ChatGPT (GPT-5), Cursor (Claude 4.5), … -->
