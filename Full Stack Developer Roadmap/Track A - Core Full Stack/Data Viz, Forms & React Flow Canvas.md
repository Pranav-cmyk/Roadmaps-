# Data Viz, Forms & React Flow Canvas

*1-Week Module · Track A · Goal: Ship `@xyflow/react` optimistic-lock saving plus a clean 3-tier Command Center with URL-synced filters.*

## 1. Introduction

**SCARF** uses `@xyflow/react` for interactive workout planning, while **Gaurav's Command Center** uses one clean 3-tier hierarchy that stays readable on laptops and wall displays alike:

1. **Top strip (4 KPI cards):** *Active On-Site*, *PPE Compliance %*, *Open Critical Tickets*, *₹ Leakage Blocked*.
2. **Primary visual:** One time-series entry/exit curve or 30-day trend.
3. **Action queue:** Closed-loop violation/workout feed with 1-click actions (*Assign*, *Resolve*, *Approve*).

**Read / clone:** [React Flow UI Tutorial](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components) · [SCARF `ProgramCanvas.tsx` & `CanvasNodes.tsx`](https://github.com/Pranav-cmyk/scarf-platform)

## 2. Quickstart — Jump Straight to What We're Building

Every dashboard KPI tile uses `tabular-nums` so numbers stay razor-aligned when live data ticks up:

```tsx
<div className="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
  <p className="text-xs font-medium uppercase text-slate-500">Active On-Site</p>
  <p className="mt-1 text-2xl font-bold tabular-nums text-slate-900">1,284</p>
</div>
```

Expected output: a crisp, non-jittering KPI card that drops straight into a 4-column responsive Tailwind grid.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — `@xyflow/react` Basics & Conflict Handling

- [ ] Watch [React Flow Crash Course](https://www.youtube.com/watch?v=f6kj_GLM_9A) (nodes, edges, `useNodesState`, `onConnect` — ~0:00–0:25).
- [ ] Read [React Flow UI Tutorial](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components).
- [ ] Focus on JSON `{ nodes, edges }` serialization + optimistic locking (`expected_version` → `409 Conflict`).

> **Why it matters:** Optimistic locking (`409`) stops two open browser tabs from silently wiping out each other's program edits.

**Try it:**

- [ ] Inspect how `ProgramCanvas.tsx` saves layout edits with `expected_version` (optimistic locking) and handles `409 Conflict` cleanly.

*Guard every canvas save so stale tabs warn users instead of overwriting newer edits:*

> **Solution (Solution — Ex 1 (Optimistic Concurrency Save Handler)):** [[Data Viz, Forms & React Flow Canvas — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — Custom Nodes & Serialization

- [ ] Watch [Master React Flow in 1 Video — Advanced Course](https://www.youtube.com/watch?v=rk_WSjrmHp8) **(Part 1: ~0:00–0:25 — custom handles/persistence)**.
- [ ] Read [freeCodeCamp React & Tailwind CSS Course](https://www.freecodecamp.org/news/learn-react-and-tailwind-css-for-front-end-development/) (grids/filters, ~20 min).

> **Why it matters:** Clean JSON serialization keeps your canvas portable — you can save it to Postgres, diff it in Git, or clone it as a reusable template.

#### Day 3 (~40 min) — KPI Strip & 30-Day Trend Chart

- [ ] Build the 3-tier Command Center layout using mock JSON first so you can swap to live FastAPI data later in 5 lines.

> **Why it matters:** Zero-dependency `<svg>` trend charts load instantaneously on slow site Wi-Fi and render razor-sharp on big LED walls.

**Try it:**

- [ ] Build a reusable responsive KPI (Key Performance Indicator) Card grid + a 30-day attendance trend chart (mock JSON first, swap to live FastAPI endpoint next!).

*Drop in these 4 KPI cards and a crisp zero-dependency 30-day SVG trend chart:*

> **Solution (Solution — Ex 2 (`CommandOverview.tsx`)):** [[Data Viz, Forms & React Flow Canvas — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~30 min) — URL-Synced Filter Bar

- [ ] Build the 3-tier Command Center filter bar with `useSearchParams` (shareable URL filters).

> **Why it matters:** Storing filters in the URL means refreshing the page or pasting a link to Gaurav opens the exact same site, trade, and date window.

**Try it:**

- [ ] Add a clean filter bar (`All Sites`, `Today / 7d / 30d`, `Trade`) storing filter state in URL query params (`useSearchParams`) so refreshing or sharing a link preserves the view.

*Store every filter right in the browser URL so any dashboard view is instantly shareable:*

> **Solution (Solution — Ex 3 (`DashboardFilters` with `useSearchParams`)):** [[Data Viz, Forms & React Flow Canvas — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~20 min) — Quick Wrap & Visual Polish

- [ ] Test switching `?site=a&range=30d&trade=mep`, refreshing the tab, and verifying every filter sticks.
- [ ] Run `npm run build` cleanly before moving on to Docker & Pytest.

> **Why it matters:** A shareable Command Center demo with crisp KPIs is the moment both startups start looking genuinely product-ready.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `@xyflow/react` | React Flow library for interactive node-and-edge graph canvases |
| `KPI` | Key Performance Indicator — headline metric card summarizing health |
| `PPE` | Personal Protective Equipment (helmets, reflective vests) |
| `₹` / `L` | Indian Rupee / Lakh (`1L = 100,000`) |
| `time-series` | Sequence of values ordered by time (e.g., headcount per day) |
| `nodes` / `edges` | Cards/boxes (`nodes`) and connecting lines (`edges`) on a canvas |
| `useNodesState` / `onConnect` | React Flow hook managing node positions / callback when linking edges |
| `JSON` / `serialization` | Converting live UI objects into JSON text to store in Postgres or send over HTTP |
| `optimistic locking` | Sending `expected_version` so stale edits fail safely instead of overwriting newer ones |
| `409 Conflict` | HTTP status meaning someone else saved a newer version since you opened it |
| `useSearchParams` | React Router hook storing filter state in the URL (`?site=a&range=7d`) |
| `SVG` | Scalable Vector Graphics — lightweight vector format for sharp charts |
| `tabular-nums` | CSS rule making all digits equal width so KPI numbers don't jitter |
| `MEP` | Mechanical, Electrical, and Plumbing construction trade |
| `aria-label` / `role="img"` | Accessibility labels helping screen readers describe controls and charts |
| `Tailwind CSS` | Utility-first CSS framework (`p-4`, `grid`, `rounded-xl`) |
| `FastAPI` | Python backend framework supplying live JSON metrics |

## 5. Next Module

← [[React 18, TypeScript & Tailwind CSS]]  |  **Next:** [[Docker Compose, Nginx & Testing (Pytest)]] — Containerize, proxy, test, and ship both apps cleanly with Docker Compose, Nginx, and Pytest.
