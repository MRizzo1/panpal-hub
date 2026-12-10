---
id: PLAN-001
date: 2026-11-29
feature: FEAT-001
status: approved
repos: [panpal-service]
---

# Plan: Event-Driven AI Analysis Pipeline (Kafka)

## Context

Replace the `@Async` analysis hand-off in `ChefService` with a Kafka-backed pipeline. Uploads and re-analyze requests publish an event; a consumer performs the Gemini analysis with retries; a dead-letter topic catches permanent failures; a sweeper recovers stuck items. Frontend unchanged.

Feature spec: `docs/features/FEAT-001-event-driven-ai-analysis.md`
Research: `docs/research/2026-11-29-kafka-integration.md`

## Architect Gate Notes

Approved with conditions. No `stack.md` TBDs block FEAT-001. Three design corrections from the gate are incorporated below (marked **[AG]**).

## Implementation Corrections (2026-11-29, found at /implement start)

These **supersede** the matching snippets in the phases below.

| # | Phase | Problem in original plan | Correction |
|---|-------|--------------------------|------------|
| C1 | 3.2 | `uploadMedia` → `saveNewMedia` is self-invocation, so the `@Transactional` proxy is bypassed, no transaction exists, and the `AFTER_COMMIT` listener silently drops the event | Wrap save + `publishEvent` in a `TransactionTemplate.execute {}` inside `uploadMedia`. The B2 upload stays outside the transaction. |
| C2 | 4.2 / 5.2 | Custom `kafka.consumer.analysis.max-poll-interval-ms` key isn't wired to Kafka | Use `spring.kafka.consumer.properties.max.poll.interval.ms` and set `spring.kafka.consumer.max-poll-records: 1` so poll-interval math is per record |
| C3 | 4.1 | Gemini `WebClient` has no timeout; the timing math assumed 30s | Consumer calls `.block(Duration)` with `analysis.gemini-timeout-seconds` (default 30) |
| C4 | 1.4 / 7 | Excluding `KafkaAutoConfiguration` in tests breaks the error-handler factory bean and the upload producer path; `test-automation` skill forbids polling waits | `@EmbeddedKafka` on `BaseTest`, `spring.kafka.bootstrap-servers=${spring.embedded.kafka.brokers}`, `spring.kafka.listener.auto-startup=false`. Consumer tested by direct `consume()` call; producer verified via `KafkaTestUtils.getSingleRecord` |
| C5 | 4.1 | Optional `PROCESSING` status would change the frontend's `ProcessingStatusType` (cross-repo) | Dropped (YAGNI). Read-then-skip guard only. |
| C6 | 6.2 | `@Query` string SQL; `data-layer` skill prefers derived names | `findAllByStatusAndDeletedAtIsNullAndUpdatedAtBefore` |
| C7 | 0.2 | `service-layer` and `panpal-backend` skills and the `stack.md` AI line also describe `@Async ChefService` | Update those too (plus `test-automation`) |
| C8 | 5.2 | `ExponentialBackOff(maxElapsedTime=120s)` counts only sleep time, so worst case ≈ 126s + 7 × 30s ≈ 336s, not 156s | `ExponentialBackOffWithMaxRetries(3)`: 2s → 4s → 8s, worst case ≈ 134s |
| C9 | 5.1 | Manual listener factory isn't needed | Boot 4 applies any `CommonErrorHandler` bean to its auto-configured factory (checked in the `spring-boot-kafka` jar). Only a `DefaultErrorHandler` bean is defined. |
| C10 | 6.1 | Sweeper published inside its own transaction; Hibernate full-row update at commit could overwrite a consumer's `COMPLETED` | Sweeper raises `AnalysisRequestedSpringEvent`, so it goes through the same `AFTER_COMMIT` path. Batch capped at 100. |
| C11 | 7 | `consumeFromAnEmbeddedTopic` needs the topics declared, and the shared broker replays older records | Topics listed on `@EmbeddedKafka`; helper uses `seekToEnd = true` and resolves positions eagerly |

## Implementation Status (2026-11-29)

All phases 0–8 are implemented on `panpal-service` branch `feat/kafka-analysis-pipeline`, **uncommitted**.

- `./gradlew :panpal-service-ng:test`: 43/43 passed. That includes 13 new Kafka tests, all against `@EmbeddedKafka`.
- Live smoke test against the docker broker:
  - topics created (3 partitions, plus a 1-partition DLT)
  - 2 consumers joined group `panpal-analysis`
  - an event for a missing media was skipped
  - an invalid payload went straight to the DLT (non-retryable)
  - lag 0
