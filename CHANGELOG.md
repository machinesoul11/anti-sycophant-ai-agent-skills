# Changelog

All notable changes to anti-sycophant. Since the substance of this pack is *prompt logic*, changes to a skill's wording — especially anything that shifts when it fires or how blunt it is — are considered meaningful and will be recorded here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with version numbers per [Semantic Versioning](https://semver.org/):

- **MAJOR** — a skill's behavior changes in a way that breaks user expectations (it now fires/doesn't-fire on inputs it used to, or its off-switch changed).
- **MINOR** — a new skill, a new slash command, or a new supported tool.
- **PATCH** — wording polish, doc fixes, frontmatter cleanups, or bug fixes that don't change skill behavior.

## [Unreleased]

### Changed
- Made the README release badge track published GitHub Releases rather than bare tags, and surfaced a 30-second post-install verification path backed by the existing three-skill behavior matrix.
- Updated the release checklist to require publishing and publicly verifying a GitHub Release object after pushing a tag.

## [0.1.1] — 2026-06-15

### Changed
- Sharpened response-shape guidance across all three skills: added a "Calibrate length to how loudly you were summoned" paragraph that distinguishes quiet auto-triggers (terse — three or four crisp sentences) from explicit invocations like `/validate-idea` (long form appropriate). Mirrored the principle in `docs/skill-anatomy.md` so future skills inherit it.

### Added
- Real-world specimen in `examples/prove-the-premise.md` showing observed `prove-the-premise` → `one-real-conversation` chaining behavior from actual use, with annotation of what makes the response a good specimen and what would be wrong about producing it for a casual auto-trigger.
- Lightweight CI (`.github/workflows/checks.yml`) that runs the mechanical release-checklist steps on every push and PR: skill frontmatter validation, plugin-manifest JSON parsing, and Markdown link checking. No eval/LLM step — the behavior checks in `docs/release-checklist.md` stay manual by design.
- README header: centered logo (`assets/logo.png`), tagline, and badge row (release, stars, works-with, license), plus a "See it work" section showing the canonical `/validate-idea` output.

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
