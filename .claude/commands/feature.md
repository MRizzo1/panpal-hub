---
name: feature
description: Spec a cross-repo feature with YAGNI challenge and repo impact analysis.
model: opus
---

# /feature — Spec What to Build

Captures WHAT to build across PanPal's repos. Produces a feature document, never code.

## Usage

```
/feature [description]
/feature --deep [description]    # Spawns architect + pattern-finder for deeper analysis
```

## Phases

### Phase 1: Understand
Ask the user what they want to build. Get clarity on:
- What problem does this solve for the user?
- What's the expected behavior?
- Which repos are affected? (Check `stack.md` teams registry)

### Phase 2: YAGNI Challenge
For each proposed capability, ask:
- Is this needed NOW or is it speculative?
- What's the simplest version that solves the problem?
- Can this be deferred?

Strip anything that doesn't survive the challenge.

### Phase 3: Research (if --deep)
Spawn `pattern-finder` to check existing patterns in both repos.
Spawn `software-architect` for a quick dependency check against `stack.md` TBDs.

### Phase 4: Repo Impact Analysis
Map which repos are affected and what each needs:
- **panpal-service**: New endpoints? Schema changes? New services?
- **panpal-website**: New pages? New components? New API routes?
- **Cross-repo**: New DTOs? Contract changes? Shared types?

### Phase 5: Document
Write the feature spec to `docs/features/` with this structure:

```markdown
---
id: FEAT-NNN
date: YYYY-MM-DD
status: draft
repos: [panpal-service, panpal-website]
---

# Feature Title

## Problem
## Solution (YAGNI-filtered)
## Repo Impact
### panpal-service
### panpal-website
### Cross-repo contracts
## Definition of Done
## Non-goals
```

### Phase 6: Story Breakdown (optional)
If the feature is big enough, break it into stories/tasks per repo.

## Hard Boundary

**No code.** This command produces a feature specification document. Implementation happens in `/plan` → `/implement`.