- Not exercised live: a real authenticated upload through Gemini. That needs an Auth0 login; it's the README demo script, step 3.

## Implementation

All work is in `panpal-service`. Each phase leaves the app runnable and the build green.

---

### Phase 0 — Decision record and guardrails

**Goal:** unblock the architect gate and clean up the spike.

#### 0.1 Write hub decision record

Create `docs/decisions/0001-kafka-for-analysis-pipeline.md` in this hub repo:

```
- Decision: Use Kafka for the AI analysis pipeline
- Alternatives rejected: @Async (no durability, no retries), DB-polling queue
  (adds polling load, still needs scheduled job), RabbitMQ (no existing infra,
  Kafka already in docker-compose and stack.md)
- Delivery: at-least-once with idempotent consumers
- Serialization: JSON via StringSerializer + app ObjectMapper (Jackson 3 safe)
- Topic naming: media.analysis.requested, media.analysis.requested.DLT
```

#### 0.2 Update service-repo AI rules

Scope the "do not invent Kafka" lines in these 4 files to allow it for the analysis pipeline:

| File | Line | Change |
|------|------|--------|
| `.claude/agents/software-architect.md` | 15 | "Do not introduce Kafka **except for the analysis pipeline (FEAT-001)**" |
| `.claude/commands/plan.md` | 148 | Same scoping |
| `.claude/skills/project-structure/SKILL.md` | 61 | Same scoping |
| `.agents/rules/codex.md` | 25 | Same scoping |

#### 0.3 Update service `stack.md`

- Add Kafka 3.9.0 to the stack table (the hub already lists it).
- Update the Decisions section: replace "Gemini via WebClient + `@Async` orchestration" with "Gemini via WebClient, Kafka-driven orchestration (FEAT-001)".

#### 0.4 Clean up the spike's git state

```bash
cd panpal-service
git rm --cached panpal-service-ng/src/main/kotlin/config/config/KafkaConfig.kt
```

This fixes the stale `AD` index entry. The file is already deleted on disk.

#### 0.5 Fix docker-compose

In `docker-compose.yml`:

1. Mount the volume: add `volumes: - kafka_data:/var/lib/kafka/data` to the `kafka` service and set `KAFKA_LOG_DIRS: /var/lib/kafka/data`.
2. `KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"`.
3. Add Kafka UI service:

```yaml
  kafka-ui:
    image: provectuslabs/kafka-ui:v0.7.2
    container_name: panpal-kafka-ui
    ports:
      - "9080:8080"
    environment:
      DYNAMIC_CONFIG_ENABLED: "true"
      KAFKA_CLUSTERS_0_NAME: panpal-local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    depends_on:
      - kafka
    restart: unless-stopped
```

#### Verification

- `docker compose up -d` starts all services; Kafka UI at `localhost:9080` shows an empty cluster.
- Decision record exists. Service rules no longer reject Kafka for FEAT-001.

---

### Phase 1 — Spring Boot 4 Kafka setup

**Goal:** one clean source of Kafka config, no test endpoints.

#### 1.1 Confirm the Boot starter

```bash
./gradlew :panpal-service-ng:dependencies | grep -i kafka
```

If `spring-boot-starter-kafka` resolves through the BOM, switch from bare `spring-kafka`:

```kotlin
// build.gradle.kts
implementation("org.springframework.boot:spring-boot-starter-kafka")
// remove: implementation("org.springframework.kafka:spring-kafka")
```

If Boot 4 does not ship a starter (verify!), keep the manual dependency and document why in a code comment. Either way, `spring-kafka-test` stays for `@EmbeddedKafka`.

#### 1.2 Delete manual factory beans

Remove the `producerFactory`, `kafkaTemplate`, `consumerFactory`, and `kafkaListenerContainerFactory` beans from `KafkaConfig.kt`. Keep only:

```kotlin
@Configuration
class KafkaConfig {
    companion object {
        const val ANALYSIS_REQUESTED_TOPIC = "media.analysis.requested"
        const val ANALYSIS_REQUESTED_DLT = "media.analysis.requested.DLT"
    }

    @Bean
    fun analysisRequestedTopic(): NewTopic =
        TopicBuilder.name(ANALYSIS_REQUESTED_TOPIC)
            .partitions(3)
            .replicas(1)
            .build()

    @Bean
    fun analysisRequestedDlt(): NewTopic =
        TopicBuilder.name(ANALYSIS_REQUESTED_DLT)
            .partitions(1)
            .replicas(1)
            .build()
}
```

