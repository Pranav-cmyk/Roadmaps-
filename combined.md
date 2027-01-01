# Combined Roadmaps — Updated 2027–2028 Snapshot

*Compiled unmodified raw content: **2** planning/routine docs + **32** Developer cards + **68** Robotics cards = **102** total notes.*


---

# 2027–2028 Master Plan & Active Week


---

<!-- [1/2] 2027-2028 Master Plan.md -->

# Roadmap Master Plan — January 2027 to June 2028

**Aim:** Become someone who can take a robot from CAD → simulation → real hardware, build your own LLMs and VLAs, and work professionally as a Full Stack AI Developer. *No artificial deadline — gates matter more than dates.*

**Hardware:** Lenovo LOQ (RTX 4060), webcam, Raspberry Pi 5 (8 GB). Pi camera optional.

---

## 1. Weekly Rhythm (6 h/day · 6 days study, 1 day rest)

| Block | Daily | Weekly | Focus |
|---|---|---|---|
| **Robotics build** | 2.5 h | 15 h | Current phase project & hardware |
| **LLM/VLA & theory** | 1.25 h | 7.5 h | Section 3B + pen-and-paper derivations |
| **Full Stack AI** | 1.5 h | 9 h | Section 3C (`SCARF` flagship + `Con-Fin-Ops` MVP) |
| **DSA & C++** | 0.5 h | 3 h | 3 problems/week, 1 also in C++ |
| **Lab notebook** | 0.25 h | 1.5 h | See [[TEMPLATE\|Lab Notebook Template]] |
| **Total** | **6 h** | **36 h** | |

- **Split the day:** e.g. 3 h before coaching (theory → build) + 3 h after (other projects, DSA, log).
- **Bad day rule:** 2 h robotics build + log. Skip the rest — no guilt, no "catching up".
- **Every 8th week:** Zero new material. Fix, document, and rest.
- **Startup work:** One active feature at a time across both startups. Move robotics dates before sacrificing sleep.

---

## 2. The 8 Rules for Intuition & Rigour

1. **Predict first.** Write what you expect and why before running.
2. **Derive small.** Solve the 1-joint / 2-link case by hand before trusting a library.
3. **Build, then import.** Write PID, Kalman filter, IK, and PPO once yourself.
4. **Change one thing.** Keep everything else fixed.
5. **3+ random seeds** for learning results, showing the spread.
6. **Break it on purpose.** Inject latency, noise, wrong mass, or low friction.
7. **Try 30 min before opening a solution** (`solutions/` folder), then close it and rewrite from memory.
8. **Teach it on Sunday.** Record a 5-min explanation without notes.

*(Copy [[TEMPLATE|lab-notebook/TEMPLATE.md]] for every experiment.)*

---

## 3. Structural Decisions Applied

| Area | New Standard |
|---|---|
| **Structure** | Phases with **pass/fail gates** (dates are targets) |
| **Focus** | **One active robotics phase** at a time |
| **ROS 2** | **Jazzy in Docker** (supported to May 2029) as the pinned container; move to Lyrical when packages support it |
| **MuJoCo Playground** | **Playground 1.0** uses **PyTorch + RSL-RL** (0.2 used JAX) — follow current quickstart |
| **JAX** | Added in **Phase 3** (`[[JAX (jit, grad, vmap)]]`) |
| **Isaac Sim / Lab** | **Deferred** — MuJoCo covers Phases 0–5 |
| **TAPNet / Depth / Open X** | **Optional side quests** |
| **Nav2 & SLAM** | **Deferred** — mobile robots; balance & walking come first |
| **ESP32 / KiCad / Motors** | Grouped into **Phase 6** |
| **Con-Fin-Ops extras** | Hardware, WhatsApp voice, DPDP, BIM moved to [[confinops-backlog]] |
| **Exercise solutions** | Separated into `Google Deepmind Robotics Roadmap/solutions/` & `Full Stack Developer Roadmap/solutions/` |

---

## 3A. First CAD → Sim → Real Loop (Mar–May 2027)

**Project:** A **pan-tilt head** that follows your body during a set (alongside Phases 1–2).

1. **CAD:** Brackets in [Onshape](https://www.onshape.com/) for two hobby servos.
2. **Sim:** MJCF model in MuJoCo; tune control.
3. **Build:** 3D print at college lab / makerspace / print service.
4. **Electronics:** Pi 5 + PCA9685 servo driver + **separate 5 V supply with shared ground** *(never power servos from the Pi)*.
5. **Software:** Camera + pose detection + ROS 2 Jazzy nodes + controller.
6. **Compare:** Send the same step command to sim & real, plot both, inject measured delay & speed limit into sim.

**Gate:** Smooth tracking + plot comparing sim vs real before and after tuning.

---

## 3B. Your Own LLM → Your Own VLA

| When | Build | Gate |
|---|---|---|
| **Feb–Mar 2027** | `micrograd` + small MLP | Gradients match numerical check |
| **Apr–May** | Tokenizer, attention & tiny GPT | Trains cleanly; explain every tensor shape |
| **Jun–Aug** | Small GPT + KV cache + evals + LoRA fine-tune | Before/after results on fixed test set |
| **Sep–Dec** | Mini-VLA (image + text → actions in sim) | Beats random & scripted baselines |
| **2028** | Fine-tune SmolVLA with LeRobot (+ real arm if funded) | Success rate over 20+ trials w/ failure types |

**Resources:** [Karpathy Zero to Hero](https://karpathy.ai/zero-to-hero.html) · [LLMs from Scratch (Raschka)](https://github.com/rasbt/LLMs-from-scratch) · [Stanford CS336](https://cs336.stanford.edu/) · [nanochat](https://github.com/karpathy/nanochat) · [SmolVLA paper](https://arxiv.org/pdf/2506.01844) · [LeRobot](https://github.com/huggingface/lerobot)

---

## 3C. Full Stack AI Developer Track (`SCARF` Flagship)

| When | Ship | Proof |
|---|---|---|
| **Jan–Mar 2027** | Solid core: auth, tests, CI, deploy | Live demo + passing tests |
| **Apr–Jun** | AI coaching assistant (consent + strict access control) | 50+ eval questions + cost & latency |
| **Jul–Sep** | Phase 0 AI Rep Judge as a product feature | Accuracy report + user feedback |
| **Oct–Dec** | Monitoring, fallbacks, rate limits, backups | Short architecture write-up |

*(Have a coach review anything the assistant tells clients about training or injuries.)*

**Positioning:** *"Full Stack AI Developer who also builds robots."* Two CVs built from the same real repos; 1 write-up/month.

---

## 4. Robotics Phases & Pass/Fail Gates

| Phase | Dates (Target) | Fun Project | Gate |
|---|---|---|---|
| **Phase 0: Reset** | 4–31 Jan 2027 | **AI calisthenics rep judge** (MediaPipe Pose + webcam) | Demo video + human vs program precision/recall table on unseen clips |
| **Phase 1: Frames & Kinematics** | Feb–Mar 2027 | **Digital twin** (webcam drives simulated humanoid arms) | 3-link Jacobian by hand matches numerically; no joint-limit blow-ups |
| **Phase 2: Dynamics & Control** | Apr–May 2027 | **Balance lab** (PID vs LQR vs MPC + Kalman filter) | Single plot: recovery from same push across all 3 controllers + max surviving push |
| **Phase 3: RL + JAX** | Jun–Aug 2027 | **Stand then walk** (PPO, [[JAX (jit, grad, vmap)]], G1 in MuJoCo Playground) | Walking on 3 seeds, DR vs no-DR under identical pushes & friction changes |
| **Phase 4: Signature Project** | Sep–Oct 2027 | **Calisthenics on a humanoid** (retarget squat, lunge, push-up, stretch: handstand via [GMR](https://github.com/YanjieZe/GMR) + [mjlab](https://github.com/mujocolab/mjlab)) | Side-by-side video + per-joint tracking error + short paper-format report |
| **Phase 5: Humanoid Sim Design** | Nov 2027–Jan 2028 | Design biped leg (10 leg joints) in Onshape → MJCF ([Berkeley Humanoid Lite](https://github.com/hybridrobotics/berkeley-humanoid-lite) ref) | Stable walk in randomized sim within motor limits + priced BOM |
| **Phase 6: 1 Joint → 1 Leg** | Feb–Jun 2028 *(funded)* | Electronics safety → 1 actuator bench (CAN / [SimpleFOC](https://github.com/simplefoc/Arduino-FOC)) → sys-ID → 3-joint leg on rail | Sim vs real command tracking plot + tested emergency stop |
| **Phase 7: Full Build** | After Phase 6 *(funded)* | 2nd leg → torso/IMU → tether stand → weight shift → step → walk → arms | Never skip the tether |

---

## 5. Money Snapshot

| Stage | Est. Cost | When |
|---|---|---|
| Phases 0–5 | ₹0 (+ a few thousand ₹ for pan-tilt head) | 2027 |
| Optional [SO-101 arm](https://github.com/TheRobotStudio/SO-ARM100) | ~$120 *(verify local price + duty)* | After Phase 3 |
| Actuator bench & 1 leg | ~$300–$500 *(low estimate)* | Phase 6 |
| Full Humanoid Lite | ~$4,312 *(US parts ref)* | Phase 7 |

---

## 6. Monthly Review

- Did I pass the gate, or only watch videos?
- Can I explain the main idea without notes?
- What was my most wrong prediction?
- Did I sleep enough and keep my rest day?
- Was it fun? If not, what smaller project makes it fun again?


---

<!-- [2/2] Daily Routine/Week 8/Week 8 — Active Day.md -->

*Rolling daily card — do what fits today, leave the rest unchecked, continue here tomorrow.*
*Busy or tired? Just do **Robotics build + Lab log** and stop.*

### Morning Routine

- [ ] Tom Morrison 5 Min Morning Mobility

### [[Developer.canvas|Full Stack Developer Roadmap]]

- [ ] Core Full Stack — [[00. Parallel Execution Hub (SCARF + Gaurav + Robotics)]]
- [ ] SCARF — [[SCARF Codebase Walkthrough & Polish]]
- [ ] Con-Fin-Ops MVP — [[C1.1 Real-Name Check-In & Man-Day Engine]]

### [[Roboticist.canvas|Google Deepmind Robotics Roadmap]]

- [ ] Start Here — [[01. Hardware & Compute Setup (LOQ + RPi 5)]] *(Jazzy Docker + `robotics-portfolio`)*
- [ ] Math & Stats — [[Linear Algebra & 3D Transforms]]
- [ ] AI & LLM/VLA — [[Perceptron & Gradient Descent]] *(Illustrated Guide Ch. 1–2)*
- [ ] ROS 2 & Systems — [[ROS 2 Jazzy Core]]
- [ ] Lab Log — [[TEMPLATE|Lab Notebook]] *(15m: predict → run → what broke)*

### Superhuman Roadmap

- [ ] [[Superhuman.canvas]]
	- [ ] Morning Session
	- [ ] Evening Session


---

# Full Stack Developer Roadmap


---

<!-- [1/32] Full Stack Developer Roadmap/00 - Start Here/00. Parallel Execution Hub (SCARF + Gaurav + Robotics).md -->

# Parallel Execution Hub (SCARF + Gaurav + Robotics)

> [!important] 2027 Focus Rule ([[2027-2028 Master Plan]])
> **SCARF is your flagship Full Stack AI product** (Jan–Mar core → Apr–Jun AI assistant w/ 50+ eval Qs → Jul–Sep Rep Judge feature → Oct–Dec monitoring). **Con-Fin-Ops** hardware, WhatsApp voice, DPDP & BIM live in [[confinops-backlog]]. Keep **one active feature at a time**.


*1-Week Module · 00 - Start Here · Goal: Set up one shared workspace, Git hygiene, and weekly shipping rhythm across SCARF, Con-Fin-Ops, and Robotics.*

## 1. Introduction

You are building **three connected tracks** at the same time — your live fitness coaching platform (**SCARF**), Gaurav's construction-finance-ops startup (**Con-Fin-Ops**), and your **Robotics** portfolio (`Roboticist.canvas` B3/B6). Without one shared folder layout, clear Git rules, and a single active node per track, context-switching burns half your week.

This kickoff module locks down your **4 + 2 + 1 weekly shipping rhythm** so every hour compounds: backend and security work powers both startups, React dashboards reuse the same components, and your OpenCV/YOLO camera benchmarks double-count for both Con-Fin-Ops PPE detection and Robotics perception.

**Read / clone:** [SCARF Platform Repo](https://github.com/Pranav-cmyk/scarf-platform) · [Designed to Scale (System Design)](https://designed-to-scale.vercel.app/) · [LeetCode Company-Wise Problems](https://github.com/liquidslr/leetcode-company-wise-problems)

## 2. Quickstart — Jump Straight to What We're Building

By the end of this week, you'll switch between all three repos in one second with clean Git status and strict `.gitignore` rules:

```bash
mkdir -p ~/dev/{scarf-platform,confinops-mvp,robotics-portfolio,shared-benchmarks}
for repo in scarf-platform confinops-mvp robotics-portfolio; do
  echo "=== $repo ===" && git -C ~/dev/"$repo" status -sb 2>/dev/null || echo "Ready to init"
done
```

Expected output: three clean repo directories under `~/dev/` with zero untracked secrets, `.pt`/`.onnx` weights, or `.mp4` videos.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~35 min) — Git Hygiene & `.gitignore`

- [x] Watch [Git & GitHub Crash Course for Beginners — freeCodeCamp](https://www.youtube.com/watch?v=mAFoROnOfHs) (branching, staging, PRs (pull requests), `.gitignore` — ~0:00–0:35).
- [x] Practice atomic commits and clean `.gitignore` rules across `scarf-platform`, `confinops-mvp`, and `robotics-portfolio`.

> **Why it matters:** A single predictable folder layout and strict `.gitignore` stop huge model weights (`.pt`, `.onnx`), videos (`.mp4`), or `.env` secrets from ever leaking into Git.

**Try it:**

- [x] Copy this week's 3 tiny deliverables (1 SCARF, 1 Gaurav MVP (Minimum Viable Product), 1 Robotics) into your active `Daily Routine/` week note.

*Grab this copy-paste template to turn vague weekly goals into three verifiable artifacts:*

> **Solution (Ex 1 (Weekly Deliverables Template)):** [[00. Parallel Execution Hub (SCARF + Gaurav + Robotics) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~25 min) — Workspace Setup Script & Aliases

- [x] Confirm all 3 repos sit under `~/dev/` with clean `git status` (**Ex 2**).

> **Why it matters:** Muscle-memory aliases (`cdscarf`, `cdconf`, `cdrobo`) make switching between startups and robotics take under 5 seconds.

**Try it:**

- [x] Pick a single shared folder layout on your Lenovo LOQ (`~/dev/scarf-platform`, `~/dev/confinops-mvp`, `~/dev/robotics-portfolio`) so switching contexts takes 5 seconds.

*Run this once to bootstrap your whole dev layout and block heavy AI files from Git forever:*

> **Solution (Ex 2 (Lenovo LOQ Workspace Setup Script)):** [[00. Parallel Execution Hub (SCARF + Gaurav + Robotics) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~45 min) — Full-Stack Spine Orientation

- [x] Review FastAPI Through Udemy.
- [x] Continue Scrimba's Next Module: Data Driven React

> **Why it matters:** Using one `FastAPI`/`Postgres`/`Alembic` + `React`/`Vite`/`TS`/`Tailwind` spine for both SCARF and Gaurav means every bug you fix once speeds up both startups.

#### Day 4 (~45 min) — Shared CV & Robotics Spine (Bite-Sized Parts)

- [x] Watch [OpenCV Python Course (3h 26m)](https://www.youtube.com/watch?v=TMqH2fYhxh0) **(Part 1: ~0:00–0:15 this week; save remaining ~50-min chunks for Track C1)** & set up OpenCV.
- [ ] Watch [Train YOLOv10 on Custom Dataset](https://www.youtube.com/watch?v=PD3r4EyE8Pk) **(Part 1: ~0:00–0:15 this week)**, learn YOLO basics & sketch a custom model plan.
- [ ] Watch [Learn ROS 2: Beginner to Advanced (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) **(Part 1: ~0:00–0:15 this week; continue in Roboticist B3)**.
- [ ] Focus on artifacts that double-count (capture, bbox (bounding box), latency logs) for Gaurav PPE (Personal Protective Equipment) & Robotics B3/B6.

> **Why it matters:** Building one reusable vision pipeline lets the exact same camera benchmarks count toward Gaurav's startup MVP and your Robotics portfolio.

#### Day 5 (~20 min) — Weekly Review & Single-Active-Node Rule

- [ ] Confirm your `shared-benchmarks/` folder exists and pick one tiny Sunday DSA set (2–3 problems from `leetcode-company-wise-problems`).

> **Why it matters:** Only one active **Red** node per track stops you from juggling ten half-finished tutorials at once.

**Try it:**

- [x] Mark one **Red** active node in each of Track A, Track B, Track C1, and `Roboticist.canvas` so you always know your exact next click.

*Use this table as your Monday-morning GPS — one Red node per track, nothing else:*

> **Solution (Ex 3 (Single-Active-Node Rule)):** [[00. Parallel Execution Hub (SCARF + Gaurav + Robotics) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `SCARF` | Your live personal fitness coaching platform (`scarf-platform` repo) |
| `Con-Fin-Ops` | Construction-Finance-Operations — Gaurav's startup connecting site safety/attendance to billing |
| `MVP` | Minimum Viable Product — smallest working version you can demo |
| `PR` | Pull Request — proposed code change reviewed before merging |
| `atomic commit` | One small, focused Git commit representing a single logical change |
| `.gitignore` | File listing folders/files (secrets, weights, videos) Git should never track |
| `git status` | Command showing modified, staged, and untracked files in a repo |
| `FastAPI` | Python framework for building typed HTTP web APIs |
| `API` / `REST` | Application Programming Interface / standard HTTP URL + JSON API style |
| `PostgreSQL` (`Postgres`) | Relational database storing structured rows and tables |
| `Alembic` | Migration tool that versions and applies database schema changes |
| `React` / `Vite` / `TS` / `Tailwind` | UI library / fast frontend bundler / TypeScript (typed JS) / utility CSS |
| `DB` | Database |
| `JSON` | JavaScript Object Notation — standard text format for API data |
| `MP4` | Common video file format for short demo clips |
| `CV` | Computer Vision — extracting meaning from camera frames/images |
| `bbox` | Bounding box — rectangle coordinates around a detected object |
| `OpenCV` | Library for reading cameras, resizing frames, and image processing |
| `YOLO` / `YOLOv10` | "You Only Look Once" — fast real-time object detection AI model |
| `ONNX` | Portable AI model format for running inference on CPUs/edge devices |
| `PPE` | Personal Protective Equipment (hard hats, safety vests) |
| `ROS 2` | Robot Operating System 2 — messaging middleware for robotics |
| `B3` / `B6` | Perception (camera/CV) and Edge (Raspberry Pi 5) blocks in `Roboticist.canvas` |
| `RPi 5` / `RTX 4060` | Raspberry Pi 5 edge computer / your Lenovo LOQ laptop GPU |
| `FPS` | Frames Per Second — how many camera images are processed each second |
| `MuJoCo` | Physics simulator for testing robot control policies |
| `RBAC` | Role-Based Access Control — limiting actions by user role and site |
| `DSA` | Data Structures & Algorithms — core coding interview patterns |
| `pytest` | Python automated testing tool |
| `UX` | User Experience — how smooth and clear an app feels to use |
| `compose.yaml` | Docker Compose file defining multi-container services |
| `REST` / `POST` / `GET` | HTTP actions: `POST` creates/submits data, `GET` reads data |

## 5. Next Module

← Start of Developer Roadmap  |  **Next:** [[01. Shared Tech Stack & Repo Architecture]] — See how one shared tech stack cleanly powers both startups and feeds straight into Robotics.


---

<!-- [2/32] Full Stack Developer Roadmap/00 - Start Here/01. Shared Tech Stack & Repo Architecture.md -->

# Shared Tech Stack & Repo Architecture

*1-Week Module · 00 - Start Here · Goal: Mirror one clean FastAPI + Postgres + React + Docker Compose skeleton across SCARF and Con-Fin-Ops.*

## 1. Introduction

Both [scarf-platform](https://github.com/Pranav-cmyk/scarf-platform) and **Gaurav's Startup MVP** (Minimum Viable Product) share the exact same web blueprint — **FastAPI + PostgreSQL + Alembic + React 18/TS + Tailwind + Docker Compose + Nginx** — so there are no Flask or Express detours.

That shared foundation lets every security check, database migration, and typed React component you build for **SCARF** carry directly into **Con-Fin-Ops**, while feeding vision benchmarks straight into your **Robotics** roadmap.

```
                   ┌──────────────────────────────────────────┐
                   │        SHARED CORE ENGINEERING           │
                   │  FastAPI · SQLAlchemy 2.0 · PostgreSQL   │
                   │  Alembic · Argon2/JWT · React 18 + TS    │
                   │  Tailwind · Docker Compose · Nginx       │
                   └──────┬───────────────────┬───────────────┘
                          │                   │
             ┌────────────▼───────┐   ┌───────▼───────────────┐
             │   SCARF Platform   │   │   Gaurav's Startup    │
             │  @xyflow canvas    │   │   Con-Fin-Ops MVP     │
             │  Coaching KPIs     │   │   DACS / RA Billing   │
             │  Ollama / LLM      │   │   YOLO + OpenCV Pipe  │
             └────────────────────┘   └───────────┬───────────┘
                                                  │  (Shared CV & Edge!)
                                      ┌───────────▼───────────┐
                                      │   Robotics Roadmap    │
                                      │  B3 Perception (Cam)  │
                                      │  B6 RPi 5 Edge (SSH)  │
                                      └───────────────────────┘
```

`CS50X/`, `FreeCodeCamp/`, and `JS Mastery/` stay untouched as reference; `Developer.canvas` tracks only active shipping.

**Read / clone:** [SCARF Platform Repo](https://github.com/Pranav-cmyk/scarf-platform) · [FastAPI SQL Databases Guide](https://fastapi.tiangolo.com/tutorial/sql-databases/) · [React Flow Getting Started](https://reactflow.dev/learn/tutorials/getting-started-with-react-flow-components)

## 2. Quickstart — Jump Straight to What We're Building

Boot `scarf-platform` and hit its OpenAPI map through Nginx in 2 commands:

```bash
docker compose up --build -d && curl -s http://localhost/api/openapi.json | jq '.paths | keys[:5]'
```

Expected output: `["/api/auth/login", "/api/auth/logout", "/api/auth/me", ...]` served through `frontend` (Nginx) → `backend` (FastAPI) → `postgres` (internal only).

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Backend Container & Request Trace

- [ ] Watch [FastAPI, Postgres, SQLAlchemy, Alembic & Docker Compose Setup](https://www.youtube.com/watch?v=JWQEostzy60) (`compose.yaml`, session dep (per-request DB connection), Alembic step — ~0:00–0:40).
- [ ] Focus on internal-only `postgres` (no public port), pre-traffic migrations, and yielding one DB session per request.

> **Why it matters:** Keeping Postgres off the public network and running migrations before FastAPI starts prevents both accidental data leaks and startup crashes.

**Try it:**

- [ ] Run `docker compose up --build` locally in `scarf-platform` and trace one HTTP (web) request from React → Nginx (reverse proxy) (`/api/*`) → FastAPI → PostgreSQL → back.

*Follow a live request across all 5 hops from browser click to database and back:*

> **Solution (Ex 1 (End-to-End Request Trace)):** [[01. Shared Tech Stack & Repo Architecture — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — Typed Frontend Contract

- [ ] Watch [Learn TypeScript — Crash Course (1h)](https://www.youtube.com/watch?v=ZvZ7gvcmPmI) **(Part 1: ~0:00–0:30: interfaces, unions, generics; save 0:30–1:00 for Day 4 or Track A)**.
- [ ] Watch [React & TypeScript — Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=FJDVKeh7RJI) **(Part 1: ~0:00–0:15: component typing)**.
- [ ] Mirror Pydantic v2 (Python schema validator) models as TypeScript interfaces so renames fail at `tsc -b` (compile check).

> **Why it matters:** When frontend types match backend schemas, renaming a field breaks the build immediately instead of silently failing in front of a user.

#### Day 3 (~35 min) — Mirror `confinops-mvp` Repo Skeleton

- [ ] Replicate the exact `backend/ + frontend/ + compose.yaml` layout inside `~/dev/confinops-mvp` so both startups feel identical to work in.

> **Why it matters:** Identical folder trees mean zero guesswork when copying auth, Alembic, or Nginx configs between SCARF and Gaurav's startup.

**Try it:**

- [ ] Mirror the exact `backend/ + frontend/ + compose.yaml` folder skeleton when creating your `confinops-mvp` repo so every security & deployment pattern carries straight over.

*Generate the complete 4-service repo layout in one copy-paste:*

> **Solution (Ex 2 (Mirrored `confinops-mvp` Skeleton)):** [[01. Shared Tech Stack & Repo Architecture — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~30 min) — Lock Shared Engineering Rules

- [ ] Finish [Learn TypeScript — Crash Course (1h)](https://www.youtube.com/watch?v=ZvZ7gvcmPmI) **(Part 2: ~0:30–1:00)**.
- [ ] Add `ENGINEERING_RULES.md` to both repos so schema, secrets, money, and merge gates stay consistent.

> **Why it matters:** Writing down six non-negotiable guardrails once prevents accidental `float` money bugs and un-reviewed `create_all()` shortcuts later.

**Try it:**

- [ ] Write down one rule you'll reuse across both repos (e.g., always use Alembic (schema migrations), never hardcode secrets, always return typed Pydantic responses).

*Pin these 6 rules right in your repo root so every PR follows the same playbook:*

> **Solution (Ex 3 (`ENGINEERING_RULES.md`)):** [[01. Shared Tech Stack & Repo Architecture — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~20 min) — Quick Wrap & Architecture Check

- [ ] Verify both `scarf-platform` and `confinops-mvp` share clean `.env.example`, `compose.yaml`, and `ENGINEERING_RULES.md` files.
- [ ] Skim the [FastAPI SQL Databases Guide](https://fastapi.tiangolo.com/tutorial/sql-databases/) to preview next week's backend work.

> **Why it matters:** Confirming the foundation works cleanly before writing feature code saves hours of Docker and TypeScript debugging in Track A.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ORM` (`SQLAlchemy 2.0`) | Object-Relational Mapper — lets Python code talk to SQL tables |
| `Alembic` | Version-controlled database migration tool (tracks table changes safely) |
| `Argon2` / `JWT` | Password hashing algorithm / JSON Web Token for signed login sessions |
| `Docker Compose` | Tool running multiple containers (`postgres`, `backend`, `frontend`) together |
| `Nginx` (`reverse proxy`) | Front-door server serving React static files and forwarding `/api/*` to FastAPI |
| `Pydantic v2` | Python library validating incoming/outgoing API data shapes |
| `BaseSettings` | Pydantic helper that reads and validates `.env` environment variables |
| `tsc -b` | TypeScript compiler build check that catches mismatched field types |
| `interfaces` / `unions` / `generics` | TypeScript tools for describing object shapes, allowed values, and reusable types |
| `DACS` | Daily Attendance & Compliance System for construction workers |
| `RA Billing` | Running Account billing — periodic progress-based contractor payouts |
| `Ollama` / `LLM` | Local runner for Large Language Models (used by SCARF's AI copilot) |
| `@xyflow` | React Flow library for interactive node-and-edge planning canvases |
| `KPI` | Key Performance Indicator — headline metric tracked on a dashboard |
| `CV` / `YOLO` / `OpenCV` | Computer Vision / real-time object detector / image processing library |
| `RPi 5` / `SSH` | Raspberry Pi 5 / Secure Shell remote terminal login |
| `HTTP` / `JSON` | Web request-response protocol / structured text data format |
| `DB` / `session dep` | Database / FastAPI dependency yielding one clean DB session per request |
| `AuthZ` | Authorization — verifying a signed-in user is allowed to read/edit a record |
| `response_model` | FastAPI setting enforcing exact fields returned by an endpoint |
| `201` / `403` / `404` / `409` / `422` | HTTP codes: Created / Forbidden / Not Found / Conflict / Validation Error |
| `BIGINT` / `NUMERIC(14, 2)` | Exact SQL number types used for money (unlike imprecise `float`) |
| `paise` | 1/100th of an Indian Rupee (stored as an integer to avoid rounding bugs) |
| `UTC` / `TIMESTAMPTZ` | Coordinated Universal Time / timezone-aware SQL timestamp column |
| `compose.yaml` | Config file describing containers, internal network, volumes, and healthchecks |
| `env var` | Environment variable holding config or secrets outside source code |
| `merge gate` | Automated checks (`pytest` + build) that must pass before pushing `main` |

## 5. Next Module

← [[00. Parallel Execution Hub (SCARF + Gaurav + Robotics)]]  |  **Next:** [[02. Glodon Benchmark & Con-Fin-Ops Spec]] — Keep the full Glodon benchmark and Con-Fin-Ops product spec in one clean reference note.


---

<!-- [3/32] Full Stack Developer Roadmap/00 - Start Here/02. Glodon Benchmark & Con-Fin-Ops Spec.md -->

# Glodon Benchmark & Con-Fin-Ops Spec

*1-Week Module · 00 - Start Here · Goal: Distill Glodon's smart-site suite into one sharp, software-first Con-Fin-Ops MVP spec.*

## 1. Introduction

This reference consolidates **Gaurav's Glodon Smart Site benchmark PDF** (`PMSmart` / `Gsite 2.0`), 16-point email, and whiteboard sessions into one mobile-readable product spec.

It maps what big incumbents do on construction sites and highlights **Con-Fin-Ops's** sharper software-first wedge: connecting verified daily attendance and AI safety logs directly to faster, certified **RA billing** payouts — with zero upfront hardware CAPEX.

### Core Product Reference

- **Real-Name Attendance & Onboarding:** One-time KYC (Know Your Customer — national ID, trade, safety induction, face template), **sub-1s anti-spoofing facial turnstiles**, **offline-caching Android PDAs** (handheld scanners), **smart helmet QR / RFID** (barcode / radio tag), automated man-days (subcontractor × trade × shift), **ghost-worker flagging** (abnormal OT (overtime), unverified labor, expired inductions), and **Gate LED telemetry** (headcount by trade).
- **Four On-Site Hardware Layers (*"Terminal + Cloud"*):** Gate & Access (turnstiles, LED boards, PDAs) · AI Vision & Edge (HD IP cameras + **Edge AI Boxes** for PPE, zone intrusion, smoke/fire) · Audio Alerts (IP loudspeakers) · Material & Equipment IoT (smart weighbridges with **LPR**, crane black boxes, dust/noise sensors for **BOQ** reconciliation).
- **Software Command Center Modules:** Site LED Wall (live workforce telemetry + closed-loop AI safety feed) · Enterprise Rollup (2D/3D BIM pin-drop **NCRs**/**RFIs** + CXO rollup across ~50 sites).

| Layer | Glodon (`PMSmart` / `Gsite`) | Con-Fin-Ops (`Gaurav's Startup`) |
|---|---|---|
| **Primary Output** | Safety alerts, headcount dashboards, monthly reports | **Auditable daily work-completion & attendance logs triggering certified RA billing** |
| **CAPEX Model** | Builder pays upfront for turnstiles, edge boxes & SaaS | **Zero upfront software cost** to Tier-1 builders; plugs into existing **Matrix / eSSL / ZKTeco** gates & ERPs |
| **Cash Flow & Payouts** | Subcontractors/workers wait **30–60 days** for manual bill verification | **Same-day NBFC liquidity** for subcontractors, vendors & daily-wage labor backed by AI audit logs |

**Targets:** **~300 ms** AI latency, **99.9%** uptime; **WhatsApp** voice notes (~2-min updates), **SAP / Oracle** ERPs (enterprise accounting systems); cut **RERA ~11% delay penalties** (`SBI MCLR + 2%`, `SPI > 1.0`) & **~5% JMS billing leakage** (Joint Measurement Sheet mismatch); optional **Acko** insurance/OPD (clinic cover) & escrow (`1%` fee). **Order:** software MVP pipeline first, hardware second.

## 2. Quickstart — Jump Straight to What We're Building

Preview the exact 5-step data pipeline our entire **Track C1** MVP implements:

```text
GATE/CHECK-IN (HMAC + idempotency_key) -> VISION/CV (~280 ms PPE event) -> TICKET LOOP (OPEN->RESOLVED)
-> LEDGER ROLLUP (integer paise in 1 DB tx) -> OUTBOX PAYOUT (signed ERP/NBFC webhook)
```

Expected outcome: one immutable `event_id` turns a real-world worker shift into an auditable, double-payout-proof RA bill line.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Auditable Event Ledger & Scope Freeze

- [ ] Watch [Design Software Systems Like a Senior Engineer — freeCodeCamp](https://www.youtube.com/watch?v=soTfFFIQQ8U) (framing/tradeoffs — **~0:00–0:25**).
- [ ] Watch [AI System Design — 5h Marathon](https://www.youtube.com/watch?v=80R4SksuKzg) **(Part 1: ~0:00–0:15: ingestion diagram this week; keep the rest as reference)**.
- [ ] Compare an append-only event ledger vs mutable dashboard rows.

> **Why it matters:** When real money (RA billing) depends on attendance and safety logs, an append-only history proves *why* a payout happened and stops silent tampering.

**Try it:**

- [ ] Underline the **5 features strictly required for the MVP (Minimum Viable Product) demo** (check-in → PPE/zone CV → ticket → man-day/RA billing webhook → dashboard) and park the rest in C2/C3 so scope never explodes.

*Freeze your MVP boundary here so shiny hardware ideas never hijack week 1:*

> **Solution (Ex 1 (`MVP_SCOPE.md`)):** [[02. Glodon Benchmark & Con-Fin-Ops Spec — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~35 min) — Multi-Tenant Site Isolation

- [ ] Watch [Designing Scalable Multi-Tenant Architectures with PostgreSQL](https://www.youtube.com/watch?v=A8_FLPHc4KU) (`tenant_id`/`site_id` shared schema vs separate schemas — ~0:00–0:35).
- [ ] Focus on isolating ~50 sites with `site_id` FKs (foreign keys), composite indexes, and query-level AuthZ (authorization).

> **Why it matters:** Multi-tenancy lets one database serve ~50 construction sites cheaply while guaranteeing Site A can never see Site B's workers or bills.

**Try it:**

- [ ] Draft a 5-line data flow showing how **one** worker event moves from gate/camera all the way to certified RA billing (Running Account payout).

*Trace one worker shift from gate scan to certified payout in five crystal-clear lines:*

> **Solution (Ex 2 (5-Line Worker Event → Certified RA Billing Flow)):** [[02. Glodon Benchmark & Con-Fin-Ops Spec — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~25 min) — Review & Handoff to Track A

- [ ] Re-read your `MVP_SCOPE.md` and confirm every feature maps cleanly to a table or API endpoint you'll build in Track A.
- [ ] Jot down 2 open product questions for Gaurav (e.g., penalty amount per unresolved critical ticket, shift cutoff time in UTC/IST).

> **Why it matters:** Clarifying money rules (penalties and shift cutoffs) before coding beats refactoring billing tables mid-demo.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `PMSmart` / `Gsite 2.0` | Glodon's existing smart construction-site hardware + software suite |
| `Con-Fin-Ops` | Construction-Finance-Operations (Gaurav's startup model) |
| `KYC` | Know Your Customer — one-time identity and document check |
| `anti-spoofing` | Face-check protection blocking printed photos or phone screens |
| `PDA` | Rugged handheld Android scanner used by site supervisors |
| `QR` / `RFID` | Quick Response barcode / Radio-Frequency ID smart tag |
| `OT` | Overtime hours worked beyond a standard shift |
| `LED` | Bright outdoor display board showing live site headcount |
| `HD IP camera` | High-definition network camera streaming video over Ethernet/Wi-Fi |
| `Edge AI Box` | Small on-site computer running AI detection without cloud lag |
| `PPE` | Personal Protective Equipment (helmet, reflective vest) |
| `IoT` | Internet of Things — connected weighbridges, cranes, and dust/noise sensors |
| `LPR` | License Plate Recognition — reading truck plates automatically |
| `BOQ` | Bill of Quantities — master list of planned materials and work items |
| `BIM` | Building Information Modeling — 2D/3D digital twin of the building |
| `NCR` | Non-Conformance Report — documented quality or safety defect |
| `RFI` | Request for Information — formal engineering clarification question |
| `CXO` | Top executive leadership (CEO, CFO, COO) viewing multi-site rollups |
| `RA billing` | Running Account billing — periodic payout for verified work completed |
| `CAPEX` | Capital Expenditure — upfront purchase cost for hardware/software |
| `SaaS` | Software as a Service — subscription software |
| `ERP` | Enterprise Resource Planning — accounting/ops suite (e.g., SAP, Oracle) |
| `NBFC` | Non-Banking Financial Company — lender advancing fast working capital |
| `RERA` | Real Estate Regulatory Authority — Indian housing regulator penalizing delays |
| `SBI MCLR` | State Bank of India Marginal Cost of Lending Rate (penalty benchmark) |
| `SPI` | Schedule Performance Index (`> 1.0` means project is ahead of schedule) |
| `JMS` | Joint Measurement Sheet — signed work count used to approve contractor bills |
| `OPD` | Outpatient Department — clinic/doctor visit insurance benefit |
| `escrow` | Neutral holding account releasing money only when conditions are met |
| `MVP` | Minimum Viable Product — smallest software slice proving the core flow |
| `multi-tenant` | One shared app/database keeping each site's data strictly isolated |
| `FK` | Foreign Key — SQL link tying a row to its parent site/worker |
| `AuthZ` | Authorization — query-level check restricting access to allowed sites |
| `idempotency_key` | Unique event ID stopping duplicate scans/retries from double-counting |
| `RTSP` | Real-Time Streaming Protocol used by IP security cameras |
| `ONNX` | Portable AI model format for fast local inference |
| `HMAC` | Hash-based Message Authentication Code — secret-key request signature |
| `transactional outbox` | Pattern storing a DB update + outgoing webhook together in one atomic step |
| `TTS` | Text-to-Speech — automated voice warnings over site speakers |
| `SAM 2` | Segment Anything Model 2 — advanced image/video segmentation AI |
| `KPI` / `ms` / `UTC` | Key Performance Indicator / milliseconds / Coordinated Universal Time |

## 5. Next Module

← [[01. Shared Tech Stack & Repo Architecture]]  |  **Next:** [[FastAPI, Pydantic v2 & REST Design]] — Dive into the shared FastAPI backend that drives both SCARF and Gaurav's Startup.


---

<!-- [4/32] Full Stack Developer Roadmap/Track A - Core Full Stack/FastAPI, Pydantic v2 & REST Design.md -->

# FastAPI, Pydantic v2 & REST Design

*1-Week Module · Track A · Goal: Ship typed FastAPI endpoints (`POST/GET /api/events`), dependency injection, and real `/api/ready` DB probes.*

## 1. Introduction

FastAPI drives both `scarf-platform/backend` and **Gaurav's Startup (Con-Fin-Ops)** API. This week teaches the thin-router pattern shared by both apps: validate incoming JSON with **Pydantic v2**, inject the DB session and current user with `Depends(...)`, push business logic into service helpers (`analytics.py`, `billing.py`), and return strict typed schemas.

You'll also learn two production guardrails you'll reuse everywhere: returning `409 Conflict` when two tabs edit the same record simultaneously, and separating **liveness** (`/api/health`) from **readiness** (`/api/ready` running `SELECT 1`).

**Read / clone:** [FastAPI SQL Databases Guide](https://fastapi.tiangolo.com/tutorial/sql-databases/) · [SCARF Backend Routers](https://github.com/Pranav-cmyk/scarf-platform)

## 2. Quickstart — Jump Straight to What We're Building

Here is the core schema shape guarding Con-Fin-Ops's camera-event API from bad payloads:

```python
from pydantic import BaseModel, Field

class SafetyEventIn(BaseModel):
    site_id: str
    camera_id: str
    violation_type: str  # "no_helmet" | "no_vest" | "zone_intrusion"
    confidence: float = Field(ge=0.0, le=1.0)
    snapshot_url: str
```

Expected output: passing `confidence=1.5` automatically triggers HTTP `422 Unprocessable Entity` before your handler even runs.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~50 min) — Routing, Pydantic v2 & First Schema

- [ ] Watch [Python API Development (FastAPI, Pydantic, SQLAlchemy, Postgres, Auth, Pytest, Docker) — freeCodeCamp](https://www.youtube.com/watch?v=0sOvCWFmrtA) **(Part 1: ~0:00–0:50 — intro, routes, Pydantic schemas)** (outline: [freeCodeCamp News](https://www.freecodecamp.org/news/creating-apis-with-python-free-19-hour-course/)).
- [ ] Practice `Literal`, `Field(ge=0, le=1)` (bounds check), `from_attributes=True`, and auto `422` (validation error).

> **Why it matters:** Strict Pydantic schemas stop malformed camera/gate payloads right at the door so bad data never reaches PostgreSQL or billing math.

#### Day 2 (~45 min) — Status Codes & `/api/events` Endpoint

- [ ] Watch [Python API Development — freeCodeCamp](https://www.youtube.com/watch?v=0sOvCWFmrtA) **(Part 2: ~0:50–1:35 — `HTTPException`, status codes; skip later hours until needed as reference)**.
- [ ] Wire `POST/GET /api/events` and test both happy-path (`201`) and invalid (`422`) requests in `/docs`.

> **Why it matters:** Explicit HTTP status codes (`201`, `409`, `422`, `503`) make your React frontend and automated tests simple to reason about.

**Try it:**

- [ ] Build a clean `/api/events` POST + GET endpoint in FastAPI using strict Pydantic v2 validation and verify `/docs` (OpenAPI interactive UI) rejects `confidence=1.5` with `422` (Validation Error).

*Copy this complete router and watch FastAPI auto-generate Swagger docs + strict validation:*

> **Solution (Ex 2 (`POST/GET /api/events`)):** [[FastAPI, Pydantic v2 & REST Design — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~40 min) — Typed Dependencies (`deps.py`)

- [ ] Watch [FastAPI + SQLAlchemy 2 + Alembic + Postgres](https://www.youtube.com/watch?v=gg7AX1iRnmg) **(Part 1: ~0:00–0:40 — `Annotated[..., Depends(...)]`, routers)**.
- [ ] Keep `deps.py` DRY (Don't Repeat Yourself) so every route shares one clean DB session and auth check.

> **Why it matters:** Injecting `db: DbDep` and `user: CurrentUser` once in `deps.py` prevents leaked DB connections and copy-pasted auth bugs across dozens of routes.

**Try it:**

- [ ] Read `backend/app/routers/programs.py` and `coaching.py` in `scarf-platform` and trace how `deps.py` injects the current user and DB session (`Depends`).

*Peek at SCARF's own dependency-injection pattern — every endpoint stays crisp and readable:*

> **Solution (Ex 1 (`deps.py` Injection Pattern)):** [[FastAPI, Pydantic v2 & REST Design — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~30 min) — Liveness vs Readiness Probes

- [ ] Separate `/api/health` (liveness) vs `/api/ready` (readiness) and verify `/api/ready` returns `503` (Service Unavailable) when Postgres is stopped.

> **Why it matters:** Load balancers and Docker need a real DB readiness probe (`SELECT 1`) so they stop sending user traffic to a container that lost its database.

**Try it:**

- [ ] Add a `/api/ready` endpoint that executes `SELECT 1` on PostgreSQL and returns `503` (Service Unavailable) if the DB is unreachable.

*Test stopping Postgres and watch `/api/health` stay `200` while `/api/ready` flips cleanly to `503`:*

> **Solution (Ex 3 (Liveness vs Readiness Probe)):** [[FastAPI, Pydantic v2 & REST Design — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~20 min) — Quick Wrap & `/docs` Screenshot

- [ ] Save a screenshot of `/docs` showing `POST/GET /api/events` and `/api/ready` into your weekly demo note.
- [ ] Double-check you have zero raw `SessionLocal()` calls inside route handlers.

> **Why it matters:** A clean `/docs` contract is your easiest proof-of-work artifact for Gaurav and unlocks next week's PostgreSQL persistence layer.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `FastAPI` | High-speed Python framework built on ASGI for typed web APIs |
| `ASGI` | Asynchronous Server Gateway Interface — modern Python async web standard |
| `REST` | Representational State Transfer — URL + HTTP verb (`GET`/`POST`) API design |
| `Pydantic v2` | Python library validating request/response JSON shapes automatically |
| `DTO` / schema | Data Transfer Object (`SafetyEventIn`/`Out`) defining exact API input/output |
| `Literal` | Python type restricting a string field to an exact list of allowed values |
| `Field(ge=0, le=1)` | Pydantic constraint (`ge` = greater/equal, `le` = less/equal) |
| `from_attributes=True` | Lets Pydantic convert SQLAlchemy DB objects directly into JSON responses |
| `extra="forbid"` | Rejects unexpected unknown JSON keys instead of silently ignoring them |
| `HttpUrl` | Pydantic validator ensuring a field is a properly formatted `http(s)://` URL |
| `UUID` | Universally Unique Identifier — random 128-bit ID (harder to guess than `1, 2, 3`) |
| `Annotated[..., Depends(...)]` | FastAPI dependency injection — wires DB sessions/auth cleanly into routes |
| `DRY` | Don't Repeat Yourself — share common logic in `deps.py` instead of copy-pasting |
| `HTTPException` | FastAPI error raised to return a specific HTTP status code and JSON message |
| `OpenAPI` / `/docs` | Auto-generated interactive Swagger API docs created by FastAPI |
| `liveness` (`/api/health`) | Probe checking only "is the Python process still running?" |
| `readiness` (`/api/ready`) | Probe checking "can the API actually reach PostgreSQL (`SELECT 1`)?" |
| `optimistic concurrency` | Passing `expected_version` so stale writes fail safely instead of overwriting |
| `201` / `401` / `409` / `422` / `503` | Created / Unauthorized / Conflict / Validation Error / Service Unavailable |
| `DB` / `SQLAlchemy` | Database / Python ORM talking to PostgreSQL |
| `ORM` | Object-Relational Mapper — maps Python classes to database tables |

## 5. Next Module

← [[02. Glodon Benchmark & Con-Fin-Ops Spec]]  |  **Next:** [[PostgreSQL, SQLAlchemy 2.0 & Alembic]] — Persist those validated FastAPI payloads safely in PostgreSQL with SQLAlchemy 2.0 and Alembic.


---

<!-- [5/32] Full Stack Developer Roadmap/Track A - Core Full Stack/PostgreSQL, SQLAlchemy 2.0 & Alembic.md -->

# PostgreSQL, SQLAlchemy 2.0 & Alembic

*1-Week Module · Track A · Goal: Model normalized tables, run reviewed Alembic migrations, and aggregate headcount/RA billing in one SQL round-trip.*

## 1. Introduction

Both startups store **relational, auditable truth** — **SCARF** freezes completed workout snapshots so later card edits never rewrite history, and **Con-Fin-Ops** computes certified **RA billing** (Running Account payouts) from immutable attendance logs.

This module shows you how to write clean SQLAlchemy 2.0 `select()` + `.where()` queries, push aggregations (`GROUP BY`, `SUM`) into PostgreSQL, change tables strictly through **Alembic** migrations (never `create_all()` in prod), and store money (**₹**) as **integer paise** (`BIGINT`) or `NUMERIC(14, 2)` — never `float`.

**Read / clone:** [FastAPI SQL Tutorial](https://fastapi.tiangolo.com/tutorial/sql-databases/) · [SCARF `models.py` & `alembic/`](https://github.com/Pranav-cmyk/scarf-platform)

## 2. Quickstart — Jump Straight to What We're Building

One typed SQLAlchemy 2.0 query counts verified workers per trade straight inside PostgreSQL:

```python
stmt = (
    select(AttendanceLog.trade, func.count(AttendanceLog.id))
    .where(AttendanceLog.site_id == site_id, AttendanceLog.status == "GREEN")
    .group_by(AttendanceLog.trade)
)
```

Expected output: `[("Mason", 42), ("Carpenter", 19), ("MEP", 14)]` in a single fast SQL round-trip (zero N+1 loops).

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~45 min) — Relational Keys & `ON DELETE` Safety

- [ ] Watch [Relational Database Design — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=26ls5lNiijk) **(Part 1: ~0:00–0:25 — FKs (foreign keys), `CASCADE` vs `SET NULL`, normalization)**.
- [ ] Watch [PostgreSQL Full Course — freeCodeCamp (4h)](https://www.youtube.com/watch?v=qw--VYLpxG4) **(Part 1: ~0:00–0:20 — `CREATE TABLE`, `GROUP BY`; remaining hours optional reference)** (or [PostgreSQL Beginner Tutorial](https://www.youtube.com/watch?v=SpfIwlAYaKk)).
- [ ] Focus on `ON DELETE SET NULL` (preserves history when a parent is deleted) and `BIGINT` paise (exact integer money).

> **Why it matters:** A single wrong `CASCADE` rule can wipe months of completed workouts or auditable billing records when someone deletes a card or archives a worker.

**Try it:**

- [ ] Inspect `backend/alembic/versions/0001_initial.py` in `scarf-platform` and note how `ON DELETE SET NULL` protects workout history.

*Check SCARF's very first migration to see how real production schemas protect history:*

> **Solution (Ex 1 (`ON DELETE SET NULL` Check)):** [[PostgreSQL, SQLAlchemy 2.0 & Alembic — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — SQLAlchemy 2.0 Models & Alembic Intro

- [ ] Watch [FastAPI Part 15: PostgreSQL & Alembic (Corey Schafer)](https://www.youtube.com/watch?v=e8NnDz8uT7o) (~0:00–0:20).
- [ ] Watch [FastAPI with SQLAlchemy 2, Alembic & Postgres](https://www.youtube.com/watch?v=gg7AX1iRnmg) (`Mapped[...]`, `select()` — ~0:00–0:15).
- [ ] Watch [Alembic Intro — Migrations & Autogenerate](https://www.youtube.com/watch?v=i9RX03zFDHU) (~0:00–0:10) — focus on `target_metadata` and always reviewing autogenerated scripts.

> **Why it matters:** Always reviewing Alembic migrations catches accidental column drops before they ever hit live data.

#### Day 3 (~45 min) — Migrate the 4 Core Con-Fin-Ops Tables

- [ ] Add `sites`, `workers`, `attendance_logs`, and `safety_tickets` with `UniqueConstraint`, `CheckConstraint`, and composite indexes.

> **Why it matters:** Database-level constraints reject negative pay rates, duplicate badge scans, and invalid ticket statuses even if a script bypasses FastAPI.

**Try it:**

- [ ] Design 4 normalized (non-duplicated) tables for Gaurav's Startup: `sites`, `workers`, `attendance_logs`, and `safety_tickets` — generate and apply your first Alembic migration (`alembic upgrade head`).

*Drop these 4 typed SQLAlchemy 2.0 models in and apply your first clean Alembic migration:*

> **Solution (Ex 2 (SQLAlchemy 2.0 Models + Alembic)):** [[PostgreSQL, SQLAlchemy 2.0 & Alembic — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~35 min) — Conditional Aggregation Query (Zero N+1)

- [ ] Replace any Python-loop counting with one `COUNT(CASE WHEN ... END)` SQLAlchemy query returning `GREEN / RED / ABSENT` + certified paise.

> **Why it matters:** Aggregating inside PostgreSQL stays fast at 50,000 rows while a Python N+1 loop grinds a dashboard to a halt.

**Try it:**

- [ ] Write a single SQLAlchemy 2.0 query returning daily `GREEN / RED / ABSENT` headcount grouped by `subcontractor` and `trade` (no N+1 loop!).

*Compute headcount AND certified rupee payouts in a single clean SQL scan:*

> **Solution (Ex 3 (Conditional Aggregation Query)):** [[PostgreSQL, SQLAlchemy 2.0 & Alembic — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~20 min) — Quick Wrap & Migration Check

- [ ] Run `alembic current` and confirm all money columns use `BigInteger` (never `Float`).
- [ ] Save one terminal screenshot of your headcount query output for your weekly review.

> **Why it matters:** Verified migrations and exact integer money math are the bedrock before you add auth, roles, and security tests next week.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ORM` (`SQLAlchemy 2.0`) | Object-Relational Mapper — maps Python classes to PostgreSQL tables |
| `Alembic` | Schema migration tool tracking every table change like Git commits |
| `target_metadata` | Tells Alembic which SQLAlchemy models to diff for autogenerate |
| `alembic upgrade head` | Applies every pending migration up to the latest version |
| `FK` (`ForeignKey`) | Link guaranteeing a child row points to a real parent row |
| `ON DELETE CASCADE` | Deleting a parent automatically wipes its linked child rows |
| `ON DELETE SET NULL` | Deleting a parent clears the FK link (`NULL`) while keeping history intact |
| `ON DELETE RESTRICT` | Blocks deleting a parent row if historical child rows still reference it |
| `normalization` | Splitting repeated data into linked tables so facts live in one place |
| `UniqueConstraint` | DB rule stopping duplicate rows (e.g., same `employee_code` on one site) |
| `CheckConstraint` | DB rule enforcing valid values (`daily_rate_paise > 0`, allowed statuses) |
| `idempotency_key` | Unique event ID ensuring repeated gate scans never insert duplicate rows |
| `BIGINT` / `NUMERIC(14, 2)` | Exact SQL number types safe for money (unlike floating-point `float`) |
| `paise` | 1/100th of an Indian Rupee (`₹650.50` = `65050` integer paise) |
| `RA billing` | Running Account billing — periodic progress-based contractor payment |
| `Mapped[...]` | SQLAlchemy 2.0 typed column declaration matching Python type hints |
| `GROUP BY` / `SUM` | SQL aggregation grouping rows by trade/subcontractor inside Postgres |
| `COUNT(CASE WHEN ... END)` | Conditional SQL count computing multiple status totals in one scan |
| `N+1 query` | Performance bug running 1 query per row inside a Python loop |
| `UUID` | Universally Unique Identifier — random 128-bit primary key |
| `Index` | Sorted lookup structure speeding up filtered `WHERE` queries |
| `snapshot_json` | Frozen copy of workout data saved at completion so later edits don't rewrite past logs |

## 5. Next Module

← [[FastAPI, Pydantic v2 & REST Design]]  |  **Next:** [[Auth, RBAC, Security & Firewalls]] — Lock down every endpoint, cookie, secret, and tenant boundary using OWASP-grade security.


---

<!-- [6/32] Full Stack Developer Roadmap/Track B - SCARF Platform/SCARF Codebase Walkthrough & Polish.md -->

# SCARF Codebase Walkthrough & Polish

*1-Week Module · Track B · Goal: Seed a real 4-week block, log sets on your phone over LAN Wi-Fi, file 5 UX issues, and prove `snapshot_json` immutability.*

## 1. Introduction

[scarf-platform](https://github.com/Pranav-cmyk/scarf-platform) already includes an `@xyflow/react` program canvas, sequential client **Today** view, frozen `snapshot_json` history, `409` optimistic locking, and Argon2/cookie auth. Before adding new features, this week polishes the daily gym UX (user experience) for **Archana & Harshita**:

- Fast numeric entry for sets/reps/load/RPE
- Distinct **trainer-private notes** vs **client-visible cues**
- Clear empty/loading/offline-retry states in `ClientToday.tsx`

**Read / clone:** [SCARF Platform Repo](https://github.com/Pranav-cmyk/scarf-platform) · [Your Client Routines (`Routine/`)](../../Routine/)

## 2. Quickstart — Jump Straight to What We're Building

One HTML attribute opens the phone numeric keypad and stops iOS auto-zoom in the gym:

```tsx
<input type="text" inputMode="decimal" className="min-h-11 w-20 text-center text-base tabular-nums" value={load} onChange={(e) => setLoad(e.target.value)} />
```

Expected output: tapping the load box on your phone pops open the decimal keypad with a 44px thumb-friendly target and zero jarring screen zoom.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~35 min) — Trace Backend & Migrations

- [ ] Watch [FastAPI + Postgres + SQLAlchemy + Alembic + Docker Compose](https://www.youtube.com/watch?v=JWQEostzy60) (~0:00–0:20).
- [ ] Watch [Setting Up Alembic with SQLAlchemy](https://www.youtube.com/watch?v=nt5sSr1A_qw) (~0:00–0:15) alongside `scarf-platform/backend/`.
- [ ] Trace where `snapshot_json` (frozen workout log) gets saved and confirm private vs client-visible columns.

> **Why it matters:** Testing on your own phone over Wi-Fi exposes tiny gym annoyances (zooming inputs, tiny tap targets) that you never notice on a laptop screen.

#### Day 2 (~35 min) — Seed a Real 4-Week Block & Phone Walk-Through

- [ ] Load one real 4-week block into SCARF and complete an entire workout one-handed on your phone over local Wi-Fi.

> **Why it matters:** Real data from Archana's or Harshita's routine reveals edge cases (long cues, decimal loads) that fake `"Test 1"` cards never trigger.

**Try it:**

- [ ] Seed one full 4-week block from Archana's or Harshita's actual markdown routine into SCARF and walk through an entire workout on your phone via local Wi-Fi (`LAN IP`).

*Grab this realistic seed JSON, find your LAN IP, and test the numeric keypad input live:*

> **Solution (Ex 1 (4-Week Seed + Phone Test + Numeric Input)):** [[SCARF Codebase Walkthrough & Polish — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~45 min) — Pytest Fixtures & Log 5 Phone UX Issues

- [ ] Watch [Pytest in 90 Minutes](https://www.youtube.com/watch?v=hoWPZMJ03UA) **(Part 1: ~0:00–0:45 — fixtures, API client, assertions; save Part 2 for Day 4)**.
- [ ] Turn your top 5 friction points from the phone test into crisp GitHub Issues.

> **Why it matters:** Capturing UX friction as scoped issues keeps your polish sprint focused instead of spiraling into random CSS tweaks.

**Try it:**

- [ ] Write down the top 5 UX annoyances you hit while logging sets/reps one-handed and turn them into GitHub Issues on `scarf-platform`.

*Fire off all 5 gym UX issues in one terminal sweep:*

> **Solution (Ex 2 (5 Gym UX Issues via `gh issue create`)):** [[SCARF Codebase Walkthrough & Polish — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~45 min) — Snapshot Immutability Smoke Test

- [ ] Watch [Pytest in 90 Minutes](https://www.youtube.com/watch?v=hoWPZMJ03UA) **(Part 2: ~0:45–1:30 — assertions & test isolation)**.
- [ ] Guard `delete card != delete past workout log` with an automated test.

> **Why it matters:** Clients lose trust instantly if rearranging next week's plan erases last week's personal records.

**Try it:**

- [ ] Verify that deleting or editing a canvas workout card leaves past completed logs (`snapshot_json`) in `ProgramProgress.tsx` completely intact.

*Prove with one test that past PRs survive canvas edits untouched:*

> **Solution (Ex 3 (Snapshot Immutability Pytest)):** [[SCARF Codebase Walkthrough & Polish — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~15 min) — Quick Wrap & 15s Phone Clip

- [ ] Record a 15-second screen capture of logging Lower A on your phone for your weekly check-in.

> **Why it matters:** Seeing a smooth one-handed workout log in motion builds real confidence before layering trainer-client messaging next week.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `@xyflow/react` | React Flow library powering SCARF's visual workout block canvas |
| `snapshot_json` | Frozen copy of sets/reps/load saved at completion so card edits don't alter history |
| `409` (`optimistic locking`) | HTTP Conflict preventing two open tabs from overwriting each other |
| `Argon2` | Secure slow password-hashing algorithm |
| `RPE` | Rate of Perceived Exertion — 1–10 effort rating after a set |
| `UX` | User Experience — how effortless the app feels one-handed in a gym |
| `inputMode="decimal"` | HTML attribute opening the phone numeric keypad instead of full QWERTY |
| `tabular-nums` | CSS rule giving all digits equal width for clean alignment |
| `sessionStorage` | Temporary browser-tab storage for queuing failed offline taps |
| `LAN IP` (`192.168.x.x`) | Your laptop's local Wi-Fi address for testing on your phone |
| `Pytest` | Python automated test runner |
| `smoke test` | Quick core test proving critical paths don't break |
| `gh issue create` | GitHub CLI command filing an issue directly from the terminal |
| `200` / `201` / `204` | HTTP OK / Created / No Content (deleted cleanly) |
| `Alembic` / `SQLAlchemy` | Database migration tool / Python ORM |

## 5. Next Module

← [[Docker Compose, Nginx & Testing (Pytest)]]  |  **Next:** [[Trainer-Client Comms & Notifications]] — Close the communication loop between trainers and clients right inside the workout flow.


---

<!-- [7/32] Full Stack Developer Roadmap/Track B - SCARF Platform/Trainer-Client Comms & Notifications.md -->

# Trainer-Client Comms & Notifications

*1-Week Module · Track B · Goal: Add session-threaded comments, unread notification badges, and cross-client isolation tests to SCARF.*

## 1. Introduction

Keep coaching feedback anchored directly to **program cards, sessions, and check-ins** instead of getting buried in external chat apps. This module gives **SCARF** a durable, privacy-safe communication loop:

- **Session-threaded comments** saved durably in Postgres (`session_id`, `author_id`, `body`, `created_at`)
- **Polling or SSE** for v1 unread badges before reaching for WebSockets
- **Form-check video links/uploads** protected with Nginx size caps

**Read / clone:** [SCARF `routers/coaching.py` & `routers/client.py`](https://github.com/Pranav-cmyk/scarf-platform)

## 2. Quickstart — Jump Straight to What We're Building

One tiny partial index keeps unread notification badge queries instant forever:

```python
Index("ix_notifications_recipient_unread", "recipient_id", "created_at", postgresql_where=(read_at.is_(None)))
```

Expected outcome: polling `/api/notifications/unread-count` scans only unread rows — staying sub-millisecond even after thousands of read messages.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~35 min) — Notifications & WebSockets Intro

- [ ] Watch [The BEST Way to Build Real-Time Notifications (FastAPI)](https://www.youtube.com/watch?v=MFg6Oi805wA) (~0:00–0:20).
- [ ] Watch [How WebSockets Work — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8) (`accept`, `receive_json`, `WebSocketDisconnect` — ~0:00–0:15).
- [ ] Compare polling/SSE (simpler one-way alerts) vs WebSockets (two-way chat), keeping durable Postgres rows as truth.

> **Why it matters:** Storing notifications in Postgres first ensures a dropped Wi-Fi connection never permanently loses a client's soreness warning or exercise swap request.

#### Day 2 (~35 min) — Migrate `session_comments` & `notifications`

- [ ] Add `CheckConstraint` guards (`readiness_score BETWEEN 1 AND 5`) and a partial unread index, then run Alembic.

> **Why it matters:** Database-level checks keep empty notes and bogus readiness scores out of your trainer dashboard forever.

**Try it:**

- [ ] Design a minimal `session_comments` + `notifications` schema (with `CheckConstraint` and a partial unread index) and run the Alembic migration.

*Copy these two lean SQLAlchemy 2.0 tables and migrate them cleanly:*

> **Solution (Ex 1 (Schema + Alembic Migration)):** [[Trainer-Client Comms & Notifications — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~35 min) — Readiness Card & Unread Badge

- [ ] Watch [Build a Secure WebSocket System in Python (JWT Auth)](https://www.youtube.com/watch?v=wIbybhfvkVE) (verify JWT (login token) before `accept()`, scope by `(trainer_id, client_id)` — ~0:00–0:35).
- [ ] Assert `user.id IN (session.client_id, session.trainer_id)` on every comment/notification route.

> **Why it matters:** Low-readiness alerts (`1–2 / 5`) surface soreness early so coaches adjust today's session before an injury happens.

**Try it:**

- [ ] Add a **Readiness / Quick Note** prompt at the end of `ClientToday.tsx` that surfaces straight on `TrainerDashboard.tsx` as an unread badge (polling or SSE).

*Wire both the FastAPI router and the phone-ready React readiness prompt:*

> **Solution (Ex 2 (`routers/comms.py` + `ReadinessNoteCard`)):** [[Trainer-Client Comms & Notifications — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~25 min) — Cross-Client Thread Isolation Test

- [ ] Run a Pytest test proving Client B cannot read or post on Client A's workout thread.

> **Why it matters:** Checking participation on both reads and writes prevents a third client from peeking at or spoofing someone else's injury or readiness notes.

**Try it:**

- [ ] Add one Pytest test proving a third unrelated client **cannot** read or post comments on another client's workout session (`403`/`404`).

*Prove thread privacy automatically before shipping:*

> **Solution (Ex 3 (Cross-Client Thread Isolation Pytest)):** [[Trainer-Client Comms & Notifications — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~15 min) — Quick Wrap & Badge Demo

- [ ] Post a readiness-2 test note from a client tab and watch the red unread badge pop up on `TrainerDashboard.tsx`.

> **Why it matters:** Closing the coach-client feedback loop inside the app turns SCARF from a static tracker into a daily coaching habit.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Polling` | Browser asking `/api/notifications/unread-count` every 30s for new alerts |
| `SSE` | Server-Sent Events — one-way live stream from server to browser over HTTP |
| `WebSocket` (`WS`) | Two-way persistent live connection between browser and server |
| `accept()` / `receive_json` / `WebSocketDisconnect` | FastAPI WebSocket handshake, message reader, and disconnect exception |
| `JWT` | JSON Web Token — signed login token verified *before* accepting a socket |
| `FK` (`ForeignKey`) | Database link enforcing valid parent session/user/comment IDs |
| `ON DELETE CASCADE` | Removing a session automatically cleans up its comments/notifications |
| `ON DELETE RESTRICT` | Blocks deleting a user who authored comments in the history |
| `ON DELETE SET NULL` | Keeps a notification intact even if its linked comment is removed |
| `CheckConstraint` | DB rule enforcing non-empty text and `readiness_score` between `1` and `5` |
| `partial index` (`postgresql_where`) | Small fast index containing only *unread* notifications (`read_at IS NULL`) |
| `db.flush()` | Sends SQL to get `comment.id` immediately without ending the transaction yet |
| `scoping` | Checking `user.id IN (client_id, trainer_id)` so outsiders see `404` |
| `201` / `403` / `404` | HTTP Created / Forbidden / Not Found (hides private session existence) |
| `Alembic` / `Pytest` | DB migration tool / Python test runner |

## 5. Next Module

← [[SCARF Codebase Walkthrough & Polish]]  |  **Next:** [[Coaching Analytics & Roadmap Templates]] — Turn logged sets, RPE, and check-ins into actionable trainer analytics and reusable templates.


---

<!-- [8/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C1 - MVP Pipeline (Build First)/C1.1 Real-Name Check-In & Man-Day Engine.md -->

# C1.1 Real-Name Check-In & Man-Day Engine

*1-Week Module · Track C (C1 MVP) · Goal: Build a multi-tenant worker identity & idempotent gate-scan engine that turns raw entry/exit scans into verified daily man-days.*

## 1. Introduction

This module builds the **Real-Name System** — one verified digital profile per construction worker so every gate scan automatically turns into accurate daily attendance and blocks ghost workers or fake overtime before billing.

In Gaurav's Glodon benchmark, everything starts with the **Real-Name System**: one digital profile per worker (**KYC** identity check, trade, safety induction expiry, subcontractor, **QR/RFID** badge) rolling entry/exit scans into **automated man-days** (total verified worker-days) to stop ghost workers and bogus overtime before billing.

**How this builds Con-Fin-Ops:** Verified man-days from this module are the single source of truth that **C1.4** later reconciles against contractor paper claims (JMS) to compute the `₹` **Leakage Shield** and certify daily RA bills for same-day NBFC financing.

**Read / clone:** [FastAPI SQL Guide](https://fastapi.tiangolo.com/tutorial/sql-databases/) · [Glodon Benchmark Spec](../../00%20-%20Start%20Here/02.%20Glodon%20Benchmark%20&%20Con-Fin-Ops%20Spec.md)

---

## 2. Quickstart — Jump Straight to What We're Building

For the **MVP** (zero site hardware), expose a hardware-agnostic **API** endpoint matching real **Matrix / eSSL / ZKTeco** gate machines and rugged Android **PDAs** (handheld scanners). PostgreSQL `UNIQUE(event_id)` makes offline retries **idempotent** (safe to resend without creating duplicates).

```bash
curl -X POST http://localhost:8000/api/v1/gate/events \
  -H "Content-Type: application/json" -H "X-Tenant-ID: builder_apex" \
  -d '{
    "event_id": "evt_00194",
    "site_id": "site_mumbai_01",
    "worker_id": "wrk_1042",
    "direction": "IN",
    "method": "FACE_TERM",
    "spoof_score": 0.02,
    "timestamp": "2026-12-23T08:02:14+05:30"
  }'
```

**Expected output:** `{"status": "ACCEPTED", "event_id": "evt_00194", "reason": null}` (re-sending returns `"DUPLICATE_IGNORED"`).

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~45 min) — Multi-Tenant Schema & RLS

- [ ] Watch [Designing Scalable Multi-Tenant Architectures with PostgreSQL](https://www.youtube.com/watch?v=A8_FLPHc4KU) (first 25 min: isolation models, composite indexes).
- [ ] Watch [PostgreSQL Row-Level Security (RLS) Deep Dive](https://www.youtube.com/watch?v=PdEutzhsrws) (~20 min: policies, `current_setting`).
- [ ] Focus on `tenant_id`+`site_id` scoping, **RLS** (row-level tenant isolation) vs schema-per-tenant, and `UNIQUE(event_id)` idempotency.
- [ ] Draft the 4 tables for **Ex 1** on paper.

> **Why it matters:** A single bug leaking Builder A's worker roster to Builder B is a deal-breaker — Postgres RLS blocks cross-tenant reads inside the database itself.

**Try it:**

- [ ] Create SQLAlchemy models + Alembic migration (versioned DB schema script) for `workers`, `subcontractors`, `gate_events`, and `daily_man_days`.

> **Solution (Ex 1 (SQLAlchemy 2.0 Models, RLS & Alembic Migration)):** [[C1.1 Real-Name Check-In & Man-Day Engine — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — FastAPI + SQLAlchemy 2 + Alembic

- [ ] Watch [FastAPI with SQLAlchemy 2, Alembic & Postgres](https://www.youtube.com/watch?v=gg7AX1iRnmg) (<= 45 min: models, Alembic init/autogenerate, `Session` DI).
- [ ] Focus on `Mapped[]`/`mapped_column()`, `TIMESTAMPTZ` (IST `+05:30` vs UTC), and `alembic upgrade head`.
- [ ] Complete **Ex 1** and migrate cleanly on Postgres.

> **Why it matters:** Proper time-zone-aware timestamps stop overnight or early-morning shifts from splitting across the wrong billing date.

#### Day 3 (~40 min) — Gate Simulator & Anomalies

- [ ] Run synthetic gate events against FastAPI (your Python backend).
- [ ] Focus on `ON CONFLICT DO NOTHING` (safe duplicate ignores), blocking expired safety inductions, and flagging `>14h` shifts.
- [ ] Finish **Ex 2** and **Ex 3**, catching 100% of anomalies with exact `GREEN / RED / ABSENT` JSON.

> **Why it matters:** Proving automatic anomaly detection with realistic synthetic traffic lets you demo the full attendance loop before any gate hardware exists.

**Try it:**

- [ ] Write a Python **gate simulator script** firing 100 realistic check-ins across trades (masons, carpenters, MEP — Mechanical, Electrical & Plumbing) — intentionally inject **3 expired safety inductions**, **2 unknown IDs**, **2 duplicate `event_id`s**, and **1 impossible 19-hour shift**!

> **Solution (Ex 2 (Gate Simulator Script — 100 Events + Injected Anomalies)):** [[C1.1 Real-Name Check-In & Man-Day Engine — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] Verify your API blocks/flags every single anomaly automatically and produces an accurate `GREEN / RED / ABSENT` headcount summary (verified / flagged / missing workers).

> **Solution (Ex 3 (Idempotent FastAPI Endpoint + Headcount Rollup)):** [[C1.1 Real-Name Check-In & Man-Day Engine — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~20 min) — Light Review & Ship Check

- [ ] Re-run `python scripts/simulate_gate.py` twice in a row and confirm the headcount summary stays identical (`GREEN: 92, RED: 4, ABSENT: 4`).
- [ ] Query `GET /api/v1/sites/site_mumbai_01/headcount` with a *different* `X-Tenant-ID` header and verify RLS returns zero rows.

> **Why it matters:** A 20-minute idempotency & tenant-isolation check guarantees your foundation won't double-count shifts or leak data before wiring the CV pipeline.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Real-Name System` | One verified digital profile per worker instead of anonymous paper headcounts |
| `KYC` | Know Your Customer — identity verification done during worker onboarding |
| `Trade` / `MEP` | Worker skill category (`MASON`, `CARPENTER`, `MEP` = Mechanical, Electrical & Plumbing) |
| `Induction expiry` | Date when a worker's mandatory site safety training expires |
| `Subcontractor` | External vendor supplying a crew of workers to the builder |
| `QR / RFID` | Quick Response barcode / Radio-Frequency Identification tag used for fast gate scans |
| `Man-day` | One verified worker completing a shift on one day (used to calculate pay) |
| `Ghost worker` | A fake or absent worker falsely claimed on paper attendance sheets to inflate bills |
| `MVP` | Minimum Viable Product — smallest working version built with zero site hardware first |
| `Matrix / eSSL / ZKTeco` | Common biometric/card gate machine brands already used on Indian construction sites |
| `PDA` | Personal Digital Assistant — rugged handheld Android scanner for open sites |
| `FACE_TERM` / `spoof_score` | Face-recognition terminal scan / anti-fake score (`0.0` = real face, high = photo/screen spoofing) |
| `Idempotent` (`UNIQUE(event_id)`) | Safe to retry — sending the same scan twice stores it only once (`ON CONFLICT DO NOTHING`) |
| `Multi-tenant` | One shared app/database serving multiple builders (`tenant_id`) and projects (`site_id`) safely |
| `RLS` | PostgreSQL Row-Level Security — database rule enforcing that each tenant only sees its own rows |
| `current_setting` | Postgres function reading the active tenant ID (`app.tenant_id`) set for the current request |
| `SQLAlchemy 2` / `Mapped[]` | Python database library (ORM) mapping typed Python classes to SQL tables |
| `Alembic` | Database migration tool that versions and applies schema changes (`alembic upgrade head`) |
| `DI` | Dependency Injection — FastAPI passing a DB `Session` automatically into route functions |
| `TIMESTAMPTZ` | Timestamp with time zone — avoids mixing up Indian Standard Time (`IST +05:30`) and `UTC` |
| `GREEN / RED / ABSENT` | Daily worker attendance status: valid shift / blocked or anomaly / did not check in |
| `API` / `POST` / `JSON` | Application Programming Interface / HTTP method to send data / structured text payload |

---

## 5. Next Module

← [[AI Copilot & Production Launch]]  |  **Next:** [[C1.2 PPE & Zone Intrusion Vision Pipeline]] — Now connect the live computer-vision pipeline detecting PPE violations and restricted-zone intrusions.


---

<!-- [9/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C1 - MVP Pipeline (Build First)/C1.2 PPE & Zone Intrusion Vision Pipeline.md -->

# C1.2 PPE & Zone Intrusion Vision Pipeline

*1-Week Module · Track C (C1 MVP) · Goal: Build a real-time YOLO + ByteTrack vision loop that detects missing PPE and restricted-zone intrusions and logs ~300 ms latency benchmarks.*

## 1. Introduction

This module builds the live computer-vision demo that detects missing safety gear and restricted-zone intrusions in real time from a webcam, video clip, or site camera.

This is the investor demo centerpiece — overlapping directly with Robotics `B3 Perception`. Wrap your **webcam (`/dev/video0`) or MP4 clip** in an **RTSP**-ready (network camera stream) **OpenCV** loop so switching to real **PoE** (Power over Ethernet) cameras is a single env-var change (`VIDEO_SOURCE=rtsp://...`).

Three lightweight pieces:

1. **Detection (`ultralytics` YOLO):** find `person`, `hard_hat`, and `safety_vest` on your **RTX 4060** GPU.
2. **Tracking + Polygon Zones (`roboflow/supervision`):** `ByteTrack` persistent IDs prevent duplicate alert spam; trigger restricted-zone alerts only when a person's foot anchor (`bottom_center`) enters the drawn polygon.
3. **Dispatch + Audio:** save annotated **JPEG** snapshots, log latency toward **~300 ms**, play a local warning, and `POST` the alert to FastAPI.

**How this builds Con-Fin-Ops:** Live safety violations feed directly into **C1.3** closed-loop tickets and subcontractor **MTTR** scorecards, proving site compliance alongside attendance before any daily billing is certified.

**Read / clone:** [Ultralytics YOLO (`ultralytics/ultralytics`)](https://github.com/ultralytics/ultralytics) · [Ultralytics Quickstart](https://docs.ultralytics.com/quickstart) · [Roboflow Supervision (`roboflow/supervision`)](https://github.com/roboflow/supervision) · [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv)

---

## 2. Quickstart — Jump Straight to What We're Building

Test the full loop on your webcam (`0`) or any sample MP4 clip in 3 lines before wiring FastAPI:

```bash
VIDEO_SOURCE=sample_1080p.mp4 python vision/ppe_zone_pipeline.py
# After running, summarize your CSV latency benchmark toward C2.1:
python -c "import csv,statistics; t=sorted(float(r['total_ms']) for r in csv.DictReader(open('benchmarks/c1_2_latency.csv'))); print(f'p50={statistics.median(t):.1f}ms p95={t[int(.95*len(t))]:.1f}ms')"
```

**Expected output:** Live window showing persistent `#ID` boxes + red polygon zone, and `p50=38.4ms p95=62.1ms` (well under the `300 ms` target).

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~45 min) — OpenCV Capture & RTSP Loop

- [ ] Watch **Part 1 (0:00–0:45 — capture, resize, draw)** of [OpenCV Python Course — Theory + Code (3h 26m)](https://www.youtube.com/watch?v=TMqH2fYhxh0) (skip Parts 2–4 or split into separate ≤55 min sittings; alt short start: first 45 min of [freeCodeCamp OpenCV Course](https://www.youtube.com/watch?v=oXlwWbU8l2o) or [Murtaza's 3-Hour OpenCV Course](https://www.youtube.com/watch?v=WQeoO7MI0Bs) Ch. 1–3, ≤50 min).
- [ ] Focus on `VIDEO_SOURCE` env var (`0`/`.mp4`/`rtsp://`), **BGR** resizing, and `cv2.fillPoly`.
- [ ] Confirm 60 s steady **FPS** (frames per second) + red zone overlay.

> **Why it matters:** Abstracting the video source behind one env var means your laptop demo code deploys unchanged onto real site IP cameras.

#### Day 2 (~45 min) — PPE Detection & Custom YOLO

- [ ] Watch [PPE Detection using YOLOv9](https://www.youtube.com/watch?v=p6I-0EXU0ec) (~20 min).
- [ ] Watch [Train YOLOv10 on Custom Dataset](https://www.youtube.com/watch?v=PD3r4EyE8Pk) & [YOLOv9 Custom Dataset in Colab w/ Roboflow](https://www.youtube.com/watch?v=dccf_sJF0Gg) (~25 min combined: export/training).
- [ ] Focus on positive vs `NO-*` classes and confidence thresholds.
- [ ] Print boxes, class IDs, and scores on your **RTX 4060**.

> **Why it matters:** Detecting explicit `NO-Hardhat` classes reduces false alarms compared to just guessing whether a hat box overlaps a person box.

#### Day 3 (~40 min) — ByteTrack & Geofencing

- [ ] Watch [Real-Time Object Counting with YOLO & Supervision](https://www.youtube.com/watch?v=-K_e8XtZ3GU) (tracking + `PolygonZone`).
- [ ] Focus on `BOTTOM_CENTER` foot anchor and persistent `tracker_id`.
- [ ] Complete **Ex 1** keeping a stable `tracker_id` on a stationary worker.

> **Why it matters:** Using a person's feet (`BOTTOM_CENTER`) stops tall bounding boxes from falsely triggering a hazard zone just because their head passes over it from perspective.

**Try it:**

- [ ] Run **YOLO** (object detector) + `sv.ByteTrack` (ID tracker) on a 60-second construction clip (or webcam with/without a cap & bright vest) and render bounding boxes + a red restricted-zone polygon.

> **Solution (Ex 1 (YOLO + ByteTrack + Red Restricted Polygon)):** [[C1.2 PPE & Zone Intrusion Vision Pipeline — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~35 min) — Dedup, Snapshots & Latency

- [ ] Wire **TTL** (cooldown) deduplication, JPEG snapshots, and non-blocking FastAPI dispatch.
- [ ] Focus on per-`(track_id, violation_type)` cooldown and `time.perf_counter()` **p50/p95/max** vs **300 ms**.
- [ ] Complete **Ex 2** & **Ex 3** with a **CSV** latency log ready for **C2.1**.

> **Why it matters:** Without cooldown dedup, a single worker without a helmet floods safety officers with hundreds of identical alerts in seconds.

**Try it:**

- [ ] Add **cooldown deduplication** (emit at most 1 violation event per `(track_id, violation_type)` every 30 seconds) and save the annotated **JPEG** snapshot.

> **Solution (Ex 2 (Cooldown Deduplicator + Snapshot Saver)):** [[C1.2 PPE & Zone Intrusion Vision Pipeline — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] Wire the script to `POST` violations into your FastAPI `/api/v1/safety/events` endpoint and record actual end-to-end latency in `ms` (save this exact benchmark for your Robotics B6 & C2.1 hardware notes!).

> **Solution (Ex 3 (Non-Blocking FastAPI Dispatcher + Latency Benchmark)):** [[C1.2 PPE & Zone Intrusion Vision Pipeline — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~20 min) — Light Review & Ship Check

- [ ] Confirm `benchmarks/c1_2_latency.csv` exists with `p95 <= 300 ms` saved for **C2.1** hardware sizing.
- [ ] Verify a 10 s clip produces exactly 1 snapshot per `(track_id, violation_type)` (zero alert spam).

> **Why it matters:** Saving verified latency numbers now replaces guesswork when you size Jetson/RPi 5 hardware later in Track C2.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `PPE` | Personal Protective Equipment — safety gear like hard hats and high-visibility vests |
| `RTSP` | Real-Time Streaming Protocol — standard live video stream format used by security cameras |
| `PoE` | Power over Ethernet — one network cable carrying both power and video data to a camera |
| `OpenCV` (`cv2`) | Open-source library for reading, resizing, drawing on, and saving video frames |
| `BGR` | Blue-Green-Red color order used by OpenCV (instead of standard RGB) |
| `env var` | Environment variable — config setting like `VIDEO_SOURCE` passed outside your code |
| `YOLO` | You Only Look Once — fast object-detection AI model finding people and gear per frame |
| `NO-*` classes | Model labels specifically trained for missing gear (e.g., `NO-Hardhat`, `NO-Safety Vest`) |
| `Confidence threshold` | Minimum certainty score (e.g., `0.35` = 35%) required to accept a detection box |
| `RTX 4060` | Your laptop GPU used to run AI detection fast locally |
| `ByteTrack` / `tracker_id` | Multi-object tracker assigning one persistent ID number to the same person across frames |
| `PolygonZone` / `Geofencing` | Virtual drawn boundary on the video frame that triggers an alert when entered |
| `BOTTOM_CENTER` | Foot anchor point at the bottom-center of a person's box (more accurate than box center) |
| `FPS` | Frames Per Second — how many video images are processed each second |
| `TTL` / Cooldown dedup | Time-To-Live suppression rule so one violation fires 1 alert instead of 30 per second |
| `JPEG` | Compressed image format used for saving annotated violation snapshots |
| `p50 / p95 / max` | Latency percentiles: typical (50%), worst-case normal (95%), and slowest single frame |
| `CSV` | Comma-Separated Values — simple spreadsheet-friendly log file for latency benchmarks |
| `FastAPI` / `POST` | Python web backend framework / HTTP request sending violation JSON to the server |

---

## 5. Next Module

← [[C1.1 Real-Name Check-In & Man-Day Engine]]  |  **Next:** [[C1.3 Closed-Loop Safety Tickets]] — Route every violation snapshot into a closed-loop safety ticket lifecycle.


---

<!-- [10/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C1 - MVP Pipeline (Build First)/C1.3 Closed-Loop Safety Tickets.md -->

# C1.3 Closed-Loop Safety Tickets

*1-Week Module · Track C (C1 MVP) · Goal: Turn every AI violation snapshot into an auditable, SLA-tracked safety ticket with strict state-machine guards and MTTR metrics.*

## 1. Introduction

This module turns every AI violation snapshot into a tracked safety ticket with an assigned officer, deadline timer, proof-of-fix photo, and permanent audit history.

Closed-loop accountability sells builders: every violation snapshot opens a ticket, assigns the zone's **safety officer**, and tracks **time-to-resolve**.

```
OPEN  ──(auto-assign by site/zone)──►  ASSIGNED  ──(officer photo + note)──►  RESOLVED
                                           │
                                           └──(SLA breach, e.g. >15 min)──►  ESCALATED
```

Log every transition in **append-only** `ticket_events` (`actor_id`, `from_state`, `to_state`, `timestamp`, `note`, `proof_image_url`) — never overwrite `status` without an immutable (permanent, uneditable) trail.

**How this builds Con-Fin-Ops:** Subcontractor safety compliance and **MTTR** SLA scores sit right beside attendance in the **DACS** sheet (**C1.5**), giving builders and NBFC lenders objective risk signals before approving payouts.

**Read / clone:** [Glodon Benchmark Spec](../../00%20-%20Start%20Here/02.%20Glodon%20Benchmark%20&%20Con-Fin-Ops%20Spec.md) · [SCARF Backend Pattern](https://github.com/Pranav-cmyk/scarf-platform)

---

## 2. Quickstart — Jump Straight to What We're Building

Fire a test violation event and watch the state machine open + auto-assign a ticket atomically, then reject an illegal reopen:

```bash
curl -X POST http://localhost:8000/api/v1/safety/events \
  -H "Content-Type: application/json" \
  -d '{"event_id":"saf_001","site_id":"site_mumbai_01","zone_id":"crane_drop_01","track_id":7,"violation_type":"NO_HELMET","confidence":0.87,"snapshot_path":"snapshots/t7.jpg","inference_ms":28.4,"timestamp":"2026-12-23T09:15:00Z"}'
```

**Expected output:** `{"event_id": "saf_001", "ticket_id": 1, "status": "ASSIGNED", "assigned_to": "officer_ravi"}` (trying `RESOLVED -> OPEN` later returns `409 Conflict`).

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — WebSocket Alert Push

- [ ] Watch [The BEST Way to Build Real-Time Notifications (FastAPI)](https://www.youtube.com/watch?v=MFg6Oi805wA) (~20 min).
- [ ] Watch [Build a Secure WebSocket System in Python](https://www.youtube.com/watch?v=wIbybhfvkVE) (~20 min: connection manager, auth).
- [ ] Focus on `site_id` rooms, **JWT** (login token) handshake auth, and disconnect cleanup.
- [ ] Push a JSON alert instantly after a Postgres commit.

> **Why it matters:** Room-scoped WebSockets let Site A's dashboard pop instantly in real time without leaking Site B's alerts.

#### Day 2 (~35 min) — Role Guards & State Machine

- [ ] Watch [FastAPI Part 10: Auth & Permissions (Corey Schafer)](https://www.youtube.com/watch?v=Go4wYJJhR3k) (<= 35 min: **RBAC** / **DI**).
- [ ] Focus on `safety_officer`/`builder_admin` guards and `SELECT ... FOR UPDATE` row locking.
- [ ] Complete **Ex 1** & **Ex 2**, rejecting `RESOLVED → OPEN` with `409 Conflict`.

> **Why it matters:** Strict state-machine rules stop anyone from accidentally erasing a closed safety record or double-closing the same ticket.

**Try it:**

- [ ] Implement `POST /api/v1/safety/events` so receiving a **PPE**/zone violation creates both the event row and an `OPEN → ASSIGNED` ticket in a single **atomic DB transaction** (all-or-nothing save).

> **Solution (Ex 1 (Atomic Safety Event + Ticket Creation)):** [[C1.3 Closed-Loop Safety Tickets — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] Add `POST /api/v1/tickets/{id}/resolve` validating legal state transitions (reject jumping straight from `RESOLVED` back to `OPEN` with `409 Conflict`!).

> **Solution (Ex 2 (Strict State Machine + `409 Conflict` Guard)):** [[C1.3 Closed-Loop Safety Tickets — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~25 min) — MTTR & SLA Escalation

- [ ] Write SQL aggregation for **MTTR** (average fix time) + **p95** per site/subcontractor.
- [ ] Focus on `EXTRACT(EPOCH FROM ...)/60.0` and the `>15 min` `ESCALATED` flag.
- [ ] Complete **Ex 3** ranking subcontractors by resolution speed.

> **Why it matters:** Pairing average MTTR with p95 gives builders hard numbers on which subcontractors actually fix safety hazards fast.

**Try it:**

- [ ] Compute **Mean Time To Resolve (MTTR)** per site and per subcontractor so safety scores come straight from real numbers (pair with `p95_min` so outliers can't hide).

> **Solution (Ex 3 (MTTR SQL Query & FastAPI Endpoint)):** [[C1.3 Closed-Loop Safety Tickets — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~15 min) — Light Review & Ship Check

- [ ] Confirm one full violation flows end-to-end: `C1.2` snapshot → `ASSIGNED` ticket → `RESOLVED` with proof note → updated `/metrics/mttr` row.
- [ ] Double-check `ticket_events` shows an unbroken append-only trail (`NEW → OPEN → ASSIGNED → RESOLVED`).

> **Why it matters:** Demonstrating an immutable audit trail on every closed ticket is what separates an enterprise safety platform from a toy camera alert app.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Closed-loop ticket` | Alert that stays open until a human fixes it and attaches proof — not just a passive ping |
| `PPE` | Personal Protective Equipment — safety gear like hard hats and reflective vests |
| `SLA` | Service Level Agreement — promised max response time (e.g., fix within 15 min or escalate) |
| `ESCALATED` | Ticket status triggered automatically when an officer misses the SLA deadline |
| `Append-only` / immutable | Records that can only be added, never edited or deleted (tamper-proof history) |
| `WebSocket` | Two-way live network connection pushing alerts to the dashboard instantly without refreshing |
| `JWT` | JSON Web Token — signed digital pass proving who a logged-in user is |
| `RBAC` | Role-Based Access Control — restricting actions by job role (e.g., `safety_officer` vs `builder_admin`) |
| `DI` | Dependency Injection — FastAPI automatically providing DB sessions or current-user checks |
| `SELECT ... FOR UPDATE` | Database row lock stopping two users from modifying the same ticket at the exact same instant |
| `409 Conflict` | HTTP error meaning the requested change breaks the rules (e.g., reopening a `RESOLVED` ticket) |
| `Atomic DB transaction` | All-or-nothing database save — either every insert succeeds together, or none do |
| `db.flush()` | Sends SQL to the DB early to get generated IDs while keeping the transaction open |
| `MTTR` | Mean Time To Resolve — average minutes taken from opening a ticket to closing it |
| `p95` (`p95_min`) | 95th-percentile resolution time — exposes slow outlier tickets hidden by a good average |
| `EXTRACT(EPOCH FROM ...)` | Postgres SQL converting a time difference into exact seconds (divide by `60.0` for minutes) |

---

## 5. Next Module

← [[C1.2 PPE & Zone Intrusion Vision Pipeline]]  |  **Next:** [[C1.4 Certified Daily RA Billing & Leakage Shield]] — Turn verified attendance and compliance logs into certified daily RA billing.


---

<!-- [11/32] Full Stack Developer Roadmap/Track A - Core Full Stack/Auth, RBAC, Security & Firewalls.md -->

# Auth, RBAC, Security & Firewalls

*1-Week Module · Track A · Goal: Enforce Argon2id + HttpOnly JWT cookies, cross-site RBAC isolation tests, HMAC gate webhooks, and Postgres RLS.*

## 1. Introduction

**SCARF** uses **Argon2id** password hashing, a short-lived JWT access cookie, and a rotated DB-backed refresh cookie (`HttpOnly`, `SameSite=Lax`). Both startups rely on the exact same three defense layers so stolen passwords, spoofed gate calls, or cross-site snooping get blocked immediately:

1. **AuthN (Authentication — who are you?):** Argon2id passwords (never SHA-256 or plaintext), `HttpOnly; Secure; SameSite` cookies (never `localStorage`), and HMAC signatures for gates/cameras.
2. **AuthZ (Authorization — what can you touch?):** Role + ownership checked on **every** query (`trainer_id == user.id`; `site_id IN user.allowed_sites`).
3. **Network:** PostgreSQL internal-only (no public port `5432`), expose `80/443` via Nginx/TLS, rate-limit login/webhooks, and isolate camera VLANs.

**Read / clone:** [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

## 2. Quickstart — Jump Straight to What We're Building

One tiny guard blocks Site A from ever touching Site B's tickets or billing logs:

```python
def assert_site_access(user, site_id) -> None:
    if user.role != "SUPER_ADMIN" and site_id not in user.allowed_site_ids:
        raise HTTPException(status_code=404, detail="Resource not found")
```

Expected outcome: requesting another site's ID returns `404 Not Found` (doesn't even leak whether the record exists).

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Argon2id Hashing & JWT Cookie Auth

- [ ] Watch [FastAPI Part 10: Registration & Login with JWT (Corey Schafer)](https://www.youtube.com/watch?v=Go4wYJJhR3k) (~0:00–0:20).
- [ ] Watch [JWT Auth for React & FastAPI](https://www.youtube.com/watch?v=YpvcqxYiyNE) (~0:00–0:15; refresher: [FastAPI JWT Authentication 2025](https://www.youtube.com/watch?v=I11jbMOCY0c)).
- [ ] Skim OWASP Argon2id (memory-hard hashing) params (~5 min), focusing on rotated DB-backed `HttpOnly; SameSite=Lax` refresh cookies vs `localStorage`.

> **Why it matters:** Storing tokens in `HttpOnly` cookies instead of `localStorage` keeps a single frontend bug from handing out account takeovers.

**Try it:**

- [ ] Review `backend/app/security.py` and `routers/auth.py` in `scarf-platform` and confirm where `JWT_SECRET`, Argon2 (password hash), and refresh token rotation are enforced.

*Run this 5-point audit across SCARF's own auth files:*

> **Solution (Ex 1 (Security Audit Checklist)):** [[Auth, RBAC, Security & Firewalls — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — OWASP API Security Top 10 & BOLA Test

- [ ] Watch [OWASP API Security Top 10 Course — freeCodeCamp](https://www.youtube.com/watch?v=YYe0FdfdgDU) **(Part 1: ~0:00–0:25 — BOLA/IDOR (reading another tenant's records), auth)**.
- [ ] Watch [Cybersecurity for Back End Developers — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=aFfeYlz90vw) **(Part 1: ~0:00–0:20 — secrets/input hardening)**.
- [ ] Focus on blocking cross-site BOLA/IDOR before writing any dashboard endpoints.

> **Why it matters:** BOLA is the #1 real-world API breach — one missing tenant check exposes every other customer's records.

**Try it:**

- [ ] Write a Pytest security test verifying **Site A's safety officer** receives `403` (Forbidden) / `404` (Not Found) when requesting **Site B's** violation snapshots or RA billing (Running Account) logs.

*Prove cross-site isolation automatically with this fast Pytest guard:*

> **Solution (Ex 2 (RBAC Guard + Pytest BOLA Test)):** [[Auth, RBAC, Security & Firewalls — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~35 min) — HMAC Gate Webhook Verification

- [ ] Watch [OWASP API Security Top 10 Course — freeCodeCamp](https://www.youtube.com/watch?v=YYe0FdfdgDU) **(Part 2: ~0:25–0:45 — signed webhooks & replay protection)**.
- [ ] Practice verifying webhook signatures with `hmac.compare_digest` (constant-time compare) and `X-Timestamp`.

> **Why it matters:** Unsigned gate webhooks let anyone on the network curl fake worker check-ins straight into payroll.

**Try it:**

- [ ] Add HMAC-SHA256 webhook signature verification (`X-Signature-256`) on your gate check-in endpoint so spoofed HTTP calls cannot inject fake attendance.

*Lock down `POST /api/gate/checkin` against spoofed payloads and replay attacks:*

> **Solution (Ex 3 (HMAC-SHA256 Gate Webhook Verifier)):** [[Auth, RBAC, Security & Firewalls — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~25 min) — Postgres RLS Defense-in-Depth

- [ ] Watch [PostgreSQL Row-Level Security (RLS) Deep Dive](https://www.youtube.com/watch?v=PdEutzhsrws) (`ENABLE ROW LEVEL SECURITY`, `CREATE POLICY` — ~0:00–0:25).
- [ ] Treat RLS (DB-enforced row filter) as a safety net in case a route forgets `.where(site_id == ...)`.
- [ ] Write a 4-line `current_setting('app.site_id')` RLS policy.

> **Why it matters:** Even a tired developer forgetting one `WHERE` clause cannot leak Site B's rows when PostgreSQL enforces isolation itself.

#### Day 5 (~20 min) — Security Sanity Check

- [ ] Confirm `pytest backend/tests/test_rbac_isolation.py -v` passes and `.env` is gitignored.
- [ ] Verify no `localStorage.setItem("token", ...)` exists anywhere in your frontend code.

> **Why it matters:** Catching auth and secret leaks now keeps both SCARF and Con-Fin-Ops safe when real beta users log in.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RBAC` | Role-Based Access Control — permissions based on user role + assigned site |
| `AuthN` / `AuthZ` | Authentication (verify identity) / Authorization (verify allowed actions) |
| `Argon2id` | Slow, memory-hard password hash safe against GPU brute-force cracking |
| `SHA-256` | Fast cryptographic hash — unsafe for passwords, safe inside HMAC signatures |
| `JWT` | JSON Web Token — signed compact token carrying user ID and expiry |
| `HS256` | Signing algorithm (HMAC + SHA-256) pinned so attackers cannot swap algorithms |
| `HttpOnly` | Cookie flag hiding the token from JavaScript (blocks XSS theft) |
| `Secure` | Cookie flag sending the cookie only over encrypted HTTPS |
| `SameSite=Lax` | Cookie flag blocking cross-site background POSTs (reduces CSRF risk) |
| `CSRF` | Cross-Site Request Forgery — tricking a logged-in browser into submitting requests |
| `localStorage` | Browser key-value store readable by any injected JS (unsafe for session tokens) |
| `refresh token rotation` | Replacing a refresh token every time it is used so stolen copies expire fast |
| `HMAC` / `X-Signature-256` | Keyed hash header proving a webhook genuinely came from your gate/camera |
| `hmac.compare_digest` | Constant-time equality check preventing timing-attack secret guessing |
| `replay attack` | Re-sending a captured valid webhook later (blocked by checking `X-Timestamp`) |
| `TLS` / `HTTPS` | Transport Layer Security — encryption protecting traffic in transit |
| `VLAN` | Virtual Local Area Network — separate isolated network segment for cameras |
| `OWASP` | Open Web Application Security Project — industry web/API security standards |
| `BOLA` / `IDOR` | Broken Object-Level AuthZ / Insecure Direct Object Reference (reading another user's ID) |
| `RLS` | Row-Level Security — PostgreSQL policy enforcing tenant filtering inside the DB |
| `200` / `201` | HTTP OK / Created |
| `401` / `403` / `404` | HTTP Unauthorized (not logged in) / Forbidden (denied) / Not Found (hides existence) |
| `RA billing` | Running Account billing — verified contractor payment logs |
| `Pytest` | Python automated test runner |
| `Nginx` | Reverse proxy handling HTTPS, headers, and rate limiting at the edge |

## 5. Next Module

← [[PostgreSQL, SQLAlchemy 2.0 & Alembic]]  |  **Next:** [[React 18, TypeScript & Tailwind CSS]] — Build clean, responsive React + TypeScript interfaces sitting safely on top of these APIs.


---

<!-- [12/32] Full Stack Developer Roadmap/Track A - Core Full Stack/React 18, TypeScript & Tailwind CSS.md -->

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

> **Solution (Ex 1 (`src/api.ts` Refresh-Aware Wrapper)):** [[React 18, TypeScript & Tailwind CSS — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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

> **Solution (Ex 2 (`StatusPill.tsx` + `WorkersPreview.tsx`)):** [[React 18, TypeScript & Tailwind CSS — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~25 min) — Strict `tsc -b` Build Gate

- [ ] Enable strict compiler flags (`noUncheckedIndexedAccess`) and fix every error cleanly.

> **Why it matters:** Turning on strict TS flags catches `undefined` array crashes (`rows[0]`) in your terminal instead of in front of a paying client.

**Try it:**

- [ ] Run `npm run build` (`tsc -b && vite build`) and fix every strict TypeScript (`TSC`) error before adding the next feature.

*Flip on these five strict flags so TypeScript has your back on every build:*

> **Solution (Ex 3 (Strict `tsconfig.json` & Build Gate)):** [[React 18, TypeScript & Tailwind CSS — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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


---

<!-- [13/32] Full Stack Developer Roadmap/Track B - SCARF Platform/Coaching Analytics & Roadmap Templates.md -->

# Coaching Analytics & Roadmap Templates

*1-Week Module · Track B · Goal: Ship 1-click canvas template cloning, Epley e1RM + fatigue flags, and privacy-safe public progress share links.*

## 1. Introduction

Scale **SCARF** beyond 2 clients (Archana & Harshita) by pairing **reusable program templates** with **automated SQLAlchemy red flags** (`backend/app/analytics.py`) so coaching insights appear automatically instead of living in spreadsheets:

- **Adherence %:** completed ÷ scheduled over trailing 14/30 days
- **Epley e1RM:** `load * (1 + reps / 30)` across weeks
- **Deload Flag:** RPE up ≥1.5 across 2 consecutive sessions at flat load
- **Template Cloning:** deep-copy blueprint with fresh UUIDs, remapped edges, reset completion

**Read / clone:** [SCARF `backend/app/analytics.py` & `canvas_layout.py`](https://github.com/Pranav-cmyk/scarf-platform) · [App Features.md](../../App%20Features.md)

## 2. Quickstart — Jump Straight to What We're Building

One tiny function turns raw logged sets into an estimated 1-rep max trendline:

```python
def epley_e1rm(load_kg: float, reps: int) -> float:
    return round(load_kg, 1) if reps <= 1 else round(load_kg * (1.0 + reps / 30.0), 1)
```

Expected output: `epley_e1rm(60, 8)` returns `76.0` kg so you can compare progress even when rep ranges change week to week.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Deep-Copy Template Cloning

- [ ] Watch [Master React Flow in 1 Video — Advanced Course](https://www.youtube.com/watch?v=rk_WSjrmHp8) **(Part 1: ~0:00–0:40 — custom nodes, edge remapping, JSON import/export)**.
- [ ] Regenerate node UUIDs (unique IDs) and remap edge `source`/`target` IDs so cloned graphs never collide.

> **Why it matters:** If you forget to remap edge IDs when cloning, new arrows silently point back to the template's old workout cards.

**Try it:**

- [ ] Add a **Clone Program Template** endpoint (deep-copying nodes/edges with fresh UUIDs) so duplicating an entire 6-week block for a new client takes 1 click.

*Duplicate any 6-week canvas cleanly with zero colliding IDs:*

> **Solution (Ex 1 (Deep-Copy Template Cloner)):** [[Coaching Analytics & Roadmap Templates — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — Analytics SQL (`GROUP BY`, `FILTER`, `LAG`)

- [ ] Watch [PostgreSQL 5h One-Shot](https://www.youtube.com/watch?v=yP1VT0qDLmI) **(Part 1: ~0:00–0:45 — `GROUP BY`, `FILTER (WHERE ...)`, `LAG`, rolling averages; skip rest for reference)**.
- [ ] Compute adherence %, Epley e1RM (estimated 1-rep max), and fatigue flags from `snapshot_json`.

> **Why it matters:** Spotting rising RPE at the same weight automatically tells the trainer to schedule a deload *before* a client burns out or stalls.

**Try it:**

- [ ] Plot adherence % and top-3 exercise progression curves (Epley e1RM) on `ProgramProgress.tsx` using real logged `snapshot_json` data.

*Turn frozen workout logs into instant adherence %, strength trends, and deload alerts:*

> **Solution (Ex 2 (Adherence %, Epley e1RM & Fatigue Flag)):** [[Coaching Analytics & Roadmap Templates — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~30 min) — Privacy-Safe Public Share Toggle

- [ ] Ship `/programs/{id}/share-toggle` + `/public/share/{token}` using a strict `PublicShareCard` allowlist.

> **Why it matters:** Returning a strict `PublicShareCard` allowlist guarantees private coaching notes or emails never leak even when new columns are added to `programs`.

**Try it:**

- [ ] Add an optional **public progress share card** toggle (from your `App Features.md` note!) exposing only chosen milestones via an allowlist — never private notes or body metrics.

*Let clients brag about their milestones without ever leaking private coaching notes:*

> **Solution (Ex 3 (Privacy-Safe Public Share Allowlist)):** [[Coaching Analytics & Roadmap Templates — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~20 min) — Quick Wrap & Share-Link Test

- [ ] Toggle sharing OFF and confirm `/public/share/{token}` immediately returns `404`.
- [ ] Clone one template onto a test client and verify zero old completions carried over.

> **Why it matters:** With templates, analytics, and privacy-safe sharing live, SCARF is ready for its final AI copilot & production hardening sprint.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Adherence %` | Share of scheduled workouts actually completed over 14/30 days |
| `Epley e1RM` | Estimated 1-Rep Max formula (`load * (1 + reps / 30)`) tracking strength gain |
| `RPE` | Rate of Perceived Exertion — 1–10 subjective effort score per set |
| `Deload Flag` | Early warning that fatigue is rising even though weight stayed flat |
| `UUID` | Unique random ID; regenerated on clone so templates and copies never collide |
| `deep copy` | Copying nested dicts/lists cleanly (`deepcopy`) so edits don't mutate the original |
| `source` / `target` | Start and end node IDs of an arrow (`edge`) on the React Flow canvas |
| `FILTER (WHERE ...)` | Postgres SQL clause counting/summing only rows matching a condition |
| `LAG` | SQL window function peeking at the previous session's row for comparison |
| `snapshot_json` | Frozen copy of logged sets/reps/load/RPE saved when a session finishes |
| `sparkline` | Tiny inline `<svg>` line chart showing trend direction at a glance |
| `allowlist` (`response_model`) | Strict output schema permitting *only* approved public fields |
| `secrets.token_urlsafe(24)` | Cryptographically random URL-safe share token (unguessable) |
| `KPI` | Key Performance Indicator — headline metric like Adherence % |
| `404` / `201` | HTTP Not Found (hides private programs) / Created |

## 5. Next Module

← [[Trainer-Client Comms & Notifications]]  |  **Next:** [[AI Copilot & Production Launch]] — Layer in safe AI-assisted program drafts and harden SCARF for real paying users.


---

<!-- [14/32] Full Stack Developer Roadmap/Track B - SCARF Platform/AI Copilot & Production Launch.md -->

# AI Copilot & Production Launch

*1-Week Module · Track B · Goal: Ship a Pydantic-validated Ollama deload draft copilot, run a real `pg_restore` drill, and pass the pre-beta launch audit.*

## 1. Introduction

`backend/app/llm.py` calls an OpenAI-compatible local model endpoint (`gemma4:latest` via **Ollama**). Treat LLMs (Large Language Models) as **validated draft copilots** — force strict Pydantic JSON output, preview it on canvas, and require a human trainer click-to-accept — before completing launch essentials:

- **TLS & Secrets:** HTTPS proxy, `ENVIRONMENT=production`, `COOKIE_SECURE=true`, 32-byte `JWT_SECRET` (`openssl rand -hex 32`).
- **Backups:** Off-host `pg_dump` cron + monthly `pg_restore` drill.
- **PWA:** Installable icon/manifest + offline reconnect banner.

**Read / clone:** [SCARF `README.md` & `backend/app/llm.py`](https://github.com/Pranav-cmyk/scarf-platform)

## 2. Quickstart — Jump Straight to What We're Building

One line verifies production secrets, Postgres isolation, and `/api/ready` readiness in seconds:

```bash
grep -E "^(ENVIRONMENT=production|COOKIE_SECURE=true|JWT_SECRET=.{32,})" .env | cut -d= -f1 && curl -sSf http://localhost/api/ready
```

Expected output: prints all 3 required env var keys (never their secret values!) followed by `{"status":"ready","database":"ok"}`.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Local Ollama & Structured JSON Draft

- [ ] Watch [Learn Ollama in 15 Minutes](https://www.youtube.com/watch?v=UtSSMs6ObqY) (~0:00–0:15).
- [ ] Watch [Build an API with Python (FastAPI + Ollama)](https://www.youtube.com/watch?v=cy6EAp4iNN4) (~0:00–0:15).
- [ ] Watch [Run Ollama + Docker + FastAPI](https://www.youtube.com/watch?v=0c96PQd3nA8) (~0:00–0:10; ref: [Build Your Own Local RAG AI Agent with Python & Ollama](https://www.youtube.com/watch?v=Y6sn-yGhRmI)).
- [ ] Enforce `response_format` + `model_validate_json` (strict JSON gate).

> **Why it matters:** LLMs sometimes hallucinate extra fields or extreme loads — validating output with Pydantic and requiring trainer approval keeps clients safe.

**Try it:**

- [ ] Write a strict Pydantic schema + prompt that drafts a 1-week Deload (recovery) block from a client's last 3 weeks of fatigue/RPE (effort score) stats and renders it as a preview before saving.

*Force Ollama to speak strict, bounded Pydantic JSON — never auto-save unreviewed AI drafts:*

> **Solution (Ex 1 (Structured Ollama Deload Draft)):** [[AI Copilot & Production Launch — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~35 min) — Reverse Proxy & Backup/Restore Drill

- [ ] Watch [NGINX Reverse Proxy via Docker Compose](https://www.youtube.com/watch?v=vwBiffaPl1E) (~0:00–0:20).
- [ ] Read `scarf-platform/README.md` (~15 min).

> **Why it matters:** Untested backup files fail silently the day you need them most; restoring to a scratch DB proves every row comes back intact.

**Try it:**

- [ ] Set up a local backup + restore drill script (`pg_dump` → drop scratch DB → `pg_restore` → verify row counts match).

*Run this drill once a month — only a tested restore counts as a real backup:*

> **Solution (Ex 2 (`scripts/backup_restore_drill.sh`)):** [[AI Copilot & Production Launch — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~25 min) — Pre-Beta Production Audit

- [ ] Walk through SCARF's Production Checklist and confirm Postgres port `5432` stays unexposed.

> **Why it matters:** Running a 4-line launch gate before inviting external trainers catches plain-HTTP cookies and weak JWT secrets immediately.

**Try it:**

- [ ] Walk through every item of SCARF's own Production Checklist in `README.md` before inviting your first external beta trainer.

*Run these 4 fast checks before sharing your live link:*

> **Solution (Ex 3 (Pre-Beta Launch Audit)):** [[AI Copilot & Production Launch — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~15 min) — Celebrate & Pivot to Track C1

- [ ] Mark your Track B nodes Green and archive one 30-second demo clip of SCARF running end to end.

> **Why it matters:** Everything you hardened here — auth, migrations, Nginx, tests, backups — transfers straight into Gaurav's Con-Fin-Ops MVP next.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `LLM` / `Ollama` | Large Language Model / local server running open models like `gemma4:latest` |
| `RAG` | Retrieval-Augmented Generation — grounding LLM prompts in your own data |
| `response_format` | API option nudging the LLM to return valid JSON instead of prose |
| `model_validate_json` | Pydantic v2 check parsing and verifying LLM JSON against strict bounds |
| `Deload` | Planned lighter training week (~55–70% load) to clear fatigue |
| `RPE` | Rate of Perceived Exertion — 1–10 scale of how hard a set felt |
| `TLS` / `HTTPS` | Transport Layer Security — encrypted web connection |
| `COOKIE_SECURE=true` | Sends auth cookies strictly over HTTPS (never plain HTTP) |
| `JWT_SECRET` | Secret key signing login tokens (`openssl rand -hex 32` generates 32 bytes) |
| `pg_dump` / `pg_restore` | PostgreSQL tools exporting and restoring database backup archives |
| `cron` | Scheduled background job runner (e.g., nightly automated backups) |
| `PWA` / `manifest` | Progressive Web App — lets a website install like a phone app |
| `Reverse Proxy` (`Nginx`) | Front-door server terminating HTTPS and forwarding `/api/*` to FastAPI |
| `CI/CD` / launch gate | Pre-release checklist (`pytest`, build, backup drill, `/api/ready`) |

## 5. Next Module

← [[Coaching Analytics & Roadmap Templates]]  |  **Next:** [[C1.1 Real-Name Check-In & Man-Day Engine]] — Pivot straight into Gaurav's Startup MVP pipeline — reusing the exact same FastAPI + Postgres + React stack.


---

<!-- [15/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C1 - MVP Pipeline (Build First)/C1.4 Certified Daily RA Billing & Leakage Shield.md -->

# C1.4 Certified Daily RA Billing & Leakage Shield

*1-Week Module · Track C (C1 MVP) · Goal: Reconcile contractor JMS claims against verified gate check-ins in integer paise and emit HMAC-signed ERP/NBFC outbox webhooks.*

## 1. Introduction

This module reconciles contractor paper claims against verified gate check-ins to block overbilling before payout and produce signed daily billing logs for fast financing.

This is the **Con-Fin-Ops** (Construction Financial Operations) wedge beyond Glodon: instead of 30–60 day subcontractor payout cycles, daily attendance, safety compliance, and quantities generate **certified daily RA billing logs** (Running Account progress bills) for same-day **NBFC** (Non-Banking Financial Company) liquidity and **ERP** (Enterprise Resource Planning) sync.

Reconcile two daily numbers per subcontractor & trade:

- **Claimed Man-Days / Bill (legacy JMS paper):** contractor's claimed headcount on the Joint Measurement Sheet
- **Verified Man-Days / Bill (AI + Gate truth):** unique KYC-verified check-ins, valid safety induction, no critical anomalies
- **Leakage Shield (`₹` Saved):** `(Claimed − Verified) × daily_rate`, blocked before payout

Write signed payloads to `outbox_webhooks` inside the certification transaction (**Transactional Outbox**) so transient network drops never lose an entry.

**How this builds Con-Fin-Ops:** This module *is* the financial engine — turning raw site attendance (**C1.1**) into auditable, tamper-evident cash-flow truth that **C1.5** exposes live to builders and lenders.

**Read / clone:** [Designed to Scale (Outbox & Reliability)](https://designed-to-scale.vercel.app/)

---

## 2. Quickstart — Jump Straight to What We're Building

Reconcile a day's contractor claims against verified gate data and inspect the signed ERP/NBFC payload in one command:

```bash
curl -X POST "http://localhost:8000/api/v1/billing/reconcile?site_id=site_mumbai_01&date=2026-12-23" | jq '.payload | {claimed_ra_amount_paise, certified_ra_amount_paise, flagged_leakage_paise, nbfc_eligible}'
```

**Expected output:** `{"claimed_ra_amount_paise": 6825000, "certified_ra_amount_paise": 6395000, "flagged_leakage_paise": 430000, "nbfc_eligible": true}` (`₹4,300.00` Leakage Shield blocked).

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~45 min) — Paise Ledger Schema

- [ ] Watch [Relational Database Design — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=26ls5lNiijk) (first ~25 min: types, constraints, keys).
- [ ] Watch [Learn Database Normalization — 1NF to 5NF](https://www.youtube.com/watch?v=GFQaEYEc8_8) (~20 min: 1NF–3NF).
- [ ] Focus on integer paise / `NUMERIC(14,0)` vs `FLOAT`, `CHECK (amount >= 0)`, and separating `man_day_ledger` from `ra_bill_lines`.
- [ ] Confirm unique `(site_id, subcontractor_id, bill_date, trade)` constraints across all 4 tables.

> **Why it matters:** Storing money in floating-point decimals introduces tiny rounding drift that breaks financial audits and lender reconciliations.

#### Day 2 (~40 min) — Transactional Outbox & Webhooks

- [ ] Read [Designed to Scale (Outbox & Reliability)](https://designed-to-scale.vercel.app/) (Outbox & reliability patterns).
- [ ] Focus on atomic **ERP/NBFC** payload writes + **SHA-256** `audit_hash` + **HMAC** signatures.
- [ ] Complete **Ex 1** & **Ex 2**, returning verified signed outbox rows.

> **Why it matters:** Writing the webhook inside the same DB transaction guarantees an ERP or lender never misses a certified bill even if the network blips.

**Try it:**

- [ ] Build `POST /api/v1/billing/reconcile?site_id=...&date=...` comparing a seeded contractor **JMS** (paper claim) against your real `gate_events` table, storing all money in **integer paise** (`100 paise = ₹1`)!

> **Solution (Ex 1 (PostgreSQL Paise Ledger + Reconcile Endpoint)):** [[C1.4 Certified Daily RA Billing & Leakage Shield — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] Generate a signed mock **ERP/NBFC Webhook JSON payload** (`certified_ra_amount_paise`, `flagged_leakage_paise`, `nbfc_eligible: true/false`, `audit_hash`) and expose it on a live `/api/v1/outbox` viewer endpoint.

> **Solution (Ex 2 (Outbox Viewer Endpoint + Sample Signed Payload)):** [[C1.4 Certified Daily RA Billing & Leakage Shield — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~35 min) — Pytest Billing Edge Cases

- [ ] Watch [Complete Pytest Crash Course](https://www.youtube.com/watch?v=KZstMSOHIvQ) (first ~35 min: fixtures, `parametrize`, assertions).
- [ ] Focus on double-certification idempotency, zero-claim cases, paise precision, and dynamic expiry recalculation.
- [ ] Make the **Ex 3** `pytest` suite pass.

> **Why it matters:** Automated tests catch math regressions instantly before real contractor rupees or NBFC credit lines depend on your reconciliation logic.

**Try it:**

- [ ] Verify that changing **one** worker's safety induction to expired dynamically lowers certified payout and boosts the **Leakage Shield `₹`** figure in real time.

> **Solution (Ex 3 (`pytest` Edge-Case Verification Suite)):** [[C1.4 Certified Daily RA Billing & Leakage Shield — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~15 min) — Light Review & Ship Check

- [ ] Run `pytest tests/test_ra_billing.py -v` and confirm all assertions pass green.
- [ ] Double-check `GET /api/v1/outbox` shows a valid 64-character `signature_hmac` ready for the **C1.5** Inspector drawer.

> **Why it matters:** A green test suite on paise math and HMAC signatures lets you refactor UI or add new trades later with zero fear of corrupting payouts.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Con-Fin-Ops` | Construction Financial Operations — tying site verification directly to payments and credit |
| `RA bill` | Running Account bill — periodic contractor invoice for work/man-days completed so far |
| `NBFC` | Non-Banking Financial Company — lender that advances cash to subcontractors against verified bills |
| `ERP` | Enterprise Resource Planning — builder's core accounting software (e.g., SAP or Oracle) |
| `JMS` | Joint Measurement Sheet — legacy paper sheet where contractors claim man-days/work done |
| `Man-day` | One verified worker working one shift on one day |
| `Leakage Shield` | Rupees saved automatically by blocking unverified/inflated claims before payout |
| `KYC` | Know Your Customer — verified worker identity status required for payout eligibility |
| `Paise` (`NUMERIC(14,0)`) | Smallest Indian currency unit (`100 paise = ₹1`); stored as integers to avoid `FLOAT` rounding bugs |
| `1NF–3NF` | First to Third Normal Form — database design rules preventing duplicate, inconsistent data |
| `Transactional Outbox` | Pattern saving outgoing webhook events in the same DB transaction so network drops never lose data |
| `Webhook` | Automated HTTP callback sending signed JSON updates to another system (ERP/NBFC) |
| `SHA-256` (`audit_hash`) | Cryptographic fingerprint proving the billing JSON was not altered after certification |
| `HMAC` | Hash-based Message Authentication Code — secret-keyed signature verifying who sent the webhook |
| `Idempotency` | Running reconciliation twice on the same date updates safely instead of double-paying |
| `pytest` / `parametrize` | Python test runner / decorator to run one test function across multiple edge-case inputs |
| `MEP` | Mechanical, Electrical & Plumbing trade category |

---

## 5. Next Module

← [[C1.3 Closed-Loop Safety Tickets]]  |  **Next:** [[C1.5 Command Center Dashboard (React + TS)]] — Surface telemetry, tickets, and Leakage Shield numbers on the Command Center dashboard.


---

<!-- [16/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C1 - MVP Pipeline (Build First)/C1.5 Command Center Dashboard (React + TS).md -->

# C1.5 Command Center Dashboard (React + TS)

*1-Week Module · Track C (C1 MVP) · Goal: Build the dark-mode Site Command Center UI displaying live headcounts, AI safety snapshots, and the signed Outbox Webhook Inspector.*

## 1. Introduction

This module builds the dark-mode **Site Command Center** web dashboard that brings together live worker headcounts, AI safety snapshots, ticket resolution, and daily certified billing in one screen.

Modeled on the **Site Command Center (LED Wall)** + **DACS (Daily Audit & Compliance Sheet)** across 4 focused views:

1. **Executive Overview:** Active sites, headcount `GREEN / RED / ABSENT` (`1000 → 800–900 G / 50–150 R / 50 Absent`), safety score, and **`₹` Leakage Blocked**.
2. **Live Workforce Telemetry:** Trade split (`masons`, `carpenters`, `MEP` — Mechanical, Electrical & Plumbing), hourly entry/exit curves, and 30-day attendance trend.
3. **Closed-Loop AI Safety Feed:** Annotated **PPE** (safety gear)/zone snapshots, ticket badges (`OPEN / ASSIGNED / RESOLVED`), **MTTR** timer, and 1-click *Resolve*.
4. **DACS & Certified RA Billing:** *Claimed vs Verified*, compliance flags (**KYC** / Induction / **PF** mock), *Leakage Shield (`₹`)*, and **NBFC / ERP Webhook JSON** drawer.

**How this builds Con-Fin-Ops:** This is the face of the product — letting executives, safety officers, and investors see the complete **Attendance → Safety Ticket → Certified RA Bill → Signed Webhook** loop live in under 60 seconds.

**Read / clone:** [SCARF Frontend Architecture](https://github.com/Pranav-cmyk/scarf-platform) · [Glodon Benchmark Spec](../../00%20-%20Start%20Here/02.%20Glodon%20Benchmark%20&%20Con-Fin-Ops%20Spec.md)

---

## 2. Quickstart — Jump Straight to What We're Building

Mount the three components you'll build this week inside your Vite app to preview the full dark-mode Command Center:

```tsx
<CommandCenterShell kpi={{ sites: 1, green: 92, red: 4, absent: 4, safetyScore: 94, leakageBlockedPaise: 430000 }}>
  <OutboxInspectorDrawer apiBase="http://localhost:8000" siteId="site_mumbai_01" billDate="2026-12-23" />
  <SafetyFeed apiBase="http://localhost:8000" />
</CommandCenterShell>
```

**Expected output:** High-contrast dark LED-wall header showing `92 GREEN`, `4 RED`, `4 ABSENT`, `₹4,300` Leakage Blocked, live violation cards, and a slide-out signed JSON drawer.

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~45 min) — Dark-Mode Shell

- [ ] Watch [Coding in Flow — React, Vite, Tailwind & TypeScript](https://www.youtube.com/watch?v=siTUv1L9ymM) (<= 45 min: layout & props).
- [ ] Focus on the 4-tab LED-wall layout and high-contrast `GREEN / RED / ABSENT` pills.
- [ ] Complete **Ex 1** so typed dark-mode **KPI** (headline metric) cards render cleanly.

> **Why it matters:** Executives glance at the Command Center from across a room — crisp contrast and clear status pills communicate site health in 2 seconds.

**Try it:**

- [ ] Build the dark-mode, LED-wall-friendly Command Center shell reusing your Tailwind tokens and `<StatusPill />` component from Track A.

> **Solution (Ex 1 (Dark-Mode Command Center Shell + `<StatusPill />`)):** [[C1.5 Command Center Dashboard (React + TS) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — Typed Fetching & Live Feed

- [ ] Watch [React & TypeScript — freeCodeCamp](https://www.youtube.com/watch?v=FJDVKeh7RJI) (first ~25 min: state/types).
- [ ] Watch [Building a WebSocket App with FastAPI & JS](https://www.youtube.com/watch?v=5o__C9wJHZA) (~20 min).
- [ ] Focus on `AbortController` polling, `Intl.NumberFormat("en-IN")` from integer paise, and live snapshots.
- [ ] Complete **Ex 2** so webcam violations show up within 3 s.

> **Why it matters:** Proper abort cleanup stops memory leaks and stale responses during rapid polling, while live snapshots prove the AI loop is genuinely running.

**Try it:**

- [ ] Connect live polling (every 2–3 s or **SSE** — Server-Sent Events) to `/api/v1/safety/events` so triggering a violation in front of your webcam pops the snapshot card straight onto the screen!

> **Solution (Ex 2 (Live 2.5s Polling Safety Feed + Resolve Action)):** [[C1.5 Command Center Dashboard (React + TS) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~35 min) — Outbox Inspector Drawer

- [ ] Wire *Certify Day* to `POST /api/v1/billing/reconcile` and display signed **ERP/NBFC** JSON.
- [ ] Focus on `claimed vs certified`, `Leakage Shield ₹`, `nbfc_eligible` badge, and **HMAC** signature copy.
- [ ] Complete **Ex 3** running the full demo in `<60 s` without DevTools.

> **Why it matters:** Letting investors inspect the exact signed JSON payload makes the Con-Fin-Ops lending integration tangible instead of hand-wavy.

**Try it:**

- [ ] Add a clean **Outbox Webhook Inspector** drawer so during the demo you can click *Certify Day* and show the exact signed JSON payload ready for **SAP/Oracle/NBFC** (builder ERP / lender).

> **Solution (Ex 3 (Certify Day + Outbox Webhook Inspector Drawer)):** [[C1.5 Command Center Dashboard (React + TS) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~15 min) — Light Review & Ship Check

- [ ] Click through the entire UI once with DevTools closed: *Live AI Safety Feed* → *Mark Resolved* → *Certify Day & Inspect Webhook*.
- [ ] Confirm rupee formatting uses Indian commas (`₹4,300` / `₹63,950`) and zero console errors appear.

> **Why it matters:** Polishing the zero-DevTools click-through prepares you for C1.6's 3-minute investor demo script.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `LED Wall` | Large control-room display requiring dark-mode, high-contrast cards readable from afar |
| `DACS` | Daily Audit & Compliance Sheet — daily summary reconciling attendance, compliance, and pay |
| `KPI` | Key Performance Indicator — headline metric card (headcount, safety score, leakage blocked) |
| `GREEN / RED / ABSENT` | Attendance buckets: valid shift / flagged or expired / did not show up |
| `MEP` | Mechanical, Electrical & Plumbing trade crew |
| `PPE` | Personal Protective Equipment — hard hats, reflective vests, etc. |
| `MTTR` | Mean Time To Resolve — average minutes taken to close a safety ticket |
| `KYC / PF` | Know Your Customer (identity check) / Provident Fund (statutory worker savings record) |
| `RA billing` | Running Account billing — periodic contractor invoice for completed work/man-days |
| `Leakage Shield` | Rupees blocked from payout when contractor claims exceed verified gate data |
| `NBFC` | Non-Banking Financial Company — lender financing verified contractor bills quickly |
| `ERP` (`SAP/Oracle`) | Enterprise Resource Planning — builder's core accounting software |
| `Webhook` | Signed JSON payload pushed automatically to ERP/NBFC systems |
| `HMAC` | Hash-based Message Authentication Code — secret-keyed signature verifying payload integrity |
| `Paise` | Integer currency unit (`100 paise = ₹1`); formatted to rupees using `Intl.NumberFormat("en-IN")` |
| `SSE` / `WebSocket` | Server-Sent Events / two-way live connection for real-time updates without page reload |
| `AbortController` | Browser API that cancels pending `fetch()` requests cleanly when a component unmounts |
| `DevTools` | Browser developer inspector — demos should work cleanly without opening it |
| `React / Vite / Tailwind / TS` | Frontend UI library / fast build tool / utility CSS framework / typed JavaScript |

---

## 5. Next Module

← [[C1.4 Certified Daily RA Billing & Leakage Shield]]  |  **Next:** [[C1.6 Security, Firewall & Demo Playbook]] — Lock down the dashboard behind firewalls, audit logs, and a tight 3-minute demo script.


---

<!-- [17/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C1 - MVP Pipeline (Build First)/C1.6 Security, Firewall & Demo Playbook.md -->

# C1.6 Security, Firewall & Demo Playbook

*1-Week Module · Track C (C1 MVP) · Goal: Lock the MVP behind Nginx + internal Docker networks, add a tamper-evident hash-chain audit log, and rehearse the 3-minute investor demo.*

## 1. Introduction

This module locks down the MVP behind a reverse proxy, private Docker network, role guards, and tamper-evident audit logs — then packages the whole loop into a crisp 3-minute investor demo.

Enterprise buyers ask two things fast: **"Is our data isolated and firewalled?"** and **"Show me the loop live."**

Harden the **MVP** cleanly:

- **Firewall & Zero Exposed DB:** **Docker Compose** behind **Nginx** (only ports `80/443` open publicly); Postgres & CV workers sit on an internal bridge network; `/api/v1/gate/events` and `/api/v1/safety/events` require API keys + **HMAC** signatures.
- **Role Isolation:** `builder_admin` (all sites + billing) vs `safety_officer` (assigned site tickets only, no billing mutations).
- **Immutable Audit Log:** Record logins, ticket resolutions, and billing certifications with `(actor, action, entity_id, sha256_prev_hash, created_at)`.

**How this builds Con-Fin-Ops:** Financial buyers and NBFC lenders won't touch an un-audited ledger — hash-chained audit logs, strict RBAC, and zero-exposed-DB networking make the entire Con-Fin-Ops MVP enterprise-ready to pitch and pilot.

**Read / clone:** [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Boot the hardened stack behind Nginx and verify Postgres (`5432`) is unreachable externally in two commands:

```bash
docker compose up -d && nmap -p 80,443,5432,8000 127.0.0.1
```

**Expected output:** `80/tcp open`, `443/tcp open`, while `5432/tcp` and `8000/tcp` are `closed/filtered` (isolated inside the private `internal` bridge network).

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~45 min) — OWASP Hardening

- [ ] Read [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) (~10 min).
- [ ] Watch [OWASP Top 10 (2025) — Mitigating Web App Risks](https://www.youtube.com/watch?v=cuV-wXMDrPg) (~20 min).
- [ ] Watch [OWASP API Security Top 10 — freeCodeCamp](https://www.youtube.com/watch?v=YYe0FdfdgDU) (~15 min: API auth).
- [ ] Focus on **BOLA** (cross-site/tenant ID tampering), webhook **HMAC**, and secret hygiene.
- [ ] Confirm `safety_officer` gets `403` on `/billing/reconcile`.

> **Why it matters:** Checking role permissions on every endpoint stops a low-privilege site user from accidentally or maliciously altering contractor payouts.

#### Day 2 (~40 min) — Nginx, Firewall & Audit Chain

- [ ] Watch [NGINX Reverse Proxy & Docker Compose Tutorial](https://www.youtube.com/watch?v=vwBiffaPl1E) (~20 min).
- [ ] Watch [Cybersecurity for Back End Developers — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=aFfeYlz90vw) (first ~20 min: auth/audit).
- [ ] Focus on `80/443`-only edge, blocking external `5432`, and `sha256(prev_hash || canonical_payload)`.
- [ ] Complete **Ex 1** so the hash-chain passes.

> **Why it matters:** Keeping PostgreSQL unreachable from the public internet eliminates the #1 target of automated cloud ransomware scans.

**Try it:**

- [ ] Add a simple **append-only `audit_logs`** table (insert-only, tamper-evident hash chain) and display the latest 10 verified actions inside the dashboard footer/tab.

> **Solution (Ex 1 (Hash-Chained `audit_logs` + Nginx/Compose Hardening)):** [[C1.6 Security, Firewall & Demo Playbook — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~25 min) — Demo Rehearsal & Backup

### 3-Minute Investor Demo Script

1. **0:00–0:45 (Attendance):** Run simulator → live headcount jumps; expired induction & duplicate scan blocked.
2. **0:45–1:45 (Vision → Ticket):** Trigger **PPE** violation → snapshot pops live → officer clicks *Resolve*.
3. **1:45–3:00 (Con-Fin-Ops Wedge):** Open **DACS & RA Billing** → ghost-worker claim intercepted (**`₹` Leakage Shield**) → click *Certify* → show signed **NBFC / ERP webhook JSON** + audit row.

- [ ] Run the full 3-minute script twice on a stopwatch + capture a 1080p offline MP4.
- [ ] Focus on `VIDEO_SOURCE` local-clip fallback & pre-pulled Docker images.
- [ ] Complete **Ex 2** with a verified backup video and zero pauses.

> **Why it matters:** Conference Wi-Fi fails constantly — a rehearsed offline clip keeps investor pitches smooth no matter what the venue network does.

**Try it:**

- [ ] Rehearse the full 3-minute script *with a recorded backup video* so flaky conference Wi-Fi can never ruin an investor pitch!

> **Solution (Ex 2 (Rehearsal Checklist & Offline Backup Runbook)):** [[C1.6 Security, Firewall & Demo Playbook — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~15 min) — Light Review & Ship Check

- [ ] Confirm `demo_backup_3min.mp4` plays cleanly offline and every item in the C1 MVP runs from a cold start in under 2 minutes.

> **Why it matters:** Shipping C1 cleanly unlocks hardware procurement in Track C2 backed by working software instead of slide decks.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MVP` | Minimum Viable Product — your initial end-to-end software build |
| `Docker Compose` | Tool to define and run multiple containers (Nginx, API, Postgres) together cleanly |
| `Nginx` | Web server / reverse proxy sitting in front of your app to handle HTTPS, rate limits, and routing |
| `80 / 443` vs `5432` | Public web ports (HTTP/HTTPS) vs PostgreSQL's internal database port (never expose publicly) |
| `Internal bridge` | Private Docker network letting containers talk to each other without internet exposure |
| `API key` / `HMAC` | Shared device password / cryptographic message signature authenticating incoming events |
| `builder_admin` / `safety_officer` | User roles (RBAC): full billing/site admin vs assigned-site safety tickets only |
| `403` | HTTP Forbidden error — user is logged in, but lacks permission for that action |
| `OWASP` | Open Worldwide Application Security Project — industry-standard web/API security checklists |
| `BOLA` | Broken Object Level Authorization — bug where a user accesses another site's/tenant's record by ID |
| `Hash chain` (`prev_hash`) | Audit log where each row hashes the previous row — editing past rows breaks the chain visibly |
| `Append-only` | Database table allowing only `INSERT`s (blocking `UPDATE`, `DELETE`, and `TRUNCATE`) |
| `PPE` | Personal Protective Equipment — hard hats, safety vests, etc. |
| `DACS / RA Billing` | Daily Audit & Compliance Sheet / Running Account daily progress billing |
| `Leakage Shield` | Rupees saved by blocking ghost-worker or inflated contractor claims |
| `NBFC / ERP` | Non-Banking Financial Company (lender) / Enterprise Resource Planning (SAP/Oracle accounting) |
| `VIDEO_SOURCE` | Env var switching between live webcam, RTSP camera, and offline backup MP4 clip |

---

## 5. Next Module

← [[C1.5 Command Center Dashboard (React + TS)]]  |  **Next:** [[C2.1 Edge-AI Box & Camera Sizing (300ms Target)]] — Once the MVP pipeline works end-to-end, benchmark and size real site hardware.


---

<!-- [18/32] Full Stack Developer Roadmap/Track A - Core Full Stack/Data Viz, Forms & React Flow Canvas.md -->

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

> **Solution (Ex 1 (Optimistic Concurrency Save Handler)):** [[Data Viz, Forms & React Flow Canvas — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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

> **Solution (Ex 2 (`CommandOverview.tsx`)):** [[Data Viz, Forms & React Flow Canvas — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~30 min) — URL-Synced Filter Bar

- [ ] Build the 3-tier Command Center filter bar with `useSearchParams` (shareable URL filters).

> **Why it matters:** Storing filters in the URL means refreshing the page or pasting a link to Gaurav opens the exact same site, trade, and date window.

**Try it:**

- [ ] Add a clean filter bar (`All Sites`, `Today / 7d / 30d`, `Trade`) storing filter state in URL query params (`useSearchParams`) so refreshing or sharing a link preserves the view.

*Store every filter right in the browser URL so any dashboard view is instantly shareable:*

> **Solution (Ex 3 (`DashboardFilters` with `useSearchParams`)):** [[Data Viz, Forms & React Flow Canvas — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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


---

<!-- [19/32] Full Stack Developer Roadmap/Track A - Core Full Stack/Docker Compose, Nginx & Testing (Pytest).md -->

# Docker Compose, Nginx & Testing (Pytest)

*1-Week Module · Track A · Goal: Containerize the 4-service stack, harden Nginx with rate limits & headers, and ship 5 green core Pytest checks.*

## 1. Introduction

Mirror `scarf-platform`'s 4-service Compose stack (`docker compose up --build`) so both **SCARF** and **Con-Fin-Ops** boot identically on your laptop and in production:

1. `postgres` — internal only, persistent volume + healthcheck
2. `migrate` — one-shot `alembic upgrade head` (no replica races)
3. `backend` — FastAPI waiting on `migrate`
4. `frontend` — Nginx serving built React assets + proxying `/api/*` → `backend:8000`

**Read / clone:** [SCARF `compose.yaml` & `backend/tests/test_api.py`](https://github.com/Pranav-cmyk/scarf-platform)

## 2. Quickstart — Jump Straight to What We're Building

Boot the full 4-service stack and run backend tests in two commands:

```bash
docker compose up --build -d && (cd backend && uv run --with pytest --with httpx --with . pytest -v)
```

Expected output: `migrate` exits `0`, `postgres`/`backend`/`frontend` show healthy, and every Pytest test reports `PASSED`.

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — 4-Service Compose Stack & Fixtures

- [ ] Watch [Learn Docker — Full DevOps Course (freeCodeCamp 2026)](https://www.youtube.com/watch?v=rjjES5IsPdg) **(Part 1: ~0:00–0:40 — multi-stage builds, volumes, healthchecks; save rest as reference)** (or [Docker Tutorial for Beginners](https://www.youtube.com/watch?v=fqMOX6JJhGo)).
- [ ] Focus on the one-shot `migrate` service with `service_completed_successfully` (prevents replica races).

> **Why it matters:** A one-shot `migrate` container prevents multiple API workers from colliding when altering database tables on startup.

**Try it:**

- [ ] Run SCARF's backend tests locally (`cd backend && uv run --with pytest --with httpx --with . pytest`) and inspect how test fixtures (`@pytest.fixture`) isolate database state.

*See how a 20-line fixture gives every single test a spotless, isolated database:*

> **Solution (Ex 1 (Run Pytest & `conftest.py` Fixture)):** [[Docker Compose, Nginx & Testing (Pytest) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~35 min) — Hardened Nginx Reverse Proxy

- [ ] Watch [Full NGINX Tutorial — Demo Project with Docker](https://www.youtube.com/watch?v=q8OleYuqntY) (~0:00–0:20).
- [ ] Watch [Configure a Docker Nginx Reverse Proxy](https://www.youtube.com/watch?v=ZmH1L1QeNHk) (~0:00–0:15).
- [ ] Configure same-origin `/api/*` (avoids CORS pain), `limit_req_zone` (rate limit), `client_max_body_size`, and `nosniff`/`DENY` headers.

> **Why it matters:** Nginx shields FastAPI from raw internet traffic, stops login brute-forcing with `429`, and keeps cookies same-origin automatically.

**Try it:**

- [ ] Add Nginx security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `client_max_body_size` cap, and rate-limit zones on `/api/auth/login`).

*Drop in this hardened `default.conf` and verify it passes `nginx -t`:*

> **Solution (Ex 2 (Hardened `frontend/nginx/default.conf`)):** [[Docker Compose, Nginx & Testing (Pytest) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~45 min) — Pytest Business Invariants & Playwright

- [ ] Watch [Pytest Tutorial — freeCodeCamp](https://www.youtube.com/watch?v=cHYq1MRoyI0) **(Part 1: ~0:00–0:30)** (or [Pytest in 90 Min](https://www.youtube.com/watch?v=hoWPZMJ03UA) — ~0:00–0:30).
- [ ] Watch [Playwright Tutorial Crash Course with TypeScript](https://www.youtube.com/watch?v=Ov9e_F8I5zc) (~0:00–0:15).
- [ ] Focus on DB isolation & negative business invariants (testing rejected cases).

> **Why it matters:** Testing failure cases — expired inductions, duplicate scans, illegal ticket jumps — protects billing integrity before a single rupee moves.

**Try it:**

- [ ] Write 5 Pytest tests for Gaurav's Startup covering: valid check-in, expired-induction rejection, duplicate scan idempotency (no double count), ticket state transition, and RA-billing math.

*Run these 5 tests and watch your core Con-Fin-Ops rules turn green in milliseconds:*

> **Solution (Ex 3 (`test_confinops_core.py`)):** [[Docker Compose, Nginx & Testing (Pytest) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~25 min) — Track A Wrap & Merge Gate

- [ ] Run `docker compose exec frontend nginx -t`, `pytest -v`, and `npm run build` end to end.
- [ ] Mark your Track A nodes Green once every check passes.

> **Why it matters:** You now own the complete, repeatable full-stack engineering spine — ready to ship straight into SCARF (Track B) and Con-Fin-Ops (Track C1).

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Docker Compose` | Tool running multiple containers together from one `compose.yaml` file |
| `multi-stage build` | Dockerfile technique discarding build tools to keep final images tiny |
| `volume` | Persistent disk area so database data survives container restarts |
| `healthcheck` | Periodic probe confirming Postgres is ready to accept connections |
| `migrate` / `alembic upgrade head` | One-shot container applying all pending database schema updates |
| `replica race` | Two API containers running migrations at the same instant and crashing |
| `service_completed_successfully` | Compose wait rule ensuring `backend` waits until `migrate` exits cleanly |
| `Nginx` / `reverse proxy` | Front-door web server serving static files and forwarding `/api/*` to FastAPI |
| `same-origin` / `CORS` | Serving UI & API on one domain so browsers don't block cross-origin calls |
| `limit_req_zone` | Nginx rule throttling requests per IP to slow brute-force logins |
| `429` | HTTP Too Many Requests — returned when a client trips a rate limit |
| `client_max_body_size` | Nginx cap blocking oversized file uploads (`10m` = 10 MB) |
| `X-Content-Type-Options: nosniff` | Header stopping browsers from guessing file types (blocks script sniffing) |
| `X-Frame-Options: DENY` | Header blocking other sites from embedding your app in an iframe (clickjacking) |
| `Referrer-Policy` / `Permissions-Policy` | Headers limiting leaked URLs and unused camera/mic/GPS APIs |
| `Pytest` | Python automated testing framework |
| `@pytest.fixture` | Reusable helper that creates and cleans up test DBs/clients |
| `Playwright` | Automated browser tool for end-to-end UI smoke tests |
| `SQLite` | Lightweight in-memory database used for fast unit tests |
| `RLS` / `NUMERIC` / `EXPLAIN` | PostgreSQL-only features that require testing against real Postgres |
| `negative business invariant` | Test proving invalid actions (expired ID, illegal jump) are rejected |
| `idempotency` | Running the same scan twice produces the exact same result without duplicates |
| `RA billing` / `paise` | Running Account billing / 1/100th of a Rupee stored as an exact integer |
| `uv` | Fast Python package and virtual environment runner |

## 5. Next Module

← [[Data Viz, Forms & React Flow Canvas]]  |  **Next:** [[SCARF Codebase Walkthrough & Polish]] — Apply this core stack immediately to polish your live SCARF platform.


---

<!-- [20/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C2 - Post-MVP Hardware/C2.1 Edge-AI Box & Camera Sizing (300ms Target).md -->

# C2.1 Edge-AI Box & Camera Sizing (300ms Target)

*1-Week Module · Track C (C2 Post-MVP Hardware) · Goal: Benchmark multi-stream YOLO on RTX 4060 & ONNX on RPi 5 to size IP65 site hardware around the <=300 ms target.*

## 1. Introduction

This module turns your laptop and Raspberry Pi benchmarks into hard hardware specs — telling you exactly what cameras, on-site AI box, and offline storage to buy for real construction sites.

Buy and specify hardware only after your **C1 MVP** (Minimum Viable Product) proves value — let **LOQ RTX 4060 + RPi 5 benchmarks** drive specs instead of vendor brochures.

Hardware building blocks:

- **Camera:** **IP65/IP66+** **PoE HD IP camera** (`1080p/2MP–4MP`, **IR**, **WDR** for Indian glare, standard **RTSP/ONVIF**).
- **Edge AI Box:** Run **YOLO** locally (cuts 4G/5G upload, survives outages); benchmark **FPS, latency vs 300 ms, RAM, and thermals (45 °C+ ambient)** across RPi 5, mini-PCs, and Jetson-class boxes.
- **Local Buffer:** **NVMe/SD ring buffer** for offline snapshots + events.

**How this builds Con-Fin-Ops:** Right-sizing the Edge AI box keeps per-site CAPEX low and guarantees 72-hour offline continuity — so safety alerts and attendance feeds feeding your Con-Fin-Ops billing ledger never drop during Indian power or cellular outages.

**Read / clone:** [Ultralytics Export / ONNX Docs](https://docs.ultralytics.com/quickstart) · [OpenCV VideoCapture](https://github.com/opencv/opencv)

---

## 2. Quickstart — Jump Straight to What We're Building

Benchmark 1, 2, and 4 simultaneous streams on your GPU before buying a single site box:

```bash
for n in 1 2 4; do python benchmarks/bench_streams.py --model weights/ppe_best.pt --source sample_1080p.mp4 --streams $n; done
```

**Expected output:** `streams=4  batch_p50=74.2ms  batch_p95=98.5ms  fps_per_cam=13.5  peak_vram=1840MB  target<=300ms: PASS`

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~45 min) — Export Formats & TensorRT

- [ ] Watch [Choose the Best YOLO Deployment Format](https://www.youtube.com/watch?v=QkCsj2SvZc4) (~15 min).
- [ ] Watch [An Introduction to TensorRT Optimization](https://www.youtube.com/watch?v=RlOhKCEyLOw) (~30 min: **FP16/INT8** trade-offs).
- [ ] Focus on `.pt` vs **ONNX/TensorRT** (2–4× speedup) and **FP16 vs INT8** color sensitivity.
- [ ] Pick export targets for **RTX 4060**, **Jetson Orin**, and **RPi 5**.

> **Why it matters:** Raw PyTorch `.pt` files waste GPU capacity — converting to TensorRT or ONNX can double or quadruple how many cameras one box handles.

#### Day 2 (~45 min) — ONNX & Jetson Export

- [ ] Watch [Export Ultralytics YOLO to ONNX & TensorRT](https://www.youtube.com/watch?v=KGHYU-MKYeE) (~20 min).
- [ ] Watch [YOLO11 TensorRT Object Detection on Jetson Orin (100+ FPS)](https://www.youtube.com/watch?v=nQBOkGR_lg0) (~25 min).
- [ ] Focus on `model.export(format="onnx")`, fixed `imgsz=640`, and checking **mAP** (accuracy).
- [ ] Complete **Ex 1** (RTX 4060 1/2/4 streams) & **Ex 2** (RPi 5 ONNX).

> **Why it matters:** Measuring accuracy after export ensures optimization didn't break detection of small hard hats or bright yellow safety vests.

**Try it:**

- [ ] Benchmark **1, 2, and 4 simultaneous RTSP/MP4 streams** running your C1.2 **YOLO** model on your LOQ RTX 4060 and record exact GPU/**VRAM**/`ms` per frame.

> **Solution (Ex 1 (Multi-Stream 1/2/4 Benchmark Harness — RTX 4060)):** [[C2.1 Edge-AI Box & Camera Sizing (300ms Target) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] Benchmark 1 stream exported to **ONNX** (portable model format) on your headless **Raspberry Pi 5** (cross-links straight to **Robotics B6**!).

> **Solution (Ex 2 (ONNX Export + RPi 5 `onnxruntime` CPU Benchmark)):** [[C2.1 Edge-AI Box & Camera Sizing (300ms Target) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~30 min) — Hardware Sizing Sheet

- [ ] Merge your CSV benchmark metrics into a 1-page sizing sheet.
- [ ] Focus on **TOPS/VRAM**, `45 °C+` thermal **derating**, 72-hr offline buffer, and **PoE/UPS** budget.
- [ ] Complete **Ex 3** backed by measured numbers.

> **Why it matters:** Real sites sit in dusty `45 °C+` metal cabins with frequent power cuts — sizing by real measurements stops boxes from throttling or dying mid-pilot.

**Try it:**

- [ ] Write a 1-page hardware sizing sheet: *Cameras per Edge Box*, *Required **TOPS/VRAM*** (AI chip speed / GPU memory), *Thermal & Enclosure rating*, and *Fallback storage for 72 hr offline outage*.

> **Solution (Ex 3 (1-Page Hardware Sizing Sheet — Verified Math)):** [[C2.1 Edge-AI Box & Camera Sizing (300ms Target) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~15 min) — Light Review & Ship Check

- [ ] Lock in your Pilot Tier box (`Jetson Orin Nano 8GB Super + 512 GB NVMe`) and carry the storage/bandwidth math directly into **C2.4**.

> **Why it matters:** Anchoring your pilot BOM in measured latency and storage math keeps hardware quotes honest and investor-defensible.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Edge AI Box` | Small on-site computer running AI detection locally so raw video doesn't burn cellular data |
| `IP65 / IP66` | Weatherproof enclosure ratings protecting against dust and heavy rain/water jets |
| `PoE` | Power over Ethernet — single cable carrying both electricity and video to a camera |
| `2MP–4MP` / `1080p` | Camera resolution (2 to 4 megapixels; 1080p = `1920×1080` pixels) |
| `IR` | Infrared LEDs allowing night/low-light visibility |
| `WDR` | Wide Dynamic Range — keeps details visible in bright Indian sunlight glare and dark shadows |
| `RTSP / ONVIF` | Standard video-streaming protocol / open interoperability standard for IP cameras |
| `YOLO` / `mAP` | Object-detection AI model / mean Average Precision (accuracy score to check after export) |
| `FPS` / `ms` | Frames Per Second / milliseconds latency per frame (target: `<= 300 ms`) |
| `RAM / VRAM` | System memory / dedicated GPU memory needed to hold AI models and video frames |
| `NVMe / SD ring buffer` | Fast SSD / memory card storage that overwrites oldest footage automatically when full |
| `ONNX` | Open Neural Network Exchange — portable model format usable across CPU, Jetson, and Pi |
| `TensorRT` | NVIDIA inference optimizer delivering 2–4× faster YOLO speeds on Jetson/RTX GPUs |
| `FP16 / INT8` | Number precision formats: 16-bit float (higher accuracy) vs 8-bit integer (faster, watch color shift) |
| `TOPS` | Tera Operations Per Second — headline measure of an AI chip's math speed |
| `Derating` | Reducing expected performance or power capacity in hot environments (`45 °C+` ambient) |
| `UPS` | Uninterruptible Power Supply — battery backup preventing sudden shutdowns during power cuts |
| `HAT` | Hardware Attached on Top — plug-in AI accelerator board for a Raspberry Pi 5 |
| `dGPU` | Discrete GPU — dedicated graphics chip inside a mini-PC or rugged box |
| `H.264 / H.265` / `Mbps` | Video compression codecs / megabits per second bitrate (H.265 uses ~half the storage) |

---

## 5. Next Module

← [[C1.6 Security, Firewall & Demo Playbook]]  |  **Next:** [[C2.2 Gate Hardware, PDAs & Smart Helmet QR]] — Pair edge boxes with fixed turnstiles, legacy gate adapters, PDAs, and smart helmet QR.


---

<!-- [21/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C2 - Post-MVP Hardware/C2.2 Gate Hardware, PDAs & Smart Helmet QR.md -->

# C2.2 Gate Hardware, PDAs & Smart Helmet QR

*1-Week Module · Track C (C2 Post-MVP Hardware) · Goal: Integrate legacy eSSL/ZKTeco/Matrix gates, rugged offline PDAs, and QR helmet stickers via one thin vendor adapter layer.*

## 1. Introduction

This module covers how you capture real worker check-ins across every kind of Indian construction site — whether it's a Tier-1 tower with turnstiles, an existing site with legacy biometric machines, or an open road project.

Three capture modes for Indian construction sites:

1. **Fixed Gates (Tier-1 high-rise):** Turnstiles + **sub-1 s anti-spoof facial terminals** + **Gate LED boards** (live headcount by trade).
2. **Legacy Gates (Integrate, Don't Replace):** Pull webhook/**SDK**/**DB** logs from existing **Matrix / eSSL / ZKTeco** devices — zero demolition **CAPEX**.
3. **Open / Linear Sites (Roads, pipelines, plots):** **Rugged Android PDAs** (offline **SQLite** + camera **KYC**) + **smart helmet QR / RFID stickers**.

**How this builds Con-Fin-Ops:** Every adapter normalizes legacy and offline scans straight into your **C1.1** `POST /api/v1/gate/events` schema — cutting brownfield CAPEX by 6.66× so builders can plug into verified daily RA billing in days, not months.

---

## 2. Quickstart — Jump Straight to What We're Building

Convert a raw legacy eSSL biometric push row into your canonical C1.1 event JSON in 2 lines:

```python
from app.adapters.gate_vendors import from_essl
print(from_essl("site_mumbai_01", {"DeviceSName": "G1", "UserId": "1042", "LogDate": "2026-12-23 08:02:14", "Direction": "in", "VerifyMode": "FACE"}))
```

**Expected output:** `{'event_id': 'essl_...', 'site_id': 'site_mumbai_01', 'worker_id': 'wrk_1042', 'direction': 'IN', 'method': 'FACE_TERM', 'spoof_score': 0.0, 'timestamp': '2026-12-23T08:02:14+05:30'}`

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Device Auth & Adapters

- [ ] Watch [OWASP API Security Top 10 — freeCodeCamp](https://www.youtube.com/watch?v=YYe0FdfdgDU) (first ~25 min: auth/**BOLA**/**HMAC**).
- [ ] Map **eSSL / ZKTeco / Matrix** push payloads to your **C1.1** API schema (~15 min).
- [ ] Focus on per-device API keys, replay protection, and **IST/UTC** + `IN/OUT` normalization.
- [ ] Complete **Ex 1** so adapters cover all 3 vendors.

> **Why it matters:** Reusing a builder's existing gate machines cuts pilot launch costs drastically — a tiny adapter module replaces months of hardware replacement.

**Try it:**

- [ ] Map every field in your C1.1 `POST /api/v1/gate/events` contract against real published API/push schemas from **eSSL / ZKTeco / Matrix** (legacy biometric vendors) so integration becomes a thin adapter module.

> **Solution (Ex 1 (Canonical Gate Vendor Adapter Module)):** [[C2.2 Gate Hardware, PDAs & Smart Helmet QR — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~35 min) — Offline PDA Sync & ESP32 QR

- [ ] Watch [DroneBot Workshop — ESP32 for Beginners](https://www.youtube.com/watch?v=Pr7b_Tx_ilE) (first ~20 min: **GPIO** intro).
- [ ] Browse [Random Nerd Tutorials](https://randomnerdtutorials.com/) (~15 min: **RFID** guides).
- [ ] Focus on offline **SQLite** **UUID** queues, `±5 min` clock drift, and low-cost readers.
- [ ] Complete **Ex 2** conflict spec & **Ex 3** 500-worker **CAPEX** table.

> **Why it matters:** Remote road and plot sites lose 4G constantly — an offline queue with clear clock-drift rules ensures workers still get paid accurately once signal returns.

**Try it:**

- [ ] Spec the exact **offline sync conflict rule** for Android **PDAs** (handheld scanners — e.g., timestamp + `event_id` idempotency + clock-drift tolerance!).

> **Solution (Ex 2 (Offline PDA Sync & Clock-Drift Conflict Spec)):** [[C2.2 Gate Hardware, PDAs & Smart Helmet QR — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] Compare unit economics: *Integrating existing eSSL gates + **QR** helmets* vs *buying new full-height facial turnstiles* per 500-worker site.

> **Solution (Ex 3 (500-Worker Site Unit Economics — Verified Math)):** [[C2.2 Gate Hardware, PDAs & Smart Helmet QR — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~15 min) — Light Review & Ship Check

- [ ] Feed one mock row each from `from_essl`, `from_zkteco`, and `from_matrix` into your **C1.1** API and confirm all 3 produce valid `DailyManDay` records.

> **Why it matters:** Testing all three Indian vendor formats once ensures any pilot site can go live on day one without last-minute schema hacks.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Tier-1` | Large institutional real-estate developers building major towers and townships |
| `Anti-spoof terminal` | Face scanner that rejects photos or phone screens held up by another worker |
| `Webhook / SDK / DB` | Ways to pull logs from legacy gates: live HTTP push / vendor toolkit / direct database read |
| `Matrix / eSSL / ZKTeco` | Popular biometric/card gate machine brands already installed across Indian sites |
| `CAPEX` | Capital Expenditure — large upfront one-time spending on physical hardware |
| `Brownfield / Greenfield` | Existing site with old hardware already installed / brand-new site built from scratch |
| `PDA` | Personal Digital Assistant — rugged handheld Android barcode/QR/camera scanner |
| `SQLite` | Lightweight database file stored directly on the PDA so it works with zero internet |
| `KYC` | Know Your Customer — identity verification of workers at onboarding |
| `QR / RFID` | Quick Response printed sticker / Radio-Frequency Identification chip tag on a helmet |
| `OWASP / BOLA / HMAC` | Web security standard / Broken Object Level Authorization / secret-keyed signature |
| `IST / UTC` | Indian Standard Time (`+05:30`) / Coordinated Universal Time (standard server clock) |
| `ESP32 / GPIO` | Low-cost Wi-Fi microcontroller / General-Purpose Input/Output pins for reading sensors |
| `UUID` | Universally Unique Identifier — globally unique scan ID generated offline on a PDA |
| `Clock drift` | Gap between an offline device's clock and real server time (tolerated within `±5 min`) |
| `Idempotency` | Resending the same offline event multiple times stores it only once |

---

## 5. Next Module

← [[C2.1 Edge-AI Box & Camera Sizing (300ms Target)]]  |  **Next:** [[C2.3 Audio Alerts & Material-Equipment IoT]] — Add active IP loudspeaker alerts, smart weighbridges, and crane/environmental IoT.


---

<!-- [22/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C3 - Enterprise & Scale/C3.1 WhatsApp Vernacular Voice Ingestion.md -->

# C3.1 WhatsApp Vernacular Voice Ingestion
*1-Week Module · Track C3 · Goal: Turn 2-minute vernacular WhatsApp voice notes into validated billing JSON behind a 1-tap confirm gate*

---

## 1. Introduction

This module lets site supervisors report daily progress with a quick voice note in their own language on WhatsApp — turning messy Hindi, Marathi, or Hinglish speech into validated JSON ready for billing after a 1-tap confirm.

Site supervisors hate typing forms — let them send a **2-minute WhatsApp voice note or photo in their native language**:

`WhatsApp Webhook` → verify **HMAC** → download `.ogg` → **`faster-whisper`** (multilingual speech-to-text) → **LLM Pydantic extraction** (`zone`, `trade`, `work_qty_sqft`, `blockers`, `photo_url`) → **1-tap WhatsApp confirm** before writing to the **RA billing** ledger.

This feeds directly into **Gaurav's Startup** end product by eliminating manual paper progress logs so verified site quantities flow cleanly into contractor RA bills without silent transcription errors.

**Read / clone:** [OpenAI Whisper (`openai/whisper`)](https://github.com/openai/whisper) · [Faster-Whisper (`SYSTRAN/faster-whisper`)](https://github.com/SYSTRAN/faster-whisper)

---

## 2. Quickstart — Jump Straight to What We're Building

Before diving into webhooks and Whisper, preview the exact 1-tap confirmation message your pipeline prints at the end of this week:

```python
from pydantic import BaseModel

class DailyProgress(BaseModel):
    tower: str; floor: int; trade: str; headcount: int; sqft: float; delay_reason: str | None = None

p = DailyProgress(tower="Tower B", floor=4, trade="MASON", headcount=12, sqft=350.0, delay_reason="Cement delayed 1 hour")
print(f"Confirm: {p.tower} Floor {p.floor} | {p.headcount} {p.trade} | {p.sqft:.0f} sq ft | Delay: {p.delay_reason}? Reply YES / EDIT")
```

**Expected output:** `Confirm: Tower B Floor 4 | 12 MASON | 350 sq ft | Delay: Cement delayed 1 hour? Reply YES / EDIT`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Split longer videos across days instead of binge-watching.

### Day 1 (~40 min) — WhatsApp Webhook & HMAC

- [ ] Watch [WhatsApp API with Python: Send & Receive Messages Step-by-Step](https://www.youtube.com/watch?v=3PzAhY5S9hk) (~25 min).
- [ ] Read [WhatsApp API in Python (ChatMitra Guide)](https://chatmitra.com/blog/whatsapp-api-python/) (~15 min: webhook/**HMAC**).
- [ ] Focus on Meta `GET` challenge, `X-Hub-Signature-256` via `hmac.compare_digest`, and returning a fast `200 OK` before async download.
- [ ] Verify the webhook signature and save an `.ogg` voice file.

> **Why it matters:** Meta retries slowly if your webhook stalls — returning `200 OK` immediately and verifying signatures stops both dropped messages and spoofed payloads.

### Day 2 (~45 min) — `faster-whisper` Multilingual

- [ ] Watch [Faster-Whisper Full Guide (4× Faster, int8/VAD)](https://www.youtube.com/watch?v=AprRmGCTVP8) (~20 min).
- [ ] Watch [Faster-Whisper on CPU with Python](https://www.youtube.com/watch?v=xJTFY5t9nQA) & [Transcribe Any Audio Offline — Multilingual](https://www.youtube.com/watch?v=i5BtBra7H4I) (~25 min total).
- [ ] Focus on `int8_float16` (GPU) vs `int8` (CPU), `vad_filter=True`, and `language=None` (auto-detect).
- [ ] Complete **Ex 1**, transcribing a 20 s Hinglish clip.

> **Why it matters:** Auto-detect + VAD lets supervisors switch freely between Hindi, English, and Marathi mid-sentence without background noise turning into garbage text.

**Try it:**

- [ ] Record a 20-second Hindi/English/Hinglish voice note describing fake site progress (*"Tower B, 4th floor, 12 masons finished 350 sq ft plastering, cement delayed 1 hour"*).

> **Solution (Ex 1 (WhatsApp HMAC Webhook + Sample Voice Test Harness)):** [[C3.1 WhatsApp Vernacular Voice Ingestion — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~35 min) — Local LLM Structured Extract

- [ ] Watch [How to Build a Local AI Agent with Python & Ollama](https://www.youtube.com/watch?v=E4l91XKQSgw) (JSON schema output, ≤ 55 min).
- [ ] Focus on **Pydantic v2** JSON (`tower`, `floor`, `trade`, `headcount`, `sqft`, `delay_reason`) + 1-tap confirm gate.
- [ ] Complete **Ex 2**, printing validated JSON.

> **Why it matters:** Making the supervisor tap `YES` catches speech-to-text number errors (like `350` vs `315` sq ft) before bad data ever hits contractor payments.

**Try it:**

- [ ] Run `faster-whisper` (speech-to-text) locally on your LOQ and parse the transcript into strict **Pydantic JSON** (`tower`, `floor`, `trade`, `headcount`, `sqft`, `delay_reason`).

> **Solution (Ex 2 (`faster-whisper` + Ollama Pydantic Extraction Pipeline)):** [[C3.1 WhatsApp Vernacular Voice Ingestion — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Vernacular` | Regional languages like Hindi, Marathi, or mixed Hinglish spoken naturally on Indian sites |
| `WhatsApp Webhook` | Endpoint Meta calls automatically when a supervisor sends a voice note or photo |
| `GET challenge` | One-time verification handshake confirming you own the webhook URL |
| `HMAC` / `X-Hub-Signature-256` | Secret-keyed signature header proving the webhook really came from Meta |
| `hmac.compare_digest` | Safe comparison function blocking timing attacks (never use `==` for signatures) |
| `.ogg` | Compressed audio file format used by WhatsApp voice messages |
| `faster-whisper` / `ASR` | Fast Automatic Speech Recognition engine (4× faster port of OpenAI Whisper) |
| `int8_float16` / `int8` | Reduced-precision model modes using less GPU/CPU memory while keeping accuracy high |
| `VAD` (`vad_filter=True`) | Voice Activity Detection — skips silence so Whisper doesn't invent fake words |
| `LLM` | Large Language Model — AI extracting clean structured fields from messy transcripts |
| `Ollama` | Tool for running open-weight LLMs (e.g., `qwen2.5:7b-instruct`) locally on your PC |
| `Pydantic` | Python library validating that AI output strictly matches required JSON types & ranges |
| `RA billing` | Running Account billing ledger — never written without human `YES` confirmation first |

---

## 5. Next Module

← [[C2.4 Pilot Site BOM & Network Topology]]  |  **Next:** [[C3.2 SAM 2 Metrology & As-Built QA]] — Add SAM 2 + OpenCV metrology for as-planned vs as-built quality checks.


---

<!-- [23/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C3 - Enterprise & Scale/C3.2 SAM 2 Metrology & As-Built QA.md -->

# C3.2 SAM 2 Metrology & As-Built QA
*1-Week Module · Track C3 · Goal: Pair SAM 2 segmentation with camera calibration to verify column plumb & surface area*

---

## 1. Introduction

This module pairs object detection with **SAM 2** pixel-level segmentation to check whether walls and columns match their planned vertical alignment and surface area — while spelling out the exact calibration limits required before trusting photo measurements.

Phase-3 vision pairs **YOLO tracking** with **SAM 2 + OpenCV** for *"as-planned vs as-built"* **QA** (quality assurance) — wall/column/rebar masks, plumb checks, and physical sq ft progress backing the **Realized Value Tracker**.

Single uncalibrated photos cannot yield mm-accurate volumes: require **camera calibration** (intrinsics from Robotics B3), coplanar scale markers, fixed vantage points, and human QA sign-off. Together with the rest of Track C3, this powers the objective progress evidence behind contractor payouts and NCR defect workflows.

**Read / clone:** [Meta SAM 2 (`facebookresearch/sam2`)](https://github.com/facebookresearch/sam2) · [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv)

---

## 2. Quickstart — Jump Straight to What We're Building

See the core tilt + calibrated area math you'll wire into SAM 2 masks this week:

```python
import math
dx, dy, ref_mm, ref_px, area_px = 12, 400, 200.0, 80.0, 180_000
tilt_deg = math.degrees(math.atan2(dx, dy))
area_m2 = area_px * ((ref_mm / 1000.0 / ref_px) ** 2)
print(f"tilt={tilt_deg:.2f}° | area={area_m2:.4f} m² ({area_m2 * 10.7639:.2f} sq ft)")
```

**Expected output:** `tilt=1.72° | area=1.1250 m² (12.11 sq ft)`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Split longer videos across days instead of binge-watching.

### Day 1 (~45 min) — SAM 2 Segmentation

- [ ] Watch [Meta SAM 2 with Ultralytics in Google Colab](https://www.youtube.com/watch?v=WWOsZVOZHP4) (~20 min).
- [ ] Watch [Segment Videos Using SAM 2 + Python](https://www.youtube.com/watch?v=E0dErcGdyhU) (~25 min; opt: [SAM 2.1: How to Fine-Tune for Image Segmentation](https://www.youtube.com/watch?v=QnCGcFHZy9s)).
- [ ] Focus on box/point prompts and `H×W uint8` masks.
- [ ] Complete **Ex 1**, printing the column pixel tilt angle.

> **Why it matters:** Bounding boxes are too rough for tilt or area math — SAM 2 traces the exact concrete edge so you can measure true geometry.

**Try it:**

- [ ] Run the official `sam2` notebook on a construction column/wall photo and extract the vertical edge contour via OpenCV to measure pixel tilt angle relative to image vertical.

> **Solution (Ex 1 (SAM 2 Mask → OpenCV Vertical Tilt & Calibrated Area)):** [[C3.2 SAM 2 Metrology & As-Built QA — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~35 min) — Calibration & Error Margins

- [ ] Watch [OpenCV Python Camera Calibration](https://www.youtube.com/watch?v=H5qbRTikxI4) (intrinsics `K`, `dist`, `cv2.undistort`, ≤ 55 min).
- [ ] Focus on pixel-to-`m²`/`sq ft` conversion after undistortion & tilt correction.
- [ ] Complete **Ex 2** finalizing your QA tolerance spec.

> **Why it matters:** Without lens undistortion and a coplanar scale target, a straight column can look bent and area math can drift by ~20% — destroying engineer trust.

**Try it:**

- [ ] Document the exact **calibration & error-margin constraints** required before any builder can rely on vision **metrology** (image-based measurement) for structural **QA** sign-off.

> **Solution (Ex 2 (Calibration & Structural QA Error-Margin Spec)):** [[C3.2 SAM 2 Metrology & As-Built QA — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `SAM 2` | Segment Anything Model 2 — Meta AI tracing exact pixel outlines around objects |
| `Metrology` | Measuring real-world angles, lengths, and areas from images or sensors |
| `As-planned vs as-built` | Comparing finished site work against the original architectural drawings |
| `QA` | Quality Assurance — verifying work meets structural, visual, and area standards |
| `Plumb check` | Checking if a vertical column or wall stands straight up (`0°` tilt) |
| `Realized Value Tracker` | Dashboard metric tying verified physical progress (`sq ft`) to contractor payouts |
| `Camera calibration` (`K, dist`) | Measuring lens focal properties (`K`) and distortion (`dist`) via checkerboard shots |
| `cv2.undistort` | OpenCV step removing curved "fisheye" barrel distortion from wide lenses |
| `Coplanar scale marker` (`ArUco`) | Flat printed square of known size (e.g., `200×200 mm`) on the same wall plane |
| `H×W uint8 mask` | Binary pixel grid (`Height × Width`, values `0` or `255`) showing an object's exact shape |
| `Contour / fitLine` | Outer edge pixels of a mask / best-fit straight line used to compute tilt angle |
| `Reprojection error` (`px`) | Calibration accuracy check — under `0.5 px` means lens correction is tight |
| `NCR` | Non-Conformance Report — formal defect ticket filed when work falls outside tolerance |
| `Total station` | Survey-grade laser instrument required for final mm-level structural sign-off |
| `Monocular RGB` | Single ordinary color camera (no depth/LiDAR sensor) |

---

## 5. Next Module

← [[C3.1 WhatsApp Vernacular Voice Ingestion]]  |  **Next:** [[C3.3 BIM Pin-Drop NCR, RFI & CXO Rollup]] — Pin quality defects onto drawings/BIM and roll metrics up to a multi-site CXO dashboard.


---

<!-- [24/32] Full Stack Developer Roadmap/Track D - Lean CS & Bridge/SQL Performance & Indexing.md -->

# SQL Performance & Indexing
*1-Week Module · Track D · Goal: Turn slow Seq Scans into fast composite Index Scans proven by EXPLAIN ANALYZE*

---

## 1. Introduction

Keep **SCARF** and **Gaurav's Startup** (50 sites, millions of events) snappy by matching PostgreSQL indexes to the exact filters your queries run:

- **Equality → Range → Sort:** `INDEX (site_id, timestamp DESC)` beats separate single-column indexes.
- Always measure with `EXPLAIN ANALYZE` before guessing — watch for **Seq Scan** and **N+1 ORM queries**.

This module turns raw schema design into production database speed so executive rollups and daily site headcount queries stay instant even as row counts pass tens of millions.

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/)

---

## 2. Quickstart — Jump Straight to What We're Building

The single composite index pattern that keeps 50-site daily headcount queries fast without locking writes:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS ix_gate_events_site_time_desc
    ON gate_events (site_id, event_time DESC) INCLUDE (status);
```

**Expected output:** `EXPLAIN (ANALYZE, BUFFERS)` plan switches from `Seq Scan` → `Index-Only Scan` with dramatically fewer buffer reads.

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Long one-shot courses are explicitly sliced into focused `≤ 45 min` parts.

### Day 1 (~40 min) — B-Trees, Composite Order & Txns

- [ ] Watch [Relational Database Design — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=26ls5lNiijk) — *Part 1: indexing / B-Tree (sorted tree index)* (~25 min).
- [ ] Watch [Relational DBMS Course (Transactions & Normalization)](https://www.youtube.com/watch?v=NdeeSEknp58) — *Part 1* (~15 min).
- [ ] Follow the **Equality → Range → Sort** column rule and skip standalone low-cardinality indexes (like `status` alone).
- [ ] Seed 50k synthetic `gate_events` (**Ex 1**).

> **Why it matters:** Putting the range column (`event_time`) *before* the equality column (`site_id`) forces Postgres to scan far more index entries than necessary.

**Try it:**

- [ ] Seed **50,000 synthetic `gate_events`** into PostgreSQL for Gaurav's Startup MVP.

> **Solution (Ex 1 (50k-Row Seed SQL)):** [[SQL Performance & Indexing — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — `EXPLAIN ANALYZE` Plans (Part 1)

- [ ] Watch [PostgreSQL 5h One-Shot](https://www.youtube.com/watch?v=yP1VT0qDLmI) — *Part 1: query planner & indexes* (~35 min; cap ≤ 55 min — resume Part 2 in later review weeks if needed).
- [ ] Read `Seq Scan` (full table scan), `Buffers` (pages read), `rows`, and `Execution Time`.
- [ ] Measure and log your before/after millisecond drop (**Ex 2**).

> **Why it matters:** Guessing at indexes bloats write speed; `EXPLAIN ANALYZE` proves which exact index actually speeds up your query.

**Try it:**

- [ ] Run `EXPLAIN ANALYZE` (real query timing + plan) on your daily headcount query *before* and *after* adding `(site_id, event_time DESC)` — record the millisecond drop!

> **Solution (Ex 2 (Before / After `EXPLAIN ANALYZE`)):** [[SQL Performance & Indexing — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `B-Tree` | Balanced search tree — Postgres's default sorted index structure |
| `composite index` | Single index spanning multiple columns in order `(site_id, event_time DESC)` |
| `cardinality` | Number of distinct values (a 2-value `GREEN`/`RED` column rarely helps alone) |
| `EXPLAIN ANALYZE` | Runs a SQL query and prints its real plan, rows read, and millisecond time |
| `BUFFERS` | Option showing how many disk/memory pages the query touched |
| `Seq Scan` | Sequential Scan — reads every row in the whole table (slow at scale) |
| `Index Scan` | Uses the B-Tree index to jump straight to matching rows |
| `Index-Only Scan` | Answers the query purely from the index using `INCLUDE (...)` without reading table rows |
| `N+1 ORM query` | Performance bug issuing 1 extra DB query per row inside a Python loop |
| `BIGSERIAL` | Auto-incrementing 64-bit integer primary key |
| `TIMESTAMPTZ` | Timezone-aware timestamp stored in UTC |
| `ANALYZE` | Updates table statistics so Postgres's query planner picks the best index |
| `CONCURRENTLY` | Builds an index online without locking writes on a live table |
| `autocommit_block()` | Alembic helper required because `CREATE INDEX CONCURRENTLY` cannot run inside a transaction |
| `DBMS` / `Txns` | Database Management System / Transactions (all-or-nothing DB updates) |
| `ORM` | Object-Relational Mapper (like SQLAlchemy) |

---

## 5. Next Module

← [[C3.4 DPDP Privacy, Aadhaar & Fintech Rails]]  |  **Next:** [[System Design (Scale & Reliability)]] — Scale from clean queries to resilient queues, outboxes, and multi-site load estimates.


---

<!-- [25/32] Full Stack Developer Roadmap/Track D - Lean CS & Bridge/System Design (Scale & Reliability).md -->

# System Design (Scale & Reliability)
*1-Week Module · Track D · Goal: Size a 50-site load estimate and design a resilient presigned-URL + outbox pipeline*

---

## 1. Introduction

Pair [Designed to Scale](https://designed-to-scale.vercel.app/) with real bottlenecks inside both startups so every scaling choice stays grounded in actual traffic numbers instead of hype:

- **Stateless API scaling:** `docker compose up --scale backend=3`
- **Transactional Outbox + Retries:** survives ERP/NBFC downtime without losing billing events
- **Queues & Backpressure:** keep heavy YOLO/SAM 2 video off FastAPI request threads

This module connects your database indexing skills to real multi-site reliability so neither bursty 9 AM gate scans nor downstream ERP outages drop a single billing event.

**Read / clone:** [Designed to Scale](https://designed-to-scale.vercel.app/) · [Google L7 Engineering Lessons (from Routine.canvas)](https://fanout.sh/ai/lessons/math-fundamentals-derivation-rules)

---

## 2. Quickstart — Jump Straight to What We're Building

Do a 2-second back-of-the-envelope load check for 50 sites × 1,000 workers before drawing a single architecture box:

```python
workers, burst_x, crop_kb = 50_000, 10, 200
avg_rps = workers / 3600
print(f"avg={avg_rps:.1f} RPS | burst={avg_rps*burst_x:.0f} RPS | snapshots={3750*crop_kb/1024:.0f} MB/day")
```

**Expected output:** `avg=13.9 RPS | burst=139 RPS | snapshots=732 MB/day`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Multi-hour courses are sliced into short, focused parts.

### Day 1 (~40 min) — Distributed Building Blocks

- [ ] Watch [System Design for Beginners — freeCodeCamp](https://www.youtube.com/watch?v=m8Icp_Cid5o) — *Part 1: LB (load balancer), cache, replication & queues* (~25 min).
- [ ] Watch [APIs, Databases, Caching, CDNs & Load Balancing](https://www.youtube.com/watch?v=C842vFY5kRo) (~15 min).
- [ ] Practice back-of-the-envelope math and async vs sync HTTP tradeoffs.
- [ ] Complete the 50-site load estimate (**Ex 1**).

> **Why it matters:** A 2-minute RPS and storage calculation stops you from wasting weeks setting up Kubernetes or Kafka when one indexed Postgres box has 10× headroom.

**Try it:**

- [ ] Sketch a 50-site, 50,000-worker load estimate for Gaurav's Startup: peak 8:30–9:30 AM check-in RPS (requests per second), snapshot JPEG storage per day, and DB rows/month.

> **Solution (Ex 1 (50-Site, 50k-Worker Estimate)):** [[System Design (Scale & Reliability) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — Outbox & AI Pipelines

- [ ] Watch [Design Software Systems Like a Senior Engineer](https://www.youtube.com/watch?v=soTfFFIQQ8U) (~20 min).
- [ ] Watch [High-Level System Design by Coding YouTube](https://www.youtube.com/watch?v=FiXOaYnW64w) (uploads, ~15 min).
- [ ] Watch [AI System Design — 5h Marathon](https://www.youtube.com/watch?v=80R4SksuKzg) — *Part 1: batching* (~10 min; cap ≤ 55 min) and skim [Designed to Scale](https://designed-to-scale.vercel.app/).
- [ ] Architect presigned URLs (direct S3/R2 uploads) + transactional outbox (**Ex 2**).

> **Why it matters:** Direct presigned uploads keep gigabytes of violation JPEGs off FastAPI RAM, and the outbox guarantees an ERP outage never loses a payout event.

**Try it:**

- [ ] Pick one bottleneck in that sketch (e.g., bursty 9 AM gate scans or video snapshot uploads) and design the simplest fix (batch ingestion, object storage presigned URLs (short-lived direct upload links), Redis/worker queue).

> **Solution (Ex 2 (Presigned URLs + Transactional Outbox)):** [[System Design (Scale & Reliability) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `stateless API` | API storing no session state in RAM so extra copies scale effortlessly |
| `LB` / `Load Balancer` | Spreads incoming user requests across multiple backend servers |
| `CDN` | Content Delivery Network — caches static assets/images close to users |
| `RPS` | Requests Per Second — measure of incoming traffic load |
| `micro-burst` | Short traffic spike (e.g., 5 buses unloading workers at 8:55 AM) |
| `PgBouncer` | Connection pooler keeping hundreds of requests from exhausting Postgres connections |
| `S3` / `R2` (`object storage`) | Cheap cloud file storage for JPEGs/videos (never store blobs in Postgres) |
| `Presigned URL` | Short-lived upload link letting cameras upload directly to S3/R2, bypassing FastAPI |
| `TTL` | Time To Live — expiry countdown (`60s TTL` means the link dies after 1 minute) |
| `backpressure` | Throttling or queuing work so slow video AI doesn't freeze fast API routes |
| `ACID` | Database guarantee that a transaction commits completely or rolls back cleanly |
| `Transactional Outbox` | Saving a data row + webhook event in *one* DB transaction so retries survive outages |
| `FOR UPDATE SKIP LOCKED` | SQL pattern letting multiple workers claim queued rows without duplicating work |
| `idempotency_key` | Unique ID ensuring retries (`ON CONFLICT DO NOTHING`) never double-count |
| `exponential backoff` | Increasing retry waits (`2s, 10s, 60s`) so recovering servers aren't flooded |
| `dead-letter` | Quarantine state after max retries (8 tries) so humans can inspect failed webhooks |
| `HMAC` | Secret-key signature proving webhook payloads were not tampered with |
| `ERP` / `NBFC` | Enterprise accounting system (SAP/Oracle) / lending institution |
| `K8s` / `Kafka` | Kubernetes / distributed event stream (overkill at 50-site scale) |
| `YOLO` / `SAM 2` | Real-time object detector / heavy segmentation AI model |
| `Redis` | Fast in-memory key-value store often used for caches or lightweight job queues |

---

## 5. Next Module

← [[SQL Performance & Indexing]]  |  **Next:** [[DSA Interview Track (Lean)]] — Keep algorithmic sharpness high with 2–3 targeted problems per week.


---

<!-- [26/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C2 - Post-MVP Hardware/C2.3 Audio Alerts & Material-Equipment IoT.md -->

# C2.3 Audio Alerts & Material-Equipment IoT

*1-Week Module · Track C (C2 Post-MVP Hardware) · Goal: Add swappable voice-alert deterrence and a unified MQTT telemetry schema for dust, noise, crane loads, and weighbridges.*

## 1. Introduction

This module adds active site deterrence (loudspeakers that call out safety violations in local languages) plus connected sensor feeds for concrete/steel deliveries, dust, noise, and tower cranes.

Active deterrence + material integrity layer from the Glodon benchmark:

- **IP Loudspeakers:** **LAN / SIP / HTTP** trigger from the Edge AI box — plays **Hindi / Marathi / English** alerts on **PPE**/zone violations.
- **Smart Weighbridges + LPR:** Truck number plate + gross/tare concrete/steel weights reconciled against **BOQ** (Bill of Quantities).
- **Crane Black Boxes & Env Sensors:** Hook load, wind, swing radius, **PM2.5/PM10**, and **dB** noise over **MQTT / Modbus**.

**How this builds Con-Fin-Ops:** Material weighbridge weights (`net_kg`) and crane/environmental compliance extend your Con-Fin-Ops wedge beyond labor man-days into **material leakage prevention** and full BOQ verification.

---

## 2. Quickstart — Jump Straight to What We're Building

Toggle between silent CI logs, laptop audio, and a live PoE horn speaker using one environment variable:

```bash
ALERT_MODE=muted python -c "from vision.alerts import build_alert_adapter; build_alert_adapter().trigger('site_mumbai_01', 'crane_drop_01', 'NO_HELMET')"
```

**Expected output:** `[ALERT:MUTED] site=site_mumbai_01 zone=crane_drop_01 type=NO_HELMET` (swap `ALERT_MODE=speaker` in production to fire the PoE horn on VLAN 30).

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — ESP32 Relays & Sensors

- [ ] Watch [Getting Started with ESP32 — Step-by-Step](https://www.youtube.com/watch?v=tc3Qnf79Ny8) (~20 min).
- [ ] Watch [MicroPython on ESP32 Getting Started](https://www.youtube.com/watch?v=qoogOzSM0cM) (~20 min).
- [ ] Focus on **optocoupled relays** and **UART/ADC** dust & noise telemetry.
- [ ] Complete **Ex 1**, wiring `AlertTriggerAdapter` into **C1.2**.

> **Why it matters:** Putting audio triggers behind a clean adapter lets you test silently in CI, play laptop audio during demos, and drive real PoE horns in production with one env var.

**Try it:**

- [ ] Replace your C1.2 local audio alert log with a clean `AlertTriggerAdapter` interface (swappable driver supporting `LocalSound`, `WebhookSpeaker`, and `Muted`).

> **Solution (Ex 1 (`AlertTriggerAdapter` Interface + Factory)):** [[C2.3 Audio Alerts & Material-Equipment IoT — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~35 min) — Weighbridge LPR & MQTT

- [ ] Watch [Real-Time Object Counting with YOLO & Supervision](https://www.youtube.com/watch?v=-K_e8XtZ3GU) (first ~20 min: line triggers).
- [ ] Watch [OpenCV Full Course — freeCodeCamp](https://www.youtube.com/watch?v=oXlwWbU8l2o) (first ~15 min: **ROI** crops).
- [ ] Focus on single plate snapshots at the gate line and the `site/{site_id}/sensor/{type}` hierarchy.
- [ ] Complete **Ex 2** topic table, **QoS**, and Postgres sink SQL.

> **Why it matters:** Standardizing MQTT topics early means dust sensors, crane overload boxes, and weighbridges all flow into one indexed Postgres table without custom backends.

**Try it:**

- [ ] Sketch a lightweight **MQTT** (sensor messaging protocol) topic schema for dust, noise, and crane-load telemetry (`site/{site_id}/sensor/{type}`) so future **IoT** feeds slot straight into FastAPI + Postgres.

> **Solution (Ex 2 (MQTT Topic Schema, Payloads & Postgres Table)):** [[C2.3 Audio Alerts & Material-Equipment IoT — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~15 min) — Light Review & Ship Check

- [ ] Confirm `iot_telemetry` migrates cleanly and `ALERT_MODE=muted` / `local` / `speaker` switches cleanly with zero code edits in **C1.2**.

> **Why it matters:** Clean adapter boundaries keep IoT and audio hardware optional during software-first pilots while staying plug-and-play when a builder adds sensors.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `IoT` | Internet of Things — physical site sensors, speakers, and machines sending live telemetry |
| `IP Loudspeaker` | Networked horn speaker triggered over Ethernet (instead of old analog wiring) |
| `LAN / SIP / HTTP` | Local Area Network / IP audio call protocol / simple web POST request |
| `PPE` | Personal Protective Equipment — hard hats, reflective vests, etc. |
| `LPR` | License Plate Recognition — camera AI reading incoming truck number plates |
| `Gross / Tare / Net` | Loaded truck weight / empty truck weight / actual material delivered (`Gross − Tare`) |
| `BOQ` | Bill of Quantities — contracted target quantities and unit rates for a project |
| `PM2.5 / PM10` | Fine and coarse airborne dust metrics required for environmental compliance |
| `dB` (`dBA`) | Decibels — unit measuring site noise levels |
| `MQTT` | Lightweight publish/subscribe messaging protocol built for IoT sensor streams |
| `Modbus` | Standard wired industrial protocol used by crane black boxes and weighbridges |
| `QoS` (`0` / `1`) | MQTT Quality of Service: `0` = fire-and-forget, `1` = guaranteed at-least-once delivery |
| `Retain` | MQTT flag caching the latest reading so newly opened dashboards see data immediately |
| `ESP32 / MicroPython` | Low-cost Wi-Fi microcontroller / beginner-friendly Python runtime running on it |
| `Optocoupled relay` | Electrically isolated switch letting a tiny chip safely trigger loud horns or lights |
| `UART / ADC` | Serial data pins / Analog-to-Digital Converter for reading dust and noise sensors |
| `ROI` | Region of Interest — cropped box of a video frame (such as a truck's license plate) |
| `VLAN` | Virtual Local Area Network — isolated subnet keeping speakers/IoT separated (e.g., VLAN 30) |

---

## 5. Next Module

← [[C2.2 Gate Hardware, PDAs & Smart Helmet QR]]  |  **Next:** [[C2.4 Pilot Site BOM & Network Topology]] — Combine every component into a VLAN-isolated pilot site BOM and network topology.


---

<!-- [27/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C2 - Post-MVP Hardware/C2.4 Pilot Site BOM & Network Topology.md -->

# C2.4 Pilot Site BOM & Network Topology

*1-Week Module · Track C (C2 Post-MVP Hardware) · Goal: Package the full hardware stack into a priced ₹1,09,150 pilot BOM and a zero-inbound-port VLAN blueprint for builder IT sign-off.*

## 1. Introduction

This module pulls every piece of hardware into one priced shopping list (**BOM**) and a secure, isolated network blueprint you can hand straight to a builder's IT head.

At pilot sites, networking, lightning/dust, power cuts, and firewalling kill deployments faster than **ML** (machine learning) accuracy:

```
[Site LAN — Isolated VLANs]
  VLAN 10 (Cameras / Edge Box)  ──►  Edge AI Box (Local YOLO + Buffer)
  VLAN 20 (Gates / PDAs / LED)  ──►  Gateway Firewall (Egress TLS 443 ONLY!)
  VLAN 30 (IoT / Speakers)                   │
                                             ▼  (Outbound WireGuard/HTTPS)
                                 [Cloud Backend + Postgres + Dashboard]
```

**Never expose RTSP (`554`) or turnstile admin ports publicly** — use outbound-only encrypted tunnels.

**How this builds Con-Fin-Ops:** This module is your commercial deployment package — giving a Tier-1 developer's IT head and CFO the exact BOM cost (`₹1,09,150` incl. GST), monthly cellular budget (`<15 GB/mo`), and firewall sign-off needed to approve a live pilot feeding Con-Fin-Ops billing.

---

## 2. Quickstart — Jump Straight to What We're Building

Verify the 3 numbers every builder IT head and CFO asks for first — WAN bandwidth, pilot total, and zero inbound ports:

```bash
python -c "lan_mb_hr=4.0*3600/8; wan_mb_hr=2.5; print(f'LAN={lan_mb_hr:.0f} MB/hr/cam | WAN={wan_mb_hr:.1f}-7.5 MB/hr/cam | Pilot BOM=INR 1,09,150 incl. GST | Inbound ports=0')"
```

**Expected output:** `LAN=1800 MB/hr/cam | WAN=2.5-7.5 MB/hr/cam | Pilot BOM=INR 1,09,150 incl. GST | Inbound ports=0`

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Zero-Trust Reverse Proxy

- [ ] Watch [Full NGINX Tutorial — Docker, Reverse Proxy & Load Balancing](https://www.youtube.com/watch?v=q8OleYuqntY) (first ~25 min: proxy/**TLS**).
- [ ] Watch [NGINX Proxy Manager & Docker Install Guide](https://www.youtube.com/watch?v=LPQMCBQSTMw) (~15 min).
- [ ] Focus on isolating **VLAN 10/20/30** and outbound-only **HTTPS/WireGuard**.
- [ ] Build the firewall table allowing Edge Box → Cloud while blocking inbound `554`.

> **Why it matters:** Corporate IT teams reject vendors who ask for open inbound camera ports — outbound-only WireGuard passes security review fast.

#### Day 2 (~35 min) — BOM & Bandwidth Sheet

- [ ] Watch [APIs, Databases, Caching, CDNs & Load Balancing — freeCodeCamp](https://www.youtube.com/watch?v=C842vFY5kRo) (first ~20 min).
- [ ] Draft your **BOM** & IT checklist (~15 min), focusing on **GST**, surge/**UPS**/**Cat6** pricing, and **LAN vs WAN** bandwidth.
- [ ] Complete **Ex 1** costed BOM & **Ex 2** IT sign-off sheet.

> **Why it matters:** Processing video on the local LAN cuts monthly 4G/5G bills from hundreds of gigabytes down to just a few gigabytes of snapshots and JSON.

**Try it:**

- [ ] Build a clean pilot **Bill of Materials (BOM)** spreadsheet covering a 1-gate, 2-camera test deployment: cameras, **PoE** (Power over Ethernet) switch, Edge AI box, **UPS** (battery backup), **IP65** box, Cat6 cabling, IP speaker, 4G/5G failover router, and **QR** helmet tags.

> **Solution (Ex 1 (1-Gate, 2-Camera Pilot BOM — Verified Math, INR)):** [[C2.4 Pilot Site BOM & Network Topology — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] Write a 1-page **Site IT & Firewall Checklist** you can hand straight to a Tier-1 developer's IT head (outbound ports, **VPN**, bandwidth estimate `MB/hr` per camera).

> **Solution (Ex 2 (Site IT & Firewall Handover Checklist)):** [[C2.4 Pilot Site BOM & Network Topology — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~15 min) — Light Review & Ship Check

- [ ] Export Ex 1 (BOM) and Ex 2 (IT & Firewall Checklist) as a single PDF packet ready to hand to your pilot site's project director and IT lead.

> **Why it matters:** Arriving with a priced, IT-approved packet turns pilot conversations from "send us specs" into "when can you install?"

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `BOM` | Bill of Materials — itemized hardware shopping list, quantities, and total cost |
| `LAN / WAN` | Local Area Network (inside the site cabin) vs Wide Area Network (4G/5G internet uplink) |
| `VLAN` (`802.1Q`) | Virtual Local Area Network — splits one switch into isolated virtual networks (10/20/30/99) |
| `Egress` / `Inbound` | Outgoing traffic leaving the site vs incoming traffic trying to enter from the public internet |
| `RTSP (554)` | Raw IP camera video stream port — **never** expose directly to the public internet |
| `TLS 443` | Encrypted HTTPS port used for safe outbound cloud syncing |
| `WireGuard` / `VPN` | Fast, modern encrypted tunnel linking the site box privately to your cloud backend |
| `PoE / PoE+` | Power over Ethernet — switch supplying electricity and data over one Cat6 cable |
| `UPS` (`1 kVA`) | Uninterruptible Power Supply — battery keeping cameras/edge box running during power cuts |
| `IP65 / IP66` | Weatherproof ratings protecting electronics from construction dust and rain |
| `Cat6 / RJ45` | Outdoor Ethernet cable / standard plug connector |
| `GST` | Goods & Services Tax — 18% Indian B2B tax (typically claimable by the buyer) |
| `Dual-SIM failover` | 4G/5G router holding two telecom SIMs to swap automatically if one network drops |
| `NTP` (`UDP 123`) | Network Time Protocol — keeps all cameras and gate timestamps synced accurately |
| `UPnP / P2P cloud` | Consumer camera auto-forwarding shortcuts — disable them to avoid security leaks |
| `Static DHCP reservation` | Router rule always giving the same local IP address to each camera/device |
| `CDN` | Content Delivery Network — distributed servers caching static assets (covered in Day 2 video) |

---

## 5. Next Module

← [[C2.3 Audio Alerts & Material-Equipment IoT]]  |  **Next:** [[C3.1 WhatsApp Vernacular Voice Ingestion]] — Layer enterprise ingestion and scale features on top of your proven pilot.


---

<!-- [28/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C3 - Enterprise & Scale/C3.3 BIM Pin-Drop NCR, RFI & CXO Rollup.md -->

# C3.3 BIM Pin-Drop NCR, RFI & CXO Rollup
*1-Week Module · Track C3 · Goal: Pin NCR/RFI defects on 2D plans (or 3D BIM) and roll sites into a CPI score*

---

## 1. Introduction

This module lets site engineers drop clickable defect and question pins directly onto floor plans (or 3D models) and rolls every site's safety, attendance, and billing accuracy up into one executive **CXO** portfolio score.

Let engineers **pin NCRs, RFIs, and defects onto 2D floor plans / 3D BIM models**, rolling into a **Multi-Site CXO Dashboard** with **Contractor Performance Index (CPI)**, **SPI (`> 1.0`)**, and **RERA delay exposure**. Start with **2D PNG/SVG pin-drops** (`x_pct, y_pct, floor_id, defect_type, photo, status`) before heavy 3D **IFC/Revit** viewers.

This turns every field observation from C3.1 and C3.2 into an executive-ready command view that unlocks same-day NBFC financing for top-scoring subcontractors.

---

## 2. Quickstart — Jump Straight to What We're Building

Test the exact Contractor Performance Index (CPI) scoring formula that rolls up across 20+ sites:

```python
cpi = lambda s, a, j: round(0.40 * s + 0.30 * a + 0.30 * j, 1)
print(f"Tier-1: {cpi(92, 95, 98)} | Watchlist: {cpi(74, 82, 86)} | Hold: {cpi(48, 65, 58)}")
```

**Expected output:** `Tier-1: 94.7 | Watchlist: 80.0 | Hold: 56.1`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Split longer videos across days instead of binge-watching.

### Day 1 (~45 min) — 2D/3D Pin-Drop UI

- [ ] Watch [React Three Fiber Crash Course for Beginners](https://www.youtube.com/watch?v=jKy2Rm7EVOk) (~25 min; alt: [React Three Fiber Basics](https://www.youtube.com/watch?v=vTfMjI4rVSI)).
- [ ] Watch [Learn Three.js from Scratch](https://www.youtube.com/watch?v=YK1Sw_hnm58) (~20 min: camera/light).
- [ ] Focus on normalized `(x_pct, y_pct)` 2D pins & **R3F** raycast `point` 3D pins.
- [ ] Complete **Ex 1**, dropping `NCR` / `RFI` / `CLOSED` pins.

> **Why it matters:** Storing pins as `0.0–1.0` percentages means the exact same marker lines up on a site engineer's phone and a boardroom projector.

**Try it:**

- [ ] Build a clean 2D floor-plan pin-drop prototype in React: click anywhere on an SVG/image plan → drop a color-coded marker (**`NCR`** red defect / **`RFI`** amber question / `Closed` green) stored with normalized `(x, y)` coordinates in Postgres!

> **Solution (Ex 1 (2D Floor-Plan Pin-Drop + Optional R3F 3D Pin Component)):** [[C3.3 BIM Pin-Drop NCR, RFI & CXO Rollup — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~35 min) — CXO Rollup & CPI

- [ ] Watch [System Design Concepts Course — freeCodeCamp](https://www.youtube.com/watch?v=F2FmTdLtb_4) — *Part 1: caching, materialized views & read scaling* (~25 min; cap ≤ 55 min).
- [ ] Design the KPI formula (~10 min), focusing on `<200 ms` 20+ site views & transparent **CPI** (Contractor Performance Index).
- [ ] Complete **Ex 2** with verified CPI tiers.

> **Why it matters:** A single transparent 0–100 score lets leadership immediately spot which subcontractors qualify for fast financing and which need payout holds.

**Try it:**

- [ ] Write the formula for a basic **Contractor Performance Index** combining *Safety Score (**MTTR** + **PPE %**)*, *Attendance Reliability*, and *Verified vs Claimed **JMS** (paper claim) accuracy*.

> **Solution (Ex 2 (Contractor Performance Index Formula & Worked Examples)):** [[C3.3 BIM Pin-Drop NCR, RFI & CXO Rollup — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `BIM` | Building Information Modeling — digital 3D model of a building's structure and systems |
| `NCR` | Non-Conformance Report — formal defect ticket for work that failed quality checks |
| `RFI` | Request For Information — formal question asking architects/engineers to clarify drawings |
| `CXO` | Top executives (CEO, COO, CFO) viewing rollups across 20+ construction sites at once |
| `CPI` | Contractor Performance Index — 0–100 score weighting safety, attendance, and billing honesty |
| `SPI` (`> 1.0`) | Schedule Performance Index — above `1.0` means ahead of schedule; below `1.0` means late |
| `RERA delay exposure` | Penalty/regulatory risk under India's Real Estate Regulation Act for late handovers |
| `PNG / SVG` | Flat image / scalable vector formats used for fast, lightweight 2D floor plans |
| `x_pct, y_pct` | Normalized coordinates (`0.0–1.0`) so pins stay in the exact right spot on phone or LED wall |
| `IFC / Revit` | Heavy standard file formats used by architects for 3D BIM software |
| `R3F` / `Three.js` | React Three Fiber / JavaScript library for interactive 3D scenes in the browser |
| `Raycast point` | Exact 3D `[x, y, z]` coordinate where a user's click hits a floor slab or wall |
| `Materialized view` | Pre-computed SQL snapshot table keeping 20+ site executive views under `<200 ms` |
| `MTTR / PPE % / JMS` | Mean Time To Resolve / safety-gear compliance % / Joint Measurement Sheet claim accuracy |

---

## 5. Next Module

← [[C3.2 SAM 2 Metrology & As-Built QA]]  |  **Next:** [[C3.4 DPDP Privacy, Aadhaar & Fintech Rails]] — Harden India DPDP privacy, Aadhaar tokenization, insurance, and NBFC rails before live money.


---

<!-- [29/32] Full Stack Developer Roadmap/Track C - Gaurav's Startup/C3 - Enterprise & Scale/C3.4 DPDP Privacy, Aadhaar & Fintech Rails.md -->

# C3.4 DPDP Privacy, Aadhaar & Fintech Rails
*1-Week Module · Track C3 · Goal: Lock down DPDP privacy, tokenized KYC, and integer-paise escrow rails before live payouts*

---

## 1. Introduction

This module designs privacy, data-minimization, and regulated payment rails **before** your startup ever touches real worker IDs, face templates, insurance policies, or payout money.

Treat **legal & privacy compliance as architecture** before handling real **Aadhaar**, **PF**, facial templates, **Acko** insurance, or **NBFC** payouts:

- **Zero Raw Aadhaar / Biometrics:** Never store plaintext Aadhaar or raw fingerprints — store only masked/tokenized **KYC** provider status (`kyc_verified`, `provider_ref_id`, optional last-4).
- **India DPDP Act:** Vernacular consent, purpose limitation (safety/attendance only), minimization, retention limits, and erasure workflows.
- **ERP & Fintech Rails:** Signed webhooks to **SAP / Oracle**, reconciliation logs for **NBFC financing** & **Acko OPD/accidental insurance** (`escrow` + `1%` fee model — obtain legal/licensing sign-off before touching customer funds).

This is the production safety gate that makes Gaurav's Startup audit-ready for enterprise builders and RBI-licensed financial partners.

**Read / clone:** [OWASP Cryptographic & Secrets Guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Preview the exact integer-paise escrow fee math (`100 bps = 1.00%` on a ₹5,00,000 RA bill) with zero floating-point drift:

```python
gross_paise, fee_bps = 50_000_000, 100  # ₹5,00,000.00 @ 1.00%
fee_paise = (gross_paise * fee_bps) // 10_000
print(f"gross=₹{gross_paise/100:,.2f} | fee=₹{fee_paise/100:,.2f} | net=₹{(gross_paise-fee_paise)/100:,.2f}")
```

**Expected output:** `gross=₹500,000.00 | fee=₹5,000.00 | net=₹495,000.00`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Split longer videos across days instead of binge-watching.

### Day 1 (~45 min) — Threat Modeling & Secrets

- [ ] Read [OWASP Cryptographic & Secrets Guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) (~10 min).
- [ ] Watch [OWASP Top 10 (2025)](https://www.youtube.com/watch?v=Jzr0Jdnq_EI) (~20 min).
- [ ] Watch [Cybersecurity for Back End Developers — Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=aFfeYlz90vw) — *Part 1: **STRIDE** & hashing* (~15 min; cap ≤ 55 min).
- [ ] Focus on **KYC** token isolation and **PII** (personal data) log redaction.
- [ ] Complete **Ex 1**, proving zero raw Aadhaar/PAN/face blobs exist.

> **Why it matters:** If a raw Aadhaar number or face image never enters your core database or logs, a server breach cannot leak sensitive biometric identities.

**Try it:**

- [ ] Audit your MVP `workers` table: confirm **no plaintext Aadhaar number, PAN, or raw face image** (protected **PII**) ever leaves the edge/**KYC** boundary or lands in application logs!

> **Solution (Ex 1 (Tokenized Schema + Automated PII Audit Script)):** [[C3.4 DPDP Privacy, Aadhaar & Fintech Rails — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~40 min) — RLS, DPDP & Escrow Ledger

- [ ] Watch [PostgreSQL Row-Level Security (RLS) Deep Dive](https://www.youtube.com/watch?v=PdEutzhsrws) (~20 min).
- [ ] Watch [Secure Coding Best Practices — OWASP](https://www.youtube.com/watch?v=8m1N2t-WANc) (~20 min).
- [ ] Focus on vernacular consent, retention/erasure, and the integer-paise `1%` fee escrow ledger.
- [ ] Complete **Ex 2** Data Flow diagram & escrow SQL.

> **Why it matters:** Separating personal identity into an isolated vault makes DPDP audits and RBI-partner onboarding dramatically simpler when live money flows.

**Try it:**

- [ ] Draft a 1-page **Data Flow & Consent Diagram** separating **PII** (isolated encrypted vault) from analytics/dashboard telemetry (tokenized worker IDs).

> **Solution (Ex 2 (DPDP Data Flow Diagram + NBFC Escrow Ledger Schema)):** [[C3.4 DPDP Privacy, Aadhaar & Fintech Rails — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `DPDP Act` | India's Digital Personal Data Protection Act — law governing consent, privacy, and deletion |
| `Aadhaar / PAN` | Indian national identity number / tax ID (never store plaintext values in app DBs or logs) |
| `UIDAI` | Unique Identification Authority of India — agency regulating Aadhaar storage and masking |
| `PF` | Provident Fund — statutory worker retirement savings / compliance record |
| `KYC` / `Tokenization` | Identity check / swapping sensitive IDs for an opaque reference (`provider_ref_id`) |
| `PII` | Personally Identifiable Information — sensitive data that can identify a real person |
| `Vernacular consent` | Explaining data use clearly in Hindi/Marathi/English before recording worker permission |
| `Purpose limitation` | Rule forbidding using safety/attendance data for unrelated tracking or resale |
| `Retention / Erasure` | Auto-deleting old snapshots on schedule (e.g., 90–180 days) and honoring delete requests |
| `ERP` (`SAP / Oracle`) | Enterprise Resource Planning — builder's core accounting system |
| `NBFC` | Non-Banking Financial Company — regulated lender funding fast subcontractor payouts |
| `OPD insurance` | Outpatient Department health cover (e.g., Acko doctor visits + accidental worker cover) |
| `Escrow` / `bps` | Protected settlement account; `bps` = basis points (`100 bps = 1.00%` fee) |
| `RBI-licensed` | Regulated by the Reserve Bank of India — mandatory before holding or moving real payouts |
| `STRIDE` | Threat-modeling checklist covering spoofing, tampering, leaks, DoS, and privilege abuse |
| `RLS / KMS` | Row-Level Security (tenant DB isolation) / Key Management Service (encryption keys) |
| `HMAC` | Secret-keyed cryptographic signature authenticating outgoing webhooks |
| `CI` | Continuous Integration — automated pipeline failing builds if PII leaks into logs or SQL |

---

## 5. Next Module

← [[C3.3 BIM Pin-Drop NCR, RFI & CXO Rollup]]  |  **Next:** [[SQL Performance & Indexing]] — Sharpen database performance, system design, and Robotics crossover skills in parallel.


---

<!-- [30/32] Full Stack Developer Roadmap/Track D - Lean CS & Bridge/DSA Interview Track (Lean).md -->

# DSA Interview Track (Lean)
*1-Week Module · Track D · Goal: Ship 2–3 pattern-focused problems in Python & port 1 to Modern C++17*

---

## 1. Introduction

Skip grinding 500 random LeetCode problems — ship **2–3 targeted problems per week** focused on patterns that show up in real interviews, backends, and robotics (graphs, BFS, A\*, sliding windows, hash maps, intervals, heaps, and trees).

Every problem here reinforces real engineering work: **Intervals** catch duplicate/overlapping worker shifts in Gaurav's Startup, while **Priority Queues / Graphs** power A\* pathfinding in your Robotics roadmap.

**Read / clone:** [LeetCode Company-Wise Problems (from Routine.canvas)](https://github.com/liquidslr/leetcode-company-wise-problems)

---

## 2. Quickstart — Jump Straight to What We're Building

Test the tiny shift-overlap detector you'll ship in both Python and Modern C++17 this week:

```python
shifts = sorted([(480, 720), (690, 960), (1020, 1200)])
overlap = sum(max(0, min(b1, e2) - s2) for (_, b1), (s2, e2) in zip(shifts, shifts[1:]))
print(f"Flagged overlap: {overlap} min")
```

**Expected output:** `Flagged overlap: 30 min`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Keep each study session tight (**≤ 55 min** per video/topic slice).

### Day 1 (~35 min) — Pattern + 2 Python Problems

- [ ] Review [NeetCode Courses](https://neetcode.io/courses) (Arrays/Hashing → Two Pointers → Sliding Window → Intervals → Trees → Graphs/Heaps → DP (dynamic programming)).
- [ ] Pick 2 matching problems from [LeetCode Company-Wise Problems](https://github.com/liquidslr/leetcode-company-wise-problems).
- [ ] Drill trigger phrases: overlapping shifts → Merge Intervals (`O(n log n)` sort); weighted grid → Dijkstra/A\* (heuristic shortest path); window max → Sliding Window.
- [ ] Solve Intervals & A\* in Python (**Ex 1**).

> **Why it matters:** Recognizing the pattern cue in a problem statement turns "blank screen panic" into a calm, repeatable recipe you also reuse in shift billing and robot path planning.

**Try it:**

- [ ] Pick 1 pattern per week (e.g., **Intervals** for shift overlap/overtime detection in Gaurav's Startup, **Priority Queues / Graphs** for A\* (heuristic grid search) in Robotics!).

> **Solution (Ex 1 (Python: Intervals Shift Overlap + A\* Grid)):** [[DSA Interview Track (Lean) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~30 min) — Port 1 to Modern C++17

- [ ] Port one Python solution using `std::vector`, `std::sort`, `std::priority_queue`, and `const&` — zero raw `new`/`delete`.
- [ ] Map Python containers to C++ equivalents (`list` → `vector`, `heapq` → `priority_queue`, `dict` → `unordered_map`).
- [ ] Compile cleanly with `-Wall -Wextra -std=c++17` and pass asserts (**Ex 2**).

> **Why it matters:** Porting tiny algorithms straight into Modern C++17 builds the exact muscle memory ROS 2 robotics nodes expect without needing separate study hours.

**Try it:**

- [ ] Solve 2 problems in Python **and** port 1 per fortnight into **Modern C++** (using `std::vector` and `const&` — directly feeds Robotics B1!).

> **Solution (Ex 2 (Modern C++17 `merge_shifts`)):** [[DSA Interview Track (Lean) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `DSA` | Data Structures & Algorithms — reusable ways to organize and search data |
| `BFS` | Breadth-First Search — explores a graph/grid layer by layer (shortest unweighted path) |
| `Dijkstra` | Shortest-path algorithm for weighted graphs using a min-heap |
| `A*` | Goal-guided shortest-path search (`cost so far + heuristic estimate`) |
| `heuristic` (`h`) | Fast guess of remaining distance (here Manhattan: `|Δrow| + |Δcol|`) |
| `Sliding Window` | Two pointers tracking a moving subarray/time window without re-scanning |
| `Two Pointers` | Two indices moving inward or forward together to avoid nested loops |
| `Hash Map` (`dict`) | Key-value lookup table with average constant-time access |
| `Intervals` | `[start, end]` ranges (like shifts) merged by sorting start times |
| `Heap` / `Priority Queue` | Data structure always popping the smallest/highest-priority item first (`heapq`) |
| `DP` | Dynamic Programming — caching overlapping subproblem results |
| `O(n log n)` | Typical sorting cost (fast even for tens of thousands of shifts) |
| `std::vector` / `std::sort` | Modern C++ dynamic array / built-in sorter |
| `std::priority_queue` | Modern C++ heap container (counterpart to Python's `heapq`) |
| `const&` | C++ read-only reference — avoids copying objects in memory |
| `new` / `delete` | Manual raw C++ heap memory calls (avoid — use RAII containers like `vector`) |
| `-Wall -Wextra -std=c++17` | Compiler flags enabling strict warnings and the C++17 standard |
| `-O2` | Compiler optimization flag for fast native binaries |

---

## 5. Next Module

← [[System Design (Scale & Reliability)]]  |  **Next:** [[Robotics Synergy Bridge (Shared CV & Edge)]] — Double-count every CV, ONNX, and RPi 5 session straight into your Robotics canvas.


---

<!-- [31/32] Full Stack Developer Roadmap/Track D - Lean CS & Bridge/Robotics Synergy Bridge (Shared CV & Edge).md -->

# Robotics Synergy Bridge (Shared CV & Edge)
*1-Week Module · Track D · Goal: Write one framework-agnostic detector class and reuse it across FastAPI & ROS 2*

---

## 1. Introduction

This bridge lets you double-count **Gaurav's Startup vision & edge** engineering directly into **Google DeepMind Robotics** so you build one clean detector class and reuse it across both web APIs and ROS 2 robots.

| What You Build for Gaurav's Startup | Exact Double-Count in `Roboticist.canvas` |
|---|---|
| `C1.2` OpenCV webcam / RTSP + YOLO + Tracking | **B3 · Perception** (`OpenCV & Camera Calibration`, `YOLO Real-Time Detection`) |
| `C2.1` ONNX export + latency profiling on RPi 5 | **B6 · RPi 5 Edge Track** (`ARM64 Edge Vision Benchmarking`) |
| `C1.6` / `C2.4` Docker + network isolation + telemetry | **B6 · RPi 5 Edge Track** (`Headless RPi 5 ROS 2 Setup`, `Real-Time Telemetry & Logging`) |
| `C3.2` Camera calibration + SAM 2 geometry | **B3 · Perception** (`Vision Foundation Models & Depth`) |
| FastAPI + Typed Schemas + C++ loop habits | **B1 · ROS 2 & Systems** (`Modern C++ & CMake for Robotics`) |

**Read / clone:** Open [`Roboticist.canvas`](../../Google%20Deepmind%20Robotics%20Roadmap/Roboticist.canvas) · [[02. Capstone Progression (Sim to Humanoid)]]

---

## 2. Quickstart — Jump Straight to What We're Building

See the tiny shared `Detection` contract that plugs cleanly into both FastAPI JSON responses and ROS 2 topics:

```python
from dataclasses import asdict, dataclass

@dataclass(frozen=True)
class Detection:
    label: str; confidence: float; bbox_xyxy: tuple[int, int, int, int]

print(asdict(Detection("no_helmet", 0.91, (120, 48, 210, 165))))
```

**Expected output:** `{'label': 'no_helmet', 'confidence': 0.91, 'bbox_xyxy': (120, 48, 210, 165)}`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Multi-hour courses below are sliced into short `15 min` parts — stop at the slice marker and resume another week if needed.

### Day 1 (~45 min) — One Vision Pipeline

- [ ] Watch [OpenCV Python Course (3h 26m)](https://www.youtube.com/watch?v=TMqH2fYhxh0) — *Part 1: `0:00–0:15` core frame pipeline* (~15 min).
- [ ] Watch [Train YOLOv10 on Custom Dataset](https://www.youtube.com/watch?v=PD3r4EyE8Pk) (~15 min).
- [ ] Watch [Export YOLO to ONNX & TensorRT](https://www.youtube.com/watch?v=KGHYU-MKYeE) (~15 min; ref: [Segment Videos Using SAM 2 + Python](https://www.youtube.com/watch?v=E0dErcGdyhU)).
- [ ] Keep `detect(frame_bgr) -> list[Detection]` framework-agnostic (zero FastAPI or ROS imports inside the detector).
- [ ] Create `vision-benchmarks.md` (**Ex 1**).

> **Why it matters:** Decoupling the detector from FastAPI and ROS 2 lets you swap hardware (RTX 4060 ↔ RPi 5) or callers without rewriting AI code.

**Try it:**

- [ ] Keep **one shared `vision-benchmarks.md`** recording every FPS / latency (`p50`, `p95`) run on your Lenovo LOQ RTX 4060 and Raspberry Pi 5 — reuse those numbers in *both* Gaurav's hardware spec AND your `robotics-portfolio` README!

> **Solution (Ex 1 (`vision-benchmarks.md` + `bench_detector.py`)):** [[Robotics Synergy Bridge (Shared CV & Edge) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~40 min) — One Edge Box (RPi 5)

- [ ] Watch [Install ROS 2 Jazzy on Raspberry Pi 5](https://www.youtube.com/watch?v=Vl9tkUv7Y7o) (~15 min).
- [ ] Watch [Learn ROS 2: Beginner to Advanced (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) — *Part 1: `0:00–0:15` pub/sub (publish/subscribe)* (~15 min).
- [ ] Watch [Docker — Full DevOps Course (freeCodeCamp)](https://www.youtube.com/watch?v=rjjES5IsPdg) — *Part 1: ARM64 (Pi CPU architecture)* (~10 min).
- [ ] Publish `Detection` dataclasses to ROS 2 without duplicating inference code (**Ex 2**).

> **Why it matters:** Tracking `p95` tail latency on ARM64 early tells you immediately whether `YOLOv10n` meets Gaurav's ≤300 ms SLA before buying field boxes.

**Try it:**

- [ ] When you wrap YOLO in a ROS 2 node for Robotics B3, reuse the exact detector class you wrote for Gaurav's `C1.2` PPE (Personal Protective Equipment) pipeline.

> **Solution (Ex 2 (`shared_vision/detector.py` + ROS 2 Wrapper)):** [[Robotics Synergy Bridge (Shared CV & Edge) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `CV` | Computer Vision — teaching software to interpret camera images |
| `RTSP` | Real-Time Streaming Protocol used by live IP security cameras |
| `OpenCV` (`bgr8`) | Image library storing color frames in Blue-Green-Red 8-bit format |
| `YOLO` / `YOLOv10n` | Fast real-time object detector (`n` = nano, smallest/fastest variant) |
| `PPE` | Personal Protective Equipment (helmets, reflective vests) |
| `ONNX` | Portable model format running fast across CPUs, GPUs, and Raspberry Pi |
| `TensorRT` | NVIDIA optimizer accelerating models on your RTX 4060 GPU |
| `FP16` / `INT8` / `FP32` | Number precision levels (`INT8` smallest/fastest, `FP32` full precision) |
| `SAM 2` | Segment Anything Model 2 — pixel-accurate video/image masking model |
| `ARM64` | CPU architecture used by Raspberry Pi 5 (different from x86 laptops) |
| `RPi 5` / `VRAM` / `RAM` | Raspberry Pi 5 / GPU video memory / system memory |
| `FPS` / `ms` | Frames Per Second / milliseconds per frame |
| `p50` / `p95` | Median latency / worst 5% tail latency (catches slow spikes) |
| `SLA` | Service Level Agreement — target speed limit (here ≤300 ms alerts) |
| `ROS 2` (`Jazzy`) | Robot Operating System 2 (Jazzy release) — pub/sub robot messaging |
| `pub/sub` | Publish/Subscribe — sender posts messages to a topic without knowing listeners |
| `CvBridge` | ROS 2 helper converting `sensor_msgs/Image` into OpenCV numpy arrays |
| `bbox_xyxy` | Bounding box rectangle `(left, top, right, bottom)` pixel coordinates |
| `dataclass` | Lightweight typed Python container holding structured detection records |
| `CMake` | Build tool compiling C++ robotics packages |

---

## 5. Next Module

← [[DSA Interview Track (Lean)]]  |  **Loop back:** [[00. Parallel Execution Hub (SCARF + Gaurav + Robotics)]] — Keep all three tracks moving together every week.


---

<!-- [32/32] Full Stack Developer Roadmap/confinops-backlog.md -->

# Con-Fin-Ops Startup Backlog (Moved Out of Core Study Plan)

*Per [[2027-2028 Master Plan]], these items belong to **Gaurav's startup backlog** — not your core daily Full Stack AI / Robotics study track. Pull one feature here only when a startup milestone requires it.*

## Hardware & Edge Selection (`C2`)
- `C2.1` Edge-AI Box & Camera Sizing (300ms target)
- `C2.2` Gate Hardware, PDAs & Smart Helmet QR
- `C2.3` Audio Alerts & Material-Equipment IoT
- `C2.4` Pilot Site BOM & Network Topology

## Enterprise & Domain-Specific (`C3`)
- `C3.1` WhatsApp Vernacular Voice Ingestion
- `C3.2` SAM 2 Metrology & As-Built QA
- `C3.3` BIM Pin-Drop NCR, RFI & CXO Rollup
- `C3.4` DPDP Privacy, Aadhaar & Fintech Rails

## Rule
- Keep **one active feature at a time** across `SCARF` and `Con-Fin-Ops`.
- Core study flagship stays **`SCARF`** (see Section 3C of [[2027-2028 Master Plan]]).


---

# Google Deepmind Robotics Roadmap


---

<!-- [1/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/00 - Start Here/00. Roadmap Hub & Parallel Study Plan.md -->

# Roadmap Hub & Parallel Study Plan

> [!important] 2027–2028 Phased Plan ([[2027-2028 Master Plan]])
> Switch from parallel tracks to **one robotics phase at a time with pass/fail gates**. Exercise solutions are now in `solutions/` (try 30 min first!), and use [[TEMPLATE|lab-notebook/TEMPLATE.md]] for every experiment.


*1-Week Module · 00 - Start Here · Goal: Launch your ₹0 Sim → Humanoid parallel study loop on LOQ + RPi 5*

## 1. Introduction

This is your starting hub for building a DeepMind / Figure Robotics profile at **₹0 extra hardware** using your **Lenovo LOQ (Linux dual-boot) + webcam + Raspberry Pi 5**. Run foundations (**Module A**) and hands-on robot work (**Module B**) side by side each day instead of finishing textbooks first. By the end of this week you will have your machines audited, your starter pair locked in, and your North Star path clear — directly feeding Stage 1 of the **Sim → Humanoid** progression (`opencv-aruco-tracker` → `mujoco-ros2-bridge` → `g1-locomotion-rl` → `aloha-lerobot-eval`).

> **Goal:** Build a DeepMind / Figure Robotics profile at **₹0 extra hardware** on your **Lenovo LOQ (Linux dual-boot) + webcam + Raspberry Pi 5**.

### Parallel Track

| Block (≈2 hrs/day) | Module | Focus |
|---|---|---|
| **30–40 min** | Module A (Foundations) | 3B1B / Welch Labs / Karpathy / Steve Brunton / PyTorch |
| **60–80 min** | Module B (Hands-On) | MuJoCo, ROS 2, OpenCV, `dm_control`, RPi 5 |
| **10–15 min** | Log & Reflect | Commit + 3-line note (ran / broke / root cause) |

### Build Your Own LLM / VLA from Scratch Spine

Every core AI card in Module A builds one real piece of your own **LLM → Mini-VLA** stack — no black boxes, all runnable on your RTX 4060:

| Stage | Module Card | What You Build from Scratch | Intuition Creators |
|---|---|---|---|
| **1. Optimize** | [[Perceptron & Gradient Descent]] | Manual gradient-descent loop (`forward → loss → step`) | **3B1B**, **Welch Labs** |
| **2. Differentiate** | [[Backprop & Neural Nets (micrograd)]] | Pure-Python `Value` autograd + finite-diff check | **Welch Labs**, **3B1B**, **Karpathy** |
| **3. Language Model** | [[Transformers & Attention]] | Causal self-attention + Tiny GPT decoder block | **3B1B**, **Welch Labs**, **Karpathy** |
| **4. Vision** | [[CNNs & Visual Features]] | Image-to-patch visual encoder tokens | **3B1B**, **Welch Labs** |
| **5. Continuous Action** | [[Diffusion, Flow Matching & GenAI]] | Flow-matching / diffusion action head | **3B1B** |
| **6. Mini-VLA Capstone** | [[Gemini Robotics SDK & Frontier VLAs]] | Patch encoder + text tokens + Transformer → 256-bin action head | **Karpathy**, **DeepMind** |


### Saved X Post Repos (20 Total)

- **Use Now (14, ₹0):** `ros2`, `opencv`, `tapnet`, `mujoco`, `mujoco_menagerie`, `dm_control`, `mujoco_mpc`, `mujoco_playground`, `mujoco_warp`, `aloha_sim`, `open_x_embodiment`, `lerobot`, `gemini-robotics-sdk`, `robotics-antigravity-plugin`
- **Parked in Module C (6):** `arduino-ide`, `micropython`, `arduino-esp32`, `kicad-source-mirror` *(free now)*, `Arduino-FOC` (SimpleFOC), `SO-ARM100`

### `Roboticist.canvas` Colors

- **Green (`color: 4`):** Completed (Week 7 carryover)
- **Red (`color: 1`):** Active this week
- **Neutral:** Queued next

## 2. Quickstart — Jump Straight to What We're Building

Before watching a single video, preview the exact 3-line hardware check + daily loop you'll have running by Day 5:

```bash
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv,noheader && ls -l /dev/video0 && ssh rpi5 "uname -m && nproc"
```

**Expected output:** `NVIDIA GeForce RTX 4060 Laptop GPU, 8188 MiB, 550.xx.xx` (or `4096 MiB`), `/dev/video0`, and `aarch64` / `4` confirming both machines are ready.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~30 min) — Big Picture & Git

- [ ] Watch [Robotics SWE Roadmap (12m)](https://www.youtube.com/watch?v=fOvvz72rWJo)
- [ ] Skim branching & commits in [Git & GitHub Crash Course](https://www.youtube.com/watch?v=mAFoROnOfHs) *(first 20m slice)*
- [ ] Draw a 3-box `LOQ ↔ RPi 5` diagram and pick your starter pair
- [ ] Complete [[01. Hardware & Compute Setup (LOQ + RPi 5)]]

> **Why it matters:** Anchors the 4 robotics pillars (perception, estimation/planning, control/sim, learning) and the `branch → commit → push` workflow before you write code.

> **Solution (Hardware & Compute Setup Quick Check):** [[00. Roadmap Hub & Parallel Study Plan — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — Kevin Wood Spine (ROS 2 & OpenCV Part 1)

- [ ] Watch **Part 1 (0:00–0:25)** of [Learn ROS 2 (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(remaining parts `<= 55 min` each go into Module B1)*
- [ ] Preview **Part 1 (0:00–0:20)** of [OpenCV Python Course (3h 26m)](https://www.youtube.com/watch?v=TMqH2fYhxh0) and bookmark [Kevin Wood](https://www.youtube.com/@kevinwoodrobotics/videos)
- [ ] Pick your Week 1–2 B1/B2 pairing
- [ ] Pick your first parallel pair: 1 node in **Module A** + 1 node in **B4 Simulation** or **B1 ROS 2**

> **Why it matters:** Introduces `ROS 2` nodes/topics/services/actions and how `/dev/video0` webcam frames flow into perception code.

> **Solution (Recommended Starter Pairs):** [[00. Roadmap Hub & Parallel Study Plan — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~40 min) — Dynamics, RL & Learning Hubs

- [ ] Watch [RL for Robotics: MuJoCo + Gymnasium (19m)](https://www.youtube.com/watch?v=bPtiN8MS-LE)
- [ ] Bookmark [Kinematics & Dynamics in ROS 2 (2h 17m)](https://www.youtube.com/watch?v=oMwpsOjmWRM) *(split into 3 × `<= 50 min` parts when starting B4)*, [OpenVibes](https://openvibes.si/robotics), [HF Robotics](https://huggingface.co/learn/robotics-course/en/unit0/1), [3Blue1Brown](https://www.3blue1brown.com/), [Articulated Robotics](https://www.youtube.com/@ArticulatedRobotics/playlists), and [Physical AI Hub](https://physicalaihub.in/learn.html)
- [ ] Bookmark [[02. Capstone Progression (Sim to Humanoid)]] as your North Star portfolio
- [ ] Confirm all 3 action checklist items are done, then open [[01. Hardware & Compute Setup (LOQ + RPi 5)]]

> **Why it matters:** Shows the core `RL` (reinforcement learning) loop: `obs` (sensor reading) → policy → action → `mj_step` (physics step) → reward.

> **Solution (Portfolio Milestone Targets):** [[00. Roadmap Hub & Parallel Study Plan — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `GPU` | Graphics processor used for fast 3D physics and AI math |
| `VRAM` | Video memory inside the GPU (limits how big a sim or AI model fits locally) |
| `SSH` | Secure Shell: encrypted remote terminal login to the Pi over Wi-Fi/LAN |
| `ROS 2` | Robot Operating System 2 (messaging middleware connecting robot programs) |
| `PID` / `MPC` | Controllers: PID reacts to current error; MPC plans ahead over future steps |
| `6DoF` | 6 Degrees of Freedom: 3D position (`x, y, z`) plus rotation (roll, pitch, yaw) |
| `FPS` | Frames Per Second (camera or sim speed; higher is smoother) |
| `RL` / `PPO` | Reinforcement Learning / a popular RL algorithm that learns by trial and error |
| `DR` | Domain Randomization (randomizing sim physics so policies survive real hardware) |
| `ACT` / `Diffusion` / `SmolVLA` | AI robot-policy types (VLA = Vision-Language-Action model) |
| `obs` / `mj_step` | Observation (what the robot senses) / MuJoCo function stepping physics forward once |
| `RTX 4060` / `RPi 5` | Your laptop GPU / your Raspberry Pi 5 robot computer |

## 5. Next Module

← Start of Roadmap  |  **Next:** [[01. Hardware & Compute Setup (LOQ + RPi 5)]] — Set up your actual machines and confirm your GPU VRAM, webcam, and RPi 5 SSH access.


---

<!-- [2/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/00 - Start Here/01. Hardware & Compute Setup (LOQ + RPi 5).md -->

# Hardware & Compute Setup (LOQ + RPi 5)

> [!important] 2027 Container Standard ([[2027-2028 Master Plan]])
> Keep Arch + Ubuntu dual-boot, but run all robotics inside **one pinned ROS 2 Jazzy Docker container** (supported to May 2029). Move to Lyrical only once all required packages support it.


*1-Week Module · 00 - Start Here · Goal: Verify GPU VRAM, webcam FPS, dual-boot Linux, and headless RPi 5 SSH*

## 1. Introduction

Using two Linux machines (a strong workstation talking to a small robot computer) mirrors how real robotics teams build and test robots. Verify your GPU, webcam, Python environment, and headless Pi access here before starting simulations. Completing this module gives you the exact distributed compute backbone required across every stage of the **Sim → Humanoid** progression — from running local webcam perception on your LOQ and Pi 5, to bridging MuJoCo on the RTX 4060 with ROS 2 controllers on the Pi 5 over LAN.

### Verified Setup

- **Workstation:** Lenovo LOQ — i7, **32 GB RAM** (main memory), RTX 4060, **dual-boot Linux** (runs Isaac Sim)
- **Camera:** Laptop webcam (`/dev/video0`) — OpenCV, YOLO, recorded TAPNet clips
- **Robot Computer:** **Raspberry Pi 5** (USB-booted Linux, headless `SSH` = remote terminal without a monitor)

- **4 GB VRAM** (GPU memory): MuJoCo, `dm_control`, `opencv`, `aloha_sim`, small `RL` (reinforcement learning) batches, `lerobot` inference (Colab/Kaggle for large `VLA` = Vision-Language-Action models).
- **8 GB VRAM:** Adds local `mujoco_playground`, Isaac Sim, `tapnet` inference, small `ACT`/`Diffusion` (imitation-learning policy) training.

**Read / clone:** [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/index.html) · [MuJoCo Repository](https://github.com/google-deepmind/mujoco) · [NVIDIA Robotics Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/) · [LeRobot Installation Docs](https://huggingface.co/docs/lerobot/en/installation)

## 2. Quickstart — Jump Straight to What We're Building

Run the instant GPU, webcam, and CUDA sanity check right away:

```bash
nvidia-smi                 # Exact VRAM (4 vs 8 GB)
ls -l /dev/video*          # Webcam device index
python3 -c "import torch; print(torch.cuda.is_available())"
```

**Expected output:** RTX 4060 VRAM (`4096 MiB` or `8188 MiB`), `/dev/video0` listed, and `True`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Workstation Audit & `uv`

- [x] Run the GPU & webcam check commands above
- [x] Browse [NVIDIA Robotics Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/)
- [x] Complete **Ex 1–3** below and confirm live webcam `FPS` (frames per second)

> **Why it matters:** Measures `VRAM` (GPU memory) headroom, verifies `CUDA` (GPU compute driver), and isolates `uv` `venv`s (virtual environments) so `ROS 2` and PyTorch never break each other.

**Try it:**

- [x] **Ex 1 (VRAM Audit):** Run `nvidia-smi` on Linux and write your exact `GPU` model + `VRAM` (GPU memory) + driver version at the bottom of this note.

> **Solution (Ex 1):** [[01. Hardware & Compute Setup (LOQ + RPi 5) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [x] **Ex 2 (Fast Python Tooling):** Install `uv` (fast Python package manager: `curl -LsSf https://astral.sh/uv/install.sh | sh`) and create a clean `robotics` `venv` (isolated virtual environment) with `mujoco` and `opencv-python`.

> **Solution (Ex 2):** [[01. Hardware & Compute Setup (LOQ + RPi 5) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [x] **Ex 3 (Webcam Check):** Write a 10-line Python script using `cv2.VideoCapture(0)` that displays your webcam feed and prints its live `FPS` (frames per second); exit on `q`.

> **Solution (Ex 3):** [[01. Hardware & Compute Setup (LOQ + RPi 5) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — Dual-Boot Arch, Ubuntu & ROS 2

- [x] Set up Arch Linux (EndeavourOS + `end-4` dotfiles)
- [x] Download & install Ubuntu 26.04 LTS + ROS 2 Lyrical Luth + update GRUB

> **Why it matters:** Keeps everyday/dev work on Arch (EndeavourOS) and isolates ROS 2/robotics inside Ubuntu 26.04 LTS.

### Day 3 (~55 min) — Local PPE YOLO Model + RPi 5 & Pi 5 Camera

- [ ] Download Roboflow Construction PPE dataset (`YOLOv11` / `YOLOv8` ZIP) into `~/dev/ppe-training/dataset`
- [ ] Train `yolo11n.pt` locally on RTX 4060 (`best.pt`), test on laptop webcam, and export `best.onnx`
- [ ] Set up **RPi 5** (headless OS + `ssh rpi5`) & connect/verify **Pi 5 Camera** (`rpicam-hello` / `picamera2`)
- [ ] Copy `best.onnx` (or `best.pt`) to the RPi 5 and run live PPE detection with the Pi 5 Camera (log FPS!)

> **Why it matters:** Gets your exact custom PPE model running end-to-end on real edge hardware (Pi 5 + Pi 5 cam), double-counting for both Gaurav's MVP and your Robotics portfolio.

**Try it:**

- [ ] **Ex 4 (SSH Alias):** Configure `~/.ssh/config` on your LOQ so `ssh rpi5` (`SSH` = encrypted remote login) logs into your Raspberry Pi 5 without typing its IP or password.

> **Solution (Ex 4):** [[01. Hardware & Compute Setup (LOQ + RPi 5) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~50 min) — ROS 2 Jazzy (Docker), Docs, MuJoCo & Git Sync

- [ ] Watch [ROS 2 Jazzy on RPi 5 & Ubuntu](https://www.youtube.com/watch?v=Vl9tkUv7Y7o) *(cap at 50m slice per session)*
- [ ] Skim [ROS 2 Jazzy Docs](https://docs.ros.org/en/jazzy/index.html) *(optional later: [Lyrical Docs](https://docs.ros.org/en/lyrical/index.html))*
- [ ] Pin **ROS 2 Jazzy in Docker** on LOQ & RPi 5 & match `ROS_DOMAIN_ID`
- [ ] Review SSH/branch/push in [Git & GitHub Crash Course](https://www.youtube.com/watch?v=mAFoROnOfHs)
- [ ] Skim [MuJoCo Repo](https://github.com/google-deepmind/mujoco) & [LeRobot Docs](https://huggingface.co/docs/lerobot/en/installation)

> **Why it matters:** Running ROS 2 Jazzy in one pinned container keeps your LOQ and RPi 5 reproducible (supported to May 2029) without OS conflicts.

**Try it:**

- [ ] **Ex 5 (First Sim Sanity Check):** Run `python -m mujoco.viewer` and drag-drop a robot `XML` (`MJCF` model file) from `mujoco_menagerie` (e.g., Unitree G1) to watch physics live!

> **Solution (Ex 5):** [[01. Hardware & Compute Setup (LOQ + RPi 5) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `GPU` / `VRAM` | Graphics chip and its onboard memory (sets max sim or AI model size) |
| `RAM` | Main laptop working memory on the CPU side |
| `CUDA` | NVIDIA software layer letting PyTorch/Python run math on the GPU |
| `SSH` | Secure Shell: encrypted remote terminal login with no monitor attached |
| `ARM64` | Processor architecture on the Raspberry Pi 5 (different from x86 laptops) |
| `ROS 2` / `ROS_DOMAIN_ID` | Robot middleware and the channel number so machines discover each other |
| `uv` / `venv` | Fast Python package tool / isolated virtual environment (avoids clashes) |
| `FPS` | Frames Per Second (camera frames captured or displayed per second) |
| `RL` | Reinforcement Learning (training robot controllers by trial and error) |
| `VLA` / `ACT` / `Diffusion` | Vision-Language-Action model / imitation-learning manipulation policies |
| `mDNS` | Local `.local` naming so you connect without memorizing IP addresses |
| `MJCF` / `XML` | MuJoCo robot description file listing links, joints, masses, and limits |

## 5. Next Module

← [[00. Roadmap Hub & Parallel Study Plan]]  |  **Next:** [[02. Capstone Progression (Sim to Humanoid)]] — Map out the five portfolio stages your setup unlocks from zero cost to a humanoid.


---

<!-- [3/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/00 - Start Here/02. Capstone Progression (Sim to Humanoid).md -->

# Capstone Progression (Sim → Humanoid Portfolio)

> [!important] Updated to Phases 0–7 ([[2027-2028 Master Plan]])
> **Phase 0 (Jan 2027):** AI calisthenics rep judge · **Mar–May:** Pan-tilt head (CAD→Sim→Real) · **Phase 1:** Digital twin · **Phase 2:** Balance lab (PID/LQR/MPC+KF) · **Phase 3:** Walk + JAX + G1 · **Phase 4:** Calisthenics on humanoid (GMR+mjlab) · **Phase 5:** Design humanoid in sim · **Phase 6:** 1 joint → 1 leg (2028, funded) · **Phase 7:** Full build.


*1-Week Module · 00 - Start Here · Goal: Scaffold your public 5-stage robotics-portfolio repo and Sim → Humanoid roadmap*

## 1. Introduction

This note maps the five portfolio projects that take you from a free webcam tracker to a real humanoid. DeepMind and Figure hire off **3–5 crisp public repos with videos, clean C++/Python, and failure analyses** — not completed checklists. Everything you build in Modules A and B plugs directly into one of these stages so your learning always produces a shippable artifact.

### 5-Stage Ladder (₹0 → Humanoid)

1. **Stage 1 — Live Perception (₹0, Wk 1–3):** Webcam → OpenCV ArUco `6DoF` (3D position + rotation) + YOLO/TAPNet → **Rerun**. *Artifact:* 30s video + LOQ vs RPi 5 `FPS` (frames per second) table.
2. **Stage 2 — Sim-to-Edge Bridge (₹0, Mo 1–2):** **MuJoCo** (LOQ) ↔ **ROS 2 Jazzy** `PID`/`MPC` (feedback / look-ahead controllers) on RPi 5 over LAN. *Artifact:* diagram + `DDS` (network middleware) latency plot + step-response clip.
3. **Stage 3 — Bipedal RL Walking (₹0, Mo 2–4):** **Unitree G1** (`mujoco_menagerie`) in `mujoco_playground`/`dm_control`/Isaac Lab; `PPO` (RL algorithm) + domain randomization (`DR`). *Artifact:* no-DR vs push-recovery video.
4. **Stage 4 — Bimanual & VLA Policy (₹0, Mo 4–6):** **`aloha_sim` + `lerobot`** (and/or `gemini-robotics-sdk`); train **ACT / Diffusion / SmolVLA** (`VLA` = Vision-Language-Action), eval 20 rollouts. *Artifact:* eval script, curve, failure post-mortem.
5. **Stage 5 — Real Hardware (Funded):** **[SO-ARM100 / SO-101](https://github.com/TheRobotStudio/SO-ARM100)** (~$120) → **[Open Duck Mini](https://github.com/apirrone/Open_Duck_Mini)** or 1-leg `BLDC` (brushless DC motor) **SimpleFOC** (smooth motor control) → **[Berkeley Humanoid Lite](https://github.com/hybridrobotics/berkeley-humanoid-lite)**.

## 2. Quickstart — Jump Straight to What We're Building

Create the skeleton of your public `robotics-portfolio` repo right now in one shot:

```bash
mkdir -p ~/robotics-portfolio/{stage1_perception,stage2_bridge,stage3_humanoid_rl,stage4_manipulation_vla} && ls ~/robotics-portfolio
```

**Expected output:** `stage1_perception  stage2_bridge  stage3_humanoid_rl  stage4_manipulation_vla`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Sim-to-Real RL

- [ ] Watch [RL for Robotics (19m)](https://www.youtube.com/watch?v=bPtiN8MS-LE)
- [ ] Watch the first 15m of [RL Sim-to-Real](https://www.youtube.com/watch?v=PTsIg7wUC9U)
- [ ] List 4 `DR` (domain randomization) parameters (mass, friction, latency, pushes)

> **Why it matters:** Clarifies the `reset → step → reward` loop and why randomizing physics in sim makes hardware transfer safe.

**Try it:**

- [ ] Create a public GitHub repo `robotics-portfolio` with a clean README outlining Stages 1–4.

> **Solution (`robotics-portfolio` Repo Setup & README Skeleton):** [[02. Capstone Progression (Sim to Humanoid) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~35 min) — Locomotion vs Manipulation

- [ ] Watch [Robots Backflip w/ RL](https://www.youtube.com/watch?v=cWSTqbt5dyg)
- [ ] Watch the first 20m of [MIT 6.4210 Lec 1](https://www.youtube.com/watch?v=QlrRb7X4JvA) and bookmark [MIT Manipulation](https://manipulation.csail.mit.edu/Fall2022/)
- [ ] Separate Stage 3 vs Stage 4 metrics in your README

> **Why it matters:** Separates parallel `RL` (walking) from perception, contact, and rollout evaluation (manipulation).

**Try it:**

- [ ] Pick a target date for Stage 1's 30-second video demo and log it in your `Daily Routine/`.

> **Solution (Realistic Stage 1 Sprint Schedule):** [[02. Capstone Progression (Sim to Humanoid) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~25 min) — Hardware Endgame

- [ ] Watch [SO-101 + LeRobot + ACT + SmolVLA](https://www.youtube.com/watch?v=Q4p03s60MQQ)
- [ ] Review links for [SO-ARM100 / SO-101](https://github.com/TheRobotStudio/SO-ARM100), [Open Duck Mini](https://github.com/apirrone/Open_Duck_Mini), and [Berkeley Humanoid Lite](https://github.com/hybridrobotics/berkeley-humanoid-lite)
- [ ] Push your 3 completed checklist items to GitHub

> **Why it matters:** Connects the full real-robot loop: teleoperation data → `ACT`/`SmolVLA` policy → closed-loop control.

**Try it:**

- [ ] Write 3 questions you'd want a DeepMind/Figure interviewer to ask you about your Stage 3 humanoid policy.

> **Solution (3 Strong Interviewer Questions (& What Your Code Must Answer)):** [[02. Capstone Progression (Sim to Humanoid) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `6DoF` | 6 Degrees of Freedom: 3D position (`x, y, z`) plus rotation (roll, pitch, yaw) |
| `FPS` | Frames Per Second (speed of your vision pipeline) |
| `ROS 2` / `DDS` | Robot middleware / its underlying network messaging protocol |
| `PID` / `MPC` | Controllers: PID reacts to error; MPC optimizes actions over future steps |
| `RL` / `PPO` | Reinforcement Learning / a stable trial-and-error RL algorithm |
| `DR` | Domain Randomization (varying sim physics so policies survive real hardware) |
| `VLA` / `ACT` / `SmolVLA` | Vision-Language-Action model / imitation-learning manipulation policies |
| `BLDC` / `SimpleFOC` | Brushless DC motor / open-source smooth torque-control library |
| `rvec`, `tvec` | OpenCV rotation vector and translation vector (camera-to-marker pose) |
| `dt` / `Hz` | Physics step duration / loop frequency in cycles per second |
| `ONNX` | Portable neural-network format for fast deployment inference |
| `||a_t - a_{t-1}||²` | Action-smoothness penalty (punishes jerky jumps between commands) |

## 5. Next Module

← [[01. Hardware & Compute Setup (LOQ + RPi 5)]]  |  **Next:** [[Function, Limits & Derivatives]] — Kick off your parallel foundations track with calculus and rates of change.


---

<!-- [4/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Math & Physics/Function, Limits & Derivatives.md -->

# Functions, Limits & Derivatives

*1-Week Module · Module A (Math & Physics) · Goal: Turn derivatives and the chain rule into numerical robot motion & stopping limits*

## 1. Introduction

Derivatives measure how fast a robot quantity changes: velocity is $\dot{\theta}$, acceleration is $\ddot{\theta}$, and **gradient descent** steps downhill along derivatives. For a joint $\theta(t) = \sin(2t)$: $\dot{\theta}(t) = 2\cos(2t)$, $\ddot{\theta}(t) = -4\sin(2t)$, and the **chain rule** is just backprop multiplying local sensitivities (`torque → vel → pos → error`).

**How this builds toward Sim → Humanoid:** Every neural-network policy and optimal controller in MuJoCo/Isaac Sim differentiates a loss or trajectory through joints and actuators. Mastering finite differences and stopping limits gives you intuition for *both* backpropagation and physical robot safety.

> Carried over from your completed James Stewart notes (`Function & Models`, `Limits & derivitives`, `Differentiation rules`).

**Read / clone:** [3Blue1Brown — Essence of Calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) · [Michigan ROB 201 — Calculus for Engineers](https://github.com/Michigan-ROB/ROB201) *(optional reference)*

---

## 2. Quickstart — Jump Straight to What We're Building

Compare an exact joint velocity `2*cos(2t)` against a numerical finite-difference estimate at `t = 0.7 s`:

```python
import numpy as np
f, t, h = lambda x: np.sin(2.0 * x), 0.7, 1e-4
num_vel, true_vel = (f(t + h) - f(t - h)) / (2 * h), 2.0 * np.cos(2.0 * t)
print(f"num={num_vel:.9f} | true={true_vel:.9f} | err={abs(num_vel - true_vel):.2e}")
```

**Expected output:** `num=0.339934284 | true=0.339934286 | err=2.27e-09`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Derivatives & Chain Rule

- [ ] Watch [3B1B — Essence of Calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM) Ch. 1–4 *(<= 55 min session)*
- [ ] Differentiate $\sin(2t)$ twice on paper
- [ ] Run **Ex 1** below to compare numerical vs exact derivatives

> **Why it matters:** Builds intuition for `dθ/dt` (rate of change of angle) as local sensitivity — the exact chain rule behind neural-network backprop.

**Try it:**

- [x] Complete Stewart basics (Functions, Limits, Differentiation Rules)

- [ ] **Ex 1 (Numerical Derivative):** In Python, approximate $d/dt\,\sin(2t)$ using finite differences `(f(t+h)-f(t-h))/(2*h)` (`h` = tiny step size) for `h = 1e-1, 1e-4, 1e-8` and plot the error vs `2*cos(2t)`.

> **Solution (Ex 1):** [[Function, Limits & Derivatives — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~35 min) — Limits, Integrals & Stopping

- [ ] Watch Part 1 (0:00–0:25, <= 55 min) of [Prof. Leonard — Calc 1 Lec 1.2](https://www.youtube.com/watch?v=VSqOZNULRjQ)
- [ ] Skim Part 1 (<= 10 min) of [Lec 4.5 (FTC)](https://www.youtube.com/watch?v=xjtEfS0vY2o) (optional: [ROB 201](https://github.com/Michigan-ROB/ROB201))
- [ ] Run **Ex 1–2** and confirm 2× speed = 4× stopping distance

> **Why it matters:** Links the `FTC` (Fundamental Theorem of Calculus) to real safety limits: $t_{\text{stop}} = v_0/a_{\max}$ and $d_{\text{stop}} = v_0^2/(2a_{\max})$ (`v₀` = starting speed, `a_max` = max braking).

**Try it:**

- [ ] **Ex 2 (Robot Stopping Distance):** Given max deceleration $a_{\max} = 3\,\text{m/s}^2$, write a function that predicts stopping time and distance from initial speed $v_0$.

> **Solution (Ex 2):** [[Function, Limits & Derivatives — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `θ(t)` | Joint angle as a function of time `t` |
| `θ̇` / `dθ/dt` | First derivative: angular velocity (how fast the angle changes) |
| `θ̈` | Second derivative: angular acceleration (how fast velocity changes) |
| `sin`, `cos` | Smooth wave functions used for cyclical motion and angles |
| `h` | Tiny step size used to approximate a slope numerically |
| `ε` | Machine epsilon (smallest rounding precision limit in floating-point math) |
| `FTC` | Fundamental Theorem of Calculus (links derivatives to integrals/areas) |
| `v₀` | Initial forward speed before braking (m/s) |
| `a_max` | Maximum safe braking deceleration (m/s²) |
| `t_stop`, `d_stop` | Time (s) and distance (m) needed to stop completely |

---

## 5. Next Module

← [[02. Capstone Progression (Sim to Humanoid)]]  |  **Next:** [[Calculus II & Differential Eqs]] — Extend derivatives into differential equations and physics stepping.


---

<!-- [5/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Math & Physics/Calculus II & Differential Eqs.md -->

# Calculus II & Differential Equations

*1-Week Module · Module A (Math & Physics) · Goal: Simulate stable differential equations and critically damped PD control*

## 1. Introduction

Every robot moves according to a differential equation relating forces, motion, and gravity: $M(q)\ddot{q} + C(q,\dot{q})\dot{q} + g(q) = \tau$. Physics engines (**MuJoCo**, **Unity**, **Isaac Sim**) step that equation forward hundreds of times per second.

**How this builds toward Sim → Humanoid:** Humanoid balance and joint tracking rely on spring-damper `PD` controllers ($m\ddot{x} + c\dot{x} + kx = 0$) running inside a physics integrator. Getting `dt`, damping, and integrator stability right here is what stops your simulated robot from vibrating or exploding later:

- $k$ (P-gain, spring stiffness): pulls toward target — too high oscillates.
- $c$ (D-gain, damping): damps velocity to kill oscillation.
- **Explicit Euler** drifts energy; **semi-implicit Euler / RK4** (`RK4` = 4th-order Runge-Kutta, MuJoCo default style) stays bounded.

> Matches your active **Week 7** work on Grant's (3B1B) Differential Equations series!

**Read / clone:** [3Blue1Brown — Differential Equations](https://www.youtube.com/watch?v=p_di4Zn4wz4&list=PLZHQObOWTQDNPOjrT6KVlfJuKtYTftqH6) · [3Blue1Brown — Essence of Calculus (Integrals & Taylor Series)](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)

---

## 2. Quickstart — Jump Straight to What We're Building

By the end of this week you'll know why naive Euler blows up in simulation while semi-implicit Euler stays rock-steady. Run this 8-line preview right now:

```python
m, k, dt = 1.0, 10.0, 0.05
x_e, v_e, x_s, v_s = 1.0, 0.0, 1.0, 0.0
for _ in range(200):
    x_e, v_e = x_e + v_e * dt, v_e + (-k * x_e / m) * dt  # explicit Euler
    v_s += (-k * x_s / m) * dt; x_s += v_s * dt          # semi-implicit Euler
print(f"E_explicit={0.5*m*v_e**2+0.5*k*x_e**2:.2f} J | E_semi={0.5*m*v_s**2+0.5*k*x_s**2:.2f} J")
```

**Expected output:** `E_explicit=697.82 J | E_semi=4.82 J` (true energy is `5.00 J` — explicit Euler explodes!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — ODEs as Vector Fields

- [ ] Watch [3B1B — Differential Equations](https://www.youtube.com/watch?v=p_di4Zn4wz4) Ep. 1–2 (focus on pendulum phase space; ~35 min, within the <= 55 min limit)
- [ ] Run **Ex 1** to contrast explicit vs semi-implicit Euler energy

> **Why it matters:** Turns a 2nd-order `ODE` (ordinary differential equation) into a 2-number state $[\theta, \dot{\theta}]$ (`θ` = angle, `θ̇` = speed) and shows why naive Euler explodes in physics sims.

**Try it:**

- [ ] **Ex 1 (30 lines of Python):** Simulate a mass-spring-damper ($m=1, k=10$) (`m` = mass, `k` = stiffness) with **Euler** vs **semi-implicit Euler** (`v` updated *before* `x`) for 10 seconds at `dt=0.05` (time step). Plot total energy $E = \frac{1}{2}mv^2 + \frac{1}{2}kx^2$ — watch Euler explode while semi-implicit stays bounded!

> **Solution (Ex 1):** [[Calculus II & Differential Eqs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~35 min) — Integration & Taylor Series

- [ ] Watch Part 1 (0:00–0:20, <= 55 min) of [Prof. Leonard — Calc 2 Lec 7.1](https://www.youtube.com/watch?v=EOwjiFpDY_s)
- [ ] Skim Part 1 (<= 15 min) of [Lec 9.2 (Series)](https://www.youtube.com/watch?v=DGcWMdW-72M) + the 3B1B Taylor episode above
- [ ] Write a 2-line explanation of $\sin(\theta) \approx \theta$ for small angles

> **Why it matters:** Explains why Euler has $O(dt)$ error while `RK4` (4th-order Runge-Kutta) shrinks error as $O(dt^4)$ as time step `dt` gets smaller.

---

### Day 3 (~45 min) — Phase Portraits & Damping

- [ ] Watch Part 1 (0:00–0:35, <= 55 min) of [MIT 6.832 — Lec 2 (Simple Pendulum)](https://www.youtube.com/watch?v=-RRYZ-b9NpI) *(optional intuition primer for oscillatory complex poles: [Welch Labs — Imaginary Numbers Are Real, Part 1](https://www.youtube.com/watch?v=T647CGsuOVU))*
- [ ] Run **Ex 2–3** and verify critical damping $c = 2\sqrt{km}$

> **Why it matters:** Connects underdamped, critically damped, and overdamped `PD` (spring-damper) response to real robot motion and nonlinear pendulum period shifts.

**Try it:**

- [ ] **Ex 2 (Damping Tuning):** Test $c = 0$ (undamped), $c = 2$ (underdamped), $c = 2\sqrt{km}$ (critically damped), and $c = 15$ (overdamped) (`c` = damping). Which one reaches the target fastest *without* overshoot?

> **Solution (Ex 2):** [[Calculus II & Differential Eqs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Double Pendulum Chaos):** Write an `RK4` (4th-order Runge-Kutta) stepper for a simple pendulum $\ddot{\theta} = -(g/L)\sin(\theta)$ (`g` = gravity, `L` = rod length) and compare small angle ($5^\circ$) vs large angle ($150^\circ$).

> **Solution (Ex 3):** [[Calculus II & Differential Eqs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `q`, `q̇`, `q̈` | Joint angle, joint speed (velocity), and joint acceleration |
| `M(q)` | Mass / inertia matrix (how heavy the robot feels to move) |
| `C(q, q̇)` | Coriolis & centrifugal forces (from swinging links while rotating) |
| `g(q)` | Gravity term (torque needed just to hold the robot up) |
| `τ` | Joint torque (rotational force applied by a motor) |
| `ODE` | Ordinary Differential Equation (links a state to its rate of change) |
| `m`, `c`, `k` | Mass, damping (`D`-gain), and spring stiffness (`P`-gain) |
| `PD` | Proportional-Derivative controller (spring pulls to target, damper kills wobble) |
| `dt` | Simulation time step (smaller `dt` = more accurate, slower) |
| `O(dt)` / `O(dt⁴)` | Error scaling: halving `dt` cuts Euler error 2× vs RK4 error 16× |
| `RK4` | 4th-order Runge-Kutta (accurate stepper averaging 4 slope estimates) |
| `θ`, `θ̇`, `θ̈`, `ω`, `L`, `g` | Pendulum angle, speed, acceleration, length, and gravity (`g = 9.81 m/s²`) |

---

## 5. Next Module

← [[Function, Limits & Derivatives]]  |  **Next:** [[Linear Algebra & 3D Transforms]] — Add 3D coordinate frames, rotations, and matrix chains.


---

<!-- [6/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Sim Intuition/C# & Simulation Loop (Unity).md -->

# C# & Simulation Loop (Unity — Lean Intuition Track)

*1-Week Module · Module A (Sim Intuition) · Goal: Map Unity's FixedUpdate, Transform, and Rigidbody concepts straight to MuJoCo & ROS 2*

## 1. Introduction

Unity's core simulation ideas (`FixedUpdate`, local vs world space, `Transform`, `Rigidbody`, quaternions) translate directly to **MuJoCo**, **Isaac Sim**, and **ROS 2 TF2** (coordinate-frame tracking). This lean track bridges game-engine intuition to real physics simulation for the **Sim → Humanoid** progression — helping you debug frames, inertias, and fixed-`dt` control loops before touching MuJoCo or `ros2_control`.

> **Scope guard:** Skip UI/game-design polish (`Kitchen Chaos`); run MuJoCo in parallel.

### `Update()` vs `FixedUpdate()`

- `Update()` runs once per **render frame** (variable FPS → inconsistent physics).
- `FixedUpdate()` runs at a **constant tick** (e.g., 50 Hz, `dt = 0.02 s` fixed time step) — the same separation used in MuJoCo, Isaac Sim, and `ros2_control`.

**Read / clone:** [Sebastian Lague — YouTube Channel](https://www.youtube.com/c/SebastianLague/videos) · [A* Pathfinding Series (E01)](https://www.youtube.com/watch?v=-L-WgKMFuhE)

## 2. Quickstart — Jump Straight to What We're Building

See the exact difference between variable render `dt` and fixed physics `dt` in a 5-line Python mirror of Unity's loop:

```python
x_var, x_fix = 1.0, 1.0
for dt in [0.067, 0.008, 0.067, 0.008]:  # alternating 15 FPS vs 120 FPS
    x_var -= 10.0 * x_var * dt
    x_fix -= 10.0 * x_fix * 0.02
print(f"variable Update x={x_var:.3f}  |  fixed 50Hz FixedUpdate x={x_fix:.3f}")
```

**Expected output:** `variable Update` swings wildly when FPS jitters, while `fixed 50Hz FixedUpdate` smoothly decays to `0.410`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — C# for Sim *(Part 1 slice)*

- [ ] Watch the classes, structs, and methods slice (**0:00–0:45**) of [Code Monkey — C# Course](https://www.youtube.com/watch?v=pReR6Z9rK-o) *(cap at `<= 55m` per session; skip game UI sections)*.
- [ ] Distinguish `MonoBehaviour` (Unity script base), value types (`Vector3`, `Quaternion` — copied directly), and reference types (`Transform`, `GameObject` — point to scene objects).
- [ ] Complete **Ex 1** to log both world and local positions.

> **Why it matters:** Every robot simulator passes around 3D positions and rotations; knowing value vs reference types avoids sneaky frame bugs.

**Try it:**

- [ ] **Ex 1 (Local vs World Vectors):** Spawn a parent cube (robot torso) and child cube (arm). Rotate the parent 45° and log both `child.position` (world frame) and `child.localPosition` (torso frame) — that's literally **TF2** (transform tracking) in ROS 2!

> **Solution (Ex 1):** [[C# & Simulation Loop (Unity) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~50 min) — Unity Loop & Physics *(Part 1 slice)*

- [ ] Cover `Transform` / `Rigidbody` / `FixedUpdate` (**0:00–0:40** slice) in [Code Monkey — Unity Course](https://www.youtube.com/watch?v=AmGSEH7QcDg) + 1 short clip on [Sebastian Lague](https://www.youtube.com/c/SebastianLague/videos).
- [ ] Focus on the fixed physics accumulator (`0.02s` step) and `localPosition` vs `position` (same parent-child idea as `TF2`).
- [ ] Complete **Ex 2–3**; you are ready for A* or MuJoCo.

> **Why it matters:** Stable control policies depend on deterministic fixed-`dt` physics — never tie forces to screen refresh speed.

**Try it:**

- [ ] **Ex 2 (Break Physics):** Apply a spring force inside `Update()` vs `FixedUpdate()` while varying `Application.targetFrameRate` between 15 and 120 FPS (frames per second). Observe the instability in `Update()`.

> **Solution (Ex 2):** [[C# & Simulation Loop (Unity) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Transition Bridge):** Map 5 Unity concepts to their robotics equivalents: `Transform` → TF frame / `mjBody`, `Rigidbody` → link inertia, `ConfigurableJoint` → MJCF joint, `Raycast` → LiDAR beam, `FixedUpdate` → `mj_step` (one MuJoCo physics step).

> **Solution (Ex 3 (Complete Robotics Translation Table)):** [[C# & Simulation Loop (Unity) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Update()` / `FixedUpdate()` | Render loop (variable speed) vs physics loop (steady fixed tick) |
| `FPS` | Frames per second (how often the screen redraws) |
| `Hz` | Ticks per second (e.g., `50 Hz` means 50 physics updates per second) |
| `dt` | Fixed time step between physics updates (e.g., `0.02 s` at `50 Hz`) |
| `TF2` | ROS 2 system that tracks where every robot part is in 3D space |
| `Transform` | An object's 3D pose (position + rotation) relative to its parent |
| `Rigidbody` | Physics body holding mass, center of mass, and inertia |
| `Quaternion` | 4-number 3D rotation that avoids gimbal-lock flipping errors |
| `MonoBehaviour` | Base Unity script class that hooks into `Start`, `Update`, and `FixedUpdate` |
| `URDF` | Unified Robot Description Format (XML file used by ROS 2) |
| `MJCF` | MuJoCo XML format describing robot links, joints, and sensors |
| `Raycast` / `LiDAR` | Straight invisible beam measuring distance to the first hit surface |

## 5. Next Module

← [[Statistics & ML Math (ISLP)]]  |  **Next:** [[A-Star Pathfinding & Grids (Sebastian Lague)]] — Apply grid representations to collision-free path planning with A*.


---

<!-- [7/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Sim Intuition/A-Star Pathfinding & Grids (Sebastian Lague).md -->

# A* Pathfinding & Grids (Sebastian Lague)

*1-Week Module · Module A (Sim Intuition) · Goal: Build heap-accelerated 8-connected A* with Nav2-style obstacle inflation*

## 1. Introduction

**ROS 2 Nav2** (the robot navigation stack) and **PythonRobotics** plan collision-free routes using graph search (`Dijkstra`, `A*`, `Hybrid A*`). Every cell gets a priority score `f(n) = g(n) + h(n)` that balances distance already traveled with an estimate of distance left. Understanding occupancy grids, admissible heuristics, and obstacle inflation gives you direct intuition for mobile navigation and collision-free motion planning inside the **Sim → Humanoid** progression.

**Read / clone:** [Sebastian Lague — A* Pathfinding E01 (Algorithm Explanation)](https://www.youtube.com/watch?v=-L-WgKMFuhE) · [PythonRobotics Path Planning Examples](https://github.com/AtsushiSakai/PythonRobotics)

## 2. Quickstart — Jump Straight to What We're Building

Compute the A* priority score `f(n) = g(n) + h(n)` for two candidate grid cells in 4 lines of Python:

```python
import math
start, goal = (0, 0), (6, 8)
for cell, g in [((1, 0), 1.0), ((1, 1), math.sqrt(2))]:
    h = math.hypot(goal[0] - cell[0], goal[1] - cell[1])
    print(f"cell={cell}  g={g:.2f}  h={h:.2f}  f={g + h:.2f}  (lower wins)")
```

**Expected output:** `cell=(1, 1)` gets the lower `f` score (`10.02` vs `10.43`) so A* explores the diagonal step first.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Intuition & Grid

- [ ] Watch [E01: Explanation](https://www.youtube.com/watch?v=-L-WgKMFuhE) + [E02: Node Grid](https://www.youtube.com/watch?v=nhiFx28e7JY) (keep [PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics) open).
- [ ] Trace `g(n)` (cost so far), `h(n)` (estimated cost left), `f = g + h` (total score), open/closed sets, and parent pointers on a 4×4 grid by hand.
- [ ] Start **Ex 1** (8-connected `A*` on a 20×20 grid).

> **Why it matters:** Seeing `g(n)` guarantee the shortest path while `h(n)` aims the search makes `ROS 2 Nav2` feel transparent instead of magical.

**Try it:**

- [ ] **Ex 1 (Watch + Implement):** Follow Sebastian Lague's A* E01–E03 in Unity *or* implement A* on a 20×20 NumPy occupancy grid (0 = free, 1 = wall) in Python.

> **Solution (Ex 1 (Complete 8-Connected A* in Python)):** [[A-Star Pathfinding & Grids (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — Heap Speedup

- [ ] Watch [E03: Implementation](https://www.youtube.com/watch?v=mZfyt03LDH4) + [E04: Heap Optimization](https://www.youtube.com/watch?v=3Dw5d7PlcTM).
- [ ] Compare a plain list scan (`O(V²)`, slow as map size `V` grows) against a `heapq` min-heap (`O(log V)` per push/pop).
- [ ] Finish **Ex 1–2** and print expanded-node counts for `h=0`, `h`, and `5h`.

> **Why it matters:** Real robot maps have thousands of cells; swapping a linear scan for a heap keeps planning fast enough to run live.

**Try it:**

- [ ] **Ex 2 (Compare Heuristics):** Run your A* with (a) `h = 0` (Dijkstra, blind shortest-path search), (b) Manhattan/Euclidean `h` (straight-line/grid distance estimate), and (c) `h * 5` (weighted/greedy, trades optimality for speed). Log **nodes expanded** and **path length** for each!

> **Solution (Ex 2):** [[A-Star Pathfinding & Grids (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~35 min) — Nav2 Costmaps

- [ ] Watch the first 10m of [E10: Threading](https://www.youtube.com/watch?v=TFyEWDMQUKc) + the costmap section (`<= 25m` slice) of [Articulated Robotics — Nav2](https://www.youtube.com/watch?v=jkoGkAd0GYk).
- [ ] Inflate obstacles by `robot_radius + margin` (padding every wall so the robot center stays safe).
- [ ] Finish **Ex 3** so the planned path curves cleanly around corners with clearance.

> **Why it matters:** A grid planner treats the robot as a single dot unless you inflate obstacles to match the robot's physical footprint.

**Try it:**

- [ ] **Ex 3 (Inflation Radius):** Robots aren't 1-pixel dots! Inflate every obstacle cell by 1–2 cells (just like **Nav2 costmaps**, padded safety maps) and watch the planner safely hug corners with clearance.

> **Solution (Ex 3):** [[A-Star Pathfinding & Grids (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ROS 2 Nav2` | Standard navigation toolkit for moving mobile robots around obstacles |
| `A*` / `Dijkstra` | Shortest-path grid search algorithms (`Dijkstra` is `A*` with no goal guess) |
| `g(n)` | Exact distance traveled so far from the start to cell `n` |
| `h(n)` | Heuristic: estimated distance left from cell `n` to the goal |
| `f(n)` | Total priority score (`g(n) + h(n)`); lowest `f(n)` is checked next |
| `Admissible heuristic` | A goal estimate that never guesses higher than the true shortest distance |
| `Open / closed set` | Cells waiting to be checked (`open`) vs already finished (`closed`) |
| `Parent pointer` | Link from each cell back to the neighbor it came from, used to rebuild the path |
| `O(V²)` / `O(log V)` | How runtime grows with total cell count `V` (linear scan vs fast heap lookup) |
| `heapq` | Python min-heap tool that pops the smallest `f(n)` cell quickly |
| `Occupancy grid` | 2D map where `0` means free space and `1` means an obstacle |
| `Costmap` / `inflation radius` | Map that pads obstacles outward so a real-sized robot keeps clearance |

## 5. Next Module

← [[C# & Simulation Loop (Unity)]]  |  **Next:** [[Procedural Physics & Neural Nets (Sebastian Lague)]] — Explore emergent physics, swarms, and scratch-built neural nets.


---

<!-- [8/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B1 - ROS 2 & Systems/ROS 2 Jazzy Core.md -->

# ROS 2 Jazzy Core (`ros2/ros2`)

> [!important] 2027 Container Standard ([[2027-2028 Master Plan]])
> Run **ROS 2 Jazzy in Docker** as your pinned environment (supported to May 2029). Move to Lyrical only once your packages support it.


*1-Week Module · Module B1 · Goal: Connect perception, planning, simulation, and motor nodes cleanly across machines with ROS 2 Jazzy*

## 1. Introduction

**ROS 2** (Robot Operating System 2) connects perception, planning, simulation, and motors across separate programs and computers (such as your **LOQ laptop ↔ Raspberry Pi 5**).

- **Topic (Pub/Sub):** Continuous broadcast streams (camera 30 Hz, **IMU** [inertial sensor] 200 Hz, joint states 500 Hz).
- **Service (Req/Res):** Quick one-shot **RPC** (Remote Procedure Call — e.g., *"reset simulation"*).
- **Action (Goal/Feedback/Result):** Long-running, cancelable tasks with progress feedback (e.g., *"walk to kitchen"*).

**How this builds toward Sim → Humanoid:** Your final humanoid won't be one giant Python script—it's a distributed graph of camera, policy, control, and motor nodes communicating reliably over DDS. Mastering topics, QoS, and MCAP bags now gives you the nervous system for everything that follows.

**Read / clone:** [ROS 2 GitHub (`ros2/ros2`)](https://github.com/ros2/ros2) · [Official ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) · [Basic Concepts (Nodes, Topics, Services, Actions)](https://docs.ros.org/en/jazzy/Concepts/Basic.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Verify ROS 2 Jazzy is alive and watch messages flow in 2 commands (works natively or inside the `osrf/ros:jazzy-desktop` Docker container):

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_cpp talker & ros2 topic echo /chatter --once
```
**Expected output:** `data: 'Hello World: 1'` printed once from `/chatter`, proving DDS discovery and Pub/Sub work.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — CLI & First Node

- [ ] Watch [Crash Course](https://www.youtube.com/watch?v=0trcdQh0F7I) *(first 30 min)* + [First ROS 2 Node](https://www.youtube.com/watch?v=c5DRTN2b2kY).
- [ ] **Focus:** Topics vs Services vs Actions, **DDS** (ROS 2's messaging layer), `ROS_DOMAIN_ID`, and the `ros2` **CLI** (terminal tools).
- [ ] **Done:** **Ex 1** (`turtlesim` + `rqt_graph`) completed without docs.

> **Why it matters:** Being fluent with `ros2 node/topic/service` lets you debug any broken robot pipeline in seconds before touching code.

**Try it:**

- [ ] **Ex 1 (CLI Mastery):** Install ROS 2 Jazzy (Ubuntu 24.04 or Docker) and complete the official *Beginner: CLI tools* tutorials (`turtlesim`, `rqt`, `ros2 node/topic/service`).

> **Solution (Ex 1):** [[ROS 2 Jazzy Core — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~50 min) — Python Pub/Sub (`rclpy`)

- [ ] Watch [Kevin Wood ROS 2 Course](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(Part 1: 0:00–0:50)*.
- [ ] **Focus:** `colcon build --symlink-install`, `create_timer`, and publishing `sensor_msgs/JointState`.
- [ ] **Done:** **Ex 2** (50 Hz pub/sub) runs cleanly.

> **Why it matters:** Every simulated and real robot streams joint angles over `/joint_states`—building this pair gives you a reusable test harness for all of Module B1.

**Try it:**

- [ ] **Ex 2 (First Pub/Sub):** Write a Python publisher sending simulated joint angles (`sin(t)`) at 50 Hz (updates/sec) and a subscriber computing angular velocity via finite differences (`(q - prev_q) / dt`).

> **Solution (Ex 2):** [[ROS 2 Jazzy Core — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~40 min) — QoS & Reliability Rules

- [ ] **Focus:** `RELIABLE` vs `BEST_EFFORT` **QoS** (Quality of Service delivery rules) and `KEEP_LAST` queue depth.
- [ ] **Done:** **Ex 3** (QoS `hz` comparison + intentional mismatch test).

> **Why it matters:** Mismatched QoS silently drops topics to 0 Hz — knowing why saves hours of debugging cameras and IMUs over Wi-Fi.

**Try it:**

- [ ] **Ex 3 (Latency & QoS):** Experiment with `RELIABLE` vs `BEST_EFFORT` **QoS** (delivery reliability policy) on a high-rate topic and measure actual Hz with `ros2 topic hz`.

> **Solution (Ex 3):** [[ROS 2 Jazzy Core — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~50 min) — Services, Launch & Composition

- [ ] Watch [Kevin Wood ROS 2 Course](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(Part 2: 0:50–1:40, ≤ 50 min)*.
- [ ] **Focus:** multi-node launch files, parameters, and workspace sourcing.
- [ ] **Done:** you can explain when to pick a Topic vs Service vs Action.

> **Why it matters:** Launch files turn a 6-terminal startup ritual into one reproducible command you can run on both your laptop and Raspberry Pi 5.

### Day 5 (~45 min) — `ros2 bag` MCAP Recording & Replay

- [ ] Skim [Articulated Robotics](https://www.youtube.com/@ArticulatedRobotics/playlists) & watch [First Robot Ep. 2](https://www.youtube.com/watch?v=Yfw8yvkbipw) *(≤ 30 min)*.
- [ ] **Focus:** `ros2 bag` **MCAP** recording/replay & offline debugging.
- [ ] **Done:** **Ex 4** (replay bag into `joint_vel_sub` with publisher stopped).

> **Why it matters:** Recording real sensor runs lets you debug crashes offline on your desk instead of chasing live hardware bugs.

**Try it:**

- [ ] **Ex 4 (ROS 2 Bag):** Record 10 seconds with `ros2 bag record -a`, kill the publisher, and replay it into your subscriber!

> **Solution (Ex 4):** [[ROS 2 Jazzy Core — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ROS 2` | Robot Operating System 2 — middleware gluing robot software modules together |
| `Jazzy` | ROS 2 Jazzy Jalisco — the Long-Term Support release for Ubuntu 24.04 |
| `LOQ` / `RPi 5` | Your Linux Lenovo LOQ laptop and Raspberry Pi 5 onboard computer |
| `Pub/Sub` (`Topic`) | Publish/Subscribe — continuous one-way broadcast stream on a named channel |
| `Service` (`Req/Res`) | Request/Response — quick one-shot call that waits for one reply |
| `Action` | Long-running, cancelable task with `Goal`, live `Feedback`, and final `Result` |
| `RPC` | Remote Procedure Call — asking another program/machine to run one function and return |
| `Hz` | Hertz (updates per second); `50 Hz` = 50 messages per second (`dt = 20 ms`) |
| `IMU` | Inertial Measurement Unit — sensor measuring acceleration and rotation rate |
| `DDS` | Data Distribution Service — underlying peer-to-peer network layer inside ROS 2 |
| `ROS_DOMAIN_ID` | Integer ID isolating groups of ROS 2 robots sharing the same network |
| `CLI` | Command-Line Interface — terminal tools like `ros2 topic list` and `ros2 node list` |
| `rqt_graph` | Visual GUI showing active nodes and the topic arrows linking them |
| `colcon build` | ROS 2 build tool; `--symlink-install` links Python files so edits apply without rebuilding |
| `QoS` | Quality of Service — delivery rules trading reliability against latency |
| `RELIABLE` / `BEST_EFFORT` | QoS modes: resend dropped packets vs skip drops for lower latency |
| `KEEP_LAST` / `depth` | Queue setting keeping only the newest `depth` messages |
| `MCAP` | Modern bag-file format used by `ros2 bag` to record and replay messages |
| `rclpy` | ROS 2's official Python client library |
| `JointState` | Standard message carrying joint names, positions, velocities, and efforts |
| `Twist` / `cmd_vel` | Standard velocity command message with linear (`x,y,z`) and angular (`x,y,z`) speeds |
| `q` / `dq/dt` / `dt` | Joint angle (`rad`) / angular velocity (`rad/s`) / elapsed time between samples |
| `X11` (`DISPLAY`) | Linux windowing socket mounted into Docker so GUI tools appear on screen |

---

## 5. Next Module

← [[Diffusion, Flow Matching & GenAI]]  |  **Next:** [[Modern C++ & CMake for Robotics]] — Drop those ROS 2 nodes into deterministic, low-latency Modern C++.


---

<!-- [9/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B1 - ROS 2 & Systems/Modern C++ & CMake for Robotics.md -->

# Modern C++ & CMake for Robotics

*1-Week Module · Module B1 · Goal: Build deterministic, zero-GC-pause C++17/20 & CMake nodes for ROS 2 and MuJoCo control loops*

## 1. Introduction

Research prototypes use Python and PyTorch, but **production control loops** (at DeepMind, Figure, Boston Dynamics, and inside MuJoCo and `ros2_control`) run in **Modern C++ (C++17/20)** for predictable timing and zero garbage-collection pauses.

At **500 Hz** (one 2 ms tick every cycle), a single 15 ms Python **GC** (garbage collection) pause drops 7 ticks and topples a humanoid. Modern C++ avoids that with **RAII** (deterministic scope cleanup), stack allocation, and smart pointers (`std::unique_ptr`, `std::shared_ptr`).

**How this builds toward Sim → Humanoid:** Every real-time layer between your AI policy and a humanoid's actuators—`ros2_control`, `rclcpp`, and MuJoCo physics—runs in C++. Writing zero-allocation C++ now means your balance controller won't stall when it leaves simulation for real hardware.

**Read / clone:** [ROS 2 C++ Pub/Sub Tutorial](https://docs.ros.org/en/jazzy/Tutorials.html) *(Beginner Client Libraries — C++)* · [ROS 2 Composable Nodes & Real-Time Demos](https://docs.ros.org/en/jazzy/Tutorials/Demos.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Before diving into Day 1, compile and run this 10-line zero-allocation 1 kHz timing heartbeat—a taste of the jitter benchmark you'll complete by the end of the week:

```cpp
// quick_tick.cpp
#include <chrono>
#include <iostream>
int main() {
  using clk = std::chrono::steady_clock;
  auto next = clk::now();
  double max_us = 0.0;
  for (int i = 0; i < 500; ++i) {
    next += std::chrono::milliseconds(1);
    while (clk::now() < next) {}
    double us = std::chrono::duration<double, std::micro>(clk::now() - next).count();
    if (us > max_us) max_us = us;
  }
  std::cout << "500 ticks @ 1 kHz | max jitter = " << max_us << " us\n";
}
```
```bash
g++ -std=c++17 -O2 quick_tick.cpp -o quick_tick && ./quick_tick
```
**Expected output:** `500 ticks @ 1 kHz | max jitter = 0.8 us` (exact value varies slightly on non-RT Linux, typically `< 5 µs`).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — C++ Essentials: Refs, Const & RAII

- [ ] Watch [freeCodeCamp C++ Course](https://www.youtube.com/watch?v=vLnPwxZdW4Y) *(Part 1: selected refs/pointers & functions segments, ≤ 30 min)* and [The Cherno Intro](https://www.youtube.com/watch?v=18c3MTX0PK0).
- [ ] **Focus:** `const double&` (zero-copy read-only ref), stack vs heap, and **RAII** (scope-bound cleanup).
- [ ] **Done:** **Ex 2** compiles clean under `-Wall -Wextra -Werror`.

> **Why it matters:** A single accidental copy or heap allocation (`new`/`malloc`) inside a 500–1000 Hz loop can stall a real robot joint mid-step.

**Try it:**

- [ ] **Ex 2 (Smart Pointers & Const Ref):** Write a C++ `PIDController` (Proportional-Integral-Derivative feedback loop) class accepting `const double&` references and storing a pre-allocated buffer (zero `new`/`malloc` inside `update()`!).

> **Solution (Ex 2):** [[Modern C++ & CMake for Robotics — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — Smart Pointers & Project Setup

- [ ] Watch [freeCodeCamp C++ Course](https://www.youtube.com/watch?v=vLnPwxZdW4Y) *(Part 2: classes/RAII/smart pointers segments, ≤ 30 min)* and [Project Setup](https://www.youtube.com/watch?v=5glH8dGoeCA).
- [ ] **Focus:** `std::unique_ptr` (sole-owner smart pointer), `std::shared_ptr` (used by ROS 2 callbacks), and pre-allocated `std::array` / `reserve`.
- [ ] **Done:** You can explain when to pick `std::unique_ptr` vs `std::shared_ptr` vs a plain reference in a control node.

> **Why it matters:** Smart pointers eliminate memory leaks and dangling pointers in long-running robot nodes without paying Python's GC pause penalty.

### Day 3 (~45 min) — Modern CMake & `ament_cmake`

- [ ] Watch [CMake Practical Guide](https://www.youtube.com/watch?v=IBgfeZME2Vw), skim [CMake Tutorial](https://www.youtube.com/watch?v=A735Y4kMIPM) *(first 20 min)* & [Modern CMake](https://www.youtube.com/watch?v=JnuqMEC7p9E) *(first 20 min)*.
- [ ] **Focus:** `add_executable`, `target_include_directories`, `ament_target_dependencies`, and `install(TARGETS ...)`.
- [ ] **Done:** `CMakeLists.txt` understood & **Ex 1** builds cleanly.

> **Why it matters:** Nearly every C++ robotics library (`rclcpp`, MuJoCo, `ros2_control`) builds with CMake — knowing target wiring saves hours of linker errors.

**Try it:**

- [ ] **Ex 1 (Port Your ROS 2 Node):** Rewrite your Python joint-angle publisher/subscriber from [[ROS 2 Jazzy Core]] in **C++** using `rclcpp` (ROS 2's C++ library), `CMakeLists.txt`, and `colcon build`.

> **Solution (Ex 1):** [[Modern C++ & CMake for Robotics — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~45 min) — `rclcpp` & Jitter Bench

- [ ] Port your [[ROS 2 Jazzy Core]] Python node to C++ using `rclcpp` (ROS 2 C++ client library) and benchmark loop jitter vs Python.
- [ ] **Focus:** monotonic `std::chrono::steady_clock` & `p99`/`max` latency spikes.
- [ ] **Done:** **Ex 1** & **Ex 3** complete with `p50`/`p99`/`max` recorded.

> **Why it matters:** Measuring real tail latency (`p99`/`max`) turns "C++ is faster" from a slogan into hard timing data you can verify on your own machine.

**Try it:**

- [ ] **Ex 3 (Benchmark Loop Jitter):** Measure max/`p99` (worst 1%) loop latency of a 1 kHz control loop in Python vs C++ over 10,000 ticks and compare worst-case spikes.

> **Solution (Ex 3):** [[Modern C++ & CMake for Robotics — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~25 min) — Review & C++ ↔ Python Interop Check

- [ ] Run your Python `joint_vel_sub` alongside the C++ `joint_pub` over DDS and confirm identical `dt ≈ 20.0 ms` and `dq/dt ≈ cos(t)`.
- [ ] **Focus:** strict warnings (`-Wall -Wextra -Wpedantic`), zero heap allocations in hot loops, and target-based CMake hygiene.
- [ ] **Done:** Week 1 artifact checklist signed off before moving to URDF & TF2.

> **Why it matters:** Real robotics stacks mix Python (AI policies, tooling) with C++ (control, hardware drivers) seamlessly over DDS—proving both talk cleanly locks in the pattern.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `C++17/20` | Modern C++ language versions (2017 and 2020) with safer memory tools and cleaner syntax |
| `GC` | Garbage Collection — automatic background memory cleanup (like Python's) that causes sudden pauses |
| `Hz` | Hertz (cycles per second); `500 Hz` = 500 loop updates every second |
| `ms` / `µs` (`us`) | Milliseconds (thousandths of a second) / microseconds (millionths of a second) |
| `RAII` | Resource Acquisition Is Initialization — tying memory or device cleanup to a variable's scope so it happens deterministically |
| `const double&` | Read-only reference to a decimal number — avoids copying data and prevents accidental edits |
| `std::unique_ptr` / `std::shared_ptr` | Smart pointers that free memory automatically (sole owner vs shared ownership) |
| `SharedPtr` / `ConstSharedPtr` | ROS 2 shorthand aliases for `std::shared_ptr` (writable vs read-only shared message) |
| `std::array` / `reserve` | Fixed-size stack buffer / pre-allocating memory ahead of time so loops never stall on the heap |
| `new` / `malloc` | Manual heap memory requests that can cause unpredictable stalls in real-time loops |
| `CMake` / `CMakeLists.txt` | Build-system generator and its config file listing how to compile and link C++ code |
| `ament_cmake` | ROS 2's CMake helper layer for building and installing C++ robot packages |
| `colcon build` | ROS 2's command-line builder that compiles packages in your workspace |
| `rclcpp` | ROS 2's official C++ client library for nodes, publishers, subscribers, and timers |
| `DDS` | Data Distribution Service — the peer-to-peer messaging layer underneath ROS 2 |
| `Pub/Sub` | Publish/Subscribe — one-way streaming pattern between senders and listeners on named topics |
| `ros2_control` | ROS 2's standard hardware abstraction and controller framework |
| `MuJoCo` | Fast physics simulator widely used in robotics and RL research |
| `RCLCPP_INFO` | ROS 2 C++ logging macro that prints timestamped info lines |
| `std::chrono::steady_clock` | Monotonic C++ clock that only moves forward, safe for measuring elapsed durations |
| `p50` / `p99` / `max` | Latency percentiles: median (50%), worst 1% (99%), and single worst spike |
| `jitter` | Timing drift — how late a loop wakes up compared to its ideal scheduled tick |
| `RT` (Non-RT Linux) | Real-Time — standard desktop Linux isn't strict real-time, so rare OS spikes still appear |
| `q` / `dq/dt` / `dt` | Joint angle (`rad`) / joint angular velocity (`rad/s`) / time step between samples |
| `rad` / `rad/s` | Radians (angle unit; π rad = 180°) / radians per second (rotational speed) |
| `PID` | Proportional-Integral-Derivative controller — classic feedback loop driving error to zero |
| `kp` / `ki` / `kd` / `u_max` | PID tuning gains (proportional, integral, derivative) and max actuator output clamp |
| `-Wall -Wextra -Werror` | Compiler flags enabling strict warnings (`-Wpedantic` too) and treating warnings as errors |
| `-O2` | Compiler optimization level producing fast, realistic runtime performance |

---

## 5. Next Module

← [[ROS 2 Jazzy Core]]  |  **Next:** [[URDF, TF2 & RViz2]] — Describe physical robot bodies, joints, and live frame trees.


---

<!-- [10/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B1 - ROS 2 & Systems/URDF, TF2 & RViz2.md -->

# URDF, TF2 & RViz2

*1-Week Module · Module B1 · Goal: Model a multi-link robot arm in URDF, inspect its live TF2 frame tree, and compare URDF with MuJoCo MJCF*

## 1. Introduction

**URDF** (Unified Robot Description Format) describes a robot's links, joints, masses, and collision shapes; **TF2** tracks live 3D frame transforms over time; **RViz2** displays the robot and sensors in 3D.

Think of the **TF Tree** as a family tree of coordinate frames:

`odom → base_link → torso → shoulder → elbow → wrist → gripper_tip`

Query `gripper_tip` in `camera_optical_frame`, and **TF2** chains every timestamped **4×4 transform** (rotation + translation matrix) along the tree automatically.

**How this builds toward Sim → Humanoid:** Every simulator (Gazebo, Isaac Sim, MuJoCo), planner (MoveIt 2), and visualizer reads your robot's geometry and mass from URDF/MJCF. Getting frame conventions and inertias right once prevents silent bugs in every downstream controller and RL policy.

**Read / clone:** [ROS 2 Jazzy — Building a Visual Robot Model with URDF](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/Building-a-Visual-Robot-Model-with-URDF-from-Scratch.html) · [ROS 2 Jazzy — Intermediate Tutorials (TF2 & RViz)](https://docs.ros.org/en/jazzy/Tutorials/Intermediate.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Validate a URDF and immediately see the root-to-tip frame chain:

```bash
check_urdf ~/ros2_ws/my_arm.urdf
ros2 launch urdf_tutorial display.launch.py model:=$HOME/ros2_ws/my_arm.urdf
```
**Expected output:** `Successfully Parsed XML` with `root Link: base_link`, and RViz2 opens with interactive joint sliders moving the 3-link arm.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — URDF Basics & RViz2

- [ ] Watch [URDF Modeling (Jazzy)](https://www.youtube.com/watch?v=Nwr4VvJ17uM), skim [URDF Basics](https://www.youtube.com/watch?v=6vW-iJil6q4) & URDF/RViz in [Kevin Wood ROS 2](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(relevant segment, ≤ 20 min)*.
- [ ] **Focus:** `<visual>`/`<collision>`/`<inertial>`, `<origin>` vs `<axis>`, and joint types (`revolute` vs `fixed`).
- [ ] **Done:** **Ex 1** sliders move `my_arm.urdf` in RViz2.

> **Why it matters:** Every simulator, motion planner, and visualizer in ROS 2 reads the exact same URDF — one typo in mass or joint axis breaks everything downstream.

**Try it:**

- [ ] **Ex 1 (Build a 3-Link Arm URDF):** Create a `my_arm.urdf` with base + 2 revolute (hinge) joints + a camera link, and drag sliders in `joint_state_publisher_gui` inside **RViz2** (ROS 2 3D viewer).

> **Solution (Ex 1):** [[URDF, TF2 & RViz2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — TF2 & `robot_state_publisher`

- [ ] Watch [TF/TF2 Explained](https://www.youtube.com/watch?v=_t4HZ8r_qFM) + [URDF TFs with RSP](https://www.youtube.com/watch?v=V_C8Cmv4fgk).
- [ ] **Focus:** single-parent tree, `/tf` vs `/tf_static`, and camera **optical frame** (`Z` fwd, `X` right, `Y` down).
- [ ] **Done:** **Ex 2** `view_frames` shows one root tree down to `camera_optical_frame`.

> **Why it matters:** 80% of "my robot's camera points backward" bugs come from forgetting the `REP-103` optical frame rotation.

**Try it:**

- [ ] **Ex 2 (Inspect the TF Tree):** Generate a live **TF** (coordinate-frame) graph PDF (`ros2 run tf2_tools view_frames`) and verify there are no disconnected roots or cycles.

> **Solution (Ex 2):** [[URDF, TF2 & RViz2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~35 min) — Xacro Macros & Reusable Links

- [ ] Watch [URDF, Xacro & tf2](https://www.youtube.com/watch?v=tEVa6h8OxgQ).
- [ ] **Focus:** replacing repeated `<link>` blocks with `xacro` properties and macros.
- [ ] **Done:** you can explain why humanoids use `xacro` for mirrored left/right arms and legs.

> **Why it matters:** Hand-editing 30 duplicate humanoid links guarantees typos; `xacro` lets you parameterize link lengths, masses, and left/right signs once.

### Day 4 (~30 min) — URDF vs MuJoCo MJCF

- [ ] **Focus:** `check_urdf`, `tf2_echo`, and **URDF** vs MuJoCo **MJCF** (XML format).
- [ ] **Done:** **Ex 3** complete (3 differences memorized).

> **Why it matters:** ROS 2 stacks speak URDF/xacro while RL simulators like MuJoCo speak MJCF — knowing how they differ prevents silent angle-unit and inertia bugs.

**Try it:**

- [ ] **Ex 3 (URDF → MJCF Awareness):** Compare a simple URDF side-by-side with a MuJoCo XML (`.xml` **MJCF**, MuJoCo's native format) file from `mujoco_menagerie` — list 3 differences (e.g., collision/inertial defaults, actuator definitions, closed kinematic loops).

> **Solution (Ex 3):** [[URDF, TF2 & RViz2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~20 min) — Frame & Inertia Sanity Check

- [ ] Double-check `my_arm.urdf` visually in RViz2 with **TF** axes enabled and confirm every joint rotates around the expected axis (`+Y` pitch).
- [ ] **Focus:** matching `<visual>`, `<collision>`, and `<inertial>` origins before attaching controllers.
- [ ] **Done:** Clean, validated URDF ready for `ros2_control`.

> **Why it matters:** Catching a misaligned inertia or flipped joint axis in RViz2 takes 30 seconds; catching it on a powered robot arm costs a broken gearbox.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `URDF` | Unified Robot Description Format — XML file defining rigid parts (links), joints, and inertia |
| `TF2` | Transform Library 2 — ROS 2 system maintaining a live tree of timestamped 3D coordinate frames |
| `RViz2` | ROS 2's built-in 3D visualizer for robot models, sensors, and coordinate axes |
| `4×4 transform` | Homogeneous matrix combining 3D rotation and translation between two frames |
| `<visual>` / `<collision>` / `<inertial>` | URDF tags for appearance, simplified collision shape, and mass/inertia properties |
| `<origin>` / `<axis>` | Position/angle offset (`xyz` m, `rpy` rad) and the axis a joint rotates or slides around |
| `xyz` / `rpy` | 3D offset in meters / Roll-Pitch-Yaw rotations in radians (`1.5708 rad ≈ 90°`) |
| `ixx`, `iyy`, `izz`, `ixy`, `ixz`, `iyz` | Moments and products of inertia — how mass resists rotation around each axis |
| `revolute` / `fixed` | Joint types: rotates within limits vs rigidly welded together |
| `robot_state_publisher` (`RSP`) | Node reading URDF + joint angles and publishing live frame transforms to TF2 |
| `/tf` vs `/tf_static` | Moving joint transforms (continuous stream) vs fixed mounts (published once) |
| `REP-103` / `optical frame` | ROS axis standard: body frames use X-fwd/Z-up; camera optical frames use Z-fwd, X-right, Y-down |
| `joint_state_publisher_gui` | Slider GUI to manually move joints and test a URDF in RViz2 |
| `check_urdf` / `view_frames` / `tf2_echo` | CLI tools to validate URDF, draw the TF tree PDF, and print the transform between two frames |
| `xacro` | XML Macros — templating tool adding variables, math, and reusable blocks to simplify URDFs |
| `MJCF` | MuJoCo XML format — native MuJoCo robot description supporting closed loops and actuators |
| `mujoco_menagerie` | Google DeepMind's library of ready-to-use MJCF models for real robots |
| `solref` / `solimp` / `condim` | MuJoCo contact-solver settings tuning stiffness, softness, and friction dimensions |
| `inertiafromgeom="auto"` | MuJoCo attribute auto-calculating mass/inertia from geometry shapes |
| `rad` | Radians (angle unit; `π rad = 180°`) |

---

## 5. Next Module

← [[Modern C++ & CMake for Robotics]]  |  **Next:** [[ros2_control & Hardware Interfaces]] — Abstract motor drivers cleanly behind hardware-agnostic controllers.


---

<!-- [11/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B2 - Control & Robotics Math/Modern Robotics (Kinematics & Dynamics).md -->

# Modern Robotics + Robotics Toolbox Hub (Ch. 2–13)

*1-Week Hub Module · Module B2 · Goal: Set up `RTB` once, see the Ch. 2–13 mental map, and launch straight into MR Parts 1–4*

## 1. Introduction

This hub tracks every *Modern Robotics* lecture (Chapters 2–13) alongside short Python labs that let you test each formula on real simulated robots.

> **How it works:** Every individual Northwestern *Modern Robotics* lecture (Ch. 2–13) is its own **checkable milestone** inside Parts 1–4 (~5–10 min per video). Right below each chapter, you get a tiny, beginner-friendly **`robotics-toolbox-python` (`RTB`)** follow-up — plus links to **`PythonRobotics`** (`AtsushiSakai/PythonRobotics`) where visual planning/localization scripts shine (Ch. 9, 10, 13).

**Quick Mental Model:**

```
Ch. 2–4: Where is the hand?         (FK: q → T)
Ch. 5–7: How fast / how hard?       (J: q̇ → V, τ = JᵀF, IK: T → q)
Ch. 8–9: What torques move it?      (Dynamics + smooth paths)
Ch. 10–13: Plan, control, grasp, drive
```

**How this builds toward Sim → Humanoid:** Instead of treating kinematics, dynamics, and control as dry textbook theory, this 4-part series wires every equation directly into Python robot models (`Panda`, `Puma560`) so you recognize the exact math inside MuJoCo, MoveIt 2, and whole-body humanoid controllers.

---

## 2. Quickstart — Jump Straight to What We're Building

Install `robotics-toolbox-python` (or open the zero-install JupyterLite link in the [RTB GitHub README](https://github.com/petercorke/robotics-toolbox-python)) and print a 7-DOF robot's 4×4 hand pose in 4 lines:

```bash
pip install roboticstoolbox-python[swift] matplotlib
```
```python
import roboticstoolbox as rtb
panda = rtb.models.Panda()
print("Panda qr pos (m):", panda.fkine(panda.qr).t.round(4))
```
**Expected output:** `Panda qr pos (m): [0.484  0.     0.4126]` (roughly half a meter in front of the base).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~25 min) — One-Time Setup & Sanity Check

- [ ] Install `roboticstoolbox-python[swift]` locally (Python >= 3.11) *or* bookmark the browser **JupyterLite** runner via the [RTB GitHub README](https://github.com/petercorke/robotics-toolbox-python).
- [ ] Optional analytic IK extra: `pip install roboticstoolbox-python[ik]` (adds SymPy).
- [ ] Bookmark the [Northwestern *Modern Robotics* Video & Book Resources](https://modernrobotics.northwestern.edu/nu-gm-book-resource/), [RTB Documentation](https://petercorke.github.io/robotics-toolbox-python/), and [[PythonRobotics Algorithms]].

> **Why it matters:** Getting `RTB` working once means every single follow-up script across Parts 1–4 runs in seconds with zero extra setup friction.

**Try it:**

- [ ] Run the 6-line hello-world below and verify both `SE3` (4×4 pose matrix) and `Panda` (7-joint arm model) load cleanly.

> **Solution (Sanity Check):** [[Modern Robotics (Kinematics & Dynamics) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~20 min) — Complete Ch. 2–13 Lecture Map

| Part | Chapters | Individual Lectures | Practical Follow-Up | Note |
|---|---|---|---|---|
| **Part 1** | **Ch. 2–4** | **22** checkable videos (7 + 11 + 4) | `RTB`: DOF/workspace, `SO3.Exp`, `SE3`, `twists()`, `ET`/`fkine()` | [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] |
| **Part 2** | **Ch. 5–7** | **13** checkable videos (7 + 4 + 2) | `RTB`: `jacob0`, `τ = JᵀF`, `manipulability`, `ik_LM`, `ikine_a` + 4-bar loop | [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]] |
| **Part 3** | **Ch. 8–9** | **18** checkable videos (11 + 7) | `RTB`: `gravload`, `inertia`, `rne`, `fdyn`, `jtraj`/`ctraj` + `PythonRobotics` | [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)]] |
| **Part 4** | **Ch. 10–13** | **49** checkable videos (11 + 13 + 13 + 12) | `RTB`: `PRMPlanner`, `p_servo` + form closure + `PythonRobotics` (`A*`, `RRT*`, `EKF`) | [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)]] |

> **Why it matters:** Seeing all 102 lectures grouped into 4 clear weekly modules keeps you moving forward without getting lost in textbook sprawl.

### Day 3 (~25 min) — Verified Chapter Quick Links (Ch. 2–3)

- [Foundations](https://modernrobotics.northwestern.edu/nu-gm-book-resource/foundations-of-robot-motion/)
- [2.4 Constraints](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-4-configuration-and-velocity-constraints/)
- [2.5 Workspace](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-5-task-space-and-workspace/)
- [Ch. 3 Rigid-Body Motions](https://modernrobotics.northwestern.edu/nu-gm-book-resource/introduction-to-rigid-body-motions/)
- [3.3.2 Twists](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-3-2-twists-part-1-of-2/)

> **Why it matters:** Bookmarking the key chapter entry points gives you a 1-click reference whenever a frame or twist symbol shows up later.

### Day 4 (~20 min) — Verified Chapter Quick Links (Ch. 4–9)

**Ch. 4–7**

- [Ch. 4 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-4-autoplay/)
- [Ch. 5 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-5-autoplay/)
- [Ch. 6 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-6-autoplay/)
- [Ch. 7 Closed Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/kinematics-of-closed-chains/)

**Ch. 8–9**

- [Ch. 8 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/)
- [Ch. 9 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/)

> **Why it matters:** Fast jump links for kinematics, IK, closed-chain linkages, dynamics, and trajectories.

### Day 5 (~20 min) — Verified Chapter Quick Links (Ch. 10–13)

- [Ch. 10 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-10-autoplay/)
- [11.1 Control Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-1-control-system-overview/)
- [12.1.7 Form Closure](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-7-form-closure/)
- [13.1 Wheeled Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-1-wheeled-mobile-robots/)

> **Why it matters:** Quick access to the final four chapters connecting planning, feedback control, grasping, and mobile robots—now jump straight into [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]].

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MR` | *Modern Robotics* textbook and video series by Northwestern University |
| `RTB` | Robotics Toolbox for Python (`robotics-toolbox-python`) |
| `PythonRobotics` | Collection of visual Python scripts for planning and localization demos |
| `DOF` | Degrees of freedom — independent numbers needed to describe a robot's pose |
| `C-space` | Configuration space — the list of all joint angles describing the robot |
| `FK` | Forward Kinematics (`q → T`) — joint angles to hand pose |
| `IK` | Inverse Kinematics (`T → q`) — target hand pose to joint angles |
| `SO(3)` / `SO3.Exp` | Set of 3D rotation matrices; `Exp` turns a spin axis/angle into a rotation |
| `SE(3)` / `SE3` | Set of 4×4 pose matrices (3D rotation + 3D position) |
| `T` / `T.t` | 4×4 transform/pose matrix / the `[x, y, z]` position inside `T` |
| `q` / `q̇` / `qr` | Joint angles / joint speeds / Panda arm's built-in ready pose |
| `twists()` | Returns each joint's screw axis (combined spin + linear motion line) |
| `ET` / `fkine()` | Elementary Transform (single shift or rotation) / computes Forward Kinematics |
| `J` / `Jᵀ` / `jacob0` | Jacobian matrix / transpose (swaps rows and columns) / base-frame Jacobian |
| `V` | Hand velocity vector (linear + angular speed, called a twist) |
| `τ` / `F` | Joint torque (motor twisting effort) / force-and-torque wrench at the hand |
| `manipulability` | Score for how easily the arm can move in every direction |
| `ik_LM` / `ikine_a` | Numerical IK solver (Levenberg-Marquardt) / analytic exact-formula IK |
| `gravload` / `inertia` | Gravity-hold torque / mass (inertia) matrix |
| `rne` / `fdyn` | Recursive Newton-Euler (fast torques) / forward dynamics (simulate motion) |
| `jtraj` / `ctraj` | Joint-space trajectory / Cartesian straight-line trajectory |
| `PRMPlanner` | Probabilistic Roadmap path planner around obstacles |
| `p_servo` | Proportional velocity servo controller (steers pose error to zero) |
| `A*` / `RRT*` | Grid shortest-path search / optimal Rapidly-exploring Random Tree planner |
| `EKF` | Extended Kalman Filter — fuses noisy sensors to track robot pose |
| `m` | Meters (distance unit) |

---

## 5. Next Module

← [[Linear Algebra & 3D Transforms]] · [[Rerun, Foxglove & MoveIt 2]]  |  **Next:** [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] → [[PID, LQR & State-Space Control]]


---

<!-- [12/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B2 - Control & Robotics Math/MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB).md -->

# MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)

*1-Week Module · Module B2 · Goal: Represent 3D rotations/poses without gimbal lock and compute forward kinematics (`q → T`) on real robot arms*

## 1. Introduction

This note covers Chapters 2–4 of *Modern Robotics*: describing a robot's joint angles, representing 3D rotations and poses without gimbal lock, and computing where the hand lands.

> **How to use:** Check off **every individual lecture** as you watch it (~5–10 min each), then run the tiny `robotics-toolbox-python` (`RTB`) follow-up right underneath to see the math move.

> [!tip] Vector order cheat-sheet & Python basics
> *Modern Robotics* puts angular first: `[ω, v]`. Peter Corke's `RTB` / `spatialmath` puts linear first: `[v, ω]`. Need the 8 `NumPy`/`Matplotlib` basics first? Skim [[NumPy & Matplotlib — Bare-Minimum Toolkit]].

**How this builds toward Sim → Humanoid:** Every humanoid joint, camera mount, IMU frame, and target grasp pose lives in `SO(3)` / `SE(3)`. Knowing `C-space` and Forward Kinematics (`FK`) is how you map raw encoder angles into exact 3D hand and foot positions in the world.

---

## 2. Quickstart — Jump Straight to What We're Building

Compute a real 7-DOF Franka Panda arm's exact 3D hand position from its ready joint angles in 4 lines:

```python
import roboticstoolbox as rtb
panda = rtb.models.Panda()
T = panda.fkine(panda.qr)
print("Panda hand (m):", T.t.round(3))
```
**Expected output:** `Panda hand (m): [0.484 0.    0.413]` (roughly half a meter straight in front of the base).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Chapter 2: Configuration Space

*Big idea: How many independent numbers (`DOF` = degrees of freedom) do you need to describe where every part of the robot is? That list of numbers is its `C-space` (configuration space).*

- [ ] [Foundations of Robot Motion](https://modernrobotics.northwestern.edu/nu-gm-book-resource/foundations-of-robot-motion/)
- [ ] [2.1. Degrees of Freedom of a Rigid Body](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-1-degrees-of-freedom-of-a-rigid-body/)
- [ ] [2.2. Degrees of Freedom of a Robot](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 2 TOC)*
- [ ] [2.3.1. Configuration Space Topology](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-3-1-configuration-space-topology/)
- [ ] [2.3.2. Configuration Space Representation](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-3-2-configuration-space-representation/)
- [ ] [2.4. Configuration and Velocity Constraints](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-4-configuration-and-velocity-constraints/)
- [ ] [2.5. Task Space and Workspace](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-5-task-space-and-workspace/)

> **Why it matters:** Before planning a grab, you have to know which points the arm can actually reach without hitting a joint stop.

**Practical Follow-Up — Ch. 2 (`RTB`):**

- [ ] **Run it:** Load a 7-joint `Panda` and check its DOF (`panda.n` = joint count) and joint limits (`panda.qlim` = min/max angle in `rad`, radians). Then sample a tiny 2-joint arm's workspace cloud.

> **Solution (Example + Solution — Ch. 2 (DOF & Workspace)):** [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — Chapter 3 (Part 1): Rotations & `SO(3)`

*Big idea: Represent any 3D orientation (`SO(3)` = 3D rotation matrices) and spin velocity (`ω`) cleanly without gimbal lock.*

- [ ] [Introduction to Rigid-Body Motions](https://modernrobotics.northwestern.edu/nu-gm-book-resource/introduction-to-rigid-body-motions/)
- [ ] [3.2.1. Rotation Matrices (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-2-1-rotation-matrices-part-1-of-2/)
- [ ] [3.2.1. Rotation Matrices (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-2-1-rotation-matrices-part-2-of-2/)
- [ ] [3.2.2. Angular Velocities](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 3 TOC)*
- [ ] [3.2.3. Exponential Coordinates of Rotation (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-2-3-exponential-coordinates-of-rotation-part-1-of-2/)
- [ ] [3.2.3. Exponential Coordinates of Rotation (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 3 TOC)*

> **Why it matters:** Rotation matrices and exponential coordinates let robots spin smoothly in any 3D direction—unlike Euler angles, which break at gimbal lock.

### Day 3 (~45 min) — Chapter 3 (Part 2): `SE(3)`, Twists & Wrenches

*Big idea: Pack rotation + position into one 4×4 matrix (`SE(3)`), velocity into a **twist** (`ω, v`), and force + torque into a **wrench**.*

- [ ] [3.3.1. Homogeneous Transformation Matrices](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 3 TOC)*
- [ ] [3.3.2. Twists (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-3-2-twists-part-1-of-2/)
- [ ] [3.3.2. Twists (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-3-2-twists-part-2-of-2/)
- [ ] [3.3.3. Exponential Coordinates of Rigid-Body Motion](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-3-3-exponential-coordinates-of-rigid-body-motion/)
- [ ] [3.4. Wrenches](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 3 TOC)*

> **Why it matters:** Chaining `SE3` matrices cancels intermediate frames automatically—the exact math powering ROS 2's TF2 tree.

**Practical Follow-Up — Ch. 3 (`spatialmath` + `RTB`):**

- [ ] **Run it:** Use `SO3.Exp` (matrix exponential; spin 90° around Z), chain `SE3` frames (world → torso → camera), and print `Puma560`'s joint screw twists (`twists()`). Inside the code, `R.R.T @ R.R` checks orthogonality (`.T` = transpose, swaps rows and columns; `@` = matrix multiply).

> **Solution (Example + Solution — Ch. 3 (Frames, Exp & Twists)):** [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~40 min) — Chapter 4: Forward Kinematics (`PoE`)

*Big idea: Multiply each joint's transform together (via `PoE` = Product of Exponentials) to find where the hand lands (`FK`: `q → T`, joint angles to 4×4 hand pose).*

- [ ] [Chapter 4 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-4-autoplay/) *(optional playlist view)*
- [ ] [4.1.1. Product of Exponentials Formula in the Space Frame](https://modernrobotics.northwestern.edu/nu-gm-book-resource/4-1-1-product-of-exponentials-formula-in-the-space-frame/)
- [ ] [4.1.2. Product of Exponentials Formula in the End-Effector Frame](https://modernrobotics.northwestern.edu/nu-gm-book-resource/4-1-2-product-of-exponentials-formula-in-the-end-effector-frame/)
- [ ] [Forward Kinematics Example](https://modernrobotics.northwestern.edu/nu-gm-book-resource/forward-kinematics-example/)

> **Why it matters:** Product of Exponentials (`PoE`) skips messy DH-parameter frame gymnastics—you only need each joint's screw axis in the home pose `T0`.

**Practical Follow-Up — Ch. 4 (`RTB`):**

- [ ] **Run it:** Build your own 3-joint arm in 2 lines with `ET` (Elementary Transform — one shift like `tz` or rotation like `Rz`), move it to `[0, 0.5, -0.5]`, and compare with `Panda().fkine()` (computes `FK`).

> **Solution (Example + Solution — Ch. 4 (Build & Move an Arm)):** [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~20 min) — Week 1 Review

- [ ] Double-check vector ordering: *Modern Robotics* uses `[ω, v]`, `RTB`/`spatialmath` uses `[v, ω]`.
- [ ] **Focus:** confirming `C-space → SE(3) → FK` intuition with zero memorized derivations needed.
- [ ] **Done:** Ready to flip FK around and compute Jacobians & IK in Part 2!

> **Why it matters:** Spotting the `[ω, v]` vs `[v, ω]` convention difference early prevents one of the most common sign/axis bugs in robotics code.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RTB` | Robotics Toolbox for Python (`robotics-toolbox-python`) |
| `spatialmath` | Python math library bundled with `RTB` for 3D rotations and poses |
| `DOF` | Degrees of freedom — independent numbers needed to describe robot pose |
| `C-space` | Configuration space — the list of all joint angles describing the robot |
| `TOC` | Table of contents (the chapter index page on the course site) |
| `q` / `q1`, `q2` / `qr` | Joint angle(s) / Panda arm's built-in ready pose |
| `panda.n` / `qlim` | Number of joints (`DOF`) / lower and upper joint angle limits |
| `rad` / `deg` | Radians / degrees (angle units; `180° = π rad`) |
| `SO(3)` / `SO3.Exp` | Set of 3D rotation matrices; `Exp` turns axis-angle spin into a rotation |
| `SE(3)` / `SE3` | Set of 4×4 pose matrices (3D rotation + 3D position) |
| `R` / `.T` / `@` | 3×3 rotation matrix / transpose (swaps rows and columns) / matrix multiply |
| `T` / `T.t` / `T0` | 4×4 transform matrix / `[x, y, z]` position inside `T` / home pose at `q = 0` |
| `ω` (`w`) / `v` | Angular velocity (spin speed/axis) / linear velocity (straight-line speed) |
| `twist` | Combined spin + linear velocity (`[ω, v]` or `[v, ω]`), or a joint's screw axis |
| `wrench` | Combined torque + force vector acting on a body |
| `e^([w] * theta)` / `θ` | Matrix exponential turning spin axis `w` and angle `θ` into a rotation |
| `Rz`, `Ry` / `Trans`, `tz`, `tx` | Rotate about Z or Y axis / shift in 3D, along Z, or along X |
| `twists()` | Returns each joint's screw axis (`v`, `w`) and home pose `T0` |
| `FK` / `fkine()` | Forward Kinematics (`q → T`) — joint angles to hand pose |
| `PoE` | Product of Exponentials — multiplying joint screw exponentials for FK |
| `ET` / `Robot` | Elementary Transform (one shift or rotation) / robot built from `ET`s |
| `2R` / `3R` | 2-joint / 3-joint revolute (rotating) robot arm |
| `m` | Meters (distance unit) |

---

## 5. Next Module

← [[Modern Robotics (Kinematics & Dynamics)]]  |  **Next:** [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]] — Turn joint speeds into hand speeds, solve IK, and close mechanical loops.


---

<!-- [13/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B2 - Control & Robotics Math/MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB).md -->

# MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)

*1-Week Module · Module B2 · Goal: Map joint speeds/torques with Jacobians (`J`), solve numerical & analytic IK (`T → q`), and close 4-bar loops*

## 1. Introduction

This note covers Chapters 5–7 of *Modern Robotics*: turning joint speeds into hand speed, finding motor torques from hand forces, solving for joint angles that hit a target pose, and closing mechanical loops.

> **How to use:** Check off **each lecture video** one at a time, then run the short `robotics-toolbox-python` (`RTB`) follow-up to see velocities, forces, singularities, and IK in action.

**How this builds toward Sim → Humanoid:** Jacobians map hand/foot forces directly to motor torques (`τ = JᵀF`), IK turns target gripper or footstep poses into joint angles, and closed-chain equations power parallel humanoid ankles and quadruped knees.

---

## 2. Quickstart — Jump Straight to What We're Building

Solve numerical Inverse Kinematics on a 7-DOF Panda arm and check its millimeter accuracy in 5 lines:

```python
import numpy as np, roboticstoolbox as rtb
from spatialmath import SE3
panda = rtb.models.Panda()
goal = SE3.Trans(0.6, -0.3, 0.1) * SE3.OA([0, 1, 0], [0, 0, -1])
sol = panda.ik_LM(goal)
print(f"IK ok={sol.success} | err={np.linalg.norm(panda.fkine(sol.q).t - goal.t)*1000:.3f} mm")
```
**Expected output:** `IK ok=True | err=0.000 mm` (hits the 3D goal pose to sub-millimeter precision).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Chapter 5 (Part 1): Space & Body Jacobians

*Big idea: The Jacobian $J(\theta)$ (`J` = matrix linking speeds, `θ` = joint angles) links joint speeds to hand speed ($\dot{x} = J\dot{\theta}$).*

- [ ] [Chapter 5 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-5-autoplay/) *(optional playlist view)*
- [ ] [Velocity Kinematics and Statics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/velocity-kinematics-and-statics/)
- [ ] [5.1.1. Space Jacobian](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-1-1-space-jacobian/)
- [ ] [5.1.2. Body Jacobian](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-5-autoplay/) *(in Ch. 5 Autoplay)*

> **Why it matters:** Every velocity controller and whole-body humanoid balance solver leans on `J` to translate desired hand/foot motion into joint speeds.

### Day 2 (~40 min) — Chapter 5 (Part 2): Statics, Singularities & Manipulability

*Big idea: $J^\top$ (`ᵀ` = transpose, swaps rows and columns) turns hand force into motor torques ($\tau = J^\top F$), and singularities show where an arm gets stuck.*

- [ ] [5.2. Statics of Open Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-2-statics-of-open-chains/)
- [ ] [5.3. Singularities](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-3-singularities/)
- [ ] [5.4. Manipulability](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-4-manipulability/)

> **Why it matters:** Pushing straight into a singularity spikes required motor torques toward infinity—knowing `manipulability()` prevents violent arm jerks.

**Practical Follow-Up — Ch. 5 (`RTB`):**

- [ ] **Run it:** Ask `Panda` how hard each motor must push (`τ` = torque in `Nm`) to press down with `10 N` (`F_down` via `J.T @ F_down`, where `J` = Jacobian, `.T` = transpose, `@` = matrix multiply), and compare `manipulability()` folded (`qr`) vs fully straight (`qz`).

> **Solution (Example + Solution — Ch. 5 (`J`, `τ = JᵀF` & Singularities)):** [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~45 min) — Chapter 6: Inverse Kinematics

*Big idea: The reverse of `FK` (Forward Kinematics) — pick where you want the hand (`T` = 4×4 pose matrix), and solve `IK` (Inverse Kinematics) for the joint angles (`q`) that get it there.*

- [ ] [Chapter 6 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-6-autoplay/) *(optional playlist view)*
- [ ] [Inverse Kinematics of Open Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/inverse-kinematics-of-open-chains/)
- [ ] [6.2. Numerical Inverse Kinematics (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/6-2-numerical-inverse-kinematics-part-1-of-2/)
- [ ] [6.2. Numerical Inverse Kinematics (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/6-2-numerical-inverse-kinematics-part-2-of-2/)

> **Why it matters:** Vision models tell your robot *where* the mug is in 3D space; IK computes *what joint angles* actually reach it.

**Practical Follow-Up — Ch. 6 (`RTB`):**

- [ ] **Run it:** Pick a target pose pointing straight down, solve it numerically on `Panda` (`ik_LM` = iterative Levenberg-Marquardt solver), and solve it analytically (exact formula!) on `Puma560` (`ikine_a`).

> **Solution (Example + Solution — Ch. 6 (Numerical vs Analytic IK)):** [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~30 min) — Chapter 7: Kinematics of Closed Chains

*Big idea: Some robots form loops (4-bar linkages, Stewart platforms, parallel humanoid ankles) so their joints (`q`) must obey a loop-closure equation `f(q) = 0` (ends of the loop meet with zero gap).*

- [ ] [Chapter 7 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/kinematics-of-closed-chains/) *(single video)*
- [ ] [Kinematics of Closed Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/kinematics-of-closed-chains/)

> **Why it matters:** Humanoid ankles and quadruped knees use closed loops — `scipy.optimize.root` is just a tiny solver that nudges angles (`th2`, `th3`) until the loop gap hits zero (`RTB` only models open/branched trees).

**Practical Follow-Up — Ch. 7 (NumPy/SciPy):**

- [ ] **Run it:** Solve a classic 4-bar linkage loop equation in 10 lines with `scipy.optimize.root`.

> **Solution (Example + Solution — Ch. 7 (4-Bar Loop Closure)):** [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~20 min) — Week 2 Review

- [ ] Compare when to use **numerical IK** (`ik_LM`) vs **analytic IK** (`ikine_a`), and double-check `τ = JᵀF`.
- [ ] **Focus:** locking in the duality between velocity (`J`) and static force (`Jᵀ`).
- [ ] **Done:** Ready to add mass, gravity, and smooth trajectories in Part 3!

> **Why it matters:** Kinematics says *where* the robot can go; dynamics next says *how hard the motors must push* to actually get there.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RTB` | Robotics Toolbox for Python (`robotics-toolbox-python`) |
| `spatialmath` | Python library bundled with `RTB` for 3D transforms like `SE3` |
| `DOF` | Degrees of freedom — number of independent joints |
| `FK` / `fkine()` | Forward Kinematics (`q → T`) — joint angles to hand pose |
| `IK` | Inverse Kinematics (`T → q`) — target hand pose to joint angles |
| `J` / `J(θ)` | Jacobian matrix — maps joint speeds to hand speed |
| `J.T` / `Jᵀ` | Jacobian transpose (swaps rows and columns; turns hand force into torques) |
| `@` | Matrix multiplication operator in Python/NumPy |
| `θ` (`th1`–`th3`) / `θ̇` | Joint angle(s) / joint speed(s) |
| `q` / `qr` / `qz` | Joint angles vector / Panda ready pose / zero (straight-up) pose |
| `ẋ` | Hand velocity (linear + angular speed) |
| `vx, vy, vz` | Linear velocity — straight-line speed along X, Y, Z |
| `wx, wy, wz` | Angular velocity — spin speed around X, Y, Z |
| `τ` (`tau`) | Joint torque vector — twisting effort each motor applies |
| `F` (`F_down`) | Force/wrench vector — push force + spin torque at the hand |
| `N` / `Nm` | Newtons (force unit) / newton-meters (torque unit) |
| `jacob0` | Computes the Jacobian in the robot base (world) frame |
| `manipulability()` | Score for how easily the arm moves in all directions (`0` = singularity) |
| `singularity` | Arm pose where the hand gets stuck and loses a motion direction |
| `T` / `T.t` / `SE3` | 4×4 pose matrix / `[x, y, z]` position inside `T` / pose matrix object |
| `SE3.OA` | Builds a 3D pose from two perpendicular orientation axes |
| `ik_LM` | Numerical IK solver using Levenberg-Marquardt (damped Newton-Raphson) |
| `ikine_a` | Analytic (exact closed-form formula) IK solver for spherical-wrist arms |
| `config="lun"` | Branch choice for `ikine_a` (left/right, up/down, no-flip/flip) |
| `f(q) = 0` | Loop-closure equation — gap between loop ends must equal zero |
| `scipy.optimize.root` | Solver that nudges angles until `gap(angles) = 0` |
| `x0` / `res.x` / `res.fun` | Starting guess / solved angles / leftover loop gap |
| `deg` / `rad` / `mm` / `m` | Degrees / radians / millimeters / meters |
| `B4` | Module B4 (MuJoCo physics simulation stage later in this roadmap) |

---

## 5. Next Module

← [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]]  |  **Next:** [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)]] — Compute motor torques under gravity and generate smooth, jerk-free trajectories.


---

<!-- [14/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B2 - Control & Robotics Math/MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB).md -->

# MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)

*1-Week Module · Module B2 · Goal: Compute real motor torques (`M·q̈ + C·q̇ + g`) and plan smooth, jerk-free arm trajectories*

## 1. Introduction

This note covers Chapters 8–9 of *Modern Robotics*: computing the motor torques needed to move a heavy robot arm and planning smooth, jerk-free motion curves between poses.

> **How to use:** Check off **each lecture video** as you go, then run the short `robotics-toolbox-python` (`RTB`) follow-up to compute real motor torques and smooth arm paths.

**How this builds toward Sim → Humanoid:** Physics engines like MuJoCo solve these exact rigid-body dynamics equations thousands of times per second. Knowing gravity hold torque (`g(q)`), inertia (`M(q)`), and smooth quintic paths lets you size real motors and avoid violent motion commands.

---

## 2. Quickstart — Jump Straight to What We're Building

Print the exact motor torques required just to hold a `Puma560` arm still against gravity in 3 lines:

```python
import numpy as np, roboticstoolbox as rtb
puma = rtb.models.DH.Puma560().nofriction()
print("Gravity hold torques (Nm):", np.round(puma.gravload(puma.qn), 2))
```
**Expected output:** 6 torque values (in `Nm`) with Joint 2 (the shoulder) working hardest against gravity.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Chapter 8 (Part 1): Lagrangian Dynamics & Mass Matrix

*Big idea: How hard must the motors push to move a real heavy arm? $\tau = M(q)\ddot{q} + C(q,\dot{q})\dot{q} + g(q)$, where `τ` = motor torque, `M(q)` = mass/inertia matrix, `C` = Coriolis/centrifugal term, `g(q)` = gravity torque, and `q` / `q̇` / `q̈` = joint angle / speed / acceleration.*

- [ ] [Chapter 8 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(optional playlist view)*
- [ ] [8.1. Lagrangian Formulation of Dynamics (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-1-lagrangian-formulation-of-dynamics-part-1-of-2/)
- [ ] [8.1. Lagrangian Formulation of Dynamics (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-1-lagrangian-formulation-of-dynamics-part-2-of-2/)
- [ ] [8.1.3. Understanding the Mass Matrix](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-1-3-understanding-the-mass-matrix/)

> **Why it matters:** A robot's effective inertia changes completely when its arm stretches out vs tucks in—`M(q)` captures that exact physics.

### Day 2 (~30 min) — Chapter 8 (Part 2): Single Rigid Body & Newton-Euler

- [ ] [8.2. Dynamics of a Single Rigid Body (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-2-dynamics-of-a-single-rigid-body-part-1-of-2/)
- [ ] [8.2. Dynamics of a Single Rigid Body (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(in Ch. 8 Autoplay)*
- [ ] [8.3. Newton-Euler Inverse Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-3-newton-euler-inverse-dynamics/)

> **Why it matters:** Recursive Newton-Euler (`rne`) scales linearly with joint count—making real-time inverse dynamics fast even for 30-DOF humanoids.

### Day 3 (~45 min) — Chapter 8 (Part 3): Forward, Task-Space & Constrained Dynamics

- [ ] [8.5. Forward Dynamics of Open Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-5-forward-dynamics-of-open-chains/)
- [ ] [8.6. Dynamics in the Task Space](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(in Ch. 8 Autoplay)*
- [ ] [8.7. Constrained Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-7-constrained-dynamics/)
- [ ] [8.9. Actuation, Gearing, and Friction](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(in Ch. 8 Autoplay)*

> **Why it matters:** Tells you how strong a motor you need to buy so the arm doesn't sag under its own weight (or overheat lifting a mug).

**Practical Follow-Up — Ch. 8 (`RTB`):**

- [ ] **Run it:** Load `Puma560` (ships with full link masses & inertias), print the torques needed just to **hold still against gravity** (`gravload`), and confirm `M·q̈ + C·q̇ + g == rne` (`rne` = fast Recursive Newton-Euler; bonus uses `fdyn` = forward dynamics).

> **Solution (Example + Solution — Ch. 8 (Gravity, Mass Matrix & `rne`)):** [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~35 min) — Chapter 9 (Part 1): Point-to-Point & Via-Point Trajectories

*Big idea: Turn "start here, end there" into a smooth curve (e.g., a `quintic` 5th-degree polynomial) with gentle speed and acceleration so motors don't jerk.*

- [ ] [Chapter 9 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) *(optional playlist view)*
- [ ] [9.1 and 9.2. Point-to-Point Trajectories (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-1-and-9-2-point-to-point-trajectories-part-1-of-2/)
- [ ] [9.1 and 9.2. Point-to-Point Trajectories (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-1-and-9-2-point-to-point-trajectories-part-2-of-2/)
- [ ] [9.3. Polynomial Via Point Trajectories](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) *(in Ch. 9 Autoplay)*

> **Why it matters:** Instant step commands saturate motors and shake gears apart; smooth polynomial paths give gentle starts and stops automatically.

### Day 5 (~35 min) — Chapter 9 (Part 2): Time-Optimal Time Scaling

- [ ] [9.4. Time-Optimal Time Scaling (Part 1 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-4-time-optimal-time-scaling-part-1-of-3/)
- [ ] [9.4. Time-Optimal Time Scaling (Part 2 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-4-time-optimal-time-scaling-part-2-of-3/)
- [ ] [9.4. Time-Optimal Time Scaling (Part 3 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) *(in Ch. 9 Autoplay)*

> **Why it matters:** Time scaling squeezes maximum speed out of a geometric path without violating any joint's torque limit.

**Practical Follow-Up — Ch. 9 (`RTB`):**

- [ ] **Run it:** Compare `rtb.jtraj` (joint-space trajectory — smooth bell-shaped joint curve) with `rtb.ctraj` (Cartesian trajectory — straight-line hand path). *(See also `quintic_polynomials_planner.py` in [[PythonRobotics Algorithms]]!)*

> **Solution (Example + Solution — Ch. 9 (`jtraj` vs `ctraj`)):** [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RTB` | Robotics Toolbox for Python (`robotics-toolbox-python`) |
| `spatialmath` | Python library bundled with `RTB` for 3D pose objects (`SE3`) |
| `τ` (`tau`) | Joint torque vector — twisting effort each motor applies |
| `q` / `q̇` (`qd`) / `q̈` (`qdd`) | Joint angles / joint speeds / joint accelerations |
| `qn` / `qr` | Built-in nominal pose (`Puma560`) / ready pose (`Panda`) |
| `M(q)` / `inertia(q)` | Mass/inertia matrix — how hard it is to accelerate each joint |
| `C(q, q̇)` / `coriolis(q, qd)` | Coriolis & centrifugal term — forces from links already moving |
| `g(q)` / `gravload(q)` | Gravity torque — effort needed just to hold still against gravity |
| `@` | Matrix multiplication operator in Python/NumPy |
| `rne` | Recursive Newton-Euler — fast inverse dynamics (motion → torques) |
| `fdyn` | Forward dynamics — simulates motion from torques (torques → motion) |
| `dt` / `sim.t` / `sim.q` | Time step (seconds) / simulated timestamps / joint angles over time |
| `J2` | Joint 2 (the shoulder joint on `Puma560`) |
| `Nm` / `deg` | Newton-meters (torque unit) / degrees (angle unit) |
| `SE3` / `SE3.Trans` | 4×4 pose matrix object / pure 3D shift transform |
| `T0`, `T1` / `T.t` | Start and goal 4×4 poses / `[x, y, z]` position inside `T` |
| `fkine()` / `ik_LM()` | Forward Kinematics (`q → T`) / numerical Inverse Kinematics (`T → q`) |
| `jtraj` | Joint-space trajectory — smooth curve per joint (hand paths curve) |
| `ctraj` | Cartesian trajectory — straight-line screw path for the hand |
| `quintic` | 5th-degree polynomial curve (smooth position, speed, and acceleration) |

---

## 5. Next Module

← [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]]  |  **Next:** [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)]] — Plan around obstacles, close feedback loops, grasp objects, and drive mobile robots.


---

<!-- [15/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B3 - Perception (Laptop Cam)/OpenCV & Camera Calibration.md -->

# OpenCV & Camera Calibration (`opencv/opencv`)

*1-Week Module · Module B3 (Perception — Laptop Cam) · Goal: Calibrate your webcam (`K`, `D`) and lock live 6DoF ArUco axes onto real-world meters*

## 1. Introduction

**Camera calibration** measures a camera's focal length, image center, and lens curve so flat 2D pixels map back to **real-world 3D directions and 6DoF poses** (position + rotation). Without it, a robot can see *where* something is on screen, but not *how far away* it is in meters.

**How this builds toward Sim → Humanoid:** An object of real width $W$ at depth (distance) $Z$ spans pixel width $w = f_x \cdot W / Z$, where $f_x$ is the camera's horizontal focal length. With a known **ArUco marker** (square black-and-white tag, e.g., `0.05 m`), `solvePnP` (Perspective-n-Point pose solver) recovers exact `(x, y, z, roll, pitch, yaw)` in meters — the exact intrinsics pipeline used for robot arm hand-eye calibration and sim-to-real camera matching.

**Read / clone:** [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv) · [Your Laptop Webcam Works Out-of-the-Box on Linux (`/dev/video0`)]

---

## 2. Quickstart — Jump Straight to What We're Building

Grab one frame from `/dev/video0` and preview the pinhole depth formula `Z = fx * W / w`:

```python
import cv2
cap = cv2.VideoCapture(0); ok, frame = cap.read(); cap.release()
fx, W_m, w_px = 900.0, 0.05, 90.0  # focal length (px), real width (m), pixel width (px)
print(f"ok={ok} shape={frame.shape if ok else None} | est depth Z = {fx * W_m / w_px:.2f} m")
```

**Expected output:** `ok=True shape=(480, 640, 3) | est depth Z = 0.50 m`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — OpenCV & Color Tracking

- [ ] Watch [Kevin Wood OpenCV Course](https://www.youtube.com/watch?v=TMqH2fYhxh0) (Part 1: 0:00–0:40, <= 55 min; backups: [freeCodeCamp](https://www.youtube.com/watch?v=oXlwWbU8l2o) *(<= 55 min parts)*, [Murtaza 3h](https://www.youtube.com/watch?v=WQeoO7MI0Bs) *(split into <= 55 min parts: 0:00–0:55, 0:55–1:50, 1:50–2:45, 2:45–end)*).
- [ ] Focus on `BGR` (OpenCV's default blue-first color order) vs `HSV` (lighting-resistant color space), morphological open/close cleanup, and contour centroids `(u, v)`.
- [ ] Done when **Ex 1** draws a live velocity arrow tracking a colored object.

> **Why it matters:** Raw pixel colors shift wildly when shadows or room lights change. Filtering in `HSV` space and cleaning masks gives your robot a simple, reliable target tracker before touching neural networks.

**Try it:**

- [ ] **Ex 1 (Live Color Tracker):** Track a brightly colored object (bottle cap / sticky note) in `HSV` color space (separates color from brightness) via webcam and overlay its centroid `(u, v)` (center pixel) + velocity vector.

> **Solution (Ex 1):** [[OpenCV & Camera Calibration — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Pinhole & Calibration

- [ ] Watch [Camera Calibration Theory](https://www.youtube.com/watch?v=H5qbRTikxI4) + [Python Script](https://www.youtube.com/watch?v=3h7wgR5fYik) *(both <= 55 min combined)*.
- [ ] Focus on `(fx, fy, cx, cy)` inside the camera intrinsics matrix `K`, lens distortion `D`, and keeping `RMS` (average pixel error) `< 0.5 px`.
- [ ] Done when **Ex 2** saves `camera_calib.npz`.

> **Why it matters:** Every lens bends straight lines slightly and zooms differently. Saving `K` and `D` once lets every later robotics script convert image pixels into trustworthy real-world directions.

**Try it:**

- [ ] **Ex 2 (Calibrate Your LOQ Webcam):** Display a checkerboard on your phone, take 15–20 angled webcam photos, and run `cv2.calibrateCamera()` to print your camera matrix `K` (focal lengths & image center) and distortion coeffs `D` (lens-curve fix numbers)!

> **Solution (Ex 2):** [[OpenCV & Camera Calibration — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~35 min) — 6DoF ArUco `solvePnP`

- [ ] Run **Ex 3** using your saved `camera_calib.npz`.
- [ ] Focus on how 4 known 3D marker corners + 2D detected pixel corners + `(K, D)` produce `(rvec, tvec)` (rotation + position).
- [ ] Done when RGB coordinate axes lock onto the tag and `z` (distance) updates smoothly in meters.

> **Why it matters:** `solvePnP` turns a single flat webcam into a real-world 3D pose sensor — essential for robot arm calibration, object picking, and checking if your depth estimates tell the truth.

**Try it:**

- [ ] **Ex 3 (6DoF ArUco Pose):** Display an `ArUco` tag (square black-and-white fiducial marker) on your phone screen, detect it with `cv2.aruco`, estimate 3D pose (`solvePnP`), and draw RGB X/Y/Z coordinate axes locked onto the tag live!

> **Solution (Ex 3):** [[OpenCV & Camera Calibration — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `OpenCV` | Free, widely used computer-vision library for reading cameras, finding shapes, and measuring geometry |
| `2D` / `3D` | Flat image pixel coordinates vs real-world space in meters |
| `6DoF` | 6 Degrees of Freedom: full 3D pose = `(x, y, z)` position plus `(roll, pitch, yaw)` tilt/turn |
| `W` | Real-world width of an object (in meters) |
| `Z` | Depth — straight-line distance from the camera lens to the object (in meters) |
| `w` | Width of that same object measured in the image (in pixels) |
| `K` | Camera **intrinsics matrix** (a 3×3 grid holding `fx, fy, cx, cy` that describes the lens itself) |
| `fx`, `fy` | Horizontal and vertical focal lengths (in pixels) — controls how "zoomed in" the lens is |
| `cx`, `cy` | Optical center (principal point) in pixels — usually near the middle of the image |
| `D` | Lens **distortion coefficients** — numbers that undo fisheye or wide-angle bending |
| `BGR` vs `RGB` | Color channel order; OpenCV stores images as Blue-Green-Red, while most other tools use Red-Green-Blue |
| `HSV` | Hue-Saturation-Value color space — separates pure color (`H`) from brightness (`V`), making tracking steadier under changing light |
| `Morphological open/close` | Quick cleanup filters that erase tiny noisy speckles (`open`) and fill small holes (`close`) in a black-and-white mask |
| `Contour` | Outline of a connected white blob in a mask |
| `Centroid (u, v)` | Center pixel `(column u, row v)` of a detected blob |
| `ArUco` | Square black-and-white barcode-like marker with a known ID and physical size |
| `PnP` / `solvePnP` | **Perspective-n-Point** — math that finds a marker's 3D pose by matching known 3D corners to detected 2D pixel corners |
| `SOLVEPNP_IPPE_SQUARE` | Special `solvePnP` mode tuned for flat square tags like ArUco markers |
| `rvec`, `tvec` | Rotation vector (which way the tag faces) and translation vector `(x, y, z)` distance in meters |
| `RMS` | Root-mean-square reprojection error — average pixel mismatch after calibration (smaller is better; under `0.5 px` is great) |
| `.npz` (`camera_calib.npz`) | NumPy compressed file saving multiple arrays (like `K` and `D`) together |
| `/dev/video0` | Default Linux device path for your built-in laptop webcam |
| `₹0` | Zero extra hardware cost — uses only your laptop webcam and phone screen |

---

## 5. Next Module

← [[MuJoCo MPC & Underactuated Robotics]]  |  **Next:** [[YOLO Real-Time Detection]] — Layer fast semantic object, hand, and pose detection onto calibrated video.


---

<!-- [16/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B3 - Perception (Laptop Cam)/YOLO Real-Time Detection.md -->

# YOLO Real-Time Detection & Tracking

*1-Week Module · Module B3 (Perception — Laptop Cam) · Goal: Run real-time object/pose detection, export to ONNX, and publish ROS 2 detections*

## 1. Introduction

Robots need semantic perception — knowing *what* is in front of them (*"cup", "hand", "person"*) and *where* it is — at **30+ FPS** with very low delay (**latency**).

**How this builds toward Sim → Humanoid:** Real-time detection feeds target labels and positions directly to robot planners and safety monitors, while exporting to `ONNX` prepares the exact same pipeline for onboard edge computers like a **Raspberry Pi 5**. Know the three modes:

- **Detection:** Single-frame boxes (no cross-frame ID).
- **Tracking:** Persistent IDs + velocity via Kalman/BoT-SORT (filters that link detections over time).
- **Pose:** 17 skeleton keypoints (joint dots) for handover & human-video imitation.

**Read / clone:** [Ultralytics YOLO (`ultralytics/ultralytics`)](https://github.com/ultralytics/ultralytics) · [Ultralytics Quickstart Docs](https://docs.ultralytics.com/quickstart)

---

## 2. Quickstart — Jump Straight to What We're Building

Install Ultralytics and run a 3-line detection smoke test on your webcam:

```bash
pip install ultralytics opencv-python
python3 -c "from ultralytics import YOLO; r=YOLO('yolo11n.pt').predict(source=0, imgsz=640, stream=True, verbose=False); print('First frame dets:', len(next(r).boxes))"
```

**Expected output:** `First frame dets: 1` (live detection count from `/dev/video0`!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Detection, Pose & Tracking

- [ ] Skim [YOLOv10 Custom](https://www.youtube.com/watch?v=PD3r4EyE8Pk) & [YOLOv9 PPE](https://www.youtube.com/watch?v=p6I-0EXU0ec) *(<= 15 min each)*; watch [YOLO Counting + Supervision](https://www.youtube.com/watch?v=-K_e8XtZ3GU) *(<= 25 min)*.
- [ ] Focus on `det` vs `track` vs `pose`, plus `conf` (confidence) and `IoU` (box overlap) thresholds used by `NMS` (duplicate-box cleanup) and measured by `mAP` (accuracy score).
- [ ] Done when **Ex 1** logs steady `FPS` and `ms` latency on your RTX 4060.

> **Why it matters:** Choosing the right output mode — single boxes, persistent IDs, or body keypoints — determines whether your robot can just spot a mug or safely hand something to a moving human.

**Try it:**

- [ ] **Ex 1 (Live Webcam Inference):** Run a lightweight `YOLO` nano model (`det` + `pose` — boxes plus skeleton keypoints) on your LOQ RTX 4060 via webcam and log `FPS` (frames/sec) and inference `ms` (delay).

> **Solution (Ex 1):** [[YOLO Real-Time Detection — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — ONNX & Edge Bench

- [ ] Watch [Export YOLO to ONNX & TensorRT](https://www.youtube.com/watch?v=KGHYU-MKYeE) *(<= 40 min)*.
- [ ] Focus on `onnxruntime`/`TensorRT`/`NCNN` speedups and how `imgsz` (`640` vs `320`) scales `FLOPs` (total math work).
- [ ] Done when **Ex 2** records PyTorch vs `ONNX` CPU latency.

> **Why it matters:** Real robots rarely carry a gaming GPU. Exporting to `ONNX` and tuning `imgsz` lets the exact same trained model run fast on a tiny Raspberry Pi 5.

**Try it:**

- [ ] **Ex 2 (Export to ONNX):** Export the model to `ONNX` (`format="onnx"`, portable format) and compare PyTorch vs `ONNX Runtime` speed on **CPU** (prepares directly for your **RPi 5 Edge Track**!).

> **Solution (Ex 2):** [[YOLO Real-Time Detection — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~35 min) — ROS 2 Perception Node

- [ ] Wrap your detector in a `ROS 2` node (**Ex 3**).
- [ ] Focus on sending compact detection JSON messages instead of heavy raw video over Wi-Fi / Pi.
- [ ] Done when `/perception/detections` appears live in Foxglove or Rerun.

> **Why it matters:** Splitting perception into a `ROS 2` topic decouples your camera from your controller — any planner or visualizer can subscribe without touching your YOLO code.

**Try it:**

- [ ] **Ex 3 (Publish to ROS 2):** Wrap detections inside a `ROS 2` node publishing bounding-box centers + class labels and view them in Rerun/Foxglove.

> **Solution (Ex 3):** [[YOLO Real-Time Detection — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `YOLO` | "You Only Look Once" — fast neural-network family that finds objects in one single pass |
| `FPS` | Frames Per Second — how many camera images are processed each second (`30+` feels real-time) |
| `Latency` | Delay (in milliseconds, `ms`) from taking a photo to getting the model's answer |
| `Detection (det)` | Finding bounding boxes and labels on a single frame with no memory of previous frames |
| `Tracking (track)` | Linking boxes across frames to keep persistent IDs and velocity (using `Kalman` / `BoT-SORT`) |
| `Kalman` / `BoT-SORT` | Algorithms that smooth noisy boxes and predict where an object will be next frame |
| `Pose` | Detecting skeleton **keypoints** (like shoulders, elbows, wrists) — usually 17 body points |
| `conf` | **Confidence threshold** (`0–1`) — minimum score required to keep a detection |
| `IoU` | **Intersection over Union** — overlap fraction (`0–1`) between two boxes (`1.0` = exact match) |
| `NMS` | **Non-Max Suppression** *(common YOLO step)* — removes duplicate overlapping boxes around the same object |
| `mAP` | **Mean Average Precision** *(common YOLO metric)* — overall accuracy score combining precision and recall |
| `ONNX` | **Open Neural Network Exchange** — portable model format for running outside PyTorch |
| `onnxruntime` / `TensorRT` / `NCNN` | Fast inference engines for CPU (`onnxruntime`), NVIDIA GPUs (`TensorRT`), and edge ARM chips (`NCNN`) |
| `imgsz` | Input image size fed into YOLO (e.g., `640` vs `320` pixels wide) |
| `FLOPs` | Floating-Point Operations — rough count of math work; halving `imgsz` cuts FLOPs by ~4× |
| `CUDA` | NVIDIA's GPU compute platform (`cuda:0` = first GPU) |
| `p95` | 95th-percentile latency — 95% of frames finish faster than this number (catches lag spikes) |
| `ROS 2` | Robot Operating System 2 — messaging middleware linking camera, perception, and control programs (**nodes**) |
| `Topic` | Named live data stream in ROS 2 (e.g., `/perception/detections`) |
| `Foxglove` / `Rerun` | Visual dashboards for inspecting live robot topics, boxes, and images |
| `RPi 5` | Raspberry Pi 5 — tiny low-power computer often mounted directly on a robot |
| `PPE` | Personal Protective Equipment (hard hats, vests — classic custom YOLO dataset example) |
| `BGR` / `RGB` | Blue-Green-Red (OpenCV default) vs Red-Green-Blue (expected by ROS 2 `rgb8` images) |

---

## 5. Next Module

← [[OpenCV & Camera Calibration]]  |  **Next:** [[TAPNet Point Tracking]] — Go finer than bounding boxes by tracking exact surface points through occlusions.


---

<!-- [17/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C1 - Electronics & Firmware/KiCad PCB Design.md -->

# KiCad PCB Design (`KiCad/kicad-source-mirror`)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Draw a clean schematic, lay out a 2-layer copper PCB with IPC-2221 trace widths, and verify reverse-battery protection.*

---

## 1. Introduction

This module guides you from drawing a clean logical schematic to laying out a real, noise-free two-layer copper circuit board in KiCad — including trace sizing for heavy robot currents and reverse-battery protection.

> **Deferred for ordering boards — 100% free to practice design now.**

Draw the schematic (logical diagram) first, then route copper wide enough for real **motor current** (a 30 A humanoid leg needs thick copper + solid ground planes, not hair-thin signal traces).

**How this builds toward Sim → Humanoid:** Custom power-distribution, CAN-bus, and sensor-carrier PCBs turn a fragile breadboard prototype into a compact, vibration-proof humanoid. Learning `ERC`/`DRC` rules, unbroken ground planes, and IPC-2221 current sizing for free prepares you to order working boards on the very first spin.

---

## 2. Quickstart — Jump Straight to What We're Building

Use this 4-line IPC-2221 external trace calculator to check the minimum copper width needed for `1 oz` (`35 µm`) traces at `ΔT = 10 °C`:

```python
for label, I, oz, dT in [("3.3V logic", 1.0, 1, 10), ("USB-C 5V", 3.0, 1, 10), ("Humanoid leg", 30.0, 2, 20)]:
    A_mils2 = (I / (0.048 * (dT ** 0.44))) ** (1 / 0.725)
    width_mm = (A_mils2 / (oz * 1.378)) * 0.0254
    print(f"{label:12s} | {I:4.1f} A | {oz} oz | min width = {width_mm:.2f} mm")
```

*Expected output:* `3.3V logic   |  1.0 A | 1 oz | min width = 0.30 mm`, `USB-C 5V     |  3.0 A | 1 oz | min width = 1.37 mm`, `Humanoid leg | 30.0 A | 2 oz | min width = 10.75 mm`.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [KiCad Source (`KiCad/kicad-source-mirror`)](https://github.com/KiCad/kicad-source-mirror) · [Falstad Browser Circuit Simulator](https://falstad.com/)

#### Day 1 (~50 min) — Schematic & ERC

- [ ] Watch [Phil's Lab KiCad 9 (1/2)](https://www.youtube.com/watch?v=O-zNn5k5Bn4).
- [ ] *Focus:* `PWR_FLAG`, decoupling (`100 nF` + `10 µF` noise-absorbing caps), 3D footprints.
- [ ] *Done:* **Ex 1** schematic passes **ERC (Electrical Rules Check: 0 errors, 0 warnings)**.

> **Why it matters:** Catching a missing power flag or wrong pinout in ERC takes seconds; catching it after ordering boards wastes weeks and money.

**Try it:**

- [ ] **Ex 1 (Blink/Power Board):** Design a tiny 2-layer PCB (printed circuit board) schematic + layout: USB-C 5V → 3.3V buck regulator → LED + ESP32 header. Pass DRC (Design Rule Check) with **0 errors**!

> **Solution (Ex 1):** [[KiCad PCB Design — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~55 min) — 2-Layer Layout & DRC

- [ ] Watch [Phil's Lab KiCad 9 (2/2)](https://www.youtube.com/watch?v=igQWdVGZGpI).
- [ ] *Focus:* tight buck loop, solid bottom `GND` plane, IPC-2221 trace widths, stitching vias.
- [ ] *Done:* **Ex 1** passes **DRC (Design Rules Check: 0 errors)** & 3D Viewer check.

> **Why it matters:** Wide traces and an unbroken ground plane keep voltage stable and stop fast switching currents from corrupting your sensors.

#### Day 3 (~45 min) — Protection & STM32

- [ ] Watch power/decoupling/SWD/diff-pair sections *(≤45 min)* of [Phil's Lab #65 STM32](https://www.youtube.com/watch?v=aVUqaB0IMh4) + test in [Falstad](https://falstad.com/).
- [ ] *Focus:* USB/CAN diff pairs (matched noisy-proof traces), clean IMU rails, P-FET vs diode reverse-polarity loss.
- [ ] *Done:* **Ex 2** verified in Falstad.

> **Why it matters:** Plugging a battery in backward once without protection destroys every board on the robot in a blink.

**Try it:**

- [ ] **Ex 2 (Reverse Polarity Protection):** Add a P-channel MOSFET (electronic transistor switch) or diode protection circuit in **Falstad** and verify plugging the battery backward doesn't fry the load!

> **Solution (Ex 2):** [[KiCad PCB Design — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `PCB` | Printed Circuit Board — fiberglass board with etched copper wiring layers |
| `Schematic` | Logical wiring diagram showing electrical connections before physical layout |
| `ERC` | Electrical Rules Check — catches missing power flags, shorts, or open pins on schematic |
| `DRC` | Design Rules Check — catches traces too thin, too close, or unconnected on the PCB |
| `PWR_FLAG` | KiCad marker confirming a power net really receives electricity from outside |
| `Decoupling` | Small capacitors (`100 nF`, `10 µF`) right beside chips to soak up fast noise spikes |
| `Footprint` | Exact physical copper pad layout where a real part solders onto the board |
| `F.Cu` / `B.Cu` | Front (top) and Back (bottom) copper layers of a 2-layer PCB |
| `GND plane` | Solid bottom sheet of `0 V` copper keeping signals quiet and return current easy |
| `Via` / `Stitching vias` | Tiny plated holes linking top & bottom layers; stitching vias tie ground sheets together |
| `IPC-2221` | Standard formula linking current (`I`), copper thickness (`1 oz = 35 µm`), width, & heat rise (`ΔT`) |
| `A` (IPC-2221) | Copper trace cross-sectional area (`width × thickness`) |
| `Pour` / `Polygon` / `Busbar` | Wide copper fill area (or bolted metal strip) carrying heavy motor currents |
| `Buck regulator` | Efficient switching chip stepping voltage down (`5 V → 3.3 V`) with little heat |
| `Hot loop` | Tightest switching loop (`C_in→VIN→SW→L→C_out→GND`); keep tiny to cut radio noise |
| `AMS1117` | Older linear regulator wasting extra voltage as heat (avoid for modern boards) |
| `USB-C CC1/CC2` / `PD` | Config pins needing `5.1 kΩ` pull-downs for Power Delivery chargers to send `5 V` |
| `Polyfuse` | Self-resetting fuse that trips on overload and recovers after cooling down |
| `TVS` | Transient Voltage Suppressor diode clamping sudden voltage spikes |
| `X5R / X7R` | Dependable ceramic capacitor grades that keep capacitance stable |
| `SWD` | Serial Wire Debug — 2-wire programming/debugging port for STM32 chips |
| `Diff pair` (USB/CAN) | Two equal-length traces routed side-by-side so outside noise cancels out |
| `IMU` | Inertial Measurement Unit — motion sensor needing clean, quiet power rails |
| `Silkscreen` | Printed text labels and outlines on the outside of a PCB |
| `JLCPCB / PCBWay` | Low-cost online factories that manufacture custom PCBs |
| `P-FET` / `N-FET` / `MOSFET` | Electronic transistor switches (P-channel / N-channel) |
| `D`, `S`, `G` / `V_GS` | Drain, Source, Gate pins; control voltage between Gate and Source |
| `R_DS(on)` | Internal ON-resistance of a MOSFET (lower = less wasted heat) |
| `Body diode` | Built-in one-way diode inside every MOSFET between Drain and Source |
| `Zener diode` | Diode clamping voltage at a fixed limit (`12 V`) to protect the MOSFET gate |
| `Schottky diode` (`V_f`) | Fast low-drop diode (`V_f ≈ 0.35 V`, still turns `I × V_f` into heat) |
| `Ideal-diode controller` | Smart chip (`LM74700`) driving a tiny-loss N-FET for high-current reverse protection |
| `V_f` (LED) | Forward voltage drop an LED needs to light up |

---

## 5. Next Module

← [[Circuits & Electronics Fundamentals]]  |  **Next:** [[ESP32 & MicroPython]] — Pair custom boards with microcontrollers handling tight microsecond loops.


---

<!-- [18/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C1 - Electronics & Firmware/Circuits & Electronics Fundamentals.md -->

# Circuits & Electronics Fundamentals

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Master voltage dividers, RC filtering, and 4-switch H-bridges in a free browser simulator before buying a single hardware part.*

---

## 1. Introduction

This module builds intuition for voltage, current, resistance, safe logic-level dividers, filtering, and motor-reversing H-bridges — all practiced free in a browser simulator before buying a single part.

> *"Reference books downloaded on my phone along with David A Bell's."* Practice for ₹0 in the browser until you buy parts.

Stalled actuators pull high current (`I`); weak wires/batteries **sag voltage** ($V = IR$) and brown out (reset) the RPi 5 (Raspberry Pi 5). Power logic through a buck converter (efficient voltage step-down) isolated from motor spikes.

**How this builds toward Sim → Humanoid:** Every humanoid joint, sensor, and microcontroller sits on top of Ohm's Law, clean `3.3 V` logic rails, and safe motor-switching bridges. Practicing voltage sag, divider loading, and H-bridge dead-time for ₹0 in Falstad keeps you from frying your Raspberry Pi 5, ESP32, or motor drivers once you move to real hardware.

---

## 2. Quickstart — Jump Straight to What We're Building

Before wiring anything in Falstad, run this 4-line Python check to see how a `5 V → 3.3 V` resistor divider sags when you attach a low-resistance load (`R_L`):

```python
V_in, R1, R2 = 5.0, 1000.0, 2000.0
for R_L in (100_000.0, 1_000.0, 100.0):
    R_eq = (R2 * R_L) / (R2 + R_L)
    print(f"R_L={R_L:7.0f} ohm -> V_out={V_in * R_eq / (R1 + R_eq):.3f} V")
```

*Expected output:* `R_L= 100000 ohm -> V_out=3.311 V`, `R_L=   1000 ohm -> V_out=2.000 V`, `R_L=    100 ohm -> V_out=0.435 V` — never power a load directly from a divider!

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Falstad Circuit Simulator (Browser)](https://falstad.com/) · [Tinkercad Circuits (Free Arduino/Circuit Sim)](https://www.tinkercad.com/circuits)

#### Day 1 (~45 min) — Lumped Abstraction & KCL/KVL

- [ ] Watch [MIT 6.002 Lec 1](https://www.youtube.com/watch?v=AfQxyVuLeCs) and 1st half of [Lec 2](https://www.youtube.com/watch?v=2vHGYdepKLw) ([OCW 6.002](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/)).
- [ ] *Focus:* node method, KCL/KVL (Kirchhoff's Current/Voltage Laws), $V=IR$, divider loading, ground-return sag.
- [ ] *Done:* **Ex 1** in [Falstad](https://falstad.com/) matching hand Thevenin calc.

> **Why it matters:** Knowing how resistance drops voltage under load stops mystery Raspberry Pi resets when motors stall.

**Try it:**

- [ ] **Ex 1 (Voltage Divider & Pull-up):** Build a voltage divider (two resistors stepping voltage down) in Falstad stepping 5 V down to 3.3 V (safe for RPi 5 GPIO!). Test what happens when you attach a low-resistance load (`R_L`).

> **Solution (Ex 1):** [[Circuits & Electronics Fundamentals — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~40 min) — Filtering & H-Bridge

- [ ] Finish [Lec 2](https://www.youtube.com/watch?v=2vHGYdepKLw), then watch [Lec 10: Op-Amps/Filtering](https://www.youtube.com/watch?v=9RqFFlZgf60).
- [ ] *Focus:* RC low-pass filters, op-amp buffers, 4-switch motor reversal.
- [ ] *Done:* **Ex 2** H-bridge in [Falstad](https://falstad.com/) runs fwd/rev/brake with zero shoot-through (shorting power straight to ground).

> **Why it matters:** Filtering tames noisy sensor lines, and understanding H-bridges prevents blowing motor drivers the first time you reverse direction.

**Try it:**

- [ ] **Ex 2 (H-Bridge Direction):** Build a 4-switch H-bridge (reversing switch matrix) in Falstad to spin a DC motor forward, reverse, and brake!

> **Solution (Ex 2):** [[Circuits & Electronics Fundamentals — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~25 min) — Hardware Prep

- [ ] Watch [Paul McWhorter Arduino #1](https://www.youtube.com/watch?v=fJWR7dBuc18) + sketch LED circuit in [Tinkercad Circuits](https://www.tinkercad.com/circuits).
- [ ] *Focus:* breadboard rails, LED current-limiting resistors, `3.3 V` vs `5 V` pin limits.
- [ ] *Done:* explain unloaded divider & buffered `3.3 V` interface from memory.

> **Why it matters:** Mixing up `5 V` and `3.3 V` pins is the fastest way to permanently kill a Raspberry Pi or ESP32.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `V`, `I`, `R` | Voltage (electrical pressure, volts `V`), Current (charge flow, amps `A`), Resistance (narrow pipe, ohms `Ω`) |
| `V = IR` | Ohm's Law — current through a resistor equals voltage divided by resistance |
| `I²R_m` | Heat power wasted in a motor's winding resistance (`R_m`), measured in watts (`W`) |
| `RPi 5` | Raspberry Pi 5 — small Linux computer (`GPIO` pins handle strictly `3.3 V`, never `5 V`) |
| `GPIO` | General-Purpose Input/Output pin for digital signals or sensor reading |
| `Voltage sag` / `brown out` | Drop in supply voltage under heavy load that forces computers to reboot |
| `Buck converter` | Efficient switching circuit stepping a higher voltage down to a lower one |
| `Lumped abstraction` | Treating wires as ideal and parts as neat separate boxes for easy circuit math |
| `KCL` / `KVL` | Kirchhoff's Current Law (flow in = flow out at a node) & Voltage Law (loop voltages sum to zero) |
| `Thevenin` (`R_th`) | Trick reducing a messy resistor network to one voltage source + one equivalent resistance (`R_th`) |
| `Voltage divider` | Two resistors (`R1, R2`) stepping a higher voltage down to a smaller signal voltage |
| `E24` | Standard list of commonly stocked resistor values |
| `R_L`, `R_eq`, `R1 ∥ R2` | Load resistance attached to output; combined equivalent resistance (`∥` = wired in parallel) |
| `I_q` | Quiescent current — tiny constant trickle flowing through a divider at rest |
| `Low-Z` / `Hi-Z` | Low impedance (stiff signal) vs High impedance (essentially disconnected / open) |
| `Pull-up resistor` | Resistor gently holding an idle input pin at a clean HIGH voltage (`3.3 V` on RPi 5) |
| `GND` | Ground — the common `0 V` return path for the whole circuit |
| `RC low-pass filter` | Resistor + Capacitor combo letting slow signals through while smoothing fast noise |
| `Op-amp buffer` | Amplifier wired to copy a voltage cleanly without sagging under a heavy load |
| `H-bridge` | 4-switch "H" circuit letting a DC motor run forward, reverse, brake, or coast |
| `SPST` | Single-Pole Single-Throw — simple on/off switch |
| `R_m`, `L_m`, `L di/dt` | Motor coil resistance (`Ω`), inductance (`mH`), and inductive voltage kick when current stops abruptly |
| `Flyback diode` | One-way diode giving inductive motor spikes a safe loop so switches survive |
| `Shoot-through` | Both top & bottom switches ON on one side at once — dead short that fries parts |
| `Back-EMF` (`V_bemf = K_e ω`) | Generator voltage made by a spinning motor pushing back against the battery |
| `τ = K_t V_bemf / R_m` | Braking torque opposing spin when motor terminals are shorted together |
| `MOSFET` / `FET` | Fast electronic transistor switch used inside real motor H-bridges |
| `Dead-time` | Tiny pause (`100–500 ns`) where both switches stay OFF during transitions to block shorts |
| `LED` | Light-Emitting Diode — needs a series resistor so too much current doesn't burn it out |

---

## 5. Next Module

← [[Real-Time Telemetry & Logging]]  |  **Next:** [[KiCad PCB Design]] — Turn browser schematics into real two-layer copper layouts for free.


---

<!-- [19/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Math & Physics/Linear Algebra & 3D Transforms.md -->

# Linear Algebra & 3D Transforms (SO(3) / SE(3))

*1-Week Module · Module A (Math & Physics) · Goal: Chain 3D coordinate frames cleanly without stretching, mirroring, or gimbal lock*

## 1. Introduction

Linear algebra is how a robot translates positions and orientations between different frames—like turning what a wrist camera sees into coordinates its shoulder can reach. Matrix chains do the conversion, while rotation matrices and quaternions keep 3D spins smooth and distortion-free.

**How this builds toward Sim → Humanoid:** A camera sees a mug 30 cm away *from the lens*. Matrix multiplication translates that into coordinates the **shoulder** can reach:

$$p_{\text{world}} = T_{\text{world}\leftarrow\text{torso}} \cdot T_{\text{torso}\leftarrow\text{cam}} \cdot \begin{bmatrix}p_{\text{cam}} \\ 1\end{bmatrix}$$

Adjacent names cancel (`cam`↔`cam`, `torso`↔`torso`). And **quaternions** `[w, x, y, z]` (4-number rotations) avoid **gimbal lock** (where two Euler axes collapse together).

> **First time using `NumPy` or `Matplotlib`?** Skim [[NumPy & Matplotlib — Bare-Minimum Toolkit]] (~15 min) — it's just Python's matrix calculator and graph paper. No separate course needed!

**Watch:** [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · Next step after this note: [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]]

---

## 2. Quickstart — Jump Straight to What We're Building

Chain two 2D transforms (`world → base → arm_tip`) in 6 lines to find where a robot's hand lands:

```python
import numpy as np
T = lambda x, y, a: np.array([[np.cos(a), -np.sin(a), x], [np.sin(a), np.cos(a), y], [0, 0, 1]])
T_wb = T(1.0, 0.5, np.deg2rad(30))
T_bt = T(0.0, 0.0, np.deg2rad(45)) @ T(0.8, 0.0, 0.0)
p_tip = (T_wb @ T_bt @ np.array([0.0, 0.0, 1.0]))[:2]
print("p_tip:", np.round(p_tip, 4))
```

**Expected output:** `p_tip: [1.2071 1.2727]` (arm automatically points at `30° + 45° = 75°`!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min, <= 55 min video) — Vectors, Matrices & Rotations

- [x] Watch [3B1B — Ch. 1: Vectors](https://www.youtube.com/watch?v=fNk_zzaMoSs) · [Ch. 3: Linear Transformations](https://www.youtube.com/watch?v=kYB8IZa5AuE) · [Ch. 4: Matrix Multiplication as Composition](https://www.youtube.com/watch?v=XkY2DOUCWMU)
- [x] Run **Ex 1** below (`R.T @ R = I`, `det = +1`)

> **Why it matters:** Every rotation is a matrix `R`; if it isn't orthogonal (`R.T` = transpose that undoes `R`, `@` = matrix multiply, `I` = identity matrix, `det` = determinant check), rotating an arm accidentally stretches or mirrors it.

**Try it:**

- [x] **Ex 1 (Verify Orthogonality):** Write a NumPy function `Rz(theta)` returning a 3×3 rotation matrix `R`. Verify `R.T @ R == I` (`R.T` = transpose, `@` = matrix multiply, `I` = identity) and `det(R) == +1` (`det` = determinant) for 5 random angles.

> **Why a robot cares:** Proves rotating around Z never stretches or mirrors your robot link.

> **Solution (Ex 1):** [[Linear Algebra & 3D Transforms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min, <= 55 min video) — 3D, Determinants & Inverses

- [x] Watch 3B1B Ch. 5–7 + [Ch. 9: Dot Products and Duality](https://www.youtube.com/watch?v=LyGKycYT2v0) *(dot products power `Q·K` attention scores in Transformers later; optional deeper dive: [MIT 18.06 Lec 1](https://www.youtube.com/watch?v=J7DzL2_Na80))*
- [x] Write $T^{-1} = \begin{bmatrix} R^\top & -R^\top p \\ 0 & 1 \end{bmatrix}$ (`T⁻¹` = matrix inverse, `p` = position vector) on paper once and verify `T @ T⁻¹ == I`

> **Why it matters:** Flipping a transform (`T⁻¹`) reverses the question — from "where is the camera from the base?" to "where is the base from the camera?"

---

### Day 3 (~40 min) — Eigenvectors & Chaining Frames

- [x] Watch [3B1B — Ch. 14: Eigenvectors and Eigenvalues (~17 min)](https://www.youtube.com/watch?v=PFDu9oVAE-g)
- [ ] Play with **Ex 2–4** below
- [ ] Open [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] to put this on real robots with `RTB` (Robotics Toolbox for Python)!

> **Why it matters:** Chaining `T` connects joints to cameras; gimbal lock shows why Euler angles break; eigenvectors (`v`) show a rigid link's natural spin axes.

**Try it:**

- [ ] **Ex 2 (Frame Chain):** Build a 2D chain: `world → base (x=1, y=0.5, yaw=30°) → arm_tip (length=0.8, angle=45°)`. Find the tip position with `@` (matrix multiply) and plot it!

> **Why a robot cares:** Exact same math a mobile robot arm uses to turn a joint angle into a world `(x, y)` point.

> **Solution (Ex 2):** [[Linear Algebra & 3D Transforms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Gimbal Lock Demo):** Rotate a vector `v` with `pitch = 90°` and watch changing `roll` and `yaw` do the **exact same thing**.

> **Why a robot cares:** Proves why Euler angles trap robot wrists and drones — and why real stacks use rotation matrices or quaternions.

> **Solution (Ex 3):** [[Linear Algebra & 3D Transforms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 4 (Eigenvalues Intuition):** Transform a circle by `[[2, 1], [1, 2]]` and plot the two arrows that **only stretch and never rotate**.

> **Why a robot cares:** Those stretch directions are the exact same math as a robot link's principal spin axes (inertia) and `PCA` (principal component analysis) on sensor data.

> **Solution (Ex 4):** [[Linear Algebra & 3D Transforms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `SO(3)` / `SE(3)` | Spaces of 3D rotations (`SO(3)`) and 3D poses: rotation + position (`SE(3)`) |
| `R` | 3×3 rotation matrix (spins directions without stretching or flipping) |
| `.T` / `ᵀ` | Transpose (swaps rows and columns; for rotations, undoes the spin) |
| `T` | 4×4 (or 3×3 in 2D) transform matrix (combines rotation + position) |
| `T⁻¹` | Matrix inverse (reverses a transform, e.g. camera→base to base→camera) |
| `@` | Matrix multiplication in NumPy (never use `*` for matrices) |
| `det(R)` | Determinant (checks scaling / mirror flip; `+1` = pure rotation) |
| `I` | Identity matrix ("do nothing" matrix; `np.eye(3)` in NumPy) |
| `p` | Position vector (`[x, y, z]`, plus `1` at the end for matrix transforms) |
| `[w, x, y, z]` | Quaternion (4-number 3D rotation that avoids gimbal lock) |
| `DOF` / `FK` / `RTB` | Degrees of Freedom / Forward Kinematics / Robotics Toolbox for Python |
| `λ`, `v` / `PCA` | Eigenvalue (stretch factor) & eigenvector (stretch axis) / Principal Component Analysis |

---

## 5. Next Module

← [[NumPy & Matplotlib — Bare-Minimum Toolkit]] · [[Calculus II & Differential Eqs]]  |  **Next:** [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] · [[Probability & Estimation]]


---

<!-- [20/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Math & Physics/Probability & Estimation.md -->

# Probability, Bayes & State Estimation

*1-Week Module · Module A (Math & Physics) · Goal: Fuse noisy sensors with a 2-state Kalman filter that beats raw readings and odometry*

## 1. Introduction

Real robot sensors are messy: `IMU`s drift, cameras drop frames, and encoders quantize. **Kalman filters** fuse noisy sensors weighted by inverse variance so you trust sharper readings more:

$$x_{\text{new}} = \frac{\sigma_z^2 x + \sigma_x^2 z}{\sigma_x^2 + \sigma_z^2} = \frac{0.01(1.0) + 0.04(1.3)}{0.05} = 1.24\,\text{m}$$

(Prior `1.0 ± 0.2 m`, camera `1.3 ± 0.1 m` → lands closer to camera because it's 4× tighter.)

**How this builds toward Sim → Humanoid:** Every physical robot and humanoid state estimator fuses drifting `IMU` accelerations, wheel/joint encoders, and noisy camera poses using Bayes / Kalman filtering to know *where it actually is* before picking an action.

> Continues your Week 7 work on Feynman's Probability lecture!

**Read / clone:** [Feynman Lectures on Physics — Probability](https://www.feynmanlectures.caltech.edu/) · [Kalman and Bayesian Filters in Python (Interactive Book, free!)](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) · [Web version of Kalman & Bayesian Filters](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/)

---

## 2. Quickstart — Jump Straight to What We're Building

Fuse a noisy prior (`1.0 ± 0.2 m`) with a sharper camera reading (`1.3 ± 0.1 m`) in 5 lines of Python:

```python
x_pred, P_pred = 1.0, 0.2**2
z_meas, R_meas = 1.3, 0.1**2
K = P_pred / (P_pred + R_meas)
x_new, P_new = x_pred + K * (z_meas - x_pred), (1.0 - K) * P_pred
print(f"K={K:.2f}, x_new={x_new:.2f} m, std_new={P_new**0.5:.3f} m")
```

**Expected output:** `K=0.80, x_new=1.24 m, std_new=0.089 m` (uncertainty *shrinks* below both sensors!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Bayes & Gaussians

- [ ] Watch Bayes & Normal videos via [StatQuest Playlists](https://www.youtube.com/@statquest/playlists) ([Index](https://statquest.org/video-index/)) *(<= 35 min total)*
- [ ] Skim [Feynman Probability](https://www.feynmanlectures.caltech.edu/) · *ISLP link:* Ch. 4 (Bayes classifier & Gaussian LDA) in [[Statistics & ML Math (ISLP)]]
- [ ] Re-derive `1.24 m` on paper

> **Why it matters:** Builds the core rule `prior × likelihood = posterior` and shows why multiplying two Gaussians always shrinks uncertainty (`variance`).

---

### Day 2 (~40 min) — 1D Kalman Loop

- [ ] Watch [van Biezen — Kalman Filter 1/55](https://www.youtube.com/watch?v=CaCcOwJPytQ) + the next 2–3 clips *(<= 40 min)*
- [ ] Read Ch. 1–3 of [Kalman Book Repo](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) ([Web](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/))
- [ ] Complete **Ex 1** and confirm `K ∈ [0, 1]` (`K` = Kalman gain)

> **Why it matters:** Gives you the 2-step loop running inside nearly every robot localizer: Predict (`+Q` motion noise) → Update (`K = P/(P+R)` blending gain).

**Try it:**

- [ ] **Ex 1 (Noisy Tracker):** Complete Chapters 1–4 of *Kalman and Bayesian Filters in Python* (Discrete Bayes + 1D Kalman Filter notebooks).

> **Solution (Ex 1 (Core 1D Predict/Update Reference)):** [[Probability & Estimation — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~40 min) — 2-State Filter & Tuning

- [ ] Read Book Ch. 4
- [ ] Code **Ex 2–3** below
- [ ] Verify the `KF` (Kalman filter) beats both raw measurement and odometry `RMSE` (error)

> **Why it matters:** Teaches the `[pos, vel]` state, the `Q` vs `R` lag/jitter trade-off, and outlier gating when a camera spikes.

**Try it:**

- [ ] **Ex 2 (Sensor Fusion Sim):** Generate a ground-truth sine-wave position. Add high-noise measurements + drifting velocity odometry (`odom`). Fuse them with a 2-state `[pos, vel]` Kalman filter and show `RMSE` (root mean square error) beats *both* individual sensors.

> **Solution (Ex 2):** [[Probability & Estimation — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Break It On Purpose):** Set measurement noise `R` to `0.0001` (over-trust camera) vs `100` (ignore camera). Plot how the filter reacts to a sudden outlier spike!

> **Solution (Ex 3):** [[Probability & Estimation — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `IMU` | Inertial Measurement Unit (measures acceleration & spin; drifts over time) |
| `x`, `z` | Estimated robot state (`x`) and raw sensor measurement (`z`) |
| `σ²`, `P`, `R`, `Q` | Variances (uncertainty²): state `P`, measurement noise `R`, motion noise `Q` |
| `K` | Kalman gain (`0` = ignore sensor, `1` = trust sensor completely) |
| `F`, `H` | Motion matrix (`F`: steps state forward) and sensor matrix (`H`: maps state to reading) |
| `.T` / `@` | Matrix transpose (swaps rows & columns) / matrix multiplication |
| `y`, `S` | Innovation (`z - Hx`, sensor surprise) and its expected variance (`S`) |
| `prior` / `likelihood` / `posterior` | Belief before reading / sensor evidence / updated belief after fusing |
| `KF` / `RMSE` | Kalman Filter / Root Mean Square Error (average error size; lower is better) |
| `odom` | Odometry (tracking motion by summing wheel/IMU speeds; drifts over time) |
| `std` | Standard deviation (`√variance`, spread in real units like meters) |
| `Mahalanobis gating` | Outlier filter that ignores wild spikes when `|y|/√S > 3` |

---

## 5. Next Module

← [[Linear Algebra & 3D Transforms]]  |  **Next:** [[Physics Core (Feynman Highlights)]] — Tie the math back to physical torque, inertia, momentum, and resonance.


---

<!-- [21/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Sim Intuition/Procedural Physics & Neural Nets (Sebastian Lague).md -->

# Procedural Physics & Neural Nets (Sebastian Lague)

*1-Week Module · Module A (Sim Intuition) · Goal: Code 50-agent Boids avoidance and compare NumPy vs PyTorch spiral backprop*

## 1. Introduction

Building gravity, boids (flocking swarms), and neural nets from scratch gives you direct intuition for numerical simulations, 2D/3D vectors, and how networks reshape decision space. Those exact instincts — soft repulsive fields vs rigid-body joint constraints, and manual slopes vs `loss.backward()` — bridge Module A straight into MuJoCo physics and PyTorch robot policies in the **Sim → Humanoid** progression.

### Boids = Swarm Control

1. **Separation:** repel neighbors closer than $d_{\text{safe}}$ (minimum safe distance)
2. **Alignment:** match neighbor velocity
3. **Cohesion:** steer toward group centroid (average neighbor position)

**Read / clone:** [Sebastian Lague — I Tried Coding a Neural Network to Identify Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) · [Sebastian Lague — Coding Adventures Playlist](https://www.youtube.com/c/SebastianLague/videos)

## 2. Quickstart — Jump Straight to What We're Building

See one tiny neuron's forward + sigmoid + MSE loss step in 4 lines of Python:

```python
import math
x, w, b, y = 1.0, 0.4, 0.0, 1.0
y_hat = 1.0 / (1.0 + math.exp(-(w * x + b)))
print(f"y_hat={y_hat:.4f}  loss={0.5 * (y_hat - y) ** 2:.4f}")
```

**Expected output:** `y_hat=0.5987  loss=0.0805`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Scratch NN Visual

- [ ] Watch [Sebastian Lague — NN Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) and pause at gradient steps.
- [ ] Trace weights, biases, activations, and `-∂L/∂w` (negative gradient) updates.
- [ ] Hand-trace **Ex 1** (a tiny `2→2→1` network).

> **Why it matters:** Working through one update by hand demystifies every deep learning framework before you ever call `.backward()`.

**Try it:**

- [ ] **Ex 1 (Watch & Dissect):** Watch Sebastian's Neural Network video and trace **one forward pass + one gradient update** by hand for a 2→2→1 network (2 inputs, 2 hidden neurons, 1 output).

> **Solution (Ex 1 (Exact Verified Numbers, Sigmoid + MSE)):** [[Procedural Physics & Neural Nets (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~40 min) — Swarms & Rigid-Body Contrast

- [ ] Watch 1 simulation video on [Sebastian Lague's Channel](https://www.youtube.com/c/SebastianLague/videos) + the first 20m of [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs).
- [ ] Compare simple boids repulsion rules against articulated rigid-body constraint solvers in MuJoCo.
- [ ] Run **Ex 2–3** and verify the spiral classifier loss drops.

> **Why it matters:** Swarms use soft local forces; robot arms use hard joint constraints — knowing when each fits makes physics debugging much faster.

**Try it:**

- [ ] **Ex 2 (Mini Swarm / Gravity):** Code a 2D 50-agent Boids simulation (or 3-body gravity simulation) in Unity or Python/Pygame. Add an obstacle circle and observe how local repulsion breaks deadlocks.

> **Solution (Ex 2 (50-Agent 2D Boids + Obstacle Avoidance)):** [[Procedural Physics & Neural Nets (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Bridge to PyTorch):** Rebuild a tiny 2D spiral classifier first using raw NumPy gradients, then in 15 lines of PyTorch — feel how `loss.backward()` (automatic backpropagation) automates exactly what you derived.

> **Solution (Ex 3 (Side-by-Side NumPy vs PyTorch Spiral Classifier)):** [[Procedural Physics & Neural Nets (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `d_safe` | Minimum safe gap between neighboring agents before they push apart |
| `Boids` | Classic 3-rule swarm model: separation, alignment, cohesion |
| `dt` | Fixed simulation time step per update (e.g., `0.05 s`) |
| `L` / `MSE` | Loss (prediction error); `MSE` = Mean Squared Error |
| `ŷ` | Predicted output from the network (read "y-hat") |
| `∂L/∂w` | Slope/gradient: how much loss `L` changes when weight `w` nudges up |
| `lr` | Learning rate: how big a step to take opposite the gradient |
| `σ` (Sigmoid) | Smooth curve that squashes any number into `(0, 1)` |
| `δ` (delta) | Local error signal passed backward through a layer |
| `logits` | Raw, unnormalized class scores before converting to probabilities |
| `ReLU` | Activation that keeps positive values and turns negatives to `0` |
| `SGD` / `.backward()` | Stochastic Gradient Descent optimizer / PyTorch auto-gradient call |

## 5. Next Module

← [[A-Star Pathfinding & Grids (Sebastian Lague)]]  |  **Next:** [[Onshape CAD & Robot Frames]] — Move from game-engine intuition to real robot CAD geometry and inertia.


---

<!-- [22/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Sim Intuition/Onshape CAD & Robot Frames.md -->

# Onshape CAD & Robot Frames

*1-Week Module · Module A (Sim Intuition) · Goal: Model a parametric 2-DOF arm in Onshape and trace its CAD → URDF/MJCF/USD export*

## 1. Introduction

Real robots (**Berkeley Humanoid Lite**, **SO-101**) start in **CAD** (3D mechanical design software) and export to **URDF / MJCF / USD** simulator files. **Onshape** runs free in-browser with zero GPU load, and assigning real material density (`PLA`, `PETG`, `6061 Aluminum`) gives exact mass, center of mass, and inertia before you print a single part. This module links mechanical design straight to the simulator XML files used across Stages 2–5 of the **Sim → Humanoid** progression.

**Read / clone:** [Onshape Learning Center (Free Official Courses)](https://learn.onshape.com/) · [Berkeley Humanoid Lite Assets (Onshape → URDF → MJCF/USD pipeline!)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets)

## 2. Quickstart — Jump Straight to What We're Building

Sanity-check a 200 mm robot link's rotational inertia about its pivot joint before opening CAD:

```python
m, L = 0.15, 0.20  # 150 g link, 20 cm long
print(f"Pivot inertia Iz ≈ (1/3) * m * L^2 = {(1/3) * m * L**2:.4f} kg·m²")
```

**Expected output:** `Pivot inertia Iz ≈ (1/3) * m * L^2 = 0.0020 kg·m²`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Sketches & Parts

- [ ] Watch [Onshape4FTC Pt. 1](https://www.youtube.com/watch?v=UHU5yu860gc) + Sketches/Extrude in [Onshape Learning Center](https://learn.onshape.com/).
- [ ] Practice fully constrained (black) sketches, parametric dimensions (`#L`), extrude, and fillet.
- [ ] Check done: your link sketch resizes cleanly when you change length `L`.

> **Why it matters:** Unconstrained blue sketches drift and break assemblies; parametric dimensions let you tune link lengths without redrawing.

### Day 2 (~45 min) — Assemblies & Inertia

- [ ] Watch [Onshape Pt. 2](https://www.youtube.com/watch?v=CbCQCB2ts28) + layout/assembly in [Robot Arm Tutorial](https://www.youtube.com/watch?v=BM-IX82N-C0) *(cap at `<= 45m` slice)*.
- [ ] Place Mate Connectors (coordinate frames) at joint origins, add Revolute Mates (hinges), and assign material density to inspect Mass, CoM (center of mass), and Inertia.
- [ ] Finish **Ex 1–2** with Mass Properties logged.

> **Why it matters:** Simulators behave wildly wrong if link mass or inertia is guessed — accurate CAD density transfers cleanly to sim-to-real.

**Try it:**

- [ ] **Ex 1 (Browser Mastery):** Complete Onshape's *CAD Basics* path (Sketches, Extrude, Constraints, Assemblies, Revolute Mates).

> **Solution (Ex 1 (Verification Checklist)):** [[Onshape CAD & Robot Frames — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Design a 2-DOF Arm):** Model a simple 2-link arm with two revolute (hinge) joints (`2-DOF` = 2 degrees of freedom), assign materials, and inspect the **Mass Properties** panel (CoM + moments of inertia).

> **Solution (Ex 2 (Reference Dimensions & Inertia Sanity Check)):** [[Onshape CAD & Robot Frames — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~35 min) — CAD → URDF/MJCF

- [ ] Watch the first 20m of [Onshape Prototwin](https://www.youtube.com/watch?v=BQ3qsnO2RfY) + browse [Berkeley Humanoid Lite Assets](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets).
- [ ] Map Mate Connectors → `<joint origin>`, simplified collision meshes (fast snag-free contact shapes), and the `URDF`/`MJCF`/`USD` trio.
- [ ] Finish **Ex 3** tracing CAD → MJCF XML.

> **Why it matters:** Understanding how mechanical assemblies turn into simulator XML saves hours when importing custom grippers or arms.

**Try it:**

- [ ] **Ex 3 (Study Real Humanoid CAD):** Inspect the repo structure of `Berkeley-Humanoid-Lite-Assets` to see how a real open-source humanoid converts Onshape assemblies into **URDF & MJCF** files for MuJoCo and Isaac Sim.

> **Solution (Ex 3 (What to Look For in `Berkeley-Humanoid-Lite-Assets`)):** [[Onshape CAD & Robot Frames — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `CAD` | Computer-Aided Design: software for drawing exact 3D mechanical parts |
| `URDF` | Unified Robot Description Format (XML robot file for ROS 2 / RViz2 / MoveIt 2) |
| `MJCF` | MuJoCo XML format for fast physics simulation |
| `USD` | Universal Scene Description (scene/robot format for Isaac Sim / Isaac Lab) |
| `DOF` | Degrees of Freedom: number of independent joints/motions |
| `CoM` | Center of Mass: the balance point where a part's weight averages out |
| `I_z` / Inertia | Rotational inertia (`kg·m²`): how hard it is to spin a link around an axis |
| `Mate Connector` | Named coordinate frame attached to a part (becomes a joint origin on export) |
| `Revolute Mate` | Hinge-style joint allowing rotation around one axis |
| `STL` / `OBJ` | 3D triangle mesh files used for visual shapes and collision geometry |
| `Ø` | Diameter symbol (e.g., `Ø6 mm` means a 6 mm wide hole) |

## 5. Next Module

← [[Procedural Physics & Neural Nets (Sebastian Lague)]]  |  **Next:** [[Perceptron & Gradient Descent]] — Begin coding the learning side from a single perceptron and gradient descent.


---

<!-- [23/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B1 - ROS 2 & Systems/ros2_control & Hardware Interfaces.md -->

# `ros2_control` & Hardware Interfaces

*1-Week Module · Module B1 · Goal: Swap seamlessly between mock, simulated, and real CAN/BLDC motors behind one controller interface*

## 1. Introduction

`ros2_control` separates control math from motor hardware, so the same controller can drive Gazebo, MuJoCo, or Isaac today and real **BLDC** (brushless DC) motors tomorrow by swapping one `HardwareInterface` plugin.

- **Controllers** read `state_interfaces` (position, velocity, torque) and write `command_interfaces` (desired torque or position).
- **HardwareInterface** translates those values into a simulator API or **CAN** (Controller Area Network) / USB motor commands.

**How this builds toward Sim → Humanoid:** Sim-to-real deployment only stays clean if your control loop doesn't care whether `joint1` is a physics joint in Gazebo or a real BLDC actuator on `can0`. `ros2_control` enforces that boundary.

**Read / clone:** [`ros2_control` Jazzy Getting Started](https://control.ros.org/jazzy/doc/getting_started/getting_started.html) · [`ros2_control` Jazzy Demos (DiffBot, RRBot, 6-DOF)](https://control.ros.org/jazzy/doc/ros2_control_demos/doc/index.html) · [`gz_ros2_control` Integration Docs](https://control.ros.org/jazzy/doc/gz_ros2_control/doc/index.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Inspect live hardware interfaces and move the 2-joint RRBot demo in 3 lines:

```bash
source /opt/ros/jazzy/setup.bash
ros2 control list_controllers
ros2 topic pub --once /forward_position_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.5, -0.7]}"
```
**Expected output:** `joint_state_broadcaster` and `forward_position_controller` print `active`, and RRBot moves to `[0.5, -0.7]` rad in RViz2.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Architecture & Interfaces

- [ ] Watch [ros2_control Overview](https://www.youtube.com/watch?v=4QKsDf1c4hc) + [Brian Douglas PID Intro](https://www.youtube.com/watch?v=UR0hOmjaHp0).
- [ ] **Focus:** `read() → update() → write()` loop and `state_interfaces` vs `command_interfaces`.
- [ ] **Done:** **Ex 1** (`RRBot`) lists both controllers `active`.

> **Why it matters:** Once your controller only talks to generic interfaces, sim-to-real hardware swaps stop requiring controller rewrites.

**Try it:**

- [ ] **Ex 1 (Run RRBot Demo):** Install `ros-jazzy-ros2-control` and `ros-jazzy-ros2-controllers`, run the 2-joint `RRBot` (Revolute-Revolute Robot) demo, and list active controllers with `ros2 control list_controllers`.

> **Solution (Ex 1):** [[ros2_control & Hardware Interfaces — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — YAML Config & Live Switching

- [ ] Watch [ros2_control Hands-On Setup](https://www.youtube.com/watch?v=4VVrTCnxvSw).
- [ ] **Focus:** exclusive command-interface claiming & atomic `switch_controllers`.
- [ ] **Done:** **Ex 2** (`position ↔ velocity` live swap) completes without restarting the node.

> **Why it matters:** Exclusive ownership guarantees two controllers never fight over the same motor torque at the same millisecond.

**Try it:**

- [ ] **Ex 2 (Controller Switching):** Switch dynamically between two controllers (e.g., `position` ↔ `velocity` controller) without restarting the robot node!

> **Solution (Ex 2):** [[ros2_control & Hardware Interfaces — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~45 min) — Hardware Interfaces (`SystemInterface`)

- [ ] **Focus:** `on_init`, `on_configure` (non-RT setup), `export_state_interfaces`, `export_command_interfaces`, `read()`, and `write()`.
- [ ] **Done:** **Ex 3** (`CanBldcSystem` skeleton) mapped out for your future actuator bus.

> **Why it matters:** Keeping blocking OS calls (opening `can0` sockets) inside `on_configure()` ensures your real-time `read()/write()` loop stays fast and deterministic.

**Try it:**

- [ ] **Ex 3 (Mock vs Sim):** Map out how your future real humanoid's `SimpleFOC` (BLDC motor firmware) / **CAN** (Controller Area Network) motor bus would plug into `SystemInterface::read()` and `SystemInterface::write()`.

> **Solution (Ex 3):** [[ros2_control & Hardware Interfaces — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~25 min) — Safety Watchdogs & Plugin Swaps

- [ ] Review torque clamping (`cmd_tau_`) and watchdog timeouts (`> 20 ms` stale command → zero torque) inside `write()`.
- [ ] **Focus:** verifying your URDF `<ros2_control>` plugin swap rule (`mock → Gazebo → real CAN`).
- [ ] **Done:** short safety checklist jotted down for future hardware tests.

> **Why it matters:** On real BLDC actuators, a crashed high-level Python policy must never leave the last commanded torque latched on the motors.

### Day 5 (~20 min) — Integration Review

- [ ] Re-verify `ros2 control list_hardware_interfaces` shows clean separation of read-only states vs exclusive commands.
- [ ] **Focus:** how `gz_ros2_control` and `controller_manager` connect to Nav2 next.
- [ ] **Done:** Ready to put a robot in a map and drive autonomously!

> **Why it matters:** Every mobile robot and humanoid stack you'll touch pairs `ros2_control` with higher-level navigation or whole-body planners.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ros2_control` | ROS 2's standard framework separating controllers from simulators or real motor drivers |
| `BLDC` | Brushless DC motor — high-efficiency electric actuator used in modern robot joints |
| `HardwareInterface` / `SystemInterface` | C++ plugin translating generic controller values to a simulator or real motor bus |
| `state_interfaces` | Read-only sensor measurements exposed by hardware (position, velocity, effort) |
| `command_interfaces` | Writable motor targets claimed exclusively by one active controller at a time |
| `read() → update() → write()` | Real-time cycle: read sensors, run controller math, write actuator commands |
| `controller_manager` | Core node running the loop, loading plugins, and switching controllers live |
| `YAML` | Human-readable config file listing controllers, update rate (`Hz`), and joint names |
| `URDF` / `xacro` | Robot description XML and macro tool declaring `<ros2_control>` plugin tags |
| `RRBot` | Revolute-Revolute Robot — simple 2-joint demo arm bundled with `ros2_control_demos` |
| `JointStateBroadcaster` | Read-only controller publishing live hardware states to `/joint_states` |
| `ForwardCommandController` | Pass-through controller writing topic values straight to a command interface |
| `gz_ros2_control` | Plugin connecting `ros2_control` to Gazebo Sim |
| `SimpleFOC` | Open-source Field-Oriented Control firmware for smooth BLDC motor control |
| `CAN` / `SocketCAN` (`can0`) | Controller Area Network — differential wiring bus for motors, exposed as `can0` on Linux |
| `q` / `dq` / `iq` | Joint angle, joint velocity, and motor quadrature current (proportional to torque) |
| `cmd_tau_` / `effort` | Commanded joint torque (`τ`, Newton-meters) |
| `HW_IF_POSITION` / `VELOCITY` / `EFFORT` | Standard `ros2_control` labels naming position, velocity, and torque interfaces |
| `non-RT` | Non-Real-Time lifecycle hooks (like `on_configure()`) safe for slow OS calls like opening sockets |
| `watchdog` | Safety timer zeroing motor torque if fresh commands stop arriving (e.g., `> 20 ms` old) |
| `int16` | 16-bit signed integer packed tightly into CAN bus frames |

---

## 5. Next Module

← [[URDF, TF2 & RViz2]]  |  **Next:** [[SLAM Toolbox & Nav2]] — Put the robot inside a map and let it navigate around obstacles autonomously.


---

<!-- [24/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B1 - ROS 2 & Systems/SLAM Toolbox & Nav2.md -->

# SLAM Toolbox & Nav2 (Autonomous Navigation in Sim)

> [!note] Status: **Deferred** ([[2027-2028 Master Plan]])
> Useful for mobile wheeled robots, **not first** for balance and humanoid walking (Phases 0–5).


*1-Week Module · Module B1 · Goal: Map a room with SLAM and drive a robot autonomously around live obstacles using Nav2*

## 1. Introduction

Master the two core mobile-robot loops: **"Where am I and what does the map look like?" (SLAM)** and **"How do I drive there without hitting anything?" (Nav2)**.

- **Global Planner (A* / NavFn / Smac):** Computes the room-scale route across the saved map.
- **Local Controller (DWB / MPPI):** Tracks that route at 20 Hz (updates/sec) while dodging dynamic obstacles.

**How this builds toward Sim → Humanoid:** Even before a robot walks on legs, autonomous navigation teaches the universal frame contract (`map → odom → base_link`), costmaps, and receding-horizon obstacle avoidance that mobile manipulators and humanoids rely on to move safely through real rooms.

**Read / clone:** [SLAM Toolbox (`SteveMacenski/slam_toolbox`)](https://github.com/SteveMacenski/slam_toolbox) · [Nav2 Official Docs](https://docs.nav2.org/) · [ROS 2 TurtleBot3 Sim Demo Links](https://docs.ros.org/en/jazzy/Tutorials/Demos.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Send an autonomous navigation goal from the terminal once Nav2 and Gazebo are running:

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: 'map'}, pose: {position: {x: 1.8, y: 0.5, z: 0.0}, orientation: {w: 1.0}}}}" \
  --feedback
```
**Expected output:** Live `distance_remaining` feedback counts down to `~0.0` as TurtleBot3 navigates around obstacles to `(1.8, 0.5)`.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~50 min) — 2D SLAM & Map Saving

- [ ] Watch [SLAM Toolbox Open Class](https://www.youtube.com/watch?v=rZOxPGCn4QM) *(first 40 min)*, skim [SLAM Sim Tutorial](https://www.youtube.com/watch?v=0G6LDuslqmA) & [TurtleBot3 Mapping](https://www.youtube.com/watch?v=CAzx5L2gk8o).
- [ ] **Focus:** `map → odom` (**SLAM** drift fix) vs `odom → base_link` (wheel odometry), and the `.pgm`/`.yaml` map format.
- [ ] **Done:** **Ex 1** saves `my_map.pgm` + `.yaml`.

> **Why it matters:** Separating `map → odom` from `odom → base_link` is the core contract of ROS 2 localization — getting it wrong breaks every planner.

**Try it:**

- [ ] **Ex 1 (Build a Map):** Launch a simulated differential-drive robot (Gazebo/TurtleBot3 or Isaac Sim) with `slam_toolbox`, teleop (keyboard-drive) it around a room with keyboard, and save the `.pgm`/`.yaml` map!

> **Solution (Ex 1):** [[SLAM Toolbox & Nav2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~50 min) — AMCL & Nav2 Autonomous Goal

- [ ] Watch [Articulated Robotics Nav2](https://www.youtube.com/watch?v=jkoGkAd0GYk) *(≤ 45 min)*.
- [ ] **Focus:** stopping SLAM before AMCL starts, **2D Pose Estimate**, and sending `NavigateToPose` actions.
- [ ] **Done:** **Ex 2** drives TurtleBot3 cleanly to a clicked **2D Goal Pose**.

> **Why it matters:** Both SLAM and AMCL want to publish `map → odom` — understanding who owns that transform prevents jumping robots and broken planners.

**Try it:**

- [ ] **Ex 2 (Autonomous Nav2 Goal):** Load your saved map, launch **Nav2** (Navigation2), click **2D Goal Pose** in **RViz2** (ROS 2 3D viewer), and watch the robot plan and drive there.

> **Solution (Ex 2):** [[SLAM Toolbox & Nav2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~40 min) — Costmaps & Dynamic Obstacles

- [ ] **Focus:** static/obstacle/inflation layers, `robot_radius`, `inflation_radius`, and `cost_scaling_factor`.
- [ ] **Done:** **Ex 3** box drop replans cleanly without freezing or clipping corners.

> **Why it matters:** Most real-world Nav2 "getting stuck" bugs come from poorly tuned costmap inflation radii — not broken planners.

**Try it:**

- [ ] **Ex 3 (Dynamic Obstacle Test):** Drop a box right onto the robot's path mid-run — inspect the **local costmap** (live danger grid around the robot) and tune inflation radius (safety margin) so it replans cleanly instead of getting stuck.

> **Solution (Ex 3):** [[SLAM Toolbox & Nav2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~25 min) — GPU 3D Mapping Preview

- [ ] Watch [nvblox + Isaac ROS + Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q).
- [ ] **Focus:** 3D **ESDF/TSDF** (signed distance grids) vs flat 2D occupancy grids.
- [ ] **Done:** explain in 2 sentences how `nvblox` plugs into Nav2.

> **Why it matters:** Wheeled robots live on flat 2D floors, but humanoids and manipulators need 3D distance fields to avoid overhanging tables and stairs.

### Day 5 (~20 min) — Map & Costmap Sanity Check

- [ ] Inspect `~/maps/my_map.yaml` and verify `resolution`, `origin`, and thresholds match your Gazebo world.
- [ ] **Focus:** confirming `use_sim_time:=true` across every node and noting your tuned `inflation_radius` (`~0.50 m`).
- [ ] **Done:** Saved map + working autonomous Nav2 run logged.

> **Why it matters:** Clean YAML hygiene turns one-off sim demos into repeatable experiments when you switch to Isaac Sim or real LiDAR later.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `SLAM` | Simultaneous Localization and Mapping — building a map while tracking your pose inside it |
| `Nav2` | Navigation2 — ROS 2's full stack for autonomous path planning, driving, and obstacle avoidance |
| `A*` / `NavFn` / `Smac` | Global planners finding the shortest room-scale path on a saved map |
| `DWB` / `MPPI` | Dynamic Window Approach / Model Predictive Path Integral — local controllers dodging live obstacles |
| `Hz` | Hertz (updates per second); `20 Hz` = one velocity command every 50 ms |
| `TF` | Transform tree linking coordinate frames together over time |
| `map → odom → base_link` | Frame chain: robot body (`base_link`), drifting wheel odometry (`odom`), SLAM/AMCL fix (`map`) |
| `.pgm` / `.yaml` | Saved map pair: grayscale image (white=free, black=wall, gray=unknown) + resolution metadata |
| `AMCL` | Adaptive Monte Carlo Localization — particle-filter matcher finding your pose on a saved map |
| `Costmap` | Danger grid combining `static` (map), `obstacle` (live sensors), and `inflation` (safety buffer) layers |
| `robot_radius` | Circular footprint radius of the robot (`~0.22 m` for TurtleBot3 Waffle Pi) |
| `inflation_radius` | How far safety cost expands outward around every wall or obstacle (`m`) |
| `cost_scaling_factor` | How steeply obstacle danger cost decays with distance |
| `NavigateToPose` | Nav2 Action taking a target pose on `map` and streaming `distance_remaining` feedback |
| `use_sim_time:=true` | Syncs nodes to Gazebo's simulated clock so TF timestamps never clash |
| `RViz2` | ROS 2's 3D viewer for maps, laser scans, costmaps, and navigation goals |
| `Gazebo` / `TurtleBot3` | 3D physics simulator and standard wheeled robot model (`waffle_pi`) |
| `teleop_twist_keyboard` | Keyboard driving tool publishing velocity commands to steer the robot manually |
| `nvblox` / `Isaac ROS` | NVIDIA's GPU-accelerated 3D mapping library |
| `ESDF` / `TSDF` | Euclidean / Truncated Signed Distance Fields — 3D grids storing exact distance to obstacles |
| `₹0` | Zero hardware cost — runs completely in simulation |

---

## 5. Next Module

← [[ros2_control & Hardware Interfaces]]  |  **Next:** [[Rerun, Foxglove & MoveIt 2]] — Inspect every stream in time-synced replay and plan arm trajectories.


---

<!-- [25/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B1 - ROS 2 & Systems/Rerun, Foxglove & MoveIt 2.md -->

# Rerun, Foxglove & MoveIt 2

*1-Week Module · Module B1 · Goal: Debug multimodal robot data on a synced timeline and plan collision-free arm motion with MoveIt 2*

## 1. Introduction

**Rerun** and **Foxglove** let you inspect synced camera, 3D, and motor data on one timeline; **MoveIt 2** is the open-source standard for planning collision-free robot arm motion.

Instead of searching through `std::cout` (raw terminal prints) after a dropped mug, scrub the timeline back to `t = 4.25 s` to inspect **camera frame + torque spike + planned vs actual pose** synced to the millisecond.

**How this builds toward Sim → Humanoid:** Complex manipulation and humanoid failures are almost never obvious from logs alone. Time-synced 3D visualization plus collision-free planning lets you diagnose sim-to-real mismatches fast and safely plan upper-body reaches.

**Read / clone:** [Rerun — Fast Multimodal Robotics Visualizer](https://rerun.io/) · [Foxglove — Robot Data & Telemetry Studio](https://foxglove.dev/) · [MoveIt 2 Motion Planning Docs](https://moveit.picknik.ai/)

---

## 2. Quickstart — Jump Straight to What We're Building

Pop open a live Rerun viewer plotting a 1-second joint wave in 6 lines of Python:

```python
import math, rerun as rr
rr.init("hello_joint", spawn=True)
for i in range(60):
    rr.set_time_seconds("sim_time", i * 0.02)
    rr.log("joints/shoulder", rr.Scalars(math.sin(i * 0.1)) if hasattr(rr, "Scalars") else rr.Scalar(math.sin(i * 0.1)))
```
**Expected output:** Rerun desktop viewer opens with an interactive sine-wave plot you can scrub across `sim_time`.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Rerun Multimodal Logging

- [ ] Watch [Intro to Rerun](https://www.youtube.com/watch?v=kzafl642qqs).
- [ ] **Focus:** static vs timeline logs (`rr.set_time`), entity paths (`world/cloud`, `camera/rgb`, `joints/shoulder`).
- [ ] **Done:** **Ex 1** scrubs synced 3D cloud, video, and sine curve.

> **Why it matters:** Seeing video, 3D geometry, and joint plots move together makes perception and timing bugs obvious in seconds.

**Try it:**

- [ ] **Ex 1 (First Rerun Log):** `pip install rerun-sdk` and log a 3D animated point cloud + your webcam image + a live sine-wave joint angle scalar curve in one Python viewer.

> **Solution (Ex 1):** [[Rerun, Foxglove & MoveIt 2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~30 min) — Foxglove & WebSocket Bridge

- [ ] Watch [Foxglove 5-Min Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg) + [Web Monitoring](https://www.youtube.com/watch?v=S0dwRNwI050).
- [ ] **Focus:** `foxglove_bridge` **WebSocket** (`8765`) bypassing multicast **DDS** (ROS 2 discovery) issues.
- [ ] **Done:** **Ex 2** plots `/sim/joint_states` live.

> **Why it matters:** Connecting to a robot over Wi-Fi/LAN without fighting DDS multicast saves major frustration on real hardware like your RPi 5.

**Try it:**

- [ ] **Ex 2 (Foxglove ROS 2 Bridge):** Connect Foxglove to your running ROS 2 topics via `foxglove_bridge` (works over **LAN** [local network] to your **RPi 5** too!).

> **Solution (Ex 2):** [[Rerun, Foxglove & MoveIt 2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~45 min) — MoveIt 2 Pipeline Architecture

- [ ] Watch [MoveIt 2 Crash Course](https://www.youtube.com/watch?v=-xDyxxRiW7M) *(Part 1: first 40 min)*.
- [ ] **Focus:** **FCL** (collision checks), **KDL/TRAC-IK** (inverse kinematics), **OMPL RRT-Connect** (path planning), and time parameterization.
- [ ] **Done:** you can trace the flow from target gripper pose → IK → collision-free path → timed joint trajectory.

> **Why it matters:** MoveIt 2 bundles collision checking, IK, and trajectory smoothing — letting you prototype manipulation safely in sim before moving real joints.

### Day 4 (~40 min) — MoveIt 2 Quickstart in RViz2

- [ ] **Focus:** interactive planning scene obstacles, `OMPLPlanner` / `RRTConnect`, and **Plan & Execute**.
- [ ] **Done:** **Ex 3** Panda arm plans cleanly around a collision box.

> **Why it matters:** Adding a real obstacle and watching the planner reroute builds instant intuition for how collision-free arm control behaves near limits.

**Try it:**

- [ ] **Ex 3 (MoveIt 2 Quickstart):** Run the MoveIt 2 Panda arm demo in **RViz2** (ROS 2's 3D viewer), drag the interactive 3D gripper marker around an obstacle, and watch **OMPL (RRT-Connect)** (sampling-based path planner) solve collision-free joint trajectories!

> **Solution (Ex 3):** [[Rerun, Foxglove & MoveIt 2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~25 min) — Jazzy Config & Pick-and-Place Preview

- [ ] Bookmark & skim [Jazzy Config](https://www.youtube.com/watch?v=c2Cm5bYHNFo) *(first 15 min)* & [Pick & Place](https://www.youtube.com/watch?v=SqVqyGrzpag) *(first 15 min)*.
- [ ] **Focus:** how your custom URDF maps into MoveIt Setup Assistant and pick-and-place stages.
- [ ] **Done:** B1 tooling stack complete—ready to move into Module B2 robotics math!

> **Why it matters:** Knowing how to configure your own robot in MoveIt 2 connects B1's ROS 2 infrastructure directly to B2's kinematics and grasping math.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Rerun` | Code-first visualizer for logging 3D clouds, images, and plots onto one synced timeline |
| `Foxglove` | Desktop/web studio for live ROS 2 telemetry, plotting, and bag replay |
| `MoveIt 2` | Standard open-source ROS 2 framework for collision-free arm motion planning |
| `std::cout` | Standard C++ terminal text printing (hard to line up with images or torques) |
| `t` / `sim_time` | Elapsed simulation timestamp (seconds) syncing every logged panel |
| `rr.set_time` / `set_time_seconds` | Rerun calls stamping subsequent logs onto a named clock timeline |
| `DDS` | Data Distribution Service — ROS 2's peer-to-peer layer (multicast often breaks over Wi-Fi) |
| `foxglove_bridge` / `WebSocket` | ROS 2 node streaming topics over one TCP port (`8765`), bypassing DDS multicast issues |
| `LAN` / `TCP` / `ufw` | Local Area Network / reliable network transport / Ubuntu Firewall (`8765/tcp`) |
| `RPi 5` (`<RPI5_IP>`) | Raspberry Pi 5 onboard computer and its local network IP address |
| `RViz2` | ROS 2's built-in 3D viewer for robot arms, frames, and MoveIt 2 markers |
| `FCL` | Flexible Collision Library — geometry engine checking link/obstacle collisions |
| `KDL` / `TRAC-IK` | Inverse Kinematics (IK) solvers finding joint angles for a target gripper pose |
| `OMPL` | Open Motion Planning Library — randomized path planners used by MoveIt 2 |
| `RRT-Connect` | Fast two-tree sampling planner growing from start and goal around obstacles |
| `Time parameterization` | Assigning safe speeds and accelerations to a geometric path |
| `BGR` / `RGB` | Color order: OpenCV captures Blue-Green-Red; Rerun expects Red-Green-Blue |
| `R` / `R.T` | 3×3 rotation matrix and its transpose spinning the 3D point cloud |
| `q` / `rad` | Joint angle in radians (π rad = 180°) |

---

## 5. Next Module

← [[SLAM Toolbox & Nav2]]  |  **Next:** [[Modern Robotics (Kinematics & Dynamics)]] — Ground all that middleware in the formal kinematics and dynamics behind motion.


---

<!-- [26/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B2 - Control & Robotics Math/MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB).md -->

# MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)

*1-Week Module · Module B2 · Goal: Plan collision-free paths, close feedback control loops, verify grasp closure, and model wheeled mobile robots*

## 1. Introduction

This note covers Chapters 10–13 of *Modern Robotics*: finding collision-free paths, using sensor feedback to control motion, checking whether a grasp locks an object in place, and modeling wheeled mobile robots.

> **How to use:** Check off **each lecture video** as you go, then run the matching `RTB` / `PythonRobotics` follow-up to see planning, control, grasping, and mobile robots live.

**How this builds toward Sim → Humanoid:** These 4 chapters tie the whole robot brain together: motion planning (`PRM`/`RRT*`), closed-loop feedback (`p_servo`/force control), contact-based grasping (form/force closure), and nonholonomic odometry drift.

---

## 2. Quickstart — Jump Straight to What We're Building

Test whether 4 frictionless finger pushes lock a square object in **form closure** in 6 lines of SciPy:

```python
import numpy as np
from scipy.optimize import linprog
pts = np.array([[0.5, -1], [1, 0.5], [-0.5, 1], [-1, -0.5]], float)
normals = np.array([[0, 1], [-1, 0], [0, -1], [1, 0]], float)
F = np.vstack([pts[:, 0] * normals[:, 1] - pts[:, 1] * normals[:, 0], normals.T])
print("Rank:", np.linalg.matrix_rank(F), "| Form closure:", linprog(np.ones(4), A_eq=F, b_eq=np.zeros(3), bounds=(1.0, None)).success)
```
**Expected output:** `Rank: 3 | Form closure: True` (change `0.5 → 0.0` and it flips to `False`!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Chapter 10 (Part 1): C-Space Obstacles & Graph Search

*Big idea: Find a collision-free path from start to goal through cluttered space (including `C-space` = configuration space obstacles).*

- [ ] [Chapter 10 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-10-autoplay/) *(optional playlist view)*
- [ ] [10.1. Overview of Motion Planning](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-1-overview-of-motion-planning/)
- [ ] [10.2.1. C-Space Obstacles](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-2-c-space-obstacles/)
- [ ] [10.2.3. Graphs and Trees](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-10-autoplay/) *(in Ch. 10 Autoplay)*
- [ ] [10.2.4. Graph Search](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-2-4-graph-search/)
- [ ] [10.3. Complete Path Planners](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-3-complete-path-planners/)

> **Why it matters:** Turning 3D obstacles into `C-space` maps lets a planner treat a whole multi-joint robot as a single moving point.

### Day 2 (~45 min) — Chapter 10 (Part 2): Grids, Sampling, Potential Fields & Optimization

- [ ] [10.4. Grid Methods for Motion Planning](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-10-autoplay/) *(in Ch. 10 Autoplay)*
- [ ] [10.5. Sampling Methods for Motion Planning (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-5-sampling-methods-for-motion-planning-part-1-of-2/)
- [ ] [10.5. Sampling Methods for Motion Planning (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-5-sampling-methods-for-motion-planning-part-2-of-2/)
- [ ] [10.6. Virtual Potential Fields](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-6-virtual-potential-fields/)
- [ ] [10.7. Nonlinear Optimization](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-7-nonlinear-optimization/)

> **Why it matters:** Grid search (`A*`) stalls in high dimensions; sampling (`PRM`/`RRT*`) scales to 7-DOF arms and humanoid upper bodies.

**Practical Follow-Up — Ch. 10 (`RTB` + `PythonRobotics`):**

- [ ] **Run it:** Draw a wall in `RTB`'s `BinaryOccupancyGrid` (2D free/blocked grid map) and let `PRMPlanner` (`PRM` = Probabilistic Roadmap) steer around it — then try `a_star.py` (`A*` grid search) / `rrt_star.py` (`RRT*` tree planner) in [[PythonRobotics Algorithms]] to watch the search tree grow live!

> **Solution (Example + Solution — Ch. 10 (`PRMPlanner` Around a Wall)):** [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~50 min) — Chapter 11 (Part 1): Error Dynamics & Velocity Control

*Big idea: Use sensor feedback to shrink tracking error to zero smoothly (no overshoot, no shaking).*

- [ ] [11.1. Control System Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-1-control-system-overview/)
- [ ] [11.2.1. Error Response](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-2-1-error-response/)
- [ ] [11.2.2. Linear Error Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-2-2-linear-error-dynamics/)
- [ ] [11.2.2.1. First-Order Error Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-2-2-1-first-order-error-dynamics/)
- [ ] [11.2.2.2. Second-Order Error Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 11 TOC)*
- [ ] [11.3. Motion Control with Velocity Inputs (Part 1 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-3-motion-control-with-velocity-inputs-part-1-of-3/)
- [ ] [11.3. Motion Control with Velocity Inputs (Part 2 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-3-motion-control-with-velocity-inputs-part-2-of-3/)
- [ ] [11.3. Motion Control with Velocity Inputs (Part 3 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-3-motion-control-with-velocity-inputs-part-3-of-3/)

> **Why it matters:** Recognizing overdamped vs underdamped error responses lets you diagnose shaky or sluggish robot joints on sight.

### Day 4 (~45 min) — Chapter 11 (Part 2): Torque, Force & Hybrid Control

- [ ] [11.4. Motion Control with Torque or Force Inputs (Part 1 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-4-motion-control-with-torque-or-force-inputs-part-1-of-3/)
- [ ] [11.4. Motion Control with Torque or Force Inputs (Part 2 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 11 TOC)*
- [ ] [11.4. Motion Control with Torque or Force Inputs (Part 3 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 11 TOC)*
- [ ] [11.5. Force Control](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 11 TOC)*
- [ ] [11.6. Hybrid Motion-Force Control](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-6-hybrid-motion-force-control/)

> **Why it matters:** Wiping a table or inserting a peg requires controlling *position* along one axis and *force* along the perpendicular axis simultaneously.

**Practical Follow-Up — Ch. 11 (`RTB` + PID/LQR):**

- [ ] **Run it:** Drive `Panda`'s hand to a goal pose (`Tep`) using `rtb.p_servo` (proportional velocity servo — pure first-order velocity error control, 11.3!; inside the loop, `pinv` = pseudoinverse of `jacobe(q)`, the body Jacobian), then jump to [[PID, LQR & State-Space Control]] for drone `PID` (Proportional-Integral-Derivative) & cart-pole `LQR` (Linear-Quadratic Regulator).

> **Solution (Example + Solution — Ch. 11 (`p_servo` Velocity Control)):** [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~45 min) — Chapter 12 (Part 1): Contacts & Form Closure

*Big idea: Where should fingers touch an object so it cannot slip or spin out of your grip?*

- [ ] [Grasping and Manipulation](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.1.1. First-Order Analysis of a Single Contact](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-1-first-order-analysis-of-a-single-contact/)
- [ ] [12.1.2. Contact Types: Rolling, Sliding, and Breaking](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-2-contact-types-rolling-sliding-and-breaking/)
- [ ] [12.1.3. Multiple Contacts](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-3-multiple-contacts/)
- [ ] [12.1.6. Planar Graphical Methods (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.1.6. Planar Graphical Methods (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-6-planar-graphical-methods-part-2-of-2/)
- [ ] [12.1.7. Form Closure](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-7-form-closure/)

> **Why it matters:** Tells you whether a geometric grip physically blocks every possible slip or twist even with zero friction.

### Day 6 (~45 min) — Chapter 12 (Part 2): Friction, Force Closure & Manipulation

- [ ] [12.2.1. Friction](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.2.2. Planar Graphical Methods](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-2-2-planar-graphical-methods/)
- [ ] [12.2.3. Force Closure](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.2.4. Duality of Force and Motion Freedoms](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.3. Manipulation and the Meter-Stick Trick](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.3. Transport of an Assembly](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*

> **Why it matters:** Tells you if a grasp will drop or spin the cup when bumped — `scipy.optimize.linprog` (linear program solver) simply checks whether your finger forces (`F` = wrench matrix built from torque `tau` and inward push directions `normals`) can cancel out *every* possible nudge.

**Practical Follow-Up — Ch. 12 (NumPy / SciPy):**

- [ ] **Run it:** Test if 4 frictionless finger pushes around a square lock it in **form closure** (geometric grip that blocks all motion without friction; change `0.5 → 0.0` to watch it unlock and spin!).

> **Solution (Example + Solution — Ch. 12 (4-Finger Form Closure Check)):** [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 7 (~55 min) — Chapter 13: Wheeled Mobile Robots

*Big idea: Omniwheels can strafe sideways; cars/diff-drive robots cannot (`nonholonomic` = cannot slide directly sideways!). That changes planning, control, and `odometry` (pose estimated from counting wheel turns).*

- [ ] [13.1. Wheeled Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-1-wheeled-mobile-robots/)
- [ ] [13.2. Omnidirectional Wheeled Mobile Robots (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-2-omnidirectional-wheeled-mobile-robots-part-1-of-2/)
- [ ] [13.2. Omnidirectional Wheeled Mobile Robots (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-2-omnidirectional-wheeled-mobile-robots-part-2-of-2/)
- [ ] [13.3.1. Modeling of Nonholonomic Wheeled Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-1-modeling-of-nonholonomic-wheeled-mobile-robots/)
- [ ] [13.3.2. Controllability of Wheeled Mobile Robots (Part 1 of 4)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-2-controllability-of-wheeled-mobile-robots-part-1-of-4/)
- [ ] [13.3.2. Controllability of Wheeled Mobile Robots (Part 2 of 4)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 13 TOC)*
- [ ] [13.3.2. Controllability of Wheeled Mobile Robots (Part 3 of 4)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 13 TOC)*
- [ ] [13.3.2. Controllability of Wheeled Mobile Robots (Part 4 of 4)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-2-controllability-of-wheeled-mobile-robots-part-4-of-4/)
- [ ] [13.3.3. Motion Planning for Nonholonomic Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-3-motion-planning-for-nonholonomic-mobile-robots/)
- [ ] [13.3.4. Feedback Control for Nonholonomic Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-4-feedback-control-for-nonholonomic-mobile-robots/)
- [ ] [13.4. Odometry](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-4-odometry/)
- [ ] [13.5. Mobile Manipulation](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-5-mobile-manipulation/)

> **Why it matters:** Tiny wheel noise piles up into massive position drift—explaining firsthand why real robots fuse odometry with an **EKF** or **SLAM Toolbox**.

**Practical Follow-Up — Ch. 13 (`PythonRobotics` + `RTB`):**

- [ ] **Run it:** Drive a simulated `diff-drive` robot in a square with tiny wheel noise (`v` = forward speed, `w` = turn rate, `dt` = time step) to feel **odometry drift** — then jump straight to `extended_kalman_filter.py` (`EKF` = Extended Kalman Filter, fuses noisy sensors) & `pure_pursuit.py` in [[PythonRobotics Algorithms]]!

> **Solution (Example + Solution — Ch. 13 (Diff-Drive Odometry Drift)):** [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RTB` | Robotics Toolbox for Python (`robotics-toolbox-python`) |
| `spatialmath` | Python library bundled with `RTB` for 3D pose objects (`SE3`) |
| `TOC` | Table of contents (the chapter index page on the course site) |
| `C-space` | Configuration space — list of all joint angles describing the robot |
| `BinaryOccupancyGrid` | 2D grid map marking cells free (`0`) or blocked (`1`) |
| `PRM` / `PRMPlanner` | Probabilistic Roadmap — links random free points to build a path map |
| `A*` (`a_star.py`) | Grid search algorithm that finds the shortest collision-free path |
| `RRT*` (`rrt_star.py`) | Optimal Rapidly-exploring Random Tree — grows a tree around obstacles |
| `PID` / `LQR` | Proportional-Integral-Derivative / Linear-Quadratic Regulator controllers |
| `DOF` | Degrees of freedom — independent joints (`Panda` has 7) |
| `q` / `qr` / `fkine()` | Joint angles / ready pose / Forward Kinematics (`q → T`) |
| `SE3` / `Tep` / `T.t` | 4×4 pose object / target end-effector pose / `[x, y, z]` position |
| `p_servo` | Proportional velocity servo — turns pose error into hand velocity |
| `jacobe(q)` | Body (hand-frame) Jacobian matrix — maps joint speeds to hand speed |
| `pinv` / `@` | Pseudoinverse (safe "inverse" for non-square matrices) / matrix multiply |
| `v` / `w` (`ω`) | Linear velocity (forward speed) / angular velocity (turn rate) |
| `mm` / `m` | Millimeters / meters (distance units) |
| `tau` (`τ`) | Torque — twisting effect of a finger push about the origin |
| `F` | Wrench matrix — stacks torques and x/y forces from each finger contact |
| `pts` / `normals` | Finger contact coordinates / inward unit push directions |
| `linprog` | Linear program solver checking if positive finger forces cancel out |
| `matrix_rank` | Independent directions the grasp controls (`3` = full 2D plane control) |
| `form closure` | Geometric grip where fingers lock an object without needing friction |
| `nonholonomic` | Cannot strafe directly sideways (e.g., cars and diff-drive robots) |
| `diff-drive` | Differential-drive robot — steers by varying left/right wheel speeds |
| `odometry` (`s_odo`) | Pose estimate from counting wheel turns (drifts as errors add up) |
| `dt` / `s` (`x, y, th`) | Time step (seconds) / robot pose state (position + heading angle `θ`) |
| `EKF` | Extended Kalman Filter — fuses noisy sensors to fix odometry drift |
| `SLAM` | Simultaneous Localization and Mapping — maps surroundings while tracking pose |

---

## 5. Next Module

← [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)]]  |  **Next:** [[PID, LQR & State-Space Control]] · [[PythonRobotics Algorithms]] — Tune real feedback loops and watch classic algorithms animate live.


---

<!-- [27/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B2 - Control & Robotics Math/PID, LQR & State-Space Control.md -->

# PID, LQR & State-Space Control

*1-Week Module · Module B2 · Goal: Tune rock-solid PID loops (with anti-windup) and compute optimal LQR gains (`u = -Kx`) to balance a cart-pole*

## 1. Introduction

Frontier robots pair fast, low-level classical loops (**PID** and **LQR**) with learned high-level AI policies for rock-solid balance and tracking.

- **PID:** Hand-tuned `Kp, Ki, Kd` gains applied to each separate error channel.
- **LQR:** Minimizes $\sum x^\top Q x + u^\top R u$ given `(A, B, Q, R)` → returns the optimal gain matrix `K` (`u = -Kx`).

**How this builds toward Sim → Humanoid:** Even RL-trained humanoids run low-level PD/PID torque loops on every joint at 500–1000 Hz, and LQR's `Q`/`R` cost tradeoff is the exact mental ancestor of MPC and RL reward shaping.

**Read / clone:** [PythonRobotics (PID, LQR, MPC demos)](https://github.com/AtsushiSakai/PythonRobotics) · [MIT Underactuated Robotics — Linear Control & LQR](https://underactuated.csail.mit.edu/)

---

## 2. Quickstart — Jump Straight to What We're Building

Compute an optimal LQR feedback gain matrix `K` for a cart-pole and verify all 4 closed-loop poles are stable in 8 lines:

```python
import numpy as np
from scipy.linalg import solve_continuous_are
M, m, l, g = 1.0, 0.2, 0.5, 9.81
A = np.array([[0, 1, 0, 0], [0, 0, -m*g/M, 0], [0, 0, 0, 1], [0, 0, (M+m)*g/(M*l), 0]])
B = np.array([[0], [1/M], [0], [-1/(M*l)]])
K = np.linalg.inv([[0.1]]) @ B.T @ solve_continuous_are(A, B, np.diag([1, 0.5, 20, 2]), [[0.1]])
print("K:", np.round(K, 2), "| stable:", np.all(np.real(np.linalg.eigvals(A - B @ K)) < 0))
```
**Expected output:** Prints 4 optimal gain numbers and `stable: True`.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — PID Intuition & Gravity Droop

- [ ] Watch [Brian Douglas PID](https://www.youtube.com/watch?v=UR0hOmjaHp0) + [PID Examples](https://www.youtube.com/watch?v=XfAt6hNV8XM).
- [ ] **Focus:** P oscillation, PD droop `mg/Kp`, and derivative-on-measurement (`-Kd*v`).
- [ ] **Done:** **Ex 1** reproduces `4.019 m` PD droop and `5.000 m` PID convergence.

> **Why it matters:** Almost every real drone or robot joint fails first from derivative kick or steady-state droop — not missing math.

**Try it:**

- [ ] **Ex 1 (Tune PID From Scratch):** Write a 1D drone-altitude **PID** (Proportional-Integral-Derivative) simulator (`m = 1 kg`, gravity `g = 9.81`). Step target `0 → 5 m`: observe pure P (oscillates forever), PD (steady-state droop under gravity!), and PID (zero steady-state error!).

> **Solution (Ex 1):** [[PID, LQR & State-Space Control — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~30 min) — Actuator Saturation & Anti-Windup

- [ ] Watch [Anti-Windup](https://www.youtube.com/watch?v=2L4p18-PaUo).
- [ ] **Focus:** conditional integral clamping when thrust hits `u_max = 15 N`.
- [ ] **Done:** **Ex 2** drops peak overshoot from `6.484 m` → `5.202 m`.

> **Why it matters:** Real motors always saturate—unclamped integral terms store huge invisible overshoot that slams joints or flips drones.

**Try it:**

- [ ] **Ex 2 (Anti-Windup Trap):** Clamp max thrust to `15 N` and watch the `I` (integral) term wind up and cause huge overshoot — then add integral clamping!

> **Solution (Ex 2):** [[PID, LQR & State-Space Control — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~45 min) — State-Space & Observability

- [ ] Watch Brunton [Laplace & Transfer Functions](https://www.youtube.com/watch?v=0mnTByVKqLM) + [Observability](https://www.youtube.com/watch?v=iRZmJBcg1ZA) + [LQR for the Inverted Pendulum](https://www.youtube.com/watch?v=1_UobILf3cc).
- [ ] **Focus:** `ẋ = Ax + Bu`, **LHP** (left-half-plane) poles, and linearizing `sin(θ) ≈ θ, cos(θ) ≈ 1` near upright.
- [ ] **Done:** derive cart-pole `(A, B)` & confirm `Re(eig(A-BK)) < 0`.

> **Why it matters:** State-space equations let one matrix law (`u = -Kx`) balance coupled joints simultaneously instead of hand-tuning competing PID loops.

### Day 4 (~40 min) — Robustness & LQR Tuning

- [ ] Watch Brunton [Sensitivity & Robustness](https://www.youtube.com/watch?v=7lzH-HnUFZg) + [Loop Shaping](https://www.youtube.com/watch?v=sfNwLmgK5sE).
- [ ] **Focus:** `Q` (tracking error penalty) vs `R` (actuator effort/noise penalty).
- [ ] **Done:** **Ex 3** max surviving impulse push logged.

> **Why it matters:** Learning how `Q`/`R` tradeoffs shape stiffness directly prepares you for tuning **MPC** costs and **RL** reward functions later.

**Try it:**

- [ ] **Ex 3 (LQR Cart-Pole):** Linearize the cart-pole around $\theta = 0$ (straight upright), compute `K` (optimal gain matrix) with `scipy.linalg.solve_continuous_are`, and kick the pole with an impulse disturbance. How big a push can **LQR** survive?

> **Solution (Ex 3):** [[PID, LQR & State-Space Control — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~20 min) — `Q`/`R` Tradeoff Experiment

- [ ] Re-run **Ex 3** once with `R = [[5.0]]` (lazy, cheap control) and once with `Q = diag([1, 0.5, 100, 2])` (stiff pole tracking).
- [ ] Optional bridge to MPC: watch [Steve Brunton — Model Predictive Control](https://www.youtube.com/watch?v=YwodGM2eoy4).
- [ ] **Focus:** noting how pole locations and max surviving kick shift.
- [ ] **Done:** Ready to animate planning, localization, and MPC in PythonRobotics!

> **Why it matters:** Watching `Q` and `R` directly bend physical behavior builds intuition you'll reuse in every MPC and RL project ahead.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `PID` | Proportional-Integral-Derivative — classic feedback loop reacting to present, past, and changing error |
| `P` / `PD` | Proportional-only (oscillates) / Proportional-Derivative (no integral term, so it sags under gravity) |
| `Kp` / `Ki` / `Kd` | PID tuning gains: `Kp` pushes on current error, `Ki` removes steady offset, `Kd` damps overshoot |
| `LQR` | Linear Quadratic Regulator — optimal controller solving for feedback gains mathematically |
| `x` / `u` | System state vector (positions, velocities, angles) and control command (force or torque) |
| `xᵀ Q x + uᵀ R u` | Quadratic cost balancing tracking error (`x`) against actuator effort (`u`) |
| `Q` / `R` | Weight matrices: higher `Q` demands tighter tracking; higher `R` favors gentler, cheaper control |
| `A` / `B` | Linearized dynamics matrices in `ẋ = Ax + Bu`: natural drift (`A`) and control effect (`B`) |
| `ẋ` | Time derivative of state `x` (rate of change of every state variable) |
| `K` | Optimal feedback gain matrix used in `u = -Kx` |
| `LHP` / `Re(eig(A-BK)) < 0` | Left-Half Plane — eigenvalues (poles) with negative real parts mean errors decay safely to zero |
| `ARE` (`solve_continuous_are`) | Algebraic Riccati Equation — matrix equation SciPy solves to compute LQR's optimal `K` |
| `droop` (`mg/Kp`) | Steady-state height sag under gravity when a PD controller lacks an integral (`I`) term |
| `derivative-on-measurement` | Using `-Kd*v` (measured speed) instead of error derivative to avoid spikes when targets jump |
| `Anti-windup` (`AW`) | Pausing integral buildup when thrust/torque is maxed out, preventing huge overshoot |
| `u_max` / `u_limit` | Maximum allowed actuator force or thrust (saturation limit) |
| `m` / `M` / `l` / `g` | Drone or pole mass (`m`), cart mass (`M`), pole length (`l`), gravity (`9.81 m/s²`) |
| `θ` (`th`) / `θ̇` (`thd`) | Pole angle from straight up (`rad`, `0` = upright) and angular velocity (`rad/s`) |
| `p` / `pd` / `pdd` | Cart position (`m`), velocity (`m/s`), and acceleration (`m/s²`) |
| `MPC` | Model Predictive Control — repeatedly optimizing over a future horizon when linear rules break down |
| `Laplace` / `Transfer Function` | Frequency-domain math turning differential equations into simple input/output ratios |
| `Observability` | Whether hidden internal states can be inferred from sensor measurements |
| `Loop Shaping` | Tuning gain across frequencies to balance speed, stability margin, and noise rejection |

---

## 5. Next Module

← [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)]] · [[Modern Robotics (Kinematics & Dynamics)]]  |  **Next:** [[PythonRobotics Algorithms]] — See localization, mapping, planning, and control come alive in plain Python.


---

<!-- [28/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B2 - Control & Robotics Math/PythonRobotics Algorithms.md -->

# PythonRobotics Algorithms (`AtsushiSakai/PythonRobotics`)

*1-Week Module · Module B2 · Goal: Run & tweak visual Python demos of EKF, Particle Filter, LiDAR ray-casting, A*, RRT*, Pure Pursuit & MPC*

## 1. Introduction

Minimal-dependency Python animations of core robotics algorithms — tweak one parameter and immediately watch uncertainty, occupancy grids, or path tracking respond live.

**How this builds toward Sim → Humanoid:** Before trusting black-box Nav2 or MoveIt 2 packages, seeing the exact math of localization (`EKF`/`PF`), mapping (ray-casting), planning (`A*`/`RRT*`), and tracking (`Pure Pursuit`/`MPC`) run in 100-line Python scripts makes every real-world failure transparent.

**Read / clone:** [PythonRobotics (`AtsushiSakai/PythonRobotics`)](https://github.com/AtsushiSakai/PythonRobotics)

---

## 2. Quickstart — Jump Straight to What We're Building

Clone the repo and run an animated Extended Kalman Filter tracking a moving robot in 3 commands:

```bash
git clone https://github.com/AtsushiSakai/PythonRobotics && cd PythonRobotics
pip install numpy scipy matplotlib cvxpy
python3 Localization/extended_kalman_filter/extended_kalman_filter.py
```
**Expected output:** A live Matplotlib animation showing the blue true path, black dead-reckoning drift, red EKF estimate, and green uncertainty ellipse.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Kalman & Localization (`EKF` vs `PF`)

- [ ] Watch [What is a Kalman Filter?](https://www.youtube.com/watch?v=CaCcOwJPytQ), [Tracking Example](https://www.youtube.com/watch?v=fwM66qohrJ8) & Predict/Update in [Kalman & Bayesian Filters](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/).
- [ ] **Focus:** `Q` vs `R` gain balance; single-Gaussian **EKF** (Extended Kalman Filter) vs multi-modal **PF** (Particle Filter).
- [ ] **Done:** **Ex 1** explains EKF bad-init failure.

> **Why it matters:** Every robot blends imperfect wheels with noisy sensors — knowing when a single-Gaussian filter diverges avoids catastrophic localization drift.

**Try it:**

- [ ] **Ex 1 (Localization):** Run `extended_kalman_filter.py` (**EKF**) and `particle_filter.py` (**PF**). Break the initial pose guess badly — which recovers better?

> **Solution (Ex 1):** [[PythonRobotics Algorithms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~35 min) — LiDAR Ray-Casting Occupancy Mapping

- [ ] **Focus:** ray-casting occupancy marking cells free (`0.0`), unknown (`0.5`), or occupied (`1.0`).
- [ ] **Done:** **Ex 2** prints free/unknown/occupied counts cleanly.

> **Why it matters:** This tiny script is the exact core loop inside 2D SLAM maps like `slam_toolbox`.

**Try it:**

- [ ] **Ex 2 (Mapping):** Run `ray_casting_grid_map.py` and visualize how **LiDAR** (laser scanner) hits mark *occupied* and beams mark *free* space.

> **Solution (Ex 2):** [[PythonRobotics Algorithms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~40 min) — Planning: `A*` vs `RRT*`

- [ ] Watch [Sebastian Lague A*](https://www.youtube.com/watch?v=-L-WgKMFuhE) + run `PythonRobotics` planning scripts.
- [ ] **Focus:** deterministic `A*` vs sampling `RRT*`.
- [ ] **Done:** **Ex 3** runtime/path-length comparison logged.

> **Why it matters:** Understanding why `A*` wins on flat 2D grids while `RRT*` scales to 7-DOF arms links directly to Nav2 and MoveIt 2.

**Try it:**

- [ ] **Ex 3 (Planning):** Run `rrt_star.py` (**RRT*** sampling tree) vs `a_star.py` (**A*** grid search) on the same obstacle layout — compare speed vs smoothness vs optimality!

> **Solution (Ex 3):** [[PythonRobotics Algorithms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~35 min) — Path Tracking: Pure Pursuit vs MPC

- [ ] Run both trackers in **Ex 4**.
- [ ] **Focus:** **Pure Pursuit** lookahead corner-cutting vs receding-horizon **MPC** (Model Predictive Control).
- [ ] **Done:** **Ex 4** logs the speed where **CTE** (cross-track error) spikes.

> **Why it matters:** Geometric trackers work great at low speed, but seeing corner-cutting firsthand shows why real autonomous stacks look ahead with MPC.

**Try it:**

- [ ] **Ex 4 (Tracking):** Run `pure_pursuit.py` vs `model_predictive_speed_and_steer_control.py` (**MPC**, Model Predictive Control) on a curvy path and crank the speed up until pure pursuit cuts corners!

> **Solution (Ex 4):** [[PythonRobotics Algorithms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~20 min) — Algorithm Map Review

- [ ] Jot down 1 line each: when to pick **EKF vs PF**, **A* vs RRT***, and **Pure Pursuit vs MPC**.
- [ ] **Focus:** locking in algorithm tradeoffs before scaling up to MuJoCo MPC on humanoids.
- [ ] **Done:** Ready for [[MuJoCo MPC & Underactuated Robotics]]!

> **Why it matters:** Choosing the right algorithm in 10 seconds saves days of trying to force a 2D tool onto a high-DOF humanoid problem.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Kalman Filter` | Algorithm optimally blending noisy motion predictions with noisy sensor readings |
| `EKF` | Extended Kalman Filter — nonlinear Kalman version tracking one Gaussian belief |
| `PF` | Particle Filter — tracks many weighted pose guesses (`NP` particles) at once |
| `NP` | Number of particles (e.g., `100` hypotheses in the PF script) |
| `Gaussian` / `multi-modal` | Single bell-curve estimate vs multiple separate location peaks at once |
| `Q` / `R` | Process noise (motion uncertainty) vs measurement noise (sensor uncertainty) |
| `xEst` / `PEst` / `xTrue` / `xDR` | Estimated pose, uncertainty covariance, true pose, and dead-reckoning (odometry-only) pose |
| `z` / `ud` | Noisy sensor reading (`z`) and control input (`ud`) |
| `px` / `pw` | Particle pose array and each particle's normalized weight |
| `LiDAR` | Light Detection and Ranging — laser scanner measuring distances around the robot |
| `Ray-casting` / `occupancy grid` | Tracing beams to mark cells free (`0.0`), unknown (`0.5`), or occupied (`1.0`) |
| `A*` | Deterministic grid search combining cost-so-far + heuristic for shortest 2D paths |
| `RRT*` | Optimal Rapidly-exploring Random Tree — sampling planner for continuous/high-DOF spaces |
| `DOF` | Degrees of Freedom — number of independent axes or joints a robot can move |
| `rr` / `expand_dis` / `max_iter` | A* robot radius padding / RRT* step extension length / sampling iteration cap |
| `Pure Pursuit` | Geometric path tracker steering toward a target point ahead on the curve |
| `L_d = k·v + Lfc` | Lookahead distance scaling with speed `v` (gain `k` + base lookahead `Lfc`) |
| `CTE` | Cross-Track Error — perpendicular distance from the robot to the desired path |
| `MPC` | Model Predictive Control — receding-horizon optimizer slowing cleanly ahead of sharp turns |
| `cvxpy` | Python library solving convex optimization problems (used by MPC) |
| `yaw` | Robot heading angle on the flat ground plane (`rad`) |

---

## 5. Next Module

← [[PID, LQR & State-Space Control]]  |  **Next:** [[MuJoCo MPC & Underactuated Robotics]] — Scale classical control up to real-time receding-horizon planning for humanoids.


---

<!-- [29/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B2 - Control & Robotics Math/MuJoCo MPC & Underactuated Robotics.md -->

# MuJoCo MPC & Underactuated Robotics

*1-Week Module · Module B2 · Goal: Understand underactuated energy shaping and tune live receding-horizon MPC on humanoids & quadrupeds in MJPC*

## 1. Introduction

Humanoids are **underactuated** (they have no motor bolted directly to a floating pelvis — motion comes from ground contacts). **MuJoCo MPC (MJPC)** plans real-time walking and manipulation by simulating ahead over fast contact physics.

Think of driving a car: simulate steering ahead ~2 s, execute only the first `0.05 s`, re-observe where you ended up, and **re-plan** — that sliding receding-horizon loop is **MPC**.

**How this builds toward Sim → Humanoid:** This note bridges classical control straight into DeepMind's live physics stack. Playing with MJPC cost weights teaches reward shaping and contact recovery in seconds—no hours-long RL training required.

**Read / clone:** [MuJoCo MPC / MJPC (`google-deepmind/mujoco_mpc`)](https://github.com/google-deepmind/mujoco_mpc) · [MIT 6.832 Underactuated Robotics (Russ Tedrake — Free Book + Code)](https://underactuated.csail.mit.edu/) · [MIT 6.4210 Robotic Manipulation (Russ Tedrake — Free Book)](https://manipulation.csail.mit.edu/)

---

## 2. Quickstart — Jump Straight to What We're Building

Swing a weak pendulum (`|u| ≤ 35%` of gravity torque) straight upright using energy shaping in 10 lines:

```python
import numpy as np
m, l, g, b, th, thd, dt = 1.0, 1.0, 9.81, 0.05, 0.1, 0.0, 0.01
for _ in range(1000):
    err = (th - np.pi + np.pi) % (2 * np.pi) - np.pi
    u = (-25 * err - 8 * thd) if (abs(err) < 0.35 and abs(thd) < 2) else 1.5 * (m*g*l - (0.5*m*(l*thd)**2 - m*g*l*np.cos(th))) * thd
    u = np.clip(u, -0.35*m*g*l, 0.35*m*g*l)
    thd += ((u - b*thd - m*g*l*np.sin(th)) / (m*l**2)) * dt; th += thd * dt
print(f"Final angle from upright: {np.rad2deg((th - np.pi + np.pi) % (2*np.pi) - np.pi):.2f}°")
```
**Expected output:** `Final angle from upright: 0.00°` (pumps energy cleanly and catches at the top!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Underactuation & Intro Lecture (Part 1)

- [ ] Watch MIT 6.832 [Lec 1 (2019)](https://www.youtube.com/watch?v=VeEqtTgDXFc) *(Part 1: 0:00–0:40)* (or [2009](https://www.youtube.com/watch?v=Z8oMbOj9IWM), *first 40 min*).
- [ ] **Focus:** what makes a robot **underactuated** (floating-base humanoids, Acrobot) vs fully actuated.
- [ ] **Done:** you can explain why a humanoid can't just use naive inverse dynamics everywhere.

> **Why it matters:** Real actuators are weak and humanoids float freely — learning to work *with* natural physics beats trying to overpower gravity.

### Day 2 (~50 min) — Phase Portraits & Energy Shaping

- [ ] Watch [Lec 2 Simple Pendulum](https://www.youtube.com/watch?v=-RRYZ-b9NpI) *(first 40 min)* & read Ch. 1–2 of [underactuated.csail.mit.edu](https://underactuated.csail.mit.edu/).
- [ ] **Focus:** $(\theta, \dot{\theta})$ fixed points, phase portraits, and energy shaping.
- [ ] **Done:** **Ex 3** energy-shaping law sketched & run.

> **Why it matters:** Energy shaping shows how a tiny 35%-strength actuator can still swing up and balance a heavy limb.

**Try it:**

- [ ] **Ex 3 (MIT Ch. 1–3):** Read MIT *Underactuated Robotics* Ch. 1–3 (Pendulum & **Acrobot**, 2-link underactuated arm) to understand why *swinging up* uses energy shaping instead of fighting gravity directly.

> **Solution (Ex 3):** [[MuJoCo MPC & Underactuated Robotics — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~45 min) — Trajectory Optimization (Part 1)

- [ ] Watch [Lec 7 Traj Opt](https://www.youtube.com/watch?v=O_z6su44sIQ) *(first 40 min)* & skim [RL for Robotics](https://www.youtube.com/watch?v=bPtiN8MS-LE) *(first 20 min)*.
- [ ] **Focus:** offline **Traj Opt** (trajectory optimization) vs live receding-horizon **MPC**.
- [ ] **Done:** you can list 1 strength and 1 weakness of offline traj opt vs online MPC.

> **Why it matters:** Offline plans break on the first unexpected shove — MJPC shows how fast real-time re-planning recovers instantly.

### Day 4 (~50 min) — Build & Launch MuJoCo MPC (MJPC)

- [ ] Watch [Trossen MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) *(first 30 min)*.
- [ ] **Focus:** CMake/Ninja build, `Space` pause/play, and `Ctrl + Right-click` perturbations.
- [ ] **Done:** **Ex 1** **MJPC** GUI builds & runs.

> **Why it matters:** Shoving a simulated quadruped or humanoid in real time builds instant gut feel for contact physics and balance recovery.

**Try it:**

- [ ] **Ex 1 (Build & Run MJPC):** Build `mujoco_mpc` on your dual-boot Linux LOQ (follow its **CMake/Ninja** build README) and launch the interactive GUI.

> **Solution (Ex 1):** [[MuJoCo MPC & Underactuated Robotics — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~35 min) — Live Cost Shaping & Planner Comparison

- [ ] Tune task cost weights on Humanoid or Quadruped (**Ex 2**).
- [ ] **Focus:** `upright`, `velocity`, and `control` weight tradeoffs; **`Predictive Sampling`** vs **`iLQG`**.
- [ ] **Done:** 2 visibly distinct gaits produced live via sliders.

> **Why it matters:** Developing intuition for how cost weights bend behavior pays off immediately when designing RL rewards later in the roadmap.

**Try it:**

- [ ] **Ex 2 (Play With Cost Weights):** Open the **Humanoid** or **Quadruped** task in **MJPC** — drag the goal target live and tweak cost weights (e.g., upright torso vs energy) to feel reward shaping *instantly* with zero **RL** (reinforcement learning) training time!

> **Solution (Ex 2):** [[MuJoCo MPC & Underactuated Robotics — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Underactuated` | Fewer independent motors than degrees of freedom (e.g., floating-base humanoids) |
| `MPC` | Model Predictive Control — simulate ahead, run the first tiny step, re-observe, and re-plan |
| `MJPC` (`mujoco_mpc`) | Google DeepMind's real-time interactive MuJoCo MPC app |
| `Receding-horizon` | Sliding lookahead window (e.g., always planning the next ~2 s forward) |
| `Traj Opt` | Trajectory Optimization — solving an entire motion plan mathematically (often offline) |
| `Phase portrait` | Plot of angle `θ` vs angular velocity `θ̇` showing how motion flows toward or away from balance |
| `θ` (`th`) / `θ̇` (`thd`) | Pendulum angle (`rad`; `π` = `180°` upright) and angular velocity (`rad/s`) |
| `Fixed point` | Equilibrium state where the system stays still if left alone (bottom = stable, top = unstable) |
| `Energy shaping` | Pumping energy in to match the upright energy level instead of fighting gravity head-on |
| `E` / `E_des` | Current mechanical energy (kinetic + potential) and desired upright energy (`mgl`) |
| `m` / `l` / `g` / `b` | Mass, pendulum length, gravity (`9.81 m/s²`), and joint damping/friction |
| `u` / `u_max` | Motor torque (`N·m`) and torque limit (`0.35·mgl`, just 35% of static gravity torque) |
| `wrap_pi` | Helper wrapping any angle into `[-π, π]` so errors across `±180°` never jump |
| `PD` / `LQR` | Proportional-Derivative / Linear Quadratic Regulator — local controllers catching near upright |
| `Cost weights` / `Residuals` | Tunable penalties (`Upright`, `Balance`, `Control`, `Position`) steering MJPC's behavior |
| `RL` | Reinforcement Learning — trial-and-error policy training (slower than live MJPC tuning) |
| `Predictive Sampling` | Derivative-free MJPC planner testing noisy action samples and picking the lowest cost |
| `iLQG` | Iterative Linear Quadratic Gaussian — gradient-based planner producing smoother trajectories |
| `CMake` / `Ninja` / `-j$(nproc)` | Build generator, fast parallel builder, and flag using all CPU cores |
| `Acrobot` | Classic 2-link underactuated pendulum with a motor only at the elbow |

---

## 5. Next Module

← [[PythonRobotics Algorithms]]  |  **Next:** [[OpenCV & Camera Calibration]] — Give your robot eyes using your laptop webcam and camera geometry.


---

<!-- [30/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B3 - Perception (Laptop Cam)/TAPNet Point Tracking.md -->

# TAPNet Point Tracking (`google-deepmind/tapnet`)

> [!note] Status: **Optional Side Quest** ([[2027-2028 Master Plan]])
> Not required for Phases 0–4 pass/fail gates — explore after shipping Phase 0.


*1-Week Module · Module B3 (Perception — Laptop Cam) · Goal: Track surface points across occlusions and audit re-lock accuracy with TAPIR*

## 1. Introduction

**TAPNet** (from DeepMind) tracks *any clicked pixel* — like a mug handle, cloth corner, or fingertip — through every frame of a video, **even if it hides behind something and comes back**.

**How this builds toward Sim → Humanoid:** For cloth or rope (soft, bendy **deformable objects**), a bounding box barely moves while corners twist completely. **Point tracking** outputs exact per-corner trajectories and occlusion flags for folding, cable routing, and visual feedback — giving humanoid policies fine-grained tracking beyond coarse boxes.

**Read / clone:** [TAPNet (`google-deepmind/tapnet`)](https://github.com/google-deepmind/tapnet)

---

## 2. Quickstart — Jump Straight to What We're Building

Sanity-check your occlusion test clip dimensions (`100` frames at `640×360`) before feeding it to TAPIR:

```bash
python3 -c "import cv2; c=cv2.VideoCapture('occlusion_test.mp4'); print('frames:', int(c.get(7)), 'shape:', int(c.get(3)), 'x', int(c.get(4)))"
```

**Expected output:** `frames: 100 shape: 640 x 360`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Dense Correspondence

- [ ] Skim optical flow (frame-to-frame pixel motion) in [CS231N (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) *(Part 1, <= 20 min)* & tracking in [OpenCV 5 Projects](https://www.youtube.com/watch?v=01sAkU_NvOY) *(Part 1, <= 20 min)*.
- [ ] Focus on why classic `Lucas-Kanade` drops a point during occlusion (getting blocked), while `TAPNet`/`TAPIR` re-identify it using learned visual features.
- [ ] Done when **Ex 1** records a 5 s occlusion test clip.

> **Why it matters:** Real robot workspaces are messy — arms, cups, and hands constantly block each other. Knowing why classic trackers fail makes the power of learned point tracking click immediately.

**Try it:**

- [ ] **Ex 1 (Record a Test Clip):** Use your laptop webcam to record a 5-second video waving your hand or moving a mug **briefly behind a book** (an **occlusion** test where the object gets blocked from view!).

> **Solution (Ex 1):** [[TAPNet Point Tracking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — TAPIR & SAM 2

- [ ] Watch [SAM 2 Video Segmentation](https://www.youtube.com/watch?v=E0dErcGdyhU) *(<= 45 min)* (mask tracking in video) + run **Ex 2**.
- [ ] Focus on array shapes & coordinate order: `video [T,H,W,3]`, `query_points [N,3] (t,y,x)`, `tracks [N,T,2] (x,y)`, `occlusion [N,T]`.
- [ ] Done when **Ex 2** saves `tapir_tracks.npz`.

> **Why it matters:** Coordinate-order mismatches (`(t, y, x)` going in vs `(x, y)` coming out) are the #1 silent bug in vision code — locking down the tensor shapes now saves hours of debugging later.

**Try it:**

- [ ] **Ex 2 (Run TAPNet / TAPIR Demo):** Run the official `tapnet` Colab notebook (or local RTX 4060 `GPU` if `VRAM`, i.e., graphics-card memory, fits) on your clip, tracking 10 query points (mug handle, rim, fingertips).

> **Solution (Ex 2):** [[TAPNet Point Tracking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~25 min) — Occlusion Audit

- [ ] Run **Ex 3** over your saved `tapir_tracks.npz` tracks.
- [ ] Focus on `occluded` flags and post-occlusion re-lock drift (does the dot snap back onto the handle or slide off?).
- [ ] Done when % occluded and re-lock status are logged for every point.

> **Why it matters:** A robot controller shouldn't blindly trust a guessed point while it's hidden. Checking visibility flags lets your policy wait, slow down, or re-observe when confidence drops.

**Try it:**

- [ ] **Ex 3 (Analyze Occlusion):** Check what happens during the frames the book hides the mug — did TAPNet predict `occluded=True` cleanly and re-lock (snap back onto the same spot) when the mug reappeared?

> **Solution (Ex 3):** [[TAPNet Point Tracking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `TAPNet` / `TAPIR` | DeepMind's "Track Any Point" neural networks (`TAPIR` is a faster, sharper upgraded version; `BootsTAPIR` is self-supervised) |
| `Deformable object` | Soft or bendy thing like cloth, rope, or cables whose shape changes as you move it |
| `Bounding box` | Simple rectangle around an object — hides rotation, twisting, and corner movement |
| `Occlusion` | When an object or pixel is temporarily blocked from the camera's view (e.g., behind a book) |
| `Dense correspondence` | Matching the same physical point across different video frames |
| `Optical flow` | Classic method that estimates how every pixel moved between two back-to-back frames |
| `Lucas-Kanade` | Classic optical-flow tracker that works for tiny moves but loses the point once it gets blocked |
| `SAM 2` | Segment Anything Model 2 — Meta's model that tracks object masks (exact pixel outlines) across video |
| `Query point` | A starting pixel you click and tell the model to follow |
| `video [T,H,W,3]` | Video array shape: `T` frames, height `H`, width `W`, `3` color channels (`RGB`) |
| `query_points [N,3]` | Array of `N` points to track, ordered **`(t, y, x)`** = `(frame_time, row, column)` |
| `tracks [N,T,2]` | Output trajectories for `N` points across `T` frames, ordered **`(x, y)`** = `(column, row)` |
| `occlusion [N,T]` | Per-point, per-frame raw score saying whether that point is currently hidden |
| `Logit` / `sigmoid` | Raw neural-net score (`logit`) squashed by `sigmoid` into a `0–1` probability |
| `expected_dist` | Model's predicted pixel error distance — combined with `occlusion` to decide visibility |
| `Re-lock` / `drift` | Snapping back onto the right spot after being hidden (`re-lock`), vs slowly sliding off target (`drift`) |
| `FPS` | Frames Per Second — how many video frames are captured or processed each second |
| `GPU` / `CUDA` | Graphics chip (`GPU`) and NVIDIA's compute platform (`CUDA`) used to run deep neural nets fast |
| `VRAM` | Video RAM — memory inside your GPU (RTX 4060 laptop has 8 GB) |
| `BGR` vs `RGB` | Blue-Green-Red (OpenCV default) vs Red-Green-Blue (expected by PyTorch/TAPIR) |
| `.npz` | NumPy compressed file storing multiple arrays (`tracks`, `visibles`, `query_points`) together |

---

## 5. Next Module

← [[YOLO Real-Time Detection]]  |  **Next:** [[Vision Foundation Models & Depth]] — Lift 2D pixels into metric 3D targets with vision foundation models and depth.


---

<!-- [31/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B3 - Perception (Laptop Cam)/Vision Foundation Models & Depth.md -->

# Vision Foundation Models & Depth

> [!note] Status: **Optional Side Quest** ([[2027-2028 Master Plan]])
> Not required for Phases 0–4 pass/fail gates — explore after shipping Phase 0.


*1-Week Module · Module B3 (Perception — Laptop Cam) · Goal: Segment objects with SAM 2 and lift 2D webcam pixels into 3D point clouds*

## 1. Introduction

Modern robot policies (like RT-2, OpenVLA, Figure Helix, and Gemini Robotics) don't learn to see from scratch. They start with **pretrained Vision Foundation Models (VFMs)**, **Vision-Language Models (VLMs)**, and **monocular depth estimators** that already understand objects, text prompts, and 3D shape.

**How this builds toward Sim → Humanoid:** Given pixel $(u, v)$, depth $Z$ (distance from camera), and camera intrinsics $(f_x, f_y, c_x, c_y)$ (focal lengths & image center) from [[OpenCV & Camera Calibration]]:

$$X = \frac{(u - c_x) Z}{f_x}, \quad Y = \frac{(v - c_y) Z}{f_y}, \quad Z = Z$$

That single formula bridges flat camera pixels directly into 3D coordinates a humanoid arm or gripper can reach in MuJoCo, Isaac Sim, or the real world.

**Read / clone:** [OpenVLA Project Page](https://openvla.github.io/) · [Gemini Robotics Models Overview](https://deepmind.google/models/gemini-robotics/)

---

## 2. Quickstart — Jump Straight to What We're Building

Lift a single 2D webcam pixel `(u=420, v=240)` at depth `Z=0.80 m` into camera-frame 3D `(X, Y, Z)` meters:

```python
fx, fy, cx, cy = 800.0, 800.0, 320.0, 240.0
u, v, Z = 420, 240, 0.80
print(f"3D target = ({(u - cx) * Z / fx:.2f}, {(v - cy) * Z / fy:.2f}, {Z:.2f}) m")
```

**Expected output:** `3D target = (0.10, 0.00, 0.80) m` (10 cm to the right of lens center, 80 cm forward!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — SAM 2 Segmentation

- [ ] Watch [Roboflow SAM 2](https://www.youtube.com/watch?v=Dv003fTyO-Y) + [SAM 2 Video](https://www.youtube.com/watch?v=E0dErcGdyhU); skim [Ultralytics SAM 2 Colab](https://www.youtube.com/watch?v=WWOsZVOZHP4) *(keep total video time <= 45 min)*.
- [ ] Focus on promptable point/box/text masks (exact pixel outlines) vs coarse boxes in cluttered scenes.
- [ ] Done when you cleanly isolate one mug/bottle mask and log **Ex 2**'s 3 failure modes.

> **Why it matters:** Cluttered tabletops make rectangular bounding boxes overlap neighboring objects. Pixel-exact masks tell a robot gripper exactly where the object ends and empty air begins.

**Try it:**

- [ ] **Ex 2 (Zero-Shot vs Fine-Tuned):** Compare what a general `VLM`/vision encoder (pretrained model used **zero-shot** with no extra training) understands out-of-the-box (*"point to the cup handle"*) vs what breaks (mirror reflections, clear glass, tiny depth errors).

> **Solution (Ex 2):** [[Vision Foundation Models & Depth — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Monocular Depth & 3D Lifting

- [ ] Review depth/calibration modules *(<= 45 min part)* in [Kevin Wood OpenCV Course](https://www.youtube.com/watch?v=TMqH2fYhxh0).
- [ ] Focus on **relative vs metric depth** (closer/farther vs real meters) and pinhole deprojection `(u, v, Z) → (X, Y, Z)`.
- [ ] Done when **Ex 1** builds a 3D desk point cloud in Rerun.

> **Why it matters:** A robot arm moves in 3D meters, not 2D pixels. Knowing how to lift pixels into 3D — *and* when single-camera depth gets tricked by glass or mirrors — bridges vision directly to grasping.

**Try it:**

- [ ] **Ex 1 (2D → 3D Deprojection):** Combine your calibrated camera matrix `K` (focal lengths & optical center) with a quick **monocular depth map** (distance estimated from one webcam snapshot of your desk) to plot a rough **3D point cloud** in Rerun/Open3D!

> **Solution (Ex 1):** [[Vision Foundation Models & Depth — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `VFM` | **Vision Foundation Model** — a large vision model trained on huge image datasets and reused across many tasks |
| `VLM` | **Vision-Language Model** — understands images *and* plain-English text together (e.g., *"find the mug handle"*) |
| `RT-2`, `OpenVLA`, `Figure Helix`, `Gemini Robotics` | Famous Vision-Language-Action robot models that turn camera images + text commands into robot motion |
| `DINOv2` / `SigLIP` | Pretrained **ViT** (Vision Transformer) image encoders that turn images into rich visual feature vectors |
| `ViT` | **Vision Transformer** — neural network that chops an image into small patches and processes them like words |
| `SAM 2` | **Segment Anything Model 2** — draws crisp pixel-level masks around any object you click, box, or name |
| `Monocular depth` | Estimating distance (`Z`) from a *single* ordinary webcam instead of a stereo or laser camera |
| `Relative` vs `metric depth` | `Relative` tells you *"closer vs farther"* (no guaranteed scale); `metric` gives real distance in **meters** |
| `Deprojection (lifting)` | Using camera geometry to turn a 2D pixel `(u, v)` + depth `Z` back into a 3D point `(X, Y, Z)` |
| `(u, v)` | Flat image pixel coordinates (`u` = column left-to-right, `v` = row top-to-bottom) |
| `(X, Y, Z)` | Real-world 3D coordinates relative to the camera lens |
| `K`, `fx, fy, cx, cy` | Camera **intrinsics matrix** (`K`): focal lengths (`fx, fy`) and optical center (`cx, cy`) from calibration |
| `Point cloud` | A collection of colored 3D dots `(X, Y, Z)` representing the shape of a scene |
| `Rerun` / `Open3D` | Interactive 3D visualization tools for viewing images, depth maps, and point clouds |
| `RDF` | Right-Down-Forward camera coordinate convention (`+X` right, `+Y` down, `+Z` forward out of the lens) |
| `Zero-shot` | Using a pretrained model out-of-the-box on a new object/task with *zero* extra training |
| `Fine-tuning` | Taking a pretrained model and training it a little more on your robot's specific camera views and objects |
| `Stereo` / `IR` | Two side-by-side cameras (`stereo`) or infrared depth sensors (`IR`) that measure real physical depth |
| `HF` (`-hf`) | Hugging Face model format / hub where pretrained open weights live |

---

## 5. Next Module

← [[TAPNet Point Tracking]]  |  **Next:** [[MuJoCo Core & MJCF]] — Step into physics simulation where your robot can safely learn and fall.


---

<!-- [32/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C1 - Electronics & Firmware/ESP32 & MicroPython.md -->

# ESP32, MicroPython & Arduino IDE (Deferred Hardware)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Write non-blocking `millis()` PWM firmware and a 100 Hz MicroPython IMU → UDP telemetry bridge ready to flash.*

---

## 1. Introduction

This module explains why microcontrollers handle fast low-level motor and sensor loops underneath a Raspberry Pi 5, and prepares both non-blocking C++ (`millis()`) and MicroPython IMU telemetry scripts before you buy a board.

> **Parked until you buy an ESP32/Arduino board (~₹400–₹800).** Covers X post repos #01–03.

Linux (RPi 5) has millisecond scheduling jitter (unpredictable timing delays). An **ESP32 / STM32** runs **microsecond-accurate** PWM (fast on/off control signals), encoders, and E-stops (emergency stops), streaming packets to the RPi 5 over USB/UART/CAN (serial and robot fieldbus links).

**How this builds toward Sim → Humanoid:** Humanoids pair a high-level Linux brain (vision, planning, RL policies) with low-level microcontrollers executing deterministic kHz loops right next to the sensors and motors. Practicing non-blocking timing and UDP packet streaming now prepares the exact firmware layer you'll use on every joint node.

---

## 2. Quickstart — Jump Straight to What We're Building

Test the binary packet format (`<Ifff` = timestamp + roll + pitch + yaw-rate) that your ESP32 will stream at 100 Hz over Wi-Fi/UDP to your LOQ:

```python
import struct
pkt = struct.pack("<Ifff", 12345, 2.50, -1.25, 18.40)
t_ms, roll, pitch, gz = struct.unpack("<Ifff", pkt)
print(f"[{t_ms:>7d} ms] roll={roll:+6.2f}°  pitch={pitch:+6.2f}°  gz={gz:+6.2f}°/s ({len(pkt)} bytes)")
```

*Expected output:* `[  12345 ms] roll= +2.50°  pitch= -1.25°  gz=+18.40°/s (16 bytes)` — tiny, fast, zero JSON overhead.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Arduino IDE (`arduino/arduino-ide`)](https://github.com/arduino/arduino-ide) · [MicroPython (`micropython/micropython`)](https://github.com/micropython/micropython) · [ESP32 Arduino Core (`espressif/arduino-esp32`)](https://github.com/espressif/arduino-esp32) · [Random Nerd ESP32 Guide](https://randomnerdtutorials.com/)

#### Day 1 (~45 min) — ESP32 Pins & Toolchain

- [ ] Watch [DroneBot Workshop ESP32](https://www.youtube.com/watch?v=Pr7b_Tx_ilE) + skim [ESP32 Step-by-Step](https://www.youtube.com/watch?v=tc3Qnf79Ny8).
- [ ] *Focus:* strapping pins (`GPIO0`, `2`, `12`, `15` — checked at boot), `3.3 V` limits, dual-core FreeRTOS, Arduino Core vs ESP-IDF.
- [ ] *Done:* pick valid I2C/PWM/button GPIOs using [Random Nerd Tutorials](https://randomnerdtutorials.com/).

> **Why it matters:** Picking a safe pin layout up front avoids mysterious boot failures and fried `3.3 V` inputs later.

#### Day 2 (~40 min) — Non-Blocking C++

- [ ] Watch timing/buttons/PWM sections *(≤40 min)* of [Arduino Full Course](https://www.youtube.com/watch?v=9sbdzBAFqTw).
- [ ] *Focus:* why `delay()` breaks safety loops; rollover-safe `(uint32_t)(now - last) >= interval`.
- [ ] *Done:* **Ex 1** runs PWM + debounce (ignoring button bounce) in Tinkercad with zero `delay()`.

> **Why it matters:** A single `delay(500)` makes your robot completely deaf to E-stops and falling tilt sensors for half a second.

**Try it:**

- [ ] **Ex 1 (In Tinkercad Now):** Write a non-blocking `millis()` (clock-based, non-freezing) PWM + button debounce sketch (never use `delay()` in robot firmware!).

> **Solution (Ex 1):** [[ESP32 & MicroPython — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~35 min) — MicroPython & Telemetry

- [ ] Watch [ESP32 & MicroPython (Thonny)](https://www.youtube.com/watch?v=U-_W2WzajPY) + [MicroPython Projects](https://www.youtube.com/watch?v=7FinwfZxsLk).
- [ ] *Focus:* rapid MicroPython bring-up (`I2C`, UDP) vs C++ (`arduino-esp32`) kHz loops.
- [ ] *Done:* **Ex 2** I2C IMU → UDP sender + receiver ready to flash.

> **Why it matters:** MicroPython gets sensors talking in minutes, while C++ scales cleanly when your control loop needs kilohertz speed.

**Try it:**

- [ ] **Ex 2 (Once Bought):** Read an IMU (motion sensor) over I2C (2-wire bus) on ESP32 and stream orientation packets over Wi-Fi/UDP (fast fire-and-forget packets) to your LOQ!

> **Solution (Ex 2):** [[ESP32 & MicroPython — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ESP32` / `STM32` | Low-cost microcontroller chips running exact, microsecond-level loops |
| `RPi 5` | Raspberry Pi 5 — Linux computer great for AI/comms, weak at hard microsecond timing |
| `Jitter` | Random small delays between loop ticks caused by Linux background tasks |
| `PWM` / `duty` | Pulse-Width Modulation — fast on/off signal; `duty` (`0–255`) is how long each cycle stays ON |
| `E-stop` | Emergency stop switch that immediately cuts power to actuators |
| `USB` / `UART` / `CAN` | Wired data links (USB = PC/Pi cable; UART = TX/RX serial; CAN = noise-proof robot bus) |
| `I2C` (`SDA`/`SCL`) | 2-wire sensor bus (`SDA` = data, `SCL` = clock; `0x68` = sensor's hex address) |
| `GPIO` | General-Purpose Input/Output pin on a microcontroller |
| `Strapping pins` | Boot-config pins (`GPIO0, 2, 12, 15`) checked at power-up — avoid tying heavy loads to them |
| `FreeRTOS` | Real-time OS built into ESP32 for splitting tasks cleanly across 2 CPU cores |
| `Arduino Core` / `ESP-IDF` | Simple C++ wrapper library vs Espressif's full low-level official SDK |
| `MicroPython` / `Thonny` | Lightweight Python running right on the chip; beginner-friendly editor for it |
| `delay()` vs `millis()` | `delay()` freezes the whole chip; `millis()` reads elapsed clock time so loops stay live |
| `Debounce` | Ignoring brief bouncy electrical chatter (`~25 ms`) when a mechanical button clicks |
| `INPUT_PULLUP` | Internal resistor holding an unpressed button pin HIGH until pressed to `GND` |
| `Rollover-safe` (`uint32_t`) | Unsigned 32-bit subtraction `(now - last)` stays accurate even past `49.7` days |
| `IMU` (`MPU-6050`) | Inertial Measurement Unit chip measuring acceleration + rotation rate |
| `ax, ay, az` / `gx, gy, gz` | 3-axis acceleration (in `g`) and gyroscope rotation rate (in `°/s`) |
| `dt` | Elapsed time between loop updates, in seconds |
| `Complementary filter` | Simple blend (`0.98` gyro + `0.02` accel) giving smooth, drift-free tilt angle |
| `UDP` vs `TCP` | Fast fire-and-forget packets (best for live control) vs retry-on-loss packets (can stall) |
| `Head-of-line blocking` | One delayed old packet blocking all fresh packets queued behind it |
| `LOQ` | Your host laptop receiving the live UDP telemetry stream |
| `struct.pack` / `unpack` | Python helper encoding/decoding compact binary packets (`<Ifff` = uint32 + 3 floats) |

---

## 5. Next Module

← [[KiCad PCB Design]]  |  **Next:** [[BLDC Motors & SimpleFOC]] — Upgrade from hobby servos to smooth, backdrivable brushless torque control.


---

<!-- [33/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C1 - Electronics & Firmware/BLDC Motors & SimpleFOC.md -->

# BLDC Motors & SimpleFOC (`simplefoc/Arduino-FOC`)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Understand Clarke/Park FOC torque math and stage a working SimpleFOC virtual spring-damper actuator sketch.*

---

## 1. Introduction

This module explains how **brushless motors (BLDC)** paired with smart **Field-Oriented Control (FOC)** math give modern humanoid robots smooth, safe, backdrivable joints — and walks you from the equations to a working torque-mode actuator sketch.

> **High Priority When Funded!** **Field-Oriented Control (FOC)** (math that aims magnetic force sideways for smooth torque) on **BLDC** (brushless DC) motors powers modern humanoids (Unitree G1, Figure, Berkeley Humanoid Lite).

- Hobby servos use stiff, high-ratio plastic gears that snap on impact.
- **FOC BLDC + low ratio (~6:1–10:1)** gives smooth **torque control** and **backdrivability** (yields cleanly on impact).

**How this builds toward Sim → Humanoid:** Simulation policies command exact joint torques (`τ`). FOC BLDC actuators are the real-world hardware that faithfully turns those policy commands into smooth, impact-tolerant forces at every hip, knee, and shoulder.

---

## 2. Quickstart — Jump Straight to What We're Building

Verify the core Clarke → Park FOC math numerically in 6 lines of Python (`I_peak = 2.0 A`, `θ_e = 30°`, 90° lead):

```python
import math
th = math.radians(30.0)
ia, ib, ic = 2*math.cos(math.radians(120)), 2*math.cos(0), 2*math.cos(math.radians(240))
i_alpha = (2/3) * (ia - 0.5*ib - 0.5*ic)
i_beta  = (2/3) * (math.sqrt(3)/2 * (ib - ic))
i_d =  math.cos(th)*i_alpha + math.sin(th)*i_beta
i_q = -math.sin(th)*i_alpha + math.cos(th)*i_beta
print(f"i_d={i_d:.3f} A (heat=0) | i_q={i_q:.3f} A (pure torque)")
```

*Expected output:* `i_d=0.000 A (heat=0) | i_q=2.000 A (pure torque)`.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [SimpleFOC (`simplefoc/Arduino-FOC`)](https://github.com/simplefoc/Arduino-FOC) · [SimpleFOC Official Docs](https://docs.simplefoc.com/)

#### Day 1 (~45 min) — FOC Math

- [ ] Watch [What is FOC?](https://www.youtube.com/watch?v=Nhy6g9wGHow) + Clarke/Park modules *(≤45 min)* of [FOC Training](https://www.youtube.com/watch?v=_6-_jvZe7iA).
- [ ] *Focus:* projecting 3-phase currents onto rotor frame `(d, q)` (rotating coordinates attached to the magnet), keeping $I_d = 0$, $\tau = K_t I_q$.
- [ ] *Done:* **Ex 1** verified numerically (`Id = 0, Iq = Ipeak`).

> **Why it matters:** Separating magnet-push current (`i_d`) from spinning force (`i_q`) lets a robot command exact joint torque instead of blindly guessing speed.

**Try it:**

- [ ] **Ex 1 (Theory Now):** Read SimpleFOC's *FOC Theory* intro (`Clarke/Park transforms`, magnetic encoder feedback, voltage vs current torque control — comparing open-loop voltage estimates against shunt-measured amps).

> **Solution (Ex 1):** [[BLDC Motors & SimpleFOC — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — SimpleFOC Hardware

- [ ] Read [SimpleFOC Docs](https://docs.simplefoc.com/) (*FOC Theory*, *Torque Control*).
- [ ] Watch [SimpleFOC & ESP32](https://www.youtube.com/watch?v=_VDx6vjQMKs) and [Sensorless FOC](https://www.youtube.com/watch?v=WQlTYPqzlNI).
- [ ] *Focus:* `voltage`/`dc_current`/`foc_current` modes, current sensing vs voltage-only, `AS5600` (12-bit magnetic angle sensor) alignment.
- [ ] *Done:* pick driver/sensor/current-sense mode for gimbal (`>5 Ω`) vs drone (`<0.5 Ω`) motors.

> **Why it matters:** Choosing the wrong torque mode on a low-resistance (`<0.5 Ω`) drone motor can burn out your driver or windings in seconds.

#### Day 3 (~45 min) — Haptics & Drives

- [ ] Watch [Arduino FOC Haptics](https://www.youtube.com/watch?v=xTlv1rPEqv4).
- [ ] Skim [FOC on STM32](https://www.youtube.com/watch?v=AmS22zwl2EA) + [simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC) examples.
- [ ] *Focus:* virtual springs ($\tau = -k\theta$), dampers ($\tau = -b\omega$), soft end-stops.
- [ ] *Done:* **Ex 2** sketch ready to flash on ESP32 + `AS5600` + gimbal motor.

> **Why it matters:** Turning a motor into a tunable virtual spring and damper is the exact same core idea used in compliant humanoid legs and grippers.

**Try it:**

- [ ] **Ex 2 (First Funded Actuator):** Spin a single gimbal BLDC motor + magnetic encoder (`AS5600`) with SimpleFOC in **torque mode** — feel virtual springs & dampers with your bare hand!

> **Solution (Ex 2):** [[BLDC Motors & SimpleFOC — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `BLDC` | Brushless DC motor — switches coils electronically instead of using wearing brushes |
| `FOC` | Field-Oriented Control — math that keeps magnetic force at 90° to the rotor for smooth torque |
| `QDD` | Quasi-Direct-Drive — low gear ratio (`~6:1–10:1`) so joints feel light and give on impact |
| `Backdrivability` | Ability to push a joint by hand and spin the motor backward without snapping gears |
| `PWM` / `3PWM` | Pulse-Width Modulation — fast on/off switching acting like smooth voltage (`3PWM` = 3 motor wires) |
| `SVPWM` | Space Vector PWM — smart 3-phase switching pattern extracting maximum voltage from the battery |
| `abc → αβ → dq` | Frame steps converting 3 wire currents (`a, b, c`) to fixed 2D (`α, β`), then spinning rotor frame (`d, q`) |
| `Clarke` / `Park` | Transforms mapping 3 phases to 2 fixed axes (Clarke), then rotating them with the magnet (Park) |
| `i_a, i_b, i_c`, `I_peak` | Phase currents in motor wires A, B, C (and peak sine-wave amplitude), measured in amps (`A`) |
| `i_d` / `I_d` | Direct-axis current — pushes straight at the magnet (makes heat, zero torque → target `0`) |
| `i_q` / `I_q` | Quadrature-axis current — pushes 90° sideways (makes all the twisting force / torque) |
| `V_d, V_q` / `V_α, V_β` | Commanded voltages in the spinning `(d, q)` and fixed `(α, β)` frames |
| `θ_e`, `θ_mech` | Electrical angle vs real mechanical shaft angle (`θ_e = p · θ_mech`) |
| `p` | Pole pairs — magnet pairs on the rotor (`magnets / 2`) |
| `τ`, `K_t` | Torque (twisting force, `Nm`) and motor torque constant linking current to torque (`τ = K_t · i_q`) |
| `k`, `b`, `ω` | Virtual spring stiffness (`k`), damping drag (`b`), and rotational speed (`ω`, in `rad/s`) |
| `AS5600` | Low-cost 12-bit magnetic angle sensor (`4,096` steps per revolution = `0.088°`) |
| `I2C` (`SDA`/`SCL`) | 2-wire digital sensor link (`SDA` = data line, `SCL` = clock line) |
| `ESP32` / `STM32` | Microcontroller chips running tight real-time motor control loops |
| `GPIO` | General-Purpose Input/Output pin on a microcontroller |
| `PSU` / `470 µF` cap | Power Supply Unit; large bulk capacitor soaking up sudden voltage dips |
| `R` / `R_phase` (`Ω`) | Resistance per motor coil in ohms (`>5 Ω` gimbal vs `<0.5 Ω` drone) |
| `I_rated` | Highest safe continuous current before the motor overheats |
| `Back-EMF` | Generator voltage created by a spinning motor pushing back against the supply |
| `Shunts` | Tiny precision resistors in motor paths so the board can measure live amps |
| `PI` | Proportional-Integral feedback controller holding measured current on target |
| `LPF` (`Tf`) | Low-Pass Filter smoothing noisy speed readings (`Tf` = smoothing time constant) |
| `Hz` / `kHz` | Loops per second (`1 kHz` = `1,000` times per second) |
| `rad` | Radians (angle unit; `2π rad = 360°`) |
| `DRV8313` / `SimpleFOCMini` | 3-phase power-stage driver chips/boards feeding the motor coils |
| `M6C12` / `5010` | Common brushless motor sizes used in open-source humanoids |

---

## 5. Next Module

← [[ESP32 & MicroPython]]  |  **Next:** [[Electrical Machinery & Power]] — Size batteries, regeneration protection, and gear ratios for humanoid loads.


---

<!-- [34/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Math & Physics/Physics Core (Feynman Highlights).md -->

# Physics Core (Feynman High-ROI Highlights)

*1-Week Module · Module A (Math & Physics) · Goal: Apply torque, inertia, momentum, and CoM balance directly to humanoid design*

## 1. Introduction

Skip non-mechanics Vol. 1 chapters for now and focus only on the physics that governs moving robots: **torques, inertia, balance, impacts, and vibrations**.

**How this builds toward Sim → Humanoid:** A 1 kg motor at the **hip** ($r = 0.05\,\text{m}$) adds $mr^2 = 0.0025\,\text{kg}\cdot\text{m}^2$. At the **ankle** ($r = 0.7\,\text{m}$), it jumps to $0.49\,\text{kg}\cdot\text{m}^2$ — **196× harder to swing**. That's why humanoids mount motors near the hips with belt/tendon/linkage drives and keep their `CoM` inside the `support polygon`.

> Carried over from green notes: `Atoms in motion`, `Basic Physics`, `The relation of physics to other sciences`, `Conservation of energy`, and active Week 7 `Gravitation` / `Probability`.

**High-ROI Chapters:**

- [x] Vol 1 Ch. 1–4: Atoms, Basic Physics, Energy Conservation
- [ ] **Vol 1 Ch. 9 — Newton's Laws of Dynamics:** $F = ma$ (`F` = force, `m` = mass, `a` = acceleration), numerical stepping!
- [ ] **Vol 1 Ch. 10 — Conservation of Momentum:** Impacts, foot-strike impulses, rocket/thruster intuition
- [ ] **Vol 1 Ch. 18–20 — Rotation in 2D/3D & Moment of Inertia:** Why heavy `distal` (far-from-hip) legs kill humanoid agility!
- [ ] **Vol 1 Ch. 21–24 — Harmonic Oscillator, Resonance & Transients:** Why robot frames shake and how `PID` (feedback control) avoids exciting structural resonance
- [ ] **Vol 2 (Later, with Module C) — Electromagnetism & Motors:** Inductance, `back-EMF` (opposing voltage), torque = $K_t \cdot I$ (`K_t` = torque constant, `I` = current)

**Read / clone:** [The Feynman Lectures on Physics (Online, Free)](https://www.feynmanlectures.caltech.edu/) · [Your Legacy Complete Feynman Folder](../../Foundations/Feynman's%20Lectures/)

---

## 2. Quickstart — Jump Straight to What We're Building

See in 5 lines why a 0.5 kg motor moved from hip (`0.1 m`) to ankle (`0.6 m`) takes **36× more torque** to swing:

```python
m, alpha = 0.5, 20.0  # kg, rad/s^2
for name, r in [("hip", 0.1), ("ankle", 0.6)]:
    I = m * r**2
    print(f"{name:5s}: I={I:.4f} kg*m^2 | torque={I * alpha:.3f} N*m")
```

**Expected output:** `hip  : I=0.0050 kg*m^2 | torque=0.100 N*m` · `ankle: I=0.1800 kg*m^2 | torque=3.600 N*m`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Newton & Momentum

- [ ] Watch [MIT 8.01SC Intro](https://www.youtube.com/watch?v=F3N5EkMX_ks) and skim Part 1 (<= 25 min) of [Week 1](https://www.youtube.com/watch?v=i4u7SZjoAs4)
- [ ] Read Vol 1 Ch. 9–10 ([Feynman Online](https://www.feynmanlectures.caltech.edu/), [Archive](../../Foundations/Feynman's%20Lectures/))
- [ ] Check off Ch. 9–10 above

> **Why it matters:** Explains discrete $F=ma$ stepping and impulse $J = F\Delta t = \Delta p$ (`J` = impulse, `Δt` = impact time, `Δp` = momentum change) behind foot strikes and collisions.

---

### Day 2 (~40 min) — Torque & Inertia

- [ ] Watch key parts (<= 30 min) of [Week 3](https://www.youtube.com/watch?v=dlJtUvRaGdE)
- [ ] Read Vol 1 Ch. 18–20 highlights
- [ ] Solve & verify **Ex 1** below

> **Why it matters:** Shows why $\tau = r \times F$ (`τ` = torque) and $I = \sum m_i r_i^2$ (`I` = moment of inertia) push humanoid designers to mount heavy motors at the hip.

**Try it:**

- [ ] **Ex 1 (Swing Inertia Calc):** Calculate $I = mr^2$ (`I` = moment of inertia) for a 0.5 kg motor at 0.1 m vs 0.6 m from the hip joint. How much extra torque is needed for the same angular acceleration $\ddot{\theta} = 20\,\text{rad/s}^2$ (`θ̈` = angular acceleration)?

> **Solution (Ex 1):** [[Physics Core (Feynman Highlights) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~45 min) — Oscillations & Balance

- [ ] Read Vol 1 Ch. 21–24 highlights
- [ ] Watch Part 1 (0:00–0:30, <= 55 min) of [MIT 6.832 Lec 2](https://www.youtube.com/watch?v=-RRYZ-b9NpI)
- [ ] Run **Ex 2** and watch the `CoM` (center of mass) cross the foot edge

> **Why it matters:** Connects structural resonance and keeping the `CoM` inside the `support polygon` (foot footprint) so robots stay balanced instead of wobbling or tipping.

**Try it:**

- [ ] **Ex 2 (Center of Mass):** Compute the 2D Center of Mass (`CoM`) of a simplified 3-link stick-figure humanoid (torso + thigh + shin) in Python and draw the `support polygon` (foot footprint) beneath its feet. Watch when it tips over!

> **Solution (Ex 2):** [[Physics Core (Feynman Highlights) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ROI` | Return on Investment (highest-value chapters for robotics right now) |
| `F`, `m`, `a` | Force (N), mass (kg), and linear acceleration (m/s²) |
| `J`, `Δt`, `Δp` | Impulse (`F·Δt`), impact duration, and change in momentum (`p = m·v`) |
| `τ` / `r × F` | Torque (twisting force, N·m) = lever arm `r` crossed with force `F` |
| `I` / `mr²` | Moment of inertia (resistance to spinning; grows with distance squared) |
| `θ̈` | Angular acceleration (how fast spin speed changes, in rad/s²) |
| `K_t` / `I` (motor) | Motor torque constant / electric current (`τ = K_t · I`) |
| `back-EMF` | Opposing voltage generated by a spinning motor |
| `PID` | Proportional-Integral-Derivative feedback controller |
| `CoM` | Center of Mass (average balance point of all robot link masses) |
| `support polygon` | Ground footprint under the feet (stays upright while `CoM` stays inside) |
| `distal` | Far from the body/hip (e.g., ankle or wrist — hurts agility if heavy) |

---

## 5. Next Module

← [[Probability & Estimation]]  |  **Next:** [[Statistics & ML Math (ISLP)]] — Use statistics to tell real policy improvements apart from random noise.


---

<!-- [35/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Math & Physics/Statistics & ML Math (ISLP).md -->

# Statistics & ML Math (Lean ISLP)

*1-Week Module · Module A (Math & Physics) · Goal: Spot overfitting, measure eval noise, and trust real policy improvements over luck*

## 1. Introduction

Training robot policies is applied statistics: spotting overfitting, measuring seed variance, splitting validation data cleanly, and surviving distribution shift.

**How this builds toward Sim → Humanoid:** When comparing two sim-to-real checkpoints, is **65% better than 55%**? At `N = 20` rollouts (11/20 vs 13/20), $\text{SE} = \sqrt{0.6 \times 0.4 / 20} \approx 11\%$ (`SE` = standard error). Always report confidence intervals (`CI`) across multiple seeds & larger `N` before promoting a policy to real hardware.

**Lean Chapters & Cross-Roadmap Bridge:**

| ISLP Chapter | Core Idea | Pairs With Card |
|---|---|---|
| **Ch. 2** | Bias-variance & train/test error | [[Perceptron & Gradient Descent]] |
| **Ch. 3–4** | Linear/Logistic regression & Bayes classifier | [[Probability & Estimation]] |
| **Ch. 5** | Cross-validation (`CV`) & bootstrap | Eval noise checks (Stage 4 VLAs) |
| **Ch. 6** | Ridge/Lasso (`weight_decay`) | [[Perceptron & Gradient Descent]] & [[Transformers & Attention]] |
| **Ch. 10** | Deep learning overview | [[Backprop & Neural Nets (micrograd)]] & [[CNNs & Visual Features]] |
| **Ch. 12** | `PCA` & K-means | [[Linear Algebra & 3D Transforms]] *(eigenvectors!)* |

*(Skip Ch. 11 & 13 for now. Companion book: Welch Labs **Illustrated Guide to AI** Ch. 6 — Neural Scaling Laws, p. 217.)*

**Read / clone:** [An Introduction to Statistical Learning with Python (ISLP — Free PDF/Labs)](https://www.statlearning.com/)

---

## 2. Quickstart — Jump Straight to What We're Building

See how often random noise tricks you into thinking two *identical* 60% policies differ by ≥10%:

```python
import random
rng, p_true, trials = random.Random(42), 0.6, 1000
for N in [20, 100]:
    fooled = sum(abs(sum(rng.random() < p_true for _ in range(N))/N - sum(rng.random() < p_true for _ in range(N))/N) >= 0.10 for _ in range(trials))
    print(f"N={N:3d} -> fooled by >=10% gap: {fooled/trials*100:5.1f}%")
```

**Expected output:** `N= 20 -> fooled by >=10% gap:  45.9%` · `N=100 -> fooled by >=10% gap:  13.4%`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Bias-Variance & Eval Noise

- [ ] Watch [StatQuest — Intro to ML (12m)](https://www.youtube.com/watch?v=Gv9_4yMHFhI)
- [ ] Skim `ISLP` Ch. 2 ([ISLP PDF/Labs](https://www.statlearning.com/))
- [ ] Run **Ex 1** and write down your minimum rollout count `N`

> **Why it matters:** Shows the train vs test gap and why small evals (`N=20`) look like coin-flip noise — keeping you from chasing fake policy gains.

**Try it:**

- [ ] **Ex 1 (Eval Noise Simulator):** Simulate two policies with *identical* true success rate `p = 0.6` over `N = 10, 20, 100, 500` trials (`N` = rollouts per policy), repeated 1,000 times. How often does noise fool you into thinking one beats the other by ≥10%?

> **Solution (Ex 1):** [[Statistics & ML Math (ISLP) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — Regularization & CV

- [ ] Watch Ridge/Lasso & `CV` videos via [StatQuest Index](https://statquest.org/video-index/) *(<= 25 min)*
- [ ] Watch least-squares in [MIT 18.06 Lec 1](https://www.youtube.com/watch?v=J7DzL2_Na80) *(Part 1, <= 40 min)* (skim ISLP Ch. 3–6)
- [ ] Run **Ex 2** to plot the U-shaped validation `MSE` (mean squared error)

> **Why it matters:** Connects L2 Ridge directly to `AdamW weight_decay` and teaches `CV` (cross-validation) hygiene before training big robot policies.

**Try it:**

- [ ] **Ex 2 (Bias-Variance Plot):** Fit polynomial degrees 1, 3, and 15 to noisy sine-wave points. Plot train vs validation `MSE` (mean squared error) to feel overfitting visually.

> **Solution (Ex 2):** [[Statistics & ML Math (ISLP) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ISLP` | *An Introduction to Statistical Learning with Python* (free book) |
| `ML` / `PDF` | Machine Learning / downloadable document format for the book |
| `SE` | Standard Error (typical random wiggle in a measured rate; shrinks as `1/√N`) |
| `N` | Sample size (number of robot evaluation rollouts/trials) |
| `p` | True success probability (e.g., `0.6` = succeeds 60% of the time) |
| `CI` | Confidence Interval (plausible range for the true success rate) |
| `CV` | Cross-Validation (testing on held-out splits to catch overfitting) |
| `MSE` | Mean Squared Error (average squared prediction error; lower is better) |
| `Bias` / `Variance` | Underfitting (too simple) vs overfitting (memorizing random noise) |
| `Ridge` / `Lasso` | Regularization adding L2 (`weight_decay`) or L1 penalty to prevent overfitting |
| `AdamW` | Common neural-network optimizer with built-in L2 `weight_decay` |
| `PCA` / `K-means` | Principal Component Analysis (finds main axes) / clustering algorithm |

---

## 5. Next Module

← [[Physics Core (Feynman Highlights)]]  |  **Next:** [[C# & Simulation Loop (Unity)]] — Translate that math into 3D simulation loops inside Unity.


---

<!-- [36/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C1 - Electronics & Firmware/Electrical Machinery & Power.md -->

# Electrical Machinery & Power Systems (Humanoid Spec)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Size a 6S LiPo battery pack, regen spike protection, and QDD gear ratio for a 15 kg dynamic humanoid on paper.*

---

## 1. Introduction

This module teaches how to size batteries, gear ratios, and voltage-spike protection for a dynamic humanoid robot — so landing impacts never blow your motor drivers.

On landing, falling legs back-drive motors into **generators** pumping current into the battery (regen braking). Without a BMS (battery safety board), capacitor, or brake resistor, the voltage spike blows motor drivers.

**How this builds toward Sim → Humanoid:** Simulation assumes infinite battery amps and indestructible electronics. Sizing `Wh`, `C-rate`, bulk capacitors, brake choppers, and `9:1` QDD gear ratios upfront guarantees your physical humanoid actually matches the walking power budget you tested in MuJoCo.

---

## 2. Quickstart — Jump Straight to What We're Building

Size a 15 kg humanoid's `6S` LiPo pack in 4 lines of Python (`200 W` avg for `45 min` + `25%` margin):

```python
E_wh = 200.0 * (45.0 / 60.0) * 1.25
C_ah = E_wh / 22.2
I_avg = 200.0 / 22.2
print(f"Energy={E_wh:.1f} Wh | 6S pack={C_ah:.2f} Ah ({C_ah*1000:.0f} mAh) | I_avg={I_avg:.2f} A")
```

*Expected output:* `Energy=187.5 Wh | 6S pack=8.45 Ah (8446 mAh) | I_avg=9.01 A` → pick a `6S 9,000–10,000 mAh` pack (`25C+`).

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** *Electrical Machinery Fundamentals* (Stephen J. Chapman) · *Feynman Lectures Vol. 2* (EM, Inductance, Back-EMF)

#### Day 1 (~35 min) — BLDC & Back-EMF

- [ ] Watch [BLDC How It Works](https://www.youtube.com/watch?v=bCEiOnuODac) + skim back-EMF/$K_t$ (generator voltage / torque constant) in *Electrical Machinery Fundamentals* (Chapman).
- [ ] *Focus:* $K_t = K_e$ in SI, $V_{\text{bus}}/K_e$ no-load speed, impact regen.
- [ ] *Done:* sketch torque-speed curve & solve **Ex 2** with gearbox efficiency ($\eta$).

> **Why it matters:** A motor's voltage constant sets both its top walking speed and how much voltage spike hits your electronics when a leg lands hard.

**Try it:**

- [ ] **Ex 2 (Gear Ratio Math):** Given a BLDC motor with peak torque `2 Nm` and max speed `3000 RPM`, choose a reduction ratio ($N$) to hit `16 Nm` at the knee — what is the new max knee speed in rad/s (radians per second)?

> **Solution (Ex 2):** [[Electrical Machinery & Power — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~40 min) — Power Rails & Regen

- [ ] Watch [MIT 6.002 Lec 13 (Energy & Power)](https://www.youtube.com/watch?v=TXJIhDHtHSI) + [What is FOC?](https://www.youtube.com/watch?v=Nhy6g9wGHow).
- [ ] *Focus:* $\frac{1}{2}CV^2$, $\frac{1}{2}LI^2$, BMS-disconnect spikes, TVS/brake choppers (voltage-dump protectors).
- [ ] *Done:* **Ex 1** Wh/Ah/C-rate/regen spec sheet for 15 kg humanoid.

> **Why it matters:** Sizing batteries and spike clamps on paper costs ₹0 — discovering an undersized pack or unprotected regen bus in hardware burns expensive drivers.

**Try it:**

- [ ] **Ex 1 (Power Budget):** Estimate total battery Wh (watt-hours of energy) needed for a 15 kg humanoid averaging 200 W (walking) for 45 minutes, with a 25% safety margin.

> **Solution (Ex 1):** [[Electrical Machinery & Power — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `BLDC` | Brushless DC motor — efficient, high power-to-weight electronically switched motor |
| `FOC` | Field-Oriented Control — smooth, accurate torque control math for BLDC motors |
| `Back-EMF` / `K_e` | Generator voltage created by a spinning motor; `K_e` = voltage constant (`V / (rad/s)`) |
| `K_t` | Torque constant (`Nm / A`); numerically equals `K_e` in SI metric units |
| `SI` | Standard metric unit system (meters, kilograms, seconds, volts, amps) |
| `V_bus` | Main battery/supply voltage feeding all motor drivers |
| `Regen` | Regenerative braking — falling legs turn motors into generators pumping energy back in |
| `BMS` | Battery Management System — protects cells; sudden disconnect causes voltage spikes |
| `TVS` / `Brake chopper` | Fast spike-clamping diode / resistor circuit that burns off excess regen voltage as heat |
| `½CV²`, `½LI²` | Stored energy in a capacitor (`C`, farads) and inductor (`L`, henries) |
| `Wh`, `Ah`, `mAh` | Watt-hours (total energy = `W × hours`); Amp-hours / milliamp-hours (charge capacity) |
| `C-rate` | Discharge rate relative to capacity (`1C` empties in 1 hr; `25C` allows 25× capacity in amps) |
| `LiPo` (`6S`) | Lithium-Polymer battery; `6S` = 6 cells in series (`22.2 V` nominal, `25.2 V` full) |
| `I_avg` | Average continuous current draw, in amps (`A`) |
| `Low-ESR` cap | Capacitor with very low internal resistance to swallow sharp voltage spikes |
| `XT90-S` | High-current battery plug with a built-in resistor to stop sparks on plug-in |
| `τ_m`, `τ_k` (`Nm`) | Torque at the motor shaft vs knee joint (in newton-meters) |
| `ω_m`, `ω_k`, `RPM` | Rotational speed in `rad/s` (radians per second) or revolutions per minute |
| `N` | Gear reduction ratio (e.g. `9:1` = 9× more torque, 1/9th the speed) |
| `η` | Gearbox efficiency (`0.90` = 90% of power survives friction) |
| `Reflected inertia` (`N²`) | How heavy the spinning motor *feels* at the output (grows with ratio squared) |
| `QDD` | Quasi-Direct-Drive — low ratio (`~8:1–10:1`) keeping joints backdrivable on impact |
| `Harmonic drive` | High-ratio (`~100:1`) zero-play gearbox — very strong, hard to backdrive |

---

## 5. Next Module

← [[BLDC Motors & SimpleFOC]]  |  **Next:** [[Sensor Fusion & Embedded Control]] — Wire IMUs and actuators together cleanly over differential CAN bus.


---

<!-- [37/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C1 - Electronics & Firmware/Sensor Fusion & Embedded Control.md -->

# Sensor Fusion & Embedded Buses (I2C / SPI / CAN)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Replace drifting raw IMU angles with an adaptive 2-state EKF and understand why humanoids run 1 kHz CAN bus.*

---

## 1. Introduction

This module explains why robots move from short-range chip buses (`I2C`/`SPI`) to noise-proof **CAN bus**, and shows how to blend a drifting gyroscope with a shaky accelerometer using complementary and Extended Kalman filters (EKF).

I2C (short-range 2-wire sensor bus) fails past ~30 cm near noisy BLDC (brushless DC) motor wires. **CAN / CAN-FD** (noise-proof robot network) uses twisted-pair differential signaling so 20+ joints talk reliably at **1 kHz** across limbs with built-in error checking.

**How this builds toward Sim → Humanoid:** Every bipedal balance loop—PID or RL—depends on a clean, low-latency body tilt estimate (`IMU → filter → CAN → 1 kHz control`). Getting adaptive EKF bias recovery right stops footstep impacts from fooling your humanoid into tipping over.

---

## 2. Quickstart — Jump Straight to What We're Building

See the core complementary filter cutoff frequency in 3 lines of Python (`α = 0.98` across loop rates):

```python
import math
for fs in (100, 200, 500):
    dt = 1.0 / fs
    tau = 0.98 * dt / 0.02
    print(f"fs={fs:3d} Hz | dt={dt*1000:4.1f} ms | tau={tau:.3f} s | fc={1/(2*math.pi*tau):.3f} Hz")
```

*Expected output:* `fs=100 Hz | tau=0.490 s | fc=0.325 Hz`, `fs=200 Hz | tau=0.245 s | fc=0.650 Hz`, `fs=500 Hz | tau=0.098 s | fc=1.624 Hz`.

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Kalman Intuition

- [ ] Watch [Kalman Filter (1/55)](https://www.youtube.com/watch?v=CaCcOwJPytQ) + [Predicted Process (29/55)](https://www.youtube.com/watch?v=H7x4yZbgNOk).
- [ ] *Focus:* gyro drift vs noisy accel tilt; predict/update balancing `Q` (model trust) vs `R` (sensor trust).
- [ ] *Done:* write **Ex 1** complementary filter & compute $f_c$ (cutoff frequency) from `α`, `dt`.

> **Why it matters:** Raw IMUs either drift sideways (gyro alone) or jitter wildly on every footstep (accel alone) — sensor fusion fixes both.

**Try it:**

- [ ] **Ex 1 (Complementary Filter):** Fuse gyroscope (smooth short-term, drifts long-term) + accelerometer (noisy short-term, knows gravity long-term) on a real IMU (motion sensor): `angle = 0.98*(angle + gyro*dt) + 0.02*accel_angle`!

> **Solution (Ex 1):** [[Sensor Fusion & Embedded Control — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — Filter Math & Bias

- [ ] Read *Kalman Filter Math* & *EKF* in [Kalman & Bayesian Filters in Python](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/).
- [ ] *Focus:* `[θ, b]` bias state, adaptive `R` when `|‖a‖ - 1g| > thresh`, `120 Ω`-terminated CAN EMI (electromagnetic noise) rejection.
- [ ] *Done:* **Ex 2** achieves `<0.5°` RMS under shakes and recovers bias.

> **Why it matters:** Real robots constantly shake and bump into things; adaptive `R` stops a landing jolt from fooling your robot into thinking it tipped over.

**Try it:**

- [ ] **Ex 2 (Upgrade to EKF):** Replace your complementary filter with the **EKF** (Extended Kalman Filter) you wrote in [[Probability & Estimation]] and compare tilt accuracy while shaking the sensor!

> **Solution (Ex 2):** [[Sensor Fusion & Embedded Control — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~25 min) — Closing the Loop

- [ ] Watch [Brian Douglas — PID Control](https://www.youtube.com/watch?v=UR0hOmjaHp0).
- [ ] *Focus:* why unfiltered IMU jitter breaks the `D` (derivative) term; clean fusion for calm balance loops.
- [ ] *Done:* trace `IMU → filter → CAN → 1 kHz PID/RL` from memory.

> **Why it matters:** Even the best PID or RL controller violently vibrates if you feed raw, unfiltered sensor noise into its velocity/derivative terms.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `I2C` | Short-range (`<30 cm`) 2-wire sensor bus; picks up noise near motors |
| `SPI` | Faster 4-wire short-range chip-to-chip bus (still vulnerable over long cables) |
| `CAN` / `CAN-FD` | Controller Area Network (Flexible Data-rate) — noise-proof twisted-pair robot bus |
| `Differential signaling` | Sending data as the voltage *difference* between two wires so noise cancels out |
| `120 Ω termination` | Resistors at both ends of a CAN cable absorbing echoes/reflections |
| `EMI` | Electromagnetic Interference — electrical noise sprayed out by motor switching wires |
| `IMU` | Inertial Measurement Unit — chip combining gyroscope + accelerometer |
| `Gyro` (`ω_k`) | Gyroscope measuring spin rate (`°/s` or `rad/s`); smooth short-term, drifts over time |
| `Accel` (`a`) | Accelerometer sensing gravity + bumps; noisy short-term, knows "down" long-term |
| `Drift` / `Bias` (`b`, `x1`) | Tiny steady gyro offset that adds up into big tilt errors over seconds |
| `Complementary filter` (`α`) | Quick blend: `α` fraction of gyro + `(1 - α)` fraction of accelerometer |
| `θ_k`, `Δt`, `f_s` | Estimated angle; loop time step (`1 / f_s`); sampling rate in `Hz` (loops/sec) |
| `τ`, `f_c` | Time constant pulling drift back; cutoff frequency separating gyro vs accel trust |
| `High-pass` / `Low-pass` | Trusting fast swings (gyro) vs slow steady pull (gravity from accel) |
| `atan2` / `NaN` | Safe full-circle (`±180°`) angle math avoiding "Not a Number" errors |
| `Kalman Filter` / `EKF` | Optimal predict-then-update estimator; Extended KF handles curved/nonlinear math |
| `Q`, `R`, `R_eff` | Process noise (trust in prediction) vs measurement noise (trust in sensor) |
| `Adaptive R` | Raising `R` temporarily during shakes so the filter ignores fake tilt spikes |
| `‖a‖ - 1g` | Difference between measured total acceleration and normal standing gravity (`1g`) |
| `S`, `K0, K1`, `inn` | Innovation variance (`p00 + R`), Kalman gains (trust weights), error (`meas - pred`) |
| `p00, p01, p11` | Uncertainty (covariance) numbers tracking confidence in `[angle, bias]` |
| `RMS` error | Root-Mean-Square average error (flags large spikes harder than a plain average) |
| `Quaternion` (`[w,x,y,z]`) | 4-number 3D rotation format that avoids angle-flip lock bugs |
| `Gimbal lock` | Losing a rotation axis when Euler tilt angles hit `±90°` pitch |
| `PID` (`D` term) | Feedback controller; the Derivative (`D`) term amplifies sensor jitter unless filtered |
| `RL` | Reinforcement Learning policy balancing and walking the robot |

---

## 5. Next Module

← [[Electrical Machinery & Power]]  |  **Next:** [[Kinematic Design & Fusion 360]] — Move from electronics into mechanical actuators, gearboxes, and frames.


---

<!-- [38/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Foundations/Module A/Foundations Of AI/PyTorch Roadmap.md -->

# PyTorch Roadmap

*1-Week Module · Module A (Foundations of AI) · Goal: Map the complete chapter-by-chapter PyTorch progression from tensors to diffusion policies*

## 1. Introduction

A chapter-by-chapter study checklist taking you from basic PyTorch tensors all the way through backpropagation, CNNs, Transformers, interpretability, and diffusion models. Use this note as your master index for the **Module A — AI & PyTorch** track: every concept here feeds directly into the neural policies powering the **Sim → Humanoid** progression (vision backbones for Stage 1 perception, MLPs for Stage 3 PPO locomotion, and Transformer/Diffusion policies for Stage 4 manipulation).

> **Pacing rule:** Split any Karpathy, Raschka, or fast.ai video longer than 1 hour into `<= 55 min` daily parts.

## 2. Quickstart — Jump Straight to What We're Building

Verify your PyTorch tensor + autograd + GPU pipeline in 4 lines before picking your first chapter:

```python
import torch
x = torch.tensor([2.0, -3.0], device="cuda" if torch.cuda.is_available() else "cpu", requires_grad=True)
loss = (x ** 2).sum()
loss.backward()
print(f"device={x.device}  loss={loss.item():.1f}  grad={x.grad.tolist()}")
```

**Expected output:** `device=cuda:0  loss=13.0  grad=[4.0, -6.0]` *(or `device=cpu` if CUDA is off)*

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Chapter 0 & 1: Setup, Tensors & Perceptron

- [ ] Learn PyTorch: Complete Modules 00–01 (Tensors — GPU-ready number arrays — & PyTorch Workflow) on learnpytorch.io
- [ ] Practice: Run `1_perceptron.ipynb` from the book repository locally to verify your Python/GPU environment
- [ ] Raschka (DL Fundamentals): Unit 1 — Implementing a Perceptron (single linear neuron) in Python and vectorizing (using matrix math instead of loops) it with matrix multiplication
- [ ] Goal: Understand weights, biases, dot products, and linear decision boundaries in pure PyTorch tensors

> **Why it matters:** A clean local setup and tensor shape fluency prevent most early crashes.

### Day 2 (~50 min) — Chapter 2: Gradient Descent

- [ ] Raschka (DL Fundamentals): Unit 3 — Computation graphs, logistic regression, and Stochastic Gradient Descent (`SGD`, mini-batch slope updates)
- [ ] Learn PyTorch: Module 02 (Neural Network Classification) on learnpytorch.io
- [ ] Goal: Write a manual training loop (`forward → loss → zero_grad → backward → step` — predict, score error, clear old slopes, compute new slopes, update weights) without guessing what each line does

> **Why it matters:** Every RL and VLA training run executes this exact 5-step loop under the hood.

### Day 3 (~50 min) — Chapter 3: Backpropagation *(split long videos into `<= 55 min` parts)*

- [ ] Karpathy (Zero to Hero): Building micrograd — Build a scalar autograd (automatic slope calculator) engine from scratch *(Part 1–3, `<= 55 min` each)*
- [ ] Karpathy (Zero to Hero): Becoming a Backprop Ninja (makemore Part 4) — Manually derive and code tensor backward passes without `loss.backward()` *(split into `<= 55 min` parts)*
- [ ] Goal: Treat autograd as a time-saver rather than a black box

> **Why it matters:** Reading raw backward passes lets you diagnose `NaN` gradients and broken policy losses in minutes.

### Day 4 (~45 min) — Chapter 4 & 5: Deep Learning & AlexNet (CNNs)

- [ ] Raschka (DL Fundamentals): Units 4 & 6 — Multilayer Perceptrons (`MLP`, stacked layers for XOR & MNIST), DataLoaders, BatchNorm, Dropout, and GPU training
- [ ] Karpathy (Zero to Hero): Watch Building makemore Part 3: Activations & Gradients, BatchNorm on Andrej Karpathy's channel *(split into `<= 55 min` parts)*
- [ ] Goal: Diagnose vanishing/exploding gradients and understand why depth and normalization work
- [ ] Raschka (DL Fundamentals): Unit 7 — Convolutional Neural Networks (`CNN`, image filter stacks), image tensors, data augmentation, and transfer learning
- [ ] Learn PyTorch: Module 03 (PyTorch Computer Vision) on learnpytorch.io
- [ ] Goal: Build and train a CNN in PyTorch and inspect feature maps, strides (filter step sizes), and receptive fields (input area each neuron sees)

> **Why it matters:** Normalization keeps deep networks trainable, while CNNs turn raw robot camera frames into reusable spatial features.

### Day 5 (~45 min) — Chapter 6 & 7: Neural Scaling Laws & Interpretability

- [ ] Raschka (DL Fundamentals): Unit 9 — Mixed-precision training (faster lower-bit math), `torch.compile` (graph compiler speedup), batch-size throughput, and multi-GPU scaling
- [ ] Karpathy (Zero to Hero): Let's reproduce GPT-2 (124M) — Real-world compute bottlenecks, throughput tuning, and loss curves *(split into `<= 55 min` parts)*
- [ ] Book Repo: Run the `6_map_gpt_4_curve.ipynb` and `6_neural_scaling_gpt_3_plot.ipynb` notebooks in `stephencwelch/ai_book`
- [ ] ARENA Curriculum: Chapter 1: Transformer Interpretability — Hands-on PyTorch exercises based on Anthropic's transformer circuits work and Neel Nanda's tutorials
- [ ] Goal: Use PyTorch forward hooks (callbacks that read layer outputs) to inspect, cache, and ablate (temporarily turn off) internal layer activations

> **Why it matters:** Scaling laws guide your compute budget on an RTX 4060, and forward hooks let you debug what a robot policy actually sees.

### Day 6 (~50 min) — Chapter 8: Attention & Transformers

- [ ] Raschka (DL Fundamentals): Unit 8 — Self-attention and Transformer basics
- [ ] Karpathy (Zero to Hero): Watch Let's build GPT: from scratch, in code, spelled out on Andrej Karpathy's channel *(split into `<= 55 min` parts)* and Let's build the GPT Tokenizer *(split into `<= 55 min` parts)*
- [ ] Bonus Walkthrough: Sebastian Raschka's Implementing a GPT model from Scratch for layer norm (`LayerNorm`), `GELU` (smooth activation), and residual connections (skip pathways)

> **Why it matters:** Self-attention is the shared backbone of RT-2, OpenVLA, ACT, π0, and Gemini Robotics.

### Day 7 (~45 min) — Chapter 9: Video and Image Generation (Diffusion)

- [ ] fast.ai (Part 2): From Deep Learning Foundations to Stable Diffusion — Start with Lesson 9: Stable Diffusion *(split into `<= 55 min` parts)*
- [ ] Goal: Implement `DDPM` (diffusion denoising) noise prediction, U-Nets, VAEs (compressors), CLIP embeddings (paired text-image vectors), and reverse-diffusion sampling schedulers in PyTorch

> **Why it matters:** Diffusion denoising unlocks multimodal robot action policies that handle multiple valid trajectories without collapsing to their average.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Tensor` | Multi-dimensional number grid that runs on GPUs and tracks gradients |
| `Vectorizing` | Replacing slow Python loops with fast matrix multiplication |
| `SGD` | Stochastic Gradient Descent: updating weights from noisy mini-batches |
| `Autograd` | PyTorch's automatic gradient engine (`loss.backward()`) |
| `zero_grad` / `step` | Clear old gradients (`zero_grad`), then apply the weight update (`step`) |
| `MLP` | Multilayer Perceptron: stack of simple linear + nonlinear layers |
| `BatchNorm` / `Dropout` | Layers that stabilize training scale / randomly drop units to reduce overfitting |
| `CNN` | Convolutional Neural Network: slides small filters across images |
| `Stride` / receptive field | Filter step size / how wide a patch of the input image a neuron sees |
| `Forward hook` / ablate | Callback to read internal layer outputs / disabling parts to test their role |
| `LayerNorm` / `GELU` | Normalization layer / smooth activation commonly used inside Transformers |
| `DDPM` / `U-Net` / `VAE` / `CLIP` | Diffusion noise model / encoder-decoder backbone / image compressor / text-image encoder |

## 5. Next Module

← [[02. Capstone Progression (Sim to Humanoid)]]  |  **Next:** [[Perceptron & Gradient Descent]] — Write your first raw gradient-descent loop in Python and PyTorch.


---

<!-- [39/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/AI & PyTorch/Perceptron & Gradient Descent.md -->

# Perceptron & Gradient Descent

*1-Week Module · Module A (AI & PyTorch) · Goal: Write a manual gradient-descent loop in Python and raw PyTorch tensors*

## 1. Introduction

Every **RL** (reinforcement learning) policy and **VLA** (vision-language-action model) trains the same core loop: **compute loss → step down $-\nabla L$** (the downhill slope). Learning rate `lr` too tiny → crawls · `lr` too huge → overshoots & diverges · **Momentum / Adam** smooths noisy mini-batches. Mastering this loop directly powers every trained policy in the **Sim → Humanoid** progression.

> **Build Your Own LLM / VLA (Stage 1 of 6):** This exact optimization loop trains every weight in your Tiny GPT (`[[Transformers & Attention]]`) and Mini-VLA (`[[Gemini Robotics SDK & Frontier VLAs]]`).
>
> Preserves completed `Perceptron.md` (green) and active `Gradient Descent.md` (red).

**Read / clone:** [3Blue1Brown — Essence of Deep Learning](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · [Welch Labs — Neural Networks Demystified](https://www.youtube.com/watch?v=bxe2T-V8XRs) · [Learn PyTorch — Module 01: Workflow Fundamentals](https://www.learnpytorch.io/01_pytorch_workflow/)

## 2. Quickstart — Jump Straight to What We're Building

Watch gradient descent hit the minimum of $(x - 3)^2 + 5$ in 5 lines of plain Python:

```python
x, lr = 0.0, 0.2
for step in range(8):
    x -= lr * 2.0 * (x - 3.0)
print(f"x={x:.4f}  loss={(x - 3.0)**2 + 5.0:.4f}")
```

**Expected output:** `x=2.9496  loss=5.0025`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — NN & GD Visuals

- [ ] Watch [3B1B — DL Ch. 1: Neural Networks (19m)](https://www.youtube.com/watch?v=aircAruvnKk) + [3B1B — DL Ch. 2: Gradient Descent (21m)](https://www.youtube.com/watch?v=IHZwWFHWa-w).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 1 — The Perceptron** *(p. 13; Build Your Own p. 40, Code p. 42, Ex p. 52)* and **Ch. 2 — Gradient Descent** *(p. 67; Code p. 84, Ex p. 99)* · *ISLP link:* Ch. 2 (bias-variance) & Ch. 6 (Ridge = `weight_decay`) in [[Statistics & ML Math (ISLP)]].
- [ ] Optional visual duo: [Welch Labs — Part 1: Data & Architecture](https://www.youtube.com/watch?v=bxe2T-V8XRs) & [Part 3: Gradient Descent](https://www.youtube.com/watch?v=5u0jaA3qAGk) (skim [Sebastian Lague — NN Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c)).
- [ ] Focus on linear decision boundaries, `-∇L` (downhill slope), and `lr` (learning rate) stability.
- [ ] Run **Ex 1** and explain why `lr = 1.05` bounces out of control.

> **Why it matters:** Watching a single 1D parabola diverge builds instant intuition for picking learning rates on real robot training runs.

**Try it:**

- [x] Understand Perceptron weights, biases & linear boundaries

- [ ] **Ex 1 (Pure Python GD):** Minimize $f(x) = (x - 3)^2 + 5$ with plain Python GD (gradient descent) using `lr = 0.01`, `0.5`, and `1.05`. Explain *visually* what happens at `lr = 1.05`!

> **Solution (Ex 1):** [[Perceptron & Gradient Descent — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — Manual PyTorch Loop

- [ ] Watch the first 30m of [PyTorch 101](https://www.youtube.com/watch?v=LyJtbe__2i0) *(or Ch. 0–1, `<= 45m` slice, of [Bourke 26h](https://www.youtube.com/watch?v=V_xro1bcAuA))* + read [Module 01](https://www.learnpytorch.io/01_pytorch_workflow/) ([learnpytorch.io](https://www.learnpytorch.io/)).
- [ ] Practice `requires_grad=True` (track slopes), `zero_()` (clear old slopes), and `torch.no_grad()` (pause tracking during updates).
- [ ] Finish **Ex 2** and recover `w ≈ 2.5, b ≈ -1.0`.

> **Why it matters:** Writing the loop with raw tensors once makes bugs like forgetting `zero_grad()` immediately obvious later.

**Try it:**

- [ ] **Ex 2 (Noisy Linear Fit):** Fit $y = 2.5x - 1$ to noisy points using a manual PyTorch training loop (`forward → loss → zero_grad → backward → step`). Do **not** use `torch.nn.Linear` on your first try — use raw `w` and `b` tensors with `requires_grad=True`.

> **Solution (Ex 2):** [[Perceptron & Gradient Descent — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Perceptron` | Single linear neuron: weighted sum plus bias that draws a straight cut |
| `RL` / `VLA` | Reinforcement Learning policy / Vision-Language-Action robot model |
| `Loss` (`L`) | Single score measuring how wrong the model's current prediction is |
| `-∇L` | Negative gradient: direction that lowers loss `L` the fastest |
| `GD` | Gradient Descent: repeatedly nudging parameters downhill along `-∇L` |
| `lr` | Learning rate: step size multiplied by the slope on each update |
| `Momentum` / `Adam` | Optimizers that smooth noisy slopes and adapt step sizes |
| `w` / `b` | Weight (slope/multiplier) and bias (offset) learned during training |
| `Tensor` | PyTorch number array (scalar, vector, or grid) that can track slopes |
| `requires_grad=True` | Flag telling PyTorch to record operations so it can compute gradients |
| `zero_grad()` / `zero_()` | Clears old gradients before a new backward pass (otherwise they add up) |
| `torch.no_grad()` | Turns off gradient tracking while updating weights or evaluating |

## 5. Next Module

← [[Onshape CAD & Robot Frames]]  |  **Next:** [[Backprop & Neural Nets (micrograd)]] — Peek inside automatic differentiation by building backprop from scratch.


---

<!-- [40/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B4 - Simulation Stack/MuJoCo Core & MJCF.md -->

# MuJoCo Core & MJCF (`google-deepmind/mujoco`)

*1-Week Module · Module B4 (Simulation Stack) · Goal: Write MJCF robots by hand, run PD control with gravity compensation, and tune contact physics*

## 1. Introduction

**MuJoCo** is DeepMind's fast, exact physics engine behind `dm_control`, `mujoco_mpc`, `mujoco_playground`, and `aloha_sim`. Learning **MJCF** (its plain-text XML robot format) is one of the highest-return skills in all of robotics.

In our **Sim → Humanoid** path, this is the foundation under every physics simulator we touch — from tabletop arms to the Unitree G1 humanoid. Every MJCF file is just a **Tree of Bodies + Joints + Actuators**:

```xml
<body name="upper_arm" pos="0 0 0.5">
  <joint name="shoulder" type="hinge" axis="0 1 0" range="-90 90"/>
  <geom type="capsule" size="0.03 0.2" mass="1.0"/>
</body>
```

- **Body:** coordinate frame with mass/inertia.
- **Joint:** motion relative to parent (`hinge`, `slide`, `free`).
- **Actuator:** applies force/torque/PD control (spring-damper motor command).

**Read / clone:** [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco) · [Comprehensive Intro to MuJoCo (from your canvas!)](https://github.com/HaoxiangYou/MujocoTutorials)

## 2. Quickstart — Jump Straight to What We're Building

By the end of the week you'll drop a hand-written MJCF robot straight into MuJoCo's interactive 3D viewer and poke it live:

```bash
python -m mujoco.viewer --mjcf=double_pendulum.xml
```

**Expected output:** Hanging capsules at `z = 1.5 m`; hold `Ctrl` + right-drag to swing them chaotically and watch damping decay.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — MJCF Basics

- [ ] Watch [Trossen AI MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (first ~20 min) and browse [MujocoTutorials](https://github.com/HaoxiangYou/MujocoTutorials) XML examples.
- [ ] Focus on `<body>` nesting, `hinge`/`slide`/`free` joints, and `<compiler angle="degree"/>`.
- [ ] Done when **Ex 1** double pendulum drags smoothly in `mujoco.viewer`.

> **Why it matters:** Being able to read and tweak `MJCF` by hand lets you build quick test rigs in minutes instead of fighting giant CAD exports.

**Try it:**

- [ ] **Ex 1 (Build From Scratch):** Write a `double_pendulum.xml` (`MJCF` file) by hand and drop it into `python -m mujoco.viewer` — poke it with `Ctrl + Right-Click` drag!

> **Solution (Ex 1):** [[MuJoCo Core & MJCF — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Stepping & PD Control

- [ ] Watch [Warehouse Robot in MuJoCo](https://www.youtube.com/watch?v=KdyoJIRqdTw) (`<= 25 min`) and [Sim-to-Real Deployment](https://www.youtube.com/watch?v=bPtiN8MS-LE) (`<= 20 min`, `mj_step` + `ctrl`).
- [ ] Focus on `qpos` (positions), `qvel` (velocities), `qfrc_bias` (gravity torque), gravity droop without feedforward, and timestep stability.
- [ ] Done when **Ex 2** holds horizontal with `< 2°` error.

> **Why it matters:** Nearly every real robot arm runs a `PD` loop plus gravity compensation under the hood. Seeing gravity droop disappear when you add `qfrc_bias` makes control theory click forever.

**Try it:**

- [ ] **Ex 2 (Control Loop in Python):** Step MuJoCo in Python (`mujoco.mj_step`), read `data.qpos`/`data.qvel` (joint positions & velocities), and apply a `PD` torque controller `ctrl = kp*(target-q) - kd*dq` (spring pull minus damping) to hold a 2-link arm straight out horizontally against gravity!

> **Solution (Ex 2):** [[MuJoCo Core & MJCF — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~45 min) — Contacts & Sim-to-Real

- [ ] Watch [Matching MuJoCo to Real Hardware](https://www.youtube.com/watch?v=gBeU6EHJLJk) (`<= 25 min`), [RL with MuJoCo Playlist](https://www.youtube.com/playlist?list=PLYExBrZNJeQg) (ep. 1–2, `<= 20 min`), skim [CoppeliaSim Playlist](https://www.youtube.com/playlist?list=PLc7bpbeTIk74RR8V1yCYnF5MT9KH2D98b), and bookmark [MuJoCo Docs](https://github.com/google-deepmind/mujoco).
- [ ] Focus on `solref="timeconst dampratio"` (contact softness/bounciness) and `friction="slide torsion roll"`.
- [ ] Done when **Ex 3** completes and you note the stiff `solref` vs timestep trade-off.

> **Why it matters:** Bad contact parameters cause jitter, objects sinking into tables, or robots slipping on air — tuning `solref` and `friction` is what keeps sim-to-real honest.

**Try it:**

- [ ] **Ex 3 (Contact Physics):** Drop a bouncy ball onto a floor plane; tweak `solref` (contact softness/damping) / `friction` attributes and see how contact softness changes bounce height and sliding.

> **Solution (Ex 3):** [[MuJoCo Core & MJCF — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 4–7 (~15–30 min/day, Optional Stretch) — Tweak & Review

- [ ] **Day 4–5:** Remove `+ data.qfrc_bias[:2]` in **Ex 2** and measure the exact steady-state droop in degrees.
- [ ] **Day 6–7:** Add a 3rd link to `double_pendulum.xml` or test a smaller `timestep` (`0.0005`) on `stiff_damped`.

> **Why it matters:** Hands-on experiments with droop and timestep stability turn MJCF from scary XML into a tool you can debug in seconds.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MuJoCo` | **Multi-Joint dynamics with Contact** — fast physics simulator built for robots and contacts |
| `MJCF` | MuJoCo's **XML** file format describing bodies, joints, shapes, gravity, and motors |
| `dm_control`, `mujoco_mpc`, `mujoco_playground`, `aloha_sim` | DeepMind / open-source robotics toolkits built on top of MuJoCo |
| `ROI` | Return on Investment — huge payoff for the time spent learning it |
| `<body>` | Rigid part of a robot (like upper arm or wheel) carrying a coordinate frame, mass, and inertia |
| `<geom>` | Solid shape attached to a body (capsule, box, sphere, floor plane) used for collisions and drawing |
| `<site>` | Invisible marker point attached to a body (handy for pivots, grippers, or targets) |
| `hinge` / `slide` / `free` (`freejoint`) | Joint types: spinning door (`hinge`), linear rail (`slide`), or floating freely in 3D (`free`) |
| `actuator` / `gear` / `ctrlrange` | Motor entry applying force/torque, scaling multiplier (`gear`), and min/max command limit (`ctrlrange`) |
| `timestep` / `integrator="RK4"` | Time gap per physics update (e.g., `0.002 s`) and the math stepper (`RK4` = 4th-order Runge-Kutta, extra accurate) |
| `mj_step` | Function that advances the physics simulation by one `timestep` |
| `qpos` / `qvel` / `ctrl` | Arrays for joint **positions**, joint **velocities**, and **motor commands** |
| `PD control` (`kp`, `kd`) | **Proportional-Derivative** spring-damper controller: `kp` pulls toward target, `kd` slows overshoot |
| `qfrc_bias` | Forces already acting on joints (gravity + spin effects) — adding it cancels gravity droop |
| `Feedforward` | Pre-computing and adding gravity torque *before* waiting for position error to build up |
| `solref="timeconst dampratio"` | MuJoCo contact softness tuning: `timeconst` = stiffness/bounce speed, `dampratio` = bounce damping (`1.0` = no bounce) |
| `friction="slide torsion roll"` | Surface grip values for sliding, twisting in place, and rolling |
| `Sim-to-real` | Making a controller tuned in simulation behave like real physical hardware |
| `RL` | **Reinforcement Learning** — training controllers through trial and error |
| `CPU` | Regular laptop processor — plenty fast for single-robot MuJoCo! |

## 5. Next Module

← [[Vision Foundation Models & Depth]]  |  **Next:** [[MuJoCo Menagerie (Unitree G1)]] — Drop straight into curated real-world robots including the Unitree G1 humanoid.


---

<!-- [41/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B4 - Simulation Stack/MuJoCo Menagerie (Unitree G1).md -->

# MuJoCo Menagerie — 73 Ready Robots (`mujoco_menagerie`)

*1-Week Module · Module B4 (Simulation Stack) · Goal: Load the Unitree G1 humanoid in MuJoCo, inspect its floating base, and run a squat test*

## 1. Introduction

**MuJoCo Menagerie** is DeepMind's library of ready-made, physics-tuned **MJCF** models of real robots — including **Unitree G1**, **Spot**, **ALOHA**, **Franka Panda**, and **SO-101** — so you don't have to build them from scratch.

This is the exact moment our **Sim → Humanoid** roadmap loads a real bipedal humanoid (`unitree_g1/g1.xml`):
- **Floating base (`freejoint`):** 6 `DOF` (`nq=7` with quaternion orientation, `nv=6`) — unactuated pelvis.
- **Legs:** 6 `DOF` each (hip yaw/roll/pitch, knee, ankle pitch/roll).
- **Waist + Arms:** balance + manipulation. Actuators carry real `ctrlrange` torque limits and gear ratios.

**Read / clone:** [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie)

## 2. Quickstart — Jump Straight to What We're Building

Clone the library and open a real 35 kg humanoid straight in MuJoCo's viewer in two commands:

```bash
git clone --depth 1 https://github.com/google-deepmind/mujoco_menagerie.git
python -m mujoco.viewer --mjcf=mujoco_menagerie/unitree_g1/scene.xml
```

**Expected output:** Unitree G1 loads upright in the interactive viewer with its unactuated `floating_base_joint` (`nq=7, nv=6`).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Humanoid Anatomy

- [ ] Watch [Modern Robotics Ch. 2.2](https://www.youtube.com/watch?v=PCeP30q795g) (`<= 20 min`) and [Trossen AI MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (scene loading, `<= 15 min`), and clone [mujoco_menagerie](https://github.com/google-deepmind/mujoco_menagerie).
- [ ] Focus on `freejoint` (`nq=7` position entries with quaternion, `nv=6` velocity DOFs) and real `ctrlrange` torque limits.
- [ ] Done when **Ex 1** prints G1's joints, total mass, and torque limits.

> **Why it matters:** Seeing `nq > nv` and real `Nm` motor limits in a real humanoid model instantly explains why bipedal robots need different controllers than bolted-down arms.

**Try it:**

- [ ] **Ex 1 (Load Unitree G1):** Clone `mujoco_menagerie` and open `unitree_g1/scene.xml` in MuJoCo viewer. Inspect every joint name, `DOF` count (degrees of freedom), mass, and actuator torque limit in Python!

> **Solution (Ex 1):** [[MuJoCo Menagerie (Unitree G1) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Sim-to-Sim Control

- [ ] Watch [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs) (`<= 20 min`) and inspect `unitree_g1/g1.xml`.
- [ ] Focus on hip/knee/ankle coupling that keeps `subtree_com` (Center of Mass) directly over the feet.
- [ ] Done when **Ex 2** runs the squat demo and **Ex 3** completes the 3-morphology comparison table.

> **Why it matters:** Even a simple squat falls over in one second if ankle pitch isn't balanced. Watching G1 tip teaches the core intuition behind humanoid locomotion control.

**Try it:**

- [ ] **Ex 2 (Make It Squat):** Write a small script sending sinusoidal `PD` targets (spring-damper angle targets) to G1's hip pitch, knee, and ankle pitch joints simultaneously — watch its `CoM` (Center of Mass) move up/down and notice how quickly it tips when ankles aren't balanced!

> **Solution (Ex 2):** [[MuJoCo Menagerie (Unitree G1) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Compare 3 Morphologies):** Open **Unitree G1** (humanoid), **Franka Panda** (7-`DOF` arm), and **SO-ARM100** (low-cost arm) — write down a 5-line comparison of actuators, joint ranges, and total mass.

> **Solution (Ex 3):** [[MuJoCo Menagerie (Unitree G1) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Explore More Robots

- [ ] **Day 3–4:** Disable `ankle_pitch` compensation in **Ex 2** to watch G1 tip backward, then re-enable it.
- [ ] **Day 5–7:** Open one more Menagerie robot (e.g., `Spot` or `ALOHA`) and compare its `nq`, `nv`, and `nu`.

> **Why it matters:** Fluency with real Menagerie models means you can drop any robot morphology into your simulation and RL pipelines on day one.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MJCF` | MuJoCo's plain-text XML file format defining a robot's parts, joints, masses, and motors |
| `DOF` | **Degrees of Freedom** — number of independent directions a joint or robot can move |
| `Floating base` / `freejoint` | Unbolted robot root (like a humanoid's pelvis) that moves and tilts freely in 3D with **no motor directly attached** |
| `Fixed-base` | Robot bolted down to a table or floor (like Franka Panda or SO-ARM100) |
| `Quaternion` | 4-number way to represent 3D rotation without getting stuck at extreme angles (why `freejoint` adds `4` to `nq`, giving `3 + 4 = 7`) |
| `nq` | Length of position array `qpos` (bigger than `nv` when quaternions are present) |
| `nv` | Length of velocity array `qvel` (total mechanical DOFs) |
| `njnt` | Total number of joints in the model |
| `nu` | Total number of motors / actuators |
| `ctrlrange` | Min and max allowed motor command (real torque or angle limits) |
| `Gear ratio` | Multiplier turning small motor spin into stronger, slower joint torque |
| `Yaw` / `roll` / `pitch` | Turn left-right (`yaw`), tilt sideways (`roll`), nod forward-back (`pitch`) |
| `CoM` / `subtree_com` | **Center of Mass** — average balance point of the robot's weight (`subtree_com[0]` = whole robot) |
| `PD control` | Spring-damper torque formula pulling each joint toward a target angle |
| `Underactuated` | Fewer motors than DOFs — a walking humanoid has 6 unpowered floating-base DOFs, so it must balance using legs/ankles |
| `Tendon` | Virtual cable coupling two gripper fingers together in MuJoCo |
| `Nm` / `rad` | Newton-meters (torque/twisting force) and radians (`π rad = 180°`) |
| `Sim-to-sim` | Testing a policy trained in one simulator (e.g., Isaac Lab) inside a second simulator (e.g., MuJoCo) |

## 5. Next Module

← [[MuJoCo Core & MJCF]]  |  **Next:** [[MuJoCo Warp (GPU Parallel Sim)]] — Parallelize those worlds across thousands of GPU environments at once.


---

<!-- [42/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B4 - Simulation Stack/MuJoCo Warp (GPU Parallel Sim).md -->

# MuJoCo Warp — GPU Parallel Sim (`mujoco_warp`)

*1-Week Module · Module B4 (Simulation Stack) · Goal: Benchmark GPU-parallel MuJoCo inside 8 GB VRAM and measure real CPU vs GPU speedups*

## 1. Introduction

**MuJoCo Warp** runs **thousands of copies of a MuJoCo robot at the exact same time on one NVIDIA GPU**, turning weeks of slow CPU reinforcement learning into minutes.

In our **Sim → Humanoid** path, throughput is intelligence:
- `CPU` MuJoCo: ~1,000 steps/s
- `GPU` parallel (`mujoco_warp` / `MJX` / `Isaac Lab`): **50,000–500,000+ steps/s**

More parallel worlds means faster discovery of robust humanoid gaits and push-recovery reflexes.

**Read / clone:** [MuJoCo Warp (`google-deepmind/mujoco_warp`)](https://github.com/google-deepmind/mujoco_warp)

## 2. Quickstart — Jump Straight to What We're Building

Set up a clean `uv` environment and install `mujoco_warp` so you're ready to benchmark parallel worlds:

```bash
uv venv .venv-mjw && source .venv-mjw/bin/activate
uv pip install mujoco warp-lang
git clone --depth 1 https://github.com/google-deepmind/mujoco_warp.git && uv pip install -e mujoco_warp
```

**Expected output:** Clean install ready to run `nworld=64, 256, 1024` batches on your RTX 4060 (`vram` under `8192 MiB`).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~30 min) — GPU Parallel Physics

- [ ] Watch [Backflip RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg) (`<= 20 min`) and read the [MuJoCo Warp README](https://github.com/google-deepmind/mujoco_warp).
- [ ] Focus on how batching `nworld` (parallel robot copies) **amortizes** (spreads out) GPU kernel launch overhead.
- [ ] Done when **Ex 1** finds the highest `nworld` that fits comfortably under `8 GB` `VRAM`.

> **Why it matters:** Running 1 robot on a GPU is often *slower* than a CPU. Finding your laptop's `nworld` sweet spot unlocks massive speedups without crashing out of memory.

**Try it:**

- [ ] **Ex 1 (VRAM-Aware Benchmark):** Install `mujoco_warp` in a clean `uv` `venv` (isolated Python environment) and run a small batch benchmark (`nworld = 64, 256, 1024`). Monitor `VRAM` (GPU memory) with `nvidia-smi` to find your LOQ RTX 4060's sweet spot!

> **Solution (Ex 1):** [[MuJoCo Warp (GPU Parallel Sim) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~35 min) — Speed & Transfer

- [ ] Watch [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs) (`<= 20 min`).
- [ ] Focus on running Warp `JIT` warmup steps before timing, and why tiny `nworld` loses to `CPU`.
- [ ] Done when **Ex 2** records your `CPU` vs `GPU` speedup factor.

> **Why it matters:** Benchmarking without warmup or `wp.synchronize()` gives fake numbers. Clean timing habits tell you for sure when the GPU is actually saving you hours.

**Try it:**

- [ ] **Ex 2 (CPU vs GPU Speedup):** Time 10,000 total physics steps of a cartpole/humanoid on `CPU` (`mujoco`) vs `GPU` (`mujoco_warp`). Record the speedup factor!

> **Solution (Ex 2):** [[MuJoCo Warp (GPU Parallel Sim) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–20 min/day, Optional Stretch) — Push the Scaling Curve

- [ ] **Day 3–5:** Re-run **Ex 2** with `TOTAL_STEPS = 500_000` and `nworld = 4096` to see launch overhead vanish.
- [ ] **Day 6–7:** Log your best `steps/s` and safe `nworld` ceiling for RTX 4060 (`8 GB`) for Unitree G1 training later.

> **Why it matters:** Knowing your laptop's exact GPU sweet spot saves you from guessing `num_envs` in both MuJoCo Playground and Isaac Lab.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `mujoco_warp` (`mjw`) | GPU-accelerated version of MuJoCo built with NVIDIA **Warp** kernels |
| `MJX` / `Isaac Lab` | Two other GPU-parallel physics simulators (`MJX` uses JAX; `Isaac Lab` uses PhysX/USD) |
| `GPU` vs `CPU` | Laptop `CPU` runs 1 world fast; `GPU` runs 1,000+ worlds side-by-side |
| `RL` | **Reinforcement Learning** — needs millions of trial-and-error steps to discover good walking or balancing |
| `steps/s` (throughput) | Total physics steps completed every second across all parallel worlds combined |
| `nworld` | Number of parallel robot worlds simulated simultaneously on the GPU |
| `Kernel launch overhead` | Tiny fixed delay every time Python asks the GPU to run a step — wasted when `nworld` is small |
| `Amortize` | Spread that fixed launch delay over many parallel robots so it stops hurting speed |
| `JIT` / `warmup` | **Just-In-Time compilation** — first run compiles GPU code slowly; run a few warmup steps before timing! |
| `wp.synchronize()` | Forces Python to wait until the GPU finishes all queued work so your timer is honest |
| `VRAM` / `MiB` | Video RAM inside the GPU (`RTX 4060` laptop has `8 GB ≈ 8192 MiB`) |
| `nvidia-smi` | Linux command showing current GPU memory (`VRAM`) usage |
| `uv` / `venv` | Fast Python package installer (`uv`) and isolated folder for project libraries (`venv`) |

## 5. Next Module

← [[MuJoCo Menagerie (Unitree G1)]]  |  **Next:** [[Isaac Sim & OpenUSD]] — Add photorealistic cameras, lighting, and synthetic perception data.


---

<!-- [43/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B5 - Robot Learning & VLAs/Deep RL Foundations (CS 285).md -->

# Deep RL Foundations (UC Berkeley CS 285)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Master policy gradients, Actor-Critic/PPO/SAC trade-offs, and reward-hacking fixes from scratch*

## 1. Introduction

Humanoid locomotion and dexterous manipulation policies rely on **deep Reinforcement Learning (`RL`, like `PPO` and `SAC`)** plus **imitation learning**. Sergey Levine's UC Berkeley CS 285 is the gold-standard free course covering the core math and algorithms behind them.

In our **Sim → Humanoid** journey, this is the math engine behind every walking controller we'll train. One hard lesson up front — **reward hacking is real**: rewarding *"forward torso velocity"* makes **PPO** (a clipped RL algorithm) **dive head-first** for a 0.5 s burst. Fix it with **alive bonus + upright orientation + energy penalty + action-rate (smoothness) penalty**.

**Read / clone:**
- [UC Berkeley CS 285 — Deep RL (Sergey Levine)](https://rail.eecs.berkeley.edu/deeprlcourse-fa23/)
- [CS 285 Official Course Listing](https://www2.eecs.berkeley.edu/Courses/CS285/)

## 2. Quickstart — Jump Straight to What We're Building

Here is the core 5-line PyTorch **REINFORCE** update you'll build from scratch to solve `CartPole-v1` with zero black-box RL libraries:

```python
import torch

# Inside the training loop after finishing one episode:
# returns = normalized discounted rewards G_t
loss = -(torch.stack(log_probs) * returns).sum()
opt.zero_grad(); loss.backward(); opt.step()
```

**Expected output:** Running the full **Ex 2** script hits `avg50 >= 475.0` and prints `SOLVED CartPole-v1 in ~350–550 episodes!`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Sim-to-Real RL Loop

- [ ] Watch [RL for Robotics (MuJoCo + Gymnasium)](https://www.youtube.com/watch?v=bPtiN8MS-LE) (19 min).
- [ ] Watch [RL on Hardware](https://www.youtube.com/watch?v=PTsIg7wUC9U) (`<= 20 min`).
- [ ] Sketch the MDP loop (`obs → policy → action → reward → deploy`) and name 3 bipedal reward-hacking fixes.

> **Why it matters:** Every robotics RL pipeline shares the same loop; catching reward-hacking traps early prevents wasted GPU hours and damaged real motors.

---

### Day 2 (~50 min) — Bellman Equation & TD (Part 1)

- [ ] Watch [David Silver L1](https://www.youtube.com/watch?v=2pWv7GOvuf0) (Part 1: `0:00–45:00`, `<= 55 min` — Bellman equation & MDP intuition).
- [ ] Note the difference between state value `V(s)` and action value `Q(s, a)`.

> **Why it matters:** Every value-based and Actor-Critic algorithm builds on the Bellman equation — keeping this lecture split under 55 min lets the math actually sink in.

---

### Day 3 (~50 min) — MC vs TD & REINFORCE Intro

- [ ] Watch [David Silver L4](https://www.youtube.com/watch?v=PnHCvfgC_ZA) (Part 1: `0:00–45:00`, `<= 55 min` — MC vs TD).
- [ ] Finish sketching how **Temporal Difference** bootstraps mid-episode using `V(s_{t+1})` instead of waiting for `G_t`.

> **Why it matters:** Understanding MC vs TD explains why Actor-Critic learns faster with lower variance than vanilla policy gradients.

---

### Day 4 (~50 min) — Policy Gradients From Scratch

- [ ] Watch [David Silver L7](https://www.youtube.com/watch?v=KHZVXao4qXs) (Part 1: `0:00–35:00`, `<= 55 min` — REINFORCE).
- [ ] Complete **Ex 2** (solve `CartPole-v1` with REINFORCE from scratch).

> **Why it matters:** Policy gradients optimize $\nabla_\theta J(\theta) = \mathbb{E}[\nabla_\theta \log \pi_\theta(a|s)\, \hat{A}_t]$ (push up probabilities of better-than-average actions), and subtracting a baseline cuts gradient noise dramatically.

**Try it:**

- [ ] **Ex 2 (REINFORCE From Scratch):** Code a 70-line PyTorch REINFORCE (vanilla policy gradient) agent on `CartPole-v1` — solve it without using Stable-Baselines3!

> **Solution (Ex 2):** [[Deep RL Foundations (CS 285) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 5 (~50 min) — Frontier RL Courses (CS 285)

- [ ] Watch [CS 285 L1](https://www.youtube.com/watch?v=SupFHGbytvA) (Part 1: `0:00–50:00`, `<= 55 min`).
- [ ] Browse [CS 285 Course](https://rail.eecs.berkeley.edu/deeprlcourse-fa23/) · [Listing](https://www2.eecs.berkeley.edu/Courses/CS285/).
- [ ] Complete **Ex 1** (algorithm comparison table).

> **Why it matters:** Knowing when to use BC (quick start), DAgger (fix drift), PPO clipping (stable GPU sim), or SAC entropy (sample-efficient real robots) determines how you design every future controller.

**Try it:**

- [ ] **Ex 1 (Core Lectures):** Watch Lectures on Imitation Learning (BC/DAgger — copying demos vs querying an expert on drift states), Policy Gradients, Actor-Critic, and PPO/SAC.

> **Solution (Ex 1):** [[Deep RL Foundations (CS 285) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 6 (~50 min) — Reward Smoothness & Control as Inference

- [ ] Skim [L19: Control as Inference](https://www.youtube.com/watch?v=MzVlYYGtg0M) (Part 1: `0:00–45:00`, `<= 55 min`).
- [ ] Complete **Ex 3** (smoothness ablation).

> **Why it matters:** Without an action-rate smoothness penalty (`w_smooth`), even a high-reward policy vibrates violently and tears up real robot gearboxes.

**Try it:**

- [ ] **Ex 3 (Break the Reward):** In any Gymnasium/MuJoCo env, flip or omit the action-smoothness penalty (`w_smooth`, penalizing abrupt torque jumps) and watch your policy vibrate wildly — then add it back and compare curves!

> **Solution (Ex 3):** [[Deep RL Foundations (CS 285) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 7 (~45 min, Optional Bonus Lectures) — Alternative Perspectives

- [ ] Watch [DeepMind x UCL Intro](https://www.youtube.com/watch?v=TCCjZe0y4Qc) (Part 1: `0:00–45:00`, `<= 55 min`) **or** [Stanford CS234 L1](https://www.youtube.com/watch?v=WsvFL-LjA6U) (Part 1: `0:00–45:00`, `<= 55 min`).
- [ ] Write 3 bullet points comparing how different courses frame the RL loop.

> **Why it matters:** Hearing the same MDP/value ideas explained from a second angle locks in your intuition right before jumping into `dm_control` and `MuJoCo Playground`.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RL` | **Reinforcement Learning**: training an agent by trial-and-error to maximize cumulative reward |
| `MDP` | **Markov Decision Process**: the RL loop of state `s` → action `a` → reward `r` → next state `s'` |
| `obs` / `s` / `a` / `r` | Observation (`obs`) / state `s`, action `a`, and scalar reward `r` received at each timestep |
| `π_θ(a\|s)` (policy) | Neural network with weights `θ` giving the probability of picking action `a` in state `s` |
| `J(θ)` / `∇_θ` / `𝔼[...]` | Expected total reward objective, gradient (slope) with respect to weights `θ`, and average (expectation) |
| `G_t` (return) | Total discounted reward from timestep `t` to the end of the episode (`G_t = r_t + γ r_{t+1} + ...`) |
| `γ` (gamma) | Discount factor (e.g. `0.99`) weighting immediate rewards slightly more than distant future ones |
| `V(s)` / `Q(s, a)` | **Value functions**: expected future return starting from state `s` (`V`), or from taking action `a` in `s` (`Q`) |
| `A_t` / `Â_t` (advantage) | How much better action `a_t` turned out than average in state `s_t`: `r_t + γ V(s_{t+1}) - V(s_t)` |
| `b` (baseline) | Subtracted reference value (often `V(s)` or mean return) that shrinks noisy gradient variance |
| `α` / `lr` | Learning rate (step size when updating weights `θ`) |
| `ε` (`clip(r_t, 1±ε)`) | PPO clip margin preventing any single policy update from changing the policy too drastically |
| `r_t` (ratio in PPO) | Probability ratio `π_new(a_t\|s_t) / π_old(a_t\|s_t)` measuring how much the action probability shifted |
| `ℋ(π(·\|s))` (entropy) | Measure of randomness in the policy; encouraging higher entropy keeps the agent exploring |
| `𝒟` (dataset) | Collection of recorded expert `(state, action)` pairs used in offline imitation learning |
| `MC` vs `TD` | **Monte Carlo** (wait until episode ends for return `G_t`) vs **Temporal Difference** (bootstrap mid-episode using `V(s_{t+1})`) |
| `BC` / `DAgger` | **Behavior Cloning** (copy expert offline) / **Dataset Aggregation** (ask expert to label mistakes on the policy's own states) |
| `Covariate shift` | Drift caused when small errors push a BC policy into states never seen in training demos |
| `REINFORCE` | Vanilla policy-gradient algorithm that nudges up log-probabilities of actions with high return |
| `Actor-Critic` | Pairs a policy (**Actor**, picks actions) with a value estimator (**Critic**, judges how good states are) |
| `PPO` | **Proximal Policy Optimization**: clipped, stable on-policy RL workhorse used in GPU simulators |
| `SAC` | **Soft Actor-Critic**: sample-efficient off-policy RL with twin Q-networks and entropy bonus (great on real robots) |
| `On-policy` vs `Off-policy` | Learns only from fresh rollouts of the current policy (`on-policy`) vs reuses old experience from a replay buffer (`off-policy`) |
| `Replay buffer` | Memory storing past `(s, a, r, s')` transitions so off-policy algorithms like SAC can train on them repeatedly |
| `Reward hacking` | When RL exploits a loophole in your reward (e.g. diving forward for speed) instead of solving the real task |
| `Action-rate` / `w_smooth` | Smoothness penalty on sudden torque changes `|du| = |u_t - u_{t-1}|` to stop violent motor jitter |
| `Nm` | Newton-meter, the SI unit of rotational torque |
| `Stable-Baselines3` (`SB3`) | Popular PyTorch library of ready-made RL algorithms (skipped in Ex 2 so you learn the mechanics) |
| `Gymnasium` / `MuJoCo` | Standard Python RL environment interface (`Gymnasium`) and fast physics simulator (`MuJoCo`) |
| `Ablation` | Controlled experiment flipping or removing one piece (like `w_smooth`) to measure its effect |

## 5. Next Module

← [[Robotics Antigravity Plugin]]  |  **Next:** [[dm_control Suite]] — Put RL algorithms straight onto DeepMind's classic continuous-control benchmarks.


---

<!-- [44/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B5 - Robot Learning & VLAs/dm_control Suite.md -->

# `dm_control` Suite (`google-deepmind/dm_control`)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Inspect observation/action specs, beat random with a PD heuristic, and train PPO on walker.walk*

## 1. Introduction

`dm_control` is DeepMind's classic continuous-control **Reinforcement Learning (`RL`)** benchmark suite covering cartpole swing-up, walker, cheetah, quadruped, and humanoid tasks. It gives you clean, predictable physics tasks to test RL algorithms before scaling up to GPU simulators.

In our **Sim → Humanoid** progression, every task follows the clean **Observation → Policy → Action → Reward** contract: each task returns observation dicts (`joint_angles`, `joint_velocities`, `torso_height`), takes actions in `[-1, +1]`, and gives dense `tolerance()`-shaped rewards in `[0, 1]` (smooth partial credit instead of all-or-nothing).

**Read / clone:**
- [`dm_control` (`google-deepmind/dm_control`)](https://github.com/google-deepmind/dm_control)
- [Official `dm_control` Tutorial Notebook](https://github.com/google-deepmind/dm_control/blob/main/dm_control/mujoco/tutorial.ipynb)

## 2. Quickstart — Jump Straight to What We're Building

Load `cartpole.swingup` headless and inspect its exact action bounds and dense reward in 6 lines:

```python
from dm_control import suite

env = suite.load(domain_name="cartpole", task_name="swingup")
ts = env.reset()
ts = env.step([0.5])
print("Action:", env.action_spec(), "| Reward:", round(float(ts.reward), 4))
```

**Expected output:** `BoundedArray(shape=(1,), [-1, 1])` with reward cleanly shaped inside `[0, 1]`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Environment Anatomy

- [ ] Watch [RL for Robotics (MuJoCo + Gym)](https://www.youtube.com/watch?v=bPtiN8MS-LE) (obs/action specs, `<= 20 min`).
- [ ] Work through [Tutorial Notebook](https://github.com/google-deepmind/dm_control/blob/main/dm_control/mujoco/tutorial.ipynb) ([`dm_control`](https://github.com/google-deepmind/dm_control)).
- [ ] Complete **Ex 1** and **Ex 2** (PD heuristic beats random).

> **Why it matters:** Inspecting `time_step.observation`, `[-1,1]` `action_spec()`, and `tolerance()` rewards—and beating random with a 3-line controller—proves your environment and signs are correct before spending time on RL.

**Try it:**

- [ ] **Ex 1 (Run Tutorial Notebook):** Run `tutorial.ipynb` locally on Linux (set `MUJOCO_GL=egl` for headless GPU or `glfw` for a window) or on Colab. Inspect `time_step.observation` and `action_spec()`.

> **Solution (Ex 1):** [[dm_control Suite — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Hand-Crafted Baseline):** Beat a random policy on `cartpole.balance` or `pendulum.swingup` using a 3-line heuristic (`PD`) controller before training RL.

> **Solution (Ex 2):** [[dm_control Suite — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — RL & Rollout Video

- [ ] Watch [Warehouse Robot in MuJoCo](https://www.youtube.com/watch?v=KdyoJIRqdTw) (`<= 20 min`).
- [ ] Watch [David Silver L7](https://www.youtube.com/watch?v=KHZVXao4qXs) (Part 1: `0:00–20:00`, `<= 55 min` — policy gradients recap).
- [ ] Watch 1 episode from [RL with MuJoCo Playlist](https://www.youtube.com/playlist?list=PLYExBrZNJeQg) (`<= 15 min`).
- [ ] Complete **Ex 3** (save `walker_walk.mp4`).

> **Why it matters:** Writing a `gymnasium.Env` wrapper lets you plug any `dm_control` task into `SB3` `PPO`, and `MUJOCO_GL=egl` lets you render rollout videos even on headless servers and Colab.

**Try it:**

- [ ] **Ex 3 (Train PPO on Walker):** Train a **PPO** agent on `walker.walk` (or `humanoid.stand` on GPU/Colab) and render an MP4 rollout!

> **Solution (Ex 3):** [[dm_control Suite — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–25 min/day, Optional Stretch) — Push to 1M Steps

- [ ] **Day 3–7:** Bump `total_timesteps` to `1_000_000` on GPU/Colab and compare your `walker_walk.mp4` stride against the 200k run.

> **Why it matters:** Seeing a choppy 200k policy mature into a smooth stride sets your intuition for how many steps **Unitree G1** locomotion needs next.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `dm_control` | Google DeepMind's Python library wrapping MuJoCo with standard RL benchmark tasks |
| `RL` | **Reinforcement Learning**: training a policy through trial and error using rewards |
| `Continuous control` | Outputting smooth real-valued numbers (like motor torques in `[-1, +1]`) instead of discrete left/right clicks |
| `observation` / `obs_dict` | Dictionary of sensor readings returned each step (`joint_angles`, `joint_velocities`, `torso_height`, etc.) |
| `action_spec()` / `BoundedArray` | Metadata describing action shape, dtype, and allowed `[-1, +1]` control range |
| `tolerance()` reward | Smoothly shaped reward in `[0, 1]` giving partial credit as the robot gets closer to the goal |
| `discount` / `ts.last()` | Future-reward multiplier (`0` on terminal step, usually `1.0`) and flag indicating the episode ended |
| `MUJOCO_GL=egl` / `glfw` | Graphics backend: headless GPU rendering (`egl`, great for Linux/Colab) vs desktop window (`glfw`) |
| `PD heuristic` | Simple hand-written controller using **Proportional** (angle error) and **Derivative** (angular speed) terms |
| `sin_th`, `x_dot`, `th_dot` | Pole tilt sine (`sin θ`), cart horizontal velocity (`ẋ`), and pole angular speed (`θ̇`) |
| `Rollout` | One full simulated run of a policy from start to episode end |
| `PPO` / `MlpPolicy` | **Proximal Policy Optimization** RL algorithm using a standard multi-layer perceptron (`MLP`) neural network |
| `SB3` (`stable-baselines3`) | Popular PyTorch library of ready-to-use RL algorithms |
| `gymnasium.Env` wrapper | Adapter turning `dm_control`'s dictionary observations into flat vectors that `SB3` expects |
| `n_steps`, `batch_size`, `total_timesteps` | PPO rollout buffer length before each update (`2048`), minibatch size (`64`), and total sim steps trained (`200_000`) |
| `deterministic=True` | Uses the policy's mean action (no exploration noise) during evaluation videos |
| `MP4` / `fps` | Saved video file and its playback frames per second |

## 5. Next Module

← [[Deep RL Foundations (CS 285)]]  |  **Next:** [[MuJoCo Playground]] — Move up to GPU-accelerated sim-to-real environments for SO-101 and G1.


---

<!-- [45/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B5 - Robot Learning & VLAs/MuJoCo Playground.md -->

# MuJoCo Playground (`mujoco_playground`) — Sim-to-Real!

> [!warning] Release Check — MuJoCo Playground 1.0 ([[2027-2028 Master Plan]])
> **Playground 1.0 uses PyTorch + RSL-RL**, while 0.2 used JAX. Always follow the current quickstart at [playground.mujoco.org](https://playground.mujoco.org/). For JAX `jit`/`grad`/`vmap`, see [[JAX (jit, grad, vmap)]].


*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Train SO101PickCube on GPU, audit Unitree G1 domain randomization, and sweep push-recovery*

## 1. Introduction

`mujoco_playground` provides GPU-accelerated physics environments for the **Unitree G1 humanoid**, quadrupeds, dexterous hands, and the **`SO101PickCube`** robot arm. It bridges training fast on your LOQ laptop (or Colab) to deploying robust policies on real hardware.

In our **Sim → Humanoid** milestone (Portfolio Stage 3!), the loop is **Train Fast → Play Back → Randomize → Deploy**:
1. Train `SO101PickCube` / `G1JoystickFlatTerrain` with **PPO / RSL-RL** (`nworld=64`+ on RTX 4060/Colab).
2. Play back in MuJoCo viewer → 3. Export weights for hardware.

*(RTX 40-series JAX tip: `export JAX_DEFAULT_MATMUL_PRECISION=highest` — avoids low-precision math instability.)*

**Read / clone:** [MuJoCo Playground (`google-deepmind/mujoco_playground`)](https://github.com/google-deepmind/mujoco_playground)

## 2. Quickstart — Jump Straight to What We're Building

Clone `mujoco_playground` and kick off 64 parallel **`SO101PickCube`** environments right on your RTX 4060:

```bash
export JAX_DEFAULT_MATMUL_PRECISION=highest
export MUJOCO_GL=egl
git clone --depth 1 https://github.com/google-deepmind/mujoco_playground.git && cd mujoco_playground
uv run --extra rl python learning/train_rsl_rl.py --env=SO101PickCube --num_envs=64
```

**Expected output:** Reward climbs once reaching/lifting is discovered; VRAM stays `< 4 GB` on RTX 4060 at `nworld=64`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — GPU RL Quickstart

- [ ] Watch [Isaac Lab 3.0 Tutorial](https://www.youtube.com/watch?v=bMsU9jtkGeA) (Part 1: `<= 25 min` segment).
- [ ] Watch [Backflip RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg) (`<= 15 min`).
- [ ] Read [mujoco_playground README](https://github.com/google-deepmind/mujoco_playground).
- [ ] Complete **Ex 1** (`SO101PickCube` plays back in viewer).

> **Why it matters:** Tuning `nworld` (parallel worlds) to your GPU `VRAM` and setting `JAX_DEFAULT_MATMUL_PRECISION=highest` lets you train real manipulation policies in minutes right on a laptop GPU.

**Try it:**

- [ ] **Ex 1 (Train `SO101PickCube`!):** Follow the repo README quickstart (`uvx ... playground[rl] train rsl_rl --env=SO101PickCube --overrides='{"nworld": 64}'`) right on your LOQ and view your policy! *(`nworld=64` runs 64 parallel simulation copies.)*

> **Solution (Ex 1):** [[MuJoCo Playground — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Humanoid DR & Push Recovery

- [ ] Watch [Matching MuJoCo to Real Hardware](https://www.youtube.com/watch?v=gBeU6EHJLJk) (`<= 25 min`).
- [ ] Watch [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs) (`<= 20 min`).
- [ ] Complete **Ex 2** (G1 DR table) and **Ex 3** (push-recovery % sweep).

> **Why it matters:** Domain Randomization (`DR`: friction, mass, `COM`, `kp`/`kd`, delay, pushes) is what separates a brittle simulation demo from a humanoid that recovers when kicked in the real world.

**Try it:**

- [ ] **Ex 2 (Humanoid Milestone — Portfolio Stage 3!):** Load `G1JoystickFlatTerrain` (or train on **Colab T4/L4 GPU** if VRAM-limited locally), inspect the reward terms in the source code, and document *every single* domain randomization (`DR`) parameter used!

> **Solution (Ex 2):** [[MuJoCo Playground — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Push Test):** Modify evaluation to apply sudden sideways velocity pushes (`push_dv` in `m/s`) to G1 and record recovery success rate.

> **Solution (Ex 3):** [[MuJoCo Playground — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–25 min/day, Optional Stretch) — Record Portfolio Stage 3

- [ ] **Day 3–5:** Run the `push_dv` sweep for `[0.5, 1.0, 1.5, 2.0]` m/s and note where recovery drops off.
- [ ] **Day 6–7:** Save one clean playback clip of `SO101PickCube` or `G1JoystickFlatTerrain` alongside your DR table.

> **Why it matters:** A documented push-recovery sweep + DR table is a genuine robotics portfolio artifact proving your policy survives out-of-distribution kicks.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Sim-to-real` | Training a policy in simulation so it still works reliably on a physical robot in the messy real world |
| `DR` (Domain Randomization) | Randomly varying friction, mass, motor strength, delay, and pushes during training so the policy adapts to real-world mismatch |
| `PPO` / `RSL-RL` | **Proximal Policy Optimization** RL algorithm and its fast robotics training library (`RSL-RL`) |
| `JAX` | Google's high-speed Python array library that compiles simulation loops to run massively parallel on GPUs |
| `JAX_DEFAULT_MATMUL_PRECISION=highest` | Forces full precision matrix math on RTX 40-series GPUs to avoid unstable physics/RL updates |
| `nworld` / `--num_envs` | Number of simulated robot copies running in parallel on the GPU at once (e.g. `64`) |
| `VRAM` | GPU video memory limiting how many parallel worlds fit at once |
| `MUJOCO_GL=egl` | Headless GPU rendering mode for running MuJoCo on Linux without a display |
| `COM` | **Center of Mass**: the balance point of a robot link (shifts when carrying payloads or cables) |
| `kp` / `kd` | PD motor controller gains: stiffness (`kp`, how strongly it pulls to target) and damping (`kd`, how strongly it resists overshoot) |
| `geom_friction` | Floor/surface slipperiness parameter in MuJoCo |
| `Armature` / `frictionloss` | Simulated rotor inertia and internal gearbox drag variance per joint |
| `IMU` / `CAN` / `encoder` | Balance sensor (`IMU`), motor communication bus (`CAN`), and joint angle sensor (`encoder`) — all add real-world lag |
| `Gaussian` noise | Small random bell-curve sensor jitter mimicking real hardware readings |
| `CAD` | **Computer-Aided Design** 3D model whose ideal mass/inertia rarely matches the real built robot exactly |
| `PRNGKey` / `split` | JAX's explicit random-number seed object, split cleanly for each parallel random draw |
| `qvel` / `dv` | Joint/body velocity array in MuJoCo (`qvel`) and sudden velocity impulse added sideways (`push_dv`, in `m/s`) |
| `jit_reset` / `jit_step` / `jit_policy` | JAX-compiled (fast) versions of reset, physics step, and neural policy functions |
| `Unitree G1` / `SO-101` | Humanoid robot (`G1`) and affordable desktop robot arm (`SO-101`) |
| `uv` / `uvx` | Fast Python package runner that launches scripts with isolated dependencies |
| `T4` / `L4` / `RTX 4060` | NVIDIA GPU types on Google Colab (`T4`/`L4`) and the LOQ laptop (`RTX 4060`) |

## 5. Next Module

← [[dm_control Suite]]  |  **Next:** [[ALOHA Sim (Bimanual Tasks)]] — Tackle two-arm coordination in bimanual tabletop simulation.


---

<!-- [46/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B5 - Robot Learning & VLAs/ALOHA Sim (Bimanual Tasks).md -->

# ALOHA Sim — Bimanual Tabletop Tasks (`aloha_sim`)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Run 14-D two-arm MuJoCo tasks headless and build a multi-seed evaluation harness*

## 1. Introduction

`aloha_sim` gives you free MuJoCo **bimanual (two-arm) tabletop tasks**—like folding, handoffs, and peg insertion—with zero hardware cost. It lets you practice coordinating 14 simultaneous motor commands in simulation before ever touching a real dual-arm rig.

In our **Sim → Humanoid** progression, this bridges single-arm control to coordinated two-hand manipulation. Why are two arms 10× harder? A `1 cm` timing or pose error during a handoff makes the right arm smash the left. **Action Chunking** (predicting `k` future actions together) gives smooth, coordinated trajectories instead of jittering step by step.

**Read / clone:**
- [ALOHA Sim (`google-deepmind/aloha_sim`)](https://github.com/google-deepmind/aloha_sim)
- [ALOHA & ACT Project Page](https://tonyzhaozh.github.io/aloha/)
- [ACT / ALOHA Paper (arXiv:2304.13705)](https://arxiv.org/abs/2304.13705)

## 2. Quickstart — Jump Straight to What We're Building

Install `aloha_sim` headless with `uv` so you can render your first two-arm rollout straight to an MP4:

```bash
export MUJOCO_GL=egl
uv venv .venv-aloha && source .venv-aloha/bin/activate
git clone --depth 1 https://github.com/google-deepmind/aloha_sim.git
uv pip install -e aloha_sim imageio imageio-ffmpeg
```

**Expected output:** Clean headless environment ready to step 14-D dual-arm actions and write `aloha_demo.mp4` (`480×640×3 uint8` frames).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Bimanual Framing

- [ ] Watch [MIT 6.4210 Lecture 1](https://www.youtube.com/watch?v=QlrRb7X4JvA) (Part 1: `0:00–25:00`, `<= 55 min`).
- [ ] Browse [ALOHA / ACT Page](https://tonyzhaozh.github.io/aloha/) and [aloha_sim](https://github.com/google-deepmind/aloha_sim).
- [ ] Complete **Ex 1** (save MP4) and **Ex 2** (print observation/action schema).

> **Why it matters:** Dual-arm tasks require 14-D synchronization across left and right joints plus multi-view tabletop cameras—inspecting exact shapes and bounds first prevents silent indexing bugs.

**Try it:**

- [ ] **Ex 1 (Run `aloha_sim`):** Install `aloha_sim` with `uv` (fast Python env manager), list all tabletop tasks, and step a scripted/keyboard demo while saving frames to video.

> **Solution (Ex 1):** [[ALOHA Sim (Bimanual Tasks) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Inspect Observations):** Print camera keys, image resolution, and the **14-D joint action vector** (6 joints + 1 gripper × 2 arms!).

> **Solution (Ex 2):** [[ALOHA Sim (Bimanual Tasks) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — ACT & Eval Harness

- [ ] Watch [ACT for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) (`<= 25 min` segment).
- [ ] Skim [ACT Paper (arXiv:2304.13705)](https://arxiv.org/abs/2304.13705) (method overview).
- [ ] Complete **Ex 3** (10-rollout benchmark + saved failure videos).

> **Why it matters:** Multi-seed metrics and saved failure MP4s turn "it feels better" into measurable progress and let you immediately see *where* and *why* a handoff failed.

**Try it:**

- [ ] **Ex 3 (Benchmark Script):** Write a clean evaluation loop that runs 10 rollouts (full test episodes), logs per-step stats + success rate, and saves failed rollout MP4s for inspection.

> **Solution (Ex 3):** [[ALOHA Sim (Bimanual Tasks) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Reusable Eval Check

- [ ] **Day 3–5:** Run `MIT 6.4210 Lecture 1` Part 2 (`25:00–55:00` max) to round out the manipulation overview.
- [ ] **Day 6–7:** Swap `"peg_insertion"` for a second task in `task_suite` and verify your `benchmark_policy` harness runs cleanly.

> **Why it matters:** A reusable eval harness with saved failure MP4s is the exact tool you'll plug your trained **ACT** and **VLA** policies into next.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MuJoCo` | Fast physics simulator for articulated robots, contacts, and cameras |
| `Bimanual` | Using two robot arms working together on the same task |
| `Action Chunking` (`k`) | Predicting a smooth sequence of `k` future actions at once instead of one jittery step at a time |
| `14-D` action vector | 14 numbers controlling both arms at once: `(6 joints + 1 gripper) × 2 arms` |
| `RGB` / `480×640×3 uint8` | Color camera image: 480 pixels tall, 640 wide, 3 color channels (Red/Green/Blue), 0–255 integers |
| `MUJOCO_GL=egl` | Headless GPU rendering mode so MuJoCo can render camera frames without opening a window |
| `uv` | Fast Python package and virtual environment manager |
| `ts` (`TimeStep`) | Environment step result holding `observation`, `reward`, and `ts.last()` (episode ended flag) |
| `action_spec()` | Metadata describing the action array's shape, data type, and safe `[minimum, maximum]` bounds |
| `Rollout` | Running a policy in the simulator from `reset()` until the task succeeds, fails, or times out |
| `Multi-seed` | Evaluating across several random starting seeds so luck doesn't skew your success rate |
| `Eval harness` | Reusable benchmark script that runs many rollouts, logs stats, and saves failure videos |
| `Hz` / `fps` | Frequency in cycles per second (`Hz`) or video frames per second (`fps`) |
| `ACT` | **Action Chunking with Transformers**: imitation-learning policy designed for ALOHA two-arm tasks |
| `MP4` | Compressed video file saved from rendered frames so you can inspect failures visually |
| `arXiv` | Open-access preprint server hosting research papers (e.g. `2304.13705`) |

## 5. Next Module

← [[MuJoCo Playground]]  |  **Next:** [[ACT & Diffusion Policy]] — Bootstrap complex manipulation from demonstrations instead of brittle rewards.


---

<!-- [47/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B6 - RPi 5 Edge Track/Headless RPi 5 ROS 2 Setup.md -->

# Headless RPi 5 ROS 2 Setup (Over SSH)

*1-Week Module · Module B6 — RPi 5 Edge Track · Goal: Bring up a headless Ubuntu 24.04 + ROS 2 Jazzy Raspberry Pi 5 and verify cross-machine DDS comms with your LOQ.*

---

## 1. Introduction

A USB-booted, **headless** (no monitor/keyboard) **Raspberry Pi 5** acts as your onboard robot computer—a low-cost stand-in for a humanoid's torso Jetson or NUC. This module sets up **ROS 2 Jazzy** on it and verifies multi-machine communication with your LOQ laptop over **`DDS`**.

**How this builds toward Sim → Humanoid:** Every real humanoid splits compute between an offboard workstation/laptop (for heavy planning, training, and dashboards) and a headless onboard computer tucked inside the torso. Mastering SSH bring-up, `ROS_DOMAIN_ID` discovery, `CycloneDDS` unicast fallback, and thermal monitoring on an RPi 5 gives you the exact networking foundation you will later use on a Jetson or mini PC inside your humanoid.

---

## 2. Quickstart — Jump Straight to What We're Building

Before diving into the install steps, here is the 3-line check that proves your LOQ and headless RPi 5 share a live ROS 2 DDS bus over your LAN:

```bash
export ROS_DOMAIN_ID=42   # add to ~/.bashrc on BOTH LOQ and RPi 5
ros2 run demo_nodes_cpp talker    # terminal 1 (LOQ)
ros2 run demo_nodes_cpp listener  # terminal 2 (RPi 5 over SSH)
```

*Expected output on the Pi:* `I heard: [Hello World: 1]`, `I heard: [Hello World: 2]`, …

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/index.html)

#### Day 1 (~40 min) — Headless Jazzy Install

- [ ] Watch [ROS 2 Jazzy on RPi 5](https://www.youtube.com/watch?v=Vl9tkUv7Y7o) (or [Docker RPi Setup](https://www.youtube.com/watch?v=03wKo-riJlA))
- [ ] Browse [ROS 2 Jazzy Docs](https://docs.ros.org/en/jazzy/index.html)
- [ ] Complete **Ex 1** (`ros2 doctor` / `topic list` works via SSH)

> **Why it matters:** Sourcing `setup.bash`, matching `ROS_DOMAIN_ID=42`, and installing slim `ros-jazzy-ros-base` gives you a clean, reproducible onboard computer with zero desktop bloat.

**Try it:**

- [ ] **Ex 1 (Install ROS 2 on RPi 5):** Run ROS 2 Jazzy natively (Ubuntu 24.04) or in a Docker container on your USB-booted RPi 5 over SSH.

> **Solution (Ex 1):** [[Headless RPi 5 ROS 2 Setup — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~55 min) — ROS 2 Foundations (Part 1) & Multi-Machine Ping

- [ ] Watch [ROS 2 on RPi](https://www.youtube.com/watch?v=8aoFndU7jos)
- [ ] Watch **Part 1 (0:00–0:55)** of [Learn ROS 2 (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(split into 3 ≤55 min sessions)*
- [ ] Complete **Ex 2** (`talker`/`listener` across machines)

> **Why it matters:** Many Wi-Fi routers silently drop multicast packets; knowing how to switch to a `CycloneDDS` unicast peer XML saves hours of debugging later.

**Try it:**

- [ ] **Ex 2 (Cross-Machine Ping):** Run `talker` on LOQ and `listener` on RPi 5 (and vice versa). If multicast (Wi-Fi auto-discovery) fails over Wi-Fi, configure `CYCLONEDDS_URI` or connect with an Ethernet cable!

> **Solution (Ex 2):** [[Headless RPi 5 ROS 2 Setup — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~55 min) — ROS 2 Foundations (Part 2)

- [ ] Watch **Part 2 (0:55–1:50)** of [Learn ROS 2 (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(topics, nodes, services & DDS discovery)*
- [ ] Practice `ros2 node list`, `ros2 topic list`, and `ros2 topic echo` over SSH while `talker`/`listener` run.

> **Why it matters:** Being fluent with ROS 2 CLI introspection lets you verify whether a sensor or controller node is actually alive without needing a monitor attached to the robot.

#### Day 4 (~50 min) — ROS 2 Foundations (Part 3) & Thermals

- [ ] Watch **Part 3 (1:50–2:37)** of [Learn ROS 2 (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(finishing the DDS/discovery workflow)*
- [ ] Complete **Ex 3** (load/temp baseline on the Pi)

> **Why it matters:** Checking CPU temperature and `get_throttled=0x0` before running heavy controllers ensures your robot won't silently slow down or brown out from overheating or a weak USB power supply.

**Try it:**

- [ ] **Ex 3 (Resource Check):** Monitor CPU%, RAM, and CPU temp (`vcgencmd measure_temp`) on the Pi while running your ROS 2 node with `htop`.

> **Solution (Ex 3):** [[Headless RPi 5 ROS 2 Setup — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~25 min) — Weekly Checkpoint & Hardening

- [ ] Confirm `ROS_DOMAIN_ID=42` and `source /opt/ros/jazzy/setup.bash` persist in `~/.bashrc` across a reboot.
- [ ] Verify SSH login + `ros2 topic list` works cleanly from your LOQ with zero monitor attached.

> **Why it matters:** A headless onboard computer that survives a reboot and reconnects automatically is the minimum bar for real robot field testing.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Headless` | Running a computer without a monitor, keyboard, or mouse—controlled completely remotely |
| `SSH` | **Secure Shell**: encrypted remote terminal login over your local network |
| `USB-booted` | Booting Ubuntu from a fast USB SSD instead of a slow, easily corrupted microSD card |
| `Jetson` / `NUC` | Small onboard computers used inside real robots (NVIDIA Jetson / Intel NUC) |
| `ROS 2 Jazzy` | Standard robotics middleware release (2024 LTS) pairing well with Ubuntu 24.04 |
| `ros-jazzy-ros-base` | Minimal command-line ROS 2 install without heavy desktop GUI packages |
| `setup.bash` | Environment script sourced in `~/.bashrc` so your terminal finds `ros2` commands |
| `DDS` | **Data Distribution Service**: peer-to-peer networking layer ROS 2 uses to discover nodes automatically |
| `ROS_DOMAIN_ID` | Numeric group ID (e.g. `42`) isolating your robots; machines must share the same ID to see each other |
| `LAN` | Local Area Network (your home Wi-Fi router or Ethernet switch) |
| `Multicast` | Network broadcast method DDS uses by default for auto-discovery (some Wi-Fi routers drop it!) |
| `Unicast` / `CycloneDDS` | Direct IP-to-IP DDS fallback (`CYCLONEDDS_URI`) when Wi-Fi blocks multicast discovery |
| `RMW_IMPLEMENTATION` | ROS 2 setting choosing which DDS driver to use (e.g. `rmw_cyclonedds_cpp`) |
| `ARM64` | 64-bit ARM CPU architecture used by Raspberry Pi 5 |
| `Docker` (`--net=host --ipc=host`) | Container option sharing the host's network/memory so ROS 2 DDS discovery still works |
| `talker` / `listener` | Built-in ROS 2 test nodes sending and receiving `"Hello World"` messages |
| `vcgencmd measure_temp` / `get_throttled` | RPi commands checking CPU temperature (`45–62°C` healthy) and power/thermal throttling (`0x0` = none) |
| `htop` / `loadavg` | Live terminal monitors for CPU%, RAM usage, and system load |

---

## 5. Next Module

← [[Gemini Robotics SDK & Frontier VLAs]]  |  **Next:** [[Distributed LOQ-to-RPi5 Bridge]] — Close a real distributed control loop between MuJoCo on your LOQ and the Pi.


---

<!-- [48/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B6 - RPi 5 Edge Track/Distributed LOQ-to-RPi5 Bridge.md -->

# Distributed LOQ ↔ RPi 5 Control Bridge (Stage 2!)

*1-Week Module · Module B6 — RPi 5 Edge Track · Goal: Close a Hardware-in-the-Loop (HIL) MuJoCo ↔ RPi 5 control bridge over DDS, measure real latency jitter, and add a safe-stop watchdog.*

---

## 1. Introduction

This is **Hardware-in-the-Loop (`HIL`) without buying motors**: your **LOQ** laptop runs **MuJoCo** physics while your **Raspberry Pi 5** runs the onboard controller over your local network (`LAN`). It exposes real Wi-Fi/Ethernet delay and packet jitter before you ever risk physical hardware.

**How this builds toward Sim → Humanoid:** Real humanoids rarely fail because of clean simulation math—they fail because of dropped packets, Wi-Fi jitter, and stale motor commands. Closing a real distributed loop between your workstation simulator and your onboard Pi proves your control architecture survives real-world networking faults before you ever bolt on expensive actuators.

---

## 2. Quickstart — Jump Straight to What We're Building

Here is the split architecture and the 3-line proportional-derivative law the RPi 5 runs to keep the simulated MuJoCo cart-pole upright over the network:

```
[LOQ Workstation]                          [Raspberry Pi 5 (SSH)]
  MuJoCo Physics  --- /joint_state (DDS) --->   PID / MPC Controller
                  <-- /joint_cmd   (DDS) ----
```

```python
x, th, xdot, thdot, sent_t = msg.data
tau = 35.0 * th + 8.0 * thdot + 2.5 * x + 3.0 * xdot  # send [tau, sent_t] back over /joint_cmd
```

*Expected output:* With `ROS_DOMAIN_ID=42` on both hosts, the pole stays upright (`theta ≈ 0.0 rad`) while the Pi drives MuJoCo live over LAN.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco) · [ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html)

#### Day 1 (~55 min) — Distributed ROS 2 Pub/Sub & QoS

- [ ] Watch [ROS 2 in 1 Hour](https://www.youtube.com/watch?v=0trcdQh0F7I) *(focus on first ~55 min: pub/sub & QoS)*
- [ ] Watch [First ROS 2 Node](https://www.youtube.com/watch?v=c5DRTN2b2kY)
- [ ] Browse [ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) and [MuJoCo](https://github.com/google-deepmind/mujoco)
- [ ] Complete **Ex 1** (closed control loop stable over LAN)

> **Why it matters:** Using `BEST_EFFORT` `QoS` (depth 1) prevents stale queued packets from piling up—a real robot must always act on the *newest* sensor state, never a delayed one from 50 ms ago.

**Try it:**

- [ ] **Ex 1 (Wire the Loop):** Publish cart-pole or 2-link arm `qpos/qvel` (positions/velocities) from MuJoCo on LOQ, compute PID torques on RPi 5, and send `ctrl` (commands) back to MuJoCo!

> **Solution (Ex 1):** [[Distributed LOQ-to-RPi5 Bridge — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~40 min) — Round-Trip Latency (Wi-Fi vs Ethernet)

- [ ] Watch [WebSockets — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8) (vs UDP/DDS)
- [ ] Complete **Ex 2** (Wi-Fi vs Ethernet RTT plot)

> **Why it matters:** A monotonic `RTT` echo measures real control jitter—knowing your `p95`/`p99` tail spikes shows why real robots prefer wired Ethernet or CAN over Wi-Fi for tight feedback loops.

**Try it:**

- [ ] **Ex 2 (Measure Round-Trip Delay):** Stamp messages with timestamps and plot round-trip latency (`RTT`) distribution (**Wi-Fi vs Ethernet**).

> **Solution (Ex 2):** [[Distributed LOQ-to-RPi5 Bridge — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~30 min) — Watchdog Safe-Stop & Fault Injection

- [ ] Complete **Ex 3** (300 ms network fault triggers zero-torque watchdog)

> **Why it matters:** A watchdog `safe-stop` keeps a real robot from blindly holding dangerous motor torque if the network drops or a controller crashes mid-motion.

**Try it:**

- [ ] **Ex 3 (Fault Tolerance):** Unplug/throttle the Pi network for 300 ms — add a **watchdog timeout** (auto-stop safety timer) in MuJoCo so the robot safely zeroes torque (`safe-stop`) instead of holding a stale dangerous command!

> **Solution (Ex 3):** [[Distributed LOQ-to-RPi5 Bridge — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~20 min) — Weekly Checkpoint

- [ ] Verify you can restore normal networking (`sudo tc qdisc del dev eth0 root`) and confirm your RTT histogram + watchdog log are saved in your project folder.

> **Why it matters:** Documented latency and fault-recovery plots prove your distributed stack is tested like real robotics firmware, not just a happy-path demo.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `HIL` | **Hardware-in-the-Loop**: real onboard computer controlling simulated physics to test timing and faults safely |
| `LOQ` / `RPi 5` | Your Lenovo LOQ workstation (runs MuJoCo physics) and Raspberry Pi 5 (runs the controller) |
| `LAN` / `SSH` | Local area network (Wi-Fi or Ethernet cable) and remote terminal login (`SSH`) into the headless Pi |
| `DDS` | **Data Distribution Service**: ROS 2's peer-to-peer messaging layer that streams topics across machines |
| `ROS_DOMAIN_ID` | Numeric channel (e.g. `42`) isolating your ROS 2 traffic; must match on both LOQ and RPi 5 |
| `Pub/Sub` | **Publish / Subscribe** messaging pattern: physics publishes `/joint_state`, controller sends back `/joint_cmd` |
| `QoS` / `BEST_EFFORT` | **Quality of Service** delivery rule; `BEST_EFFORT` (depth 1) drops stale old packets instead of queuing delays |
| `UDP` / `WebSockets` | Low-latency fire-and-forget network packets (`UDP`, used by DDS) vs browser-friendly TCP streams (`WebSockets`) |
| `PID` / `MPC` | Classic feedback controller (`PID`: error + slope + integral) and look-ahead optimizer (`MPC`: Model Predictive Control) |
| `qpos`, `qvel`, `ctrl`, `tau` | Joint positions (`qpos`), velocities (`qvel`), actuator command (`ctrl`), and applied torque (`tau`) |
| `RTT` | **Round-Trip Time**: total milliseconds from sending `/joint_state` until `/joint_cmd` echoes back |
| `time.monotonic()` | Stopwatch clock that never jumps backwards (unlike wall-clock time), ideal for measuring latency |
| `p50` / `p95` / `p99` | Latency percentiles: 50% (median), 95%, and 99% of packets arrive faster than this (shows tail spikes) |
| `Jitter` | Unpredictable variation in packet arrival delay (Wi-Fi has high jitter; Ethernet is rock steady) |
| `Watchdog` / `safe-stop` | Safety timer that zeroes motor torque (`ctrl = 0.0`) automatically if commands stop arriving (e.g. `> 250 ms`) |
| `tc qdisc netem` | Linux network testing command used to inject artificial packet delay (e.g. `300 ms`) to test safety logic |
| `Float64MultiArray` | Built-in ROS 2 message carrying a flat list of 64-bit floating-point numbers |
| `rclpy` | ROS 2's official Python client library |

---

## 5. Next Module

← [[Headless RPi 5 ROS 2 Setup]]  |  **Next:** [[ARM64 Edge Vision Benchmarking]] — Profile and quantize vision models to fit real ARM64 edge latency budgets.


---

<!-- [49/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/Math & Physics/NumPy & Matplotlib — Bare-Minimum Toolkit.md -->

# NumPy & Matplotlib — Bare-Minimum Toolkit (~15 min)

*1-Week Module · Module A (Math & Physics) · Goal: Master the 8 matrix & plotting commands needed to visualize a 2-link robot arm*

## 1. Introduction

Think of **`NumPy`** as Python's **matrix calculator** and **`Matplotlib`** as its **graph paper**. Learn just the ~8 commands below and pick up everything else *only when a robot problem asks for it*.

**How this builds toward Sim → Humanoid:** Nearly every later note—from 3D coordinate frames (`SO(3)`/`SE(3)`) and Kalman filters to camera calibration and robot policy evaluation—passes data as NumPy arrays and plots trajectories with Matplotlib.

---

## 2. Quickstart — Jump Straight to What We're Building

Install once, then compute a 2-link robot arm's hand position in 5 lines:

```bash
pip install numpy matplotlib
```

```python
import numpy as np
a1, a2 = np.deg2rad(35), np.deg2rad(50)
elbow = np.array([np.cos(a1), np.sin(a1)])
hand = elbow + np.array([0.8 * np.cos(a1 + a2), 0.8 * np.sin(a1 + a2)])
print(f"Hand at ({hand[0]:.2f}, {hand[1]:.2f})")
```

**Expected output:** `Hand at (0.89, 1.37)` (your first Forward Kinematics calculation!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~5 min) — The Only 8 Commands You Need Right Now

> **Why it matters:** Knowing these 8 commands covers ~90% of robotics math code without slogging through a full NumPy course.

| Tool | Code | What it means (plain English) |
|---|---|---|
| **Vector / Matrix** | `v = np.array([1, 2])` | Stores numbers so math actually works (`[1, 2] * 3` won't repeat the list!) |
| **Matrix multiply** | `A @ B` | Applies transform `B` first, then `A` (never use `*` for matrices!) |
| **Transpose / flip** | `R.T` | Swaps rows ↔ columns (for rotations, `R.T` *undoes* the spin!) |
| **Angles & trig** | `np.deg2rad(90)`, `np.cos(a)`, `np.sin(a)` | Computers think in radians, not degrees |
| **Quick number ranges** | `np.linspace(0, 2*np.pi, 100)` | Makes 100 evenly spaced numbers between `0` and `2π` |
| **Matrix checks** | `np.linalg.det(R)`, `np.allclose(A, B)` | `det` checks area/flip; `allclose` ignores tiny `0.0000000001` float dust |
| **Draw lines / dots** | `plt.plot(x, y)` / `plt.scatter(x, y)` | Connects points with a line, or drops dots on graph paper |
| **Keep proportions true** | `plt.axis("equal"); plt.grid(True); plt.show()` | **Critical for robots!** Without `"equal"`, circles look like eggs and angles look wrong |

---

### Day 2 (~5 min) — Rotations & Vectorized Trajectories

> **Why it matters:** Matrix multiplication (`R @ arrow`) spins robot vectors without changing their length, and vectorized NumPy math replaces slow Python `for` loops.

**Try it:**

- [x] **Mini 1 — Spin an Arrow Like a Robot Arm:** Take an arrow pointing right `[1, 0]`, rotate it `0°, 45°, 90°, 135°, 180°` using `A @ v` (`@` = matrix multiply, `v` = vector), and draw a pinwheel!

> **Solution (Mini 1 (Pinwheel)):** [[NumPy & Matplotlib — Bare-Minimum Toolkit — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [x] **Mini 2 — Plot a Spiral (Hello, Trajectories!):** Make `t = np.linspace(0, 4*np.pi, 300)` (`t` = angle steps in radians), let radius `r` grow with `t`, and plot a smooth galaxy spiral.

> **Solution (Mini 2 (Spiral)):** [[NumPy & Matplotlib — Bare-Minimum Toolkit — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~5 min) — Your First 2-Link Stick Robot

> **Why it matters:** Plotting joint coordinates (`shoulder → elbow → hand`) is the exact visual foundation for Forward Kinematics (`FK`) before stepping into 3D arms and humanoids.

**Try it:**

- [ ] **Mini 3 — Draw a Tiny Stick Robot:** Use `plt.plot` for two links and `plt.scatter` for its shoulder, elbow, and hand. Change the two angles and watch it reach!

> **Solution (Mini 3 (Stick Robot)):** [[NumPy & Matplotlib — Bare-Minimum Toolkit — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol       | Plain-English meaning                                                       |
| ------------------- | --------------------------------------------------------------------------- |
| `np.array`          | NumPy vector or matrix (supports real math, unlike plain Python lists)      |
| `@`                 | Matrix multiply (applies the right transform first, then the left)          |
| `R` / `.T`          | Rotation matrix / transpose (swaps rows & columns; undoes a rotation)       |
| `det(R)`            | Determinant (checks scaling or mirror flip; `+1` = pure rotation)           |
| `np.allclose`       | Checks if two arrays match while ignoring tiny floating-point rounding dust |
| `rad` / `2π`        | Radians (angle unit computers use; `360° = 2π rad`, `180° = π rad`)         |
| `cos`, `sin`        | Trig functions turning an angle into `(x, y)` coordinates on a circle       |
| `plt.axis("equal")` | Locks X and Y scale so circles stay round and robot angles look true        |
| `v` / `t` / `r`     | Vector (arrow), angle/time step array, and radius from the origin           |
| `FK`                | Forward Kinematics (finding hand position from joint angles)                |

---

## 5. Next Module

← [[01. Hardware & Compute Setup (LOQ + RPi 5)]]  |  **Next:** [[Linear Algebra & 3D Transforms]]


---

<!-- [50/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/AI & PyTorch/Backprop & Neural Nets (micrograd).md -->

# Backprop & Neural Nets (micrograd)

*1-Week Module · Module A (AI & PyTorch) · Goal: Build scalar autograd from scratch and diagnose vanishing gradients*

## 1. Introduction

Understanding **autograd** (automatic gradient calculation) turns sudden `NaN` (not-a-number) RL torques and vanishing gradients into a 2-minute diagnosis instead of blind guessing. In this module you will build a working `Value` autograd engine in pure Python, verify it with finite differences, and catch vanishing gradients inside a 10-layer PyTorch MLP — giving you the debugging intuition behind every **Sim → Humanoid** RL and VLA policy you train.

> **Build Your Own LLM / VLA (Stage 2 of 6):** Reverse-mode autograd is the exact engine that computes every weight update inside your Tiny GPT (`[[Transformers & Attention]]`) and Mini-VLA (`[[Gemini Robotics SDK & Frontier VLAs]]`).

### Chain Rule as Local Blame

For $L = (a \cdot b + c)^2$, each math node only knows its own local slope:

- `+` **copies** the upstream gradient (incoming slope) to both inputs.
- `*` **swaps & scales** the upstream gradient by the *other* input.

Multiply those local slopes backward from the loss to the weights.

**Read / clone:** [Learn PyTorch — Module 02: Neural Network Classification](https://www.learnpytorch.io/02_pytorch_classification/) *(or [index](https://www.learnpytorch.io/))* · Karpathy's *"Building micrograd"* & *"makemore Part 3/4"* ([[PyTorch Roadmap]]) · [Welch Labs — The F=ma of AI](https://www.youtube.com/watch?v=VkHfRKewkWw)

## 2. Quickstart — Jump Straight to What We're Building

See PyTorch's autograd compute exact local-blame slopes in 4 lines before we build `Value` from scratch:

```python
import torch
a, b, c = [torch.tensor(v, requires_grad=True) for v in (2.0, -3.0, 10.0)]
L = (a * b + c) ** 2
L.backward()
print(f"L={L.item()}, dL/da={a.grad.item()}, dL/db={b.grad.item()}, dL/dc={c.grad.item()}")
```

**Expected output:** `L=16.0, dL/da=-24.0, dL/db=16.0, dL/dc=8.0`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~55 min) — Scalar Autograd (micrograd Part 1)

- [ ] Watch **Part 1 (0:00–0:55)** of [Karpathy — Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (`Value`, `+`, `*`, `tanh`, topo sort, `.backward()`).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 3 — Backpropagation** (*"The F=ma of artificial intelligence"*, p. 107; Code p. 131, Ex p. 137).
- [ ] Optional intuition warm-up: [Welch Labs — The F=ma of AI (Backprop)](https://www.youtube.com/watch?v=VkHfRKewkWw) or [Part 4: Backpropagation](https://www.youtube.com/watch?v=GlcnxUlrtek).
- [ ] Notice why `+=` is required for branching graphs and why backward runs in reverse topological order.
- [ ] Run **Ex 1** in pure Python.

> **Why it matters:** Once you write 60 lines of scalar autograd yourself, PyTorch's `.backward()` stops feeling like a black box.

**Try it:**

- [ ] **Ex 1 (Build micrograd):** Implement a tiny `Value` class supporting `+`, `*`, `tanh`, and `.backward()` (reverse-mode gradient pass) in ~60 lines of Python.

> **Solution (Ex 1):** [[Backprop & Neural Nets (micrograd) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~55 min) — MLP & Backprop Rules (micrograd Part 2)

- [ ] Watch **Part 2 (0:55–1:50)** of [Karpathy — Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (`backward` automation, `Neuron`, `Layer`, `MLP`).
- [ ] Optional math & training visuals: [3B1B — DL Ch. 4: Backpropagation Calculus](https://www.youtube.com/watch?v=tIeHLnjs5U8) + [Welch Labs — Part 6: Training](https://www.youtube.com/watch?v=9KM9Td6RVgQ).
- [ ] Practice finite-difference checks (numerical slope test) to catch sign errors or missing `+=` bugs.
- [ ] Complete **Ex 2** with max error `< 1e-6`.

> **Why it matters:** Whenever you write a custom loss or layer in robotics, a finite-difference check proves your gradients are exact.

**Try it:**

- [ ] **Ex 2 (Gradient Check):** Verify your `.backward()` against finite differences `(f(x+1e-5) - f(x-1e-5)) / 2e-5` (numerical slope check) on a 3-layer MLP (multilayer perceptron). Max difference should be `< 1e-6`!

> **Solution (Ex 2):** [[Backprop & Neural Nets (micrograd) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~45 min) — Finish micrograd Training Loop (Part 3)

- [ ] Watch **Part 3 (1:50–end, ~35m)** of [Karpathy — Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (loss, training loop, zeroing grads).
- [ ] Double-check why forgetting `p.grad = 0.0` causes gradients to accumulate across steps.

> **Why it matters:** Completing the full manual training loop locks in the exact cycle PyTorch automates with `zero_grad()` and `step()`.

### Day 4 (~45 min) — PyTorch & Vanishing Gradients

- [ ] Watch the `nn.Module` & training loop sections (`<= 45m` slice) of [Learn PyTorch in a Day](https://www.youtube.com/watch?v=Z_ikDlimN6A) + skim [Module 02](https://www.learnpytorch.io/02_pytorch_classification/) ([index](https://www.learnpytorch.io/)).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 4 — Deep Learning** (*"The geometry of depth"*, p. 147; Code p. 172, Ex p. 177).
- [ ] Compare `tanh` saturation (`1 - tanh²(z) → 0`, where slopes die) against `ReLU` + `LayerNorm`.
- [ ] Run **Ex 3** and print Layer 1 vs Layer 10 gradient norms.

> **Why it matters:** If early layers receive near-zero gradients, your policy network stops learning its visual or state features.

**Try it:**

- [ ] **Ex 3 (Break Vanishing Gradients):** Train a 10-layer MLP with `tanh` vs `ReLU` + `LayerNorm` on two-moons data and print gradient norms (`||grad||`, overall slope magnitude) of Layer 1 vs Layer 10.

> **Solution (Ex 3):** [[Backprop & Neural Nets (micrograd) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Autograd` | Automatic differentiation engine that tracks ops and computes slopes |
| `NaN` | "Not a Number" — broken float value usually caused by overflow or `/ 0` |
| `RL` | Reinforcement Learning: training robot policies from trial-and-error rewards |
| `Gradient` (`dL/da`) | How strongly loss `L` changes when input `a` increases slightly |
| `Topo sort` | Ordering graph nodes so every output runs backward before its inputs |
| `.backward()` | Runs the chain rule in reverse from the loss back to every parameter |
| `+=` (grad sum) | Adds gradients instead of overwriting when one value feeds two branches |
| `MLP` | Multilayer Perceptron: stack of linear layers plus activations |
| `Finite difference` | Numerical slope check: `(f(x+eps) - f(x-eps)) / (2*eps)` |
| `tanh` | S-shaped activation that squashes values into `(-1, 1)` |
| `ReLU` | Activation that keeps positive numbers and sets negatives to `0` |
| `LayerNorm` / `||grad||` | Layer normalization (keeps scale steady) / gradient magnitude (length) |

## 5. Next Module

← [[Perceptron & Gradient Descent]]  |  **Next:** [[CNNs & Visual Features]] — Apply those gradients to spatial visual features from camera pixels.


---

<!-- [51/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/AI & PyTorch/CNNs & Visual Features.md -->

# CNNs & Visual Features (Lean Robotics Pass)

*1-Week Module · Module A (AI & PyTorch) · Goal: Extract spatial features, verify conv shapes, and peek inside pretrained backbones*

## 1. Introduction

Skip training ImageNet classics from scratch. Focus on **spatial feature maps, strides, receptive fields, and pretrained vision backbones** that turn raw robot camera images into useful features. In the **Sim → Humanoid** progression, CNN backbones sit right at the front of Stage 1 live perception and Stage 4 manipulation policies, translating webcam or wrist-camera pixels into compact visual embeddings.

### Translation Equivariance

A sliding 3×3 kernel (filter) detects the same feature (e.g., a mug rim) anywhere in the frame: shift the mug 40 px right → its activation shifts 40 px right. That makes CNNs far more sample-efficient than a flattened MLP (plain dense network).

**Read / clone:** [Learn PyTorch — Module 03: Computer Vision](https://www.learnpytorch.io/03_pytorch_computer_vision/)

## 2. Quickstart — Jump Straight to What We're Building

Trace how a robot camera image shrinks through a tiny CNN stem in 4 lines:

```python
import torch, torch.nn as nn
x = torch.randn(1, 3, 224, 224)
out = nn.Sequential(nn.Conv2d(3, 32, 7, 2, 3), nn.MaxPool2d(2), nn.Conv2d(32, 64, 3, 1, 1))(x)
print("output shape:", tuple(out.shape))
```

**Expected output:** `output shape: (1, 64, 56, 56)`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~30 min) — Convolutions & Pooling

- [ ] Watch [StatQuest — CNNs](https://www.youtube.com/watch?v=HGwBXDKFk9I) + [Computerphile — CNNs](https://www.youtube.com/watch?v=py5byOOHZM8).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 5 — AlexNet** (*"The moment we stopped understanding AI"*, p. 182; Code p. 208, Ex p. 213).
- [ ] Focus on 3×3 kernels, weight sharing (reusing the same filter across the whole image), and how stride (step size), padding (border), and pooling shrink `H×W` while channels grow.
- [ ] Run **Ex 1** to plot Sobel-X, Sobel-Y, and Gaussian blur on a webcam frame.

> **Why it matters:** Every robot camera stream starts as pixels; sliding filters extract edges and textures without millions of redundant weights.

**Try it:**

- [ ] **Ex 1 (Hand-Code a Filter):** Take a photo from your laptop webcam. Apply a horizontal Sobel kernel, vertical Sobel kernel, and Gaussian blur using pure NumPy/SciPy (or `cv2.filter2D`) and display all three side-by-side.

> **Solution (Ex 1):** [[CNNs & Visual Features — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~50 min) — Shape Math & Backbones (CS231N Part 1)

- [ ] Watch **Part 1 (0:00–0:50)** of Lec 1 of [Stanford CS231N (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) *(finish remaining ~25m on Day 3 if desired)* + the backbone-freezing part of [PyTorch Transfer Learning](https://www.youtube.com/watch?v=ueLolShyFqs) + [Module 03](https://www.learnpytorch.io/03_pytorch_computer_vision/).
- [ ] Master the output-size formula $H_{\text{out}} = \lfloor (H + 2p - k)/s \rfloor + 1$ and PyTorch forward hooks.
- [ ] Run **Ex 2–3** to verify shapes and highlight detected edges/textures.

> **Why it matters:** Most robot policies plug into a pretrained vision backbone — freezing layers and checking tensor shapes saves hours of debugging.

**Try it:**

- [ ] **Ex 2 (Spatial Math Check):** For an input `(B, 3, 224, 224)` (batch `B`, 3 RGB channels, 224×224 px), compute output shapes after `Conv2d(3, 32, k=7, s=2, p=3)` (`k`=kernel, `s`=stride, `p`=padding) → `MaxPool2d(2)` → `Conv2d(32, 64, k=3, s=1, p=1)`. Verify in PyTorch!

> **Solution (Ex 2):** [[CNNs & Visual Features — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Feature Map Peek):** Register a PyTorch forward hook (layer-output listener) on a pretrained `resnet18` layer and plot the top 16 activation channels on an image of a mug or your hand.

> **Solution (Ex 3):** [[CNNs & Visual Features — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `CNN` | Convolutional Neural Network: slides small filters across an image |
| `Kernel` (`k`) | Small grid of weights (e.g., `3×3`) that detects a pattern like an edge |
| `Stride` (`s`) | How many pixels the filter jumps each step (`s=2` halves size) |
| `Padding` (`p`) | Border pixels added around an image so edges aren't shrunk away |
| `H, W` / `H_out` | Image height, width / output height after a conv layer |
| `B` / channels (`C`) | Batch size (images processed at once) / number of feature maps (`3` = RGB) |
| `Pooling` (`MaxPool2d`) | Downsamples by keeping the strongest signal inside each small window |
| `Receptive field` | Total patch of the original image that one deeper neuron can see |
| `Translation equivariance` | Shifting an object in the input shifts its detected signal by the same amount |
| `Sobel` / `Gaussian blur` | Classic edge-detecting filters / noise-smoothing filter |
| `Backbone` / transfer learning | Pretrained image encoder reused (often frozen) for a new robot task |
| `Forward hook` | PyTorch callback that grabs an intermediate layer's output during a run |

## 5. Next Module

← [[Backprop & Neural Nets (micrograd)]]  |  **Next:** [[Transformers & Attention]] — Move from convolutions to attention across images, text, and robot states.


---

<!-- [52/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B4 - Simulation Stack/Isaac Sim & OpenUSD.md -->

# Isaac Sim & OpenUSD (Photoreal Sim + Synthetic Data)

> [!note] Status: **Deferred** ([[2027-2028 Master Plan]])
> MuJoCo is enough for **Phases 0–5**. Return to Isaac Sim only after passing Phase 4.


*1-Week Module · Module B4 (Simulation Stack) · Goal: Import URDFs into OpenUSD, stream RTX cameras to ROS 2, and generate synthetic labeled datasets*

## 1. Introduction

**Isaac Sim** is NVIDIA's heavy-duty robot simulator built for **photorealistic cameras, RTX lighting, ROS 2 bridges, and synthetic perception data** — running directly on your Linux LOQ laptop.

In our **Sim → Humanoid** path, Isaac Sim complements MuJoCo:
- **MuJoCo:** Fast, crisp contacts, lightweight — **control, `MPC`, `RL` locomotion, fast iteration**.
- **Isaac Sim (`OpenUSD`):** Heavy `RTX` graphics & sensors (depth, `LiDAR`, `RGB`) — **vision policies, synthetic data, camera domain randomization, `ROS 2` digital twins**.

**Read / clone:** [NVIDIA Robotics Learning Path (Isaac Sim / Lab)](https://www.nvidia.com/en-us/learn/learning-path/robotics/) · [NVIDIA Omniverse / OpenUSD Docs](https://developer.nvidia.com/omniverse) *(from your canvas!)*

## 2. Quickstart — Jump Straight to What We're Building

Here is the core end-of-week check — once Isaac Sim publishes its virtual `RGB` camera onto `ROS 2`, your exact perception code reads live simulated frames like a real hardware camera:

```bash
export ROS_DOMAIN_ID=42
ros2 topic hz /sim_camera/rgb
```

**Expected output:** `25–30 Hz` at `640×480` on RTX 4060 (viewable live via RViz2 `Image` display).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Setup & OpenUSD

- [ ] Watch [UV Setup](https://www.youtube.com/watch?v=sKH-3jV8YaM) (`<= 15 min`), skim [NVIDIA Robotics Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/) (USD/Import), and bookmark [NVIDIA Omniverse / OpenUSD Docs](https://developer.nvidia.com/omniverse).
- [ ] Focus on `USD` hierarchy (`Prims`, `Xforms`, `Articulation Root`) and `DriveAPI` `stiffness`/`damping` converted from `URDF`.
- [ ] Done when **Ex 1** makes your imported arm move smoothly in the Physics Inspector.

> **Why it matters:** Every robot you bring into Isaac Sim lives as a `USD` tree of `Prims` with motor `DriveAPI` settings. Understanding that structure prevents exploding joints or limp arms when you press Play.

**Try it:**

- [ ] **Ex 1 (URDF → USD):** Import your custom arm `URDF` (XML robot description) from [[URDF, TF2 & RViz2]] into Isaac Sim (`USD` scene format) and apply joint position drives (`DriveAPI`).

> **Solution (Ex 1):** [[Isaac Sim & OpenUSD — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — ROS 2 Bridge & Replicator

- [ ] Watch [nvblox, Isaac ROS & Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q) (`OmniGraph` bridge section, `<= 30 min`).
- [ ] Focus on `isaacsim.ros2.bridge`, `ROS_DOMAIN_ID`, and `omni.replicator.core` generating `RGB` + 2D bounding boxes (`bboxes`).
- [ ] Done when **Ex 2** measures your live topic `Hz` and **Ex 3** saves 50 randomized frames.

> **Why it matters:** Streaming virtual cameras over `ROS 2` lets you test your exact perception code before buying hardware, and Replicator produces free, perfectly labeled training images with zero manual tagging.

**Try it:**

- [ ] **Ex 2 (ROS 2 Bridge):** Stream a virtual `RGB` camera topic from Isaac Sim straight into **ROS 2 / RViz2** (or Foxglove) and measure frame rate (`Hz`).

> **Solution (Ex 2):** [[Isaac Sim & OpenUSD — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Domain Randomization):** Randomize table lighting, texture color, and object position across 50 rendered frames and save a mini **synthetic dataset** (simulated `RGB` + 2D bounding boxes)!

> **Solution (Ex 3):** [[Isaac Sim & OpenUSD — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Verify Your Digital Twin

- [ ] **Day 3–4:** Open a few saved `rgb_*.png` images from `./synth_dataset_50/` and plot their 2D bounding boxes to verify alignment.
- [ ] **Day 5–7:** Save `my_arm.usd` cleanly and record your `/sim_camera/rgb` frame rate at `640×480` on RTX 4060.

> **Why it matters:** Spot-checking synthetic labels right away prevents training a downstream vision policy on misaligned boxes or blank frames.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `OpenUSD` / `USD` | **Universal Scene Description** — Pixar/NVIDIA 3D scene format used by Isaac Sim for robots, lights, and materials |
| `RTX` | NVIDIA's ray-traced graphics engine for realistic shadows, reflections, and virtual cameras |
| `LiDAR` | Laser distance scanner that measures 3D surroundings as a point cloud |
| `RGB` | Standard Red-Green-Blue color camera image |
| `MPC` / `RL` | **Model Predictive Control** (look-ahead math planner) and **Reinforcement Learning** (trial-and-error policy training) |
| `DR` (Domain randomization) | Randomly changing lighting, colors, and object positions so perception models work in the real world |
| `Synthetic data` | Labeled camera images generated inside a simulator instead of photographed and tagged by hand |
| `Digital twin` | A virtual copy of a real robot and room wired to the same `ROS 2` topics |
| `URDF` | **Unified Robot Description Format** — XML file describing a robot's links, joints, and shapes |
| `Prim` | Any object node in a USD scene tree (robot, link, joint, camera, light) |
| `Xform` | A transform node in USD storing position, rotation, and scale |
| `Articulation Root` | USD marker telling the physics engine where a jointed robot tree begins |
| `RevoluteJoint` | A hinge joint that spins around one axis |
| `DriveAPI` | USD motor settings controlling joint `stiffness` (spring pull toward target) and `damping` (braking) |
| `OmniGraph` | Isaac Sim's visual node-wiring system used to connect playback ticks, cameras, and `ROS 2` |
| `ROS 2` / `isaacsim.ros2.bridge` | Robot middleware and the Isaac Sim extension that publishes simulated sensors onto `ROS 2` topics |
| `ROS_DOMAIN_ID` | Group ID number (`42`) so `ROS 2` programs on the same network see each other |
| `Hz` | Cycles (frames) per second — `30 Hz` means 30 camera images published every second |
| `RViz2` / `Foxglove` | Tools for viewing live `ROS 2` camera streams and 3D robot views |
| `omni.replicator.core` | Isaac Sim's tool for automating randomized rendering and saving labeled datasets |
| `2D bboxes` | Tight 2D bounding boxes saved automatically around rendered objects (`bounding_box_2d_tight`) |
| `nvblox` / `Nav2` | NVIDIA's fast 3D mapping library (`nvblox`) and `ROS 2` navigation stack (`Nav2`) |
| `UV` (`uv`) | Fast Python package and virtual-environment tool |

## 5. Next Module

← [[MuJoCo Warp (GPU Parallel Sim)]]  |  **Next:** [[Isaac Lab (GPU RL)]] — Run GPU-parallel RL locomotion and manipulation policies with domain randomization.


---

<!-- [53/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B4 - Simulation Stack/Isaac Lab (GPU RL).md -->

# Isaac Lab — GPU RL on Isaac Sim

> [!note] Status: **Deferred** ([[2027-2028 Master Plan]])
> MuJoCo is enough for **Phases 0–5**. Return to Isaac Lab only after passing Phase 4.


*1-Week Module · Module B4 (Simulation Stack) · Goal: Train and stress-test GPU-parallel RL policies with domain randomization*

## 1. Introduction

**Isaac Lab** is NVIDIA's open-source framework for training **reinforcement learning (RL)** policies — especially for walking **quadrupeds and humanoids** (Unitree G1, H1, ANYmal) — across hundreds or thousands of simulated robots at once on a single GPU.

In our **Sim → Humanoid** journey, this is where we move from building scenes to actually *teaching* robots to balance and walk fast on a single laptop GPU. Fixed friction (`0.8`), zero motor lag, and clean sensors yield fragile policies (controllers) that face-plant in reality (**sim-to-real gap**). **Domain randomization (`DR`)** varies friction (`0.3–1.2`), mass (`±20%`), delay, and pushes *every episode* so policies adapt robustly when transferred to a real humanoid.

**Read / clone:** [NVIDIA Isaac Lab / Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/)

## 2. Quickstart — Jump Straight to What We're Building

Before diving into workflows and random pushes, here is the 2-line end-of-week artifact — launching 512 parallel robots headless inside your laptop's 8 GB VRAM and tracking reward live:

```bash
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
  --task=Isaac-Cartpole-v0 --num_envs=512 --max_iterations=150 --headless
```

**Expected output:** `~10k–40k+ FPS` across 512 parallel envs, climbing `Mean reward`, and a saved checkpoint at `logs/rsl_rl/cartpole/<timestamp>/model_149.pt`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Fast Start & Install

- [ ] Watch [Isaac Lab 3.0 Tutorial](https://www.youtube.com/watch?v=bMsU9jtkGeA) (Part 1: `0:00–25:00` max — split any >55 min walkthrough across Day 1/Day 2).
- [ ] Watch [UV Setup](https://www.youtube.com/watch?v=sKH-3jV8YaM) (`<= 15 min`), and skim [NVIDIA Isaac Lab / Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/).
- [ ] Focus on `manager` (modular) vs `direct` (single-file) workflows, tuning `--num_envs` (parallel robot copies) to fit your `VRAM`, and where `TensorBoard` logs / `.pt` checkpoints live.
- [ ] Done when **Ex 1** trains headless (no GUI) and its reward curve climbs.

> **Why it matters:** Training with too many parallel envs crashes with out-of-memory; training with GUI wastes gigabytes of VRAM. Getting your headless baseline running first sets up every future RL experiment.

**Try it:**

- [ ] **Ex 1 (Cartpole / Ant RL):** Train a built-in starter `RL` environment in Isaac Lab with a small env count (e.g. `num_envs=256` or `512` to stay safely inside `VRAM`, GPU memory) and watch the reward curve climb.

> **Solution (Ex 1):** [[Isaac Lab (GPU RL) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Workflows & Transfer

- [ ] Watch [Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws) (`<= 20 min`), [Backflip RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg) (`<= 15 min`), and [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs) (`<= 15 min`).
- [ ] Focus on `EventCfg` domain randomization (random pushes/friction) and transferring a trained policy into MuJoCo.
- [ ] Done when **Ex 2** recovers from random pushes and **Ex 3** logs your 5-line LOQ comparison.

> **Why it matters:** A policy that only balances in a calm room is brittle. Perturbing it during playback and cross-testing in another simulator proves whether it truly learned balance or just memorized one path.

**Try it:**

- [ ] **Ex 2 (Play Back Policy):** Run the trained checkpoint (`.pt` saved model) in evaluation mode and perturb it with external forces.

> **Solution (Ex 2):** [[Isaac Lab (GPU RL) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Compare Workflow):** Write a 5-line note comparing **Isaac Lab** vs **MuJoCo Playground** for speed, `VRAM` use, and ease of debugging on your Lenovo LOQ.

> **Solution (Ex 3):** [[Isaac Lab (GPU RL) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Polish & Sim-to-Sim Check

- [ ] **Day 3:** Run `Ant` (`--num_envs=256 --max_iterations=500`) headless and monitor `nvidia-smi` peak VRAM.
- [ ] **Day 4–5:** Tune one `EventCfg` domain randomization range (friction or push impulse) and compare TensorBoard curves.
- [ ] **Day 6–7:** Save your best `.pt` checkpoint path and 5-line workflow note for your [[MuJoCo Playground]] comparison.

> **Why it matters:** Repeating the train → perturb → log loop on a legged robot builds the exact muscle memory you'll use for Unitree G1 locomotion.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RL` | **Reinforcement Learning** — training a robot by trial and error using reward scores |
| `PPO` / `rsl_rl` | **Proximal Policy Optimization** (`rsl_rl` is a fast PyTorch RL library that runs PPO for legged robots) |
| `Policy` | The trained neural network that reads sensors and outputs motor actions |
| `Episode` | One full trial run (e.g., walking until time runs out or the robot falls) |
| `Sim-to-real gap` | Differences between the clean simulator and messy real hardware (friction, lag, noise) |
| `DR` (Domain randomization) | Randomly changing physics like friction, mass, and pushes *every episode* so the policy learns to cope |
| `GPU` | Graphics Processing Unit — runs thousands of parallel physics calculations at once |
| `VRAM` | Video RAM — memory inside your GPU (RTX 4060 laptop has `8 GB`) |
| `--num_envs` | Number of parallel robot copies simulated at the same time |
| `Headless` | Running simulation with **no 3D viewer window** to save `VRAM` and train faster |
| `Manager` vs `Direct` workflow | `Manager` builds tasks from reusable plug-in blocks (events, rewards, obs); `Direct` puts everything in one custom Python file |
| `EventCfg` / `EventTerm` | Config block in Isaac Lab that schedules resets, friction swaps, and random pushes |
| `TensorBoard` | Web dashboard for plotting training curves like `Mean reward` over time |
| `Checkpoint (.pt)` | Saved PyTorch model weights file you can replay or resume later |
| `FPS` | Simulation steps (frames) per second across all parallel robots combined |
| `UV` (`uv`) | Ultra-fast Python package and virtual environment installer |
| `nvidia-smi` | Terminal command showing how much GPU memory (`VRAM`) is currently used |
| `MJCF` / `USD` / `OmniGraph` | MuJoCo robot XML (`MJCF`), NVIDIA 3D scene format (`USD`), and Isaac Sim's visual node graph (`OmniGraph`) |
| `RTX` / `LiDAR` | NVIDIA ray-traced lighting/cameras (`RTX`) and laser distance scanner (`LiDAR`) |

## 5. Next Module

← [[Isaac Sim & OpenUSD]]  |  **Next:** [[Robotics Antigravity Plugin]] — Automate scene setup and controller testing through agentic workflows.


---

<!-- [54/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B4 - Simulation Stack/Robotics Antigravity Plugin.md -->

# Robotics Antigravity Plugin (`robotics-antigravity-plugin`)

*1-Week Module · Module B4 (Simulation Stack) · Goal: Use closed-loop agentic workflows with physics assertions to verify MuJoCo scenes before touching hardware*

## 1. Introduction

DeepMind's agentic skills let an AI assistant **build MuJoCo scenes, write controllers, verify them in simulation with zero hardware, and transfer to real arms like SO-101** — checking physics automatically at every step.

In our **Sim → Humanoid** workflow, this is **agentic closed-loop engineering**: Task description → agent drafts `MJCF` + controller → **runs physics assertions in MuJoCo** → iterates until passing → ready for hardware *(always keep a physical kill-switch!)*.

**Read / clone:** [Robotics Antigravity Plugin (`google-deepmind/robotics-antigravity-plugin`)](https://github.com/google-deepmind/robotics-antigravity-plugin)

## 2. Quickstart — Jump Straight to What We're Building

Clone the plugin repo and inspect its sim-only vs hardware skill tree in two commands:

```bash
git clone --depth 1 https://github.com/google-deepmind/robotics-antigravity-plugin.git
cd robotics-antigravity-plugin && find . -maxdepth 3 -not -path '*/.*' | sort
```

**Expected output:** Clean folder listing separating sim-only MuJoCo verification skills from `SO-101` / `Franka` planning & control skills.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~30 min) — State Inspection

- [ ] Watch [Trossen AI MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (`MJCF` errors, `<= 15 min`) and [Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws) (eval loops, `<= 15 min`), then clone [robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin).
- [ ] Focus on objective signals the agent reads: contacts, poses, penetrations (shapes clipping), and joint margins (room before limits).
- [ ] Done when **Ex 1** maps sim-only skills vs real-hardware skills.

> **Why it matters:** AI agents can hallucinate gains or geometry — pairing them with objective simulator checks catches dangerous mistakes before a real motor ever powers on.

**Try it:**

- [ ] **Ex 1 (Read Plugin Structure):** Browse the repo README and plugin categories (MuJoCo sim-only vs Robotics Planning & Control for `SO-101` / `Franka`).

> **Solution (Ex 1):** [[Robotics Antigravity Plugin — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — Verified Tabletop Scene

- [ ] Read 1 simulation/manipulation guide on [Physical AI Hub](https://physicalaihub.in/learn.html) and inspect your `MJCF` line by line.
- [ ] Focus on `assert`-based physics checks (lift height, goal xy error).
- [ ] Done when **Ex 2** drops the cube `< 2 cm` from the goal and prints `PASS`.

> **Why it matters:** A single `assert` turns "looks okay" into an automated pass/fail test — the exact foundation behind reliable agent-assisted robotics engineering.

**Try it:**

- [ ] **Ex 2 (Sim-Only Workflow):** Try a simulation-only task (e.g., build a pick-and-place tabletop MuJoCo scene and test a **waypoint controller**, moving through step-by-step target spots) and inspect the generated `MJCF` & controller code to understand *why* it works — never treat agent output as a black box!

> **Solution (Ex 2):** [[Robotics Antigravity Plugin — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–20 min/day, Optional Stretch) — Add One More Safety Assertion

- [ ] **Day 3–5:** Add a joint-margin assertion in **Ex 2** checking that no gantry slide joint hits its `range` limit.
- [ ] **Day 6–7:** Lower finger `friction` from `1.5` to `0.2` and watch your `assert` catch the slip automatically.

> **Why it matters:** Writing failure-catching assertions lets you safely scale up to real `SO-101` hardware and complex humanoid tasks without crossing your fingers.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Agentic workflow` | An AI assistant plans, writes code, runs tests, sees errors, and fixes them in a loop |
| `Closed-loop engineering` | Never guessing — every generated change is checked against real physics output |
| `Plugin skill` | Reusable instruction playbook telling the AI agent how to use robotics tools safely |
| `MCP` | **Model Context Protocol** *(common agent-tool bridge)* — standard way an AI agent calls external simulators/tools |
| `MJCF` / `MuJoCo` | Plain-text XML robot/scene format (`MJCF`) and DeepMind's fast physics simulator (`MuJoCo`) |
| `Headless rollout` | Running a simulated task in code with **no 3D viewer window** to test fast |
| `assert` (physics check) | Code line that crashes with a clear message if a rule fails (e.g., cube wasn't lifted high enough) |
| `Penetration` | Simulation bug where two solid shapes pass inside each other |
| `Joint margin` | How close a joint is to slamming into its physical min/max limit |
| `IK` | **Inverse Kinematics** — math converting a target hand `(x, y, z)` position into joint angles |
| `Waypoint` | Target position/gripper state along a step-by-step path (hover → lower → close → lift → place) |
| `Gantry` | Simple XYZ sliding rail robot (like a 3D printer head) used for quick pick-and-place tests |
| `kp` / `kv` | Position-servo gains: `kp` pulls toward target, `kv` damps wobbling (*critically damped* = settles fast with no bounce) |
| `PnP` | **Pick-and-place** — grabbing an object, lifting it, moving it, and setting it down at a goal |
| `SO-101` / `Franka` | Popular low-cost (`SO-101`) and research-grade (`Franka`) robot arms |
| `Kill-switch` | Physical emergency stop button/power cut you always keep within reach on real hardware |

## 5. Next Module

← [[Isaac Lab (GPU RL)]]  |  **Next:** [[Deep RL Foundations (CS 285)]] — Learn the reinforcement learning math that teaches simulated robots to move.


---

<!-- [55/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B5 - Robot Learning & VLAs/ACT & Diffusion Policy.md -->

# ACT & Diffusion Policy (Imitation Learning)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Fix Behavior Cloning drift with action-chunking policies (ACT & Diffusion Policy) and train one on PushT*

## 1. Introduction

**Imitation Learning (learning by copying human demos, also called Behavior Cloning)** teaches a robot dexterous manipulation without months of trial-and-error reward engineering. This note explains why naive single-step copying drifts off course and how **ACT** and **Diffusion Policy** fix it by predicting multi-step *chunks* of future actions.

In our **Sim → Humanoid** journey, dexterous upper-body manipulation builds on this exact trick. A driver who only sees center-lane demos drifts `10 cm`, enters unseen states, makes a small error → `20 cm` → spins out (**covariate shift**, or compounding drift). **ACT** (CVAE, a style-capturing encoder + Transformer + action chunking + temporal ensembling, which blends overlapping chunks) and **Diffusion Policy** (iterative denoising over action chunks) suppress compounding drift.

**Read / clone:**
- [ALOHA / ACT Project Page](https://tonyzhaozh.github.io/aloha/)
- [Diffusion Policy Project Page](https://diffusion-policy.cs.columbia.edu/)
- [LeRobot Policies Docs (ACT, SmolVLA, π₀)](https://huggingface.co/docs/lerobot/en/index)

## 2. Quickstart — Jump Straight to What We're Building

Here is the exact 4-line command that trains an **ACT** action-chunking policy on a public LeRobot simulation task (`pusht`):

```bash
pip install "lerobot[pusht]"
lerobot-train --dataset.repo_id=lerobot/pusht --policy.type=act \
  --policy.chunk_size=10 --policy.n_action_steps=10 --steps=10000 \
  --batch_size=32 --env.type=pusht --eval.n_episodes=10 --output_dir=outputs/act_k10
```

**Expected output:** Training loss drops and evaluation logs `eval/avg_sum_reward` and `eval/pc_success` across 10 simulated rollouts.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — ACT & Action Chunking

- [ ] Watch [ACT for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) (Part 1: `0:00–25:00`, `<= 55 min`).
- [ ] Review [ALOHA / ACT Project Page](https://tonyzhaozh.github.io/aloha/) (architecture figure).
- [ ] Complete **Ex 1** (ACT diagram) and **Ex 2** (toy simulation).

> **Why it matters:** The CVAE latent variable `z` captures multimodal human styles (different valid ways to do the same task), and temporal ensembling blends overlapping chunks so the arm moves smoothly without stalling.

**Try it:**

- [ ] **Ex 1 (Read Both Papers):** Read key architecture figures in **ACT (arXiv:2304.13705)** and **Diffusion Policy (arXiv:2303.04137)** — draw both input→output block diagrams in your own words. *(Both are action-chunking imitation learning policies; contrast single-pass CVAE vs iterative denoising.)*

> **Solution (Ex 1):** [[ACT & Diffusion Policy — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Compare Action Chunking):** On a toy 1-step vs `k=16` chunk prediction task, explain *why* predicting chunks handles brief hesitations/pauses in human demos much better than single-step prediction! *(`k=16` means predicting 16 future steps at once.)*

> **Solution (Ex 2):** [[ACT & Diffusion Policy — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Diffusion Policy & Training

- [ ] Watch [Diffusion Models From Scratch](https://www.youtube.com/watch?v=B4oHJpEJBAA) (Part 1: `0:00–25:00`, `<= 55 min`).
- [ ] Watch [VLA Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM) (`<= 20 min`).
- [ ] Read [Diffusion Policy Project Page](https://diffusion-policy.cs.columbia.edu/) and [LeRobot Policies Docs](https://huggingface.co/docs/lerobot/en/index).
- [ ] Complete **Ex 1** (both diagrams) and launch **Ex 3** (`k=10` vs `k=50` run).

> **Why it matters:** Denoising over an action chunk `T_p` captures sharp multimodal paths (left *or* right around an obstacle) that plain MSE regression blurs together into an invalid average.

**Try it:**

- [ ] **Ex 3 (Train One Policy):** Train **ACT** on a public LeRobot sim dataset (e.g., `pusht` or `aloha_sim` via Colab/RTX 4060) and test chunk sizes `k=10` vs `k=50`. *(Compare smoothness, stalls, and success rate.)*

> **Solution (Ex 3):** [[ACT & Diffusion Policy — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Chunking Trade-offs

- [ ] **Day 3–4:** Finish watching Part 2 of [Diffusion Models From Scratch](https://www.youtube.com/watch?v=B4oHJpEJBAA) (`25:00–55:00` max per session) if you want deeper denoising math.
- [ ] **Day 5–7:** Compare `eval/pc_success` between `outputs/act_k10` and `outputs/act_k50` and note where each stalls or reacts slowly.

> **Why it matters:** Measuring chunk-size trade-offs yourself prepares you for tuning `SmolVLA` and `π0` action horizons later in Module B5.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `IL` / `BC` | **Imitation Learning** / **Behavior Cloning**: training a model to copy human demonstration actions from camera and joint inputs |
| `Covariate shift` | Compounding drift: a tiny mistake pushes the robot into a state never seen in demos, causing bigger mistakes until failure |
| `ACT` | **Action Chunking with Transformers**: a fast single-pass policy that predicts `k` future actions at once (~5–15 ms) |
| `CVAE` | **Conditional Variational Autoencoder**: a network module that captures different valid human styles for the same task via a hidden variable `z` |
| `z ~ N(μ, σ)` | Latent style variable sampled from a bell curve (Gaussian) during training; set to `z = 0` at evaluation for deterministic output |
| `Transformer` | Sequence neural network using self-attention to combine camera patches, joint angles, and queries into future action chunks |
| `Action chunking` (`k`, `a_{t:t+k}`) | Predicting the next `k` timesteps of actions in one go instead of only 1 step ahead |
| `Temporal ensembling` (`exp(-m*i)`) | Exponentially weighted average of overlapping predicted chunks so consecutive motions stay smooth |
| `RGB` / `ResNet-18` / `patch tokens` | Color camera image fed into a compact vision backbone (`ResNet-18`) and split into feature tokens |
| `q_t` (`joint_pos`) / `D` | Current robot joint positions at time `t`, and `D` = number of action dimensions (joints + gripper) |
| `Diffusion Policy` | Policy that turns random noise into a smooth action chunk by iteratively removing noise (denoising) |
| `T_o`, `T_p`, `T_a` | **Observation horizon** (`T_o` recent frames fed in), **prediction horizon** (`T_p` actions denoised), and **execution horizon** (`T_a` steps actually run before replanning) |
| `c`, `x_K → x_0`, `eps_theta` | Conditioning features `c`, noisy chunk `x_K` refined to clean chunk `x_0`, and noise-prediction network `eps_theta(x_k, c, k)` |
| `DDPM` / `DDIM` | Standard and faster step-skipping diffusion denoising samplers |
| `MSE` | **Mean Squared Error**: averaging loss that blends two valid paths (e.g. go left vs go right) into a bad middle path |
| `Multimodality` | When more than one distinct action sequence is equally valid (e.g. going around an obstacle left *or* right) |
| `Markov ambiguity` | A pause where the current state alone doesn't tell a 1-step policy whether to keep waiting or start moving |
| `VLA` | **Vision-Language-Action** model: combines vision, language instructions, and robot actions in one model |
| `SO-101` / `LeRobot` | Affordable open-source robot arm (`SO-101`) and Hugging Face's unified PyTorch robot learning library (`LeRobot`) |
| `pusht` / `aloha_sim` | Built-in simulation benchmarks (pushing a T-block / two-arm tabletop manipulation) |
| `eval/avg_sum_reward` / `eval/pc_success` | Average total score per episode and percentage of episodes that succeeded |
| `CUDA` / `GPU` / `Colab` | NVIDIA GPU acceleration (`CUDA`) on a local PC or cloud notebook (`Google Colab`) |
| `arXiv` | Open-access preprint server hosting research papers (referenced by ID, e.g. `2304.13705`) |

## 5. Next Module

← [[ALOHA Sim (Bimanual Tasks)]]  |  **Next:** [[Open X-Embodiment Dataset]] — Scale beyond single tasks with cross-embodiment real-robot data.


---

<!-- [56/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B5 - Robot Learning & VLAs/Open X-Embodiment Dataset.md -->

# Open X-Embodiment (`open_x_embodiment`)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Stream real cross-embodiment RLDS episodes from the cloud, visualize 7-D actions, and audit dataset mismatches*

## 1. Introduction

**Open X-Embodiment (`OXE`)** pools **1M+ real robot trajectories across 22 different robots** into one unified **`RLDS`** format—often called the *ImageNet moment* of robotics. Instead of training from scratch on one arm, models can pretrain across many arms and adapt to a new robot with far fewer demos.

In our **Sim → Humanoid** journey, this is where we learn why **cross-embodiment pretraining works**: pretraining across 22 embodiments (different robot bodies) learns shared visual-physical priors (*grasping, approaching, objects*), so a new robot adapts with far fewer demos.

**Read / clone:**
- [Open X-Embodiment (`google-deepmind/open_x_embodiment`)](https://github.com/google-deepmind/open_x_embodiment)
- [Official Open X Dataset Colab Notebook](https://github.com/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb)
- [Open X Project Page](https://robotics-transformer-x.github.io/)

## 2. Quickstart — Jump Straight to What We're Building

Stream 2 real robot episodes straight into Colab RAM without filling your SSD with terabytes of data:

```python
import tensorflow_datasets as tfds

builder = tfds.builder_from_directory(builder_dir="gs://gresearch/robotics/fractal20220817_data/0.1.0")
print("Obs keys:", list(builder.info.features["steps"]["observation"].keys()))
```

**Expected output:** Prints observation dictionary keys using `< 50 MB` RAM/disk (no multi-terabyte download).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Cross-Embodiment & RLDS

- [ ] Watch [What Are VLAs? (Ep. 1)](https://www.youtube.com/watch?v=8dZUOo5xWFw) (`<= 20 min`).
- [ ] Browse [Open X Project Page](https://robotics-transformer-x.github.io/) and [open_x_embodiment](https://github.com/google-deepmind/open_x_embodiment).
- [ ] Open [Colab Notebook](https://github.com/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb) and stream **Ex 1**.

> **Why it matters:** Every dataset in `OXE` uses `RLDS` step fields (`observation`, `action`, `reward`, `is_first`, `is_last`)—knowing the schema plus action normalization lets you stream and inspect massive datasets with `< 50 MB` of disk.

**Try it:**

- [ ] **Ex 1 (Stream in Colab — Don't Fill Your SSD!):** Open the official Colab notebook and stream a small subset of episodes (e.g. BridgeData V2 or Fractal) without downloading terabytes locally! *(Uses `TFDS` cloud streaming from `gs://`.)*

> **Solution (Ex 1):** [[Open X-Embodiment Dataset — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — Visualization & Audit

- [ ] Watch [Pi0 VLA (Ep. 2)](https://www.youtube.com/watch?v=ejk6-ffDXFw) (data mix, `<= 20 min`).
- [ ] Watch [Rerun Intro](https://www.youtube.com/watch?v=kzafl642qqs) (Part 1: `0:00–15:00`, `<= 55 min`).
- [ ] Complete **Ex 2** (action plot) and **Ex 3** (2-dataset audit table).

> **Why it matters:** Different labs record with different cameras, `Hz`, coordinate frames, and gripper polarities—auditing them prevents feeding contradictory numbers into your model.

**Try it:**

- [ ] **Ex 2 (Visualize Actions):** Plot an episode's RGB frames alongside its 7-D end-effector (gripper tip) action `(dx, dy, dz, droll, dpitch, dyaw, gripper)` and task string.

> **Solution (Ex 2):** [[Open X-Embodiment Dataset — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Action Space Audit):** Compare 2 different datasets inside Open X — how do their camera angles, control frequencies (`Hz`), and gripper conventions differ? *(This exact mismatch is why standardization matters!)*

> **Solution (Ex 3):** [[Open X-Embodiment Dataset — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–20 min/day, Optional Stretch) — Spot-Check a Third Dataset

- [ ] **Day 3–7:** Swap in `"bridge"` inside `stream_oxe_subset` and verify how its gripper convention compares with `Fractal`.

> **Why it matters:** Auditing real dataset mismatches once will save you days of silent bugs when you train multi-dataset VLAs later.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `OXE` | **Open X-Embodiment**: community dataset uniting 1M+ real robot demonstrations from 22 robot platforms |
| `Cross-embodiment` | Training one model across different robot bodies (arms, mobile manipulators, grippers) |
| `RLDS` | **Reinforcement Learning Datasets**: standardized step-by-step episode format (`observation`, `action`, `reward`, `is_first`, `is_last`) |
| `TFDS` | **TensorFlow Datasets**: Python loader that streams subsets of cloud datasets without downloading terabytes |
| `gs://` | Google Cloud Storage URI path used to stream episodes straight into Colab RAM |
| `End-effector` | The robot's hand/gripper tip (often controlled in 3D space instead of raw joint angles) |
| `7-D` action `(dx, dy, dz, droll, dpitch, dyaw, gripper)` | Change in tip position (`dx,dy,dz`), change in tip tilt/rotation (`droll,dpitch,dyaw`), and gripper open/close command |
| `world_vector` / `rotation_delta` / `gripper_closedness_action` | RT-1 dictionary names for tip movement, tip rotation, and gripper command |
| `DOF` | **Degrees of Freedom**: number of independent movable joints (e.g. a `6-DOF` arm has 6 joints) |
| `Egocentric` | First-person camera mounted on the robot's head looking out at its own workspace |
| `Hz` | Control recording rate in steps per second (e.g. `3 Hz` = 3 actions/sec, `5 Hz` = 5 actions/sec) |
| `Relative delta` vs `Absolute` | Commanding a *change* from current gripper state (`[-1, +1]`) vs a fixed *position* (`0` closed / `1` open) |
| `Gripper polarity` | Which sign/number means open vs closed (inverted conventions cause robots to drop objects if un-normalized!) |
| `Action normalization` | Scaling and aligning units, coordinate frames, Hz, and gripper signs so datasets agree on what numbers mean |
| `RGB` | Standard color camera image (Red, Green, Blue) |
| `VLA` / `Rerun` | **Vision-Language-Action** model (`VLA`) and visual timeline debugger (`Rerun`) |
| `SSD` / `RAM` | Solid-state drive storage (`SSD`) vs temporary memory (`RAM`) — streaming avoids filling your disk |

## 5. Next Module

← [[ACT & Diffusion Policy]]  |  **Next:** [[LeRobot End-to-End Pipeline]] — Unify datasets, training, evaluation, and future hardware deployment in one library.


---

<!-- [57/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B5 - Robot Learning & VLAs/LeRobot End-to-End Pipeline.md -->

# LeRobot Pipeline (`huggingface/lerobot`)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Load LeRobotDataset episodes in Rerun, train/eval ACT, and run a clean single-change ablation*

## 1. Introduction

`LeRobot` is a single PyTorch library for **loading public robot datasets, training `ACT` / Diffusion / `SmolVLA`, evaluating in sim, and deploying on a real `SO-101` arm**. Because every policy uses the exact same `LeRobotDataset` format, you can run clean apples-to-apples comparisons instead of rewriting data loaders.

In our **Sim → Humanoid** journey, this is the unified training-and-evaluation backbone that connects public datasets, simulation benchmarks, and future physical arms: **One Pipeline, Many Policies** — `ACT`, `Diffusion Policy`, and `SmolVLA` all share the same `LeRobotDataset` schema (`observation.images.*`, `observation.state`, `action`) for apples-to-apples experiments.

**Read / clone:**
- [LeRobot (`huggingface/lerobot`)](https://github.com/huggingface/lerobot)
- [LeRobot Docs](https://huggingface.co/docs/lerobot/en/index)
- [Hugging Face Robotics Course (Free, No Hardware Needed!)](https://huggingface.co/learn/robotics-course/en/unit0/1)
- [LeRobot Compute & Hardware Guide](https://huggingface.co/docs/lerobot/en/index)

## 2. Quickstart — Jump Straight to What We're Building

Train a baseline **ACT** policy and immediately evaluate it on 20 simulated rollouts using the exact same `LeRobotDataset` CLI:

```bash
lerobot-train --dataset.repo_id=lerobot/pusht --policy.type=act --policy.device=cuda \
  --steps=20000 --batch_size=32 --output_dir=outputs/act_baseline
lerobot-eval --policy.path=outputs/act_baseline/checkpoints/last/pretrained_model \
  --env.type=pusht --eval.n_episodes=20 --output_dir=outputs/eval_baseline
```

**Expected output:** Saves model checkpoint under `outputs/act_baseline/checkpoints/last/pretrained_model` and logs `pc_success` across 20 fixed-seed evaluation episodes.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Course Units 0–2 & Dataset

- [ ] Complete Units 0–2 of [HF Robotics Course](https://huggingface.co/learn/robotics-course/en/unit0/1).
- [ ] Browse [LeRobot Docs](https://huggingface.co/docs/lerobot/en/index), [huggingface/lerobot](https://github.com/huggingface/lerobot), and [Compute Guide](https://huggingface.co/docs/lerobot/en/index).
- [ ] Finish **Ex 1** (checklist) and **Ex 2** (episode 0 visualized in Rerun).

> **Why it matters:** Checking `timestamp` / `episode_index` alignment and `VRAM` limits up front prevents silent off-by-one bugs and out-of-memory crashes before you launch long training runs.

**Try it:**

- [ ] **Ex 1 (Start HF Robotics Course):** Complete Unit 0–2 of Hugging Face's free Robotics Course.

> **Solution (Ex 1):** [[LeRobot End-to-End Pipeline — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Inspect a Dataset):** Load a small sim dataset (like `lerobot/pusht` or `aloha_sim`) with `LeRobotDataset` and log 1 episode of camera video + action plots in **Rerun** (visual timeline viewer)!

> **Solution (Ex 2):** [[LeRobot End-to-End Pipeline — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — ACT & SmolVLA Pipeline

- [ ] Watch [AI Robotics at Home](https://www.youtube.com/watch?v=DeBLc2D6bvg) (`<= 25 min`).
- [ ] Watch [SO-101 + LeRobot + ACT + SmolVLA](https://www.youtube.com/watch?v=Q4p03s60MQQ) (eval & failure triage, `<= 20 min`).
- [ ] Launch **Ex 3** (baseline vs one-change ablation).

> **Why it matters:** Swapping policies cleanly with fixed-seed evals and single-hypothesis tests is how real ML engineers prove a change genuinely improved success rate instead of getting lucky.

**Try it:**

- [ ] **Ex 3 (Train & Beat Baseline):** Train **ACT** (local RTX 4060 or Colab), evaluate 20 sim rollouts, record failure videos, and try ONE hypothesis to improve success rate (more demos, longer training, or image augmentation)!

> **Solution (Ex 3):** [[LeRobot End-to-End Pipeline — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~25 min) — Ecosystem Check

- [ ] Watch [No-Code LeRobot + SO-101](https://www.youtube.com/watch?v=7tGT8hqRSAo) (`<= 15 min`).
- [ ] Watch [Introducing LeLab](https://www.youtube.com/watch?v=VqyKUuW9V1g) (`<= 10 min`).
- [ ] Fill out and save your **Ex 3** comparison table.

> **Why it matters:** Seeing the GUI and teleop recording ecosystem now prepares you to collect clean demonstrations the day your future `SO-101` hardware arrives.

---

### Day 4–7 (~15–20 min/day, Optional Stretch) — Failure Triage

- [ ] **Day 4–7:** Inspect your top failure video from `outputs/eval_baseline` vs `outputs/eval_50k` and write 1 hypothesis for the next run.

> **Why it matters:** Watching real failure videos before tweaking hyperparameters saves hours of blind trial-and-error.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `LeRobot` | Hugging Face's open-source PyTorch library unifying robot datasets, policies, evaluation, and hardware control |
| `LeRobotDataset` | Standardized dataset schema storing `observation.images.*`, `observation.state`, and `action` |
| `ACT` / `Diffusion` / `SmolVLA` | Three supported imitation-learning policies: fast CVAE-Transformer (`ACT`), iterative denoising (`Diffusion`), and compact 450M VLA (`SmolVLA`) |
| `SO-101` | Low-cost open-source 3D-printed robot arm commonly paired with LeRobot |
| `Parquet` + `MP4` sharding | Storing numbers in compact columnar `Parquet` files and camera video in `MP4` clips for fast streaming |
| `delta_timestamps` | Relative time offsets used to pull a future chunk of actions (e.g. next 10–50 steps) for each frame |
| `timestamp` / `episode_index` / `frame_index` | Exact time, episode ID, and frame counter keeping camera frames aligned with joint states and actions |
| `IL` / `BC` drift | **Imitation Learning** / **Behavior Cloning** compounding drift when small mistakes push a robot off-path |
| `pc_success` | Percentage of evaluation episodes that successfully completed the task |
| `FPS` | Frames per second recorded by the dataset cameras and control loop |
| `VRAM` | Video memory on your GPU (determines maximum batch size and which models fit) |
| `CUDA` / `HF Hub` | NVIDIA GPU compute backend (`CUDA`) and Hugging Face's cloud model/dataset registry (`HF Hub`) |
| `Rerun` | Interactive visual debugger for plotting synced video, scalars, and 3D robot data |
| `pusht` / `aloha_sim` | Built-in simulation tasks (pushing a T-block / two-arm tabletop manipulation) |
| `Teleop` / `GUI` | **Teleoperation** (human controlling the robot live to record demos) via a graphical interface (`GUI`) |
| `Ablation` / `Baseline` | Your reference run (`baseline`) vs testing **one** isolated change (`ablation`) to prove what helped |
| `Fixed-seed eval` | Using the same random starting conditions across runs so policy comparisons are fair |
| `Checkpoint` | Saved model weights written during training (e.g. `checkpoints/last/pretrained_model`) |

## 5. Next Module

← [[Open X-Embodiment Dataset]]  |  **Next:** [[Gemini Robotics SDK & Frontier VLAs]] — Close the loop with generalist Vision-Language-Action and embodied reasoning models.


---

<!-- [58/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B5 - Robot Learning & VLAs/Gemini Robotics SDK & Frontier VLAs.md -->

# Gemini Robotics SDK & Frontier VLAs

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Understand dual-speed S2/S1 VLAs, log robot episodes in MCAP, and benchmark SmolVLA vs ACT latency*

## 1. Introduction

**Vision-Language-Action (`VLA`)** and **Embodied Reasoning (`ER`)** models connect camera pixels and plain-English instructions directly to continuous robot motor commands. This note explains the dual-speed "think slow, act fast" architecture behind frontier models like Gemini Robotics, `π0`, `OpenVLA`, `SmolVLA`, and `GR00T N1`.

In our **Sim → Humanoid** stack, this is the brain layer that unifies vision, language, and fast motor control:
- **System 2 (`ER VLM`, ~1–5 Hz):** slow high-level spatial planning & common sense.
- **System 1 (`VLA` / Policy, ~20–50+ Hz):** fast, smooth, continuous reactive joint actions.

**Read / clone:**
- [Gemini Robotics SDK (`google-deepmind/gemini-robotics-sdk`)](https://github.com/google-deepmind/gemini-robotics-sdk)
- [Gemini Robotics Models Overview (2.5, ER 2, On-Device 2)](https://deepmind.google/models/gemini-robotics/)
- [OpenVLA (Open 7B VLA)](https://openvla.github.io/) · [Paper (arXiv:2406.09246)](https://arxiv.org/abs/2406.09246)
- [RT-2 Paper (arXiv:2307.15818)](https://arxiv.org/abs/2307.15818)
- [π0 Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164)
- [NVIDIA GR00T N1 Paper (arXiv:2503.14734)](https://arxiv.org/abs/2503.14734)
- [SmolVLA Paper (arXiv:2506.01844)](https://arxiv.org/abs/2506.01844)

## 2. Quickstart — Jump Straight to What We're Building

Clone the official SDK and inspect how episodes, observations, and actions are organized for frontier robotics models:

```bash
git clone --depth 1 https://github.com/google-deepmind/gemini-robotics-sdk.git
cd gemini-robotics-sdk && find examples safari_sdk -maxdepth 3 -not -path '*/.*' 2>/dev/null | sort
```

**Expected output:** Clean listing of `examples/` and `safari_sdk/` wrappers ready for `MCAP` logging (`obs + task + action`) and latency checks.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — VLA Foundations

- [ ] Watch [What Are VLAs?](https://www.youtube.com/watch?v=8dZUOo5xWFw) (`<= 20 min`).
- [ ] Watch [Pi0 Generalist VLA](https://www.youtube.com/watch?v=ejk6-ffDXFw) (`<= 20 min`).
- [ ] Browse [Gemini Robotics Models](https://deepmind.google/models/gemini-robotics/).
- [ ] Sketch the dual-speed (`S2` vs `S1`) diagram from memory.

> **Why it matters:** Understanding the `S2` (think) vs `S1` (act) split and why frontier models moved from discrete tokens to flow matching/diffusion explains how modern robots stay both smart and fast.

---

### Day 2 (~45 min) — Frontier Papers & SDK

- [ ] Watch [How VLA Models Work](https://www.youtube.com/watch?v=fRVtOCbOnJI) (`<= 25 min`).
- [ ] Watch [Exploring VLAs (Pi0.5)](https://www.youtube.com/watch?v=J_M4ctnzYp4) (`<= 20 min`).
- [ ] Explore [gemini-robotics-sdk](https://github.com/google-deepmind/gemini-robotics-sdk) and skim [OpenVLA](https://openvla.github.io/) ([arXiv:2406.09246](https://arxiv.org/abs/2406.09246)), [RT-2](https://arxiv.org/abs/2307.15818), [π0](https://arxiv.org/abs/2410.24164), [GR00T N1](https://arxiv.org/abs/2503.14734), [SmolVLA](https://arxiv.org/abs/2506.01844).
- [ ] Complete **Ex 1**–**Ex 3**.

> **Why it matters:** Seeing how `SDK` wrappers pack observations, task strings, and actions into `MCAP` logs—and measuring backbone latency—prepares you to deploy and debug real VLA loops.

**Try it:**

- [ ] **Ex 1 (Explore `gemini-robotics-sdk`):** Read the repo's `examples/` and `safari_sdk/` layout to see how robot observations, task strings, and actions are wrapped and logged (e.g., `MCAP`, a timestamped replay log format!).

> **Solution (Ex 1):** [[Gemini Robotics SDK & Frontier VLAs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Paper Synthesis Table):** Compare **RT-2**, **OpenVLA**, **π0**, **SmolVLA**, and **GR00T N1** in a 5-row table: *Backbone*, *Action Head (discrete tokens vs diffusion/flow)*, *Data*, and *Control Hz*.

> **Solution (Ex 2):** [[Gemini Robotics SDK & Frontier VLAs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Try SmolVLA in Colab/Sim):** Fine-tune or run inference with **SmolVLA** (designed to fit normal GPUs!) on a LeRobot simulation task and compare latency vs ACT (fast non-VLM baseline).

> **Solution (Ex 3):** [[Gemini Robotics SDK & Frontier VLAs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–25 min/day, Optional Stretch) — Replay, Latency & Mini-VLA from Scratch

- [ ] **Day 3–5:** Log a real or simulated episode into `vla_episode.mcap` and confirm exact `obs + task + action` timestamping.
- [ ] **Day 6–7:** Measure `ACT` vs `SmolVLA` ms/call on your RTX 4060 or Colab T4 and record both numbers next to your **Ex 2** table.
- [ ] **Ex 4 (Mini-VLA from Scratch Capstone):** Combine Stage 3 (`[[Transformers & Attention]]`) with a vision patch encoder and a 7-joint × 256-bin discrete action head (RT-2 / OpenVLA style) in pure PyTorch!

> **Why it matters:** Real robot deployments fail on latency and dropped frames just as often as model accuracy — benchmarking early keeps your control loop honest, and building a tiny VLA end-to-end demystifies every frontier model.

> **Solution (Ex 4 (Mini-VLA from Scratch)):** [[Gemini Robotics SDK & Frontier VLAs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `VLA` | **Vision-Language-Action** model: takes images + text instructions and outputs robot motor actions |
| `ER` | **Embodied Reasoning**: visual-spatial common sense (understanding physics, layout, and multi-step plans) |
| `VLM` | **Vision-Language Model**: AI that understands both images and text (e.g. `PaLI-X`, `PaliGemma`, `SmolVLM-2`) |
| `System 2` (`S2`) vs `System 1` (`S1`) | Slow deliberate high-level planner (~1–5 Hz) paired with a fast reactive motor controller (~20–50+ Hz) |
| `Hz` | Control loop speed in cycles per second (50 Hz = 50 motor commands every second) |
| `Discrete tokens (256 bins)` | Turning continuous joint movements into bucketed text-like token IDs (simple, but slower and coarser) |
| `Flow matching` / `Diffusion` | Iterative generation of smooth continuous action chunks (enables fast, precise 20–50 Hz control) |
| `Async chunk execution` | Running previously predicted actions smoothly while the model computes the next chunk in the background |
| `DiT` | **Diffusion Transformer**: Transformer architecture used for diffusion/flow-matching action generation |
| `SDK` | **Software Development Kit**: pre-built code libraries and examples for wrapping robot data and models |
| `MCAP` | Modern robot log file format storing timestamped messages (`obs + task + action`) for exact replay |
| `JSON` / `jsonschema` | Human-readable structured data format and its schema definition |
| `OXE` | **Open X-Embodiment**: massive dataset (~970k real trajectories) combining many different robot types |
| `DINOv2` / `SigLIP` | Pretrained vision encoders that turn camera images into rich visual feature vectors |
| `ACT` | **Action Chunking with Transformers**: lightweight imitation policy (~5–15 ms/call) used as a speed baseline |
| `4090` / `A100` / `RTX 4060` / `T4` | NVIDIA GPU models ranging from laptop/free-Colab (`4060`/`T4`) to workstation/datacenter (`4090`/`A100`) |
| `torch.cuda.synchronize()` | Forces the GPU to finish queued work before reading the stopwatch so latency benchmarks are accurate |
| `arXiv` | Open-access preprint server hosting research papers (e.g. `2406.09246`) |

## 5. Next Module

← [[LeRobot End-to-End Pipeline]]  |  **Next:** [[Headless RPi 5 ROS 2 Setup]] — Take your software stack off the laptop and onto your headless Raspberry Pi 5.


---

<!-- [59/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B6 - RPi 5 Edge Track/ARM64 Edge Vision Benchmarking.md -->

# ARM64 Edge Vision Benchmarking (RPi 5)

*1-Week Module · Module B6 — RPi 5 Edge Track · Goal: Export, quantize (FP32 → INT8), and benchmark vision models on your Raspberry Pi 5 ARM64 CPU inside a `< 50 ms` reactive budget.*

---

## 1. Introduction

Shrinking neural network numbers (**`FP32` → `FP16`/`INT8` quantization**), exporting models to **`ONNX`**, and timing them on an **`ARM64` CPU** like the Raspberry Pi 5 is core robotics deployment engineering. It tells you how fast your robot can actually react before you put it in the real world.

**How this builds toward Sim → Humanoid:** A policy that runs effortlessly on your laptop GPU can stall an onboard ARM64 computer at 5 Hz—leaving your humanoid blind for 200 ms between frames. Learning how to quantize, profile warmup-excluded `mean`/`p95` latency, and log real numbers builds the edge-deployment habit every physical robot requires.

---

## 2. Quickstart — Jump Straight to What We're Building

At **200 ms**, RPi 5 CPU reacts at **5 Hz** (blind for 0.2 s between frames). Dropping input `640 → 320` + **`INT8`** (8-bit quantized weights) cuts latency to ~35–50 ms (**20–28 Hz**). Here is the 1-line FPS math behind your entire benchmark table:

```python
latencies_ms = [41.2, 39.8, 43.0, 40.5]
print(f"Mean={sum(latencies_ms)/len(latencies_ms):.1f} ms | FPS={1000 / (sum(latencies_ms)/len(latencies_ms)):.1f} Hz")
```

*Expected output:* `Mean=41.1 ms | FPS=24.3 Hz` (inside a `< 50 ms` reactive robotics budget).

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv) · [Ultralytics YOLO Docs](https://docs.ultralytics.com/quickstart)

#### Day 1 (~35 min) — Export, Quantization & OpenCV Baseline

- [ ] Watch [YOLO to ONNX/TRT/CoreML](https://www.youtube.com/watch?v=KGHYU-MKYeE)
- [ ] Watch [Best YOLO Format](https://www.youtube.com/watch?v=QkCsj2SvZc4)
- [ ] Browse [Ultralytics Docs](https://docs.ultralytics.com/quickstart) and [OpenCV](https://github.com/opencv/opencv)
- [ ] Complete **Ex 1** (OpenCV FPS baseline on Pi)

> **Why it matters:** `FP32 → INT8` and `640 → 320` trade a small accuracy drop for a huge memory-bandwidth and latency speedup—measuring an OpenCV baseline first gives you a real-world ceiling on the Pi.

**Try it:**

- [ ] **Ex 1 (Transfer & Run):** Copy a short webcam video from your LOQ to the RPi 5 via `scp` (SSH file copy). Run OpenCV optical flow or ArUco (square tracking marker) detection on the Pi and measure FPS.

> **Solution (Ex 1):** [[ARM64 Edge Vision Benchmarking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~40 min) — ONNX Profiling on ARM64 CPU

- [ ] Watch [TensorRT Optimization Intro](https://www.youtube.com/watch?v=RlOhKCEyLOw) (compare ONNX CPU vs GPU TRT)
- [ ] Complete **Ex 2** (ONNX benchmark table with warmup-excluded `mean`/`p95`, FPS, MB, `vcgencmd measure_temp`)

> **Why it matters:** Recording warmup-excluded `mean`/`p95` latency, model size, and CPU temperature proves your vision pipeline fits a `< 50 ms` robotics budget instead of guessing.

**Try it:**

- [ ] **Ex 2 (Model Benchmark Table):** Benchmark your ONNX nano YOLO model at `imgsz=640`, `imgsz=320`, and `INT8` (8-bit quantized, if supported) on the RPi 5 CPU. Record: *Model Size (MB)*, *Latency (ms)*, *FPS*, and *CPU Temp (°C)*.

> **Solution (Ex 2):** [[ARM64 Edge Vision Benchmarking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~25 min) — Portfolio Write-Up

- [ ] Complete **Ex 3** (add benchmark write-up to your portfolio README)

> **Why it matters:** Clean measured numbers on real ARM64 hardware immediately stand out in robotics portfolios compared to unbenchmarked tutorials.

**Try it:**

- [ ] **Ex 3 (Write It Up):** Add that clean benchmark table to your `robotics-portfolio` GitHub README — hiring managers love real measured numbers!

> **Solution (Ex 3):** [[ARM64 Edge Vision Benchmarking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ARM64` | 64-bit ARM CPU architecture used in Raspberry Pi 5 (`4× Cortex-A76`), phones, and Jetson boards (different from laptop x86_64) |
| `FP32` / `FP16` / `INT8` | Number precision per model weight: 32-bit float (full), 16-bit float (half), or 8-bit integer (tiny & fast, ~3–4× smaller) |
| `Quantization` | Converting weights/math from `FP32` down to `FP16`/`INT8` to cut memory and latency with minimal accuracy loss |
| `ONNX` / `onnxruntime` | Open cross-platform model format (`ONNX`) and its fast CPU inference engine (`onnxruntime`) |
| `TRT` / `TensorRT` / `CoreML` | Vendor-optimized inference engines for NVIDIA GPUs (`TensorRT`) and Apple chips (`CoreML`) |
| `YOLO` / `yolo11n` | **You Only Look Once** fast object detector; `n` ("nano") is the smallest model built for edge CPUs |
| `imgsz=640` vs `320` | Input image width/height in pixels (`320×320` has 4× fewer pixels than `640×640`, so inference is ~3–4× faster) |
| `FPS` / `Hz` | **Frames Per Second** (or loop cycles per second `Hz`); `FPS = 1000 / latency_ms` |
| `mean` / `p95` latency | Average run time vs **95th percentile** (95% of frames finish faster than `p95`; catches rare slow spikes) |
| `Warmup` | A few untimed throwaway runs before measuring so one-time setup overhead doesn't skew timing |
| `ArUco` / `Optical flow` | Printable square fiducial markers for fast pose tracking (`ArUco`) and pixel-motion tracking between frames (`optical flow`) |
| `OpenCV` (`cv2`) | Standard open-source computer vision library for video, markers, and image processing |
| `scp` | **Secure Copy**: command to copy files between your laptop and Pi over SSH |
| `vcgencmd measure_temp` | Raspberry Pi command printing live CPU temperature in °C (to check for thermal throttling) |
| `intra_op_num_threads=4` | Tells `onnxruntime` to use all 4 CPU cores of the Raspberry Pi 5 |
| `QUInt8` | Unsigned 8-bit integer quantization type used by `quantize_dynamic` |

---

## 5. Next Module

← [[Distributed LOQ-to-RPi5 Bridge]]  |  **Next:** [[Real-Time Telemetry & Logging]] — Stream live system health, video, and black-box bags back to your desk.


---

<!-- [60/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module B - Real Robotics/B6 - RPi 5 Edge Track/Real-Time Telemetry & Logging.md -->

# Real-Time Telemetry & Logging (Rerun / Foxglove / MCAP)

*1-Week Module · Module B6 — RPi 5 Edge Track · Goal: Stream live system health from a headless RPi 5 to Foxglove/Rerun and record structured `MCAP` black-box bags for post-run debugging.*

---

## 1. Introduction

Instead of squinting at scrolling terminal text over SSH, real robotics teams stream structured **`MCAP` / ROS 2 bags / `Rerun` logs** from headless onboard computers to a live visual dashboard. Think of it as your robot's black-box flight data recorder: log timestamps, joint targets vs actuals, battery/temp, and camera frames so crashes are **replayed once** instead of reproduced 20 times.

**How this builds toward Sim → Humanoid:** When a real humanoid stumbles, you cannot just pause physics and print variables. Having `foxglove_bridge` live telemetry and crash-resilient `MCAP` replay wired up early lets you diagnose every real-world joint spike, thermal throttle, or latency glitch cleanly in seconds.

---

## 2. Quickstart — Jump Straight to What We're Building

Stream a live sine wave from your headless RPi 5 straight into a Rerun viewer on your LOQ in 7 lines of Python (`pip install rerun-sdk`):

```python
import math, time, rerun as rr
rr.init("rpi5_live", spawn=False)
rr.serve_grpc(grpc_port=9876)
for k in range(200):
    rr.set_time_sequence("step", k)
    rr.log("signal/sin", rr.Scalars(math.sin(0.1 * k)))
    time.sleep(0.05)
```

*Expected output:* Run `rerun rerun+http://<RPI5_IP>:9876/proxy` on your LOQ to watch the live plot stream at 20 Hz over LAN.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Foxglove](https://foxglove.dev/) · [Rerun](https://rerun.io/)

#### Day 1 (~35 min) — Foxglove Live Dashboard

- [ ] Watch [Foxglove 5-Min Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg)
- [ ] Watch [Monitor Robots from Web](https://www.youtube.com/watch?v=S0dwRNwI050)
- [ ] Browse [Foxglove](https://foxglove.dev/)
- [ ] Complete **Ex 1** (live remote stream from headless RPi 5 to LOQ)

> **Why it matters:** Streaming `foxglove_bridge` on `:8765` gives you live health gauges from a headless Pi—and knowing why `MCAP` beats older SQLite bags avoids broken logs on sudden power loss.

**Try it:**

- [ ] **Ex 1 (Live Remote Stream):** Run `foxglove_bridge` (or Rerun gRPC stream) on your headless **RPi 5** and connect your **LOQ** desktop viewer over LAN!

> **Solution (Ex 1):** [[Real-Time Telemetry & Logging — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~30 min) — Live System Health Gauges

- [ ] Complete **Ex 2** (`1 Hz` CPU, RAM, temperature & Wi-Fi latency gauges live on LOQ)

> **Why it matters:** Plotting onboard temperature, RAM, and network ping right next to controller error catches thermal throttling or Wi-Fi dropouts immediately during a test run.

**Try it:**

- [ ] **Ex 2 (System Health Topic):** Publish RPi 5 CPU usage, RAM, temperature, and Wi-Fi latency every 1 second (`1 Hz`) and plot live dashboard gauges in Foxglove.

> **Solution (Ex 2):** [[Real-Time Telemetry & Logging — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~35 min) — Rerun & MCAP Black-Box Replay

- [ ] Watch [Rerun Intro](https://www.youtube.com/watch?v=kzafl642qqs)
- [ ] Browse [Rerun Docs](https://rerun.io/) (gRPC & `.rrd`)
- [ ] Complete **Ex 3** (replay peak-error frame beside `/joint_cmd`)

> **Why it matters:** Recording your Stage 2 bridge into `MCAP` and querying exact timestamps in Python turns debugging into repeatable evidence rather than guesswork.

**Try it:**

- [ ] **Ex 3 (Record & Replay):** Record a 60-second session from your Stage 2 bridge (`LOQ ↔ RPi 5`) into an `MCAP`/bag file and inspect the exact frame where disturbance recovery peaked.

> **Solution (Ex 3):** [[Real-Time Telemetry & Logging — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Telemetry` | Live robot health and sensor data streamed from the onboard computer to your laptop |
| `MCAP` | Modern fast binary log file format (replaces older SQLite `.db3` bags) for timestamped robot replay |
| `ROS 2 bag` | Recording of live ROS 2 topics to disk so you can play back or inspect a run offline |
| `Foxglove` | Desktop/web robotics visualization dashboard for plots, gauges, 3D views, and MCAP replay |
| `foxglove_bridge` | ROS 2 node exposing topics over a WebSocket server (default port `:8765`) for live viewing |
| `WebSocket` (`ws://...:8765`) | Live two-way network connection streaming robot messages to Foxglove over LAN |
| `Rerun` / `.rrd` | Visual debugger for synced scalars, images, and 3D logs; `.rrd` is its saved recording format |
| `gRPC` (`:9876`) | Fast binary streaming protocol Rerun uses to send live plots from RPi 5 to your laptop |
| `SQLite` | Older database storage backend for ROS 2 bags (slower and less portable than `MCAP`) |
| `ROS_DOMAIN_ID` | Numeric channel (e.g. `42`) isolating ROS 2 traffic on your LAN |
| `Hz` | Update frequency in messages per second (`1 Hz` = once per second) |
| `psutil` | Python library reading live CPU usage % and RAM usage % |
| `vcgencmd measure_temp` | Raspberry Pi command reading live CPU temperature in °C |
| `ping_ms` | One-shot network round-trip latency from the Pi to your LOQ in milliseconds |
| `JSON` / `DiagnosticArray` | Text key-value format (`JSON`) vs ROS 2's typed numeric health message (`diagnostic_msgs/DiagnosticArray`) |
| `log_time_ns` | Exact nanosecond timestamp recorded when each message entered the MCAP bag |
| `theta` (`\|theta\|`) / `rad` | Pole tilt angle in radians (`0 rad` = perfectly upright) |

---

## 5. Next Module

← [[ARM64 Edge Vision Benchmarking]]  |  **Next:** [[Circuits & Electronics Fundamentals]] — Start preparing the hardware layer you'll build once funds arrive.


---

<!-- [61/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C2 - Mechanical CAD & Humanoid/Kinematic Design & Fusion 360.md -->

# Kinematic Design & Fusion 360

*1-Week Module · Module C2 — Mechanical CAD & Humanoid · Goal: Design a parametric, clash-free 6:1 3D-printable planetary gearbox with FDM clearances and verified contact ratio.*

---

## 1. Introduction

This module teaches parametric CAD sketching, degrees of freedom, and how to design a 3D-printable 6:1 planetary gearbox with proper clearances, smooth tooth contact, and low leg-tip backlash.

3D-printed planetary/cycloidal reducers convert cheap high-RPM BLDC (brushless DC) motors into high-torque hip/knee joints — the approach used by **Berkeley Humanoid Lite**.

**How this builds toward Sim → Humanoid:** A humanoid's actuators are only as good as the gearboxes wrapped around them. Learning parametric sketching, tooth-count spacing rules, and backlash-to-leg-tip math lets you iterate entire joints in CAD for ₹0 before printing a single gram of filament.

---

## 2. Quickstart — Jump Straight to What We're Building

Verify a 3-planet `6:1` planetary gearset (`Zs=18, Zp=36, Zr=90`) passes concentricity, spacing, and no-collision rules in 5 lines of Python:

```python
import math
Zs, Zp, Zr, P, m = 18, 36, 90, 3, 1.0
print(f"Ratio={1 + Zr/Zs:.1f}:1 | Concentric={Zr == Zs + 2*Zp} | IntSpacing={(Zs + Zr) % P == 0}")
print(f"NoCollision={(Zp + 2) < (Zs + Zp)*math.sin(math.pi/P)} | CenterDist a={m*(Zs+Zp)/2:.1f} mm")
```

*Expected output:* `Ratio=6.0:1 | Concentric=True | IntSpacing=True` and `NoCollision=True | CenterDist a=27.0 mm`.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Fusion 360 Tutorial Playlist (from your canvas!)](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk) · [Applied Kinematic Analysis](../../Mechanical%20&%20CAD%20Modelling/) *(reference folder)*

#### Day 1 (~45 min) — Parametric Sketching

- [ ] Complete Lessons 1–5 *(≤45 min)* of [Fusion 360 Playlist](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk).
- [ ] *Focus:* constrained sketches, **Parameters Table** (`m` module, `Zs`, `Zp`, `Zr` teeth, `clearance = 0.2 mm`), extrude/revolve/fillets.
- [ ] *Done:* black (fully locked) sketches rebuild cleanly for `clearance = 0.2 → 0.15 mm`.

> **Why it matters:** Changing a single clearance variable instead of redrawing ten sketches saves hours when tuning 3D-printed tolerances.

#### Day 2 (~45 min) — Assemblies & DOF

- [ ] Watch [Modern Robotics Ch. 2.2: DOF](https://www.youtube.com/watch?v=PCeP30q795g) + [Onshape Robot Arm Assembly](https://www.youtube.com/watch?v=BM-IX82N-C0).
- [ ] *Focus:* Grübler's formula (DOF counter), master layout sketches, revolute joints & gear motion links.
- [ ] *Done:* **Ex 1** 6:1 planetary (`Zs=18, Zp=36, Zr=90`) with `0.2 mm` FDM clearances.

> **Why it matters:** Getting tooth ratios and spacing math right up front guarantees your 3 planets actually mesh and fit without colliding.

**Try it:**

- [ ] **Ex 1 (Design a 6:1 Planetary Stage):** Model a sun gear, 3 planets, and ring gear in Onshape or Fusion 360 with `0.2 mm` 3D-print tolerance clearances (gaps so printed teeth spin freely).

> **Solution (Ex 1):** [[Kinematic Design & Fusion 360 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~35 min) — Verification & Backlash

- [ ] Follow the motion-study/interference workflow in [Fusion 360 Playlist](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk).
- [ ] *Focus:* contact ratio (`CR > 1.2` smooth handoff), undercut (`Z_min ≥ 18` at `20°`), dual-bearing span.
- [ ] *Done:* **Ex 2** animates clash-free + `0.35 m` leg-tip play calculated.

> **Why it matters:** Even `0.2°` of gearbox slop turns into millimeters of wobbly foot position at the end of a long humanoid leg.

**Try it:**

- [ ] **Ex 2 (Check Backlash):** Animate the gear mate and verify gear tooth contact ratios (`CR`, tooth-pair overlap) and shaft bearing spacing.

> **Solution (Ex 2):** [[Kinematic Design & Fusion 360 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `CAD` | Computer-Aided Design — 3D modeling software (Fusion 360 / Onshape) |
| `Parametric sketching` | Linking dimensions to named variables so one edit rebuilds the whole part |
| `Black sketches` | Fully constrained CAD sketches with zero loose, drifting lines |
| `Planetary gearbox` | Compact reducer with a center **Sun**, orbiting **Planets**, outer **Ring**, & **Carrier** output |
| `Cycloidal gearbox` | Cam-based multi-tooth reducer with low slop used in Berkeley Humanoid Lite |
| `DOF` | Degrees of Freedom — number of independent ways a mechanism can move |
| `Grübler's formula` | Equation counting a mechanism's DOF from its links and joints |
| `Revolute joint` | Simple hinge joint allowing rotation around one axis |
| `m` (module) | Tooth size metric (`pitch diameter = m × teeth`, in `mm`) |
| `Z_s, Z_p, Z_r` (`T`) | Number of teeth (`T`) on Sun, Planet, and Ring gears |
| `d_s, d_p, d_r` | Pitch circle diameters of Sun, Planet, and Ring gears (`mm`) |
| `P` | Number of orbiting planet gears (here `P = 3`) |
| `N` | Gear reduction ratio (`N = 1 + Z_r / Z_s = 6:1`) |
| `α` (pressure angle) | Angle at which mating teeth push on each other (standard `20°`) |
| `∈ ℤ` | Must be a whole integer (so planets fit evenly around the ring) |
| `a` | Center-to-center shaft distance between Sun and Planet (`mm`) |
| `Undercut` (`Z_min ≥ 18`) | Weak, scooped-out tooth roots caused by too few teeth on a gear |
| `FDM` (`clearance`) | Fused Deposition Modeling (3D printing); gap added so plastic parts don't fuse |
| `OD` / `Press-fit` / `Slip-fit` | Outer Diameter; force-in tight bearing pocket vs snug slide-in fit |
| `Addendum` (`1.0m`) | Tooth height sticking out above its pitch circle |
| `r_a`, `r_b` | Outer tip radius (`addendum`) and involute base circle radius |
| `CR` (contact ratio) | Average number of tooth pairs touching at once (`> 1.2` = smooth transfer) |
| `c`, `b_t`, `Δθ` | Clearance gap (`mm`), tangential backlash (`mm`), and angular wiggle (`°` or `rad`) |
| `Double-shear` | Supporting a pin at *both* ends (front + back plates) so it resists bending |
| `Span / overhang` | Bearing spacing divided by unsupported stick-out (`≥ 2:1` keeps shafts stiff) |

---

## 5. Next Module

← [[Sensor Fusion & Embedded Control]]  |  **Next:** [[Strength & Materials for Robots]] — Check structural stiffness, weight, and print direction before fabricating parts.


---

<!-- [62/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C2 - Mechanical CAD & Humanoid/Strength & Materials for Robots.md -->

# Strength & Materials for Robots

*1-Week Module · Module C2 — Mechanical CAD & Humanoid · Goal: Run fast hand calculations for leg bending stress, stiffness-to-weight, and FDM layer orientation before printing or machining parts.*

---

## 1. Introduction

This module teaches why cross-section shape, material stiffness, and 3D-print layer direction decide whether a robot limb stays rigid and light — or bends and snaps on its first landing impact.

Doubling beam thickness gives **$2^3 = 8\times$** bending stiffness ($I = bh^3/12$, cross-section shape stiffness) at `2×` mass — hence **hollow tubes, I-beams, and ribbed pockets**.

**How this builds toward Sim → Humanoid:** Simulation assumes rigid links unless you tell it otherwise. Calculating real safety factors (`SF ≥ 2–3`) and tip deflection keeps your humanoid's legs light enough for dynamic walking yet stiff enough not to buckle on impact.

---

## 2. Quickstart — Jump Straight to What We're Building

Compare a `30 cm` hollow aluminum tube (`OD 25, ID 21 mm`) against a solid PETG rod (`OD 25 mm`) under a `150 N` foot impact in 6 lines of Python:

```python
import math
L, F = 0.30, 150.0
for name, E, Do, Di in [("Hollow Al", 69e9, 0.025, 0.021), ("Solid PETG", 2.1e9, 0.025, 0.0)]:
    I = math.pi / 64 * (Do**4 - Di**4)
    tip_mm = (F * L**3) / (3 * E * I) * 1000
    print(f"{name:10s} | tip deflection = {tip_mm:.2f} mm")
```

*Expected output:* `Hollow Al  | tip deflection = 2.03 mm` vs `Solid PETG | tip deflection = 33.53 mm` (`16.5×` stiffer!).

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** *Strength of Materials* (Ugural) & *Materials Science & Engineering* (Callister)

#### Day 1 (~40 min) — Axial Stress & SF

- [ ] Watch Jeff Hanson [Lec 1: Intro to Solids](https://www.youtube.com/watch?v=Y8tXHk3irqE) + [Lec 2: Normal Stress](https://www.youtube.com/watch?v=_muJSo9l18A).
- [ ] *Focus:* FBDs (free-body diagrams), $\sigma = P/A$, yield vs ultimate, `SF ≥ 2.0–3.0` impact factor (safety factor).
- [ ] *Done:* compute `σ` & `SF` for a bolt ear + stress-concentration notes.

> **Why it matters:** A safety factor of `≥ 2–3` handles sudden landings and shocks that static weight math completely ignores.

#### Day 2 (~45 min) — Beam Bending

- [ ] Watch [Lec 28: Bending & Shear-Moment](https://www.youtube.com/watch?v=fN5np4KzIBE) + Ugural bending chapter.
- [ ] *Focus:* $M=FL$, $\sigma=Mc/I$, $I=\frac{\pi}{64}(D_o^4-D_i^4)$, $\delta=\frac{FL^3}{3EI}$ (tip bend).
- [ ] *Done:* solve **Ex 1** (hollow Al vs solid PETG, same OD & same mass).

> **Why it matters:** Running a 2-minute hand calculation shows why plastic legs flex wildly while thin aluminum tubes stay rock solid and lighter.

**Try it:**

- [ ] **Ex 1 (Knee Bending Check):** Calculate bending stress ($\sigma$) on a 30 cm hollow aluminum tube vs solid PETG (tough 3D-printed plastic) rod supporting a 150 N impact load at the foot.

> **Solution (Ex 1):** [[Strength & Materials for Robots — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~35 min) — Combined Load & FDM

- [ ] Watch [Lec 45: Combined Loading](https://www.youtube.com/watch?v=AR5QCtCSQ14) + Callister anisotropy (direction-dependent strength) notes.
- [ ] *Focus:* bending+shear+torsion at bosses, ~2× weaker Z-layer bonds.
- [ ] *Done:* **Ex 2** slicer orientation rule for any bracket.

> **Why it matters:** Rotating a 3D-printed bracket 90° on the print bed can double its real-world strength for free.

**Try it:**

- [ ] **Ex 2 (Print Direction Rule):** For a 3D-printed robot bracket, explain which axis must lie flat on the print bed so layer lines don't shear apart under tensile (pulling) load!

> **Solution (Ex 2):** [[Strength & Materials for Robots — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `FBD` | Free-Body Diagram — sketch isolating one part with all forces/torques drawn on it |
| `σ = P/A` (`σ = F/A`) | Stress — internal force divided by cross-section area (`MPa` = `N/mm²`) |
| `σ_max` / `σ_y` | Peak stress in the part; yield stress where it permanently bends (vs ultimate = snaps) |
| `SF` / `FOS` (`σ_y / σ`) | Factor of Safety — how many times stronger than the load (`≥ 2–3` for impacts) |
| `M = FL` | Bending moment — force (`F`) times lever arm distance (`L`), in `N·m` |
| `c` (`D_o / 2`) | Distance from the beam's center neutral axis to its outer stressed edge |
| `I` | Second moment of area — shape stiffness (`bh³/12` rectangle; `π/64 (D_o⁴ - D_i⁴)` tube) |
| `D_o`, `D_i`, `OD`, `ID`, `t` | Outer diameter, inner diameter, and wall thickness of a hollow tube |
| `E` | Young's modulus — material stiffness (`GPa`: Al `69 GPa` is ~33× stiffer than PETG `2.1 GPa`) |
| `δ` / `δ_tip` (`FL³/3EI`) | Sideways tip deflection of a cantilever beam under load (`mm`) |
| `ρ` (rho) | Material density (`kg/m³`; aluminum `2700` vs PETG `1270`) |
| `A` | Cross-sectional area carrying the load (`mm²`) |
| `EI / m` | Specific bending stiffness — stiffness per unit weight (wins dynamic legs) |
| `6061-T6 Al` | Standard strong, lightweight aluminum alloy for robot frames |
| `PETG` | Tough, easy-to-print 3D-printer plastic (much flexier than metal/CF) |
| `CF` | Carbon Fiber — super-stiff, featherweight composite tubes or reinforced nylon |
| `FDM` / `Anisotropy` | 3D printing; having uneven strength (strong along `X–Y`, weaker across `Z`) |
| `Z-layer bonds` / `Delaminate` | Glue-like bond between stacked print layers that peels apart under tension |
| `Perimeters` | Solid outer shell walls of a print (add far more stiffness than interior infill) |
| `Fillet` (`R`) | Rounded inside corner spreading stress instead of cracking at a sharp notch |
| `Heat-set insert` | Brass threaded nut melted into plastic so bolts squeeze layers tightly together |
| `Cantilever` | Beam clamped at one end and pushed at the free tip (like a leg hitting ground) |
| `Shear` / `Torsion` | Slicing load sliding across a face / twisting load spinning a shaft |

---

## 5. Next Module

← [[Kinematic Design & Fusion 360]]  |  **Next:** [[SO-ARM100 & SO-101 Build]] — Put everything together on a safe, low-cost desktop arm first.


---

<!-- [63/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/AI & PyTorch/Transformers & Attention.md -->

# Transformers & Attention

*1-Week Module · Module A (AI & PyTorch) · Goal: Code causal self-attention and train a Tiny GPT decoder block on your RTX 4060*

## 1. Introduction

**RT-2**, **OpenVLA**, **ACT**, **π0**, and **Gemini Robotics** are all Transformers attending over **camera patches + language + joint states**:

$$\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right) V$$

An action **Query** (what the robot asks for) matches a red-block **Key** (labels describing each token) and reads its 3D location **Value** (the payload carried forward). Building this block from scratch prepares you directly for Stage 4 of the **Sim → Humanoid** progression (`ACT` / `SmolVLA` manipulation policies).

> **Build Your Own LLM / VLA (Stage 3 of 6):** Here you build your own decoder-only **Tiny GPT**. Later in `[[Gemini Robotics SDK & Frontier VLAs]]` you bolt vision patches + a 256-bin action head onto this exact Transformer block to make a **Mini-VLA from scratch**.

**Read / clone:** [Hugging Face NLP / LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1) · [LLMs From Scratch](../../Foundations/Module%20B/LLMs/LLMS%20from%20scratch.md)

## 2. Quickstart — Jump Straight to What We're Building

Run scaled dot-product causal self-attention in 5 lines of PyTorch:

```python
import math, torch, torch.nn.functional as F
Q = K = V = torch.randn(1, 4, 8)
mask = torch.triu(torch.ones(4, 4, dtype=torch.bool), 1)
w = F.softmax((Q @ K.transpose(-2, -1) / math.sqrt(8)).masked_fill(mask, float("-inf")), dim=-1)
print("row sums:", w.sum(-1).tolist(), "| out shape:", tuple((w @ V).shape))
```

**Expected output:** `row sums: [[1.0, 1.0, 1.0, 1.0]] | out shape: (1, 4, 8)`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Attention Intuition

- [ ] Watch [3B1B — DL Ch. 5: Transformers (27m)](https://www.youtube.com/watch?v=wjZofJX0v4M) + [DL Ch. 6: Attention Step-by-Step](https://www.youtube.com/watch?v=eMlx5fFNoYc) *(short primer: [3B1B — LLMs Explained Briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs))* + Ch. 1 of [HF LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 8 — Attention** (*"How DeepSeek rewrote the transformer"*, p. 269; Code p. 288, Ex p. 290).
- [ ] Focus on `Q/K/V`, the `-inf` causal mask (no peeking ahead), and $1/\sqrt{d_k}$ scaling.
- [ ] Complete **Ex 1 & Ex 3** and confirm every attention row sums to `1.0`.

> **Why it matters:** Attention lets a policy dynamically link a word like "red block" to the exact camera patch showing it.

**Try it:**

- [ ] **Ex 1 (Attention in 20 Lines):** Implement single-head **and** causal (no future peeking) self-attention in pure PyTorch without `nn.MultiheadAttention`. Print the attention weight matrix and verify rows sum to `1.0`.

> **Solution (Ex 1):** [[Transformers & Attention — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Why Scale by √dk?):** Multiply two random Gaussian vectors of dimension `d = 1, 64, 512, 4096`. Observe how variance grows as `d`, pushing `softmax` (score-to-probability function) into flat saturated regions unless divided by $\sqrt{d}$!

> **Solution (Ex 3):** [[Transformers & Attention — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~55 min) — Tiny GPT (Part 1)

- [ ] Watch **Part 1 (0:00–0:55)** of [Karpathy — Build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) *(bigram baseline + self-attention trick)*.
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 7 — Mechanistic Interpretability** (*"The dark matter of AI"*, p. 245; Ex p. 265).
- [ ] Optional deeper intuition: [3B1B — DL Ch. 7: How Might LLMs Store Facts](https://www.youtube.com/watch?v=9-Jl0dxWQs8) · [Welch Labs — The Most Complex Model We Actually Understand](https://www.youtube.com/watch?v=D8GOeCFFby4).
- [ ] Focus on residual connections `x + block(ln(x))`, pre-LN (`LayerNorm` before each sub-layer), and positional embeddings (token order info).

> **Why it matters:** The same 30-line decoder block powers LLMs and modern autoregressive robot action models.

### Day 3 (~55 min) — Tiny GPT (Part 2) & Training

- [ ] Watch **Part 2 (0:55–1:50)** of [Karpathy — Build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) *(multi-head attention, feed-forward, residual blocks)*.
- [ ] Run **Ex 2** to train Tiny GPT on your RTX 4060.

> **Why it matters:** Watching loss fall from `~4.2` to `~1.6` proves your multi-head causal Transformer actually learns sequence structure.

**Try it:**

- [ ] **Ex 2 (Build Tiny GPT):** Follow Karpathy's GPT walkthrough and train a character-level Transformer on a small text file on your RTX 4060.

> **Solution (Ex 2 (Compact Runnable Tiny GPT Starter)):** [[Transformers & Attention — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~35 min) — Tokenization & Systems

- [ ] Watch the first 25m of [GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) + bookmark [Intro to LLMs (`<= 55m` slice)](https://www.youtube.com/watch?v=zjkBMFhNj_g), [Deep Dive into LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI), & [Reproduce GPT-2](https://www.youtube.com/watch?v=l8pRSuU81PU) *(split into `<= 55m` parts if watched later)*.
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 6 — Neural Scaling Laws** (*"AI can't cross this line and we don't know why"*, p. 217; Ex p. 239).
- [ ] Compare binned action tokens (`RT-2`/`OpenVLA`, discrete buckets) vs continuous action tokens (`ACT`/`π0`, smooth floats).
- [ ] Write a 2-sentence VLA tokenization summary *(you'll plug this directly into the **Mini-VLA from Scratch** capstone in [[Gemini Robotics SDK & Frontier VLAs]])*.

> **Why it matters:** How you turn continuous joint angles into tokens decides whether a robot moves crisply or jitterily.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Q` / `K` / `V` | Query (what I'm looking for), Key (what I offer), Value (info to copy) |
| `d_k` / `1/√d_k` | Key vector size / scaling factor that stops dot products from getting too huge |
| `softmax` | Turns raw match scores into probabilities that sum to `1.0` |
| `Kᵀ` | Transposed `K` matrix so `Q @ Kᵀ` computes all pairwise match scores |
| `Causal mask` (`-inf`) | Blocks tokens from peeking into the future (`-inf` becomes `0` after softmax) |
| `B, T, D, H` | Batch size, sequence length (time tokens), model width, attention heads |
| `V` (vocab) / `stoi` | Number of unique tokens / string-to-integer lookup table |
| `Pre-LN` / `LayerNorm` | Normalizing inputs *before* attention/MLP to keep training stable |
| `Residual` | Skip connection `x + block(x)` that gives gradients a clean highway |
| `Positional embedding` | Learned tag telling the model where each token sits in sequence order |
| `AdamW` / `GELU` | Standard Transformer optimizer / smooth nonlinear activation |
| `RT-2` / `OpenVLA` / `ACT` / `π0` | Modern robot Transformer & VLA (vision-language-action) policy families |

## 5. Next Module

← [[CNNs & Visual Features]]  |  **Next:** [[Diffusion, Flow Matching & GenAI]] — Handle multimodal robot actions where averaging ruins the motion.


---

<!-- [64/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/AI & PyTorch/Diffusion, Flow Matching & GenAI.md -->

# Diffusion & Flow Matching (For Robot Policies!)

*1-Week Module · Module A (AI & PyTorch) · Goal: Beat MSE mean-collapse by sampling multimodal robot actions with flow matching*

## 1. Introduction

A robot can dodge a pole **left (`-1`)** or **right (`+1`)** — both are valid. Plain **MSE** (Mean Squared Error) averages them to **`0`** and crashes straight into the pole. **Diffusion Policy** and **π0 (Flow Matching)** learn the full distribution so they sample cleanly onto **either `-1` OR `+1`**. This module unlocks the action-head math used in Stage 4 of the **Sim → Humanoid** progression (`aloha_sim` + `lerobot` manipulation policies).

**Read / clone:** [Diffusion Policy (Columbia — Paper & Code)](https://diffusion-policy.cs.columbia.edu/) · [π0: Flow Matching VLA Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164) · [Diffusion Policy Paper (arXiv:2303.04137)](https://arxiv.org/abs/2303.04137)

## 2. Quickstart — Jump Straight to What We're Building

See the core straight-line flow-matching interpolation between noise `z` and target action `x1` in 4 lines:

```python
import torch
z, x1, t = torch.randn(4, 1), torch.tensor([[-1.0], [1.0], [-1.0], [1.0]]), torch.tensor([[0.0], [0.5], [0.8], [1.0]])
xt, v_star = (1.0 - t) * z + t * x1, x1 - z
print("t=0..1 xt:", xt.squeeze().round(decimals=2).tolist(), "| v*:", v_star.squeeze().round(decimals=2).tolist())
```

**Expected output:** `xt` smoothly travels from pure noise at `t=0` to exact `-1.0`/`+1.0` actions at `t=1` along constant velocity `v*`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Score Fields & Denoising

- [ ] Watch [Physics Behind Diffusion](https://www.youtube.com/watch?v=R0uMcXsfo2o) + [DDPM Animated](https://www.youtube.com/watch?v=EhndHhIvWWw).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 9 — Video and Image Generation** (*"AI videos are brownian motion backwards"*, p. 295; Code p. 334, Ex p. 345).
- [ ] Compare MSE mean-collapse (averaging conflicting choices) against denoising vector fields (arrows steering noise back to real actions).
- [ ] Run **Ex 1** and confirm MSE outputs `~0.0`.

> **Why it matters:** Human demonstrations are messy and multimodal — averaging two good trajectories often produces a bad one.

**Try it:**

- [ ] **Ex 1 (Multimodal Failure Demo):** Create a 1D dataset where half the targets are `-1` and half are `+1` for input `x=0`. Train a tiny MSE MLP (Mean Squared Error multilayer perceptron) and watch it stubbornly output `0`.

> **Solution (Ex 1):** [[Diffusion, Flow Matching & GenAI — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — DDPM & Flow Matching

- [ ] Watch [Diffusion Math](https://www.youtube.com/watch?v=HoKDTa5jHvg) ($\epsilon_\theta$, noise predictor; `<= 45m` slice) + skim [Score-Based From Scratch](https://www.youtube.com/watch?v=B4oHJpEJBAA) + [π0 Paper](https://arxiv.org/abs/2410.24164).
- [ ] Focus on the straight linear path $x_t = (1-t)z + t x_{\text{data}}$ and velocity target $v^* = x_{\text{data}} - z$.
- [ ] Run **Ex 2** so 500 generated samples split cleanly into `-1` and `+1`.

> **Why it matters:** Flow matching turns hard multi-step denoising into straight paths, making real-time robot control much faster.

**Try it:**

- [ ] **Ex 2 (1D Toy DDPM / Flow Matching):** Train a tiny 3-layer network to reverse Gaussian noise (or learn a velocity field $v_\theta(x_t, t)$ from noise to data) on the exact same `{-1, +1}` dataset (or 2D spiral). Plot 500 generated samples — verify both modes survive!

> **Solution (Ex 2 (Clean 1D Flow Matching in 25 Lines!)):** [[Diffusion, Flow Matching & GenAI — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~30 min) — Robot Action Policies & VLAs

- [ ] Watch [VLA Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM) + skim figures in [Diffusion Policy](https://diffusion-policy.cs.columbia.edu/) ([arXiv:2303.04137](https://arxiv.org/abs/2303.04137)).
- [ ] Focus on action chunking (predicting e.g. 16 future steps at once) + 5–10 denoising steps for 50–100 Hz control.
- [ ] Check done: you're ready for [[ROS 2 Jazzy Core]].

> **Why it matters:** Chunking actions keeps motions smooth while fast denoising lets a heavy model command real hardware at high rates.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MSE` | Mean Squared Error: average squared gap (collapses two modes into their average) |
| `Multimodal` | A task with more than one valid answer (e.g., dodge left OR right) |
| `E[Y]` | Expected value (the average of all valid answers) |
| `DDPM` | Denoising Diffusion Probabilistic Model (generates data by removing noise step by step) |
| `ε_θ` | Neural net (`θ` = weights) trained to predict added noise `ε` |
| `Flow matching` | Learns a straight velocity path pushing random noise toward real data |
| `x_t` / `z` / `x_data` | Point at time `t` / starting Gaussian noise / real target sample |
| `v_θ` / `v*` | Predicted velocity field / target straight-line velocity (`x_data - z`) |
| `t` / `dt` | Progress time from `0` (noise) to `1` (data) / small step size per update |
| `SiLU` | Smooth activation (`x * sigmoid(x)`) common in diffusion & flow nets |
| `VLA` / `π0` | Vision-Language-Action model / Physical Intelligence's flow-matching VLA |
| `Action chunking` / `Hz` | Predicting a block of future actions at once / control updates per second |

## 5. Next Module

← [[Transformers & Attention]]  |  **Next:** [[ROS 2 Jazzy Core]] — Jump straight into the live robotics middleware running on Linux.


---

<!-- [65/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C2 - Mechanical CAD & Humanoid/SO-ARM100 & SO-101 Build.md -->

# SO-ARM100 & SO-101 (`TheRobotStudio/SO-ARM100`)

*1-Week Module · Module C2 — Mechanical CAD & Humanoid · Goal: Assemble, calibrate, record 50 demos, and deploy your first real-world `ACT` policy on a ~$120 desktop robot arm.*

---

## 1. Introduction

This module covers your recommended first real-world robot arm build (~$120) — walking through assembly, servo ID setup, calibration, 50-demo recording, and deploying an AI policy (`ACT` / `SmolVLA`) via `lerobot`.

> **Recommended FIRST Real-Hardware Build (~$120).** X post #06 — plugs straight into **`lerobot`**, **`mujoco_playground`**, and **`robotics-antigravity-plugin`**.

A desk-bolted arm **never falls and shatters \$500 of legs** while debugging policies. Master calibration, teleop (live hand-steering), 50-demo recording, and ACT/SmolVLA (vision-language-action) deployment on **SO-101** first.

**How this builds toward Sim → Humanoid:** SO-101 lets you close the entire real-world robotics loop—hardware bring-up → teleop dataset → training → rollout evaluation—for ~$120 on a desk before scaling those exact same habits to a full bipedal humanoid.

---

## 2. Quickstart — Jump Straight to What We're Building

Once your two USB arms are plugged in, this 3-command sequence finds the ports, calibrates both arms, and starts live leader → follower teleoperation:

```bash
lerobot-find-port
lerobot-calibrate --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower
lerobot-teleoperate --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower \
  --teleop.type=so101_leader --teleop.port=/dev/ttyACM1 --teleop.id=my_so101_leader
```

*Expected output:* The motorized follower arm mirrors your hand-guided leader arm smoothly with zero buzzing, jumps, or inverted joints.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [SO-ARM100 / SO-101 (`TheRobotStudio/SO-ARM100`)](https://github.com/TheRobotStudio/SO-ARM100) · [LeRobot SO-101 Setup Guide](https://huggingface.co/docs/lerobot/en/so101)

#### Day 1 (~45 min) — Hardware & Tolerances

- [ ] Watch [SO-101 Assembly](https://www.youtube.com/watch?v=mFnJjWp-K-A) + inspect BOM/STLs (parts list & 3D print files) in [`TheRobotStudio/SO-ARM100`](https://github.com/TheRobotStudio/SO-ARM100).
- [ ] *Focus:* Feetech `STS3215` daisy-chaining, leader vs follower ratios, strain relief.
- [ ] *Done:* map all 6 servo IDs & PSU (power supply) differences.

> **Why it matters:** Assigning the wrong servo ID or plugging in the wrong power supply can twist joints into hard stops on power-up.

#### Day 2 (~40 min) — Calibration & Teleop

- [ ] Read [LeRobot SO-101 Guide](https://huggingface.co/docs/lerobot/en/so101) + watch [No-Code LeRobot + SO-101](https://www.youtube.com/watch?v=7tGT8hqRSAo).
- [ ] *Focus:* `lerobot-find-port`/`setup-motors`/`calibrate` JSONs under `~/.cache/huggingface/lerobot/calibration/`.
- [ ] *Done:* **Ex 1** commands staged; ready to fix `chmod 666`, `--robot.id`, mirrored joints.

> **Why it matters:** Clean calibration ensures the follower mirrors your exact hand angles with zero buzzing or inverted joints.

**Try it:**

- [ ] **Ex 1 (Print/Order + Calibrate):** Assemble leader (hand controller) + follower (motorized) arms and calibrate zero positions/limits in LeRobot.

> **Solution (Ex 1):** [[SO-ARM100 & SO-101 Build — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~50 min) — Record → ACT → Deploy

- [ ] Watch [SO-101 + LeRobot + ACT + SmolVLA](https://www.youtube.com/watch?v=Q4p03s60MQQ).
- [ ] *Focus:* matching camera names/res, FPS (frames per second) cadence report, ACT chunks vs `aloha_sim`.
- [ ] *Done:* **Ex 2** command sheet & 20-trial eval protocol ready.

> **Why it matters:** Mismatched camera names or low frame rates are the #1 reason trained policies work in simulation yet fumble on the real desk.

**Try it:**

- [ ] **Ex 2 (First Real Policy):** Record 50 demos picking up a cube, train **ACT** (Action Chunking with Transformers) on your LOQ/Colab, deploy, measure real success rate, and compare vs your Stage 4 `aloha_sim` results!

> **Solution (Ex 2):** [[SO-ARM100 & SO-101 Build — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `SO-ARM100` / `SO-101` | Open-source ~$120 3D-printed desk robot arm (leader + follower pair) |
| `Leader` / `Follower` | Hand-guided controller arm (leader) that teaches the motorized arm (follower) |
| `lerobot` | Hugging Face open-source library for recording demos, training, & running robot AI |
| `ACT` | Action Chunking with Transformers — policy predicting smooth multi-step motions |
| `SmolVLA` / `VLA` | Compact Vision-Language-Action model turning camera frames + text into motor moves |
| `Teleop` | Teleoperation — steering the robot live with your hand to collect training demos |
| `STS3215` | Feetech smart serial bus servo used in SO-101 joints |
| `Daisy-chaining` | Plugging servos end-to-end along one shared cable instead of individual wires |
| `ID` / `Baudrate` | Unique joint address (`1–6`) and serial data speed |
| `PSU` | Power Supply Unit (leader and follower use different voltage/current supplies) |
| `BOM` / `STL` | Bill of Materials (parts list) / 3D-printable mesh files |
| `Strain relief` | Clamping cables so tugs don't snap fragile servo plugs |
| `/dev/ttyACM0` | Linux USB-serial device file representing one plugged-in arm |
| `chmod 666` / `dialout` | Quick vs permanent Linux permission allowing access to USB-serial ports |
| `FPS` (`Hz`) | Frames Per Second (camera rate; `≥28 Hz` prevents choppy policies) |
| `JSON` | Simple text file saving each arm's calibrated zero angle and limits |
| `cuda` | NVIDIA GPU acceleration mode for fast model training |
| `Checkpoint` | Saved trained model snapshot (`last` = final training step) |
| `aloha_sim` | Simulated two-arm manipulation benchmark from Stage 4 |
| `Backlash` | Tiny gear slop causing slight play when changing direction |
| `LOQ` / `Colab` | Your local laptop GPU / Google Colab cloud GPU |

---

## 5. Next Module

← [[Strength & Materials for Robots]]  |  **Next:** [[Humanoid From Scratch Blueprint]] — Scale your proven pipeline into the full bipedal humanoid blueprint.


---

<!-- [66/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module C - Hardware & Humanoid/C2 - Mechanical CAD & Humanoid/Humanoid From Scratch Blueprint.md -->

# Humanoid From Scratch Blueprint

*1-Week Module · Module C2 — Mechanical CAD & Humanoid · Goal: Dissect the open-source Berkeley Humanoid Lite BOM and lock in strict sim-to-real safety gates before ordering a single frame part.*

---

## 1. Introduction

This module maps the staged path from free simulation studies to a real bipedal humanoid — dissecting the open-source **Berkeley Humanoid Lite** parts list and setting strict sim-to-real safety gates before you buy a single frame piece.

> **Endgame Milestone** — combine Modules A + B + C into a real bipedal humanoid once funded.

**Step-by-Step Build Path:**
1. **Free Today:** Study `berkeley-humanoid-lite` CAD/URDF/MJCF (3D blueprint & simulator robot files) & train a walking policy in **MuJoCo / Isaac Lab**.
2. **Milestone 1 (~$120):** Build **SO-101** → master servos, calibration, 50 demos & `lerobot` VLA (vision-language-action) deployment.
3. **Milestone 2 (~$300–$500):** Build a **3-DOF BLDC leg** (3-joint brushless leg) on a vertical rail/boom (**SimpleFOC**) → jump/squat safely.
4. **Milestone 3 (Full Budget):** Full biped (**Berkeley Humanoid Lite** BOM or custom) running sim-to-real RL + VLM/VLA.

**How this builds toward Sim → Humanoid:** This is the capstone blueprint tying together every layer of Modules A, B, and C—from math, MuJoCo RL, and ROS 2 edge compute to FOC BLDC actuators, CAN bus, and lightweight mechanical design.

---

## 2. Quickstart — Jump Straight to What We're Building

Check the bent-leg gravity torque for a `16 kg` humanoid (`0.15 m` lever arm) in 3 lines of Python:

```python
mass_kg, g, arm_m = 16.0, 9.81, 0.15
tau_1leg = mass_kg * g * arm_m
print(f"1-leg hold = {tau_1leg:.1f} Nm | 2-leg squat = {tau_1leg/2:.1f} Nm per leg")
```

*Expected output:* `1-leg hold = 23.5 Nm | 2-leg squat = 11.8 Nm per leg` (keeping `6512` walking torque at `~30%` of peak).

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Berkeley Humanoid Lite (`HybridRobotics/berkeley-humanoid-lite`)](https://github.com/hybridrobotics/berkeley-humanoid-lite) *(sub-$5k, 3D-printed gearboxes)* · [Assets (Onshape → URDF/MJCF/USD)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets) · [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie) *(Unitree G1)*

#### Day 1 (~45 min) — Whole-Body & Sim-to-Real

- [ ] Watch [MIT 6.832 Lec 1](https://www.youtube.com/watch?v=VeEqtTgDXFc) + [RL Backflip Sim-to-Real](https://www.youtube.com/watch?v=cWSTqbt5dyg).
- [ ] *Focus:* underactuated hybrid contact dynamics, domain randomization (testing across randomized physics).
- [ ] *Done:* list **Ex 2** randomization ranges & pass/fail gates.

> **Why it matters:** Debugging a fall in simulation costs zero dollars; discovering a bad center of mass or weak knee after buying 22 motors is brutal.

**Try it:**

- [ ] **Ex 2 (Sim-First Design Rule):** Never order a single frame part until your *exact* CAD/URDF (3D blueprint / simulator) model walks stably across uneven ground inside **MuJoCo / Isaac Lab** with randomized mass & pushes!

> **Solution (Ex 2):** [[Humanoid From Scratch Blueprint — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — Actuator Electronics

- [ ] Watch architecture/power sections *(≤45 min)* of [FOC on STM32](https://www.youtube.com/watch?v=AmS22zwl2EA) + skim [Phil's Lab #65 STM32 PCB](https://www.youtube.com/watch?v=aVUqaB0IMh4).
- [ ] *Focus:* 2-cable (power + CAN) daisy-chained BLDC + FOC + encoder + CAN joint module.
- [ ] *Done:* verify every electronics row in **Ex 1**'s BOM (parts list).

> **Why it matters:** Clean 2-cable daisy-chaining keeps a 22-joint humanoid from turning into an unmaintainable rat's nest of wires.

**Try it:**

- [ ] **Ex 1 (Dissect the BOM):** Clone `berkeley-humanoid-lite` and list its motor KV (RPM per volt speed constant), gearbox ratio, IMU (motion sensor), and onboard compute board — *why* did UC Berkeley pick each part?

> **Solution (Ex 1):** [[Humanoid From Scratch Blueprint — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~45 min) — Dissect Humanoid

- [ ] Clone [`berkeley-humanoid-lite`](https://github.com/hybridrobotics/berkeley-humanoid-lite) & [`Berkeley-Humanoid-Lite-Assets`](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets).
- [ ] Compare hip/ankle mass vs Unitree G1 in [`mujoco_menagerie`](https://github.com/google-deepmind/mujoco_menagerie).
- [ ] *Focus:* `16 kg`, `0.8 m`, 22 DoFs (`10× 6512` legs, `12× 5010` arms), cycloidal stiffness, 200 mm³ FDM (3D-printed) parts.
- [ ] *Done:* **Ex 1** BOM table + bent-leg gravity torque check.

> **Why it matters:** Studying a proven sub-$5k open-source design reveals where you can save money with 3D prints and where you must spend on real hardware.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `DOF` / `DoF` | Degrees of Freedom — number of independently controlled joints |
| `CAD` | Computer-Aided Design — 3D mechanical blueprint (e.g. Onshape) |
| `URDF` / `MJCF` / `USD` | Standard 3D robot description formats (ROS / MuJoCo / Isaac Sim) |
| `MuJoCo` / `Isaac Lab` | Physics simulators letting you train and crash-test walking robots for free |
| `RL` / `PPO` | Reinforcement Learning; Proximal Policy Optimization (common walking-AI algorithm) |
| `VLM` / `VLA` | Vision-Language Model / Vision-Language-Action model (maps sight + text to motion) |
| `Sim-to-real` | Training in a physics simulator and transferring that brain onto physical hardware |
| `Domain randomization` | Randomly varying mass, grip, lag, and pushes in sim so real hardware stays stable |
| `Underactuated hybrid contact` | Fewer motors than free motions, plus feet suddenly hitting/leaving the floor |
| `BLDC` / `FOC` | Brushless DC motor / Field-Oriented Control (smooth torque math) |
| `KV` | Motor speed constant (`RPM per volt`); lower `KV` = more torque per amp |
| `BOM` | Bill of Materials — complete parts list with quantities and prices |
| `FDM` / `PLA` / `STL` | 3D printing (fused filament); common rigid plastic; 3D mesh file format |
| `Cycloidal gearbox` | Compact multi-tooth 3D-printable reducer with low slop and strong shock resistance |
| `Backlash` (`rad`) | Tiny wiggle/slop inside a gearbox when reversing direction |
| `AS5600` | 12-bit magnetic rotary angle encoder (`0.088°` steps, non-contact) |
| `B-G431B-ESC1` | Ready-made STM32G4 motor driver board with FOC + CAN support |
| `IMU` (`BNO085`) | Inertial Measurement Unit with built-in 3D quaternion orientation fusion |
| `CAN 2.0` (`1 Mbps`) | Noise-proof twisted-pair robot network linking joints with 2 signal wires |
| `EMI` | Electromagnetic Interference — electrical noise created by switching motors |
| `6S LiPo` (`Wh`, `C-rate`) | 6-cell lithium-polymer battery (`22.2 V` nom); energy in watt-hours; burst-current rating |
| `CoM` | Center of Mass — average balance point of the whole robot |
| `μ` | Surface friction coefficient (`0.4` slippery tile → `1.2` grippy rubber) |
| `Kp / Kd` | Joint proportional (stiffness) and derivative (damping) control gains |
| `p99` | 99th percentile — worst typical peak load, excluding rare 1% glitches |
| `τ = m · g · r` | Gravity torque (`mass × 9.81 m/s² × horizontal lever arm`) |
| `I²R` | Heat power wasted inside motor wire resistance |
| `SO-101` / `lerobot` | Affordable starter desktop robot arm + Hugging Face robot-learning library |

---

## 5. Next Module

← [[SO-ARM100 & SO-101 Build]]  |  **Loop back:** [[02. Capstone Progression (Sim to Humanoid)]] — Return to your portfolio roadmap and track every milestone live.


---

<!-- [67/68] Google Deepmind Robotics Roadmap/lab-notebook/TEMPLATE.md -->

# Experiment Lab Notebook Entry

*Copy this file for each experiment (15 min/day).*

```markdown
Question:
Prediction (and why):
Setup (commit, config, seed):
Result (plot or video):
Was I wrong? Where?
Next question:
```

## Quick Checklist Before Logging
- [ ] Did I predict first before running?
- [ ] Did I change only **one** variable?
- [ ] For RL/ML runs, did I use **3+ random seeds** and record the spread?
- [ ] Did I break it on purpose (latency, noise, wrong mass, or low friction)?


---

<!-- [68/68] Google Deepmind Robotics Roadmap/Robotics Roadmap/Module A - Foundations/AI & PyTorch/JAX (jit, grad, vmap).md -->

# JAX (`jit`, `grad`, `vmap`) — Phase 3

*Phase 3 · Weeks 7–8 (June–August 2027) · Goal: Rewrite your pendulum simulator in JAX and batch 1,000 environments on GPU with `vmap`.*

## 1. Introduction

In **Phase 3**, you transition from a single CPU pendulum to **thousands of parallel physics simulations** running together. JAX lets you write plain NumPy-style math and transform it with three pure functions: **`jit`** (compile fast XLA code), **`grad`** (automatic differentiation), and **`vmap`** (vectorize automatically across a batch dimension).

*Note:* **MuJoCo Playground 1.0** uses **PyTorch + RSL-RL** (whereas 0.2 used JAX) — follow the current quickstart, and use this module to master JAX's functional mental model for fast simulation, `MJX`, and research papers.

**Read / clone:** [JAX Documentation](https://docs.jax.dev/) · [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground) · [playground.mujoco.org](https://playground.mujoco.org/)

## 2. Quickstart — Jump Straight to What We're Building

Batch 1,000 pendulum steps at once using `jax.jit` + `jax.vmap` in 6 lines:

```python
import jax, jax.numpy as jnp

def step(state, u, dt=0.02, g=9.81, L=1.0):
    th, thd = state
    thd_next = thd + (-(g / L) * jnp.sin(th) + u) * dt
    return jnp.array([th + thd_next * dt, thd_next])

batch_step = jax.jit(jax.vmap(step, in_axes=(0, 0)))
states = jnp.zeros((1000, 2))
print(batch_step(states, jnp.ones(1000)).shape)  # (1000, 2)
```

## 3. Milestones (Phase 3 · Weeks 7–8)

### Week 7 — `jit` & `grad`

- [ ] Read the [JAX Quickstart & Sharp Bits](https://docs.jax.dev/en/latest/quickstart.html) (why functions must be pure — no in-place array edits).
- [ ] **Ex 1:** Differentiate a 1-step pendulum rollout with `jax.grad` and verify it matches finite differences.
- [ ] **Break it on purpose:** Put a Python `print()` or in-place mutation inside a `@jax.jit` function and observe what happens.

### Week 8 — `vmap` & Parallel Rollouts

- [ ] **Ex 2:** Rewrite your Phase 2 pendulum simulator in JAX and benchmark 1 env vs 1,024 batched envs with `jax.vmap` + `jax.lax.scan`.
- [ ] Compare speed against your NumPy loop and record the result in your lab notebook.
- [ ] **Gate:** 3-seed check running cleanly with `jax.random.PRNGKey`, documented with speed plot.

## 4. Key Terms Used

| Term | Plain-English meaning |
|---|---|
| `jax.jit` | Compiles a pure Python function into fast fused machine/GPU code (XLA) |
| `jax.grad` | Computes exact derivative of a scalar-output function automatically |
| `jax.vmap` | Automatically vectorizes a single-example function over a batch axis |
| `jax.lax.scan` | Fast compiled loop for stepping physics over time without Python overhead |
| `PRNGKey` | Explicit random seed state required for reproducible parallel JAX runs |
| `Purity` | No hidden global state or in-place mutations inside traced functions |

## 5. Next Module

← [[Backprop & Neural Nets (micrograd)]]  |  **Next:** [[MuJoCo Playground]] — Run Unitree G1 walking with Playground 1.0 (PyTorch + RSL-RL).
