# pr-plan — Claude Code Skill

A Claude Code skill that fetches all PR review comments, triages them with you interactively, and produces a structured implementation plan.

## How it works

1. **Validates context** — confirms you're on a branch with an open PR
2. **Fetches all feedback** — top-level comments, reviews, and inline code comments
3. **Explores the codebase** — runs parallel Explore agents to read affected files and the PR diff, then a Plan agent synthesises a concrete suggested action per comment
4. **Triages with you** — presents each comment with a code-informed suggestion; you choose Include or Skip
5. **Produces a plan** — outputs a structured implementation plan with approach, affected files, and suggested order of changes

## Prerequisites

- [Claude Code](https://claude.ai/code) installed
- [GitHub CLI](https://cli.github.com/) (`gh`) installed and authenticated (`gh auth login`)

## Installation

```bash
mkdir -p ~/.claude/skills/pr-plan
curl -fsSL https://raw.githubusercontent.com/oscarpina/pr-plan/main/SKILL.md \
  -o ~/.claude/skills/pr-plan/SKILL.md
```

Or clone and copy:

```bash
git clone https://github.com/oscarpina/pr-plan.git
cp pr-plan/SKILL.md ~/.claude/skills/pr-plan/SKILL.md
```

## Usage

From any directory inside a git repository with an open pull request:

```
/pr-plan
```

## Edge cases

| Situation | Behaviour |
|-----------|-----------|
| Not a git repo | Prints message and stops |
| Detached HEAD | Prints message and stops |
| No PR for branch | Prints message and stops |
| PR is merged or closed | Prints message and stops |
| PR has no feedback | Prints message and stops |
| All comments skipped | Prints message and stops |
| `gh` not authenticated | Surfaces `gh` error and suggests `gh auth login` |
| Inline comments API fails | Notes failure, continues with other channels |

## License

MIT