The Boot auto-config creates the template and consumer factory from `spring.kafka.*` in YAML.

#### 1.3 Delete test infrastructure

Remove:
- `KafkaTestController.kt`
- `KafkaProducerService.kt` (the test one, sending to `test.events`)
- `KafkaConsumerService.kt` (the test one, consuming from `test.events`)
- The `test.events` topic bean
- `/kafka-test` from the `permitAll` list in `SecurityConfig.kt:74`

#### 1.4 Fix test application.yml

Replace the broken top-level keys:

```yaml
# WRONG (current):
kafka:
  bootstrap-servers: ...
autoconfigure:
  exclude: ...

# RIGHT:
spring:
  kafka:
    listener:
      auto-startup: false
  autoconfigure:
    exclude:
      - org.springframework.boot.autoconfigure.kafka.KafkaAutoConfiguration
```

**Note:** verify the auto-config class name for Boot 4 — the package may have changed to `org.springframework.boot.kafka.autoconfigure.KafkaAutoConfiguration`.

#### 1.5 application.yaml producer settings

Add under `spring.kafka.producer`:

```yaml
producer:
  acks: all
  properties:
    enable.idempotence: true
  key-serializer: org.apache.kafka.common.serialization.StringSerializer
  value-serializer: org.apache.kafka.common.serialization.StringSerializer
```

#### Verification

- `./gradlew build` green (no broker required — Kafka auto-config excluded in test profile).
- `docker compose up` → Kafka UI shows two topics: `media.analysis.requested` and `media.analysis.requested.DLT`.

---

### Phase 2 — Event contract

**Goal:** define what goes on the wire.

#### 2.1 Event DTO in `panpal-contract-ng`

New file: `panpal-contract-ng/src/main/kotlin/dto/event/AnalysisRequestedEvent.kt`

```kotlin
package dto.event

import java.time.Instant
import java.util.UUID

data class AnalysisRequestedEvent(
    val schemaVersion: Int = 1,
    val eventId: UUID = UUID.randomUUID(),
    val mediaId: UUID,
    val requestedBy: String,
    val reason: AnalysisReason,
    val occurredAt: Instant = Instant.now()
)

enum class AnalysisReason { UPLOAD, REANALYZE, RECOVERY }
```

#### 2.2 JSON helper

New file: `panpal-service-ng/src/main/kotlin/service/kafka/EventSerializer.kt`

```kotlin
@Component
class EventSerializer(private val objectMapper: ObjectMapper) {
    fun <T> serialize(event: T): String = objectMapper.writeValueAsString(event)
    fun <T> deserialize(json: String, clazz: Class<T>): T = objectMapper.readValue(json, clazz)
}
```

This keeps the Kafka serializer as `StringSerializer` and delegates to Jackson 3's `ObjectMapper` bean, avoiding Spring Kafka's JSON serializer entirely. **[AG]** Safe with Boot 4 / Jackson 3.

#### Verification

- Compiles. No runtime change yet.

---

### Phase 3 — Producer: publish after commit

**Goal:** uploads and re-analyze requests produce a Kafka event instead of calling `ChefService`.

#### 3.1 Analysis event publisher

New file: `panpal-service-ng/src/main/kotlin/service/kafka/AnalysisEventPublisher.kt`

```kotlin
@Component
class AnalysisEventPublisher(
    private val kafkaTemplate: KafkaTemplate<String, String>,
    private val eventSerializer: EventSerializer
) {
    private val logger = LoggerFactory.getLogger(javaClass)

    fun publish(event: AnalysisRequestedEvent) {
        val json = eventSerializer.serialize(event)
        kafkaTemplate.send(KafkaConfig.ANALYSIS_REQUESTED_TOPIC, event.mediaId.toString(), json)
            .whenComplete { result, ex ->
                if (ex != null) logger.error("Failed to publish analysis event for media ${event.mediaId}", ex)
                else logger.info("Published analysis event for media ${event.mediaId}, partition=${result.recordMetadata.partition()}")
            }
    }
}
```

Key = `mediaId` → all events for one media go to the same partition → ordered.

#### 3.2 Transactional event bridge

**[AG] Critical:** `uploadMedia` currently calls `storageService.upload(file)` (B2 HTTP call). Making the entire method `@Transactional` would hold a DB transaction open across the B2 upload. **Don't do that.**

Instead, split the concern:

