# Development Plan — Phased Roadmap

## Phase 0: Project Scaffolding (Week 1)
**Goal:** Monorepo setup, CI/CD, Docker Compose, basic tooling

- [ ] pnpm workspace + Turborepo setup
- [ ] `apps/web` — React + Vite + TypeScript + TailwindCSS
- [ ] `apps/api` — Fastify + TypeScript + Drizzle ORM
- [ ] `packages/shared` — Zod schemas, types, utils
- [ ] `packages/domain` — DDD entities, value objects, events
- [ ] `packages/ui` — shared component library (Radix + Tailwind)
- [ ] `packages/config` — ESLint, Prettier, TSConfig presets
- [ ] Docker Compose: PostgreSQL, Redis, MinIO, Meilisearch
- [ ] Drizzle migrations + seed script
- [ ] GitHub Actions: lint, typecheck, test on PR
- [ ] Husky + lint-staged pre-commit hooks

**Tests:**
- [ ] Monorepo build succeeds (`turbo build`)
- [ ] Docker Compose `up` starts all services
- [ ] Health check endpoints respond

---

## Phase 1: Identity & Auth (Week 2)
**Goal:** Users can register, login, manage profiles, follow channels

### Backend
- [ ] User table + Drizzle schema
- [ ] Registration endpoint (email/password)
- [ ] Login endpoint → JWT (access + refresh)
- [ ] OAuth2: Google, Discord
- [ ] Email verification (Nodemailer)
- [ ] Password reset flow
- [ ] Profile CRUD (avatar upload to S3)
- [ ] Follow/unfollow endpoints
- [ ] Session management (Redis)
- [ ] Rate limiting middleware

### Frontend
- [ ] Auth pages: register, login, forgot password
- [ ] OAuth buttons
- [ ] User profile page (view + edit)
- [ ] Avatar upload with crop
- [ ] Following list page
- [ ] Auth state (Zustand store + React Query)
- [ ] Protected route wrapper

### Tests
- [ ] Unit: User entity validation, Email value object
- [ ] Integration: Register → login → get profile flow
- [ ] Integration: OAuth mock flow
- [ ] E2E: Full registration and login via Playwright

---

## Phase 2: Channels & Categories (Week 3)
**Goal:** Channel pages exist, categories browsable, basic discovery

### Backend
- [ ] Channel table + CRUD endpoints
- [ ] Category table + seed data (top 50 game/IRL categories)
- [ ] Channel panels (customizable info sections)
- [ ] Channel slug routing
- [ ] Category browse endpoint (with pagination, sorting)
- [ ] Meilisearch sync: channels + categories
- [ ] Search endpoint (channels, categories)

### Frontend
- [ ] Channel page layout (banner, avatar, panels, tabs)
- [ ] Category browse page (grid of category cards)
- [ ] Category detail page (streams in category)
- [ ] Search bar + results page
- [ ] Sidebar: followed channels list
- [ ] Homepage: featured + recommended channels

### Tests
- [ ] Unit: Channel entity, slug generation
- [ ] Integration: Create channel → browse → search
- [ ] E2E: Browse categories, visit channel page

---

## Phase 3: Live Streaming (Week 4-5) ⭐ Core Feature
**Goal:** Streamers can go live via OBS, viewers can watch

### Media Server
- [ ] Node-Media-Server RTMP ingest
- [ ] Stream key authentication on RTMP connect
- [ ] FFmpeg transcoding pipeline (4 quality levels)
- [ ] HLS segment output to S3/local
- [ ] Thumbnail generation (every 30s)
- [ ] Stream start/end event publishing (Redis)
- [ ] Health monitoring + auto-restart

### Backend
- [ ] Stream key generation endpoint
- [ ] Stream CRUD (start, update, end)
- [ ] Live stream listing (by viewers, category)
- [ ] Viewer count tracking (Redis sorted set)
- [ ] Thumbnail URL serving

### Frontend
- [ ] Video player component (HLS.js)
  - [ ] Quality selector
  - [ ] Theatre mode
  - [ ] Fullscreen
  - [ ] Volume control
  - [ ] Latency indicator
