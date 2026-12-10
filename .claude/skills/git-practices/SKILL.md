---
name: git-practices
description: Git conventions for branches, commits, and PRs across PanPal repos.
triggers:
  - /commit
  - /pr
  - /hotfix
  - branch creation
---

# Git Practices

## Branch Naming

```
<type>/<short-description>
```

Types: `feat`, `fix`, `refactor`, `chore`, `hotfix`, `docs`, `test`

Examples: `feat/media-analysis`, `fix/auth-redirect`, `hotfix/upload-crash`

## Commit Format

```
<type>(<scope>): <short message>

<description body — explains WHY, not WHAT>
```

- Types: feat, fix, refactor, chore, docs, test, style, perf
- Scope: module or area (e.g., `media`, `auth`, `gallery`, `upload`, `analysis`)
- Subject line: imperative mood, lowercase, no period, max 72 chars
- Body: required for non-trivial changes. Explains motivation, not mechanics.

Use HEREDOC for multi-line messages:
```bash
git commit -m "$(cat <<'EOF'
type(scope): short message

Description body here.
EOF
)"
```

## PR Format

- **Title:** Same as commit subject: `type(scope): short message`
- **Body:**
  ```
  ## Summary
  ## Changes
  ## Testing
  ## Repo Impact (for cross-repo changes)
  ```
- **Testing section is mandatory.** Even "Manual verification" counts.

## Merge Strategy

- Feature → develop: squash merge
- Hotfix → main: merge commit
- Main → develop (backmerge after hotfix): merge commit

## Base Branches

- Features branch from and merge to: `develop`
- Hotfixes branch from and merge to: `main` (then backmerge to `develop`)

## Secret Scanning

Before every commit, check staged files for:
- API keys, tokens, passwords
- `.env` file contents
- Auth0 secrets, database credentials
- Hardcoded URLs with credentials

If found: **STOP**. Do not commit. Warn the user.
