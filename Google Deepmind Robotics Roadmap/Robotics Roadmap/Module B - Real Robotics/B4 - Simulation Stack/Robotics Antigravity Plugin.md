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

> **Solution (Solution — Ex 1):** [[Robotics Antigravity Plugin — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — Verified Tabletop Scene

- [ ] Read 1 simulation/manipulation guide on [Physical AI Hub](https://physicalaihub.in/learn.html) and inspect your `MJCF` line by line.
- [ ] Focus on `assert`-based physics checks (lift height, goal xy error).
- [ ] Done when **Ex 2** drops the cube `< 2 cm` from the goal and prints `PASS`.

> **Why it matters:** A single `assert` turns "looks okay" into an automated pass/fail test — the exact foundation behind reliable agent-assisted robotics engineering.

**Try it:**

- [ ] **Ex 2 (Sim-Only Workflow):** Try a simulation-only task (e.g., build a pick-and-place tabletop MuJoCo scene and test a **waypoint controller**, moving through step-by-step target spots) and inspect the generated `MJCF` & controller code to understand *why* it works — never treat agent output as a black box!

> **Solution (Solution — Ex 2):** [[Robotics Antigravity Plugin — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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