- [ ] Stream page layout (player + info + chat placeholder)
- [ ] Live indicator badge
- [ ] Viewer count display
- [ ] Stream info bar (title, category, tags)
- [ ] Browse: live streams grid with thumbnails

### Tests
- [ ] Integration: RTMP connect → authenticate → transcode → serve HLS
- [ ] Integration: Stream lifecycle (start → viewers → end → VOD)
- [ ] E2E: Visit live stream page, player loads
- [ ] Load test: Simulate 100 concurrent HLS viewers

---

## Phase 4: Chat System (Week 5-6) ⭐ Core Feature
**Goal:** Real-time chat alongside streams

### Chat Server
- [ ] WebSocket server (ws library)
- [ ] JWT authentication on connect
- [ ] Room management (join/leave per channel)
- [ ] Message broadcasting (Redis Pub/Sub)
- [ ] Rate limiting (per-user, configurable)
- [ ] Chat modes: slow, followers-only, sub-only, emote-only
- [ ] Mod commands: /ban, /timeout, /clear, /slow
- [ ] Message history (last 100 messages on join)
- [ ] Connection heartbeat + reconnection

### Backend
- [ ] Emote CRUD (global + channel)
- [ ] Emote upload to S3
- [ ] Chat badge system (sub, mod, VIP, etc.)
- [ ] Ban/timeout storage + enforcement
- [ ] Chat settings per channel

### Frontend
- [ ] Chat component
  - [ ] Message list (virtualized for performance)
  - [ ] Input bar with emote picker
  - [ ] Auto-scroll with "new messages" indicator
  - [ ] Username colors
  - [ ] Badge rendering
  - [ ] Emote rendering (inline images)
  - [ ] @mention highlighting
  - [ ] Link detection
- [ ] Emote picker panel
- [ ] Mod tools panel
- [ ] User card popup (click username)
- [ ] Chat settings (timestamps, etc.)

### Tests
- [ ] Unit: Message validation, rate limiter, emote parser
- [ ] Integration: Connect → send message → broadcast → receive
- [ ] Integration: Mod actions (ban, timeout)
- [ ] E2E: Open stream page, send chat message, see it appear
- [ ] Load test: 1000 concurrent chat connections, 100 msg/sec

---

## Phase 5: VODs & Clips (Week 7)
**Goal:** Past broadcasts saved, viewers can create clips

### Backend
- [ ] VOD recording pipeline (stream end → S3 upload)
- [ ] VOD CRUD + listing per channel
- [ ] VOD expiration (auto-delete after configurable days)
- [ ] Clip creation (FFmpeg segment extraction)
- [ ] Clip CRUD + listing
- [ ] Clip view count tracking

### Frontend
- [ ] VOD player page (same player, seekable)
- [ ] VOD list on channel page (tab)
- [ ] Clip creation UI (select segment of live stream)
- [ ] Clip player page
- [ ] Clip gallery on channel page (tab)
- [ ] Clips browse/trending page

### Tests
- [ ] Integration: Stream ends → VOD created → playable
- [ ] Integration: Create clip → stored → playable
- [ ] E2E: Watch VOD, create clip during live stream

---

## Phase 6: Monetization (Week 8-9)
**Goal:** Subscriptions, tips, gifted subs, payouts

### Backend
- [ ] Stripe integration (Connect for streamer payouts)
- [ ] Subscription plans (3 tiers)
- [ ] Subscribe endpoint → Stripe Checkout
- [ ] Webhook handler: sub activated/cancelled/renewed
- [ ] Gifted sub logic (random or targeted)
- [ ] Donation/tip endpoint → Stripe Payment Intent
- [ ] Revenue tracking per channel
- [ ] Payout calculation + request endpoint
- [ ] KickCoin virtual currency (purchase → use for tips)

### Frontend
- [ ] Subscribe button + modal (tier selection)
- [ ] Stripe checkout integration
- [ ] Gift sub flow
- [ ] Tip/donate modal
- [ ] Sub badge display in chat
- [ ] Subscriber emote access
- [ ] Creator dashboard: revenue tab
- [ ] Payout request page

### Tests
- [ ] Unit: Revenue split calculation, payout period
- [ ] Integration: Subscribe flow (Stripe test mode)
- [ ] Integration: Tip → transaction → chat alert
- [ ] E2E: Subscribe to channel, see badge in chat

