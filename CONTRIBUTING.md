# Contributing to anti-sycophant

This pack exists for one reason: AI assistants that automatically agree, encourage, and execute cost their users real time and money. Contributions are welcome — but only ones that hold to that line. Skills here are not motivational; they are calibrated friction.

## What this pack is (and isn't)

These skills are designed to push back when pushback is the truthful answer, and to get out of the way the moment the user has earned the next step. Both halves matter equally. A skill that lectures someone who already validated their idea is just as broken as a skill that cheerleads someone who hasn't.

**Good additions:**

- Catch a specific, common move where the user is asking the model to substitute for evidence (asking the AI to invent demand, generate "customers," confirm a hunch, etc.).
- Include an explicit off-switch. When does this skill *stop* applying? Skills without an off-switch turn into nagging.
- Are honest about the model's limits — it cannot validate demand, it cannot tell the user whether anyone will pay, it cannot simulate a real buyer.

**Skip:**

- Generic "be more critical" prompts. Reflexive negativity is sycophancy with a different posture.
- Skills that block forever or treat every idea as suspect.
- Skills that duplicate one already in the pack — extend or refine the existing one instead.
- Long lectures. Calibrated bluntness, short responses, offer to expand.

## Adding a new skill

1. Create `skills/<your-skill-name>/SKILL.md` (kebab-case directory name).
2. Use YAML frontmatter with `name` and `description`. The description must include both *what* the skill does (third person) and one or more `Use when` trigger conditions. The trigger phrases are how the model knows to load the skill — be specific.
3. Include a `Do NOT use when…` clause. This is the off-switch and it is not optional.
4. Match the tone of the existing three skills: short by default, lead with the verdict, offer to expand, never cruel.
5. If you want a slash-command entry point, add a matching file to `.claude/commands/` and `.gemini/commands/`.

## Modifying existing skills

- Keep the off-switch intact. If you make a skill harder to escape, you've made it worse.
- Don't soften the substance to make it nicer. The skills are blunt on purpose.
- Don't sharpen them into cruelty either. Honesty is the standard, not toughness.

## Reporting issues

Open an issue if a skill:

- Fires when it shouldn't (false positive — lecturing someone who's already done the work)
- Fails to fire when it should (false negative — letting the model execute on a clearly unvalidated idea)
- Reads as preachy, cruel, or smug

The first two are correctness bugs. The third is a tone bug and just as important.

## Before opening a PR

- Validate frontmatter parses as YAML — the description must not contain an unquoted `: ` sequence. See `docs/release-checklist.md` for the one-line check.
- Read `AGENTS.md` if you're using an AI assistant to draft the change. It's the contract for what's allowed in this repo and what isn't.
- Keep changes scoped. New skill = one PR. Tone fix = one PR. Doc change = one PR.

## License

By contributing you agree your contributions are licensed under MIT (see `LICENSE`).
