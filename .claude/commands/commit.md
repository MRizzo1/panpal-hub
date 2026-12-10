---
name: commit
description: Stage and commit following git conventions.
model: sonnet
---

# /commit — Git Commit

Creates clean, atomic commits following PanPal's git conventions.

## Usage

```
/commit                    # Auto-detect changes, compose message
/commit --manual           # Show staged changes, let user review before committing
```

## Steps

1. **Load skill.** Read `.claude/skills/git-practices/SKILL.md`.

2. **Check status.** Run `git status` to see what changed.

3. **Scan for secrets.** Check staged files for API keys, tokens, passwords, `.env` content. If found → **STOP** and warn.

4. **Stage files.** Add relevant files. Prefer specific file paths over `git add -A`.

5. **Compose message.** Format: `<type>(<scope>): <short message>`
   - Types: feat, fix, refactor, chore, docs, test, style, perf
   - Scope: the module or area changed (e.g., `media`, `auth`, `gallery`)
   - Add a description body explaining WHY, not WHAT.

6. **Commit.** Use HEREDOC for the message:
   ```bash
   git commit -m "$(cat <<'EOF'
   type(scope): short message

   Description of why this change was made.
   EOF
   )"
   ```

7. **Verify.** Run `git log --oneline -1` to confirm.

## Rules

- One logical change per commit. Don't bundle unrelated changes.
- Never commit `.env`, secrets, or credentials.
- The commit message explains WHY, not WHAT (the diff shows what).
