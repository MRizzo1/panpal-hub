---
trigger: always_on
---

# PanPal Hub — Windsurf Rules

This is a hub repository coordinating two PanPal repos: `panpal-service` (Kotlin/Spring Boot) and `panpal-website` (Next.js/React).

## Canonical Workflow

All workflow rules live in `AGENTS.md` (root). Read it on session start.

Detailed command specs, agent roles, and skills live in `.claude/` — these are tool-neutral assets, not Claude-specific. Read them as workflow definitions.

## Key Files

- `AGENTS.md` — Behavioral rules, pipeline, agent roster
- `.claude/AGENTS-hub.md` — Hub-specific instructions
- `stack.md` — Product definition, teams registry, tech stacks
- `config.json` — Operational settings (copy from `config.template.json` if missing)
- `docs/` — Features, plans, decisions, research, knowledge

## Hub Rules

- No application code here. This repo produces documents (feature specs, plans, decisions).
- Cross-repo features start here, then each repo implements independently.
- Read `stack.md` before product/architecture work.
- Commands: `/feature`, `/plan`, `/implement`, `/commit`, `/pr`, `/review`, `/debug`, `/research`, `/status`, `/hotfix`
- Command specs: `.claude/commands/`
- Skills: `.claude/skills/`
