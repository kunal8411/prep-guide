# HLD Practice Problems: Full Worked Designs

Each problem follows the same eight steps you should follow in the room: **requirements → estimates → API → data model → diagram → deep dives → bottlenecks and trade-offs → follow-up questions**. Hard ideas get an **"In plain words"** box so you can explain them simply, which interviewers like.

The numbers are illustrative. What matters is that you **show the arithmetic** and **use the result to make a decision** (for example: "40K reads a second, so we need a cache").

---

## Contents

**Part A: How to play the round**
- A1. Running the 45-minute round (time split and phrases to say)
- A2. Numbers cheat sheet for estimates

**Part B: Core**
1. URL shortener
2. Rate limiter
3. Notification system
4. Distributed key-value store / cache
5. Unique ID generator

**Part C: Social and real-time**
6. Chat app (WhatsApp)
7. News feed (Instagram / Twitter)
8. Search autocomplete
9. Leaderboard

**Part D: Booking, commerce and payments**
10. Ticket booking (BookMyShow)
11. E-commerce checkout and flash sale
12. Payment system
13. Ride-hailing (Uber)
14. Hotel booking

**Part E: Data and media**
15. File storage and sync (Dropbox)
16. Video streaming (YouTube)
17. Web crawler
18. Log and metrics pipeline

**Part F: Platform**
19. Distributed job scheduler
20. Collaborative editor (Google Docs)
21. LLM chatbot / document processor

---

# PART A: HOW TO PLAY THE ROUND

## A1. Running the 45-minute round

### Time split

| Minutes | Step | What you produce |
|---|---|---|
| 0–5 | **Requirements** | 4–6 functional requirements, 4–6 non-functional ones (scale, latency, availability, consistency), and what is **out of scope** |
| 5–10 | **Estimates** | QPS (average and peak), storage per year, bandwidth, cache size. One line each, then a **conclusion** |
| 10–15 | **API** | 3–6 endpoints with request and response |
| 15–20 | **Data model and DB choice** | Tables or documents, keys, indexes, and *why* this database |
| 20–28 | **High-level diagram** | Clients → LB/gateway → services → caches, queues, databases, blob store, CDN |
| 28–40 | **Deep dives** | 2–3 hard parts, chosen by you or the interviewer |
| 40–45 | **Bottlenecks and trade-offs** | Single points of failure, hot spots, what breaks at 10× scale, monitoring |

### Phrases that help

- **Opening:** "Before I design anything, let me pin down the requirements so I solve the right problem."
- **Scoping:** "I'll keep payments and auth out of scope unless you want me to go there. Is that fine?"
- **Estimates:** "Let me do a quick estimate, mainly to decide whether reads need a cache and whether one database is enough."
- **Choosing:** "I'm choosing X over Y because of A. The cost is B, which is fine here because C."
- **Simple first:** "Let me draw the simple version that works, then scale it."
- **Handing control over:** "These are the parts I think are hardest: A, B and C. Which would you like me to go deep on?"
- **Failure:** "What happens if this component dies? ..."
- **Closing:** "To summarise: the design handles X with Y. At 10× scale the first thing to break would be Z, and I'd fix it with W."

### Habits interviewers score

1. **Ask before designing.** Jumping into boxes is the most common reason people fail.
2. **Every number leads to a decision.** "So we need sharding" or "so one Postgres is fine."
3. **Name trade-offs.** No design is free. Say what you gave up.
4. **Drive the conversation.** Don't wait to be told what to do next.
5. **Know one thing deeply.** For each problem there's a "money" deep dive (listed in each section below).

---

## A2. Numbers cheat sheet

### Time and traffic

| Fact | Value |
|---|---|
| Seconds in a day | 86,400 ≈ **10⁵** (round up, makes maths easy) |
| Seconds in a month | ≈ 2.5 × 10⁶ |
| Seconds in a year | ≈ 3 × 10⁷ |
| 1M requests/day | ≈ **12 QPS** |
| 100M requests/day | ≈ 1,200 QPS |
| 1B requests/day | ≈ 12,000 QPS |
| Peak QPS | 2–3× average (10× for flash sales or live events) |

