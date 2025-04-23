# Practice Problems Bank

> A bank of practice prompts to test yourself with. The [36 case studies](../../12-case-studies/README.md)
> are your worked examples; this is your *exam*. Some problems here are fully worked (novel designs not in
> the case studies); the rest is a large prompt list — attempt each cold, then check yourself against the
> rubric or the linked case study.

**How to use:** pick a problem, set a 45-minute timer, design it **cold and out loud** following the
[framework](../../11-interview-framework/01-the-framework.md), then grade yourself with the
[self-grading checklist](../05-self-grading-checklist.md). Space your redos (see [how to practice](../01-how-to-practice.md)).

---

## Fully-worked problems (novel — not in the case studies)

These come with a solution so you can calibrate on problems you haven't already read:

| # | Problem | Twist it tests |
| --- | --- | --- |
| 1 | [Design a Digital Wallet](./01-digital-wallet.md) | Balance correctness, idempotent transfers, ledger |
| 2 | [Design a Coupon / Discount Service](./02-coupon-service.md) | Redemption limits under concurrency, abuse |
| 3 | [Design an Online Judge (LeetCode)](./03-online-judge.md) | Sandboxed untrusted code execution at scale |
| 4 | [Design a Live-Streaming Comments System](./04-live-comments.md) | Real-time fan-out to millions of viewers |

---

## Prompt list — attempt cold, check against the linked case study

### Tier 1 (warm-ups)
- Design a URL shortener → [solution](../../12-case-studies/01-url-shortener.md)
- Design Pastebin → [solution](../../12-case-studies/02-pastebin.md)
- Design a rate limiter → [solution](../../12-case-studies/03-rate-limiter.md)
- Design a distributed unique ID generator → [Unique IDs](../../02-building-blocks/16-unique-id-generation.md)
- Design a parking lot (OOP/LLD) → [solution](../../12-case-studies/07-parking-lot.md)
- Design an elevator system (LLD) → apply the [LLD framework](../../11-interview-framework/10-low-level-design.md)
- Design a vending machine (LLD) → apply the [LLD framework](../../11-interview-framework/10-low-level-design.md)

### Tier 2 (core)
- Design Twitter → [solution](../../12-case-studies/08-twitter.md)
- Design Instagram → [solution](../../12-case-studies/09-instagram.md)
- Design a chat app (WhatsApp) → [solution](../../12-case-studies/11-chat-system.md)
- Design a notification system → [solution](../../12-case-studies/06-notification-system.md)
- Design a news feed → [solution](../../12-case-studies/10-news-feed.md)
- Design typeahead/autocomplete → [solution](../../12-case-studies/16-typeahead.md)
- Design a web crawler → [solution](../../12-case-studies/05-web-crawler.md)
- Design a distributed cache → [solution](../../12-case-studies/17-distributed-cache.md)
- Design a job scheduler → [solution](../../12-case-studies/18-job-scheduler.md)
- Design a leaderboard → [solution](../../12-case-studies/29-leaderboard.md)
- Design a ticketing system (BookMyShow) → [solution](../../12-case-studies/21-ticketing-system.md)
- Design a hotel booking system → [solution](../../12-case-studies/22-hotel-booking.md)
- Design a feature flag service → [solution](../../12-case-studies/34-feature-flag-service.md)
- Design a metrics/monitoring system → [solution](../../12-case-studies/25-metrics-system.md)
- Design a log aggregation system → [solution](../../12-case-studies/27-log-aggregation.md)
- Design a CI/CD platform → [solution](../../12-case-studies/35-ci-cd-platform.md)

### Tier 3 (hard / senior)
- Design a ride-hailing service (Uber) → [solution](../../12-case-studies/14-ride-hailing.md)
- Design a food delivery service → [solution](../../12-case-studies/15-food-delivery.md)
- Design a video streaming service (YouTube) → [solution](../../12-case-studies/12-video-streaming.md)
- Design a file storage/sync service (Dropbox) → [solution](../../12-case-studies/13-file-storage.md)
- Design a distributed key-value store (Dynamo) → [solution](../../12-case-studies/04-key-value-store.md)
- Design a message queue (Kafka) → [solution](../../12-case-studies/26-message-queue-design.md)
- Design Google Search → [solution](../../12-case-studies/23-google-search.md)
- Design Google Maps → [solution](../../12-case-studies/24-google-maps.md)
- Design an e-commerce platform (Amazon) → [solution](../../12-case-studies/19-e-commerce.md)
- Design a payment system (Stripe) → [solution](../../12-case-studies/20-payment-system.md)
- Design an ad click aggregator → [solution](../../12-case-studies/28-ad-click-aggregator.md)
- Design collaborative editing (Google Docs) → [solution](../../12-case-studies/30-collaborative-editing.md)
- Design a stock exchange → [solution](../../12-case-studies/31-stock-exchange.md)
- Design a fraud detection system → [solution](../../12-case-studies/32-fraud-detection.md)
- Design a recommendation system → [solution](../../12-case-studies/33-recommendation-system.md)
- Design a multiplayer game server → [solution](../../12-case-studies/36-multiplayer-game.md)

### Extra prompts (no written solution — apply the patterns)
Design: an email service (Gmail) · a calendar (Google Calendar) · a code-hosting service (GitHub) ·
a music streaming service (Spotify) · a Q&A site (Quora/Stack Overflow) · a delivery-tracking system ·
a URL/website uptime monitor · a distributed lock service · a CDN · a DNS system · an OAuth/SSO service ·
an A/B testing platform · a comment system · a "nearby friends" feature · a photo-sharing app ·
a video-conferencing service (Zoom) · a search-suggestions ranking system · a shopping cart service ·
a subscription-billing system · a content-moderation pipeline.

🚨 For the extra prompts, you *won't* find a write-up — that's the point. By now you should be able to
**derive** them from the [recurring patterns](../../12-case-studies/README.md#the-recurring-patterns). If you
can design "Spotify" by recognizing it's Instagram's media pipeline + a recommendation system, you've got it.

---

## Further reading

- [How to Practice](../01-how-to-practice.md) — the practice loop and study plan
- [Self-Grading Checklist](../05-self-grading-checklist.md) — score your attempts
- [Case Studies](../../12-case-studies/README.md) — the worked examples
