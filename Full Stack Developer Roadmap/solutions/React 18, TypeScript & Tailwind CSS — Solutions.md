# React 18, TypeScript & Tailwind CSS — Solutions
*Back to note: [[React 18, TypeScript & Tailwind CSS]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (`src/api.ts` Refresh-Aware Wrapper)

> [!check]- Solution — Ex 1 (`src/api.ts` Refresh-Aware Wrapper)
> ```bash
> rg -n "credentials|401|refresh|export async function|export interface" frontend/src/api.ts frontend/src/types.ts
> ```
> ```ts
> export class ApiError extends Error {
>   constructor(public status: number, message: string) {
>     super(message);
>   }
> }
> let refreshPromise: Promise<boolean> | null = null;
> async function tryRefresh(): Promise<boolean> {
>   if (!refreshPromise) {
>     refreshPromise = fetch("/api/auth/refresh", { method: "POST", credentials: "include" })
>       .then((r) => r.ok)
>       .finally(() => { refreshPromise = null; });
>   }
>   return refreshPromise;
> }
> export async function apiFetch<T>(
>   path: string,
>   init: RequestInit = {},
>   retryOn401 = true,
> ): Promise<T> {
>   const res = await fetch(path, {
>     ...init,
>     credentials: "include",
>     headers: { "Content-Type": "application/json", ...(init.headers ?? {}) },
>   });
>   if (res.status === 401 && retryOn401 && !path.startsWith("/api/auth/")) {
>     if (await tryRefresh()) return apiFetch<T>(path, init, false);
>   }
>   if (!res.ok) throw new ApiError(res.status, (await res.text()) || res.statusText);
>   if (res.status === 204) return undefined as T;
>   return (await res.json()) as T;
> }
> ```
> `refreshPromise` dedupes concurrent `401` calls into one refresh request.


## Solution — Ex 2 (`StatusPill.tsx` + `WorkersPreview.tsx`)

> [!check]- Solution — Ex 2 (`StatusPill.tsx` + `WorkersPreview.tsx`)
> ```tsx
> export type AttendanceStatus = "GREEN" | "RED" | "ABSENT";
> const STATUS_META: Record<AttendanceStatus, { label: string; badge: string; dot: string }> = {
>   GREEN: { label: "Verified", badge: "bg-emerald-100 text-emerald-900 ring-1 ring-emerald-300", dot: "bg-emerald-600" },
>   RED: { label: "Blocked", badge: "bg-rose-100 text-rose-900 ring-1 ring-rose-300", dot: "bg-rose-600" },
>   ABSENT: { label: "Absent", badge: "bg-slate-100 text-slate-800 ring-1 ring-slate-300", dot: "bg-slate-500" },
> };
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
> ```tsx
> import { StatusPill, type AttendanceStatus } from "../components/StatusPill";
> interface WorkerRow {
>   id: string;
>   name: string;
>   subcontractor: string;
>   trade: "Mason" | "Carpenter" | "MEP";
>   status: AttendanceStatus;
> }
> const MOCK_WORKERS: WorkerRow[] = [
>   { id: "W-1042", name: "Ramesh Kumar", subcontractor: "Apex Civil", trade: "Mason", status: "GREEN" },
>   { id: "W-1088", name: "Suresh Verma", subcontractor: "Metro MEP", trade: "MEP", status: "RED" },
>   { id: "W-1103", name: "Imran Shaikh", subcontractor: "Apex Civil", trade: "Carpenter", status: "ABSENT" },
> ];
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


## Solution — Ex 3 (Strict `tsconfig.json` & Build Gate)

> [!check]- Solution — Ex 3 (Strict `tsconfig.json` & Build Gate)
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
> ```bash
> npm run build
> ```
> Fixes: `TS2532` → guard `rows[0]`; `TS7006` → type event (`React.ChangeEvent<HTMLInputElement>`); `TS2322` → update `src/types.ts`.

