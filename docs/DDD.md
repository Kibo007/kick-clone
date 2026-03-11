# Domain-Driven Design

## Bounded Contexts

```
┌─────────────┐  ┌──────────────┐  ┌─────────────┐  ┌──────────────┐
│  Identity   │  │  Streaming   │  │    Chat      │  │  Monetization│
│  Context    │  │  Context     │  │    Context   │  │  Context     │
├─────────────┤  ├──────────────┤  ├─────────────┤  ├──────────────┤
│ User        │  │ Channel      │  │ ChatRoom    │  │ Subscription │
│ Session     │  │ Stream       │  │ Message     │  │ Donation     │
│ OAuth       │  │ VOD          │  │ Emote       │  │ KickCoin     │
│ Profile     │  │ Clip         │  │ Ban/Timeout │  │ Payout       │
│ Follow      │  │ Category     │  │ ChatBadge   │  │ Transaction  │
└─────────────┘  │ StreamKey    │  │ Poll        │  └──────────────┘
                 └──────────────┘  │ Prediction  │
                                   └─────────────┘
┌─────────────┐  ┌──────────────┐
│  Discovery  │  │ Notification │
│  Context    │  │ Context      │
├─────────────┤  ├──────────────┤
│ Search      │  │ Notification │
│ Recommend   │  │ Preference   │
│ Trending    │  │ PushSub      │
│ Tag         │  │ EmailQueue   │
└─────────────┘  └──────────────┘
```

## Context Map (Relationships)

```
Identity ←── upstream ──→ all contexts (user identity is shared)
Streaming ←── events ──→ Chat (stream online → open chat room)
Streaming ←── events ──→ Discovery (stream online → update browse)
Streaming ←── events ──→ Notification (stream online → notify followers)
Monetization ←── events ──→ Chat (new sub → chat alert)
Monetization ←── events ──→ Notification (payout ready → email)
Chat ←── events ──→ Monetization (tip message → create transaction)
```

---

## 1. Identity Context

### Aggregates

#### User (Aggregate Root)
```typescript
// packages/domain/src/identity/user.entity.ts

interface UserId extends BrandedId<'UserId'> {}

interface User {
  id: UserId;
  username: string;              // unique, 3-25 chars, alphanumeric + _
  email: Email;                  // value object
  displayName: string;
  avatar: Url | null;
  bio: string;
  role: UserRole;                // USER | MOD | ADMIN | STAFF
  emailVerified: boolean;
  createdAt: Date;
  updatedAt: Date;
}

// Value Objects
type Email = Brand<string, 'Email'>;        // validated email
type Username = Brand<string, 'Username'>;  // validated username

// Domain Events
type UserRegistered = { userId: UserId; email: Email; username: string };
type UserProfileUpdated = { userId: UserId; changes: Partial<UserProfile> };
type UserBanned = { userId: UserId; reason: string; expiresAt: Date | null };
```

#### Follow (Aggregate)
```typescript
interface Follow {
  followerId: UserId;
  channelId: ChannelId;
  notificationsEnabled: boolean;
  followedAt: Date;
}

// Domain Events
type UserFollowed = { followerId: UserId; channelId: ChannelId };
type UserUnfollowed = { followerId: UserId; channelId: ChannelId };
```

---

## 2. Streaming Context

### Aggregates

#### Channel (Aggregate Root)
```typescript
interface ChannelId extends BrandedId<'ChannelId'> {}

interface Channel {
  id: ChannelId;
  ownerId: UserId;
  slug: string;                 // URL-friendly unique name
  title: string;
  description: string;
  banner: Url | null;
  isLive: boolean;
  currentStream: StreamId | null;
  categoryId: CategoryId | null;
  language: Language;
  isMature: boolean;
  chatMode: ChatMode;
  followerCount: number;
  subscriberCount: number;
  panels: ChannelPanel[];
  schedule: WeeklySchedule | null;
  createdAt: Date;
}

// Value Objects
type ChatMode = 'all' | 'followers' | 'subscribers' | 'emoteOnly' | 'slow';
type Language = Brand<string, 'Language'>; // ISO 639-1
```