**Formula:** `QPS = daily active users × actions per user per day / 10⁵`.

### Sizes

| Item | Size |
|---|---|
| char (ASCII) | 1 byte |
| int / bigint | 4 / 8 bytes |
| UUID | 16 bytes (36 as text) |
| Tweet / short text row | ~300 bytes – 1 KB |
| Metadata row | ~1 KB |
| Image (compressed) | 200 KB – 2 MB |
| 1 minute of HD video | ~50–100 MB raw upload, ~10–20 MB per encoded rendition |

Powers: 10³ = KB, 10⁶ = MB, 10⁹ = GB, 10¹² = TB, 10¹⁵ = PB.

### Latency (rough, memorise the order of magnitude)

| Operation | Time |
|---|---|
| L1 cache / RAM access | ~1 ns / ~100 ns |
| Redis GET in same datacenter | ~0.5–1 ms |
| SSD random read | ~100 µs |
| DB indexed query | 1–10 ms |
| Round trip within a datacenter | ~0.5 ms |
| Round trip across a continent / across the world | ~30–80 ms / ~150 ms |
| Read 1 MB sequentially from RAM / SSD / network (1 Gbps) | ~10 µs / ~1 ms / ~10 ms |

### What one box can do (rough, to decide "do we need more?")

| Component | Ballpark |
|---|---|
| Stateless app server (Node/.NET/Go) | 1K–10K simple requests/sec |
| PostgreSQL/MySQL single primary | ~5K–20K writes/sec simple rows, 10K–50K reads/sec with indexes |
| Redis single node | ~100K ops/sec |
| Kafka broker | hundreds of MB/sec, ~1M small messages/sec per cluster easily |
| One WebSocket server | ~50K–100K concurrent connections (tuned, more) |
| Single SQL table comfortable | up to a few hundred million rows / ~1–2 TB |

### Availability

| Nines | Downtime per year |
|---|---|
| 99% | 3.65 days |
| 99.9% | 8.8 hours |
| 99.99% | 52 minutes |
| 99.999% | 5 minutes |

Two components in series: multiply availabilities (99.9% × 99.9% = 99.8%). Two redundant copies in parallel: `1 − (0.001 × 0.001)` = 99.9999%.

### In plain words: why estimates matter
You are not being tested on arithmetic. You're showing you **design from numbers**. "12K QPS reads on hot keys" means "cache it". "5 TB a year" means "one DB is fine for 3 years, plan sharding later". "1M concurrent connections" means "we need ~20 WebSocket servers and a way to find which server holds which user".

---

# PART B: CORE

## 1. URL shortener (TinyURL / bit.ly)

**The money deep dive:** how to generate short codes without collisions, and the read path being mostly cache hits.

### 1.1 Requirements

**Functional**
- Given a long URL, return a short URL (`https://sho.rt/aB3x9Kq`).
- Visiting the short URL redirects to the long URL.
- Optional custom alias (`sho.rt/my-sale`) and expiry date.
- Optional click analytics (count, country, referrer).

**Non-functional**
- Very read-heavy (100 reads per write is typical).
- Redirect latency < 50 ms at p99 (it sits in front of every click).
- Highly available (99.99%): a broken redirect breaks someone's campaign.
- Short codes must be **unique** and **not guessable in sequence** (nice to have).
- Durable: a link created must work for years.

**Out of scope:** user accounts, spam detection (mention briefly).

### 1.2 Estimates

- Writes: 100M new URLs/month → `100M / 2.5M s` ≈ **40 writes/sec**, peak ~100.
- Reads: 100:1 → **4,000 redirects/sec**, peak ~10K.
- Storage: each row ~500 bytes (code, long URL up to 2 KB but average ~100 bytes, timestamps, user). 100M/month × 12 × 5 years = **6B rows × 500 B = 3 TB**.
- Code length: base62 (`a–z A–Z 0–9`) → 62⁶ = 56 billion, 62⁷ = 3.5 trillion. 6B links need at least 6 chars; **7 chars** gives plenty of headroom.
- Cache: 20% of links get 80% of traffic. Daily reads 4K × 10⁵ = 400M; caching the top 20% of daily-accessed URLs (~ 20M distinct × 500 B) ≈ **10 GB**: fits in one Redis.

