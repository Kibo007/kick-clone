# API Specification

## Base URL
```
Production: https://api.streampulse.tv/v1
Development: http://localhost:4000/v1
```

## Authentication
All authenticated endpoints require:
```
Cookie: access_token=<JWT>
```
Or for WebSocket:
```
wss://chat.streampulse.tv?token=<JWT>
```

---

## Identity

### POST /auth/register
```json
// Request
{ "email": "user@example.com", "username": "cool_streamer", "password": "securepass123" }
// Response 201
{ "user": { "id": "usr_xxx", "username": "cool_streamer", "email": "user@example.com" } }
// Sets httpOnly cookies: access_token, refresh_token
```

### POST /auth/login
```json
// Request
{ "email": "user@example.com", "password": "securepass123" }
// Response 200
{ "user": { "id": "usr_xxx", "username": "cool_streamer" } }
```

### POST /auth/logout
```json
// Response 200
{ "ok": true }
// Clears cookies
```

### POST /auth/refresh
```json
// Response 200 (new access_token cookie set)
{ "ok": true }
```

### GET /auth/oauth/:provider (google, discord)
→ Redirects to OAuth provider

### GET /auth/oauth/:provider/callback
→ Handles OAuth callback, sets cookies, redirects to app

### GET /users/me
```json
// Response 200
{ "id": "usr_xxx", "username": "cool_streamer", "displayName": "Cool Streamer", "avatar": "https://...", "bio": "...", "email": "...", "emailVerified": true, "createdAt": "..." }
```

### PATCH /users/me
```json
// Request (all optional)
{ "displayName": "New Name", "bio": "New bio", "avatar": "<file upload>" }
// Response 200
{ "user": { ... } }
```

### GET /users/:username
```json
// Response 200 (public profile)
{ "id": "usr_xxx", "username": "cool_streamer", "displayName": "Cool Streamer", "avatar": "...", "bio": "..." }
```

---

## Channels

### POST /channels
```json
// Request
{ "slug": "mystream" }
// Response 201
{ "channel": { "id": "ch_xxx", "slug": "mystream", "ownerId": "usr_xxx" } }
```

### GET /channels/:slug
```json
// Response 200
{
  "id": "ch_xxx", "slug": "mystream", "ownerId": "usr_xxx",
  "title": "Welcome to my stream!", "description": "...",
  "banner": "https://...", "isLive": true,
  "currentStream": { "id": "str_xxx", "title": "Gaming!", "viewerCount": 1234, "startedAt": "..." },
  "category": { "id": "cat_xxx", "name": "Fortnite", "slug": "fortnite" },
  "followerCount": 50000, "subscriberCount": 500,
  "panels": [{ "title": "About", "content": "...", "imageUrl": null }]
}
```

### PATCH /channels/:id
```json
// Request (owner only)
{ "title": "New title", "description": "...", "categoryId": "cat_xxx", "chatMode": "slow" }
```

### GET /channels/:id/followers?limit=20&cursor=xxx
### GET /channels/:id/clips?limit=20&sort=popular
### GET /channels/:id/vods?limit=20

---

## Following

### POST /follows/:channelId
```json
// Response 201
{ "followedAt": "..." }
```

### DELETE /follows/:channelId
```json
// Response 200
{ "ok": true }
```

### GET /follows
```json
// Response 200 (current user's follows)
{ "follows": [{ "channel": { "id": "ch_xxx", "slug": "...", "isLive": true }, "followedAt": "..." }] }
```

---

## Streams

### POST /channels/:id/stream-key
```json
// Response 201 (owner only, shown ONCE)
{ "key": "live_xxxxxxxxxxxx", "serverUrl": "rtmp://ingest.streampulse.tv/live" }
```

