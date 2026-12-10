---
date: 2026-11-29
topic: Kafka integration — current state and implementation guide
status: complete
---

# Research: Kafka Integration in PanPal

## Question

What already exists in `panpal-service` and `panpal-website` that relates to Kafka, and what is a step-by-step path to a Kafka integration that is meaningful (not a toy) and portfolio-worthy?

A good answer: (1) inventory of what's there, (2) problems in the current spike, (3) a real use case in the existing domain, (4) an ordered, phased guide.

## Findings

### 1. A Kafka spike already exists in `panpal-service` (uncommitted)

`git status` in `panpal-service` shows uncommitted Kafka work:

| File | State | What it does |
|------|-------|--------------|
| `docker-compose.yml` | modified | Adds `apache/kafka:3.9.0` single-node KRaft broker; host `9092` → container `9094` (EXTERNAL listener); app gets `SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:9092` |
| `panpal-service-ng/build.gradle.kts:57,63` | modified | Adds `org.springframework.kafka:spring-kafka` and `spring-kafka-test` |
| `panpal-service-ng/src/main/kotlin/config/KafkaConfig.kt` | untracked | Manually defines `ProducerFactory`, `KafkaTemplate`, `ConsumerFactory`, listener factory (all `String`/`String`), and topic `test.events` |
| `panpal-service-ng/src/main/kotlin/config/config/KafkaConfig.kt` | staged-add, then deleted on disk (`AD`) | Old location of the same file — index is stale |
| `.../service/kafka/KafkaProducerService.kt` | staged | Sends a string to `test.events`, logs partition/offset |
| `.../service/kafka/KafkaConsumerService.kt` | staged | `@KafkaListener` on `test.events`, logs the message |
| `.../rest/KafkaTestController.kt` | staged | `POST /kafka-test` → produce message |
| `.../config/SecurityConfig.kt:74` | modified | `/kafka-test` added to `permitAll()` |
| `.../resources/application.yaml:31-41` | modified | `spring.kafka.*` bootstrap, group id, String (de)serializers |
| `.../test/resources/application.yml` | modified | Adds top-level `kafka:` and `autoconfigure.exclude` blocks |

So: **hello-world round trip works conceptually; nothing in the domain uses Kafka yet.**

### 2. The real async seam: AI analysis is done with `@Async`

This is the natural place for Kafka.

- `MediaService.uploadMedia()` (`service/MediaService.kt:33-46`): upload to B2 → save `MediaEntity` (status `PENDING`) → `chefService.cookFeedback(entity.id!!)`.
- `MediaService.reanalyzeMedia()` (`MediaService.kt:48-64`): reset to `PENDING`, clear feedback → `chefService.cookFeedback(...)`.
- `ChefService.cookFeedback()` (`service/ChefService.kt:20-56`): `@Async` (enabled by `@EnableAsync` in `PanpalServiceApplication.kt`), loads entity, calls `CookingAnalysisService.analyzeImage(url).block()` (Gemini), writes `COMPLETED` or `FAILED`.
- Status enum: `panpal-contract-ng/.../dto/ProcessingStatusType.kt` → `PENDING, COMPLETED, FAILED`.

Weaknesses of the current `@Async` approach (these are exactly what Kafka fixes — good portfolio narrative):

1. **Lost work on restart.** In-memory executor; if the app dies mid-analysis, the media stays `PENDING` forever. No recovery.
2. **No retries.** One Gemini failure (429, timeout) → `FAILED` immediately (`ChefService.kt:50-53`).
3. **Race with the transaction.** `uploadMedia` isn't `@Transactional`, so today it's OK, but the pattern "save then fire async" has no guarantee the async task sees committed data.
4. **No backpressure / no scaling.** Burst of uploads = burst of concurrent Gemini calls on the default executor.
5. **No observability.** No record of what was requested vs. processed.

### 3. Frontend (`panpal-website`) — no Kafka, no changes required

- Polls the list every 5s while any item is `PENDING`: `src/hooks/queriesMutations/media/use-media-queries.ts:20-26`.
- Renders status via `src/widgets/StatusBadge/StatusBadge.tsx`, `MediaCard`, `GalleryCard`, `AnalysisDetailView`.
- Proxy routes: `src/app/api/media/{route.ts, upload, [id], [id]/analyze}`.

The browser must **never** talk to Kafka directly. As long as the backend keeps the `PENDING → COMPLETED/FAILED` contract, the frontend works unchanged. Optional later: replace polling with SSE fed by a Kafka consumer (see Phase 6).

### 4. Problems in the current spike

