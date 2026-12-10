---
id: FEAT-001
date: 2026-11-29
status: draft
repos: [panpal-service]
---

# Event-Driven AI Analysis Pipeline (Kafka)

Background research: `docs/research/2026-11-29-kafka-integration.md`.

## Problem

When a user uploads a dish photo (or clicks "re-analyze"), the backend runs Gemini analysis in an in-memory `@Async` task (`ChefService.cookFeedback`, called from `MediaService.uploadMedia` / `reanalyzeMedia`). From the user's point of view this causes:

1. **Stuck uploads.** If the service restarts mid-analysis, the media stays `PENDING` forever. The frontend keeps polling and the user never gets feedback.
2. **Avoidable failures.** A single transient Gemini error (rate limit, timeout) marks the media `FAILED` immediately. The user has to notice and click re-analyze manually.
3. **No load control.** A burst of uploads fires the same number of concurrent Gemini calls, which makes rate-limit failures more likely.

Portfolio angle: this is a real reliability problem with a measurable before/after, not "Kafka for Kafka's sake."

## Solution (YAGNI-filtered)

Replace the `@Async` hand-off with a Kafka topic. Uploads publish an "analysis requested" event. A Kafka consumer performs the analysis, retries transient failures, and sends permanently failing messages to a dead-letter topic. A small sweeper re-publishes media stuck in `PENDING`.

### Kept (survived the YAGNI challenge)

| Capability | Why it's needed now |
|------------|---------------------|
| `media.analysis.requested` topic + producer | Core of the feature. Survives restarts. |
| Consumer that replaces `ChefService.cookFeedback` | Core of the feature |
| Idempotent consumer (skip if not `PENDING` or deleted) | Kafka delivers at least once, so duplicates *will* happen |
| Publish only after DB commit | Without it the consumer can race an uncommitted row |
| Retry with backoff + dead-letter topic | Fixes problem #2 directly |
| Stuck-`PENDING` sweeper (scheduled) | Cheap safety net for problem #1 (event lost between commit and publish). Uses the existing `@EnableScheduling` |
| Bounded consumer concurrency | Fixes problem #3 |
| Integration test with embedded Kafka | Proves it works; `spring-kafka-test` already added |
| Kafka UI in docker-compose + README section | Small, high portfolio value: reviewers can *see* the topics |

### Cut or deferred

| Capability | Decision | Reason |
|------------|----------|--------|
| `media.analysis.completed` topic | **Deferred** | No consumer needs it yet. Add it when SSE (below) or another consumer exists. |
| Real-time push to the browser (SSE/WebSocket) | **Deferred** → future FEAT | Polling every 5s already works (`use-media-queries.ts:20`) |
| Transactional outbox | **Deferred** (stretch) | The sweeper covers the same gap well enough for current scale |
| `@RetryableTopic` non-blocking retries | **Deferred** | Blocking retry + DLT is simpler and enough for now |
| Avro / Schema Registry | **Cut** | JSON with a version field is enough for a single producer and consumer |
| Multi-broker cluster, Kafka auth/TLS | **Cut** | Deployment environment is still TBD in `stack.md` |
| Consumer-lag metrics/dashboards | **Deferred** | Nice to have; Kafka UI already shows lag |

## Repo Impact

### panpal-service

- **Build / infra**
  - Use the Spring Boot 4 Kafka starter instead of bare `spring-kafka` (verify first; see research P4).
  - docker-compose: mount the declared `kafka_data` volume, turn off topic auto-creation, add a Kafka UI service.
- **Config**
  - One source of Kafka config: `spring.kafka.*` in `application.yaml`. The manual factory beans go away.
  - Topic declarations: `media.analysis.requested` and `media.analysis.requested.DLT`.
  - Producer: `acks=all`, idempotence on.
  - Consumer: manual or record-level ack after DB write, bounded concurrency.
  - New properties: retry attempts, backoff, stuck-`PENDING` threshold, consumer concurrency.
- **New components** (in `service/kafka/`)
  - Analysis event publisher.
  - Analysis request consumer.
  - Error-handler / DLT configuration.
  - Stuck-`PENDING` sweeper.
- **Changed components**
  - `MediaService.uploadMedia` / `reanalyzeMedia`: become transactional and publish the event after commit, instead of calling `ChefService`.
  - `ChefService`: its analysis logic moves into the consumer. Remove the class, or keep it as a plain (non-`@Async`) collaborator the consumer calls. The plan decides which.
  - `@EnableAsync`: remove it if nothing else uses it.
- **Removed**
  - `KafkaTestController`, the `/kafka-test` permitAll in `SecurityConfig`, and the `test.events` topic and its producer/consumer.
