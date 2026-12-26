# Rerun, Foxglove & MoveIt 2

**Rerun** & **Foxglove** give time-synced multimodal debugging; **MoveIt 2** is the open-source standard for collision-free arm motion planning.

### Why Time-Synced Replay Saves Weeks

Instead of grepping `std::cout` after a dropped mug, scrub the timeline back to `t = 4.25 s` to inspect **camera frame + torque spike + planned vs actual pose** synced to the millisecond.

**Read / clone:** [Rerun — Fast Multimodal Robotics Visualizer](https://rerun.io/) · [Foxglove — Robot Data & Telemetry Studio](https://foxglove.dev/) · [MoveIt 2 Motion Planning Docs](https://moveit.picknik.ai/)

### Daily milestones

- [ ] **Day 1 (~35 min) — Rerun Multimodal Logging:** [Intro to Rerun](https://www.youtube.com/watch?v=kzafl642qqs). *Focus:* static vs timeline logs (`rr.set_time`), entity paths (`world/cloud`, `camera/rgb`, `joints/shoulder`). *Done:* **Ex 1** scrubs synced 3D cloud, video, and sine curve.
- [ ] **Day 2 (~30 min) — Foxglove & Bridge:** [Foxglove 5-Min Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg) + [Web Monitoring](https://www.youtube.com/watch?v=S0dwRNwI050). *Focus:* `foxglove_bridge` WebSocket (`8765`) bypassing multicast DDS issues. *Done:* **Ex 2** plots `/sim/joint_states` live.
- [ ] **Day 3 (~60 min) — MoveIt 2 Pipeline:** [MoveIt 2 Crash Course](https://www.youtube.com/watch?v=-xDyxxRiW7M) (first 40 min); bookmark [Jazzy Config](https://www.youtube.com/watch?v=c2Cm5bYHNFo) & [Pick & Place](https://www.youtube.com/watch?v=SqVqyGrzpag). *Focus:* FCL collision, KDL/TRAC-IK, OMPL RRT-Connect, time parameterization. *Done:* **Ex 3** Panda plans around collision box.

### Try it

- [ ] **Ex 1 (First Rerun Log):** `pip install rerun-sdk` and log a 3D animated point cloud + your webcam image + a live sine-wave joint angle scalar curve in one Python viewer.

> [!check]- Solution — Ex 1
> ```bash
> pip install rerun-sdk opencv-python numpy
> ```
> `rerun_demo.py` (synthetic fallback if headless):
> ```python
> import math
> import time
> import cv2
> import numpy as np
> import rerun as rr
>
> rr.init("robotics_quickstart", spawn=True)
> rr.log("world", rr.ViewCoordinates.RIGHT_HAND_Z_UP, static=True)
> cap = cv2.VideoCapture(0)
> base_pts = np.random.default_rng(0).uniform(-0.5, 0.5, size=(600, 3)).astype(np.float32)
> try:
>     for step in range(150):
>         t = step * 0.05
>         rr.set_time_seconds("sim_time", t)
>         c, s = math.cos(t), math.sin(t)
>         R = np.array([[c, -s, 0.0], [s, c, 0.0], [0.0, 0.0, 1.0]], dtype=np.float32)
>         pts = base_pts @ R.T
>         pts[:, 2] += 0.25 * math.sin(2.0 * t)
>         colors = np.clip((base_pts + 0.5) * 255, 0, 255).astype(np.uint8)
>         rr.log("world/point_cloud", rr.Points3D(pts, colors=colors, radii=0.015))
>         ok, frame_bgr = cap.read() if cap.isOpened() else (False, None)
>         if not ok:
>             frame_rgb = np.zeros((240, 320, 3), dtype=np.uint8)
>             frame_rgb[..., 0] = int(127 + 127 * math.sin(t))
>             frame_rgb[..., 1] = np.linspace(0, 255, 320, dtype=np.uint8)[None, :]
>         else:
>             frame_rgb = cv2.cvtColor(frame_bgr, cv2.COLOR_BGR2RGB)
>         rr.log("camera/rgb", rr.Image(frame_rgb))
>         q = math.sin(t)
>         rr.log("joints/shoulder_rad", rr.Scalars(q) if hasattr(rr, "Scalars") else rr.Scalar(q))
>         time.sleep(0.03)
> finally:
>     cap.release()
> ```
> Run `python3 rerun_demo.py`. **Expected:** Viewer opens with 3 synced panels; scrub `sim_time`.

- [ ] **Ex 2 (Foxglove ROS 2 Bridge):** Connect Foxglove to your running ROS 2 topics via `foxglove_bridge` (works over LAN to your **RPi 5** too!).

> [!check]- Solution — Ex 2
> ```bash
> sudo apt update && sudo apt install -y ros-jazzy-foxglove-bridge
> source ~/ros2_ws/install/setup.bash && ros2 run joint_sim joint_pub  # Terminal A
> source /opt/ros/jazzy/setup.bash
> ros2 launch foxglove_bridge foxglove_bridge_launch.xml port:=8765 address:=0.0.0.0  # Terminal B
> ```
> In Foxglove (`app.foxglove.dev` or desktop): **Open connection → Foxglove WebSocket** → `ws://localhost:8765` (or `ws://<RPI5_IP>:8765`). Add **Plot** (`/sim/joint_states.position[0]`) and **3D** panels. If blocked over LAN: `sudo ufw allow 8765/tcp`.

- [ ] **Ex 3 (MoveIt 2 Quickstart):** Run the MoveIt 2 Panda arm demo in RViz2, drag the interactive 3D gripper marker around an obstacle, and watch **OMPL (RRT-Connect)** solve collision-free joint trajectories!

> [!check]- Solution — Ex 3
> ```bash
> sudo apt update && sudo apt install -y ros-jazzy-moveit ros-jazzy-moveit-resources-panda-moveit-config
> source /opt/ros/jazzy/setup.bash
> ros2 launch moveit_resources_panda_moveit_config demo.launch.py
> ```
> In RViz2 **MotionPlanning**: add **Scene Objects → Box** (`0.2×0.2×0.5 m` at `x=0.45, y=0, z=0.45`) → **Context → Publish** → verify `OMPLPlanner` / `RRTConnect` → drag orange marker past box → **Plan & Execute**. **Expected:** `Solution found` (`<0.1 s`), collision-free trajectory.

---

← [[SLAM Toolbox & Nav2]]  |  **Next:** [[Modern Robotics (Kinematics & Dynamics)]] — Ground all that middleware in the formal kinematics and dynamics behind motion.
