# Modern Robotics + Robotics Toolbox Hub (Ch. 2–13)

> **Daily loop (~40–50 min/day):** Watch 1 short *Modern Robotics* video → run the matching `robotics-toolbox-python` (`RTB`) snippet → complete 1 tiny exercise → check the folded solution. Zero abstract math stranded on paper.

### One-Time Setup (Pick Local or Browser)

```bash
# On your Lenovo LOQ (Python >= 3.11)
pip install roboticstoolbox-python[swift] matplotlib
```

- **Zero-install browser option:** Open the [RTB GitHub README](https://github.com/petercorke/robotics-toolbox-python) → click **JupyterLite** (runs in browser via WebAssembly).
- **Optional analytic IK extra:** `pip install roboticstoolbox-python[ik]` (adds SymPy).
- **Lecture hub:** [Northwestern *Modern Robotics* Video & Book Resources](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) · **Code docs:** [RTB Documentation](https://petercorke.github.io/robotics-toolbox-python/) · **Companion notebooks:** [Differential Kinematics Tutorial (`jhavl/dkt`)](https://github.com/jhavl/dkt)

### Complete Ch. 2–13 ↔ `RTB` Map (15 Days Total)

| Part | MR Chapters | Core Idea (Intuition) | `robotics-toolbox-python` Pairing | Daily Note |
|---|---|---|---|---|
| **Part 1** (Days 1–4) | **Ch. 2–4** | C-space, DOF, rigid motions `SO(3)/SE(3)`, twists & PoE FK | `SO3`, `SE3`, `UnitQuaternion`, `Twist3`, `ET`/`Robot`, `Panda().fkine()`, `Puma560().twists()`, `plot()` | [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] |
| **Part 2** (Days 5–8) | **Ch. 5–7** | Jacobians, `τ = JᵀF`, singularities, IK & closed chains | `jacob0()`, `jacobe()`, `manipulability()`, `ik_LM()`, `ikine_LM()`, `ikine_a()`, 4-bar loop closure | [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]] |
| **Part 3** (Days 9–11) | **Ch. 8–9** | Dynamics `M(q)q̈ + Cq̇ + g = τ` & smooth trajectories | `Puma560.inertia()`, `gravload()`, `coriolis()`, `rne()`, `jtraj()`, `ctraj()` | [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)]] |
| **Part 4** (Days 12–15) | **Ch. 10–13** | Planning, control, grasping closure & wheeled robots | `BinaryOccupancyGrid`, `PRMPlanner`, `RRTPlanner`, `p_servo()`, `gravload` PD, `Bicycle`/`DiffSteer`/`EKF` | [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)]] |

### Quick Mental Model

```
Ch. 2–4: Where is the hand?         (FK: q → T)
Ch. 5–7: How fast / how hard?       (J: q̇ → V, τ = JᵀF, IK: T → q)
Ch. 8–9: What torques move it?      (Dynamics + smooth paths)
Ch. 10–13: Plan, control, grasp, drive
```

### Verified Chapter Quick Links

- **Ch. 2–3:** [Foundations](https://modernrobotics.northwestern.edu/nu-gm-book-resource/foundations-of-robot-motion/) · [2.4 Constraints](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-4-configuration-and-velocity-constraints/) · [2.5 Workspace](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-5-task-space-and-workspace/) · [Ch. 3 Rigid-Body Motions](https://modernrobotics.northwestern.edu/nu-gm-book-resource/introduction-to-rigid-body-motions/) · [3.3.2 Twists](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-3-2-twists-part-1-of-2/)
- **Ch. 4–7:** [Ch. 4 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-4-autoplay/) · [Ch. 5 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-5-autoplay/) · [Ch. 6 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-6-autoplay/) · [Ch. 7 Closed Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/kinematics-of-closed-chains/)
- **Ch. 8–9:** [Ch. 8 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) · [Ch. 9 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/)
- **Ch. 10–13:** [Ch. 10 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-10-autoplay/) · [11.1 Control Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-1-control-system-overview/) · [12.1.7 Form Closure](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-7-form-closure/) · [13.1 Wheeled Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-1-wheeled-mobile-robots/)

### First-Day Sanity Check

- [ ] Run the 6-line hello-world below and verify both `SE3` and `Panda` load cleanly.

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

---

← [[Linear Algebra & 3D Transforms]] · [[Rerun, Foxglove & MoveIt 2]]  |  **Next:** [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] → [[PID, LQR & State-Space Control]]
