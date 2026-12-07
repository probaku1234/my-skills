---
name: monthly-work-evidence
description: Write a monthly work evidence log from git history: outcomes, metrics, decisions and lessons, sanitized for a private career record. Use for monthly work notes or brag docs.
---

# Monthly Work Evidence Log

Goal: turn a month of effort into a record of **what changed because I was involved**, kept privately and updated monthly, so it can later feed a CV, a promotion case, or a salary negotiation.

## Arguments (all optional)

- `month`: `YYYY-MM`. Default: the previous calendar month relative to today.
- `repos`: comma-separated repo paths. Default: see step 1.
- `email`: author email. Default: see step 1.

## 1. Resolve defaults

Repos:
1. If the cwd is in a git repo, use `git rev-parse --show-toplevel`.
2. Otherwise, scan the cwd's immediate subdirectories for git repos and use all of them.
3. If none are found, ask the user for repo paths.

Author identity (per repo):
- `git config user.email` (repo-local first, then global) and `git config user.name`.
- Match commits by email OR name: `--author='<email>\|<name>'`.
- Run `git shortlog -sne --all --since=<start> --until=<end>` and if other identities look like the same person (similar name, personal email), ask whether to include them.

State the resolved month, repos and identities in one line at the top before proceeding.

## 2. Gather

For each repo:
- `git log --all --no-merges --author=<pattern> --since=<YYYY-MM-01> --until=<first day of next month> --stat --format='%H %ad %s%n%b' --date=short`
- Read diffs (`git show`) for commits whose purpose or effect is unclear from the message.
- Look for evidence in commits, PR descriptions, tests, benchmarks, configs and changelogs: numbers, before/after comparisons, closed issues.
- If `gh` is available: `gh pr list --author @me --state merged --search "merged:<start>..<end>" --json number,title,body,url`, and also PRs reviewed by me (`--search "reviewed-by:@me"`).

## 3. Group into initiatives

Group related commits/PRs into initiatives. Do not list one line per commit. Include every initiative, even small ones, ordered by impact.

For each initiative record:
- **Context**: the problem or situation, one or two sentences.
- **My contribution**: what I personally did (design / implementation / review / lead / debugging). Separate this from the team's overall result; never claim the whole team's achievement.
- **Key decisions**: what I chose and why, if visible.
- **Outcome**: what changed. Check against: revenue, cost, processing time / latency, adoption, quality, reliability, customer impact, risk reduction, team capability, delivery speed / schedule.
- **Evidence**: tag every metric:
  - `[measured]` with its source (commit hash, PR, benchmark file)
  - `[estimated]` with the basis of the estimate
  - `[unknown]` with where it could be measured (dashboard, logs, ticket system)
  Never invent numbers or precision. If there is no metric, describe the operational effect qualitatively.
- **Skills**: short tags (e.g. `python`, `vllm`, `perf-tuning`, `system-design`).
- **Lesson** (if any).
- **CV bullet**: one line, action verb + outcome, using only measured or clearly marked numbers.

## 4. Sanitize

The log is a private record and must contain no confidential company information:
- No customer or partner names, internal codenames, internal URLs, secrets, or real financial figures.
- Generalize: "a large enterprise customer", "internal inference service", relative changes ("-40% p95 latency") instead of absolute business numbers.

## 5. Output

Write in this fixed format so months can be combined later:

```
# Work Evidence — YYYY-MM
Repos: ... | Identity: ...

## Summary
2-3 sentences: the month's most important outcomes.

## Initiatives
### 1. <title>
- Context:
- My contribution:
- Key decisions:
- Outcome:
- Evidence:
- Skills:
- Lesson:
- CV bullet:

## Skills this month
Tag counts across initiatives.

## Open questions for me
- Missing metrics I might know (before/after numbers, adoption, incidents avoided)
- Anything outside git this month? (code reviews, incidents, design docs, mentoring, meetings that led to decisions)
```

Save to `~/work-evidence/YYYY-MM.md` (create the folder if needed; never inside a company repo). If the file exists, show the differences and ask before overwriting. Also show the summary and open questions in the reply.

After the user answers the open questions, update the file: fill metrics (tagged by source), add non-git work as new initiatives.