| # | Problem | Evidence | Fix |
|---|---------|----------|-----|
| P1 | **Committed credentials.** Test config contains what looks like a real Backblaze B2 key ID and secret as defaults | `panpal-service-ng/src/test/resources/application.yml:35-36` (tracked in git since commit `30afe4f`) | **Rotate the B2 key in Backblaze now**, then replace defaults with dummy values. It is in git history — rotating is the only real fix. |
| P2 | Unauthenticated write endpoint | `SecurityConfig.kt:74` permits `/kafka-test` | Delete `KafkaTestController` + the permitAll before merging |
| P3 | Config defined twice | `KafkaConfig.kt` builds factories by hand **and** `application.yaml:31-41` sets `spring.kafka.*` | Pick one (see P4) |
| P4 | Spring Boot 4 auto-config likely not on classpath | Boot 4 split auto-config into per-technology modules; build uses bare `spring-kafka` instead of a Boot starter (compare `spring-boot-starter-flyway` at `build.gradle.kts:41`). No `spring-boot-kafka` artifact is in the local Gradle cache. That would mean `spring.kafka.*` in YAML is ignored and explains why manual `KafkaConfig` was needed. **Unverified — confirm with `./gradlew :panpal-service-ng:dependencies`.** | Switch to `org.springframework.boot:spring-boot-starter-kafka`, delete manual factory beans, keep only topic beans |
| P5 | Test config keys are wrong | `kafka:` and `autoconfigure:` at top level in test `application.yml:44-50` — should be `spring.kafka.listener.auto-startup` and `spring.autoconfigure.exclude`. Also the manual `KafkaConfig` creates beans regardless of auto-config exclusion, and the Boot 4 auto-config class package changed | Use `@EmbeddedKafka` (from `spring-kafka-test`, already added) or Testcontainers in tests instead of excluding |
| P6 | Stale git index | `config/config/KafkaConfig.kt` shows `AD` | `git rm --cached` that path before committing |
| P7 | Broker data not persisted | `kafka_data` volume declared but not mounted; `KAFKA_LOG_DIRS=/tmp/...` | Mount `kafka_data:/var/lib/kafka/data` and point log dirs there |
| P8 | Auto topic creation on | `KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true"` | Set `false`; declare topics explicitly via `NewTopic` beans (already the pattern used) |

### 5. Workflow guardrails that currently forbid Kafka

The service repo's own AI rules say not to introduce Kafka:

- `panpal-service/.claude/agents/software-architect.md:15`
- `panpal-service/.claude/commands/plan.md:148`
- `panpal-service/.claude/skills/project-structure/SKILL.md:61`
- `panpal-service/.agents/rules/codex.md:25`

Meanwhile hub `stack.md` already lists Kafka 3.9.0 as shared infra. Inconsistent. Once you decide to do this, record a decision in `docs/decisions/` and update those four files, otherwise the architect agent will (correctly) push back during `/plan`.

## Options

**A. Event-driven AI analysis pipeline (recommended)** — replace `@Async ChefService` with Kafka topics. Real problem, real fixes (durability, retries, DLT, scaling). Strong interview story.

**B. Domain events / audit log only** — publish `MediaUploaded`, `MediaDeleted` etc. to a topic; consumer just logs or writes an audit table. Easy, but nothing depends on it — reads as "Kafka for Kafka's sake."

**C. Keep the test endpoint, add more toy topics.** Not portfolio-worthy. Skip.

## Recommendation

Go with **Option A**, built in phases. Each phase is a shippable commit/PR.

### Target design

```
POST /media/upload ──► MediaService
                         │ save MediaEntity(status=PENDING)
                         │ after commit ──► topic: media.analysis.requested   (key = mediaId)
                         ▼
               AnalysisRequestConsumer (@KafkaListener, group panpal-analysis)
                         │ idempotency check (still PENDING?)
                         │ CookingAnalysisService.analyzeImage()  ── Gemini
                         │ update entity COMPLETED / FAILED
                         ├──► topic: media.analysis.completed
                         └──► on repeated failure: media.analysis.requested.DLT
```

Event payloads (put DTOs in `panpal-contract-ng`, e.g. `dto/event/`):

```kotlin
data class AnalysisRequestedEvent(
    val eventId: UUID,
    val mediaId: UUID,
    val requestedBy: String,
    val reason: String,      // "UPLOAD" | "REANALYZE"
    val occurredAt: Instant,
)
data class AnalysisCompletedEvent(
    val eventId: UUID,
    val mediaId: UUID,
    val status: ProcessingStatusType,
    val score: Int?,
    val occurredAt: Instant,
)
```

Key = `mediaId` → all events for one media land on one partition → ordered per media.

### Phased guide

**Phase 0 — Cleanup & decision (do first)**
1. Rotate the B2 key (P1). Replace test defaults with dummies.
2. Write `docs/decisions/0001-kafka-for-analysis-pipeline.md` in the hub (what, why, alternatives rejected: `@Async`, DB polling queue, RabbitMQ).
3. Update the 4 service-repo rule files (Finding 5).
4. Fix the git index (P6), fix compose volume + disable auto-create (P7, P8).

**Phase 1 — Proper Spring Boot 4 setup**
1. Verify P4 (`./gradlew :panpal-service-ng:dependencies | grep -i kafka`). If confirmed, swap to `spring-boot-starter-kafka` (+ `spring-boot-starter-kafka-test` if available) and delete the manual factory beans in `KafkaConfig.kt`; keep only `NewTopic` beans.
2. JSON values: simplest and version-safe is keep `StringSerializer` and serialize with the app's `ObjectMapper` yourself. (Spring Kafka 4 / Jackson 3 changed the JSON serializer classes — check docs before using them.)
3. Delete `KafkaTestController`, the `permitAll`, and `test.events`.