```kotlin
// MediaService.kt

fun uploadMedia(file: MultipartFile): MediaResponse {
    val url = storageService.upload(file)              // B2 call, no transaction

    val entity = saveNewMedia(url)                     // @Transactional, short

    applicationEventPublisher.publishEvent(            // Spring event, fired after the method returns
        AnalysisRequestedSpringEvent(entity.id!!, userService.getCurrentAuth0Id(), AnalysisReason.UPLOAD)
    )

    return entity.toDto()
}

@Transactional
fun saveNewMedia(url: String): MediaEntity {
    return mediaRepository.save(
        MediaEntity(
            uploadedBy = userService.getCurrentAuth0Id(),
            fileUrl = url,
            mediaType = MediaType.IMAGE
        )
    )
}
```

A `@TransactionalEventListener(phase = AFTER_COMMIT)` catches `AnalysisRequestedSpringEvent` and calls `AnalysisEventPublisher.publish(...)`.

New file: `panpal-service-ng/src/main/kotlin/service/kafka/AnalysisRequestedSpringEvent.kt`

```kotlin
data class AnalysisRequestedSpringEvent(
    val mediaId: UUID,
    val requestedBy: String,
    val reason: AnalysisReason
)
```

New file: `panpal-service-ng/src/main/kotlin/service/kafka/AnalysisEventListener.kt`

```kotlin
@Component
class AnalysisEventListener(private val publisher: AnalysisEventPublisher) {

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    fun onAnalysisRequested(event: AnalysisRequestedSpringEvent) {
        publisher.publish(
            AnalysisRequestedEvent(
                mediaId = event.mediaId,
                requestedBy = event.requestedBy,
                reason = event.reason
            )
        )
    }
}
```

**[AG] Note:** `AFTER_COMMIT` listeners silently do nothing if no transaction is active. `reanalyzeMedia` must also be `@Transactional`. Test this explicitly.

#### 3.3 Apply the same pattern to `reanalyzeMedia`

```kotlin
@Transactional
fun reanalyzeMedia(id: UUID): MediaResponse {
    val currentUserId = userService.getCurrentAuth0Id()
    val entity = mediaRepository.findByIdAndUploadedBy(id, currentUserId)
        ?: throw EntityNotFoundException("Media with id $id not found")

    entity.status = ProcessingStatusType.PENDING
    entity.feedbackText = null
    // ... clear all feedback fields ...
    mediaRepository.save(entity)

    applicationEventPublisher.publishEvent(
        AnalysisRequestedSpringEvent(entity.id!!, currentUserId, AnalysisReason.REANALYZE)
    )

    return entity.toDto()
}
```

#### 3.4 Remove ChefService call

Delete both `chefService.cookFeedback(...)` calls from `MediaService`. Don't delete `ChefService` yet — the consumer will reuse its analysis logic (Phase 4).

#### Verification

- Upload a photo → message appears in Kafka UI on `media.analysis.requested`.
- Media status stays `PENDING` (no consumer yet).
- Re-analyze does the same.
- Build still green.

---

### Phase 4 — Consumer replaces @Async

**Goal:** a Kafka listener does the analysis work.

#### 4.1 Analysis request consumer

New file: `panpal-service-ng/src/main/kotlin/service/kafka/AnalysisRequestConsumer.kt`

```kotlin
@Component
class AnalysisRequestConsumer(
    private val mediaRepository: MediaRepository,
    @Autowired(required = false) private val cookingAnalysisService: CookingAnalysisService?,
    private val eventSerializer: EventSerializer
) {
    private val logger = LoggerFactory.getLogger(javaClass)

    @KafkaListener(
        topics = [KafkaConfig.ANALYSIS_REQUESTED_TOPIC],
        groupId = "panpal-analysis",
        concurrency = "\${kafka.consumer.analysis.concurrency:2}"
    )
    fun consume(record: ConsumerRecord<String, String>) {
        val event = eventSerializer.deserialize(record.value(), AnalysisRequestedEvent::class.java)
        logger.info("Consuming analysis request for media ${event.mediaId}, reason=${event.reason}")

        val entity = mediaRepository.findById(event.mediaId).orElse(null)

        // Idempotency: skip if gone, deleted, or already processed
        if (entity == null || entity.deletedAt != null || entity.status != ProcessingStatusType.PENDING) {
            logger.info("Skipping media ${event.mediaId}: not eligible (missing/deleted/not-pending)")
            return
        }

        val analysisService = cookingAnalysisService ?: run {
            logger.warn("CookingAnalysisService disabled. Skipping media ${event.mediaId}")
            return
        }

        // Analysis — no DB transaction wrapping this call
        val result = analysisService.analyzeImage(entity.fileUrl).block()
            ?: throw IllegalStateException("AI returned null for media ${event.mediaId}")

        // Save result
        entity.apply {
            dishTitle = result.dishTitle
            score = result.score
            isDangerous = result.isDangerous
            feedbackText = result.overview
            feedbackTechnique = result.technique
            feedbackSafety = result.safety
            feedbackQuality = result.quality
            feedbackNextSteps = result.nextSteps
            status = ProcessingStatusType.COMPLETED
        }
        mediaRepository.save(entity)
        logger.info("Analysis completed for media ${event.mediaId}")
    }
}
```

