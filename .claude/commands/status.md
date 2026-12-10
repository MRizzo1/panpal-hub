---
name: status
description: Project briefing covering both repos.
model: sonnet
---

# /status — Project Briefing

Quick overview of project state across both repos.

## Steps

1. **Git state (both repos):**
   - Current branch in each repo.
   - Uncommitted changes.
   - Commits ahead/behind remote.
   - Open PRs (via `gh pr list`).

2. **Recent activity:**
   - Last 5 commits in each repo.
   - Any recently merged PRs.

3. **Hub state:**
   - Open feature specs in `docs/features/` (status != done).
   - Open plans in `docs/plans/` (status != done).
   - Any unresolved decisions in `docs/decisions/`.

4. **Health check:**
   - Any TBD items in `stack.md` that are blocking work?
   - Any cross-repo changes that are half-done (backend done, frontend pending or vice versa)?

5. **Present.** Concise summary. Flag anything that needs attention.

## Rules

- Keep it brief. This is a status check, not a full report.
- Flag anomalies: stale branches, half-done cross-repo work, unresolved TBDs blocking active features.
