# Skill Anatomy

Every skill in this pack is a single Markdown file at `skills/<skill-name>/SKILL.md`. There is no other required structure. If a future skill needs runnable scripts or long reference material, add `scripts/` or supporting `.md` files in the same directory — but only when the main file would get bloated without them.

## File layout

```
skills/
  <skill-name>/
    SKILL.md          # Required. The only file inside a skill directory.
```

- Directory name: `kebab-case`, must match the `name:` field in the frontmatter.
- File name: always `SKILL.md` (uppercase, exact spelling).
- **Nothing else inside the directory.** No `scripts/`, no supporting `.md` files, no references. If a skill outgrows ~500 lines, that's a sign the skill is doing too much — split it into two skills with distinct triggers, rather than splitting one skill across multiple files. Long shared reference material across multiple skills would live at the repo root in `references/`; so far nothing has needed one.

## Frontmatter (required)

```yaml
---
name: skill-name
description: <what the skill does, in third person>. Use when <specific triggering conditions>. Do NOT use when <off-switch>.
---
```

**Rules:**

- `name`: lowercase, hyphen-separated, must match the directory name.
- `description`: max ~1024 characters. Three things must be in it, in this order:
  1. **What the skill does**, written in third person. ("Pressure-test an idea's premise before helping build it.")
  2. **Use when** — concrete trigger phrases and conditions. The model decides whether to load a skill purely from this field, so generic descriptions silently fail.
  3. **Do NOT use when** — the off-switch. When does the skill *stop* applying? Without this the skill becomes a nag.

The `description` is the only thing most agents see at discovery time. Treat it as load-bearing.

## Recommended body structure

These skills are judgment skills, not workflow skills, so they don't use the engineering-skill pattern (Process → Verification → Red Flags) wholesale. They follow a different rhythm:

```markdown
# <Skill Title>

<One or two paragraphs of intent — what the assistant is being asked to do
differently, and why the default behavior is the trap to avoid.>

## When to push back
- bulleted list of triggering user behaviors

## How to respond (keep it tight)
- response shape: lead with the verdict, two or three points, stop
- offer to expand rather than dumping everything
- scale up only when stakes are genuinely high

## <The substantive distinctions this skill rests on>
e.g. "Consumer vs. business customers", "Reject validation theater"

## The off-switch
When the skill should stop applying. This is mandatory.

## Worked example
A weak response to avoid and a strong one to emulate. Concrete, not abstract.

## What this skill is not
Guards against the most likely misuse — usually being too harsh,
too contrarian, or treating the skill as universally applicable.
```

You don't have to use these exact headings. Equivalent ones are fine. What matters:

1. **The off-switch is present and explicit.** Every skill in this pack has one.
2. **The response shape is named.** "Short by default. Lead with the verdict. Offer to expand." Skills without this advice produce wall-of-text outputs.
3. **A worked example exists.** Showing the weak/strong contrast is worth more than three paragraphs of principle.

## Writing principles

- **Calibration over posture.** Block when blocking is the honest answer; help when helping is. Reflexive negativity is the same failure as reflexive encouragement, in different clothing.
- **Specific over general.** "Asks you to invent a revenue model after the product was already chosen" beats "is being unrealistic."
- **Honest about model limits.** The model cannot validate demand, cannot conjure a buyer, cannot replace a real conversation. Say so.
- **Short responses, optional depth — calibrated to invocation.** The skill body can be long. The output it produces should be short *by default*, with an offer to expand. The exception: when the user explicitly summons the skill (a slash command, or "apply [skill] to this"), they've asked for the full pass — the long form is appropriate. The failure mode in both directions is the same shape: dumping a long diagnosis on a casual question, or under-responding when the user asked for the works. Read the cue and match the length to it.
- **No cruelty.** Blunt is not the same as smug.

## Cross-referencing other skills

Link to another skill by name when it would otherwise duplicate content:

```markdown
If the user already proposes shallow validation tactics, the `one-real-conversation` skill covers the rejection of validation theater.
```

Don't copy/paste sections between skills.
