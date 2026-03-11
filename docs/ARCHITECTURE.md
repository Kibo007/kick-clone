# System Architecture

## High-Level Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         CDN (Cloudflare)                        │
│              Static assets + HLS video segments                 │
└──────────────────────────────┬──────────────────────────────────┘
                               │
┌──────────────────────────────┼──────────────────────────────────┐
│                        Nginx Reverse Proxy                      │
│              SSL termination, routing, load balancing            │
└──────┬───────────┬───────────┬───────────┬──────────────────────┘
       │           │           │           │
┌──────▼──┐  ┌─────▼────┐ ┌───▼────┐ ┌────▼──────┐
│ Web App │  │ API      │ │ Chat   │ │ Media     │
│ (React) │  │ (Fastify)│ │ (WS)   │ │ Server    │
│ :3000   │  │ :4000    │ │ :4001  │ │ RTMP:1935 │
└─────────┘  └────┬─────┘ └───┬────┘ │ HTTP:8000 │
                   │           │      └─────┬─────┘
              ┌────┼───────────┼────────────┼──────┐
              │    ▼           ▼            ▼      │
              │         Redis Pub/Sub              │
              │     Sessions, Cache, Events        │
              │         :6379                      │
              └────────────────────────────────────┘
              ┌────────────────────────────────────┐
              │         PostgreSQL                 │
              │     Users, Channels, Streams,      │
              │     Subs, Payments, VODs           │
              │         :5432                      │
              └────────────────────────────────────┘
              ┌────────────────────────────────────┐
              │         MinIO / S3                 │
              │     VODs, Clips, Thumbnails,       │
              │     Avatars, Emotes                │
              │         :9000                      │
              └────────────────────────────────────┘
              ┌────────────────────────────────────┐
              │         Meilisearch                │
              │     Channels, Categories, Clips    │
              │         :7700                      │
              └────────────────────────────────────┘
```

## Service Breakdown

### 1. Web App (`apps/web`)
- **React 19 + Vite + TypeScript**
- **Routing:** React Router v7
- **State:** Zustand (global) + React Query (server state)
- **Styling:** TailwindCSS + Radix UI primitives
- **Video:** HLS.js for adaptive playback
- **Chat:** Native WebSocket client
- **Auth:** JWT stored in httpOnly cookie

### 2. API Server (`apps/api`)
- **Fastify** — high-performance Node.js framework
- **Drizzle ORM** — type-safe PostgreSQL queries
- **Auth:** Passport.js (local + OAuth2) → JWT
- **Validation:** Zod schemas (shared with frontend)
- **File uploads:** Multipart → S3
- **Rate limiting:** Redis-backed per-user/IP
- **API docs:** OpenAPI/Swagger auto-generated

### 3. Chat Server (`services/chat-server`)
- **WebSocket server** (ws library)
- **Redis Pub/Sub** for cross-instance message broadcasting
- **Per-channel rooms** — join/leave on navigate
- **Rate limiting** — per-user message throttle
- **Moderation** — real-time filter + mod commands
- **Emote parsing** — resolve emote codes to images
- **Scalable** — horizontal scaling via Redis Pub/Sub

### 4. Media Server (`services/media-server`)
- **RTMP ingest** — Node-Media-Server accepts OBS streams
- **Stream authentication** — validate stream key on connect
- **FFmpeg transcoding** — multi-bitrate HLS output
  - 1080p60 @ 6000kbps
  - 720p60 @ 3500kbps
  - 480p @ 1500kbps
  - 360p @ 800kbps
- **HLS segments** → S3/CDN
- **Thumbnail generation** — periodic snapshots for browse cards
- **VOD recording** — save full stream to S3
- **Clip extraction** — FFmpeg segment extraction

### 5. Notification Server (`services/notification-server`)
- **Email** — Nodemailer + templates (welcome, sub notifications)
- **Push** — Web Push API for browser notifications
- **In-app** — Redis-backed notification queue
- **Events consumed:** new follower, subscription, stream online, raid

## Data Flow: Live Stream

```
OBS → RTMP:1935 → Media Server → FFmpeg → HLS segments → S3/CDN
                        │                                    │
                        ├── Stream online event → Redis ──→ API → DB
                        │                                    │
                        └── Thumbnails → S3              Viewers ← HLS.js
```

## Data Flow: Chat Message

```
User → WebSocket → Chat Server → Validate/Filter → Redis Pub/Sub
                                                         │
                                              All Chat Server instances
                                                         │
                                              Broadcast to room members
```

## Authentication Flow

```
1. Register/Login → API → Passport.js → PostgreSQL
2. Success → JWT (access + refresh tokens)
3. Access token → httpOnly cookie (15min TTL)
4. Refresh token → httpOnly cookie (7day TTL)
5. WebSocket auth → send JWT on connect → validate → associate connection with user
```

## Infrastructure (Production)

```
┌─────────────────────────────────┐
│        Cloudflare CDN           │
│   DNS, SSL, DDoS, caching      │
├─────────────────────────────────┤
│      Load Balancer (L7)         │
├────────┬────────┬───────────────┤
│ API ×3 │ Chat×5 │ Media×2       │  ← Docker/K8s
├────────┴────────┴───────────────┤
│ PostgreSQL (managed)            │
│ Redis Cluster                   │
│ S3 Object Storage               │
│ Meilisearch                     │
└─────────────────────────────────┘
```
