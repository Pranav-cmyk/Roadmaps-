# C# & Simulation Loop (Unity — Lean Intuition Track)

Unity concepts (`FixedUpdate`, local vs world space, `Transform`, `Rigidbody`, quaternions) map straight to **MuJoCo**, **Isaac Sim**, and **ROS 2 TF2**.

> **Scope guard:** Skip UI/game-design polish (`Kitchen Chaos`); run MuJoCo in parallel.

### `Update()` vs `FixedUpdate()`

- `Update()` runs per **render frame** (variable FPS → inconsistent physics).
- `FixedUpdate()` runs at a **constant tick** (e.g., 50 Hz, `dt = 0.02 s`) — same separation used in MuJoCo, Isaac Sim, and `ros2_control`.

**Read / clone:** [Sebastian Lague — YouTube Channel](https://www.youtube.com/c/SebastianLague/videos) · [A* Pathfinding Series (E01)](https://www.youtube.com/watch?v=-L-WgKMFuhE)

### Daily milestones

- [ ] **Day 1 (~35 min) — C# for Sim:** Classes, structs, methods in [Code Monkey — C# Course](https://www.youtube.com/watch?v=pReR6Z9rK-o). *Focus:* `MonoBehaviour`, value types (`Vector3`, `Quaternion`) vs ref types (`Transform`, `GameObject`). *Done:* **Ex 1** logs world & local positions.
- [ ] **Day 2 (~45 min) — Unity Loop & Physics:** Transform/`Rigidbody`/`FixedUpdate` in [Code Monkey — Unity Course](https://www.youtube.com/watch?v=AmGSEH7QcDg) + 1 clip on [Sebastian Lague](https://www.youtube.com/c/SebastianLague/videos). *Focus:* fixed physics accumulator (`0.02s`), `localPosition` vs `position` (TF2). *Done:* **Ex 2–3** complete; ready for A* or MuJoCo.

### Try it

- [ ] **Ex 1 (Local vs World Vectors):** Spawn a parent cube (robot torso) and child cube (arm). Rotate the parent 45° and log both `child.position` (world) and `child.localPosition` (torso frame) — that's literally **TF2** in ROS 2!

> [!check]- Solution — Ex 1
> Attach to child cube placed at `(1, 0, 0)` under parent at origin:
> ```csharp
> using UnityEngine;
> public class FrameLogger : MonoBehaviour
> {
>     void Start()
>     {
>         transform.parent.rotation = Quaternion.Euler(0f, 45f, 0f);
>         Debug.Log($"localPosition (torso frame): {transform.localPosition}");
>         Debug.Log($"position      (world frame): {transform.position}");
>     }
> }
> ```
> Output: `localPosition = (1.00, 0.00, 0.00)` (unchanged) · `position = (0.71, 0.00, -0.71)` (left-handed Y-up; matches TF2 `lookup_transform("world", "arm")`).

- [ ] **Ex 2 (Break Physics):** Apply a spring force inside `Update()` vs `FixedUpdate()` while varying `Application.targetFrameRate` between 15 and 120 FPS. Observe the instability in `Update()`.

> [!check]- Solution — Ex 2
> ```csharp
> using UnityEngine;
> [RequireComponent(typeof(Rigidbody))]
> public class SpringBreakDemo : MonoBehaviour
> {
>     public bool useFixedUpdate = false;
>     public float stiffness = 80f, damping = 1.5f;
>     public int targetFps = 15;
>     private Rigidbody rb;
>     void Awake()
>     {
>         QualitySettings.vSyncCount = 0;
>         Application.targetFrameRate = targetFps;
>         rb = GetComponent<Rigidbody>();
>     }
>     void ApplySpring() => rb.AddForce(-stiffness * transform.position - damping * rb.linearVelocity);
>     void Update()      { if (!useFixedUpdate) ApplySpring(); }
>     void FixedUpdate() { if (useFixedUpdate)  ApplySpring(); }
> }
> ```
> `Update()` makes the spring 8× stiffer at 120 FPS vs 15 FPS; `FixedUpdate()` stays identical at 50 Hz. *(Older Unity: `rb.velocity`.)*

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
