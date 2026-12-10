---
name: pr
description: Create a pull request with verification.
model: sonnet
---

# /pr — Create Pull Request

Creates a pull request following PanPal conventions.

## Usage

```
/pr                        # Create PR for current branch
/pr --create               # Push and create PR in one step
```

## Steps

1. **Load skill.** Read `.claude/skills/git-practices/SKILL.md`.

2. **Pre-flight checks.**
   - All changes committed? If not, suggest `/commit` first.
   - Branch is up to date with base? If not, rebase.
   - Build passes? Run the relevant verification commands.

3. **Compose PR.**
   - Title: same format as commit subject — `type(scope): short message`
   - Body:
     ```markdown
     ## Summary
     What this PR does and why.

     ## Changes
     - Bullet list of key changes

     ## Testing
     How this was verified.

     ## Repo Impact
     (For cross-repo changes) What needs to happen in the other repo.
     ```

4. **Push and create.** Push the branch and create the PR via `gh pr create`.

5. **Report.** Show the PR URL.

## Rules

- Default base branch: `develop` (from `config.json` → `pr.default_base`).
- Always include a Testing section — even if it's "Manual verification."
- For cross-repo changes, note what the other repo needs in the PR body.
