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

> [!check]- Solution — Ex 1
> Attach to child cube placed at `(1, 0, 0)` under parent at origin:
> ```csharp
> using UnityEngine;
> public class FrameLogger : MonoBehaviour
> {
>     void Start()
>     {
>         transform.parent.rotation = Quaternion.Euler(0f, 45f, 0f);  // rotate torso 45° around Y
>         Debug.Log($"localPosition (torso frame): {transform.localPosition}");
>         Debug.Log($"position      (world frame): {transform.position}");
>     }
> }
> ```
> Output: `localPosition = (1.00, 0.00, 0.00)` (unchanged) · `position = (0.71, 0.00, -0.71)` (left-handed Y-up; matches TF2 `lookup_transform("world", "arm")`).

### Day 2 (~50 min) — Unity Loop & Physics *(Part 1 slice)*

- [ ] Cover `Transform` / `Rigidbody` / `FixedUpdate` (**0:00–0:40** slice) in [Code Monkey — Unity Course](https://www.youtube.com/watch?v=AmGSEH7QcDg) + 1 short clip on [Sebastian Lague](https://www.youtube.com/c/SebastianLague/videos).
- [ ] Focus on the fixed physics accumulator (`0.02s` step) and `localPosition` vs `position` (same parent-child idea as `TF2`).
- [ ] Complete **Ex 2–3**; you are ready for A* or MuJoCo.

> **Why it matters:** Stable control policies depend on deterministic fixed-`dt` physics — never tie forces to screen refresh speed.

**Try it:**

- [ ] **Ex 2 (Break Physics):** Apply a spring force inside `Update()` vs `FixedUpdate()` while varying `Application.targetFrameRate` between 15 and 120 FPS (frames per second). Observe the instability in `Update()`.

> [!check]- Solution — Ex 2
> ```csharp
> using UnityEngine;
> [RequireComponent(typeof(Rigidbody))]
> public class SpringBreakDemo : MonoBehaviour
> {
>     public bool useFixedUpdate = false;
>     public float stiffness = 80f, damping = 1.5f;  // spring pull & drag strength
>     public int targetFps = 15;
>     private Rigidbody rb;  // attached physics body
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

- [ ] **Ex 3 (Transition Bridge):** Map 5 Unity concepts to their robotics equivalents: `Transform` → TF frame / `mjBody`, `Rigidbody` → link inertia, `ConfigurableJoint` → MJCF joint, `Raycast` → LiDAR beam, `FixedUpdate` → `mj_step` (one MuJoCo physics step).

> [!check]- Solution — Ex 3 (Complete Robotics Translation Table)
> | Unity Concept | ROS 2 / URDF | MuJoCo (MJCF / Python) | What It Actually Represents |
> |---|---|---|---|
> | `Transform` | TF2 frame (`geometry_msgs/TransformStamped`) | `<body pos="..." quat="...">` (`mjBody`) | 3D pose (position + quaternion) relative to parent frame |
> | `Rigidbody` | `<inertial>` (`mass`, `origin`, `ixx..izz`) | `<inertial mass="..." diaginertia="...">` | Mass, center of mass & rotational inertia tensor |
> | `ConfigurableJoint` | `<joint type="revolute\|prismatic">` | `<joint type="hinge\|slide" axis="...">` | Kinematic constraint, limits, axis & joint damping |
> | `Physics.Raycast` | `sensor_msgs/LaserScan` / LiDAR beam | `mj_ray` / `<rangefinder>` sensor | Distance-to-first-surface collision query |
> | `FixedUpdate()` | `ros2_control` fixed-rate loop (`update()`) | `mujoco.mj_step(model, data)` | Deterministic fixed-`dt` physics integration tick |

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
