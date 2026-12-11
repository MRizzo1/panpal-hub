<img width="2419" height="1661" alt="image" src="https://github.com/user-attachments/assets/fbbc439d-2a7f-46e4-9f78-2ad33bed368f" /># PanPal

AI-powered cooking helper. Upload food photos, get ingredient identification, cooking suggestions, and nutritional context.

<!-- TODO: Replace with actual screenshot -->
<!-- ![PanPal Dashboard](docs/media/dashboard.png) -->

## Demo

<!-- TODO: Add demo GIF or video showing the upload → analysis flow -->
<!-- ![Demo](docs/media/demo-upload.gif) -->

## Features

- **Media Upload** — Drag-and-drop food photos with real-time upload progress
- **AI Analysis** — Automated ingredient identification and cooking suggestions powered by Gemini AI
- **Async Processing** — Event-driven Kafka pipeline with status tracking (pending → complete/failed)
- **Gallery** — Browse, filter, and manage analyzed media
- **Auth** — Auth0 login with protected routes and JWT-secured API

## Architecture

```
┌─────────────┐       ┌──────────────────┐       ┌──────────────────┐
│   Browser    │──────▶│  panpal-website   │──────▶│  panpal-service   │
│              │       │  Next.js 16       │ /api  │  Spring Boot 4    │
│              │       │  React 19         │ proxy │  Kotlin           │
└─────────────┘       └──────────────────┘       └────────┬─────────┘
                                                          │
                              ┌────────────────────────────┼────────────────┐
                              │                            │                │
                        ┌─────▼─────┐              ┌──────▼──────┐  ┌──────▼──────┐
                        │   Kafka   │              │ PostgreSQL  │  │ Backblaze B2│
                        │  Events   │              │  Database   │  │  Storage    │
                        └─────┬─────┘              └─────────────┘  └─────────────┘
                              │
                        ┌─────▼─────┐
                        │ Gemini AI │
                        │ Analysis  │
                        └───────────┘
```

## Repos

This is a **multi-repo project**. The hub coordinates; each service implements.

| Repo | What | Stack |
|------|------|-------|
| **[panpal-hub](https://github.com/MRizzo1/panpal-hub)** (here) | Product docs, architecture decisions, cross-repo coordination | — |
| **[panpal-service](https://github.com/MRizzo1/panpal-service)** | Backend API | Kotlin, Spring Boot 4, PostgreSQL, Kafka, Auth0, Gemini AI |
| **[panpal-website](https://github.com/MRizzo1/panpal-website)** | Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, TanStack Query |

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | TypeScript, Next.js 16, React 19, Tailwind CSS 4, TanStack Query, Zustand |
| Backend | Kotlin, Spring Boot 4, Flyway migrations |
| Auth | Auth0 (JWT resource server + `@auth0/nextjs-auth0`) |
| Messaging | Apache Kafka 3.9 (event-driven analysis pipeline) |
| Database | PostgreSQL 18.1 |
| Storage | Backblaze B2 (via AWS S3 SDK) |
| AI | Google Gemini (REST API) |
| Testing | JUnit 5 + EmbeddedKafka (BE), Vitest + React Testing Library (FE) |

## Screenshots


| Upload Flow | Gallery | Analysis Result |
|-------------|---------|-----------------|
| <img width="2419" height="1661" alt="image" src="https://github.com/user-attachments/assets/ce114efa-1498-4a81-8e6d-1f22ed9598f5" />
 | <img width="2419" height="1661" alt="image" src="https://github.com/user-attachments/assets/0c908ba8-18ec-4256-845e-9f509aa467b6" />
 | <img width="2419" height="1661" alt="image" src="https://github.com/user-attachments/assets/169c9e84-1fc5-4e37-951a-b2bf501b2846" />
 |

 




## Getting Started

### Prerequisites

- Node.js 22+
- JDK 21+
- Docker (for PostgreSQL and Kafka)

### Setup

```bash
# Clone all repos
git clone https://github.com/MRizzo1/panpal-hub.git
git clone https://github.com/MRizzo1/panpal-service.git
git clone https://github.com/MRizzo1/panpal-website.git

# Backend
cd panpal-service
docker compose up -d          # PostgreSQL + Kafka
./gradlew :panpal-service-ng:bootRun

# Frontend (new terminal)
cd panpal-website
npm install
npm run dev
```

See each repo's README for detailed setup (env vars, Auth0 config).

## Project Structure

Each repo is independent — this is **not** a monorepo.

```
panpal-hub (this repo)
├── stack.md             ← Product definition + tech decisions
└── docs/
    ├── decisions/       ← Architecture Decision Records
    ├── features/        ← Feature specs
    ├── plans/           ← Implementation plans
    └── media/           ← Screenshots and demo assets

panpal-service (separate repo)
├── Spring Boot API, Kafka consumers, Flyway migrations
└── See its README for structure

panpal-website (separate repo)
├── Next.js app, React components, API proxy routes
└── See its README for structure
```

## Key Design Decisions

- **Event-driven analysis**: Media analysis runs through Kafka, not synchronous API calls. Failed analyses retry via dead-letter recovery. A scheduled sweeper catches stuck items.
- **Multi-repo separation**: Hub captures *what* and *why*; service repos figure out *how*. Cross-cutting features start in the hub, then each repo implements independently.
- **AI output is assistive**: No food-safety, allergy, or medical claims. AI suggestions are clearly framed as non-authoritative.

## Testing

```bash
# Backend
cd panpal-service
./gradlew :panpal-service-ng:test

# Frontend
cd panpal-website
npm test                  # 112 tests
npm run test:coverage     # With coverage report
```