---

## Phase 7: Creator Dashboard (Week 10)
**Goal:** Streamers can manage their channel, view analytics

### Backend
- [ ] Analytics aggregation (hourly/daily/weekly)
  - Viewer counts, chat activity, new followers, subs, revenue
- [ ] Stream manager endpoint (update title/category while live)
- [ ] Mod management endpoints (add/remove mods)
- [ ] Stream key management (view/regenerate)

### Frontend
- [ ] Dashboard layout (sidebar nav)
- [ ] Analytics page (charts: Chart.js or Recharts)
  - Viewers over time
  - Revenue breakdown
  - Follower growth
  - Top clips
- [ ] Stream manager (live controls)
- [ ] Channel settings page
- [ ] Mod management page
- [ ] Stream key page (show/regenerate)
- [ ] Alert/overlay settings (StreamElements-style URL)

### Tests
- [ ] Integration: Analytics data aggregation accuracy
- [ ] E2E: Open dashboard, view analytics, update stream info

---

## Phase 8: Notifications & Polish (Week 11)
**Goal:** Push notifications, email, mobile responsiveness

### Backend
- [ ] Notification service (Redis queue consumer)
- [ ] Web Push (VAPID keys, subscription management)
- [ ] Email templates (follow, sub, stream online)
- [ ] Notification preferences per user
- [ ] In-app notification feed

### Frontend
- [ ] Notification bell + dropdown
- [ ] Notification preferences page
- [ ] Push notification opt-in
- [ ] Mobile responsive pass (all pages)
- [ ] PWA manifest + service worker
- [ ] Dark/light theme
- [ ] Loading states, error boundaries, empty states
- [ ] Accessibility audit (keyboard nav, screen reader)

### Tests
- [ ] Integration: Stream online → follower notified
- [ ] E2E: Enable notifications, receive in-app notification

---

## Phase 9: Raids, Polls & Advanced Features (Week 12)
**Goal:** Community features that drive engagement

- [ ] Raids (send viewers to another channel)
- [ ] Polls (create/vote in chat)
- [ ] Predictions (bet channel points)
- [ ] Channel points system (earn by watching, spend on rewards)
- [ ] Whispers (private DMs between users)
- [ ] Co-streaming (multi-stream view)
- [ ] Host mode (display another stream on your channel when offline)

---

## Phase 10: Production Deployment (Week 13+)
**Goal:** Deploy to production, monitoring, scaling

- [ ] Dockerfiles for all services (multi-stage builds)
- [ ] Kubernetes manifests (or Docker Swarm)
- [ ] Nginx config (SSL, routing, WebSocket upgrade)
- [ ] CDN setup (Cloudflare)
- [ ] Database: managed PostgreSQL (Neon/Supabase/RDS)
- [ ] Redis: managed (Upstash/ElastiCache)
- [ ] S3: Cloudflare R2 or AWS S3
- [ ] Monitoring: Prometheus + Grafana
- [ ] Logging: structured JSON → Loki or CloudWatch
- [ ] Error tracking: Sentry
- [ ] Rate limiting: Cloudflare WAF + app-level
- [ ] Backup strategy: DB snapshots, S3 versioning
- [ ] Load testing: k6 scripts for all critical paths

---

## Testing Strategy

### Unit Tests (Vitest)
- Domain entities and value objects
- Validation logic (Zod schemas)
- Utility functions
- State management (Zustand stores)

### Integration Tests (Vitest + Supertest)
- API endpoints (full request/response cycle)
- Database operations (Drizzle + test DB)
- WebSocket connections (ws client)
- Redis pub/sub flows
- Stripe webhook handling

### E2E Tests (Playwright)
- User registration + login
- Channel creation + customization
- Live stream viewing
- Chat interaction
- Subscription purchase
- Creator dashboard

### Load Tests (k6)
- HLS video serving (concurrent viewers)
- WebSocket chat (concurrent connections + messages)
- API endpoints (requests/sec)
- RTMP ingest (concurrent streams)

### Test Infrastructure
- Docker Compose for test dependencies
- Separate test database (auto-migrated)
- Stripe test mode
- Mock RTMP stream (FFmpeg test source)
- GitHub Actions: run all tests on PR
