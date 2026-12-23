# SQL Performance & Indexing

Both **SCARF** (workout history across months) and **Gaurav's Startup** (millions of `gate_events` and `safety_events` across 50 sites!) stay snappy only if your **PostgreSQL indexes match your real query filters**.

Learn the 80/20 rule:
- Always match composite index column order to equality filters first, then range/sort columns: `INDEX (site_id, timestamp DESC)` beats two separate single-column indexes on a dashboard query!
- Read `EXPLAIN ANALYZE` output before guessing why an endpoint feels slow — watch for **Seq Scan** on large tables and **N+1 ORM queries** inside Python loops.

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/)

### Try it

- [ ] Seed **50,000 synthetic `gate_events`** into PostgreSQL for Gaurav's Startup MVP.
- [ ] Run `EXPLAIN ANALYZE` on your daily headcount query *before* and *after* adding `(site_id, event_time DESC)` — record the millisecond drop!

---

← [[C3.4 DPDP Privacy, Aadhaar & Fintech Rails]]  |  **Next:** [[System Design (Scale & Reliability)]] — Scale from clean queries to resilient queues, outboxes, and multi-site load estimates.
