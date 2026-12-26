# C# & Simulation Loop (Unity — Lean Intuition Track)

You chose Sebastian Lague's Unity route to build strong **3D simulation fundamentals** — good call. The exact concepts you learn here (`FixedUpdate`, local vs world space, `Transform`, `Rigidbody`, quaternions) transfer straight into **MuJoCo**, **Isaac Sim**, and **ROS 2 TF2**.

> **Scope guard:** Don't get stuck on UI/game-design polish (`Kitchen Chaos`). Grab the simulation intuition, then start running MuJoCo in parallel!

### `Update()` vs `FixedUpdate()`

- `Update()` runs **once per rendered frame** (might be 60 Hz, might stutter to 25 Hz). If you put physics here, your robot falls slower on a laggy laptop!
- `FixedUpdate()` runs at a **constant physics tick** (e.g., 50 Hz / `dt = 0.02 s`). Every physics engine (`MuJoCo`, `Isaac Sim`, `ros2_control`) separates **physics tick** from **render tick** for this exact reason.

**Read / clone:** [Sebastian Lague — YouTube Channel](https://www.youtube.com/c/SebastianLague/videos) · [A* Pathfinding Series (E01)](https://www.youtube.com/watch?v=-L-WgKMFuhE)

### Daily milestones

- [ ] **Day 1 (~35 min) — C# Basics for Simulation:** Watch the classes, structs, and methods chapters of [Code Monkey — Learn C# Beginner FREE Tutorial Course](https://www.youtube.com/watch?v=pReR6Z9rK-o) (skip basic loops/variables if you already know Python or C).
	- **Learn specifically:** `MonoBehaviour` lifecycle hooks, value types (`Vector3`, `Quaternion`) vs reference types (`Transform`, `GameObject`), and clean event callbacks.
	- **Done when:** You can write a tiny C# script that logs a child object's world and local positions on key press (**Ex 1**).
- [ ] **Day 2 (~45 min) — Unity Loop & Physics Bodies:** Watch the Transform/Rigidbody/`FixedUpdate` sections of [Code Monkey — Learn Unity Beginner/Intermediate Complete Course](https://www.youtube.com/watch?v=AmGSEH7QcDg) (skip Kitchen Chaos UI/polish!) and skim 1 visualizer clip on [Sebastian Lague — Videos](https://www.youtube.com/c/SebastianLague/videos).
	- **Learn specifically:** Why `FixedUpdate` runs on a fixed physics accumulator (`Time.fixedDeltaTime = 0.02s`), why `localPosition` vs `position` is identical to parent→child frames in TF2, and why putting physics inside `Update` breaks determinism.
	- **Done when:** **Ex 2 and Ex 3** are complete and you're ready to jump into **A* Pathfinding** or **MuJoCo**.

### Try it

- [ ] **Ex 1 (Local vs World Vectors):** Spawn a parent cube (robot torso) and child cube (arm). Rotate the parent 45° and log both `child.position` (world) and `child.localPosition` (torso frame) — that's literally **TF2** in ROS 2!

> [!check]- Solution — Ex 1
> Attach this script to the **child cube** (placed at `(1, 0, 0)` relative to the parent cube at origin):
> ```csharp
> using UnityEngine;
>
> public class FrameLogger : MonoBehaviour
> {
>     void Start()
>     {
>         transform.parent.rotation = Quaternion.Euler(0f, 45f, 0f); // rotate torso 45° around Y
>         Debug.Log($"localPosition (torso frame): {transform.localPosition}");
>         Debug.Log($"position      (world frame): {transform.position}");
>     }
> }
> ```
> **Expected Unity Console output:**
> - `localPosition (torso frame): (1.00, 0.00, 0.00)` — *unchanged*, because it's attached to the torso!
> - `position      (world frame): (0.71, 0.00, -0.71)` — rotated by $R_y(45^\circ) = [\cos 45^\circ, 0, -\sin 45^\circ]$ (Unity uses a left-handed Y-up frame!).
> Exact ROS 2 TF2 analogy: `lookup_transform("world", "arm")` gives `position`, while the static joint URDF offset gives `localPosition`.

- [ ] **Ex 2 (Break Physics):** Apply a spring force inside `Update()` vs `FixedUpdate()` while varying `Application.targetFrameRate` between 15 and 120 FPS. Observe the instability in `Update()`.

> [!check]- Solution — Ex 2
> ```csharp
> using UnityEngine;
>
> [RequireComponent(typeof(Rigidbody))]
> public class SpringBreakDemo : MonoBehaviour
> {
>     public bool useFixedUpdate = false;  // toggle false vs true!
>     public float stiffness = 80f;
>     public float damping = 1.5f;
>     public int targetFps = 15;           // test 15 vs 120
>     private Rigidbody rb;
>
>     void Awake()
>     {
>         QualitySettings.vSyncCount = 0;
>         Application.targetFrameRate = targetFps;
>         rb = GetComponent<Rigidbody>();
>     }
>
>     void ApplySpring()
>     {
>         Vector3 force = -stiffness * transform.position - damping * rb.linearVelocity;
>         rb.AddForce(force);
>     }
>
>     void Update()      { if (!useFixedUpdate) ApplySpring(); }
>     void FixedUpdate() { if (useFixedUpdate)  ApplySpring(); }
> }
> ```
> **What happens:**
> - **`useFixedUpdate = false` (`Update()`):** At **15 FPS**, the spring force is applied only 15×/sec (with huge frame jumps), causing sluggish/explosive oscillation; at **120 FPS**, it's applied 120×/sec — **8× stiffer behavior for the exact same code!**
> - **`useFixedUpdate = true` (`FixedUpdate()`):** Identical trajectory at both 15 FPS and 120 FPS because Unity steps physics at a constant 50 Hz (`dt = 0.02 s`). (In older Unity versions, use `rb.velocity` instead of `rb.linearVelocity`.)

- [ ] **Ex 3 (Transition Bridge):** Map 5 Unity concepts to their robotics equivalents: `Transform` → TF frame / `mjBody`, `Rigidbody` → link inertia, `ConfigurableJoint` → MJCF joint, `Raycast` → LiDAR beam, `FixedUpdate` → `mj_step`.

> [!check]- Solution — Ex 3 (Complete Robotics Translation Table)
> | Unity Concept | ROS 2 / URDF | MuJoCo (MJCF / Python) | What It Actually Represents |
> |---|---|---|---|
> | `Transform` | TF2 frame (`geometry_msgs/TransformStamped`) | `<body pos="..." quat="...">` (`mjBody`) | 3D pose (position + quaternion) relative to parent frame |
> | `Rigidbody` | `<inertial>` (`mass`, `origin`, `ixx..izz`) | `<inertial mass="..." diaginertia="...">` | Mass, center of mass & rotational inertia tensor |
> | `ConfigurableJoint` | `<joint type="revolute\|prismatic">` | `<joint type="hinge\|slide" axis="...">` | Kinematic constraint, limits, axis & joint damping |
> | `Physics.Raycast` | `sensor_msgs/LaserScan` / LiDAR beam | `mj_ray` / `<rangefinder>` sensor | Distance-to-first-surface collision query |
> | `FixedUpdate()` | `ros2_control` fixed-rate loop (`update()`) | `mujoco.mj_step(model, data)` | Deterministic fixed-`dt` physics integration tick |

---

← [[Statistics & ML Math (ISLP)]]  |  **Next:** [[A-Star Pathfinding & Grids (Sebastian Lague)]] — Apply grid representations to collision-free path planning with A*.
