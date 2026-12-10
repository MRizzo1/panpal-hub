---
name: plan
description: Create a cross-repo implementation plan with architectural gate.
model: opus
---

# /plan — Create Implementation Plan

Creates HOW to build a feature. Produces a plan document with per-repo implementation steps.

## Usage

```
/plan [feature-ref or description]
/plan --deep [feature-ref]       # Deeper analysis with more agent involvement
/plan --quick [description]      # Lightweight plan for small changes
```

## Phases

### Phase 0: Architect Gate (mandatory for standard/deep)

Spawn `software-architect` agent for a dependency check:
1. Read `stack.md` — identify all TBD items.
2. Cross-reference TBDs against the feature requirements.
3. If any TBD blocks the feature → **HALT**. Present options. Wait for user decision.
4. If no blockers → approve and proceed.

Skip this phase for `--quick`.

### Phase 1: Codebase Analysis

Spawn `pattern-finder` to find existing patterns in both repos relevant to this feature.
Spawn `codebase-analyzer` to trace related data flows.

Gather:
- Existing files that will be modified
- Patterns to follow for new files
- Cross-repo contract points (DTOs, API routes, types)

### Phase 2: Write Plan

Create the plan in `docs/plans/` with this structure:

```markdown
---
id: PLAN-NNN
date: YYYY-MM-DD
feature: FEAT-NNN (if applicable)
status: draft
repos: [panpal-service, panpal-website]
---

# Plan Title

## Context
Brief: what we're building and why.

## Implementation

### panpal-service
Phase-by-phase steps with file paths and patterns to follow.

### panpal-website
Phase-by-phase steps with file paths and patterns to follow.

### Cross-repo
Contract changes, shared types, API changes.

## Verification
How to verify each phase and the final result.

## Risks / Open Questions
```

### Phase 3: Review

Present the plan to the user. Walk through it. Adjust based on feedback. Mark as `approved` when the user is satisfied.

## Hard Boundary

**No code.** This command produces a plan document. Only `/implement` writes code.
