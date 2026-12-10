---
id: PLAN-002
date: 2026-12-03
status: approved
repos: [panpal-website]
---

# Plan: Frontend Test Infrastructure

## Context

panpal-website has zero tests. We're adding Vitest + React Testing Library with colocated `__tests__/` folders, following the existing project-structure skill (shared widgets in `src/widgets/`, module-specific in `src/modules/<Module>/widgets/`, services in `src/lib/services/`, hooks in `src/hooks/`).

Decision record: `docs/decisions/2026-12-03-frontend-test-strategy.md`

## Implementation

### Phase 1: Vitest Setup & Configuration

**Files to create/modify:**

- `vitest.config.ts` — root config with jsdom, path aliases, setup file
- `src/test/setup.ts` — global test setup (cleanup, `server-only` mock, `next/navigation` mock, `IntersectionObserver` stub)
- `package.json` — add devDependencies + `test` / `test:coverage` scripts
- `tsconfig.json` — include test files if needed

**Dependencies to install:**

```
vitest @testing-library/react @testing-library/dom @testing-library/jest-dom
@vitejs/plugin-react vite-tsconfig-paths jsdom
```

**Vitest config essentials:**

- `environment: 'jsdom'`
- `globals: true` (describe/it/expect without import)
- `setupFiles: ['./src/test/setup.ts']`
- `vite-tsconfig-paths` plugin for `@/` alias
- `alias: { 'server-only': '<empty-module>' }`

**Verification:** `npm run test` runs and exits 0 (no tests yet is OK).

### Phase 2: Pure Logic Tests (no React rendering)

Test targets — pure functions with clear inputs/outputs, highest value-to-effort:

| File | What to test | Location |
|------|-------------|----------|
| `src/lib/validator/fields/TextField.ts` | isRequired, minLength, maxLength, preprocess | `src/lib/validator/fields/__tests__/TextField.test.ts` |
| `src/lib/validator/fields/EmailField.ts` | valid/invalid email | `src/lib/validator/fields/__tests__/EmailField.test.ts` |
| `src/lib/validator/validate.ts` | factory returns correct field types | `src/lib/validator/__tests__/validate.test.ts` |
| `src/hooks/queriesMutations/common/query-helpers.ts` | `retryFun` logic (4xx no retry, 5xx retry, non-FetchError retry) | `src/hooks/queriesMutations/common/__tests__/query-helpers.test.ts` |
| `src/lib/httpClient/helpers/functions.ts` | `buildQueryString`, error handling, timeout | `src/lib/httpClient/helpers/__tests__/functions.test.ts` |

**Verification:** all pure-logic tests pass green.

### Phase 3: Service Layer Tests

Mock `httpClient` at the module level, test service method behavior:

| File | What to test | Location |
|------|-------------|----------|
| `src/lib/services/MediaService.ts` | listMedia (param building), uploadMedia (FormData), getMedia, deleteMedia, reanalyzeMedia | `src/lib/services/__tests__/MediaService.test.ts` |
| `src/lib/services/AuthService.ts` | getCurrentUser, updateUser call shapes; login/logout set `window.location` | `src/lib/services/__tests__/AuthService.test.ts` |

**Pattern:** `vi.mock('@/lib/httpClient')` → assert `httpClient.get/post/delete` called with correct URL and payload → return mock data → verify service returns `.data`.

**Verification:** service tests pass. `httpClient` never called for real.

### Phase 4: Widget Component Tests

Render with RTL, assert visible output and interaction. Sorted by complexity (simplest first):

| Widget | What to test | Location |
|--------|-------------|----------|
| `StatusBadge` | renders correct text+icon per status (PENDING/COMPLETED/FAILED) | `src/widgets/StatusBadge/__tests__/StatusBadge.test.tsx` |
| `ScoreDisplay` | renders correct filled/unfilled stars for score 0–5 | `src/widgets/ScoreDisplay/__tests__/ScoreDisplay.test.tsx` |
| `Button` | renders children, applies variant classes, supports asChild | `src/widgets/Button/__tests__/Button.test.tsx` |
| `ConfirmationModal` | opens, shows message, calls onConfirm/onCancel | `src/widgets/ConfirmationModal/__tests__/ConfirmationModal.test.tsx` |
| `Modal` | renders when open, closes on action | `src/widgets/Modal/__tests__/Modal.test.tsx` |

**Pattern:** `render(<StatusBadge status="PENDING" />)` → `expect(screen.getByText('Analyzing...')).toBeInTheDocument()`.

**Verification:** all widget tests pass.

### Phase 5: Hook Tests (TanStack Query)

Wrap hooks in `QueryClientProvider` with a test `QueryClient` (`retry: false`, `gcTime: 0`). Create a `src/test/helpers/createTestQueryClient.ts` utility.

| Hook | What to test | Location |
|------|-------------|----------|
| `useListMedia` | calls mediaService.listMedia, returns data, polls when PENDING items exist | `src/hooks/queriesMutations/media/__tests__/use-media-queries.test.ts` |
| `useUploadMedia` | calls mediaService.uploadMedia, invalidates query cache on success | `src/hooks/queriesMutations/media/__tests__/use-media-mutations.test.ts` |
| `useDeleteMedia` | calls mediaService.deleteMedia, invalidates cache | same file |
| `use-auth-guard` | redirects when not authenticated | `src/hooks/__tests__/use-auth-guard.test.ts` |

**Pattern:** `renderHook(() => useListMedia(), { wrapper })` → `waitFor(() => expect(result.current.data).toBeDefined())`.

**Verification:** all hook tests pass.

### Phase 6: Update TBD + Lint Integration

- Update `stack.md` in both hub and website: mark frontend test TBD as resolved.
- Update `lint-staged` in `package.json` to run affected tests on commit (optional, only if fast enough).
- Verify `npm run build` still works (no type conflicts from test deps).

## Verification (end-to-end)

```bash
npm run test          # all tests pass
npm run test:coverage # see coverage report
npm run build         # no regressions
npm run lint          # clean
```

## Risks / Open Questions

- **Async Server Components** can't be tested with RTL. Covered by pure-logic extraction or deferred to E2E.
- **Auth0 real flows** (login redirect, callback) need E2E. For now we mock `useUser` and test the guard logic only.
- If tests are slow due to jsdom + heavy components, consider `happy-dom` as a faster alternative.