**[AG] Idempotency improvement:** for extra safety against races, use a conditional update:

```kotlin
@Query("UPDATE MediaEntity m SET m.status = :newStatus WHERE m.id = :id AND m.status = 'PENDING' AND m.deletedAt IS NULL")
fun updateStatusIfPending(id: UUID, newStatus: ProcessingStatusType): Int
```

If `updateStatusIfPending(id, PROCESSING)` returns 0, skip. This avoids read-then-write races when duplicate events arrive close together. Add a `PROCESSING` value to `ProcessingStatusType` if you want this (optional — the read-then-skip guard is sufficient at current scale).

#### 4.2 Consumer config in application.yaml

```yaml
kafka:
  consumer:
    analysis:
      concurrency: 2       # number of consumer threads
      max-poll-interval-ms: 600000  # 10 min — must exceed worst-case Gemini + retries
```

**[AG] Timing math:** Gemini timeout (say 30s) × max retries (3) × backoff multiplier worst case ≈ 30 + 60 + 120 = 210s. `max.poll.interval.ms` must exceed this. 600s (10 min) gives plenty of room. Document this relationship in a comment in `application.yaml`.

#### 4.3 Ack mode

**[AG]** Use `AckMode.RECORD` via config, not manual acks:

```yaml
spring:
  kafka:
    listener:
      ack-mode: RECORD
```

This acknowledges each record after the listener returns (or after the error handler finishes). Simpler than manual `Acknowledgment` and works cleanly with `DefaultErrorHandler` and the DLT recoverer.

#### 4.4 Remove @Async / ChefService

- Delete `ChefService.kt` entirely. Its logic now lives in `AnalysisRequestConsumer`.
- Remove the `chefService` field and import from `MediaService`.
- If nothing else uses `@Async`, remove `@EnableAsync` from `PanpalServiceApplication.kt`.

#### Verification

- Upload → message in topic → consumer picks it up → media reaches `COMPLETED`.
- Frontend card updates from Pending to showing feedback (5s poll).
- Kafka UI shows consumer group `panpal-analysis`, committed offsets.
- `docker compose restart app` during analysis → after restart, consumer re-reads uncommitted record → analysis completes.

---

### Phase 5 — Retries and dead-letter topic

**Goal:** transient Gemini failures are retried; permanent failures go to DLT.

#### 5.1 Error handler config

New file or addition to `KafkaConfig.kt`:

```kotlin
@Bean
fun kafkaListenerContainerFactory(
    consumerFactory: ConsumerFactory<String, String>
): ConcurrentKafkaListenerContainerFactory<String, String> {
    val factory = ConcurrentKafkaListenerContainerFactory<String, String>()
    factory.consumerFactory = consumerFactory
    factory.containerProperties.ackMode = ContainerProperties.AckMode.RECORD

    val recoverer = DeadLetterPublishingRecoverer(kafkaTemplate()) { record, _ ->
        TopicPartition(ANALYSIS_REQUESTED_DLT, -1)
    }

    val backoff = ExponentialBackOff(2000, 2.0).apply { maxElapsedTime = 120_000 }
    val errorHandler = DefaultErrorHandler(recoverer, backoff)

    // Non-retryable: skip straight to DLT
    errorHandler.addNotRetryableExceptions(
        tools.jackson.core.JacksonException::class.java,    // bad JSON / parse error
        IllegalArgumentException::class.java,                 // bad input
        jakarta.persistence.EntityNotFoundException::class.java
    )

    factory.setCommonErrorHandler(errorHandler)
    return factory
}
```

**Note:** this means we keep one manually-defined factory bean — only for the error handler config. The producer factory and consumer factory still come from Boot auto-config.

**[AG] Important:** the DLT recoverer must also mark the media `FAILED`. Add a custom recoverer wrapper:

