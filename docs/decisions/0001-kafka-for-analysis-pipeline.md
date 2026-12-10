---
id: DEC-0001
date: 2026-11-29
status: accepted
repos: [panpal-service]
related: [FEAT-001, PLAN-001]
---

# 0001 — Kafka for the AI analysis pipeline

## Context

AI analysis runs in an in-memory `@Async` task (`ChefService.cookFeedback`). Work is lost on restart (media stuck `PENDING`), there are no retries for transient Gemini failures, and nothing limits concurrent Gemini calls. See `docs/research/2026-11-29-kafka-integration.md`.

## Decision

Use Apache Kafka (3.9, KRaft, single broker locally) as the hand-off between the request path and AI analysis in `panpal-service`.

- **Scope:** the analysis pipeline only. Other features don't get Kafka by default; each new use needs its own decision.
- **Topics:**
  - `media.analysis.requested` (3 partitions, key = `mediaId`)
  - dead-letter topic `media.analysis.requested.DLT`
  - naming: `<domain>.<entity>.<event-past-tense>`, with the DLT suffix `.DLT`
- **Delivery:**
  - At-least-once.
  - Consumers must be idempotent: skip media that are missing, deleted or not `PENDING`.
  - Producer uses `acks=all` and idempotence on.
- **Publishing:** only after the DB transaction commits, via `@TransactionalEventListener(AFTER_COMMIT)`. A scheduled sweeper re-publishes media stuck in `PENDING`, to cover the commit→publish gap.
- **Failure handling:** blocking retries with exponential backoff, then the DLT and status `FAILED`.
- **Serialization:** JSON strings (Kafka `StringSerializer`) produced by the app's Jackson 3 `ObjectMapper`. Events carry `schemaVersion`. No schema registry.
- **Event DTOs** live in `panpal-contract-ng` under `dto.event`.
- **Frontend:** unaffected. The REST contract and the `PENDING → COMPLETED | FAILED` lifecycle don't change.

## Alternatives rejected

| Option | Why not |
|--------|---------|
| Keep `@Async` | No durability or retries; the root of the problem |
| DB table as a queue (polling) | Adds steady polling load and locking logic; reinvents a broker |
| RabbitMQ | Fits work queues well, but Kafka is already in `stack.md` and docker-compose. Kafka's replayable log, consumer groups and Kafka UI also make a better portfolio demonstration |
| Transactional outbox | Fully correct, but more moving parts. The sweeper covers the same gap at current scale. Revisit if events start getting lost in practice |

## Consequences

- Local dev needs the `kafka` container (`docker compose up`).
- Tests run against `@EmbeddedKafka`; no external broker is needed.
- Production Kafka (hosting, TLS, auth) is blocked on the deployment TBD in `stack.md`.
