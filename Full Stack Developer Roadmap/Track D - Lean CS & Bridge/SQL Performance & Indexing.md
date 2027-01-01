# SQL Performance & Indexing
*1-Week Module · Track D · Goal: Turn slow Seq Scans into fast composite Index Scans proven by EXPLAIN ANALYZE*

---

## 1. Introduction

Keep **SCARF** and **Gaurav's Startup** (50 sites, millions of events) snappy by matching PostgreSQL indexes to the exact filters your queries run:

- **Equality → Range → Sort:** `INDEX (site_id, timestamp DESC)` beats separate single-column indexes.
- Always measure with `EXPLAIN ANALYZE` before guessing — watch for **Seq Scan** and **N+1 ORM queries**.

This module turns raw schema design into production database speed so executive rollups and daily site headcount queries stay instant even as row counts pass tens of millions.

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/)

---

## 2. Quickstart — Jump Straight to What We're Building

The single composite index pattern that keeps 50-site daily headcount queries fast without locking writes:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS ix_gate_events_site_time_desc
    ON gate_events (site_id, event_time DESC) INCLUDE (status);
```

**Expected output:** `EXPLAIN (ANALYZE, BUFFERS)` plan switches from `Seq Scan` → `Index-Only Scan` with dramatically fewer buffer reads.

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Long one-shot courses are explicitly sliced into focused `≤ 45 min` parts.

### Day 1 (~40 min) — B-Trees, Composite Order & Txns

- [ ] Watch [Relational Database Design — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=26ls5lNiijk) — *Part 1: indexing / B-Tree (sorted tree index)* (~25 min).
- [ ] Watch [Relational DBMS Course (Transactions & Normalization)](https://www.youtube.com/watch?v=NdeeSEknp58) — *Part 1* (~15 min).
- [ ] Follow the **Equality → Range → Sort** column rule and skip standalone low-cardinality indexes (like `status` alone).
- [ ] Seed 50k synthetic `gate_events` (**Ex 1**).

> **Why it matters:** Putting the range column (`event_time`) *before* the equality column (`site_id`) forces Postgres to scan far more index entries than necessary.

**Try it:**

- [ ] Seed **50,000 synthetic `gate_events`** into PostgreSQL for Gaurav's Startup MVP.

> [!check]- Solution — Ex 1 (50k-Row Seed SQL)
> ```sql
> CREATE TABLE IF NOT EXISTS gate_events (
>     id         BIGSERIAL PRIMARY KEY,
>     site_id    INTEGER     NOT NULL,
>     worker_id  INTEGER     NOT NULL,
>     status     TEXT        NOT NULL CHECK (status IN ('GREEN', 'RED')),
>     event_time TIMESTAMPTZ NOT NULL
> );
> INSERT INTO gate_events (site_id, worker_id, status, event_time)
> SELECT
>     1 + (g % 50),
>     1 + (g % 5000),
>     CASE WHEN (g % 20) = 0 THEN 'RED' ELSE 'GREEN' END,
>     now() - ((random() * 30) || ' days')::interval
> FROM generate_series(1, 50000) AS g;
> ANALYZE gate_events;
> SELECT count(*) FROM gate_events;
> ```

### Day 2 (~45 min) — `EXPLAIN ANALYZE` Plans (Part 1)

- [ ] Watch [PostgreSQL 5h One-Shot](https://www.youtube.com/watch?v=yP1VT0qDLmI) — *Part 1: query planner & indexes* (~35 min; cap ≤ 55 min — resume Part 2 in later review weeks if needed).
- [ ] Read `Seq Scan` (full table scan), `Buffers` (pages read), `rows`, and `Execution Time`.
- [ ] Measure and log your before/after millisecond drop (**Ex 2**).

> **Why it matters:** Guessing at indexes bloats write speed; `EXPLAIN ANALYZE` proves which exact index actually speeds up your query.

**Try it:**

- [ ] Run `EXPLAIN ANALYZE` (real query timing + plan) on your daily headcount query *before* and *after* adding `(site_id, event_time DESC)` — record the millisecond drop!

> [!check]- Solution — Ex 2 (Before / After `EXPLAIN ANALYZE`)
> ```sql
> EXPLAIN (ANALYZE, BUFFERS)
> SELECT status, count(*) FROM gate_events
> WHERE site_id = 17 AND event_time >= now() - interval '1 day' AND event_time < now()
> GROUP BY status;
>
> CREATE INDEX CONCURRENTLY IF NOT EXISTS ix_gate_events_site_time_desc
>     ON gate_events (site_id, event_time DESC);
> ANALYZE gate_events;
>
> EXPLAIN (ANALYZE, BUFFERS)
> SELECT status, count(*) FROM gate_events
> WHERE site_id = 17 AND event_time >= now() - interval '1 day' AND event_time < now()
> GROUP BY status;
> ```
> | Rows | Query Plan (Before) | Time (Before) | Query Plan (After) | Time (After) | Speedup |
> |---|---|---|---|---|---|
> | 50,000 | `Seq Scan` | _fill ms_ | `Index Scan` | _fill ms_ | _fill ×_ |
>
> Index-Only Scan bonus: `ON gate_events (site_id, event_time DESC) INCLUDE (status)` (in Alembic use `op.get_context().autocommit_block()` for `CONCURRENTLY`).

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `B-Tree` | Balanced search tree — Postgres's default sorted index structure |
| `composite index` | Single index spanning multiple columns in order `(site_id, event_time DESC)` |
| `cardinality` | Number of distinct values (a 2-value `GREEN`/`RED` column rarely helps alone) |
| `EXPLAIN ANALYZE` | Runs a SQL query and prints its real plan, rows read, and millisecond time |
| `BUFFERS` | Option showing how many disk/memory pages the query touched |
| `Seq Scan` | Sequential Scan — reads every row in the whole table (slow at scale) |
| `Index Scan` | Uses the B-Tree index to jump straight to matching rows |
| `Index-Only Scan` | Answers the query purely from the index using `INCLUDE (...)` without reading table rows |
| `N+1 ORM query` | Performance bug issuing 1 extra DB query per row inside a Python loop |
| `BIGSERIAL` | Auto-incrementing 64-bit integer primary key |
| `TIMESTAMPTZ` | Timezone-aware timestamp stored in UTC |
| `ANALYZE` | Updates table statistics so Postgres's query planner picks the best index |
| `CONCURRENTLY` | Builds an index online without locking writes on a live table |
| `autocommit_block()` | Alembic helper required because `CREATE INDEX CONCURRENTLY` cannot run inside a transaction |
| `DBMS` / `Txns` | Database Management System / Transactions (all-or-nothing DB updates) |
| `ORM` | Object-Relational Mapper (like SQLAlchemy) |

---

## 5. Next Module

← [[C3.4 DPDP Privacy, Aadhaar & Fintech Rails]]  |  **Next:** [[System Design (Scale & Reliability)]] — Scale from clean queries to resilient queues, outboxes, and multi-site load estimates.
