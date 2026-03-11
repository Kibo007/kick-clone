# Kick.com — Platform Analysis

## Overview

Kick.com is a live streaming platform launched in December 2022, positioned as a Twitch competitor. It's backed by Easygo Entertainment (Stake.com). Key differentiators: 95/5 revenue split for streamers (vs Twitch's 50/50), looser moderation, and gambling content allowed.

As of Q3 2025, Kick is the **4th most-watched** livestreaming platform behind YouTube, TikTok, and Twitch (StreamCharts data).

---

## Core Features

### 1. Live Streaming
- **RTMP ingest** — streamers push via OBS/Streamlabs using a stream key
- **Adaptive bitrate** — HLS with multiple quality levels (1080p60, 720p60, 480p, 360p)
- **Ultra-low latency** mode (~2-3 seconds)
- **DVR/Rewind** — viewers can rewind live streams
- **Stream clips** — viewers clip moments (30s-60s)
- **VODs** — automatic recording of past broadcasts
- **Co-streaming** — multiple streamers in one view

### 2. Chat System
- **Real-time chat** alongside stream (WebSocket-based)
- **Emotes** — custom channel emotes, global emotes, 7TV/BTTV integration
- **Chat modes** — emote-only, slow mode, subscriber-only, followers-only
- **Moderation** — bans, timeouts, mod tools, AutoMod
- **Raids** — send your audience to another streamer
- **Polls & predictions** — interactive viewer engagement
- **Chat badges** — subscriber, mod, VIP, OG, staff badges

### 3. Channel/Streamer Features
- **Channel page** — banner, avatar, bio, social links, schedule
- **Categories/Tags** — games, IRL, Just Chatting, etc.
- **Clips gallery** — best moments from streams
- **VOD archive** — past broadcasts
- **Channel panels** — customizable info sections below stream
- **Stream schedule** — weekly schedule display
- **Channel points/rewards** — viewer engagement system
- **Subscriber emotes** — tiered custom emotes for subs

### 4. Discovery & Browse
- **Homepage** — featured streams, categories, recommended
- **Browse by category** — game/topic directory with viewer counts
- **Search** — streamers, categories, clips, VODs
- **Recommended streams** — algorithmic + editorial
- **Tags** — language, content type, game-specific
- **Trending** — currently popular streams/clips

### 5. User System
- **Registration** — email, OAuth (Google, Apple)
- **User profiles** — avatar, bio, following list
- **Following** — follow channels, get notifications
- **Subscriptions** — paid monthly subscriptions ($4.99/mo)
- **Gifted subs** — buy subs for other viewers
- **Kick coins** — virtual currency for tipping
- **Watch history** — recently watched streams
- **Whispers/DMs** — private messaging between users

### 6. Monetization
- **Subscriptions** — $4.99/mo, 95% goes to streamer
- **Gifted subs** — gift subs to random viewers
- **Kick coins** — purchase with real money, tip streamers
- **Bits/Tips** — direct monetary tips
- **Stream sponsorships** — brand deals (platform-facilitated)
- **Ad revenue** — pre-roll and mid-roll ads (limited currently)

### 7. Moderation & Safety
- **AutoMod** — AI-powered automatic moderation
- **Chat filters** — word/phrase blacklists
- **Mod dashboard** — dedicated mod tools interface
- **Report system** — report streams/users/chat
- **Age-gating** — 18+ content warnings
- **Ban appeals** — process for banned users
- **Community guidelines** — published rules

### 8. Mobile & Apps
- **iOS app** — full-featured mobile app
- **Android app** — full-featured mobile app
- **Android TV / tvOS** — living room experience
- **PWA** — progressive web app support
- **Mobile streaming** — stream directly from phone

### 9. Creator Dashboard
- **Analytics** — viewer counts, chat activity, revenue, growth
- **Stream manager** — title, category, tags, go-live controls
- **Mod management** — add/remove mods, configure AutoMod
- **Revenue dashboard** — earnings, payouts, sub counts
- **Alerts & overlays** — integration with StreamElements/Streamlabs
- **Stream key management** — generate/reset stream keys
- **Clip management** — approve/delete clips from your channel

### 10. API & Integrations
- **Public API** — channel info, streams, categories, chat
- **Webhook events** — stream online/offline, new follower, new sub
- **OBS integration** — stream key, alerts
- **Bot support** — chat bots via API
- **7TV/BTTV emote integration**

---

## Technical Architecture (Inferred)

### Frontend
- **SPA** — Single Page Application (React-like framework)
- **HLS.js** — for adaptive video playback
- **WebSocket** — real-time chat connection
- **CDN** — static assets + video delivery via global CDN
- **Responsive** — mobile-first design

### Backend
- **Microservices** — separate services for auth, chat, media, API
- **RTMP Server** — receives stream from OBS
- **Transcoding pipeline** — FFmpeg for multi-bitrate HLS
- **Object storage** — VODs, clips, thumbnails on S3/equivalent
- **WebSocket servers** — clustered chat servers with Redis Pub/Sub
- **CDN** — Cloudflare or equivalent for global delivery
- **Database** — PostgreSQL or similar for relational data
- **Cache** — Redis for sessions, real-time data, leaderboards
- **Search** — Elasticsearch/Meilisearch for discovery
- **Queue** — message queue for async tasks (transcoding, notifications)

### Scale Considerations
- Chat can handle 100K+ concurrent viewers per channel
- Video transcoding is the most compute-intensive part
- CDN costs dominate at scale
- WebSocket connection management is critical

---

## UI/UX Breakdown

### Color Scheme
- **Primary:** #53FC18 (neon green)
- **Background:** #0E0E10 (near-black)
- **Surface:** #18181B (dark gray)
- **Text:** #EFEFF1 (off-white)
- **Accent:** #53FC18 (green for CTAs, live indicators)

### Layout
- **Sidebar** (left) — followed channels, recommended
- **Main content** — stream player + chat (right sidebar on stream pages)
- **Top nav** — search, browse, notifications, user menu
- **Stream page** — 70/30 split (player/chat), info below

### Key UI Components
- Video player with theatre/fullscreen modes
- Chat window with emote picker
- Channel cards with live thumbnail, viewer count, category
- Category cards with game art and viewer counts
- Clip cards with thumbnail and duration
- Subscription/tip modals
- Notification dropdown
- User settings pages