```kotlin
class FailingDeadLetterRecoverer(
    private val delegate: DeadLetterPublishingRecoverer,
    private val mediaRepository: MediaRepository,
    private val eventSerializer: EventSerializer
) : ConsumerRecordRecoverer {
    override fun accept(record: ConsumerRecord<*, *>, exception: Exception) {
        // Mark media FAILED with a safe message (no raw exception text)
        try {
            val event = eventSerializer.deserialize(record.value() as String, AnalysisRequestedEvent::class.java)
            mediaRepository.findById(event.mediaId).ifPresent { entity ->
                entity.status = ProcessingStatusType.FAILED
                entity.feedbackText = "Analysis could not be completed. Please try again."
                mediaRepository.save(entity)
            }
        } catch (e: Exception) {
            // best effort — the DLT publish matters more
        }
        delegate.accept(record, exception)
    }
}
```

#### 5.2 Retry config in application.yaml

```yaml
# Custom properties (not spring.kafka.*)
analysis:
  retry:
    initial-interval-ms: 2000
    multiplier: 2.0
    max-elapsed-ms: 120000
  consumer:
    concurrency: 2
    # max.poll.interval.ms must exceed max-elapsed-ms + single-attempt Gemini timeout
    # Worst case: 2s + 4s + 8s + 16s + 32s + 64s ≈ 126s of backoff + ~30s Gemini = ~156s
    # 600s (10 min) gives ample headroom
    max-poll-interval-ms: 600000
```

Wire these values via `@Value` or `@ConfigurationProperties`.

#### Verification

- Simulate a transient Gemini failure (bad API key, or add a test toggle).
- Logs show retries with growing intervals.
- After max retries, message appears in `media.analysis.requested.DLT` in Kafka UI.
- Media shows `FAILED` with a user-safe message (not raw exception text like `ChefService.kt:52` currently does).
- Restore normal config → new uploads succeed normally.

---

### Phase 6 — Stuck-PENDING sweeper

**Goal:** recover media that got stuck (event lost between commit and Kafka publish).

#### 6.1 Sweeper service

New file: `panpal-service-ng/src/main/kotlin/service/kafka/StuckAnalysisSweeper.kt`

```kotlin
@Component
class StuckAnalysisSweeper(
    private val mediaRepository: MediaRepository,
    private val publisher: AnalysisEventPublisher,
    @Value("\${analysis.sweeper.threshold-minutes:10}") private val thresholdMinutes: Long,
) {
    private val logger = LoggerFactory.getLogger(javaClass)

    @Scheduled(fixedDelayString = "\${analysis.sweeper.interval-ms:120000}")
    @Transactional
    fun sweep() {
        val cutoff = Instant.now().minus(thresholdMinutes, ChronoUnit.MINUTES)
        val stuck = mediaRepository.findStuckPending(cutoff)

        if (stuck.isEmpty()) return
        logger.info("Sweeper found ${stuck.size} stuck PENDING media")

        stuck.forEach { entity ->
            entity.updatedAt = Instant.now()   // bump so we don't re-sweep next tick
            mediaRepository.save(entity)

            publisher.publish(
                AnalysisRequestedEvent(
                    mediaId = entity.id!!,
                    requestedBy = entity.uploadedBy,
                    reason = AnalysisReason.RECOVERY
                )
            )
        }
    }
}
```

#### 6.2 Repository query

Add to `MediaRepository.kt`:

```kotlin
@Query("""
    SELECT m FROM MediaEntity m
    WHERE m.status = 'PENDING'
    AND m.deletedAt IS NULL
    AND m.updatedAt < :cutoff
""")
fun findStuckPending(cutoff: Instant): List<MediaEntity>
```

**[AG] Timing note:** the sweeper threshold (10 min default) must exceed the worst-case in-flight time (retry backoff max 120s + Gemini timeout ~30s ≈ 150s). 10 min is safe. The sweeper bumps `updatedAt` before re-publishing, so it won't re-sweep the same item on the next tick (2 min interval).

Verify that `@UpdateTimestamp` on `updatedAt` in `MediaEntity` actually fires on save — it should with Hibernate, but write a quick unit assertion.

#### 6.3 Config

```yaml
analysis:
  sweeper:
    threshold-minutes: 10   # must be > retry max-elapsed + Gemini timeout
    interval-ms: 120000     # 2 minutes
```

#### Verification

- Manually set a media row to `PENDING` with `updated_at` 15 minutes ago.
- Within 2 minutes, the sweeper re-publishes → consumer analyzes → `COMPLETED`.
- Kafka UI shows the event with `reason=RECOVERY`.

---