- **Schema**
  - No new tables needed. *Optional:* an `analysis_attempts` or `last_requested_at` column on `media` if the sweeper needs it. `updated_at` probably suffices; the plan decides.
- **Tests**
  - Fix the test config (research P5).
  - Unit tests for the consumer.
  - One `@EmbeddedKafka` end-to-end test.
- **AI workflow rules**
  - Remove the "do not invent Kafka" lines from:
    - `.claude/agents/software-architect.md:15`
    - `.claude/commands/plan.md:148`
    - `.claude/skills/project-structure/SKILL.md:61`
    - `.agents/rules/codex.md:25`

### panpal-website

**No changes.** The REST contract and the `PENDING → COMPLETED | FAILED` lifecycle stay identical. Existing polling keeps working.

Cross-repo awareness: if the deferred SSE feature is picked up later, it touches both repos and needs its own FEAT plus a decision record.

### Cross-repo contracts

- **Unchanged:** `MediaResponse`, `ProcessingStatusType`, every `/media/*` endpoint and status code.
- **New, backend-internal:** the event DTO `AnalysisRequestedEvent` in `panpal-contract-ng` (e.g. `dto/event/`). Fields:

| Field | Type | Purpose |
|-------|------|---------|
| `eventId` | UUID | Dedup / tracing |
| `schemaVersion` | Int | Forward-compatible evolution |
| `mediaId` | UUID | Also the **message key**, so one media maps to one partition and its events stay ordered |
| `requestedBy` | String (Auth0 id) | Audit |
| `reason` | `UPLOAD` \| `REANALYZE` \| `RECOVERY` | Shows the sweeper's work in Kafka UI |
| `occurredAt` | Instant | Tracing |

- **Decision record required before `/plan`:** `docs/decisions/0001-kafka-for-analysis-pipeline.md`. It covers:
  - why Kafka over the alternatives: `@Async`, a DB-polling queue, RabbitMQ
  - topic naming convention
  - at-least-once delivery plus idempotent consumers
  - JSON event format with `schemaVersion`

## Definition of Done

**Behavior**
- [ ] Upload → media `PENDING` → Kafka event → consumer → `COMPLETED`, with no `@Async` involved.
- [ ] Re-analyze follows the same path with `reason=REANALYZE`.
- [ ] Kill the app mid-analysis and restart it: the media still reaches `COMPLETED` or `FAILED`, never stuck `PENDING` longer than the sweeper threshold.
- [ ] A transient Gemini failure is retried (configurable attempts, exponential backoff) before the media is marked `FAILED`.
- [ ] Non-retryable errors (unparseable AI response, missing file) skip the retries.
- [ ] Messages that exhaust their retries land in `media.analysis.requested.DLT`, and the media is marked `FAILED`.
- [ ] Duplicate delivery of the same event does not call Gemini twice for a media that has already finished.
- [ ] Deleted media (`deletedAt != null`) are skipped by the consumer.

**Code and config**
- [ ] Kafka config lives in one place (YAML via the Boot starter); no duplicate factory beans.
- [ ] Test endpoint, `permitAll` entry and `test.events` topic are removed.
- [ ] Topic auto-creation is off; topics are declared explicitly.

**Tests**
- [ ] Unit tests: success, retryable failure, non-retryable failure, duplicate event, deleted media.
- [ ] Integration test with `@EmbeddedKafka` covers upload → `COMPLETED`.
- [ ] `./gradlew build` passes with no Kafka broker running.

**Infra, docs and process**
- [ ] `docker compose up` starts the app, Postgres, Kafka and Kafka UI; topics are visible in the UI.
- [ ] The README has an architecture diagram, a "why Kafka vs @Async" section, a failure-handling section, and run instructions.
- [ ] Decision record 0001 is written; the service repo's AI rules are updated.
- [ ] The frontend works unchanged (manual smoke test: upload → card flips from Pending to Completed).

## Non-goals

- Real-time UI updates (SSE/WebSocket): future feature.
- Any change to `panpal-website`.
- A `media.analysis.completed` topic or other downstream consumers.
- Transactional outbox, `@RetryableTopic`, Avro or Schema Registry.
- Production Kafka deployment, security or multi-broker setup (blocked on the deployment TBD in `stack.md`).
- Switching AI providers (separate TBD).

## Prerequisites (outside this feature, but blocking)

1. **Rotate the Backblaze B2 key** committed in `panpal-service-ng/src/test/resources/application.yml:35-36`, then replace it with dummy values.
2. Clean up the stale git index entry `config/config/KafkaConfig.kt` (status `AD`).

## Story Breakdown

Each story is roughly one commit or PR in `panpal-service`. Do them in order; every story leaves the app runnable.

### S0 — Decision and guardrails *(hub + service rules)*

