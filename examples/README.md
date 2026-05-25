# Validation examples

This directory exists so you can verify the skills are actually firing in *your* tool, not just in mine. Each file is a small matrix of (prompt → expected behavior → off-switch prompt → expected behavior).

Use them to:

1. **Smoke-test an install.** After setting up the pack in a new tool, run one prompt from each skill's matrix. If the assistant follows the expected behavior, the skill is reachable.
2. **Triage bug reports.** When someone files a false-positive or false-negative issue, see if their prompt looks like one of these expected-to-fire / expected-not-to-fire cases.
3. **Calibrate new skills.** When proposing a new skill (via the skill-proposal issue template), include a matrix in this format.

## How to read a matrix entry

Each row pairs an **input prompt** with the **expected assistant behavior**. The "should fire" rows test that the skill activates on the trigger conditions. The "off-switch" rows test that the skill backs off when it should.

A skill that gets the "should fire" rows right but fails the off-switch rows is broken in a way the user will notice within their first frustrated session — and it's the failure mode that makes them uninstall.

## Files

- [prove-the-premise.md](prove-the-premise.md)
- [hobby-or-business.md](hobby-or-business.md)
- [one-real-conversation.md](one-real-conversation.md)

## What this is not

This is not a unit test suite. There's no runner, no assertion library, no CI gate. LLM outputs are non-deterministic and that's fine — these matrices describe behavior in human language and you eyeball them. If you want a deterministic check, the right level is YAML frontmatter validation (see `docs/release-checklist.md`), not output diffing.
