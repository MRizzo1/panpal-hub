---
date: 2026-12-10
topic: Portfolio value — what to add to PanPal before applying
status: complete
---

# Research: Portfolio value — what to add to PanPal before applying

## Question

PanPal (`panpal-service` + `panpal-website` + this hub) will be used as a portfolio project for job applications. What can be added or fixed **before applying** to raise its value to a reviewer (recruiter scanning for 60 seconds, engineer reading code for 10 minutes, interviewer asking "walk me through it")?

A good answer is a ranked list by value/effort, grounded in what is actually in the repos, not a generic checklist.

Type: codebase research (read both repos, GitHub metadata via `gh`). No web search.

## Findings

### What is already strong (keep, and point reviewers at it)

- **Backend README is excellent.** `panpal-service/README.md` has an architecture diagram, a "Why Kafka instead of `@Async`" table, delivery guarantees, a written timing budget, and a 5-minute demo script. This is senior-level writing; most portfolio projects lack it.
- **Real distributed-systems reasoning.** After-commit publish via `TransactionTemplate` (`panpal-service-ng/src/main/kotlin/service/MediaService.kt:38-57`), idempotent consumer, retry/DLT split, `StuckAnalysisSweeper` as a deliberate outbox substitute. Timing budget is documented in `application.yaml` (`analysis:` block).
- **Decision records and plans exist.** Hub `docs/decisions/0001-kafka-for-analysis-pipeline.md`, frontend `docs/decisions/2026-12-03-frontend-test-strategy.md`, 7 frontend plans. Shows process maturity.
- **Tests on both sides.** Backend: 8 test classes incl. `@EmbeddedKafka` pipeline tests. Frontend: Vitest + RTL, 15 test files, husky + lint-staged.
- **Kafka PR merged** to `develop` on GitHub (PR #1, 2026-12-10).

### Gaps a reviewer will hit (evidence)

**A. First-impression / discoverability (cheap, high impact)**

1. **Hub repo is not on GitHub.** `git -C panpal-hub remote -v` is empty, `gh repo list MRizzo1` shows only `panpal-service` and `panpal-website`. Yet both READMEs link to `github.com/MRizzo1/panpal-hub`, and the backend README links the Kafka ADR there → **broken links** in the most important doc.
2. **No repo metadata.** `gh repo view` for both repos: `description: ""`, `repositoryTopics: null`, `homepageUrl: ""`, `licenseInfo: null`. Pinned repos with empty descriptions look unfinished.
3. **No screenshots or demo media.** Hub `README.md` has `<!-- TODO: Replace with actual screenshot -->` and `<!-- TODO: Add demo GIF -->`; `docs/media/` is empty. Frontend README has none either. A reviewer cannot run the app (needs Auth0 + B2 + Gemini keys), so visuals are the only way they see it working.
4. **Default branch is `develop`, no `main`.** Both repos. AGENTS.md/config say PRs target `develop` and main is "main"; on GitHub `main` does not exist. Minor, but a `main` with a release tag (`v1.0.0`) reads as "shipped".
5. **Product description drift.** Hub README and `stack.md` say "ingredient identification, cooking suggestions, nutritional context". The actual backend returns technique / safety / quality / next steps + score + `isDangerous` (`MediaController.kt` filters; migration `V2.0.0.003__media_feedback_sections.sql`). Also `stack.md` says "no food-safety claims" while there is a `feedbackSafety` section and `isDangerous` flag. Interviewers notice when the pitch doesn't match the product.

**B. Engineering signals missing (medium effort, high impact)**

6. **No CI.** No `.github/` in any of the three repos. For a project whose selling point is reliability, absence of green CI badges is the most visible engineering gap.
7. **Backend tests need a manually started Postgres.** README: `docker compose up -d db # tests use Postgres on 6432`. `h2` is also on `testRuntimeOnly` (`panpal-service-ng/build.gradle.kts`). Testcontainers would make `./gradlew test` self-contained and CI trivial.
8. **Not deployed.** `stack.md` TBD: "Deployment environment". The `Dockerfile` exists for the backend; none for the frontend. Deployment is a TBD → architect gate applies before planning it.

**C. Code-level issues an engineer reviewer may spot**

9. **No upload validation.** `MediaService.uploadMedia` passes any `MultipartFile` straight to storage; no content-type allowlist, size limit or magic-byte check (grep for `MaxUpload`/allowlist: no hits). The controller's OpenAPI doc promises `400 Invalid file type or size` (`MediaController.kt`) that is never produced.
10. **Uploads are stored at public URLs.** `S3StorageConfig.upload` returns `"$endpoint/$bucketName/$key"` and Gemini fetches via `file_uri` (`CookingAnalysisService.kt:74`). Implies a public bucket: any user's photo is readable by URL. Presigned GET URLs (short TTL) for both Gemini and the browser is the standard fix and a good security talking point.
11. **Orphaned objects on DB failure.** B2 upload happens before the DB transaction (`MediaService.kt:40`); if the transaction fails the object stays. Acceptable trade-off, but worth either a compensating delete or a sentence in the README.
12. **`/actuator/health` is permitted but actuator is not a dependency** (`SecurityConfig.kt:75`, no `spring-boot-starter-actuator` in `build.gradle.kts`). Dead config; adding actuator + Micrometer also enables metrics (consumer lag, DLT count, Gemini latency) — a natural fit for the reliability story.
13. **Frontend dead code / template leftovers.** `src/lib/validator/*` (EmailField, URLField, PasswordInput widget) is not used outside its own tests — Auth0 handles login. `public/` still has Next.js starter `next.svg`, `vercel.svg`, `globe.svg`, `window.svg`, `file.svg`.
14. **Frontend tests cover helpers/widgets, not feature views.** No tests for `Dashboard`, `Gallery`, `AnalysisDetail` views or `MediaUploader`. E2E is explicitly deferred until deployment (`stack.md` Test Strategy).
15. **Frontend README** is thinner than the backend one: no screenshots, no architecture section, doesn't list `npm test` scripts (`package.json` has `test`, `test:coverage`).

## Options

Ranked by value-to-effort. Time estimates are rough.

| # | Item | Effort | Value | Notes |
|---|------|--------|-------|-------|
| 1 | Push hub to GitHub (public) or remove/fix links | 15 min | High | Fixes broken ADR link. Hub + ADRs + plans are themselves a differentiator (shows how you work with AI agents). Scan for secrets first. |
| 2 | Repo descriptions, topics, MIT license, pin all 3 | 15 min | High | Free first impression. |
| 3 | Screenshots + 60–90s demo GIF/video (upload → pending → result; DLT → re-analyze) | 1–2 h | **Very high** | Reviewers can't run it. Put it at top of hub README and both repo READMEs. Fill `docs/media/`. |
| 4 | GitHub Actions CI on both repos + badges | 2–4 h | Very high | Backend: `./gradlew test` (needs #5 or a postgres service container). Frontend: lint, format:check, test, build. |
| 5 | Testcontainers for Postgres (and optionally Kafka) | 2–3 h | High | Makes tests self-contained; drop H2. Strong talking point. |
| 6 | Upload validation (type allowlist, size limit, magic bytes) + 400 mapping + tests | 2–3 h | High | Closes the doc/behavior mismatch. |
| 7 | Private bucket + presigned URLs | 3–5 h | High | Cross-repo: frontend must render presigned URLs and handle expiry on refetch. Flag both repos. |
| 8 | Align product description (README, `stack.md`) with real features; settle the "safety" wording vs "no safety claims" rule | 30 min | Medium | Consistency. Product decision — yours. |
| 9 | Actuator + Micrometer metrics (lag, DLT count, Gemini latency) | 2–4 h | Medium | Extends reliability story; optional Grafana in compose is extra. |
| 10 | Remove dead frontend code and starter assets | 30 min | Medium | Cheap polish. |
| 11 | Feature-view tests (Dashboard upload flow, Gallery filters, AnalysisDetail states) | 3–5 h | Medium | Shows testing goes beyond utilities. |
| 12 | `main` branch + `v1.0.0` release with changelog | 30 min | Medium | Signals "shipped". |
| 13 | Live deployment | 1–2 days | High but costly | **Blocked by TBD** in `stack.md`. Kafka hosting is the cost driver. Needs an architect-gated decision. A demo video (#3) covers 80% of the value. |
| 14 | Transactional outbox replacing sweeper | 1 day | Low–Medium | README already names it as the upgrade path. Explaining the trade-off in interview is worth more than building it. YAGNI. |
| 15 | SSE/WebSocket instead of 5s polling | 0.5–1 day | Low | Polling is fine at this scale; mention as next step. |

## Recommendation

Do a **"presentation + credibility" pass** before applying; skip new features.

1. **Day 1 (≈ half day):** #1, #2, #8, #10, #12, then #3 (screenshots + demo GIF). This alone changes how the project reads to a recruiter.
2. **Day 2–3:** #4 + #5 (CI with self-contained tests, badges), then #6 (upload validation). These answer the engineer reviewer's first questions.
3. **If time allows:** #7 (presigned URLs, cross-repo) and #9 (metrics). Both strengthen the existing reliability/security narrative rather than adding scope.
4. **Defer:** #13 (deployment) until the TBD is decided via `/plan --deep` with the architect gate; #14 and #15 stay as "what I'd do next" bullets in the README — a short "Known trade-offs & next steps" section is itself a strong signal.

Also prepare a one-paragraph pitch: problem → why Kafka (lost work, no retries, no load control) → how you proved it (crash-recovery and DLT demo). The backend README already contains it; reuse it on the hub README and your CV.

Next pipeline step for implementation items: `/plan` (standard tier) per repo; #7 is cross-repo → `/feature` first.

## Sources

- `panpal-service/README.md` — architecture, trade-offs, demo script
- `panpal-service/panpal-service-ng/src/main/kotlin/service/MediaService.kt:38-57` — upload flow, no validation
- `panpal-service/panpal-service-ng/src/main/kotlin/config/S3StorageConfig.kt:36-52` — public URL construction
- `panpal-service/panpal-service-ng/src/main/kotlin/service/ai/CookingAnalysisService.kt:70-85` — `file_uri`, JSON response mode
- `panpal-service/panpal-service-ng/src/main/kotlin/rest/MediaController.kt` — documented 400, filters incl. `isDangerous`
- `panpal-service/panpal-service-ng/src/main/kotlin/config/SecurityConfig.kt:75` — actuator permitAll
- `panpal-service/panpal-service-ng/build.gradle.kts` — no actuator, H2 + Postgres for tests
- `panpal-service/panpal-service-ng/src/main/resources/application.yaml` — timing budget
- `panpal-website/package.json`, `src/` tree — test scripts, test coverage scope, dead validator code
- `panpal-website/public/` — Next.js starter assets
- `panpal-hub/README.md` — TODO screenshot/demo placeholders, product description
- `panpal-hub/stack.md` — TBD deployment, "no food-safety claims" rule
- `gh repo view MRizzo1/panpal-{service,website}` — empty description/topics/license, default branch `develop`
- `gh repo list MRizzo1`, `git remote -v` in hub — hub not published
- `gh pr list -R MRizzo1/panpal-service` — Kafka PR #1 merged
