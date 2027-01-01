# React 18, TypeScript & Tailwind CSS

*1-Week Module · Track A · Goal: Build a refresh-safe `apiFetch<T>` wrapper, accessible Tailwind components, and pass a strict `tsc -b` build gate.*

## 1. Introduction

This module feeds your React and Tailwind skills straight into `scarf-platform/frontend` and **Gaurav's Con-Fin-Ops dashboard**. Treat TypeScript types as **mirrors of FastAPI Pydantic schemas** so `tsc -b` (TypeScript build check) catches field mismatches before your code ever hits the browser:

- `src/api.ts` — typed `fetch` wrapper with `credentials: "include"` + single-flight `401` token refresh
- `src/components/` — reusable stateless UI cards, pills, and modals
- `src/pages/` — full route views (`ClientToday`, `TrainerDashboard`, `CommandCenter`)

**Read / clone:** [SCARF Frontend (`frontend/src/`)](https://github.com/Pranav-cmyk/scarf-platform) · [React Flow Vite + Tailwind Setup](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components)

## 2. Quickstart — Jump Straight to What We're Building

One typed helper handles auth cookies and returns exact TypeScript models across the whole app:

```ts
const res = await fetch("/api/workers", { credentials: "include" });
if (!res.ok) throw new Error(`HTTP ${res.status}`);
const workers: WorkerRow[] = await res.json();
```

Expected output: `workers` is fully typed with autocomplete (`workers[0]?.trade`), and cookies ride along automatically without `localStorage`.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Vite, React & Typed `api.ts`

- [ ] Watch [Coding in Flow — React Beginner Course (Vite, Tailwind, TypeScript)](https://www.youtube.com/watch?v=siTUv1L9ymM) **(Part 1: ~0:00–0:25 — state/props)**.
- [ ] Watch [React Course w/ Tailwind CSS](https://www.youtube.com/watch?v=IJ85kCdqWao) **(Part 1: ~0:00–0:15 — layouts)**.
- [ ] Focus on `credentials: "include"` (sends cookies), generic `<T>` typing, and single-flight `401` refresh.

> **Why it matters:** Centralizing `fetch()` in one `api.ts` file prevents scattered auth bugs and ensures 5 parallel dashboard widgets trigger only one cookie refresh.

**Try it:**

- [ ] Read `frontend/src/api.ts` and `frontend/src/types.ts` in `scarf-platform` to see how auth cookies (`credentials: "include"`) and typed API calls stay centralized.

*Drop this single-flight refresh wrapper in and watch concurrent `401`s collapse into one request:*

> **Solution (Solution — Ex 1 (`src/api.ts` Refresh-Aware Wrapper)):** [[React 18, TypeScript & Tailwind CSS — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~40 min) — Strict TypeScript Contracts

- [ ] Watch [Learn TypeScript — Full Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=SpwzRDUQ1GI) **(Part 1: ~0:00–0:25 — unions/interfaces/narrowing; ref: [TypeScript All-in-One](https://www.youtube.com/watch?v=gieEQFIfgYc))**.
- [ ] Watch [Learn Tailwind CSS — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=ft30zcMlFao) **(Part 1: ~0:00–0:15 — utility classes & badges)** ([freeCodeCamp News](https://www.freecodecamp.org/news/learn-tailwind-css/)).
- [ ] Practice exhaustive `Record<AttendanceStatus, ...>` maps (forces handling every status).

> **Why it matters:** Using `Record<AttendanceStatus, ...>` guarantees adding a new status later triggers a compile error everywhere you forgot to style it.

#### Day 3 (~40 min) — Accessible `<StatusPill />` & Worker Table

- [ ] Compose stateless Tailwind badges inside a clean, responsive worker table driven by strict TS unions.

> **Why it matters:** Small reusable pills (`GREEN` / `RED` / `ABSENT`) give both SCARF and Con-Fin-Ops instant visual clarity on mobile and wall displays.

**Try it:**

- [ ] Build a reusable `<StatusPill status="GREEN" | "RED" | "ABSENT" />` component in Tailwind with accessible contrast (`aria-label`) and use it in a mock worker table.

*Plug in this crisp, accessible pill component and preview table:*

> **Solution (Solution — Ex 2 (`StatusPill.tsx` + `WorkersPreview.tsx`)):** [[React 18, TypeScript & Tailwind CSS — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~25 min) — Strict `tsc -b` Build Gate

- [ ] Enable strict compiler flags (`noUncheckedIndexedAccess`) and fix every error cleanly.

> **Why it matters:** Turning on strict TS flags catches `undefined` array crashes (`rows[0]`) in your terminal instead of in front of a paying client.

**Try it:**

- [ ] Run `npm run build` (`tsc -b && vite build`) and fix every strict TypeScript (`TSC`) error before adding the next feature.

*Flip on these five strict flags so TypeScript has your back on every build:*

> **Solution (Solution — Ex 3 (Strict `tsconfig.json` & Build Gate)):** [[React 18, TypeScript & Tailwind CSS — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~20 min) — Quick Wrap & Responsive Check

- [ ] Resize your browser down to phone width (~390px) and verify the worker table scrolls horizontally without overflowing the page.

> **Why it matters:** Trainers and site supervisors use phones on the floor — catching layout overflow early makes your app feel polished from day one.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `React 18` | Component-based UI library updating the browser DOM efficiently |
| `DOM` | Document Object Model — the browser's live HTML element tree |
| `Vite` | Fast frontend dev server and production bundler |
| `TypeScript` (`TS`) / `TSC` | Typed JavaScript / TypeScript compiler (`tsc -b`) catching bugs before runtime |
| `Tailwind CSS` | Utility-first CSS classes (`px-4`, `rounded-lg`, `text-sm`) |
| `Pydantic` | Python backend validator whose schemas your TS `interface`s mirror |
| `credentials: "include"` | Tells `fetch()` to attach `HttpOnly` auth cookies on API calls |
| `single-flight 401 refresh` | Deduplicating multiple simultaneous `401` failures into one `/refresh` call |
| `401` / `204` | HTTP Unauthorized (expired session) / No Content (empty success body) |
| `generic <T>` | TypeScript placeholder letting `apiFetch<User>(...)` return the exact type |
| `union` / `narrowing` | Restricting a value to fixed options (`"GREEN" \| "RED" \| "ABSENT"`) & narrowing checks |
| `Record<K, V>` | TS map type forcing every key in a union to have a matching entry |
| `stateless component` | UI component driven purely by props with no hidden internal data fetching |
| `aria-label` / `aria-hidden` | Accessibility attributes helping screen readers announce badges clearly |
| `noUncheckedIndexedAccess` | Strict TS flag warning when array indexing (`rows[0]`) could be `undefined` |
| `TS2532` / `TS7006` / `TS2322` | TS errors: possibly undefined / implicit `any` param / mismatched type |
| `MEP` | Mechanical, Electrical, and Plumbing construction trade |

## 5. Next Module

← [[Auth, RBAC, Security & Firewalls]]  |  **Next:** [[Data Viz, Forms & React Flow Canvas]] — Layer live charts, KPI layouts, and interactive canvas nodes onto your React shell.
