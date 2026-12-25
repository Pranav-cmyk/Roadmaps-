# React 18, TypeScript & Tailwind CSS

Carries over your completed `React JS 19` progress and active `Tailwind CSS` focus straight into the real frontend powering **both** `scarf-platform` (`frontend/`) and Gaurav's Startup dashboard.

Treat TypeScript types as **contracts mirroring your FastAPI Pydantic schemas** — when a backend field changes, `tsc -b` catches the mismatch at compile time instead of crashing in front of an investor! Keep pages clean by separating:
- `src/api.ts` — typed fetch wrappers with `credentials: "include"` and centralized `401` refresh handling
- `src/components/` — reusable stateless UI cards, status pills, modals
- `src/pages/` — route-level views (`ClientToday`, `TrainerDashboard`, `CommandCenter`)

**Read / clone:** [SCARF Frontend (`frontend/src/`)](https://github.com/Pranav-cmyk/scarf-platform) · [React Flow Vite + Tailwind Setup](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components)

### Watch & learn

1. **Exact Stack Build-Along:** Start with [Coding in Flow — React Beginner Course (Vite, Tailwind, TypeScript)](https://www.youtube.com/watch?v=siTUv1L9ymM) and [React Course w/ Tailwind CSS](https://www.youtube.com/watch?v=IJ85kCdqWao).
2. **Deepen TypeScript:** Follow [Learn TypeScript — Full Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=SpwzRDUQ1GI) (or Dave Gray's [TypeScript All-in-One](https://www.youtube.com/watch?v=gieEQFIfgYc)).
3. **Tailwind Mastery:** Watch [Learn Tailwind CSS — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=ft30zcMlFao) (written companion on [freeCodeCamp News](https://www.freecodecamp.org/news/learn-tailwind-css/)).

### Try it

- [ ] Read `frontend/src/api.ts` and `frontend/src/types.ts` in `scarf-platform` to see how auth cookies and typed API calls stay centralized.
- [ ] Build a reusable `<StatusPill status="GREEN" | "RED" | "ABSENT" />` component in Tailwind with accessible contrast and use it in a mock worker table.
- [ ] Run `npm run build` (`tsc -b && vite build`) and fix every strict TypeScript error before adding the next feature.

---

← [[Auth, RBAC, Security & Firewalls]]  |  **Next:** [[Data Viz, Forms & React Flow Canvas]] — Layer live charts, KPI layouts, and interactive canvas nodes onto your React shell.