#### Stream (Aggregate Root)
```typescript
interface StreamId extends BrandedId<'StreamId'> {}

interface Stream {
  id: StreamId;
  channelId: ChannelId;
  title: string;
  categoryId: CategoryId | null;
  tags: Tag[];
  status: StreamStatus;         // LIVE | ENDED
  startedAt: Date;
  endedAt: Date | null;
  peakViewers: number;
  averageViewers: number;
  thumbnail: Url | null;
  vodId: VodId | null;          // linked after stream ends
}

// Domain Events
type StreamStarted = { streamId: StreamId; channelId: ChannelId; title: string };
type StreamEnded = { streamId: StreamId; channelId: ChannelId; duration: number };
type ViewerCountUpdated = { streamId: StreamId; count: number };
```

#### VOD (Aggregate)
```typescript
interface Vod {
  id: VodId;
  streamId: StreamId;
  channelId: ChannelId;
  title: string;
  duration: number;             // seconds
  url: Url;                     // S3 URL
  thumbnailUrl: Url;
  viewCount: number;
  createdAt: Date;
  expiresAt: Date;              // auto-delete after X days
}
```

#### Clip (Aggregate)
```typescript
interface Clip {
  id: ClipId;
  streamId: StreamId;
  channelId: ChannelId;
  creatorId: UserId;
  title: string;
  startOffset: number;          // seconds into stream
  duration: number;             // 5-60 seconds
  url: Url;
  thumbnailUrl: Url;
  viewCount: number;
  createdAt: Date;
}
```

#### StreamKey (Aggregate)
```typescript
interface StreamKey {
  channelId: ChannelId;
  key: HashedStreamKey;         // bcrypt hashed, shown once
  serverUrl: string;            // rtmp://ingest.streampulse.tv/live
  createdAt: Date;
}
```

---

## 3. Chat Context

### Aggregates

#### ChatRoom (Aggregate Root)
```typescript
interface ChatRoom {
  channelId: ChannelId;
  mode: ChatMode;
  slowModeInterval: number;     // seconds between messages (0 = off)
  followersOnlyMinutes: number; // 0 = off, N = must follow for N min
  subscriberOnly: boolean;
  emoteOnly: boolean;
}
```

#### ChatMessage (Entity)
```typescript
interface ChatMessage {
  id: MessageId;
  channelId: ChannelId;
  userId: UserId;
  content: string;
  emotes: EmoteReference[];
  badges: Badge[];
  isDeleted: boolean;
  createdAt: Date;
}

// Domain Events
type MessageSent = { messageId: MessageId; channelId: ChannelId; userId: UserId; content: string };
type MessageDeleted = { messageId: MessageId; channelId: ChannelId; moderatorId: UserId };
type UserTimedOut = { channelId: ChannelId; userId: UserId; duration: number; reason: string };
type UserBannedFromChat = { channelId: ChannelId; userId: UserId; reason: string };
```

#### Emote (Entity)
```typescript
interface Emote {
  id: EmoteId;
  code: string;               // :PogChamp:
  imageUrl: Url;
  scope: EmoteScope;           // GLOBAL | CHANNEL | SUBSCRIBER
  channelId: ChannelId | null; // null for global
  tier: SubTier | null;        // for subscriber emotes
}
```

---

## 4. Monetization Context

### Aggregates

