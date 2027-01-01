# C# & Simulation Loop (Unity) — Solutions
*Back to note: [[C# & Simulation Loop (Unity)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3 (Complete Robotics Translation Table)

> [!check]- Solution — Ex 3 (Complete Robotics Translation Table)
> | Unity Concept | ROS 2 / URDF | MuJoCo (MJCF / Python) | What It Actually Represents |
> |---|---|---|---|
> | `Transform` | TF2 frame (`geometry_msgs/TransformStamped`) | `<body pos="..." quat="...">` (`mjBody`) | 3D pose (position + quaternion) relative to parent frame |
> | `Rigidbody` | `<inertial>` (`mass`, `origin`, `ixx..izz`) | `<inertial mass="..." diaginertia="...">` | Mass, center of mass & rotational inertia tensor |
> | `ConfigurableJoint` | `<joint type="revolute\|prismatic">` | `<joint type="hinge\|slide" axis="...">` | Kinematic constraint, limits, axis & joint damping |
> | `Physics.Raycast` | `sensor_msgs/LaserScan` / LiDAR beam | `mj_ray` / `<rangefinder>` sensor | Distance-to-first-surface collision query |
> | `FixedUpdate()` | `ros2_control` fixed-rate loop (`update()`) | `mujoco.mj_step(model, data)` | Deterministic fixed-`dt` physics integration tick |

