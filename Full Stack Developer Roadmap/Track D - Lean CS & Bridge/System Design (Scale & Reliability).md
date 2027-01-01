# System Design (Scale & Reliability)
*1-Week Module · Track D · Goal: Size a 50-site load estimate and design a resilient presigned-URL + outbox pipeline*

---

## 1. Introduction

Pair [Designed to Scale](https://designed-to-scale.vercel.app/) with real bottlenecks inside both startups so every scaling choice stays grounded in actual traffic numbers instead of hype:

- **Stateless API scaling:** `docker compose up --scale backend=3`
- **Transactional Outbox + Retries:** survives ERP/NBFC downtime without losing billing events
- **Queues & Backpressure:** keep heavy YOLO/SAM 2 video off FastAPI request threads

This module connects your database indexing skills to real multi-site reliability so neither bursty 9 AM gate scans nor downstream ERP outages drop a single billing event.

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/) · [Google L7 Engineering Lessons (from Routine.canvas)](https://fanout.sh/ai/lessons/math-fundamentals-derivation-rules)

---

## 2. Quickstart — Jump Straight to What We're Building

Do a 2-second back-of-the-envelope load check for 50 sites × 1,000 workers before drawing a single architecture box:

```python
workers, burst_x, crop_kb = 50_000, 10, 200
avg_rps = workers / 3600
print(f"avg={avg_rps:.1f} RPS | burst={avg_rps*burst_x:.0f} RPS | snapshots={3750*crop_kb/1024:.0f} MB/day")
```

**Expected output:** `avg=13.9 RPS | burst=139 RPS | snapshots=732 MB/day`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Multi-hour courses are sliced into short, focused parts.

### Day 1 (~40 min) — Distributed Building Blocks

- [ ] Watch [System Design for Beginners — freeCodeCamp](https://www.youtube.com/watch?v=m8Icp_Cid5o) — *Part 1: LB (load balancer), cache, replication & queues* (~25 min).
- [ ] Watch [APIs, Databases, Caching, CDNs & Load Balancing](https://www.youtube.com/watch?v=C842vFY5kRo) (~15 min).
- [ ] Practice back-of-the-envelope math and async vs sync HTTP tradeoffs.
- [ ] Complete the 50-site load estimate (**Ex 1**).

> **Why it matters:** A 2-minute RPS and storage calculation stops you from wasting weeks setting up Kubernetes or Kafka when one indexed Postgres box has 10× headroom.

**Try it:**

- [ ] Sketch a 50-site, 50,000-worker load estimate for Gaurav's Startup: peak 8:30–9:30 AM check-in RPS (requests per second), snapshot JPEG storage per day, and DB rows/month.

> [!check]- Solution — Ex 1 (50-Site, 50k-Worker Estimate)
> **Assumptions:** 50 sites × 1,000 workers = **50,000 workers**; 10 cameras/site = **500 cameras**; 26 working days/month.
>
> | Metric | Calculation | Result | Engineering Takeaway |
> |---|---|---|---|
> | **Morning check-ins/day** | 50,000 entries + 50,000 exits | **100,000 scans/day** | Trivial for 1 Postgres node |
> | **Avg check-in RPS (8:30–9:30 AM)** | 50,000 ÷ 3,600 s | **~14 RPS** | Easily handled by 1 FastAPI worker |
> | **Peak burst RPS (10× micro-burst)** | e.g., shift buses arriving together | **~140 RPS** | Add batching + connection pool (PgBouncer) |
> | **Violation events/day** | ~1.5% of worker-shifts = 750/day (×5× safety buffer) | **~3,750 events/day** | Even 50k/day is tiny for Postgres |
> | **Snapshot JPEG storage/day** | 3,750 × 200 KB (violation crops only — NOT raw video!) | **~750 MB/day (~22 GB/mo)** | S3/R2 cheap; **never** store blobs in Postgres! |
> | **With full-day audit crops (1/worker/day)** | 50,000 × 150 KB | **~7.5 GB/day (~195 GB/mo)** | Add 90-day lifecycle policy to cold storage |
> | **DB rows/month** | `(100k gate + 4k safety) × 26` | **~2.7M rows/month** | Single Postgres handles ~100M+ rows easily with `(site_id, event_time DESC)` index! |
>
> No K8s/Kafka needed at 50 sites — 1 indexed PG16 + 2–3 FastAPI replicas + object storage has >10× headroom.

### Day 2 (~45 min) — Outbox & AI Pipelines

- [ ] Watch [Design Software Systems Like a Senior Engineer](https://www.youtube.com/watch?v=soTfFFIQQ8U) (~20 min).
- [ ] Watch [High-Level System Design by Coding YouTube](https://www.youtube.com/watch?v=FiXOaYnW64w) (uploads, ~15 min).
- [ ] Watch [AI System Design — 5h Marathon](https://www.youtube.com/watch?v=80R4SksuKzg) — *Part 1: batching* (~10 min; cap ≤ 55 min) and skim [Designed to Scale](https://designed-to-scale.vercel.app/).
- [ ] Architect presigned URLs (direct S3/R2 uploads) + transactional outbox (**Ex 2**).

> **Why it matters:** Direct presigned uploads keep gigabytes of violation JPEGs off FastAPI RAM, and the outbox guarantees an ERP outage never loses a payout event.

**Try it:**

- [ ] Pick one bottleneck in that sketch (e.g., bursty 9 AM gate scans or video snapshot uploads) and design the simplest fix (batch ingestion, object storage presigned URLs (short-lived direct upload links), Redis/worker queue).

> [!check]- Solution — Ex 2 (Presigned URLs + Transactional Outbox)
> ```text
> [Edge Box / Gate PDA]
>    │ 1. Request short-lived upload URL (tiny JSON)
>    ▼
> [FastAPI (stateless x2)] ──► Issues S3/R2 Presigned PUT URL (60s TTL, max 2 MB)
>    │ 2. Edge uploads JPEG DIRECTLY to Object Storage (zero bytes through FastAPI!)
>    ▼
> [Edge Box] ──► POST /api/events/batch (up to 50 events + idempotency_key)
>    ▼
> [PostgreSQL 16] (ONE ACID Transaction)
>    ├── INSERT INTO gate_events / safety_events ON CONFLICT (idempotency_key) DO NOTHING
>    └── INSERT INTO outbox_events (topic='billing.certified', payload=..., status='PENDING')
>          ▼
> [Outbox Worker (poll every 2s w/ FOR UPDATE SKIP LOCKED)]
>    └── POST HMAC-signed webhook -> ERP / NBFC (exponential backoff: 2s, 10s, 60s, dead-letter after 8 tries)
> ```
> ```sql
> WITH next_batch AS (
>     SELECT id FROM outbox_events
>     WHERE status = 'PENDING' AND next_attempt_at <= now()
>     ORDER BY created_at LIMIT 20
>     FOR UPDATE SKIP LOCKED
> )
> UPDATE outbox_events o
> SET status = 'IN_FLIGHT', attempts = attempts + 1
> FROM next_batch nb
> WHERE o.id = nb.id
> RETURNING o.*;
> ```

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `stateless API` | API storing no session state in RAM so extra copies scale effortlessly |
| `LB` / `Load Balancer` | Spreads incoming user requests across multiple backend servers |
| `CDN` | Content Delivery Network — caches static assets/images close to users |
| `RPS` | Requests Per Second — measure of incoming traffic load |
| `micro-burst` | Short traffic spike (e.g., 5 buses unloading workers at 8:55 AM) |
| `PgBouncer` | Connection pooler keeping hundreds of requests from exhausting Postgres connections |
| `S3` / `R2` (`object storage`) | Cheap cloud file storage for JPEGs/videos (never store blobs in Postgres) |
| `Presigned URL` | Short-lived upload link letting cameras upload directly to S3/R2, bypassing FastAPI |
| `TTL` | Time To Live — expiry countdown (`60s TTL` means the link dies after 1 minute) |
| `backpressure` | Throttling or queuing work so slow video AI doesn't freeze fast API routes |
| `ACID` | Database guarantee that a transaction commits completely or rolls back cleanly |
| `Transactional Outbox` | Saving a data row + webhook event in *one* DB transaction so retries survive outages |
| `FOR UPDATE SKIP LOCKED` | SQL pattern letting multiple workers claim queued rows without duplicating work |
| `idempotency_key` | Unique ID ensuring retries (`ON CONFLICT DO NOTHING`) never double-count |
| `exponential backoff` | Increasing retry waits (`2s, 10s, 60s`) so recovering servers aren't flooded |
| `dead-letter` | Quarantine state after max retries (8 tries) so humans can inspect failed webhooks |
| `HMAC` | Secret-key signature proving webhook payloads were not tampered with |
| `ERP` / `NBFC` | Enterprise accounting system (SAP/Oracle) / lending institution |
| `K8s` / `Kafka` | Kubernetes / distributed event stream (overkill at 50-site scale) |
| `YOLO` / `SAM 2` | Real-time object detector / heavy segmentation AI model |
| `Redis` | Fast in-memory key-value store often used for caches or lightweight job queues |

---

## 5. Next Module

← [[SQL Performance & Indexing]]  |  **Next:** [[DSA Interview Track (Lean)]] — Keep algorithmic sharpness high with 2–3 targeted problems per week.
