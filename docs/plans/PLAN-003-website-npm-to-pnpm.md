---
id: PLAN-003
date: 2026-12-10
status: approved
repos: [panpal-website]
---

# Plan: Migrate panpal-website from npm to pnpm

## Context

panpal-website uses npm (`package-lock.json`, `npx`/`npm` in hooks, docs, and agent workflow files). We're switching to pnpm for faster installs, a content-addressed store, and strict `node_modules` (no phantom dependencies).

Pre-checks done during planning:

- **No CI, no Dockerfile** in panpal-website — nothing in pipelines to update.
- **No undeclared imports** — every bare import in `src/` and config files is declared in `package.json`, so pnpm's strict layout should not break resolution.
- **npm `overrides`** exists (`@types/react`, `@types/react-dom` pins) — pnpm ignores this field; it must move.
- **pnpm 12.28.0** installed locally. Corepack is not available (Node 25+ no longer bundles it), so version pinning relies on pnpm's own `packageManager` handling.
- **Architect gate:** passed. Only related TBD is *deployment environment*; Vercel and Docker-based options both support pnpm via lockfile detection, so it doesn't block.

## Implementation

### panpal-website

Branch: `chore/migrate-to-pnpm` off `develop`.

**Phase 1 — Lockfile and package manager pin**

1. `pnpm import` — generates `pnpm-lock.yaml` from `package-lock.json`, keeping the resolved versions (no surprise upgrades).
2. Delete `package-lock.json` and `node_modules/`.
3. `package.json`:
   - Add `"packageManager": "pnpm@12.28.0"`.
   - Remove the npm `overrides` block.
4. Create `pnpm-workspace.yaml` (pnpm 10+ reads settings from here, even in single-package repos):
   ```yaml
   overrides:
     '@types/react': 19.2.7
     '@types/react-dom': 19.2.3
   ```
5. `pnpm install`.
6. Build-script approvals: pnpm 10+ blocks dependency lifecycle scripts by default. Run `pnpm ignored-builds` and add only the required ones (likely `sharp`, `unrs-resolver`, maybe `@tailwindcss/oxide`) under `onlyBuiltDependencies` in `pnpm-workspace.yaml`. Approve only what is needed for the build to work.

- **Verify:** `pnpm install --frozen-lockfile` succeeds; `pnpm ls @types/react` shows 19.2.7.

**Phase 2 — Git hooks**

- `.husky/pre-commit`: `npx lint-staged` → `pnpm exec lint-staged`
- `.husky/pre-push`: `npm test` → `pnpm test`
- `.gitignore`: add `pnpm-debug.log*` next to `npm-debug.log*`.

- **Verify:** make a throwaway commit to confirm lint-staged runs; `pnpm test` passes.

**Phase 3 — Docs and agent workflow files** (live instructions only)

- `README.md`: `npm install` → `pnpm install`; `npm run X` → `pnpm X` (setup block + scripts list).
- `.claude/commands/pr.md`, `.claude/commands/implement.md`: `npx tsc --noEmit` → `pnpm exec tsc --noEmit`; `npm run lint|test` → `pnpm lint|test`.
- `.agents/rules/codex.md`: `npm run lint|build` → `pnpm lint|build`.
- `stack.md` / `AGENTS.md`: if they name a package manager, set it to pnpm (none found by grep; re-check).
- **Do not touch** old plans in `docs/plans/` — they're historical records.

- **Verify:** `grep -rnE "\bnpm\b|\bnpx\b" --exclude-dir={node_modules,.next,.git,docs}` returns only the `.gitignore` `npm-debug.log*` line.

### panpal-service

No changes.

### Hub (panpal-hub)

- `.claude/commands/implement.md:38`: `npm run build` / `npm run lint` → `pnpm build` / `pnpm lint`.
- `stack.md`: add "pnpm" to the panpal-website stack line if it lists tooling.

### Cross-repo

No API or contract changes.

## Verification

Final, from a clean clone of the branch:

1. `pnpm install --frozen-lockfile`
2. `pnpm lint`
3. `pnpm exec tsc --noEmit`
4. `pnpm test`
5. `pnpm build`
6. `pnpm dev`: smoke-test login (Auth0) and an image upload page to make sure runtime deps resolve.

## Risks / Open Questions

- **Strict node_modules:** a transitive package may rely on hoisting (ESLint plugins are the usual cause). Fix: add the missing package as an explicit devDependency. Use `public-hoist-pattern` only as a last resort.
- **Node version mismatch:** `.nvmrc` says 22, local Node is 26. This existed before the switch; verify on Node 22 too (`nvm use`).
- **Deployment (TBD):** whatever platform is chosen must use pnpm (lockfile detection or `packageManager`). Note this in the deployment decision once it's made.
- **Other contributors / tools:** anyone with a local `node_modules` from npm must delete it and run `pnpm install`. Mention this in the PR description.
