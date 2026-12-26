# System Design (Scale & Reliability)

Use the interactive [Designed to Scale](https://designed-to-scale.vercel.app/) resource from your `Routine.canvas` alongside real problems inside your own two apps:
- **Stateless API scaling:** Already wired into `scarf-platform` (`docker compose up --scale backend=3`).
- **Transactional Outbox + Retries:** Guarantees certified RA billing webhooks survive NBFC/ERP downtime.
- **Queues & Backpressure:** Decouple heavy YOLO/SAM 2 video frames from FastAPI request threads using a worker queue so HTTP dashboards never lag!

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/) · [Google L7 Engineering Lessons (from Routine.canvas)](https://fanout.sh/ai/lessons/math-fundamentals-derivation-rules)

### Daily milestones

- [ ] **Day 1 (~40 min) — Core Distributed Building Blocks:** Watch the load balancing, caching, DB replication, and message-queue chapters of [System Design for Beginners — freeCodeCamp](https://www.youtube.com/watch?v=m8Icp_Cid5o) (~25 min) and skim [APIs, Databases, Caching, CDNs & Load Balancing](https://www.youtube.com/watch?v=C842vFY5kRo) (~15 min).
	- **Learn specifically:** Back-of-the-envelope math (peak RPS, storage/day, rows/month) and when to put work on a queue vs handle it synchronously in HTTP.
	- **Done when:** You finish the 50-site, 50,000-worker load estimate (**Ex 1**).
- [ ] **Day 2 (~45 min) — Reliability, Outbox Pattern & AI Pipelines:** Watch [Design Software Systems Like a Senior Engineer](https://www.youtube.com/watch?v=soTfFFIQQ8U) (~20 min), skim video/upload handling in [High-Level System Design by Coding YouTube](https://www.youtube.com/watch?v=FiXOaYnW64w) (~15 min), and check inference batching/decoupling in [AI System Design — 5h Marathon](https://www.youtube.com/watch?v=80R4SksuKzg) (~10 min) alongside [Designed to Scale](https://designed-to-scale.vercel.app/).
	- **Learn specifically:** Why **presigned object-storage URLs** keep multi-MB JPEGs off FastAPI workers, and how a **transactional outbox** prevents lost RA billing webhooks.
	- **Done when:** You complete the bottleneck fix architecture (**Ex 2**).

### Try it

- [ ] Sketch a 50-site, 50,000-worker load estimate for Gaurav's Startup: peak 8:30–9:30 AM check-in RPS, snapshot JPEG storage per day, and DB rows/month.

> [!check]- Solution — Ex 1 (50-Site, 50,000-Worker Back-of-the-Envelope Estimate)
> **Assumptions:** 50 sites × 1,000 workers/site = **50,000 workers**; 10 cameras/site = **500 cameras**; 26 working days/month.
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
> **Bottom line:** You do **NOT** need Kubernetes or Kafka at 50 sites! One properly indexed PostgreSQL 16 instance + 2–3 stateless FastAPI replicas + object storage handles this with >10× headroom.

- [ ] Pick one bottleneck in that sketch (e.g., bursty 9 AM gate scans or video snapshot uploads) and design the simplest fix (batch ingestion, object storage presigned URLs, Redis/worker queue).

> [!check]- Solution — Ex 2 (Simplest Production Fix: Presigned URLs + Transactional Outbox)
> **Bottleneck picked:** *Bursty 8:30–9:30 AM gate scans & violation JPEG uploads saturating FastAPI worker threads.*
>
> **Architecture (minimum moving parts):**
> ```text
> [Edge Box / Gate PDA]
>    │ 1. Request short-lived upload URL (tiny JSON)
>    ▼
> [FastAPI (stateless x2)] ──► Issues S3/R2 Presigned PUT URL (60s TTL, max 2 MB)
>    │
>    │ 2. Edge uploads JPEG DIRECTLY to Object Storage (zero bytes through FastAPI!)
>    ▼
> [Edge Box] ──► POST /api/events/batch (up to 50 events + idempotency_key)
>    │
>    ▼
> [PostgreSQL 16] (ONE ACID Transaction)
>    ├── INSERT INTO gate_events / safety_events ON CONFLICT (idempotency_key) DO NOTHING
>    └── INSERT INTO outbox_events (topic='billing.certified', payload=..., status='PENDING')
>          │
>          ▼
> [Outbox Worker (poll every 2s w/ FOR UPDATE SKIP LOCKED)]
>    └── POST HMAC-signed webhook -> ERP / NBFC (exponential backoff: 2s, 10s, 60s, dead-letter after 8 tries)
> ```
> **Reference SQL for safe multi-worker outbox claiming:**
> ```sql
> WITH next_batch AS (
>     SELECT id
>     FROM outbox_events
>     WHERE status = 'PENDING' AND next_attempt_at <= now()
>     ORDER BY created_at
>     LIMIT 20
>     FOR UPDATE SKIP LOCKED
> )
> UPDATE outbox_events o
> SET status = 'IN_FLIGHT', attempts = attempts + 1
> FROM next_batch nb
> WHERE o.id = nb.id
> RETURNING o.*;
> ```
> **Why this wins:** Presigned URLs remove 100% of image bandwidth from FastAPI; `ON CONFLICT DO NOTHING` makes gate retries idempotent; and `FOR UPDATE SKIP LOCKED` lets you scale outbox workers without duplicate NBFC payouts.

---

← [[SQL Performance & Indexing]]  |  **Next:** [[DSA Interview Track (Lean)]] — Keep algorithmic sharpness high with 2–3 targeted problems per week.
