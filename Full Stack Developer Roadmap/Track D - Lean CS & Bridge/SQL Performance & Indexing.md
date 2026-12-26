# SQL Performance & Indexing

Both **SCARF** (workout history across months) and **Gaurav's Startup** (millions of `gate_events` and `safety_events` across 50 sites!) stay snappy only if your **PostgreSQL indexes match your real query filters**.

Learn the 80/20 rule:
- Always match composite index column order to equality filters first, then range/sort columns: `INDEX (site_id, timestamp DESC)` beats two separate single-column indexes on a dashboard query!
- Read `EXPLAIN ANALYZE` output before guessing why an endpoint feels slow — watch for **Seq Scan** on large tables and **N+1 ORM queries** inside Python loops.

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/)

### Daily milestones

- [ ] **Day 1 (~40 min) — B-Tree Indexes, Composite Order & Transactions:** Watch the indexing, B-tree vs full-text, and denormalization chapters of [Relational Database Design — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=26ls5lNiijk) (~25 min) + transactions/isolation basics from [Relational DBMS Course (Transactions & Normalization)](https://www.youtube.com/watch?v=NdeeSEknp58) (~15 min).
	- **Learn specifically:** The **Equality → Range → Sort** column rule (`(site_id, event_time DESC)`), and why indexing low-cardinality columns alone (e.g. `status`) often loses to a Seq Scan.
	- **Done when:** You seed 50,000 synthetic `gate_events` rows into Postgres (**Ex 1**).
- [ ] **Day 2 (~35 min) — Reading `EXPLAIN ANALYZE` Plans:** Skim the query-planning and index chapters of [PostgreSQL 5h One-Shot](https://www.youtube.com/watch?v=yP1VT0qDLmI) alongside your live Postgres container.
	- **Learn specifically:** How to spot `Seq Scan`, `Buffers: shared hit/read`, `rows=...`, and `Execution Time` — and prove an `Index Scan` / `Index Only Scan` drop numerically.
	- **Done when:** You record your real before/after millisecond drop on the daily headcount query (**Ex 2**).

### Try it

- [ ] Seed **50,000 synthetic `gate_events`** into PostgreSQL for Gaurav's Startup MVP.

> [!check]- Solution — Ex 1 (50,000-Row Synthetic `gate_events` Seed SQL)
> Run in `psql` (or `docker compose exec -T postgres psql -U confinops -d confinops`):
> ```sql
> CREATE TABLE IF NOT EXISTS gate_events (
>     id          BIGSERIAL PRIMARY KEY,
>     site_id     INTEGER     NOT NULL,
>     worker_id   INTEGER     NOT NULL,
>     status      TEXT        NOT NULL CHECK (status IN ('GREEN', 'RED')),
>     event_time  TIMESTAMPTZ NOT NULL
> );
>
> -- Generate 50,000 realistic rows across 50 sites & 30 days
> INSERT INTO gate_events (site_id, worker_id, status, event_time)
> SELECT
>     1 + (g % 50)                                                         AS site_id,
>     1 + (g % 5000)                                                       AS worker_id,
>     CASE WHEN (g % 20) = 0 THEN 'RED' ELSE 'GREEN' END                   AS status,
>     now() - ((random() * 30) || ' days')::interval                       AS event_time
> FROM generate_series(1, 50000) AS g;
>
> -- Refresh planner statistics immediately after bulk load!
> ANALYZE gate_events;
> SELECT count(*) FROM gate_events;  -- Expect 50000
> ```

- [ ] Run `EXPLAIN ANALYZE` on your daily headcount query *before* and *after* adding `(site_id, event_time DESC)` — record the millisecond drop!

> [!check]- Solution — Ex 2 (Before / After `EXPLAIN ANALYZE` Benchmark)
> ```sql
> -- 1. BEFORE index (expect Seq Scan on gate_events, ~5–15 ms on 50k rows, ~300+ ms at 5M rows!)
> EXPLAIN (ANALYZE, BUFFERS)
> SELECT status, count(*)
> FROM gate_events
> WHERE site_id = 17
>   AND event_time >= now() - interval '1 day'
>   AND event_time <  now()
> GROUP BY status;
>
> -- 2. Add composite B-tree index: equality column FIRST (site_id), range/sort SECOND (event_time DESC)
> CREATE INDEX CONCURRENTLY IF NOT EXISTS ix_gate_events_site_time_desc
>     ON gate_events (site_id, event_time DESC);
>
> ANALYZE gate_events;
>
> -- 3. AFTER index (expect Index Scan / Bitmap Index Scan, ~0.05–0.3 ms — ~20–100x faster!)
> EXPLAIN (ANALYZE, BUFFERS)
> SELECT status, count(*)
> FROM gate_events
> WHERE site_id = 17
>   AND event_time >= now() - interval '1 day'
>   AND event_time <  now()
> GROUP BY status;
> ```
> **Record your result in `shared-benchmarks/sql-benchmarks.md`:**
> | Rows | Query Plan (Before) | Time (Before) | Query Plan (After) | Time (After) | Speedup |
> |---|---|---|---|---|---|
> | 50,000 | `Seq Scan` | _fill ms_ | `Index Scan` | _fill ms_ | _fill ×_ |
>
> **Bonus (Index-Only Scan):** Including `status` via `ON gate_events (site_id, event_time DESC) INCLUDE (status)` lets PostgreSQL answer the query straight from the index without touching table heap pages at all! *(Note: in Alembic migrations, run `CREATE INDEX CONCURRENTLY` inside `op.get_context().autocommit_block()`.)*

---

← [[C3.4 DPDP Privacy, Aadhaar & Fintech Rails]]  |  **Next:** [[System Design (Scale & Reliability)]] — Scale from clean queries to resilient queues, outboxes, and multi-site load estimates.
