# Code Lifecycle AI

A Claude Code template for managing the full software development lifecycle, optimized for token efficiency. It provides a structured pipeline of sub-agents, skills, and commands that take a feature idea from requirements all the way to tested, implemented code.

## Core Concept

This project is built around three principles:
- **Token optimization** — agents read only what they need, memory files are kept compact, and context is passed through structured summaries rather than raw file dumps.
- **Pipeline architecture** — each agent has a defined input/output contract, so work flows cleanly from analyst → architect → developer without overlap.
- **Reuse over repetition** — technology decisions, library IDs, and codebase structure are recorded once and reused across features.

## Feature Development Pipeline

The primary workflow is a sequential 3-agent pipeline triggered by feature slug:

```
feature-analyst <slug>  →  feature-architect <slug>  →  feature-developer <slug>
```

| Agent | Role | Outputs |
|---|---|---|
| `feature-analyst` | Captures requirements via structured MCQ interview | `.claude/memory/features/<slug>.md`, `summary.md` |
| `feature-architect` | Asks technology questions, reuses prior decisions, designs blueprint | `.claude/memory/architecture/<slug>.md` |
| `feature-developer` | Implements with strict TDD/BDD, fetches live docs via context7 | `src/<slug>/**`, updated `codebase-index.md` |

## Available Agents

| Agent | Description |
|---|---|
| `feature-analyst` | First in pipeline — requirements gathering |
| `feature-architect` | Second in pipeline — architecture blueprint |
| `feature-developer` | Third in pipeline — TDD implementation |
| `meta-agent` | Generates new Claude Code sub-agent config files |

## Slash Commands

| Command | Description |
|---|---|
| `/prompt-improver` | Rewrites a raw prompt into an optimized, context-grounded prompt |

## Programming Language Skills

Skills live in `skills/programming-languages/<lang>/SKILL.md` and provide:
- Test runner commands
- BDD framework conventions
- File naming patterns
- Assertion and mocking style
- context7 Library IDs for live documentation fetching

Currently supported: **TypeScript**, **Python**, **Java**

## Implemented Features

- [x] 3-agent feature development pipeline (analyst → architect → developer)
- [x] Token-optimized memory system (`.claude/memory/`)
- [x] context7 integration for live library documentation
- [x] SOLID + TDD/BDD enforcement in developer agent
- [x] Prior decisions register to avoid re-litigating technology choices
- [x] `meta-agent` for generating new sub-agents
- [x] `/prompt-improver` slash command
- [x] Programming language skills (TypeScript, Python, Java)

## Planned Features

- [ ] Git commit review agent
- [ ] Security review agent
- [ ] Tailwind CSS skill for UI design workflows
- [ ] Containerised build and development environment
- [ ] Expanded programming language skills (Go, Rust, C++, React, etc.)
- [ ] Project scanner — analyse an existing codebase and bootstrap `codebase-index.md`
- [ ] Improved project file structure generation based on language and architecture pattern
- [ ] Agentic agents for creating skills, commands, and MCP server configurations

## Memory Layout

```
.claude/memory/
  features/
    summary.md          # index read by feature-architect
    <slug>.md           # full spec written by feature-analyst
  architecture/
    <slug>.md           # blueprint written by feature-architect
  codebase-index.md     # project index maintained by feature-developer
```
