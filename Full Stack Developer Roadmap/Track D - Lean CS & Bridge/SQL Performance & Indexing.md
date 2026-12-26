# SQL Performance & Indexing

Keep **SCARF** and **Gaurav's Startup** (50 sites, millions of events) fast by matching Postgres indexes to query filters:
- **Equality → Range → Sort:** `INDEX (site_id, timestamp DESC)` beats separate single-column indexes.
- Run `EXPLAIN ANALYZE` before guessing — watch for **Seq Scan** and **N+1 ORM queries**.

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/)

### Daily milestones

- [ ] **Day 1 (~40 min) — B-Trees, Composite Order & Txns:** [Relational Database Design — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=26ls5lNiijk) (indexing/B-tree, ~25 min) + [Relational DBMS Course (Transactions & Normalization)](https://www.youtube.com/watch?v=NdeeSEknp58) (~15 min). *Focus:* Equality → Range → Sort order; skip standalone low-cardinality indexes. *Done:* seed 50k `gate_events` (**Ex 1**).
- [ ] **Day 2 (~35 min) — `EXPLAIN ANALYZE` Plans:** [PostgreSQL 5h One-Shot](https://www.youtube.com/watch?v=yP1VT0qDLmI) (query planner/indexes). *Focus:* `Seq Scan`, `Buffers`, `rows`, `Execution Time`. *Done:* log before/after ms drop (**Ex 2**).

### Try it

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

- [ ] Run `EXPLAIN ANALYZE` on your daily headcount query *before* and *after* adding `(site_id, event_time DESC)` — record the millisecond drop!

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

← [[C3.4 DPDP Privacy, Aadhaar & Fintech Rails]]  |  **Next:** [[System Design (Scale & Reliability)]] — Scale from clean queries to resilient queues, outboxes, and multi-site load estimates.