**Conclusion:** writes are tiny; reads need a cache; 3 TB over 5 years → a key-value store or a sharded SQL table.

### 1.3 API

```
POST /api/v1/urls
  body: { "longUrl": "https://...", "customAlias": "my-sale"?, "expiresAt": "2027-01-01"? }
  201: { "shortUrl": "https://sho.rt/aB3x9Kq", "code": "aB3x9Kq" }
  409 if customAlias is taken

GET /{code}
  301 or 302 Location: <longUrl>
  404 if unknown, 410 if expired

GET /api/v1/urls/{code}/stats   → { clicks, byCountry, byDay }
DELETE /api/v1/urls/{code}
```

**301 vs 302** (asked often):
- **301 Moved Permanently:** the browser caches the redirect and never asks you again. Less load, but you **lose analytics** and can't change the target.
- **302 Found (temporary):** every click comes to you. Use it when you need analytics (bit.ly does).

### 1.4 Data model and database

```
urls
  code        VARCHAR(7)  PK
  long_url    TEXT
  user_id     BIGINT NULL
  created_at  TIMESTAMP
  expires_at  TIMESTAMP NULL

clicks (goes to analytics pipeline, not OLTP)
  code, ts, country, referrer, user_agent
```

**Database choice:** access is always "get by code" → a **key-value / wide-column store** (DynamoDB, Cassandra) is a natural fit, scales horizontally by partition key `code`, no joins needed. **PostgreSQL sharded by code** also works fine (3 TB is manageable). Say: "I'd pick DynamoDB/Cassandra for simple horizontal scale, or Postgres if the team knows it, since the data is small."

Clicks go to **Kafka → ClickHouse/warehouse**, never to the main table (writes on every click would kill it).

### 1.5 Architecture

```
            ┌────────────┐
 Browser ──▶│  CDN/Edge  │ (optional: cache popular 301s at edge)
            └─────┬──────┘
                  ▼
            ┌────────────┐
            │ Load       │
            │ Balancer   │
            └─────┬──────┘
        ┌─────────┴──────────┐
        ▼                    ▼
 ┌─────────────┐      ┌─────────────┐
 │ Write API   │      │ Redirect    │──── click event ──▶ Kafka ──▶ Analytics (ClickHouse)
 │ (create)    │      │ service     │
 └──────┬──────┘      └──────┬──────┘
        │ get ID range        │ 1. GET code
        ▼                     ▼
 ┌─────────────┐      ┌─────────────┐  miss   ┌──────────────────────┐
 │ ID service  │      │ Redis cache │ ──────▶ │ URL DB (Cassandra /  │
 │ (ranges)    │      └─────────────┘         │ DynamoDB / sharded PG)│
 └─────────────┘                              └──────────────────────┘
```

### 1.6 Deep dives

#### A. How to generate the short code

| Approach | How | Pros | Cons |
|---|---|---|---|
| **Hash the URL** (MD5/SHA-256, take first 7 base62 chars) | `base62(md5(longUrl))[0:7]` | Same URL → same code (dedup for free); no coordination | **Collisions** (two URLs share a prefix). Must check DB and retry with salt. Gets worse as the table fills |
| **Random 7 chars** | `random base62` | Simple, not guessable | Collisions again → check-then-insert; use a conditional insert (`INSERT ... IF NOT EXISTS`) |
| **Counter + base62** | Unique integer id → encode in base62 | **No collisions ever**, short codes | Needs a unique counter across servers; sequential codes are guessable |
| **Counter with ranges (best answer)** | ID service hands each app server a block (e.g., 1,000,000–1,999,999). Server increments locally | No collision, no per-request coordination, fast | Lost ranges when a server crashes (fine, 3.5 trillion space) |

