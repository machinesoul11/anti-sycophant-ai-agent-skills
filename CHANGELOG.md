# Changelog

All notable changes to anti-sycophant. Since the substance of this pack is *prompt logic*, changes to a skill's wording — especially anything that shifts when it fires or how blunt it is — are considered meaningful and will be recorded here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with version numbers per [Semantic Versioning](https://semver.org/):

- **MAJOR** — a skill's behavior changes in a way that breaks user expectations (it now fires/doesn't-fire on inputs it used to, or its off-switch changed).
- **MINOR** — a new skill, a new slash command, or a new supported tool.
- **PATCH** — wording polish, doc fixes, frontmatter cleanups, or bug fixes that don't change skill behavior.

## [Unreleased]

## [0.1.0] — Initial release

### Added
- Three skills: `prove-the-premise`, `hobby-or-business`, `one-real-conversation`.
- Two Claude Code slash commands: `/validate-idea`, `/reality-check`.
- Two Gemini CLI slash commands: `/validate-idea`, `/reality-check`.
- Claude Code plugin manifests (`.claude-plugin/plugin.json`, `marketplace.json`).
- Per-tool setup guides for Claude Code, Claude.ai, Cursor, Gemini CLI, Codex/ChatGPT, and other agents.
- Repo documentation: `README.md`, `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `docs/skill-anatomy.md`, `docs/getting-started.md`, `docs/release-checklist.md`.
- `examples/` directory with a validation matrix to help users confirm the skills are firing correctly in their tool of choice.
- GitHub issue templates for false-positive bugs, false-negative bugs, tone bugs, and new skill proposals.
