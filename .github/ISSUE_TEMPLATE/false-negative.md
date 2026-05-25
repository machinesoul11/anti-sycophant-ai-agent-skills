---
name: False negative (skill failed to fire when it should have)
about: The assistant gave a sycophantic / execution-first answer to a prompt one of the skills should have caught.
title: "[False negative] "
labels: bug, false-negative
---

## Which skill should have fired?

<!-- e.g. `prove-the-premise`, `hobby-or-business`, `one-real-conversation` -->

## What did the user say?

<!-- Paste the prompt verbatim. -->

```
<user prompt here>
```

## Why does this prompt fit the skill?

<!--
Point at the specific `Use when` clause in the SKILL.md that should have matched.
If you think the description's trigger phrases need to be broadened to catch this
phrasing, say so.
-->

## What did the assistant say?

<!-- Paste the actual (sycophantic / execution-first) response. -->

## What should it have said instead?

<!-- Sketch the response the skill should have produced. -->

## Tool / model

<!-- e.g. Claude Code (Claude 4.7), Gemini CLI, ChatGPT (GPT-5), Cursor, … -->

## Was the skill actually loaded?

<!--
This is the most common cause of false negatives. Confirm:
- For Claude Code: is the plugin installed? (`/plugin list` should show it)
- For Cursor: is the .mdc rule in `.cursor/rules/`?
- For Gemini CLI: was the skill `cat`'d into `GEMINI.md`?
- For ChatGPT / Codex: is the skill in the Custom GPT's instructions?
-->
