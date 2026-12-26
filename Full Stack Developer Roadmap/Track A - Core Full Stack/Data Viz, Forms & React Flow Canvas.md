# Data Viz, Forms & React Flow Canvas

Both products win on **visual clarity**: trainers in SCARF love planning on an Obsidian-style `@xyflow/react` canvas, and Tier-1 builders in Gaurav's Startup read a **Command Center LED Wall** in 3 seconds flat (active headcount, trade breakdown, entry/exit curves, 30-day trend, `₹` leakage blocked).

Design every dashboard screen around **one hierarchy**:
1. **Top strip (4 KPI cards):** Single-number status (*Active On-Site*, *PPE Compliance %*, *Open Critical Tickets*, *₹ Leakage Blocked*).
2. **Primary visual:** Time-series entry/exit curve or 30-day attendance trend — never cram 12 pie charts on one screen.
3. **Action queue:** Closed-loop violation feed or client workout queue with 1-click actions (*Assign*, *Resolve*, *Approve*).

**Read / clone:** [React Flow UI Tutorial](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components) · [SCARF `ProgramCanvas.tsx` & `CanvasNodes.tsx`](https://github.com/Pranav-cmyk/scarf-platform)

### Daily milestones

- [ ] **Day 1 (~40 min) — `@xyflow/react` Basics & Custom Nodes:** Watch [React Flow Crash Course](https://www.youtube.com/watch?v=f6kj_GLM_9A) (nodes, edges, `useNodesState`, `onConnect`, custom node components) and follow the starter layout in the [React Flow UI Tutorial](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components).
	- **Learn specifically:** How controlled graph state serializes cleanly to JSON `{ nodes, edges }` and why optimistic locking (`expected_version` → `409 Conflict`) prevents two open tabs from overwriting each other's layout.
	- **Done when:** You inspect `ProgramCanvas.tsx` save/conflict handling (**Ex 1**).
- [ ] **Day 2 (~45 min) — Advanced Canvas Serialization & Dashboard Hierarchy:** Watch the serialization, custom handles, and state-persistence chapters of [Master React Flow in 1 Video — Advanced Course](https://www.youtube.com/watch?v=rk_WSjrmHp8) (~25 min) + responsive card grids and filter bars from [freeCodeCamp React & Tailwind CSS Course](https://www.freecodecamp.org/news/learn-react-and-tailwind-css-for-front-end-development/) (~20 min).
	- **Learn specifically:** Building a 3-tier Command Center (4 KPI cards → 1 primary 30-day trend SVG/chart → action queue) with URL-synced filter state (`useSearchParams`).
	- **Done when:** You ship the KPI grid + 30-day attendance trend chart (**Ex 2**) and URL-synced filter bar (**Ex 3**).

### Try it

- [ ] Inspect how `ProgramCanvas.tsx` saves layout edits with `expected_version` and handles `409 Conflict` cleanly.

> [!check]- Solution — Ex 1 (Optimistic Concurrency Save Pattern for `@xyflow/react`)
> Inspect `scarf-platform`:
> ```bash
> rg -n -C 3 "expected_version|409|version|onNodesChange" frontend/src/pages/ProgramCanvas.tsx frontend/src/components/CanvasNodes.tsx
> ```
> **Clean `saveLayout` handler with `409 Conflict` recovery:**
> ```ts
> import { apiFetch, ApiError } from "../api";
> import type { Node, Edge } from "@xyflow/react";
>
> interface CanvasPayload {
>   nodes: Node[];
>   edges: Edge[];
>   expected_version: number;
> }
>
> interface SaveResult {
>   version: number;
> }
>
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
>       // Never silently overwrite another tab's edits!
>       onConflict();
>       return null;
>     }
>     throw err;
>   }
> }
> ```
> **UX rule:** On `409`, show a non-destructive banner (*"Program updated in another tab — Reload latest"*) instead of clobbering the trainer's canvas.

- [ ] Build a reusable responsive KPI Card grid + a 30-day attendance trend chart (mock JSON first, swap to live FastAPI endpoint next!).

> [!check]- Solution — Ex 2 (Zero-Dependency Responsive KPI Grid + 30-Day Trend Chart)
> Save as `frontend/src/components/CommandOverview.tsx` (zero extra chart library required to ship immediately!):
> ```tsx
> export interface KpiItem {
>   label: string;
>   value: string;
>   delta: string;
>   tone?: "neutral" | "good" | "warn";
> }
>
> export interface DailyTrendPoint {
>   day: string;
>   headcount: number;
> }
>
> const TONE_CLASS: Record<NonNullable<KpiItem["tone"]>, string> = {
>   neutral: "text-slate-600",
>   good: "text-emerald-700",
>   warn: "text-rose-700",
> };
>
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
>
> export function AttendanceTrendChart({ data }: { data: DailyTrendPoint[] }) {
>   if (data.length < 2) return null;
>   const width = 640;
>   const height = 180;
>   const pad = 20;
>   const max = Math.max(...data.map((d) => d.headcount), 1);
>   const min = Math.min(...data.map((d) => d.headcount), 0);
>   const range = Math.max(max - min, 1);
>
>   const coords = data.map((d, i) => {
>     const x = pad + (i / (data.length - 1)) * (width - pad * 2);
>     const y = height - pad - ((d.headcount - min) / range) * (height - pad * 2);
>     return `${x.toFixed(1)},${y.toFixed(1)}`;
>   });
>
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
>
> // Example mock data matching your FastAPI response contract
> export const MOCK_KPIS: KpiItem[] = [
>   { label: "Active On-Site", value: "1,284", delta: "+6.2% vs 7d avg", tone: "good" },
>   { label: "PPE Compliance", value: "96.4%", delta: "+1.8% this week", tone: "good" },
>   { label: "Open Critical Tickets", value: "3", delta: "2 assigned, 1 new", tone: "warn" },
>   { label: "₹ Leakage Blocked", value: "₹4.8L", delta: "Month-to-date verified", tone: "good" },
> ];
>
> export const MOCK_TREND: DailyTrendPoint[] = Array.from({ length: 30 }, (_, i) => ({
>   day: `D-${30 - i}`,
>   headcount: 1120 + Math.round(Math.sin(i / 4) * 90 + i * 5),
> }));
> ```

- [ ] Add a clean filter bar (`All Sites`, `Today / 7d / 30d`, `Trade`) storing filter state in URL query params so refreshing or sharing a link preserves the view.

> [!check]- Solution — Ex 3 (URL-Synced `DashboardFilters` with `useSearchParams`)
> ```tsx
> import { useSearchParams } from "react-router-dom";
>
> export type RangeOption = "today" | "7d" | "30d";
>
> export function useDashboardFilters() {
>   const [params, setParams] = useSearchParams();
>   const site = params.get("site") ?? "all";
>   const range = (params.get("range") as RangeOption) || "today";
>   const trade = params.get("trade") ?? "all";
>
>   function update(key: "site" | "range" | "trade", value: string) {
>     const next = new URLSearchParams(params);
>     if (value === "all" && key !== "range") {
>       next.delete(key);
>     } else {
>       next.set(key, value);
>     }
>     setParams(next, { replace: true });
>   }
>
>   return { site, range, trade, update };
> }
>
> export function FilterBar({ sites }: { sites: Array<{ id: string; name: string }> }) {
>   const { site, range, trade, update } = useDashboardFilters();
>   const selectCls =
>     "rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-sm text-slate-800 focus:border-teal-600 focus:outline-none";
>
>   return (
>     <div className="flex flex-wrap items-center gap-3 rounded-xl border border-slate-200 bg-white p-3">
>       <select aria-label="Site filter" className={selectCls} value={site} onChange={(e) => update("site", e.target.value)}>
>         <option value="all">All Sites</option>
>         {sites.map((s) => (
>           <option key={s.id} value={s.id}>{s.name}</option>
>         ))}
>       </select>
>
>       <div className="inline-flex overflow-hidden rounded-lg border border-slate-300">
>         {(["today", "7d", "30d"] as const).map((r) => (
>           <button
>             key={r}
>             type="button"
>             onClick={() => update("range", r)}
>             className={`px-3 py-1.5 text-sm font-medium ${
>               range === r ? "bg-teal-700 text-white" : "bg-white text-slate-700 hover:bg-slate-50"
>             }`}
>           >
>             {r === "today" ? "Today" : r}
>           </button>
>         ))}
>       </div>
>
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
> **Result:** Sharing `/command-center?site=site-a&range=30d&trade=mason` restores the exact same filtered view across refreshes and tabs.

---

← [[React 18, TypeScript & Tailwind CSS]]  |  **Next:** [[Docker Compose, Nginx & Testing (Pytest)]] — Containerize, proxy, test, and ship both apps cleanly with Docker Compose, Nginx, and Pytest.
