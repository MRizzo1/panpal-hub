---
name: review
description: Multi-angle code review, cross-repo aware.
model: sonnet
---

# /review — Code Review

Reviews code changes for correctness, patterns, and security.

## Usage

```
/review                    # Review current uncommitted changes
/review --pr NNN           # Review a specific PR
/review --branch name      # Review a branch's changes vs base
```

## Steps

1. **Gather changes.** Read the diff (uncommitted, PR, or branch).

2. **Load context.** Read the files around each change to understand the full picture.

3. **Review angles:**

   **Correctness** — Does the code do what it's supposed to? Logic errors, off-by-ones, null handling, async issues.

   **Pattern Consistency** — Does it follow existing patterns in the repo? Load the relevant repo's project skill to check conventions.

   **Security** — Auth checks, input validation, secret exposure, SQL injection, XSS. For cross-repo flows, check the full auth chain.

   **Cross-Repo Impact** — Does this change require a corresponding change in the other repo? Are DTOs, types, or API contracts in sync?

   **Test Coverage** — Are the changes tested? Are edge cases covered?

4. **Categorize findings:**
   - **Must Fix** — Bugs, security issues, broken behavior.
   - **Should Fix** — Pattern violations, missing validation, test gaps.
   - **Nit** — Style, naming, minor improvements.

5. **Report.** Present findings organized by severity.

## Rules

- Review what's there, not what you wish was there. Don't suggest unrelated refactors.
- Be specific: file, line, what's wrong, how to fix.
- For cross-repo PRs, check both sides of the contract.