#### Subscription (Aggregate Root)
```typescript
interface Subscription {
  id: SubscriptionId;
  subscriberId: UserId;
  channelId: ChannelId;
  tier: SubTier;               // TIER_1 ($4.99) | TIER_2 ($9.99) | TIER_3 ($24.99)
  status: SubStatus;           // ACTIVE | CANCELLED | EXPIRED
  isGift: boolean;
  gifterId: UserId | null;
  startedAt: Date;
  expiresAt: Date;
  renewsAt: Date | null;
  stripeSubscriptionId: string;
}

// Domain Events
type UserSubscribed = { subId: SubscriptionId; subscriberId: UserId; channelId: ChannelId; tier: SubTier };
type SubGifted = { gifterId: UserId; recipientId: UserId; channelId: ChannelId; tier: SubTier };
type SubCancelled = { subId: SubscriptionId };
type SubRenewed = { subId: SubscriptionId };
```

#### Donation / Tip (Aggregate)
```typescript
interface Donation {
  id: DonationId;
  senderId: UserId;
  channelId: ChannelId;
  amount: Money;               // value object { amount: number; currency: 'USD' }
  message: string | null;
  createdAt: Date;
}
```

#### Payout (Aggregate)
```typescript
interface Payout {
  id: PayoutId;
  channelId: ChannelId;
  amount: Money;
  status: PayoutStatus;        // PENDING | PROCESSING | COMPLETED | FAILED
  period: DateRange;
  breakdown: PayoutBreakdown;  // { subs: Money; tips: Money; ads: Money }
  requestedAt: Date;
  completedAt: Date | null;
}
```

---

## 5. Discovery Context

### Aggregates

#### Category (Aggregate Root)
```typescript
interface Category {
  id: CategoryId;
  name: string;                 // "Just Chatting", "Fortnite"
  slug: string;
  coverImage: Url;
  viewerCount: number;          // live aggregate
  streamCount: number;          // live aggregate
  tags: Tag[];
}
```

#### SearchIndex (Service)
```typescript
// Meilisearch indexes
// - channels: { id, slug, displayName, categoryName, isLive, viewerCount }
// - categories: { id, name, slug, viewerCount }
// - clips: { id, title, channelName, categoryName, viewCount }
```

---

## Domain Events (Cross-Context)

```typescript
// Event bus (Redis Pub/Sub channels)
const DOMAIN_EVENTS = {
  'identity.user.registered': UserRegistered,
  'identity.user.followed': UserFollowed,
  'streaming.stream.started': StreamStarted,
  'streaming.stream.ended': StreamEnded,
  'chat.message.sent': MessageSent,
  'monetization.user.subscribed': UserSubscribed,
  'monetization.sub.gifted': SubGifted,
  'monetization.donation.sent': DonationSent,
} as const;
```

---

## Application Services (Use Cases)

### Identity
- `RegisterUser(email, username, password)`
- `LoginUser(email, password)` → JWT
- `OAuthLogin(provider, code)` → JWT
- `UpdateProfile(userId, changes)`
- `FollowChannel(userId, channelId)`
- `UnfollowChannel(userId, channelId)`

### Streaming
- `CreateChannel(userId, slug)`
- `UpdateChannel(channelId, changes)`
- `GenerateStreamKey(channelId)` → key (shown once)
- `AuthenticateStream(streamKey)` → channelId (RTMP auth)
- `StartStream(channelId, title, categoryId)`
- `EndStream(streamId)`
- `CreateClip(userId, streamId, startOffset, duration, title)`

### Chat
- `SendMessage(userId, channelId, content)`
- `DeleteMessage(modId, messageId)`
- `TimeoutUser(modId, channelId, userId, duration, reason)`
- `BanUser(modId, channelId, userId, reason)`
- `SetChatMode(channelId, mode)`

### Monetization
- `Subscribe(userId, channelId, tier)` → Stripe checkout
- `GiftSub(gifterId, channelId, tier, recipientId?)`
- `SendDonation(userId, channelId, amount, message)`
- `RequestPayout(channelId)`
- `ProcessPayout(payoutId)`

### Discovery
- `Search(query, type, filters)`
- `GetTrending(category?, limit)`
- `GetRecommended(userId, limit)`
- `BrowseCategory(categoryId, sort, limit, offset)`
