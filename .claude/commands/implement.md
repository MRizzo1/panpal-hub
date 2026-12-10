---
name: implement
description: Execute a plan phase by phase with verification.
model: opus
---

# /implement — Execute the Plan

The ONE command that writes code. Executes a plan from `docs/plans/` phase by phase.

## Usage

```
/implement [plan-ref]
/implement --phase N [plan-ref]   # Start from a specific phase
```

## Prerequisites

- A plan must exist in `docs/plans/` with status `approved`.
- If no approved plan exists, suggest running `/plan` first.

## Execution

### For each phase in the plan:

1. **Load skills.** Read the relevant domain skills before writing code:
   - Working in `panpal-service/` → load repo-specific skills from `panpal-service/.claude/skills/`
   - Working in `panpal-website/` → load repo-specific skills from `panpal-website/.claude/skills/`
   - Git operations → load hub `git-practices` skill

2. **Read patterns.** Check existing code the plan references. Follow the established patterns.

3. **Implement.** Make the code changes specified in the plan. Follow the plan exactly — don't add features, don't refactor surroundings.

4. **Verify.** Run the verification commands specified in the plan:
   - Backend: `./gradlew :panpal-service-ng:compileKotlin` or `:test`
   - Frontend: `npm run build` or `npm run lint` (from `panpal-website/`)
   - Both: whatever the plan specifies

5. **Report.** Tell the user what was done, what passed, what's next.

### Cross-repo implementation

When a plan spans both repos:
1. Implement backend changes first (APIs, DTOs, contracts).
2. Implement frontend changes second (consuming the new APIs).
3. Verify integration: frontend correctly calls the new backend endpoints.

## Rules

- Follow the plan. If the plan is wrong, stop and discuss — don't silently deviate.
- One phase at a time. Verify before moving to the next.
- Load skills before writing code. Conventions are not optional.
- If a phase fails verification, fix it before proceeding.
