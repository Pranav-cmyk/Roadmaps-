# C# & Simulation Loop (Unity — Lean Intuition Track)

You chose Sebastian Lague's Unity route to build strong **3D simulation fundamentals** — good call. The exact concepts you learn here (`FixedUpdate`, local vs world space, `Transform`, `Rigidbody`, quaternions) transfer straight into **MuJoCo**, **Isaac Sim**, and **ROS 2 TF2**.

> **Scope guard:** Don't get stuck on UI/game-design polish (`Kitchen Chaos`). Grab the simulation intuition, then start running MuJoCo in parallel!

### `Update()` vs `FixedUpdate()`

- `Update()` runs **once per rendered frame** (might be 60 Hz, might stutter to 25 Hz). If you put physics here, your robot falls slower on a laggy laptop!
- `FixedUpdate()` runs at a **constant physics tick** (e.g., 50 Hz / `dt = 0.02 s`). Every physics engine (`MuJoCo`, `Isaac Sim`, `ros2_control`) separates **physics tick** from **render tick** for this exact reason.

**Read / clone:** [Sebastian Lague — YouTube Channel](https://www.youtube.com/c/SebastianLague/videos) · [A* Pathfinding Series (E01)](https://www.youtube.com/watch?v=-L-WgKMFuhE)

### Watch & learn

1. **Structured C# Crash Course:** Follow [Code Monkey — Learn C# Beginner FREE Tutorial Course](https://www.youtube.com/watch?v=pReR6Z9rK-o) (skip straight to classes/events if you already know Python/C).
2. **Unity Simulation Loop:** Build along with [Code Monkey — Learn Unity Beginner/Intermediate Complete Course](https://www.youtube.com/watch?v=AmGSEH7QcDg) to master `Update()` vs `FixedUpdate()`, `Transform`, and physics bodies.
3. **Algorithm Inspiration:** Browse [Sebastian Lague — Videos](https://www.youtube.com/c/SebastianLague/videos) to see clean C# simulation visualizers in action.

### Try it

- [ ] **Ex 1 (Local vs World Vectors):** Spawn a parent cube (robot torso) and child cube (arm). Rotate the parent 45° and log both `child.position` (world) and `child.localPosition` (torso frame) — that's literally **TF2** in ROS 2!
- [ ] **Ex 2 (Break Physics):** Apply a spring force inside `Update()` vs `FixedUpdate()` while varying `Application.targetFrameRate` between 15 and 120 FPS. Observe the instability in `Update()`.
- [ ] **Ex 3 (Transition Bridge):** Map 5 Unity concepts to their robotics equivalents: `Transform` → TF frame / `mjBody`, `Rigidbody` → link inertia, `ConfigurableJoint` → MJCF joint, `Raycast` → LiDAR beam, `FixedUpdate` → `mj_step`.

---

← [[Statistics & ML Math (ISLP)]]  |  **Next:** [[A-Star Pathfinding & Grids (Sebastian Lague)]] — Apply grid representations to collision-free path planning with A*.
