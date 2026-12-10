# PanPal AI Hub

This repository uses a structured agentic workflow. Read `config.json` for operational settings and `stack.md` for product context.

This file is the **canonical, tool-neutral source of truth** for the workflow. Claude loads it via `CLAUDE.md` (`@AGENTS.md`); Codex reads it directly; DeepSeek, Windsurf, and Cursor read it through their respective config directories. The detailed specs live in `.claude/` (commands, agents, skills) — this file is the index and the rules, not a restatement of every asset.

## Runtime Compatibility

This workflow must work across **all AI coding assistants** — Claude, Codex, DeepSeek, Windsurf, Cursor, and others.

- **Behavior is canonical here; assets live in `.claude/`.** The workflow assets under `.claude/` (commands, agents, skills) are the source of truth for *how* each step runs.
- **Multi-tool compatibility is additive.** Each tool reads this `AGENTS.md` as the entry point, then reads the `.claude/` assets as workflow definitions. Tool-specific directories (`.agents/`, `.windsurf/`, `.cursor/`) are thin pointers, not forks.
- **Do not fork workflow logic** into separate tool-specific variants unless a platform limitation makes that unavoidable.

### Cross-Tool Command Dispatch

When a user invokes a documented workflow command such as `/feature`, `/plan`, `/implement`, `/commit`, `/pr`, `/review`, `/debug`, `/research`, `/status`, or `/hotfix`:

1. Read the matching file in `.claude/commands/` as the canonical command spec.
2. Follow that command document as closely as the tool's runtime allows.
3. Reuse `.claude/agents/*.md` as the role definitions for any needed sub-agent behavior.
4. Reuse `.claude/skills/*/SKILL.md` as the skill definitions to load before implementation work.
5. If a tool-specific mechanism is mentioned but your tool does not support it directly, preserve the workflow intent and execute the equivalent behavior manually instead of skipping the step.

### Cross-Tool Rule

Any workflow update must preserve these invariants:

- Claude users keep using `.claude/commands`, `.claude/agents`, `.claude/skills`, and `CLAUDE.md` without process changes.
- Other tools execute the same workflow by starting from `AGENTS.md` and reading the `.claude/` assets referenced here.
- Shared artifacts stay tool-neutral: `docs/features/`, `docs/plans/`, `docs/decisions/`, `docs/research/` are common outputs for all tools.

## Session Context

Determine your context on every session start:

1. **This is a hub repository.** Read `.claude/AGENTS-hub.md` for hub-specific instructions.
2. **Read `config.json`** — operational settings and paths. If `config.json` doesn't exist, tell the user to copy from `config.template.json`.
3. **Read `stack.md` when the task needs it** — product identity, teams registry, tech stack, and TBD items. Load it for product/architecture work (`/feature`, `/plan`, `/research`, anything the architect gate touches). A quick `/commit`, `/status`, or `/review` does not need full product context.
4. **Check git state** — current branch, uncommitted work, recent commits. If work is in progress, resume it.

## Pipeline

Work flows through a tiered pipeline. Match process weight to task size.

### Tiers

| Tier | When | Flow |
|------|------|------|
| **Quick** | Bug fixes, small changes, < 3 files | conversation → `/commit` → `/pr` |
| **Standard** | Features touching 3+ files, cross-repo changes | `/plan` → `/implement` → `/commit` → `/review` → `/pr` |
| **Deep** | Architecture changes, new integrations, unknowns | `/plan --deep` → `/implement` → `/commit` → `/review` → `/pr` |

**Default: standard.** Use quick when the diff fits in one sentence. Use deep when architecture decisions are involved.

### Special Pipelines

**Hotfix** (emergency production fixes):
```
/hotfix → [fix] → /commit → /pr
```

**Investigation:**
```
/debug → [fix if asked] → /commit → /review → /pr
```

**Cross-repo feature** (the hub's primary purpose):
```
/feature → /plan → delegate to repo-specific /implement → /commit → /pr (per repo)
```

## Hub Purpose

This is a **hub repository** — the product brain. It coordinates `panpal-service` (backend) and `panpal-website` (frontend). No application code lives here.

The hub captures WHAT to build and WHY across repos. Each service repo figures out HOW. Cross-cutting features (new API endpoint + frontend page) start here, then each repo implements independently.

## Configuration

**`config.json`** defines operational settings: paths, PR defaults, and guard flags. Commands read paths from `config.json` instead of hardcoding them. Copy from `config.template.json` on first setup.

## Agents

Specialized agents live in `.claude/agents/`. They are sub-agents spawned by commands — they analyze and recommend, they don't make final decisions. The full roster is defined in `.claude/agents/*.md`.

### The Architect as Gatekeeper

The `software-architect` agent runs a **dependency check** before any standard/deep plan is written. It reads `stack.md`, identifies TBD items, and cross-references them against the feature's requirements. If the feature needs something that hasn't been decided, it **halts** the planning process. This is not optional.

## Commands

Every command is specified in its own file under `.claude/commands/`. That directory is the canonical, self-describing catalog.

| Command | Purpose |
|---------|---------|
| `/feature` | Spec what to build (cross-repo scope, YAGNI challenge) |
| `/plan` | Create implementation plan (with architectural gate) |
| `/implement` | Execute plan phase by phase |
| `/commit` | Git commit following conventions |
| `/pr` | Create pull request |
| `/review` | Code review |
| `/debug` | Bug investigation |
| `/research` | Investigate a question |
| `/status` | Project briefing |
| `/hotfix` | Emergency fix |

## Skills

**Canonical skills live in `.claude/skills/`.** Skills are domain-specific coding standards, loaded before writing or reviewing code. Each skill self-describes when it applies; load only when the work touches its domain.

Hub-level skills:
- **git-practices** — Branch naming, commit format, PR format, merge strategies.

Repo-specific skills live in each service repo's own `.claude/skills/` directory. The hub does not duplicate them.

### Two-Layer Skill System

Generic principles live in the hub (or in each repo's generic skills). Stack-specific patterns live in each repo's project skills. When working cross-repo, load the hub skill first, then the relevant repo's project skill.

## Behavioral Expectations

1. **Match process to task size.** Default to standard tier. Quick for trivial changes. Deep for architecture-level work.
2. **YAGNI is not optional.** Challenge every "what if." Three lines of duplicated code beats a premature abstraction.
3. **The plan is the source of truth.** During `/implement`, follow the plan exactly.
4. **Verify at every boundary.** Run verification at each phase end.
5. **TBD items are the architect's trigger.** Unresolved `stack.md` items halt planning.
6. **The user decides.** Agents recommend, the user chooses.
7. **One question at a time.** Don't overwhelm with question barrages.
8. **Skills before code.** Load the relevant domain skill before writing code.
9. **Commit messages follow conventions.** Use the format defined in `git-practices` skill.
10. **Never commit secrets.** Scan for API keys, tokens, credentials before every commit.
11. **Surgical, not sweeping.** Fix what's asked. Don't refactor surroundings or add abstractions unless that's the task.
12. **Document decisions, not discussions.** Decision records capture what was decided and why.
13. **Cross-repo awareness.** When a change in one repo requires a corresponding change in the other, flag it. Don't silently leave half the work undone.
