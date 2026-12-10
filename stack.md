# PanPal — Product & Stack

## Product

- **Name:** PanPal
- **Type:** Hub (multi-repo coordinator)
- **Stage:** Active development
- **Identity:** AI-powered cooking helper. Users upload food/cooking media, receive AI-assisted analysis (ingredient identification, cooking suggestions, nutritional context). AI output is assistive, never authoritative — no food-safety, allergy, or medical claims.

## Teams Registry

| Repo | Role | Stack | Responsibility |
|------|------|-------|----------------|
| `panpal-service` | Backend API | Kotlin, Spring Boot 4, PostgreSQL, Flyway, Auth0 JWT, Backblaze B2, Gemini AI, Kafka | Auth, media CRUD, AI analysis orchestration, storage, REST API |
| `panpal-website` | Frontend | TypeScript, Next.js 16, React 19, Tailwind CSS 4, Auth0, TanStack Query, Zustand | UI, auth flow, media upload/gallery, analysis display, API proxy routes |

## Shared Infrastructure

| Component | Version | Notes |
|-----------|---------|-------|
| Auth | Auth0 | JWT resource server (backend), `@auth0/nextjs-auth0` (frontend) |
| Storage | Backblaze B2 | Via AWS S3 SDK |
| AI | Google Gemini | REST API via `CookingAnalysisService` |
| Database | PostgreSQL 18.1 | Docker, host port 6432 |
| Message Queue | Apache Kafka 3.9.0 | Docker, port 9092 |

## Cross-Repo Contracts

- Frontend talks to backend through same-origin `/api/*` proxy routes (Next.js route handlers)
- Backend auth: Auth0 JWT bearer tokens, audience `http://panpal.auth`
- Shared types: backend DTOs in `panpal-contract-ng`, frontend types in `src/types/`
- Media flow: upload → B2 storage → AI analysis (async, `PENDING` → success/failure)

## Test Strategy

- `panpal-service`: JUnit 5, `@SpringBootTest`, `@EmbeddedKafka`, MockWebServer
- `panpal-website`: Vitest + React Testing Library, colocated `__tests__/` (see `panpal-website/docs/decisions/2026-12-03-frontend-test-strategy.md`). E2E deferred until deployment is decided.

## TBD Decisions

- Deployment environment (Vercel? Docker? Cloud provider?)
- AI analysis provider long-term (currently Gemini, but product should be provider-agnostic)
- Persistent media object storage strategy (currently Backblaze B2)
