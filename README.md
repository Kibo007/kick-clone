# StreamPulse — Kick.com Clone

A full-featured live streaming platform inspired by [Kick.com](https://kick.com), built with **React** (frontend) and **TypeScript/Node.js** (backend), following **Domain-Driven Design** principles.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, TypeScript, Vite, TailwindCSS, Zustand |
| Backend API | Node.js, TypeScript, Fastify |
| Real-time | WebSocket (ws), Redis Pub/Sub |
| Media/Streaming | RTMP ingest (Node-Media-Server), HLS transcoding (FFmpeg), CDN delivery |
| Database | PostgreSQL (Drizzle ORM) |
| Cache/Pub-Sub | Redis |
| Search | Meilisearch |
| Object Storage | S3-compatible (MinIO for dev, AWS S3/Cloudflare R2 for prod) |
| Auth | Passport.js + JWT + OAuth2 |
| Payments | Stripe |
| Infrastructure | Docker, Docker Compose, Nginx |
| Testing | Vitest (unit/integration), Playwright (E2E), Supertest (API) |
| CI/CD | GitHub Actions |

## Quick Start

```bash
# Clone
git clone https://github.com/Kibo007/kick-clone.git
cd kick-clone

# Start all services
docker compose up -d

# Install deps
pnpm install

# Run migrations
pnpm db:migrate

# Seed data
pnpm db:seed

# Start dev
pnpm dev
```

## Project Structure

```
kick-clone/
├── apps/
│   ├── web/                  # React SPA (Vite)
│   └── api/                  # Fastify API server
├── packages/
│   ├── shared/               # Shared types, utils, validators
│   ├── domain/               # DDD domain layer (entities, value objects, events)
│   ├── ui/                   # Shared UI component library
│   └── config/               # Shared config (ESLint, TSConfig, etc.)
├── services/
│   ├── media-server/         # RTMP ingest + HLS transcoding
│   ├── chat-server/          # WebSocket chat service
│   └── notification-server/  # Push notifications, emails
├── infrastructure/
│   ├── docker/               # Dockerfiles
│   ├── nginx/                # Reverse proxy config
│   └── k8s/                  # Kubernetes manifests (production)
├── docs/                     # Architecture docs, ADRs
│   ├── ANALYSIS.md           # Kick.com platform analysis
│   ├── ARCHITECTURE.md       # System architecture
│   ├── DDD.md                # Domain-Driven Design docs
│   └── adr/                  # Architecture Decision Records
├── docker-compose.yml
├── pnpm-workspace.yaml
├── turbo.json
└── README.md
```

## Documentation

- [Platform Analysis](docs/ANALYSIS.md) — Deep dive into Kick.com features
- [Architecture](docs/ARCHITECTURE.md) — System design and infrastructure
- [Domain-Driven Design](docs/DDD.md) — Bounded contexts, aggregates, events
- [Development Plan](docs/PLAN.md) — Phased implementation roadmap
- [API Specification](docs/API.md) — REST + WebSocket API docs

## License

MIT
