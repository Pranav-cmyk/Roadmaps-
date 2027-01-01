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

> [!check]- Solution — Ex 1 (Optimistic Concurrency Save Handler)
> ```bash
> rg -n -C 3 "expected_version|409|version|onNodesChange" frontend/src/pages/ProgramCanvas.tsx frontend/src/components/CanvasNodes.tsx
> ```
> ```ts
> import { apiFetch, ApiError } from "../api";
> import type { Node, Edge } from "@xyflow/react";
> interface CanvasPayload { nodes: Node[]; edges: Edge[]; expected_version: number; }
> interface SaveResult { version: number; }
> export async function saveCanvasWithConflictHandling(
>   programId: string,
>   nodes: Node[],
>   edges: Edge[],
>   version: number,
>   onConflict: () => void,
> ): Promise<number | null> {
>   try {
>     const res = await apiFetch<SaveResult>(`/api/programs/${programId}/canvas`, {
>       method: "PUT",
>       body: JSON.stringify({ nodes, edges, expected_version: version } satisfies CanvasPayload),
>     });
>     return res.version;
>   } catch (err) {
>     if (err instanceof ApiError && err.status === 409) {
>       onConflict();
>       return null;
>     }
>     throw err;
>   }
> }
> ```
> On `409`, show a reload banner instead of overwriting another tab's edits.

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

> [!check]- Solution — Ex 2 (`CommandOverview.tsx`)
> ```tsx
> export interface KpiItem { label: string; value: string; delta: string; tone?: "neutral" | "good" | "warn"; }
> export interface DailyTrendPoint { day: string; headcount: number; }
> const TONE_CLASS: Record<NonNullable<KpiItem["tone"]>, string> = {
>   neutral: "text-slate-600", good: "text-emerald-700", warn: "text-rose-700",
> };
> export function KpiStrip({ items }: { items: KpiItem[] }) {
>   return (
>     <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
>       {items.map((k) => (
>         <div key={k.label} className="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
>           <p className="text-xs font-medium uppercase tracking-wide text-slate-500">{k.label}</p>
>           <p className="mt-1 text-2xl font-bold tabular-nums text-slate-900">{k.value}</p>
>           <p className={`mt-1 text-xs font-medium ${TONE_CLASS[k.tone ?? "neutral"]}`}>{k.delta}</p>
>         </div>
>       ))}
>     </div>
>   );
> }
> export function AttendanceTrendChart({ data }: { data: DailyTrendPoint[] }) {
>   if (data.length < 2) return null;
>   const width = 640, height = 180, pad = 20;
>   const max = Math.max(...data.map((d) => d.headcount), 1);
>   const min = Math.min(...data.map((d) => d.headcount), 0);
>   const range = Math.max(max - min, 1);
>   const coords = data.map((d, i) => {
>     const x = pad + (i / (data.length - 1)) * (width - pad * 2);
>     const y = height - pad - ((d.headcount - min) / range) * (height - pad * 2);
>     return `${x.toFixed(1)},${y.toFixed(1)}`;
>   });
>   return (
>     <section className="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
>       <div className="mb-2 flex items-center justify-between">
>         <h2 className="text-sm font-semibold text-slate-900">30-Day Active Headcount Trend</h2>
>         <span className="text-xs text-slate-500">Peak: {max.toLocaleString("en-IN")}</span>
>       </div>
>       <svg viewBox={`0 0 ${width} ${height}`} className="h-44 w-full" role="img" aria-label="30-day attendance trend">
>         <line x1={pad} y1={height - pad} x2={width - pad} y2={height - pad} stroke="#cbd5e1" />
>         <polyline fill="none" stroke="#0f766e" strokeWidth="2.5" strokeLinejoin="round" points={coords.join(" ")} />
>       </svg>
>       <div className="mt-1 flex justify-between text-[11px] text-slate-500">
>         <span>{data[0]?.day}</span>
>         <span>{data[data.length - 1]?.day}</span>
>       </div>
>     </section>
>   );
> }
> export const MOCK_KPIS: KpiItem[] = [
>   { label: "Active On-Site", value: "1,284", delta: "+6.2% vs 7d avg", tone: "good" },
>   { label: "PPE Compliance", value: "96.4%", delta: "+1.8% this week", tone: "good" },
>   { label: "Open Critical Tickets", value: "3", delta: "2 assigned, 1 new", tone: "warn" },
>   { label: "₹ Leakage Blocked", value: "₹4.8L", delta: "Month-to-date verified", tone: "good" },
> ];
> export const MOCK_TREND: DailyTrendPoint[] = Array.from({ length: 30 }, (_, i) => ({
>   day: `D-${30 - i}`,
>   headcount: 1120 + Math.round(Math.sin(i / 4) * 90 + i * 5),
> }));
> ```

#### Day 4 (~30 min) — URL-Synced Filter Bar

- [ ] Build the 3-tier Command Center filter bar with `useSearchParams` (shareable URL filters).

> **Why it matters:** Storing filters in the URL means refreshing the page or pasting a link to Gaurav opens the exact same site, trade, and date window.

**Try it:**

- [ ] Add a clean filter bar (`All Sites`, `Today / 7d / 30d`, `Trade`) storing filter state in URL query params (`useSearchParams`) so refreshing or sharing a link preserves the view.

*Store every filter right in the browser URL so any dashboard view is instantly shareable:*

> [!check]- Solution — Ex 3 (`DashboardFilters` with `useSearchParams`)
> ```tsx
> import { useSearchParams } from "react-router-dom";
> export type RangeOption = "today" | "7d" | "30d";
> export function useDashboardFilters() {
>   const [params, setParams] = useSearchParams();
>   const site = params.get("site") ?? "all";
>   const range = (params.get("range") as RangeOption) || "today";
>   const trade = params.get("trade") ?? "all";
>   function update(key: "site" | "range" | "trade", value: string) {
>     const next = new URLSearchParams(params);
>     if (value === "all" && key !== "range") next.delete(key);
>     else next.set(key, value);
>     setParams(next, { replace: true });
>   }
>   return { site, range, trade, update };
> }
> export function FilterBar({ sites }: { sites: Array<{ id: string; name: string }> }) {
>   const { site, range, trade, update } = useDashboardFilters();
>   const selectCls = "rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-sm text-slate-800 focus:border-teal-600 focus:outline-none";
>   return (
>     <div className="flex flex-wrap items-center gap-3 rounded-xl border border-slate-200 bg-white p-3">
>       <select aria-label="Site filter" className={selectCls} value={site} onChange={(e) => update("site", e.target.value)}>
>         <option value="all">All Sites</option>
>         {sites.map((s) => <option key={s.id} value={s.id}>{s.name}</option>)}
>       </select>
>       <div className="inline-flex overflow-hidden rounded-lg border border-slate-300">
>         {(["today", "7d", "30d"] as const).map((r) => (
>           <button
>             key={r}
>             type="button"
>             onClick={() => update("range", r)}
>             className={`px-3 py-1.5 text-sm font-medium ${range === r ? "bg-teal-700 text-white" : "bg-white text-slate-700 hover:bg-slate-50"}`}
>           >
>             {r === "today" ? "Today" : r}
>           </button>
>         ))}
>       </div>
>       <select aria-label="Trade filter" className={selectCls} value={trade} onChange={(e) => update("trade", e.target.value)}>
>         <option value="all">All Trades</option>
>         <option value="mason">Mason</option>
>         <option value="carpenter">Carpenter</option>
>         <option value="mep">MEP</option>
>       </select>
>     </div>
>   );
> }
> ```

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
