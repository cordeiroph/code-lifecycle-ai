# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A Claude Code template for the full software development lifecycle, optimized for token efficiency. It ships a 3-agent pipeline, reusable programming language skills, and slash commands that take a feature from raw idea to tested, implemented code.

The env flag `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` is set in `.claude/settings.json` — agent teams are enabled.

## Demo / Testing the Pipeline

When running test prompts that exercise the pipeline or any of the agents, all generated output files (source code, specs, blueprints, etc.) **must** be placed inside the `demo/` folder. The `demo/` folder is gitignored and exists solely for local experimentation.

## Agent Pipeline

Features are built by running three agents in sequence, each taking the feature slug as argument:

```
feature-analyst <slug>  →  feature-architect <slug>  →  feature-developer <slug>
```

Each agent has a strict **memory file contract** — it reads and writes only its designated files:

| Agent | Reads | Writes |
|---|---|---|
| `feature-analyst` | `features/summary.md` (duplicate check only) | `features/<slug>.md`, `features/summary.md` |
| `feature-architect` | `features/summary.md` (summary entry only), `architecture/*.md` (Technology Decisions section only), `skills/<lang>/SKILL.md`, `skills/programming-languages/python-patterns/SKILL.md` (Python features only) | `architecture/<slug>.md` |
| `feature-developer` | `features/<slug>.md`, `architecture/<slug>.md`, `codebase-index.md`, `skills/<lang>/SKILL.md`, `skills/programming-languages/python-test/SKILL.md` (Python features only) | `src/<slug>/**`, `codebase-index.md` |

Agents must **never** read outside their contract — this is the primary token optimization mechanism.

## Memory Layout

All persistent state lives under `.claude/memory/`:

```
.claude/memory/
  features/
    summary.md            # compressed index — read by feature-architect only
    <slug>.md             # full spec — written by feature-analyst, read by feature-developer
  architecture/
    <slug>.md             # blueprint — written by feature-architect, read by feature-developer
  codebase-index.md       # project index — bootstrapped and updated by feature-developer
```

`summary.md` is the key token-optimization file: `feature-architect` reads only the `## <slug>` entry it needs, never the full spec files.

## Skills

Skills live in `skills/programming-languages/<lang>/SKILL.md` and are consumed by `feature-architect` (for context7 Library IDs) and `feature-developer` (for test runner, BDD framework, file naming, assertions, mocking).

When adding a new language skill, follow the structure of an existing one — the required sections are: Test Runner, BDD Framework, File Naming Conventions, Assertion Style, Mocking, context7 Library IDs.

### Available Language Skills

| Skill | Path | Used By |
|---|---|---|
| `python-test` | `skills/programming-languages/python-test/SKILL.md` | `feature-developer` — test runner, BDD framework, file naming, assertions, mocking |
| `python-patterns` | `skills/programming-languages/python-patterns/SKILL.md` | `feature-architect`, `feature-developer`, `python-reviewer` agent (Pythonic idioms, PEP 8, type hints reference) |
| `java` | `skills/programming-languages/java/SKILL.md` | `feature-architect`, `feature-developer` |
| `typescript` | `skills/programming-languages/typescript/SKILL.md` | `feature-architect`, `feature-developer` |

## Reviewer Agents

Two standalone reviewer agents live in `.claude/agents/reviewer/`. They are **not** part of the 3-agent pipeline — they run on-demand after code is written.

| Agent | File | When to Use |
|---|---|---|
| `python-reviewer` | `.claude/agents/reviewer/python-reviewer.md` | After any Python code change — checks PEP 8, type hints, Pythonic idioms, security, and performance. **MUST be used on Python projects.** References the `python-patterns` skill for detailed examples. |
| `security-reviewer` | `.claude/agents/reviewer/security-reviewer.md` | Proactively after writing code that handles user input, authentication, API endpoints, or sensitive data. Flags OWASP Top 10, hardcoded secrets, SSRF, injection, and unsafe crypto. |

Reviewer agents output findings only — they do not modify files unless explicitly asked.

## Slash Commands

Commands live in `commands/`. The `/prompt-improver` command rewrites a raw prompt into an optimized one — it does **not** execute the task, only outputs the improved prompt.

## Adding New Agents

Use the `meta-agent` sub-agent. It fetches the latest Claude Code sub-agent docs and writes the new agent file to `.claude/agents/<name>.md`. Agent files follow the frontmatter format:

```md
---
name: <kebab-case-name>
description: <when-to-use — this drives automatic delegation>
tools: <minimal set required>
model: haiku | sonnet | opus
color: red | blue | green | yellow | purple | orange | pink | cyan
---
```

## Canonical Slug Rule

All three pipeline agents share this rule for deriving feature slugs: lowercase the primary noun phrase → replace spaces/punctuation with hyphens → truncate to 40 chars → no trailing hyphen. Examples: `user-authentication`, `payment-processing-stripe`.
