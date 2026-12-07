# my-skills

Personal agent skills for Claude Code (and other agents that support `SKILL.md`).

## Skills

| Skill | Description |
|---|---|
| [monthly-work-evidence](skills/monthly-work-evidence/SKILL.md) | Turns a month of git history into a private work evidence log: outcomes, metrics (measured / estimated / unknown), decisions, lessons and CV bullets — sanitized of confidential info. |

## Install

### Ask your AI agent

> Install the `monthly-work-evidence` skill from https://github.com/probaku1234/my-skills

### Install instructions (for AI agents)

1. Clone or download this repository.
2. Copy the skill folder **as is** (do not modify files):
   - Personal (all projects): `skills/<skill-name>/` → `~/.claude/skills/<skill-name>/`
   - Project only: `skills/<skill-name>/` → `<project>/.claude/skills/<skill-name>/`
3. Confirm `~/.claude/skills/<skill-name>/SKILL.md` exists, then tell the user the skill is installed and how to invoke it (`/<skill-name>`).

### Manual

```bash
git clone https://github.com/probaku1234/my-skills.git
mkdir -p ~/.claude/skills
cp -r my-skills/skills/monthly-work-evidence ~/.claude/skills/
```

### npx skills (multi-agent)

```bash
npx skills add probaku1234/my-skills
```

## Usage

```
/monthly-work-evidence                 # last month, current repo, current git identity
/monthly-work-evidence 2026-11
/monthly-work-evidence 2026-11 repos=~/work/a,~/work/b
```

Output is saved to `~/work-evidence/YYYY-MM.md`.
