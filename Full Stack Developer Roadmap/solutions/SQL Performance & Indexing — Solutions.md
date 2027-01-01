# SQL Performance & Indexing — Solutions
*Back to note: [[SQL Performance & Indexing]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (50k-Row Seed SQL)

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


## Solution — Ex 2 (Before / After `EXPLAIN ANALYZE`)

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