1. Write `docs/decisions/0001-kafka-for-analysis-pipeline.md` in the hub.
2. Update the 4 service-repo AI rule files to allow Kafka for the analysis pipeline only.
3. Confirm `stack.md` (hub and service) lists Kafka. The hub already does.

**Done when:** the `/plan` architect gate passes without a Kafka objection.

### S1 — Clean up the spike and set up the foundation

1. Run `./gradlew :panpal-service-ng:dependencies` and check whether the Boot Kafka auto-config module is present.
2. Switch to the Boot Kafka starter and test starter (or keep manual config if the starter isn't available, and document why).
3. Delete the manual producer/consumer factory beans; move all settings to `spring.kafka.*`.
4. Delete `KafkaTestController`, the `/kafka-test` permitAll, the `test.events` topic and the test producer/consumer services.
5. Fix the test `application.yml`: correct the `spring.*` keys, and make the build pass without a broker.
6. docker-compose:
   - mount `kafka_data`
   - set a persistent log dir
   - `KAFKA_AUTO_CREATE_TOPICS_ENABLE=false`
   - add the Kafka UI service

**Done when:** `./gradlew build` is green and `docker compose up` shows an empty cluster in Kafka UI.

### S2 — Event contract and topics

1. Add `AnalysisRequestedEvent` (and the `reason` enum) to `panpal-contract-ng`.
2. Declare the topics `media.analysis.requested` (3 partitions is enough to demo parallelism) and `.DLT`.
3. Pick the JSON serialization approach. Version-safe option: `String` serializer plus the app's `ObjectMapper`.

**Done when:** both topics appear in Kafka UI on startup.

### S3 — Producer: publish after commit

1. Create the analysis event publisher (key = mediaId).
2. Make `uploadMedia` / `reanalyzeMedia` transactional. Raise a Spring application event inside the transaction, and publish to Kafka from an `AFTER_COMMIT` transactional listener.
3. Set producer `acks=all` and idempotence on.
4. **Temporarily keep** the `ChefService` call as well, so behavior doesn't regress mid-feature. Alternatively, merge S3 and S4 together.

**Done when:** uploading a photo produces a visible message in Kafka UI.

### S4 — Consumer replaces @Async

1. Create a listener on `media.analysis.requested` with group `panpal-analysis`.
2. Move the analysis logic out of `ChefService.cookFeedback`.
3. Idempotency guard: load the entity and skip if it is missing, deleted, or not `PENDING`.
4. Acknowledge only after the DB save.
5. Remove the direct `ChefService` call from `MediaService`; drop `@Async` (and `@EnableAsync` if unused).
6. Set consumer concurrency from a property, e.g. 2.

**Done when:** upload → `COMPLETED` through Kafka only; the frontend card updates as before.

### S5 — Retries and dead-letter topic

1. Configure the container error handler: exponential backoff, N attempts.
2. Add a dead-letter recoverer that publishes to `.DLT` and marks the media `FAILED` with a user-safe message. Don't leak raw exception text, which `ChefService.kt:52` currently does.
3. Mark non-retryable exceptions (parse errors, missing entity, bad input).
4. Make the retry count and backoff configurable in YAML.

**Done when:** simulating a Gemini 429 (e.g. a bad API key, or a toggle in a dev profile) shows the retries in the logs, then a message in the DLT, then `FAILED` in the UI.

### S6 — Stuck-PENDING sweeper

1. Add a scheduled job: find media that are `PENDING`, not deleted, and have `updated_at` older than the threshold (property, e.g. 10 min).
2. Re-publish each with `reason=RECOVERY`, and bump `updated_at` so it isn't re-sent every tick.
3. Log the count of recovered items.

**Done when:** manually setting a row to `PENDING` with an old timestamp leads to a recovery event and then completion.

### S7 — Tests

1. Unit tests for the consumer, covering the 5 cases in the Definition of Done.
2. `@EmbeddedKafka` integration test with Gemini mocked: upload, then wait until `COMPLETED`.
3. Optional: a test where the error handler routes to the DLT.

**Done when:** `./gradlew test` is green locally with no broker.

### S8 — Portfolio polish

1. README:
   - architecture diagram (upload → topic → consumer → Gemini → DB; retries → DLT; sweeper loop)
   - "Why Kafka instead of @Async": the 3 problems
   - how failures are handled
   - how to run and what to look at in Kafka UI
2. Short demo script: upload, watch the topic, kill the app, restart, watch recovery.
3. Optional: a GIF or screenshots of Kafka UI.

**Done when:** a reviewer can clone the repo, run `docker compose up`, and see the pipeline work in under 5 minutes.

## Next Step

`/plan FEAT-001`. The architect gate needs S0's decision record, so write that first (or let `/plan` do it in Phase 0).
