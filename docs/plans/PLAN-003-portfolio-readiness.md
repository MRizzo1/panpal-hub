---
id: PLAN-003
date: 2026-12-10
feature: none (source: docs/research/2026-12-10-portfolio-value-before-applying.md)
status: approved
repos: [panpal-hub, panpal-service, panpal-website]
---

# Plan: Portfolio Readiness

## Context

PanPal is going to be used as a portfolio project for job applications. The research doc (`docs/research/2026-12-10-portfolio-value-before-applying.md`) ranked 15 improvements. This plan covers the recommended **"presentation + credibility" pass**: research items #1–6, #8, #10 and #12.

**In scope:** publish the hub, GitHub metadata and license, screenshots and demo, CI on both repos, self-contained backend tests (Testcontainers), upload validation, product-description alignment, frontend dead-code cleanup, and a `main` branch with a `v1.0.0` release.

**Out of scope (deferred):** #7 private bucket + presigned URLs, #9 metrics, #11 feature-view tests, #13 deployment, #14 outbox, #15 SSE. #7 and #9 can get their own plan later. #13 is blocked by a TBD.

### Architect gate (Phase 0)

Run inline against `stack.md` TBDs:

| TBD | Touched by this plan? | Result |
|-----|-----------------------|--------|
| Deployment environment | No. CI runs build and test only and deploys nothing | Not blocking |
| Long-term AI provider | No | Not blocking |
| Media storage strategy | No. Presigned URLs (#7) are excluded | Not blocking |

**Correction found during `/implement` (2026-12-10):** the gate checked only the hub `stack.md`. `panpal-service/stack.md` lists two more TBDs that **block** parts of this plan:

| Repo TBD (`panpal-service/stack.md`) | Blocks |
|---|---|
| Testcontainers vs current docker-Postgres on 6432 | Phase 2 (also forbidden by `panpal-service/.claude/skills/test-automation/SKILL.md`) |
| CI pipeline and required checks | Phase 4, backend workflow |

`panpal-website/stack.md` TBDs (storage, AI provider, deployment) are not touched, so the frontend CI is not blocked.

**Status:** Phases 3, 5 and the frontend half of 4 can proceed. Phase 2 and the backend CI wait for a decision record in `panpal-service/docs/decisions/`.

## Implementation

Phases are ordered so each one can be merged independently. Phases 2 → 4 (backend) depend on each other in that order; CI (Phase 4) relies on Testcontainers (Phase 2).

### Phase 1 — GitHub presentation (manual, user-run; hub)

These steps are outward-facing (they publish content), so **the user runs them**, or confirms each one before an agent does.

1. **Secret scan of the hub before publishing.** `git log -p | grep -iE 'key|secret|token|password'` over the full hub history. Also review `docs/` for anything private. The hub contains only docs and agent config, but scan anyway.
2. **Create a public repo `MRizzo1/panpal-hub`** and push `develop`. This fixes the broken links in both service READMEs and the link to ADR 0001.
3. **Repo metadata** for all three repos via `gh repo edit`:
   - description (one line each; hub: "Product hub for PanPal: specs, ADRs, plans, AI-agent workflow")
   - topics, e.g. `kotlin spring-boot kafka nextjs react typescript postgresql gemini auth0`
4. **License.** Add `LICENSE` (MIT, unless the user prefers another) to all three repos, via a normal commit on a `chore/license` branch.
5. **Pin** all three repos on the GitHub profile (manual, in the web UI).

### Phase 2 — panpal-service: self-contained tests with Testcontainers

Goal: `./gradlew :panpal-service-ng:test` passes with only Docker running, with no `docker compose up db` first.

1. `panpal-service-ng/build.gradle.kts`:
   - add `testImplementation("org.springframework.boot:spring-boot-testcontainers")` and the Postgres Testcontainers module. **Verify the artifact name against the Boot 4 BOM**: Testcontainers 2.x renamed modules (`org.testcontainers:testcontainers-postgresql` rather than `org.testcontainers:postgresql`).
   - remove `testRuntimeOnly("com.h2database:h2")`. Postgres-only migrations make H2 unused (confirm with grep first).
2. New `src/test/kotlin/com/panpal/service/config/TestContainersConfig.kt`: a `@TestConfiguration(proxyBeanMethods = false)` with a `@Bean @ServiceConnection fun postgres() = PostgreSQLContainer("postgres:18.1")`. Pin it to the same image as `docker-compose.yml`. Follow the existing pattern of `TestStorageConfig` and `TestSecurityConfig`.
3. `BaseTest.kt`: add `TestContainersConfig::class` to `@Import`. Spring's context cache shares one container across test classes (they all use the same context config).
4. `src/test/resources/application.yml`: remove the `spring.datasource.url/username/password` block. `@ServiceConnection` supplies them. Keep `driver-class-name`, JPA and Flyway settings.
5. `README.md` → Tests section: replace `docker compose up -d db` with "Docker must be running; Postgres starts via Testcontainers".

### Phase 3 — panpal-service: upload validation

> **Done 2026-12-10, not yet committed** (branch `fix/upload-validation` in both repos). Deviations from the steps below:
> - The validator is called from `MediaController`, not `MediaService`, because `panpal-service/.claude/skills/api-design` says to validate at the controller before the service. Storage is still never reached for bad files.
> - No `media.upload.max-size-mb` property; the multipart limit is enough.
> - MockMvc skips the servlet multipart limit, so 413 is covered by a plain unit test of `GlobalExceptionHandler`, not a controller test.
> - The 1 MB bug was confirmed by config inspection (no `spring.servlet.multipart` anywhere), not by a live repro, which would need Auth0.
> - Frontend in the same change: GIF removed from `FILE_CONFIG`, and `MediaUploader` now shows the backend message for 400/413 instead of a generic error. No frontend tests added (`panpal-website` test skill: tests only when asked).

Currently `MediaService.uploadMedia` stores any file. The OpenAPI doc promises `400 Invalid file type or size`. Also, `application.yaml` has no `spring.servlet.multipart` limits, so Spring's **1 MB default** applies while the frontend allows **10 MB** (`panpal-website/src/modules/Dashboard/utils/constants.ts:22`). Uploads over 1 MB probably fail today with an unmapped `MaxUploadSizeExceededException`. **Reproduce this first.** If it is confirmed, it is a real bug and the most important fix in this phase.

1. `application.yaml`: add
   ```yaml
   spring.servlet.multipart.max-file-size: 10MB
   spring.servlet.multipart.max-request-size: 11MB
   ```
   and a custom `media.upload.max-size-mb: 10` if the validator needs it (YAGNI: the multipart limit may be enough; decide during implementation).
2. New `service/MediaUploadValidator.kt` (a `@Component`), called first in `MediaService.uploadMedia`, **before** `storageService.upload`:
   - reject empty files
   - allowlist of content types: `image/jpeg`, `image/png`, `image/webp` (GIF: see Open Questions)
   - magic-byte check of the first bytes (JPEG `FF D8 FF`, PNG `89 50 4E 47`, WEBP `RIFF....WEBP`). Don't trust the client's `Content-Type`.
   - throw `BadRequestException` with a user-safe message
3. `exception/GlobalExceptionHandler.kt`:
   - fix the `BadRequestException` fallback message (currently `"Entity not found"`)
   - add a handler for `MaxUploadSizeExceededException` → `413 Payload Too Large` with `ErrorResponse("File exceeds 10 MB limit")`
4. `rest/MediaController.kt`: add a `413` entry to the `@ApiResponses` on upload.
5. Tests in `MediaControllerTest` / `MediaServiceTest`, following the existing `MockMultipartFile` usage in `BaseTest`:
   - a valid PNG/JPEG returns 200 and a Kafka event is published (existing test path)
   - wrong content type → 400, storage not called, no event
   - spoofed type (`image/png` header, text body) → 400
   - empty file → 400
   - over the limit → 413

### Phase 4 — CI (both repos)

**panpal-service** `.github/workflows/ci.yml`:
- triggers: `push` to `develop`/`main`, and `pull_request`
- `ubuntu-latest` (Docker is preinstalled, which Testcontainers needs), `actions/setup-java` with Temurin 17, `gradle/actions/setup-gradle`
- `./gradlew build` (compile, test, jacoco)
- on failure: upload `panpal-service-ng/build/reports/tests` as an artifact
- no secrets needed: tests use `TestAiConfig`/`TestStorageConfig` stubs and an embedded Kafka. **Verify** that no test reads `GEMINI_API_KEY` or `STORAGE_*` from the environment.

**panpal-website** `.github/workflows/ci.yml`:
- same triggers; `actions/setup-node` with `node-version-file: .nvmrc` and npm cache
- `npm ci` → `npm run lint` → `npm run format:check` → `npm test` → `npm run build`
- `next build` may evaluate `src/lib/auth0/index.ts` and require the Auth0 env vars. Set **dummy, non-secret** values in the workflow `env:` (e.g. `AUTH0_DOMAIN: example.auth0.com`). If the build still fails without real values, mark the routes dynamic rather than adding real secrets to CI.

**Both:** add a CI status badge at the top of each README.

### Phase 5 — panpal-website: cleanup

1. Remove unused code (confirmed: there are no imports outside its own tests):
   - `src/lib/validator/` (including `__tests__/`)
   - `src/widgets/PasswordInput/`
2. After removal, grep for `zod`, `react-hook-form`, `@hookform/resolvers` and `src/widgets/Form`. Remove dependencies or widgets that become unused. Only remove what grep proves dead.
3. Remove the Next.js starter assets: `public/{next,vercel,globe,window,file}.svg` (no references in `src/`).
4. Optional: drop `image/gif` from `FILE_CONFIG` so the uploader matches the backend allowlist from Phase 3. Do this in the same PR as Phase 3 if GIF is dropped.

### Phase 6 — Docs, product alignment, demo media (all repos)

1. **Product description** (decision needed, see Open Question 1): update `stack.md`, the hub `README.md` "Features" list, and the intro lines of both service READMEs so they describe what the app actually returns (technique, safety, quality and next steps, plus a score). Remove "ingredient identification / nutritional context" unless it is implemented.
2. **Screenshots** (the user captures them): dashboard with an upload in progress, a completed analysis detail, the gallery with filters, and Kafka UI showing the topic and DLT. Save them to `panpal-hub/docs/media/` and copy the relevant ones to each repo's `docs/media/`.
3. **Demo video or GIF (60–90 s):** upload → pending → completed; then a bad model → DLT → *Failed* → *Re-analyze* → completed. Follow the existing demo script in `panpal-service/README.md`. GIF under ~10 MB in the repo; a longer video goes on YouTube or Loom and is linked.
4. **Hub README:** replace the two `<!-- TODO -->` blocks with the media; add a "Why this project is interesting" section (3–4 bullets) and a "Known trade-offs & next steps" section (outbox, presigned URLs, SSE, deployment).
5. **Frontend README:** add screenshots, a short architecture paragraph (BFF proxy, TanStack polling), and the test scripts (`npm test`, `npm run test:coverage`).

### Phase 7 — Release (manual; after Phases 2–6 are merged)

1. Create `main` from `develop` in each repo; set `main` as the GitHub default branch. Keep `develop` for ongoing work, matching `config.json` (`pr.default_base: develop`).
2. Tag `v1.0.0` and create GitHub releases with short notes (features, architecture highlights, link to the demo).

### Cross-repo

- **Upload contract**: both sides must agree on the allowed types (jpeg/png/webp, plus gif only if kept) and the **10 MB** limit. Frontend constants live in `panpal-website/src/modules/Dashboard/utils/constants.ts`; backend limits go in `application.yaml` and `MediaUploadValidator`. Changes ship together.
- **Error shape**: the backend returns `ErrorResponse { message }`. Verify that `panpal-website/src/lib/httpClient/helpers/get-route-fetch-error.ts` passes `message` and the **status (400/413)** through `src/app/api/media/upload/route.ts`, and that `MediaUploader` shows it. If not, that is a small frontend fix in the Phase 3 PR.
- No DTO or type changes.

## Verification

| Phase | Check |
|-------|-------|
| 1 | Hub links in both service READMEs resolve; `gh repo view` shows the description, topics and license |
| 2 | Stop the compose Postgres (`docker compose stop db`), then `./gradlew :panpal-service-ng:test` passes |
| 3 | New tests pass. Manual: upload a 5 MB JPEG → 200; a 12 MB file → 413 with a message shown in the UI; a renamed `.txt` → 400 |
| 4 | Both workflows green on a PR; a deliberately failing test turns CI red; badges render |
| 5 | `npm run lint`, `npm test` and `npm run build` pass; `grep -r validator src` is empty |
| 6 | READMEs render on GitHub with images; no remaining `TODO` in the hub README; descriptions match the app |
| 7 | `main` is the default branch on all 3 repos; `v1.0.0` release visible |

Final: a fresh clone of each repo, following only its README, runs tests successfully.

## Risks / Open Questions

1. **Product wording (decision needed).** The backend returns a `feedbackSafety` section and an `isDangerous` flag, but `stack.md` says "no food-safety, allergy, or medical claims". Options:
   - **(a)** keep the safety feedback and reword the rule to "safety tips are assistive, never authoritative", with a disclaimer in the UI. **Recommended**: the feature already exists and is a good talking point.
   - **(b)** remove or rename the safety section to match the current rule (cross-repo change: DTO, migration, UI).
2. **GIF support.** Gemini's documented image inputs are PNG, JPEG, WEBP, HEIC and HEIF. GIF is not listed (verify during implementation). Recommendation: drop GIF on both sides. **Applied in Phase 3.**
3. **The 1 MB multipart default bug** is a hypothesis until it is reproduced (Phase 3 step 0).
4. **Testcontainers artifact names for Boot 4 / Testcontainers 2.x.** Check them against the BOM; don't guess versions.
5. **`next build` in CI without real Auth0 env.** It may need dummy env values or dynamic rendering (Phase 4).
6. **Publishing is irreversible in practice.** Pages can be cached or forked. Complete the secret scan in Phase 1 before the hub goes public.
