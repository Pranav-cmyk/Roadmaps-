# Rerun, Foxglove & MoveIt 2

You can't debug what you can't see. **Rerun** & **Foxglove** are the modern replacements for clunky legacy debugging — **MoveIt 2** is the open-source standard for collision-free robot arm motion planning.

### Why Time-Synced Replay Saves Weeks

When a robot drops a mug at `t = 4.32 s`, printing `std::cout` numbers won't show you *why*. In **Rerun / Foxglove**, you scrub the timeline backwards to `t = 4.25 s` and see **camera image + joint torque spike + planned vs actual pose** synced to the millisecond!

**Read / clone:** [Rerun — Fast Multimodal Robotics Visualizer](https://rerun.io/) · [Foxglove — Robot Data & Telemetry Studio](https://foxglove.dev/) · [MoveIt 2 Motion Planning Docs](https://moveit.picknik.ai/)

### Daily milestones

- [ ] **Day 1 (~35 min) — Rerun Multimodal Logging:** Watch [A Gentle Introduction to Rerun](https://www.youtube.com/watch?v=kzafl642qqs) (full overview of timelines, entity paths, 3D views, and scalars).
	- **Learn specifically:** Difference between static logs and timeline logs (`rr.set_time`), and how entity paths (`world/cloud`, `camera/rgb`, `joints/shoulder`) auto-organize panels.
	- **Done when:** You run **Ex 1** and scrub backwards/forwards through synced 3D points, webcam frames, and sine-wave curves.
- [ ] **Day 2 (~30 min) — Foxglove Studio & Live Bridge:** Watch [Foxglove Visualization — 5-Minute Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg) and [Monitor Your Robots from the Web with Foxglove](https://www.youtube.com/watch?v=S0dwRNwI050).
	- **Learn specifically:** How `foxglove_bridge` streams ROS 2 topics over a single WebSocket port (`8765`), bypassing flaky multicast DDS discovery across Wi-Fi/LAN.
	- **Done when:** You complete **Ex 2** and plot `/sim/joint_states` live inside Foxglove.
- [ ] **Day 3 (~60 min) — MoveIt 2 Planning Pipeline:** Watch [ROS 2 MoveIt 2 — 1-Hour Crash Course](https://www.youtube.com/watch?v=-xDyxxRiW7M) (first 40 min: planning scene, SRDF, OMPL), then bookmark [Configure MoveIt 2 for a Simulated Robot Arm — ROS 2 Jazzy](https://www.youtube.com/watch?v=c2Cm5bYHNFo) and [Pick & Place Using MoveIt 2 and Perception](https://www.youtube.com/watch?v=SqVqyGrzpag) for when you plug in your own arm.
	- **Learn specifically:** How `MoveGroup` chains collision checking (FCL) + IK (KDL/TRAC-IK) + sampling-based planners (OMPL RRT-Connect) + time parameterization.
	- **Done when:** You finish **Ex 3** and watch Panda cleanly route around a collision box you added to the Planning Scene.

### Try it

- [ ] **Ex 1 (First Rerun Log):** `pip install rerun-sdk` and log a 3D animated point cloud + your webcam image + a live sine-wave joint angle scalar curve in one Python viewer.

> [!check]- Solution — Ex 1
> ```bash
> pip install rerun-sdk opencv-python numpy
> ```
>
> Save as `rerun_demo.py` (works even without a webcam by falling back to a synthetic frame):
> ```python
> import math
> import time
> import cv2
> import numpy as np
> import rerun as rr
>
> rr.init("robotics_quickstart", spawn=True)
> rr.log("world", rr.ViewCoordinates.RIGHT_HAND_Z_UP, static=True)
>
> cap = cv2.VideoCapture(0)
> rng = np.random.default_rng(0)
> base_pts = rng.uniform(-0.5, 0.5, size=(600, 3)).astype(np.float32)
>
> try:
>     for step in range(150):
>         t = step * 0.05
>         rr.set_time_seconds("sim_time", t)
>
>         # 1) Animated 3D point cloud rotating around Z
>         c, s = math.cos(t), math.sin(t)
>         R = np.array([[c, -s, 0.0], [s, c, 0.0], [0.0, 0.0, 1.0]], dtype=np.float32)
>         pts = base_pts @ R.T
>         pts[:, 2] += 0.25 * math.sin(2.0 * t)
>         colors = np.clip(((base_pts + 0.5) * 255), 0, 255).astype(np.uint8)
>         rr.log("world/point_cloud", rr.Points3D(pts, colors=colors, radii=0.015))
>
>         # 2) Webcam frame (fallback to synthetic gradient if headless)
>         ok, frame_bgr = cap.read() if cap.isOpened() else (False, None)
>         if not ok:
>             frame_rgb = np.zeros((240, 320, 3), dtype=np.uint8)
>             frame_rgb[..., 0] = int(127 + 127 * math.sin(t))
>             frame_rgb[..., 1] = np.linspace(0, 255, 320, dtype=np.uint8)[None, :]
>         else:
>             frame_rgb = cv2.cvtColor(frame_bgr, cv2.COLOR_BGR2RGB)
>         rr.log("camera/rgb", rr.Image(frame_rgb))
>
>         # 3) Live scalar curve (note: Scalars/Scalar varies across SDK minor versions)
>         q = math.sin(t)
>         if hasattr(rr, "Scalars"):
>             rr.log("joints/shoulder_rad", rr.Scalars(q))
>         else:
>             rr.log("joints/shoulder_rad", rr.Scalar(q))
>
>         time.sleep(0.03)
> finally:
>     cap.release()
> ```
> Run with `python3 rerun_demo.py`.
> **Expected result:** The Rerun viewer opens automatically with 3 synced panels — rotating 3D cloud, live video, and sine curve. Drag the bottom `sim_time` scrubber backwards to inspect any exact millisecond!

- [ ] **Ex 2 (Foxglove ROS 2 Bridge):** Connect Foxglove to your running ROS 2 topics via `foxglove_bridge` (works over LAN to your **RPi 5** too!).

> [!check]- Solution — Ex 2
> ```bash
> sudo apt update && sudo apt install -y ros-jazzy-foxglove-bridge
>
> # Terminal A: run any live ROS 2 publisher (e.g., from ROS 2 Jazzy Core Ex 2)
> source ~/ros2_ws/install/setup.bash
> ros2 run joint_sim joint_pub
>
> # Terminal B: start the WebSocket bridge on port 8765 (all interfaces for LAN/RPi 5)
> source /opt/ros/jazzy/setup.bash
> ros2 launch foxglove_bridge foxglove_bridge_launch.xml port:=8765 address:=0.0.0.0
> ```
> Now open **Foxglove** (Desktop app or `app.foxglove.dev`):
> 1. Click **Open connection → Foxglove WebSocket**.
> 2. Enter `ws://localhost:8765` (or `ws://<RPI5_IP>:8765` over Wi-Fi/Ethernet!).
> 3. Add a **Plot** panel and subscribe to `/sim/joint_states.position[0]`.
> 4. Add a **3D** panel to inspect `/tf`, camera images, and laser scans side-by-side.
>
> **Expected result:** Connection indicator turns green and the live sine wave plots smoothly at 50 Hz. If connecting across LAN fails, allow TCP `8765` through UFW: `sudo ufw allow 8765/tcp`.

- [ ] **Ex 3 (MoveIt 2 Quickstart):** Run the MoveIt 2 Panda arm demo in RViz2, drag the interactive 3D gripper marker around an obstacle, and watch **OMPL (RRT-Connect)** solve collision-free joint trajectories!

> [!check]- Solution — Ex 3
> ```bash
> sudo apt update && sudo apt install -y \
>   ros-jazzy-moveit ros-jazzy-moveit-resources-panda-moveit-config
>
> source /opt/ros/jazzy/setup.bash
> ros2 launch moveit_resources_panda_moveit_config demo.launch.py
> ```
> Inside RViz2 (**MotionPlanning** panel):
> 1. Go to **Scene Objects → Box** (`0.2 × 0.2 × 0.5 m`), set position `x=0.45, y=0.0, z=0.45`, click **+** (Add), then **Context → Publish** so OMPL sees the obstacle.
> 2. Verify **Planning Library** is set to `ompl_interface/OMPLPlanner` and planner is `RRTConnect`.
> 3. Drag the orange interactive gripper sphere to the **other side** of the green box.
> 4. Click **Plan & Execute** — watch the orange planned trajectory curve smoothly *around* the box instead of through it!
>
> **Expected result:** Terminal prints `Solution found` with planning time typically `< 0.1 s`, and the Panda arm smoothly executes the collision-free joint trajectory.

---

← [[SLAM Toolbox & Nav2]]  |  **Next:** [[Modern Robotics (Kinematics & Dynamics)]] — Ground all that middleware in the formal kinematics and dynamics behind motion.