### GET /streams/live?category=fortnite&sort=viewers&limit=20&cursor=xxx
```json
// Response 200
{ "streams": [{ "id": "str_xxx", "channel": { ... }, "title": "...", "viewerCount": 1234, "thumbnail": "...", "category": { ... }, "startedAt": "..." }], "cursor": "xxx" }
```

### GET /streams/:id
```json
// Response 200
{ "id": "str_xxx", "channelId": "ch_xxx", "title": "...", "viewerCount": 1234, "hlsUrl": "https://cdn.../stream.m3u8", ... }
```

---

## Categories

### GET /categories?sort=viewers&limit=50
```json
{ "categories": [{ "id": "cat_xxx", "name": "Just Chatting", "slug": "just-chatting", "coverImage": "...", "viewerCount": 500000, "streamCount": 15000 }] }
```

### GET /categories/:slug
### GET /categories/:slug/streams?sort=viewers&limit=20&cursor=xxx

---

## Chat (WebSocket)

### Connect
```
wss://chat.streampulse.tv?token=<JWT>
```

### Client → Server Messages
```json
{ "type": "join", "channelId": "ch_xxx" }
{ "type": "leave", "channelId": "ch_xxx" }
{ "type": "message", "channelId": "ch_xxx", "content": "Hello world!" }
{ "type": "command", "channelId": "ch_xxx", "command": "ban", "target": "username", "reason": "spam" }
```

### Server → Client Messages
```json
{ "type": "message", "id": "msg_xxx", "channelId": "ch_xxx", "user": { "id": "usr_xxx", "username": "viewer1", "displayName": "Viewer 1", "badges": ["subscriber"] }, "content": "Hello!", "emotes": [{ "code": "Kappa", "url": "..." }], "timestamp": "..." }
{ "type": "system", "channelId": "ch_xxx", "content": "viewer1 has been timed out for 5 minutes" }
{ "type": "delete", "messageId": "msg_xxx" }
{ "type": "viewers", "channelId": "ch_xxx", "count": 1234 }
{ "type": "sub", "channelId": "ch_xxx", "user": { ... }, "tier": 1, "isGift": false }
{ "type": "raid", "channelId": "ch_xxx", "from": { "slug": "raider", "viewerCount": 500 } }
```

---

## Clips

### POST /clips
```json
// Request
{ "streamId": "str_xxx", "title": "Insane play!", "startOffset": 3600, "duration": 30 }
// Response 201 (async — clip processed in background)
{ "clipId": "clip_xxx", "status": "processing" }
```

### GET /clips/:id
### GET /clips/trending?limit=20

---

## Subscriptions

### POST /subscriptions
```json
// Request
{ "channelId": "ch_xxx", "tier": 1 }
// Response 200
{ "checkoutUrl": "https://checkout.stripe.com/..." }
```

### POST /subscriptions/gift
```json
// Request
{ "channelId": "ch_xxx", "tier": 1, "recipientUsername": "lucky_viewer" }
// Response 200
{ "checkoutUrl": "https://checkout.stripe.com/..." }
```

### GET /subscriptions (current user's active subs)
### DELETE /subscriptions/:id (cancel)

---

## Donations

### POST /donations
```json
// Request
{ "channelId": "ch_xxx", "amount": 500, "currency": "USD", "message": "Love the stream!" }
// Response 200
{ "clientSecret": "pi_xxx_secret_xxx" }
```

---

## Search

### GET /search?q=fortnite&type=channels,categories,clips&limit=10
```json
{
  "channels": [{ ... }],
  "categories": [{ ... }],
  "clips": [{ ... }]
}
```

---

## Notifications

### GET /notifications?limit=20&cursor=xxx
### PATCH /notifications/:id (mark read)
### PATCH /notifications/read-all

---

## Webhooks (for integrations)

### POST /webhooks
```json
// Request
{ "url": "https://myapp.com/webhook", "events": ["stream.online", "stream.offline", "follow"] }
```

Events: `stream.online`, `stream.offline`, `follow`, `subscribe`, `donation`, `raid`
