# Security

This is a documentation-only pack — three Markdown files and a few config manifests. There's no runtime, no executables, no network calls, no user data, and no dependency tree. The realistic security surface is small.

That said, here's how to report anything that does come up.

## What counts as a security issue here

- A skill that, as written, could be used to manipulate an AI assistant into leaking system prompts, hidden instructions, or other context.
- A plugin manifest (`.claude-plugin/*.json`) that exposes more permissions than it needs.
- A slash command that includes a prompt injection vulnerability — e.g., user-supplied `{{args}}` interpolated in a way that lets an attacker hijack the rest of the prompt.
- Anything else that turns the pack from passive Markdown into an attack surface.

**Not** a security issue:

- A skill firing when it shouldn't (false positive) — that's a bug, file it as an issue.
- A skill failing to fire (false negative) — same, file it as an issue.
- Tone complaints — same.

## How to report

Open a **private** security advisory through GitHub's "Report a vulnerability" flow on the repository's Security tab. That keeps the issue out of public view while it's being investigated.

If GitHub security advisories aren't available for some reason, email the maintainer at the address listed on the GitHub profile of `@machinesoul11`. Use a subject line starting with `[anti-sycophant security]`.

Please do **not** open public issues for security problems.

## What to expect

- Acknowledgment within a week.
- A fix, a "this is intentional and here's why," or a "can't reproduce, here's what I tried" within two weeks for clear-cut cases.
- Credit in the changelog if you'd like it, or anonymity if you prefer.

This project doesn't have a bug bounty. It does have genuine thanks.
