# React 18, TypeScript & Tailwind CSS

Carries over your completed `React JS 19` progress and active `Tailwind CSS` focus straight into the real frontend powering **both** `scarf-platform` (`frontend/`) and Gaurav's Startup dashboard.

Treat TypeScript types as **contracts mirroring your FastAPI Pydantic schemas** — when a backend field changes, `tsc -b` catches the mismatch at compile time instead of crashing in front of an investor! Keep pages clean by separating:
- `src/api.ts` — typed fetch wrappers with `credentials: "include"` and centralized `401` refresh handling
- `src/components/` — reusable stateless UI cards, status pills, modals
- `src/pages/` — route-level views (`ClientToday`, `TrainerDashboard`, `CommandCenter`)

**Read / clone:** [SCARF Frontend (`frontend/src/`)](https://github.com/Pranav-cmyk/scarf-platform) · [React Flow Vite + Tailwind Setup](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components)

### Try it

- [ ] Read `frontend/src/api.ts` and `frontend/src/types.ts` in `scarf-platform` to see how auth cookies and typed API calls stay centralized.
- [ ] Build a reusable `<StatusPill status="GREEN" | "RED" | "ABSENT" />` component in Tailwind with accessible contrast and use it in a mock worker table.
- [ ] Run `npm run build` (`tsc -b && vite build`) and fix every strict TypeScript error before adding the next feature.

---

← [[Auth, RBAC, Security & Firewalls]]  |  **Next:** [[Data Viz, Forms & React Flow Canvas]] — Layer live charts, KPI layouts, and interactive canvas nodes onto your React shell.
