---
name: debug
description: Investigate a bug across repos.
model: opus
---

# /debug — Bug Investigation

Investigates a bug systematically. Documents findings. Does not fix unless asked.

## Usage

```
/debug [description of the bug]
/debug --deep [description]      # Spawns codebase-analyzer for deeper tracing
```

## Phases

### Phase 1: Reproduce
- Understand the bug from the user's description.
- Identify which repo(s) are likely involved.
- Determine reproduction steps if possible.

### Phase 2: Trace
- Trace the relevant code path across repos.
- If `--deep`: spawn `codebase-analyzer` to map the full data flow.
- Read logs, error messages, stack traces if available.

### Phase 3: Root Cause
- Identify the root cause with evidence (file paths, line numbers, logic).
- Distinguish root cause from symptoms.
- Check if the bug exists in one repo or spans both.

### Phase 4: Document
- Present findings: root cause, affected files, reproduction steps.
- If the user asks for a fix, suggest a plan.
- If the bug warrants a record, write to `docs/knowledge/` with format:
  ```
  BUG-NNN-YYYYMMDD-HHMM-developer.md
  ```

## Hard Boundary

**No fixing unless asked.** This command investigates and documents. The user decides whether and how to fix.
