---
name: hotfix
description: Emergency production fix.
model: sonnet
---

# /hotfix — Emergency Fix

Creates a hotfix branch from main for a production issue.

## Usage

```
/hotfix [description of the issue]
```

## Steps

1. **Identify scope.** Which repo has the bug? Both?

2. **Create branch.** From `main` (not `develop`):
   ```bash
   git checkout main
   git pull
   git checkout -b hotfix/<short-description>
   ```

3. **Fix.** Make the minimal fix. No refactoring, no improvements, no scope creep.

4. **Verify.** Run the relevant test/build commands.

5. **Commit.** Use `fix(scope): <description>` format.

6. **PR.** Create PR targeting `main`. Note in the PR body:
   - What was broken
   - What the fix does
   - Whether `develop` needs a backmerge

7. **Backmerge reminder.** After the hotfix merges to `main`, remind the user to merge `main` back into `develop` to keep branches in sync.

## Rules

- Hotfixes are surgical. Fix the bug, nothing else.
- Always branch from `main`, not `develop`.
- Always backmerge to `develop` after.