### Phase 7 — Tests

**Goal:** `./gradlew test` green with no running broker.

#### 7.1 Unit tests for the consumer

New file: `panpal-service-ng/src/test/kotlin/com/panpal/service/service/kafka/AnalysisRequestConsumerTest.kt`

Test cases (follow existing `BaseTest` + Mockito pattern):

| Case | Setup | Expected |
|------|-------|----------|
| Happy path | Mock `CookingAnalysisService` returns result | Entity saved with `COMPLETED` |
| Retryable failure | Mock throws `WebClientResponseException(429)` | Exception propagates (error handler retries) |
| Non-retryable failure | Mock throws `JacksonException` | Exception propagates (error handler skips to DLT) |
| Duplicate event | Entity already `COMPLETED` | Consumer returns without calling Gemini |
| Deleted media | Entity has `deletedAt` set | Consumer returns without calling Gemini |
| Missing media | ID not in DB | Consumer returns without calling Gemini |
| AI service disabled | `cookingAnalysisService` is null | Consumer returns, logs warning |

#### 7.2 Unit test for the event listener

Verify that `AnalysisEventListener.onAnalysisRequested` calls `AnalysisEventPublisher.publish` with the correct event mapping.

#### 7.3 Integration test with @EmbeddedKafka

New file: `panpal-service-ng/src/test/kotlin/com/panpal/service/service/kafka/AnalysisPipelineIntegrationTest.kt`

```kotlin
@SpringBootTest
@EmbeddedKafka(
    partitions = 1,
    topics = [KafkaConfig.ANALYSIS_REQUESTED_TOPIC, KafkaConfig.ANALYSIS_REQUESTED_DLT]
)
@Import(TestAiConfig::class, TestSecurityConfig::class, TestStorageConfig::class)
@ActiveProfiles("test")
class AnalysisPipelineIntegrationTest : BaseTest() {
    // Test: publish AnalysisRequestedEvent → consumer picks it up → entity COMPLETED
    // Test: AFTER_COMMIT listener fires (needs a real transaction, not a mock)
}
```

**[AG]** Write an explicit test that the `AFTER_COMMIT` listener does nothing when no transaction is active — `uploadMedia` now has a split (B2 upload is not transactional, `saveNewMedia` is). Verify the event only fires from the transactional path.

#### 7.4 Fix test application.yml

Already covered in Phase 1.4. For the `@EmbeddedKafka` tests, **do not exclude** `KafkaAutoConfiguration` — the embedded broker needs it. Use a separate test profile or `@TestPropertySource` to override:

```kotlin
@TestPropertySource(properties = [
    "spring.kafka.bootstrap-servers=\${spring.embedded.kafka.brokers}"
])
```

#### Verification

- `./gradlew test` green with no Docker or external broker.

---

### Phase 8 — Portfolio polish

#### 8.1 README.md in `panpal-service`

The service repo currently has no README. Create one with:

1. **What is PanPal** — one paragraph
2. **Architecture diagram** (ASCII):

```
┌─────────────┐    POST /media/upload    ┌──────────────┐
│   Frontend   │ ──────────────────────► │  MediaService │
│  (Next.js)   │    polls GET /media     │              │
│              │ ◄────────────────────── │  save(PENDING)│
└─────────────┘                          └──────┬───────┘
                                                │ @TransactionalEventListener
                                                │ (AFTER_COMMIT)
                                                ▼
                                   ┌────────────────────────┐
                                   │  media.analysis.        │
                                   │  requested              │
                                   │  (Kafka topic)          │
                                   └────────┬───────────────┘
                                            │
                              ┌─────────────▼──────────────┐
                              │  AnalysisRequestConsumer    │
                              │  • idempotency guard        │
                              │  • call Gemini              │
                              │  • retry with backoff       │
                              │  • save COMPLETED / FAILED  │
                              └─────────────┬──────────────┘
                                            │ on permanent failure
                                            ▼
                              ┌──────────────────────────┐
                              │  media.analysis.          │
                              │  requested.DLT            │
                              └──────────────────────────┘

                              ┌──────────────────────────┐
                              │  StuckAnalysisSweeper     │
                              │  (every 2 min)            │
                              │  re-publishes PENDING     │
                              │  media older than 10 min  │
                              └──────────────────────────┘
```

3. **Why Kafka instead of @Async** — the 3 problems and how Kafka fixes each
4. **How failures are handled** — retries, DLT, sweeper
5. **How to run** — `docker compose up`, access Kafka UI at `:9080`
6. **Demo script** — upload, watch topic in Kafka UI, kill app, restart, watch recovery