**Recommended answer:** counter ranges + base62 encoding. To make codes non-sequential, **shuffle the bits** of the id with a reversible permutation (e.g., multiply by a large odd number mod 62⁷, or a small Feistel cipher) before encoding. Unique and not guessable.

Base62 encoding:
```js
const ALPHABET = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ';
function toBase62(n) {
  let s = '';
  do { s = ALPHABET[n % 62] + s; n = Math.floor(n / 62); } while (n > 0);
  return s.padStart(7, '0');
}
// toBase62(125) → "0000021"
```

The range allocator can be a ZooKeeper/etcd counter, a single DB row updated with `UPDATE counters SET next = next + 1000000 RETURNING next`, or Redis `INCRBY`. It's called once per million URLs, so it is never a bottleneck.

> **In plain words:** Hashing is like giving everyone a nickname from the first letters of their name: two people can end up with the same nickname. A counter is like a ticket machine at a deli: every number is different. Ranges are like handing each cashier a roll of tickets so they don't all queue at one machine.

**Custom alias:** insert with a uniqueness condition (`INSERT IF NOT EXISTS`); return 409 if taken. Keep custom aliases in the same table; reserve words like `api`, `admin`.

**Same long URL twice?** Either always create a new code (simpler, per-user analytics) or keep a `long_url_hash → code` index to return the existing one. Most real shorteners create new codes per user.

#### B. Read path at 10K QPS

1. Redirect service checks **Redis** (`GET code`). Hit rate 90%+ thanks to the 80/20 rule.
2. Miss → DB by primary key (single partition read, ~5 ms) → put in Redis with TTL (e.g., 24 h) → redirect.
3. Unknown codes: cache **negative results** briefly (e.g., 60 s) so bots hammering random codes don't reach the DB. A **Bloom filter** of existing codes also works.
4. Emit the click event **asynchronously** to Kafka (fire and forget, or a local buffer). The redirect must not wait for analytics.

#### C. Expiry and cleanup
- Check `expires_at` on read → 410 Gone.
- A background job (or the DB's TTL feature in Cassandra/DynamoDB) deletes expired rows.
- Optionally recycle codes, but most systems never reuse codes (old links in emails would point to new content: bad).

### 1.7 Bottlenecks, failures, trade-offs

- **Hot link** (a viral tweet): Redis handles it; put popular redirects on a **CDN** with a short cache time.
- **Redis down:** fall back to DB (higher latency); run Redis with replicas (Sentinel/Cluster).
- **ID service down:** app servers still have their current range; ranges last minutes to hours. Run the allocator with a replica.
- **Abuse:** rate limit creation per IP/user, scan URLs against a malware list (Google Safe Browsing).
- **Trade-off:** 302 + analytics costs more traffic than 301. Counter codes need an allocator; hash codes need collision checks.

### 1.8 Follow-up questions

**Q: How would you make codes unpredictable so people can't scan all links?**
Permute the counter with a reversible bijection (multiplicative inverse mod 62⁷ or a Feistel network), or use random codes with conditional insert. Also rate-limit 404s per IP.

**Q: How do you shard?**
By `code` (hash partitioning). Every lookup is a single-key read, so it always hits one shard. No cross-shard queries exist on the hot path.

**Q: What about analytics at 10K clicks/sec?**
Redirect service writes the event to Kafka; a stream processor (Flink/Kafka Streams) aggregates counts per code per minute and writes to ClickHouse/Druid. The stats API reads those aggregates. Approximate counts are acceptable.

**Q: Multi-region?**
Replicate the URL table to every region (writes are rare; DynamoDB global tables or Cassandra multi-DC). Redirects are served from the nearest region. A new link may take a second to appear in other regions: acceptable, or route the creator's first redirect to the home region.

**Q: Why not just use a UUID?**
Too long (22 chars in base62, 36 as text). The whole point is a short link.

---
