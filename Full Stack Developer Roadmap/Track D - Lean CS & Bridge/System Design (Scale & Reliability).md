# System Design (Scale & Reliability)

Use the interactive [Designed to Scale](https://designed-to-scale.vercel.app/) resource from your `Routine.canvas` alongside real problems inside your own two apps:
- **Stateless API scaling:** Already wired into `scarf-platform` (`docker compose up --scale backend=3`).
- **Transactional Outbox + Retries:** Guarantees certified RA billing webhooks survive NBFC/ERP downtime.
- **Queues & Backpressure:** Decouple heavy YOLO/SAM 2 video frames from FastAPI request threads using a worker queue so HTTP dashboards never lag!

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/) · [Google L7 Engineering Lessons (from Routine.canvas)](https://fanout.sh/ai/lessons/math-fundamentals-derivation-rules)

### Watch & learn

1. **Core Series (in order):** Start with [System Design for Beginners — freeCodeCamp](https://www.youtube.com/watch?v=m8Icp_Cid5o), move to [APIs, Databases, Caching, CDNs & Load Balancing](https://www.youtube.com/watch?v=C842vFY5kRo), then [Design Software Systems Like a Senior Engineer](https://www.youtube.com/watch?v=soTfFFIQQ8U).
2. **Real Case Study + AI Systems:** Watch [High-Level System Design by Coding YouTube](https://www.youtube.com/watch?v=FiXOaYnW64w) and [AI System Design — 5h Marathon](https://www.youtube.com/watch?v=80R4SksuKzg), paired with [Designed to Scale](https://designed-to-scale.vercel.app/).

### Try it

- [ ] Sketch a 50-site, 50,000-worker load estimate for Gaurav's Startup: peak 8:30–9:30 AM check-in RPS, snapshot JPEG storage per day, and DB rows/month.
- [ ] Pick one bottleneck in that sketch (e.g., bursty 9 AM gate scans or video snapshot uploads) and design the simplest fix (batch ingestion, object storage presigned URLs, Redis/worker queue).

---

← [[SQL Performance & Indexing]]  |  **Next:** [[DSA Interview Track (Lean)]] — Keep algorithmic sharpness high with 2–3 targeted problems per week.
