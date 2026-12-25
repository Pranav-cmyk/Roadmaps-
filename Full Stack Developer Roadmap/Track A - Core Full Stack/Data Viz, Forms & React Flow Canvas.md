# Data Viz, Forms & React Flow Canvas

Both products win on **visual clarity**: trainers in SCARF love planning on an Obsidian-style `@xyflow/react` canvas, and Tier-1 builders in Gaurav's Startup read a **Command Center LED Wall** in 3 seconds flat (active headcount, trade breakdown, entry/exit curves, 30-day trend, `₹` leakage blocked).

Design every dashboard screen around **one hierarchy**:
1. **Top strip (4 KPI cards):** Single-number status (*Active On-Site*, *PPE Compliance %*, *Open Critical Tickets*, *₹ Leakage Blocked*).
2. **Primary visual:** Time-series entry/exit curve or 30-day attendance trend — never cram 12 pie charts on one screen.
3. **Action queue:** Closed-loop violation feed or client workout queue with 1-click actions (*Assign*, *Resolve*, *Approve*).

**Read / clone:** [React Flow UI Tutorial](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components) · [SCARF `ProgramCanvas.tsx` & `CanvasNodes.tsx`](https://github.com/Pranav-cmyk/scarf-platform)

### Watch & learn

1. **React Flow From Scratch:** Watch [React Flow Crash Course](https://www.youtube.com/watch?v=f6kj_GLM_9A) first, then level up to [Master React Flow in 1 Video — Advanced Course](https://www.youtube.com/watch?v=rk_WSjrmHp8) — powers **SCARF's roadmap builder** directly.
2. **Responsive Dashboard UI:** Pair with [freeCodeCamp React & Tailwind CSS Course](https://www.freecodecamp.org/news/learn-react-and-tailwind-css-for-front-end-development/) for clean filter panels and cards.

### Try it

- [ ] Inspect how `ProgramCanvas.tsx` saves layout edits with `expected_version` and handles `409 Conflict` cleanly.
- [ ] Build a reusable responsive KPI Card grid + a 30-day attendance trend chart (mock JSON first, swap to live FastAPI endpoint next!).
- [ ] Add a clean filter bar (`All Sites`, `Today / 7d / 30d`, `Trade`) storing filter state in URL query params so refreshing or sharing a link preserves the view.

---

← [[React 18, TypeScript & Tailwind CSS]]  |  **Next:** [[Docker Compose, Nginx & Testing (Pytest)]] — Containerize, proxy, test, and ship both apps cleanly with Docker Compose, Nginx, and Pytest.
