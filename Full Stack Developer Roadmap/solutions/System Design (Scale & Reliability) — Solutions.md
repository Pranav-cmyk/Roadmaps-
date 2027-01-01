# System Design (Scale & Reliability) — Solutions
*Back to note: [[System Design (Scale & Reliability)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (50-Site, 50k-Worker Estimate)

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


## Solution — Ex 2 (Presigned URLs + Transactional Outbox)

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

