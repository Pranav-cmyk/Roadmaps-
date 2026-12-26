# System Design (Scale & Reliability)

Pair [Designed to Scale](https://designed-to-scale.vercel.app/) with real problems in both apps:
- **Stateless API scaling:** `docker compose up --scale backend=3`
- **Transactional Outbox + Retries:** Survives ERP/NBFC downtime
- **Queues & Backpressure:** Keep YOLO/SAM 2 video off FastAPI threads

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/) · [Google L7 Engineering Lessons (from Routine.canvas)](https://fanout.sh/ai/lessons/math-fundamentals-derivation-rules)

### Daily milestones

- [ ] **Day 1 (~40 min) — Distributed Building Blocks:** [System Design for Beginners — freeCodeCamp](https://www.youtube.com/watch?v=m8Icp_Cid5o) (LB, cache, replication, queues, ~25 min) + [APIs, Databases, Caching, CDNs & Load Balancing](https://www.youtube.com/watch?v=C842vFY5kRo) (~15 min). *Focus:* back-of-the-envelope math & async vs sync HTTP. *Done:* 50-site load estimate (**Ex 1**).
- [ ] **Day 2 (~45 min) — Outbox & AI Pipelines:** [Design Software Systems Like a Senior Engineer](https://www.youtube.com/watch?v=soTfFFIQQ8U) (~20 min) + [High-Level System Design by Coding YouTube](https://www.youtube.com/watch?v=FiXOaYnW64w) (uploads, ~15 min) + [AI System Design — 5h Marathon](https://www.youtube.com/watch?v=80R4SksuKzg) (batching, ~10 min) + [Designed to Scale](https://designed-to-scale.vercel.app/). *Focus:* presigned URLs & transactional outbox. *Done:* bottleneck fix architecture (**Ex 2**).

### Try it

- [ ] Sketch a 50-site, 50,000-worker load estimate for Gaurav's Startup: peak 8:30–9:30 AM check-in RPS, snapshot JPEG storage per day, and DB rows/month.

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

- [ ] Pick one bottleneck in that sketch (e.g., bursty 9 AM gate scans or video snapshot uploads) and design the simplest fix (batch ingestion, object storage presigned URLs, Redis/worker queue).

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

← [[SQL Performance & Indexing]]  |  **Next:** [[DSA Interview Track (Lean)]] — Keep algorithmic sharpness high with 2–3 targeted problems per week.
