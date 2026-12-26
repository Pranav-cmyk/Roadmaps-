# React 18, TypeScript & Tailwind CSS

Carries over your completed `React JS 19` progress and active `Tailwind CSS` focus straight into the real frontend powering **both** `scarf-platform` (`frontend/`) and Gaurav's Startup dashboard.

Treat TypeScript types as **contracts mirroring your FastAPI Pydantic schemas** — when a backend field changes, `tsc -b` catches the mismatch at compile time instead of crashing in front of an investor! Keep pages clean by separating:
- `src/api.ts` — typed fetch wrappers with `credentials: "include"` and centralized `401` refresh handling
- `src/components/` — reusable stateless UI cards, status pills, modals
- `src/pages/` — route-level views (`ClientToday`, `TrainerDashboard`, `CommandCenter`)

**Read / clone:** [SCARF Frontend (`frontend/src/`)](https://github.com/Pranav-cmyk/scarf-platform) · [React Flow Vite + Tailwind Setup](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components)

### Daily milestones

- [ ] **Day 1 (~40 min) — Vite, React & Typed API Boundaries:** Watch the Vite + component state + props chapters of [Coding in Flow — React Beginner Course (Vite, Tailwind, TypeScript)](https://www.youtube.com/watch?v=siTUv1L9ymM) (~25 min) and skim the layout patterns in [React Course w/ Tailwind CSS](https://www.youtube.com/watch?v=IJ85kCdqWao) (~15 min).
	- **Learn specifically:** How `src/api.ts` centralizes `credentials: "include"`, generic `<T>` JSON responses, and single-flight `401` token refresh so components stay free of raw `fetch` boilerplate.
	- **Done when:** You trace `api.ts` and `types.ts` in `scarf-platform` (**Ex 1**).
- [ ] **Day 2 (~40 min) — Strict TypeScript Contracts:** Watch the unions, literal types, interfaces, and narrowing chapters of [Learn TypeScript — Full Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=SpwzRDUQ1GI) (~25 min; bookmark Dave Gray's [TypeScript All-in-One](https://www.youtube.com/watch?v=gieEQFIfgYc) as reference) and skim utility-class responsive tables in [Learn Tailwind CSS — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=ft30zcMlFao) (written companion on [freeCodeCamp News](https://www.freecodecamp.org/news/learn-tailwind-css/)) (~15 min).
	- **Learn specifically:** Using `Record<AttendanceStatus, ...>` exhaustive maps so TypeScript refuses to compile if a new status (`PENDING`) is added without UI styling.
	- **Done when:** You build `<StatusPill />` + mock worker table (**Ex 2**) and pass `npm run build` with zero TS errors (**Ex 3**).

### Try it

- [ ] Read `frontend/src/api.ts` and `frontend/src/types.ts` in `scarf-platform` to see how auth cookies and typed API calls stay centralized.

> [!check]- Solution — Ex 1 (Centralized `src/api.ts` Refresh-Aware Wrapper)
> Inspect `scarf-platform` first:
> ```bash
> rg -n "credentials|401|refresh|export async function|export interface" frontend/src/api.ts frontend/src/types.ts
> ```
> **Reference `src/api.ts` pattern to reuse across SCARF & Con-Fin-Ops:**
> ```ts
> export class ApiError extends Error {
>   constructor(public status: number, message: string) {
>     super(message);
>   }
> }
>
> let refreshPromise: Promise<boolean> | null = null;
>
> async function tryRefresh(): Promise<boolean> {
>   if (!refreshPromise) {
>     refreshPromise = fetch("/api/auth/refresh", {
>       method: "POST",
>       credentials: "include",
>     })
>       .then((r) => r.ok)
>       .finally(() => {
>         refreshPromise = null;
>       });
>   }
>   return refreshPromise;
> }
>
> export async function apiFetch<T>(
>   path: string,
>   init: RequestInit = {},
>   retryOn401 = true,
> ): Promise<T> {
>   const res = await fetch(path, {
>     ...init,
>     credentials: "include",
>     headers: {
>       "Content-Type": "application/json",
>       ...(init.headers ?? {}),
>     },
>   });
>
>   if (res.status === 401 && retryOn401 && !path.startsWith("/api/auth/")) {
>     const refreshed = await tryRefresh();
>     if (refreshed) return apiFetch<T>(path, init, false);
>   }
>
>   if (!res.ok) {
>     const text = await res.text();
>     throw new ApiError(res.status, text || res.statusText);
>   }
>   if (res.status === 204) return undefined as T;
>   return (await res.json()) as T;
> }
> ```
> **Why `refreshPromise` matters:** If 4 dashboard fetches hit `401` simultaneously, they share **one** `/api/auth/refresh` request instead of triggering 4 competing token rotations!

- [ ] Build a reusable `<StatusPill status="GREEN" | "RED" | "ABSENT" />` component in Tailwind with accessible contrast and use it in a mock worker table.

> [!check]- Solution — Ex 2 (`StatusPill.tsx` + Accessible Worker Table)
> Save as `frontend/src/components/StatusPill.tsx`:
> ```tsx
> export type AttendanceStatus = "GREEN" | "RED" | "ABSENT";
>
> const STATUS_META: Record<
>   AttendanceStatus,
>   { label: string; badge: string; dot: string }
> > = {
>   GREEN: {
>     label: "Verified",
>     badge: "bg-emerald-100 text-emerald-900 ring-1 ring-emerald-300",
>     dot: "bg-emerald-600",
>   },
>   RED: {
>     label: "Blocked",
>     badge: "bg-rose-100 text-rose-900 ring-1 ring-rose-300",
>     dot: "bg-rose-600",
>   },
>   ABSENT: {
>     label: "Absent",
>     badge: "bg-slate-100 text-slate-800 ring-1 ring-slate-300",
>     dot: "bg-slate-500",
>   },
> };
>
> export function StatusPill({ status }: { status: AttendanceStatus }) {
>   const meta = STATUS_META[status];
>   return (
>     <span
>       className={`inline-flex items-center gap-1.5 rounded-full px-2.5 py-0.5 text-xs font-semibold ${meta.badge}`}
>       aria-label={`Attendance status: ${status} (${meta.label})`}
>     >
>       <span className={`h-1.5 w-1.5 rounded-full ${meta.dot}`} aria-hidden="true" />
>       {status}
>     </span>
>   );
> }
> ```
> **Mock table (`frontend/src/pages/WorkersPreview.tsx`):**
> ```tsx
> import { StatusPill, type AttendanceStatus } from "../components/StatusPill";
>
> interface WorkerRow {
>   id: string;
>   name: string;
>   subcontractor: string;
>   trade: "Mason" | "Carpenter" | "MEP";
>   status: AttendanceStatus;
> }
>
> const MOCK_WORKERS: WorkerRow[] = [
>   { id: "W-1042", name: "Ramesh Kumar", subcontractor: "Apex Civil", trade: "Mason", status: "GREEN" },
>   { id: "W-1088", name: "Suresh Verma", subcontractor: "Metro MEP", trade: "MEP", status: "RED" },
>   { id: "W-1103", name: "Imran Shaikh", subcontractor: "Apex Civil", trade: "Carpenter", status: "ABSENT" },
> ];
>
> export function WorkersPreview() {
>   return (
>     <div className="overflow-x-auto rounded-lg border border-slate-200 bg-white">
>       <table className="min-w-full divide-y divide-slate-200 text-left text-sm">
>         <thead className="bg-slate-50 text-xs font-semibold uppercase tracking-wide text-slate-600">
>           <tr>
>             <th className="px-4 py-3">ID</th>
>             <th className="px-4 py-3">Worker</th>
>             <th className="px-4 py-3">Subcontractor</th>
>             <th className="px-4 py-3">Trade</th>
>             <th className="px-4 py-3">Status</th>
>           </tr>
>         </thead>
>         <tbody className="divide-y divide-slate-100">
>           {MOCK_WORKERS.map((w) => (
>             <tr key={w.id} className="hover:bg-slate-50">
>               <td className="px-4 py-3 font-mono text-xs text-slate-700">{w.id}</td>
>               <td className="px-4 py-3 font-medium text-slate-900">{w.name}</td>
>               <td className="px-4 py-3 text-slate-700">{w.subcontractor}</td>
>               <td className="px-4 py-3 text-slate-700">{w.trade}</td>
>               <td className="px-4 py-3"><StatusPill status={w.status} /></td>
>             </tr>
>           ))}
>         </tbody>
>       </table>
>     </div>
>   );
> }
> ```
> **Accessibility win:** `emerald-900` on `emerald-100`, `rose-900` on `rose-100`, and `slate-800` on `slate-100` all exceed WCAG AA 4.5:1 contrast, and text labels never rely on color alone.

- [ ] Run `npm run build` (`tsc -b && vite build`) and fix every strict TypeScript error before adding the next feature.

> [!check]- Solution — Ex 3 (Strict `tsconfig.json` & Pre-Merge Gate)
> Verify these flags in `frontend/tsconfig.json`:
> ```json
> {
>   "compilerOptions": {
>     "strict": true,
>     "noUnusedLocals": true,
>     "noUnusedParameters": true,
>     "noFallthroughCasesInSwitch": true,
>     "noUncheckedIndexedAccess": true
>   }
> }
> ```
> Run inside `frontend/`:
> ```bash
> npm run build
> ```
> **Common errors & clean fixes:**
> - `error TS2532: Object is possibly 'undefined'` (array indexing) → guard with `const first = rows[0]; if (!first) return null;`.
> - `error TS7006: Parameter implicitly has an 'any' type` → type event handlers (`e: React.ChangeEvent<HTMLInputElement>`).
> - `error TS2322` after a FastAPI schema rename → update `src/types.ts` once and let `tsc -b` point to every affected component!

---

← [[Auth, RBAC, Security & Firewalls]]  |  **Next:** [[Data Viz, Forms & React Flow Canvas]] — Layer live charts, KPI layouts, and interactive canvas nodes onto your React shell.
