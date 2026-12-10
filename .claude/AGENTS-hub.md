# Hub Repository

This is a **hub repository** — the product brain. It holds cross-repo feature specs, shared decisions, and coordinates `panpal-service` (backend) and `panpal-website` (frontend). Both are sibling directories (`../panpal-service`, `../panpal-website`). No application code lives here.

## How This Repo Works

The hub captures WHAT to build and WHY. Service repos figure out HOW. Cross-cutting work flows like this:

```
/feature → /plan → delegate to repos → each repo runs /implement → /commit → /pr
```

The hub's job is done when a feature is specified, a plan exists, and each repo knows its part. Each service repo takes it from there independently using its own agents, commands, and skills.

## Key Files

- **`stack.md`** — Product definition and teams registry. Lists both repos with their roles, stacks, and responsibilities. Load it for product/architecture work — not for quick commits or status checks.
- **`config.json`** — Operational settings: paths, PR defaults, guard flags. Commands read paths from here. Copy from `config.template.json` on first setup.
- **`docs/features/`** — Cross-repo feature specs. Each one describes what to build, which repos are affected, and what contracts are needed.
- **`docs/decisions/`** — Cross-repo architectural decisions. API contracts, data format agreements, shared conventions. These are binding — both repos treat them as constraints.
- **`docs/plans/`** — Cross-repo implementation plans.
- **`docs/research/`** — Research outputs.
- **`docs/knowledge/`** — Reusable lessons and known issues.

## Agents

Five specialized agents live in `.claude/agents/`. They are sub-agents spawned by commands — they analyze and recommend, they don't make final decisions.

| Agent | Role | When Used |
|---|---|---|
| **software-architect** | Architecture gatekeeper (halts on TBD items) + cross-repo recommendations | `/plan` (mandatory gate), `/feature` |
| **codebase-analyzer** | Traces data flow across both repos | `/plan`, `/debug`, `/implement` |
| **pattern-finder** | Finds existing patterns in either repo as reference | `/plan`, `/feature`, `/implement` |
| **security-reviewer** | Cross-repo security review (auth flow, API, uploads) | `/review` |
| **qa-engineer** | QA scenarios spanning frontend + backend | `/review`, `/plan` |

### The Architect as Gatekeeper

The `software-architect` runs a dependency check before any standard/deep plan. It reads `stack.md`, identifies TBD items, and cross-references against the feature's requirements. If the feature needs something that hasn't been decided, it **halts** planning. This prevents building on unresolved foundations.

## Commands

Commands are the workflow. Pre-implementation commands produce documents, never code.

### Feature Intake
- `/feature` — Spec a cross-repo feature with YAGNI challenge and repo impact analysis
- `/research` — Investigate a question before committing to a direction

### Planning & Implementation
- `/plan` — Create a cross-repo implementation plan (Phase 0 runs the architect gate)
- `/implement` — Execute the plan, delegating to repo-specific work

### Code Lifecycle
- `/commit` — Stage and commit following git conventions
- `/pr` — Create a pull request

### Quality & Maintenance
- `/review` — Code review (cross-repo aware)
- `/debug` — Investigate a bug across repos
- `/status` — Project briefing (both repos)
- `/hotfix` — Emergency fix

## Skills

Hub-level skills are minimal — most coding skills live in the service repos.

- **git-practices** — Branch naming, commit format, PR format. Loaded by `/commit`, `/pr`.

Repo-specific skills (api-design, data-layer, service-layer, component-patterns, etc.) live in each repo's `.claude/skills/` and are loaded when working in that repo.

## Behavioral Expectations

1. **No application code in the hub.** This repo produces documents: feature specs, decisions, plans, research. If you're writing application code, you should be in a service repo.
2. **YAGNI.** Don't spec features that solve hypothetical problems.
3. **The user decides.** Agents recommend, the user chooses.
4. **One question at a time.** Walk through things conversationally.
5. **TBD is valid.** If something hasn't been decided, mark it TBD. The architect catches it when it matters.
6. **Decisions are documents.** Every cross-repo choice gets a decision record.
7. **Teams registry is the routing table.** When identifying which repos are affected by a feature, read the teams section of `stack.md`.

## Multi-Repo Context

This hub coordinates two service repos. Each service repo:
- Has its own `AGENTS.md`, `stack.md`, `.claude/`, and full agent configuration
- Runs its own pipeline independently for repo-specific work
- Reads decisions from this hub's `docs/decisions/` as constraints
- Has its own plans, features, and implementation cycle
- Is autonomous — the hub doesn't dictate HOW to build, only WHAT and the cross-repo contracts
