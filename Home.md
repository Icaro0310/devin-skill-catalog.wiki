# devin-skill-catalog

Lifecycle and quality gates for `.devin` skills/rules: scan, lint, diff, activate, retire — skills get versioned like code.

## Why it exists

Skills accumulate: half-finished, stale, contradicting each other. Catalog gives them a lifecycle with lint gates so the agent's instruction set stays clean.

## Install

```bash
pipx install devin-skill-catalog
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-skill-catalog scan` | inventory skills/rules |
| `devin-skill-catalog lint` | quality gates |
| `devin-skill-catalog activate / retire` | lifecycle transitions |

## What it touches

**Reads:** `.devin/skills`, `.devin/rules`.
**Writes:** catalog state; activate/retire move files.

## Limitations

- Opinionated lifecycle — see the repo for the state machine before adopting.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
