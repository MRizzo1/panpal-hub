# Codex Rules for PanPal Hub

These rules adapt the PanPal agentic workflow for OpenAI Codex. The canonical workflow lives in `AGENTS.md`; detailed specs live in `.claude/` (commands, agents, skills) — read them as workflow definitions.

## Product Context

PanPal is an AI-powered cooking helper with two repos:
- `panpal-service` — Kotlin/Spring Boot backend (auth, media, AI analysis, REST API)
- `panpal-website` — Next.js/React frontend (UI, auth flow, media upload/gallery)

This hub coordinates cross-repo work: feature specs, implementation plans, shared decisions.

## Workflow

Use this pipeline for cross-repo changes:

1. **Spec:** Capture the feature, identify affected repos, define contracts. Put specs in `docs/features/`.
2. **Plan:** Find existing patterns in both repos, define per-repo implementation steps. Put plans in `docs/plans/`.
3. **Implement:** Execute the plan. Backend first (APIs, DTOs), then frontend (consuming APIs).
4. **Review:** Check correctness, patterns, security, cross-repo contract alignment.
5. **Validate:** Run verification per repo (Gradle for backend, npm build for frontend).

For small changes, compress steps mentally but still verify.

## Agent Roles

Roles are defined in `AGENTS.md` and `.claude/agents/`. Treat them as personas and responsibility sets:
- **software-architect** — Gatekeeper. Halts planning when TBD items block.
- **codebase-analyzer** — Traces data flow across both repos.
- **pattern-finder** — Finds existing patterns as reference.
- **security-reviewer** — Cross-repo security review.
- **qa-engineer** — QA scenarios spanning frontend + backend.

## Commands

Command specs live in `.claude/commands/`. Read them as canonical workflow definitions:
`/feature`, `/plan`, `/implement`, `/commit`, `/pr`, `/review`, `/debug`, `/research`, `/status`, `/hotfix`

## Hub Structure

- `stack.md` — Product definition, teams registry, shared infra, TBD decisions.
- `config.json` — Operational settings (copy from `config.template.json`).
- `docs/features/` — Cross-repo feature specs.
- `docs/plans/` — Cross-repo implementation plans.
- `docs/decisions/` — Shared architectural decisions.
- `docs/research/` — Research outputs.
- `docs/knowledge/` — Reusable lessons and known issues.

## Engineering Rules

- No application code in the hub. This repo produces documents.
- Read `AGENTS.md` for behavioral expectations.
- Read `stack.md` before product/architecture work.
- Load relevant skills from `.claude/skills/` before writing code in service repos.
- Cross-repo changes: implement backend first, then frontend.
- Never commit secrets.

## Session Handoff

When work is incomplete, update or create a note in `docs/knowledge/` with:
- What changed
- What is still pending
- Which repo(s) are affected
- Any blockers or decisions needed
