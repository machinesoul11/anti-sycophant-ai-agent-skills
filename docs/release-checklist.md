# Release checklist

A short checklist for cutting a release. The mechanical checks (frontmatter, manifest parsing, links) now run automatically on every push and PR via [`.github/workflows/checks.yml`](../.github/workflows/checks.yml) — deliberately lightweight, with no LLM/eval step, because prompt *behavior* is the product and that still needs a human eye. The steps below marked **(CI)** are the automated ones, kept here so you can run them locally before pushing; the rest are judgment calls CI can't make for you.

## Before tagging a release

### 1. Validate YAML frontmatter on every skill — (CI)

```bash
python3 -c "
import yaml, glob, sys
ok = True
for f in sorted(glob.glob('skills/*/SKILL.md')):
    body = open(f).read()
    parts = body.split('---', 2)
    if len(parts) < 3:
        print(f'{f}: NO FRONTMATTER'); ok=False; continue
    try:
        meta = yaml.safe_load(parts[1])
        if not isinstance(meta, dict) or 'name' not in meta or 'description' not in meta:
            print(f'{f}: missing name or description'); ok=False; continue
        if meta['name'] != f.split('/')[1]:
            print(f'{f}: name field {meta[\"name\"]!r} does not match directory'); ok=False; continue
        print(f'{f}: OK')
    except Exception as e:
        print(f'{f}: YAML ERROR -> {e}'); ok=False
sys.exit(0 if ok else 1)
"
```

The most common failure: a colon-space (`: `) inside an unquoted description. Fix by using a folded block scalar:

```yaml
description: >-
  Multi-line description here that can safely contain colons,
  quotes, and other punctuation without confusing the YAML parser.
```

### 2. Smoke-test the README install snippets

Don't just read them — actually run them in a scratch directory. The Cursor `cp` snippet in particular has a history of collapsing three skills into one because they're all named `SKILL.md`; the explicit-rename form in the README guards against this, but verify it still copies all three.

### 3. Verify Markdown links resolve — (CI)

```bash
# requires `markdown-link-check` from npm; install once with: npm i -g markdown-link-check
find . -name "*.md" -not -path "./node_modules/*" -print0 | xargs -0 -n1 markdown-link-check -q
```

Or just open the rendered Markdown on GitHub and click through. For a repo this size, that's not unreasonable.

### 4. Confirm `.claude-plugin/` JSON parses — (CI)

```bash
python3 -c "import json; [json.load(open(f)) for f in ['.claude-plugin/plugin.json', '.claude-plugin/marketplace.json']]; print('OK')"
```

### 5. Update `CHANGELOG.md`

Move entries from `[Unreleased]` into a new dated version section. Bump the version number per the rules in the changelog header.

### 6. Tag the release

```bash
git tag -a v0.X.0 -m "Release v0.X.0 — <one-line summary>"
git push origin v0.X.0
```

### 7. Smoke-test the install path post-tag

After the tag is up, try the actual marketplace install in a clean Claude Code session:

```
/plugin marketplace add machinesoul11/anti-sycophant-ai-agent-skills
/plugin install anti-sycophant@anti-sycophant
```

Then try `/validate-idea "a note-taking app that makes money"` — the canonical worked example from `prove-the-premise`. If it doesn't push back on the premise, the skill content didn't make it through; investigate before announcing the release.
