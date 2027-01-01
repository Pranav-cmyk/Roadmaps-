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

> [!check]- Solution — Sanity Check
> ```python
> import roboticstoolbox as rtb
> from spatialmath import SE3
> panda = rtb.models.Panda()
> T = panda.fkine(panda.qr)
> print("Panda qr pose:\n", T)
> print("Position (m):", T.t.round(4))
> ```
> **Expected:** prints a 4×4 `SE3` matrix with position `[0.484, 0.0, 0.4126]` m (roughly half a meter in front of the base).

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
