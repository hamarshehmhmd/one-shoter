# One Shoter

Governed delivery skill for AI coding agents. Use it when software work must be legally safe, decomposed into small steps, spec-first, and verified before completion.

[![skills.sh](https://skills.sh/b/hamarshehmhmd/one-shoter)](https://skills.sh/hamarshehmhmd/one-shoter)

**Author:** Mohammad Hamarsheh

## What it does

One Shoter guides agents through:

- Missing-information review before planning or coding
- PRD/spec-first decomposition
- Copyleft and license-risk gates
- Dependency and compliance review
- Verification and residual-risk reporting

## Install

### One command (recommended)

Uses the [Vercel Skills CLI](https://github.com/vercel-labs/skills) — the same `npx skills` flow many repos use:

```bash
# Project install (shared with the repo)
npx skills add hamarshehmhmd/one-shoter --agent cursor -y

# Global install (available in all projects)
npx skills add hamarshehmhmd/one-shoter --agent cursor -g -y
```

Preview without installing:

```bash
npx skills add hamarshehmhmd/one-shoter --list
```

### Manual install (Cursor)

Copy this repository into a skill directory:

```bash
# Global
git clone https://github.com/hamarshehmhmd/one-shoter.git ~/.cursor/skills/one-shoter

# Or project-scoped
git clone https://github.com/hamarshehmhmd/one-shoter.git .cursor/skills/one-shoter
```

Cursor also loads from `.agents/skills/` and `~/.agents/skills/`.

## Usage

In Cursor Agent chat:

- Type `/one-shoter`, or
- Mention `@one-shoter` to attach the skill as context

Example prompts:

```text
Use one-shoter to plan this feature before coding.
```

```text
We need a new npm dependency — run the license review workflow first.
```

## When to use

Use One Shoter when the task involves:

- Legal, licensing, compliance, or confidentiality concerns
- Incomplete or ambiguous requirements
- Feature work that should be decomposed into reviewable slices
- Production-grade delivery with explicit verification

Skip it for trivial edits with no process or legal risk.

## Repository layout

```text
one-shoter/
├── SKILL.md                 # Main skill instructions
├── references/              # Deep-dive workflows (loaded on demand)
├── templates/               # PRD, license review, risk checklists
└── CLAUDE.md                # Optional engineering policy companion
```

## License

MIT — see [LICENSE](LICENSE).
