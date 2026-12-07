# my-skills

Personal agent skills in the open `SKILL.md` format. Works with any coding agent that supports skills (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, ...).

## Skills

| Skill | Description |
|---|---|
| [monthly-work-evidence](skills/monthly-work-evidence/SKILL.md) | Turns a month of git history into a private work evidence log: outcomes, metrics (measured / estimated / unknown), decisions, lessons and CV bullets — sanitized of confidential info. |

## Install

### Option 1. Ask your agent

> Install the `monthly-work-evidence` skill from https://github.com/probaku1234/my-skills

### Option 2. npx (no clone needed)

```bash
npx skills add probaku1234/my-skills
```

Uses the [skills](https://github.com/vercel-labs/skills) CLI, which reads this repo directly and lets you pick target agents. Nothing needs to be published to npm.

### Option 3. Manual copy

Copy `skills/<skill-name>/` into your agent's skills folder:

| Agent | Personal (all projects) | Project only |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.codex/skills/` | `.codex/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |
| Other | see your agent's docs | |

### Install instructions (for AI agents)

1. Clone or download this repository.
2. Detect which agent you are and copy `skills/<skill-name>/` **as is** (do not modify files) into that agent's personal skills folder from the table above. If unsure, ask the user.
3. Confirm `<skills-folder>/<skill-name>/SKILL.md` exists, then tell the user where it was installed and how to invoke it in this agent.

## Usage

Ask your agent, for example:

- "Write my monthly work evidence log" — last month, current repo, current git identity
- "Write my work evidence log for 2026-11"
- "Write my work evidence log for 2026-11 for repos ~/work/a and ~/work/b"

In agents with slash commands (e.g. Claude Code): `/monthly-work-evidence 2026-11`

Output is saved to `~/work-evidence/YYYY-MM.md`.