#### 8.2 Optional: screenshots or GIF of Kafka UI

Capture the topic view and consumer group view.

#### Verification

- A reviewer can clone, `docker compose up -d`, and see the pipeline work in under 5 minutes.

---

## Cross-repo

**No changes to `panpal-website`.** The REST endpoints, response DTOs, and `PENDING → COMPLETED | FAILED` lifecycle are unchanged. The frontend's 5s polling continues to work.

## File inventory

### New files

| File | Phase |
|------|-------|
| `panpal-contract-ng/.../dto/event/AnalysisRequestedEvent.kt` | 2 |
| `panpal-contract-ng/.../dto/event/AnalysisReason.kt` | 2 |
| `panpal-service-ng/.../service/kafka/EventSerializer.kt` | 2 |
| `panpal-service-ng/.../service/kafka/AnalysisEventPublisher.kt` | 3 |
| `panpal-service-ng/.../service/kafka/AnalysisRequestedSpringEvent.kt` | 3 |
| `panpal-service-ng/.../service/kafka/AnalysisEventListener.kt` | 3 |
| `panpal-service-ng/.../service/kafka/AnalysisRequestConsumer.kt` | 4 |
| `panpal-service-ng/.../service/kafka/StuckAnalysisSweeper.kt` | 6 |
| `panpal-service-ng/.../service/kafka/FailingDeadLetterRecoverer.kt` | 5 |
| `panpal-service-ng/src/test/.../kafka/AnalysisRequestConsumerTest.kt` | 7 |
| `panpal-service-ng/src/test/.../kafka/AnalysisPipelineIntegrationTest.kt` | 7 |
| `README.md` (service root) | 8 |

### Modified files

| File | Phase | Change |
|------|-------|--------|
| `docker-compose.yml` | 0 | Volume mount, auto-create off, Kafka UI service |
| `panpal-service-ng/build.gradle.kts` | 1 | Starter swap (if applicable) |
| `panpal-service-ng/.../config/KafkaConfig.kt` | 1, 5 | Replace with topic beans + error handler |
| `panpal-service-ng/.../config/SecurityConfig.kt` | 1 | Remove `/kafka-test` permitAll |
| `panpal-service-ng/.../resources/application.yaml` | 1, 4, 5, 6 | Producer settings, consumer config, retry config, sweeper config |
| `panpal-service-ng/src/test/resources/application.yml` | 1 | Fix `spring.*` nesting |
| `panpal-service-ng/.../service/MediaService.kt` | 3 | Split upload, add @Transactional, publish Spring event |
| `panpal-service-ng/.../repository/MediaRepository.kt` | 6 | Add `findStuckPending` query |
| `panpal-service-ng/.../PanpalServiceApplication.kt` | 4 | Remove `@EnableAsync` if unused |
| `panpal-contract-ng/.../dto/ProcessingStatusType.kt` | 4 (optional) | Add `PROCESSING` if using conditional update |

### Deleted files

| File | Phase |
|------|-------|
| `panpal-service-ng/.../service/ChefService.kt` | 4 |
| `panpal-service-ng/.../rest/KafkaTestController.kt` | 1 |
| `panpal-service-ng/.../service/kafka/KafkaProducerService.kt` (test one) | 1 |
| `panpal-service-ng/.../service/kafka/KafkaConsumerService.kt` (test one) | 1 |

## Risks / Open Questions

| # | Risk | Mitigation |
|---|------|------------|
| R1 | Boot 4 may not ship `spring-boot-starter-kafka` | Phase 1.1 checks. Fallback: keep bare dependency, document |
| R2 | Jackson 3 `ObjectMapper` serialization differences | Use the app's `ObjectMapper` bean everywhere, never Spring Kafka's JSON serializer |
| R3 | `@TransactionalEventListener` silently swallows events if no transaction active | Explicit test in Phase 7.3; `saveNewMedia` and `reanalyzeMedia` are `@Transactional` |
| R4 | ~~B2 credentials in git history~~ | ~~Resolved: keys already rotated~~ |
| R5 | Consumer poll timeout during long Gemini calls | `max.poll.interval.ms=600000` >> worst-case retry duration (~156s) |
| R6 | Sweeper re-publishes media that is currently being processed | Threshold (10 min) >> worst-case processing time (~156s) |

## Commit strategy

One commit per phase (8 commits total). Each commit message follows the `git-practices` skill format. Suggested branch: `feat/kafka-analysis-pipeline`.