**Phase 2 — Producer: publish analysis requests**
1. Create `AnalysisEventPublisher` in `service/kafka/`.
2. In `MediaService.uploadMedia` and `reanalyzeMedia`, replace `chefService.cookFeedback(id)` with publishing `AnalysisRequestedEvent`.
3. Publish **after DB commit**: mark the methods `@Transactional` and publish from a `@TransactionalEventListener(phase = AFTER_COMMIT)` (Spring `ApplicationEventPublisher` → Kafka). Prevents the consumer seeing an uncommitted row.
4. Producer config: `acks=all`, `enable.idempotence=true`.

**Phase 3 — Consumer: move ChefService logic**
1. `AnalysisRequestConsumer` with `@KafkaListener(topics = ["media.analysis.requested"], groupId = "panpal-analysis")`.
2. Move body of `ChefService.cookFeedback` there. Remove `@Async` (and `@EnableAsync` if nothing else uses it).
3. **Idempotency:** skip if entity not `PENDING` or deleted. Kafka is at-least-once; duplicates will happen.
4. Publish `AnalysisCompletedEvent` at the end.

**Phase 4 — Reliability (the portfolio highlight)**
1. `DefaultErrorHandler` with `ExponentialBackOff` (e.g. 3 attempts) for transient Gemini errors (429/5xx/timeout).
2. `DeadLetterPublishingRecoverer` → `media.analysis.requested.DLT`. Only mark `FAILED` when the message hits the DLT.
3. Classify non-retryable exceptions (bad image, parse error) so they skip retries.
4. Optional: `@RetryableTopic` instead (non-blocking retries via retry topics) — nice talking point.
5. Recovery job: a scheduled task that re-publishes media stuck in `PENDING` for > N minutes (covers the "event lost between commit and publish" gap). Mention the **Transactional Outbox** pattern as the fully-correct alternative — implementing it is an excellent stretch goal.

**Phase 5 — Tests**
1. Unit test consumer with mocked `CookingAnalysisService` (success, retryable failure, non-retryable failure, duplicate).
2. Integration test with `@EmbeddedKafka` (dependency already present) or Testcontainers Kafka: upload → event → consumer → `COMPLETED`.
3. Fix test config (P5).

**Phase 6 — Optional, cross-repo (only if you want a UI payoff)**
- Backend: consume `media.analysis.completed` and push to the user via **SSE** endpoint `GET /media/events`.
- Frontend: Next.js proxy route streaming SSE + `EventSource` hook that invalidates the TanStack Query cache, replacing the 5s `refetchInterval` in `use-media-queries.ts`.
- Requires a hub decision record for the SSE contract. Polling works fine without it — YAGNI unless you want the demo.

**Phase 7 — Portfolio polish**
- Add **Kafka UI** (`provectuslabs/kafka-ui` or `redpanda-data/console`) to `docker-compose.yml` so reviewers can see topics/messages.
- README section: architecture diagram (above), "why Kafka vs @Async," failure-handling story, how to run.
- Metrics: Actuator + Micrometer Kafka metrics (consumer lag) if time permits.

### Suggested next step

Run `/feature` in the hub for "event-driven AI analysis pipeline" (backend-only, frontend unaffected), then `/plan` — the architect gate will need the Phase 0 decision record first.

## Sources

- `panpal-service/docker-compose.yml`
- `panpal-service/panpal-service-ng/build.gradle.kts:38-63`
- `panpal-service/panpal-service-ng/src/main/kotlin/config/KafkaConfig.kt`
- `panpal-service/panpal-service-ng/src/main/kotlin/config/SecurityConfig.kt:74`
- `panpal-service/panpal-service-ng/src/main/kotlin/service/kafka/KafkaProducerService.kt`, `KafkaConsumerService.kt`
- `panpal-service/panpal-service-ng/src/main/kotlin/rest/KafkaTestController.kt`
- `panpal-service/panpal-service-ng/src/main/kotlin/service/MediaService.kt:33-64`
- `panpal-service/panpal-service-ng/src/main/kotlin/service/ChefService.kt:20-56`
- `panpal-service/panpal-service-ng/src/main/kotlin/PanpalServiceApplication.kt`
- `panpal-service/panpal-contract-ng/src/main/kotlin/dto/ProcessingStatusType.kt`
- `panpal-service/panpal-service-ng/src/main/resources/application.yaml:31-41`
- `panpal-service/panpal-service-ng/src/test/resources/application.yml:35-50`
- `panpal-website/src/hooks/queriesMutations/media/use-media-queries.ts:16-27`
- `panpal-hub/stack.md` (Shared Infrastructure)
- Spring Boot 4 modular auto-configuration and Spring Kafka 4 serializer changes: from general knowledge, **not verified against docs in this session** — confirm before Phase 1.
