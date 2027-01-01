# SLAM Toolbox & Nav2 (Autonomous Navigation in Sim)

*1-Week Module · Module B1 · Goal: Map a room with SLAM and drive a robot autonomously around live obstacles using Nav2*

## 1. Introduction

Master the two core mobile-robot loops: **"Where am I and what does the map look like?" (SLAM)** and **"How do I drive there without hitting anything?" (Nav2)**.

- **Global Planner (A* / NavFn / Smac):** Computes the room-scale route across the saved map.
- **Local Controller (DWB / MPPI):** Tracks that route at 20 Hz (updates/sec) while dodging dynamic obstacles.

**How this builds toward Sim → Humanoid:** Even before a robot walks on legs, autonomous navigation teaches the universal frame contract (`map → odom → base_link`), costmaps, and receding-horizon obstacle avoidance that mobile manipulators and humanoids rely on to move safely through real rooms.

**Read / clone:** [SLAM Toolbox (`SteveMacenski/slam_toolbox`)](https://github.com/SteveMacenski/slam_toolbox) · [Nav2 Official Docs](https://docs.nav2.org/) · [ROS 2 TurtleBot3 Sim Demo Links](https://docs.ros.org/en/jazzy/Tutorials/Demos.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Send an autonomous navigation goal from the terminal once Nav2 and Gazebo are running:

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: 'map'}, pose: {position: {x: 1.8, y: 0.5, z: 0.0}, orientation: {w: 1.0}}}}" \
  --feedback
```
**Expected output:** Live `distance_remaining` feedback counts down to `~0.0` as TurtleBot3 navigates around obstacles to `(1.8, 0.5)`.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~50 min) — 2D SLAM & Map Saving

- [ ] Watch [SLAM Toolbox Open Class](https://www.youtube.com/watch?v=rZOxPGCn4QM) *(first 40 min)*, skim [SLAM Sim Tutorial](https://www.youtube.com/watch?v=0G6LDuslqmA) & [TurtleBot3 Mapping](https://www.youtube.com/watch?v=CAzx5L2gk8o).
- [ ] **Focus:** `map → odom` (**SLAM** drift fix) vs `odom → base_link` (wheel odometry), and the `.pgm`/`.yaml` map format.
- [ ] **Done:** **Ex 1** saves `my_map.pgm` + `.yaml`.

> **Why it matters:** Separating `map → odom` from `odom → base_link` is the core contract of ROS 2 localization — getting it wrong breaks every planner.

**Try it:**

- [ ] **Ex 1 (Build a Map):** Launch a simulated differential-drive robot (Gazebo/TurtleBot3 or Isaac Sim) with `slam_toolbox`, teleop (keyboard-drive) it around a room with keyboard, and save the `.pgm`/`.yaml` map!

> [!check]- Solution — Ex 1
> ```bash
> sudo apt update && sudo apt install -y \
>   ros-jazzy-turtlebot3-gazebo ros-jazzy-turtlebot3-navigation2 \
>   ros-jazzy-slam-toolbox ros-jazzy-nav2-map-server ros-jazzy-teleop-twist-keyboard
> export TURTLEBOT3_MODEL=waffle_pi
> source /opt/ros/jazzy/setup.bash
> ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py               # Terminal A
> ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true      # Terminal B
> rviz2                                                                   # Terminal C (add /map, /scan, TF)
> ros2 run teleop_twist_keyboard teleop_twist_keyboard                    # Terminal D
> mkdir -p ~/maps && ros2 run nav2_map_server map_saver_cli -f ~/maps/my_map  # Terminal E
> ```
> **Expected:** `my_map.pgm` (white=free, black=wall, gray=unknown) + `my_map.yaml` (`resolution: 0.05`). Always pass `use_sim_time:=true` to avoid TF extrapolation errors.

### Day 2 (~50 min) — AMCL & Nav2 Autonomous Goal

- [ ] Watch [Articulated Robotics Nav2](https://www.youtube.com/watch?v=jkoGkAd0GYk) *(≤ 45 min)*.
- [ ] **Focus:** stopping SLAM before AMCL starts, **2D Pose Estimate**, and sending `NavigateToPose` actions.
- [ ] **Done:** **Ex 2** drives TurtleBot3 cleanly to a clicked **2D Goal Pose**.

> **Why it matters:** Both SLAM and AMCL want to publish `map → odom` — understanding who owns that transform prevents jumping robots and broken planners.

**Try it:**

- [ ] **Ex 2 (Autonomous Nav2 Goal):** Load your saved map, launch **Nav2** (Navigation2), click **2D Goal Pose** in **RViz2** (ROS 2 3D viewer), and watch the robot plan and drive there.

> [!check]- Solution — Ex 2
> Stop SLAM Toolbox (Ctrl+C in Terminal B) so it doesn't fight AMCL on `map → odom`, keep Gazebo running:
> ```bash
> export TURTLEBOT3_MODEL=waffle_pi && source /opt/ros/jazzy/setup.bash
> ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=true map:=$HOME/maps/my_map.yaml
> ```
> In RViz2: set **2D Pose Estimate** (align red scan dots to black walls), then click **Nav2 Goal**. CLI equivalent:
> ```bash
> ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
>   "{pose: {header: {frame_id: 'map'}, pose: {position: {x: 1.8, y: 0.5, z: 0.0}, orientation: {w: 1.0}}}}" \
>   --feedback
> ```
> **Expected:** `distance_remaining → ~0.0`; robot follows global path around pillars to target pose.

### Day 3 (~40 min) — Costmaps & Dynamic Obstacles

- [ ] **Focus:** static/obstacle/inflation layers, `robot_radius`, `inflation_radius`, and `cost_scaling_factor`.
- [ ] **Done:** **Ex 3** box drop replans cleanly without freezing or clipping corners.

> **Why it matters:** Most real-world Nav2 "getting stuck" bugs come from poorly tuned costmap inflation radii — not broken planners.

**Try it:**

- [ ] **Ex 3 (Dynamic Obstacle Test):** Drop a box right onto the robot's path mid-run — inspect the **local costmap** (live danger grid around the robot) and tune inflation radius (safety margin) so it replans cleanly instead of getting stuck.

> [!check]- Solution — Ex 3
> Drag a 0.4 m Box onto the path in Gazebo while Nav2 drives, then live-tune inflation:
> ```bash
> ros2 param get /local_costmap/local_costmap inflation_layer.inflation_radius
> ros2 param set /local_costmap/local_costmap inflation_layer.inflation_radius 0.55
> ros2 param set /local_costmap/local_costmap inflation_layer.cost_scaling_factor 3.0
> ros2 param set /global_costmap/global_costmap inflation_layer.inflation_radius 0.55
> ```
> In RViz2 (`/local_costmap/costmap`): too large (`1.2 m` in `1.0 m` gap) freezes/recovers; too small (`< robot_radius` ≈ `0.22 m`) clips corners; sweet spot ≈ `2 × robot_radius` (`0.45–0.55 m`, `cost_scaling_factor: 3.0–5.0`). Save in Nav2 params YAML.

### Day 4 (~25 min) — GPU 3D Mapping Preview

- [ ] Watch [nvblox + Isaac ROS + Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q).
- [ ] **Focus:** 3D **ESDF/TSDF** (signed distance grids) vs flat 2D occupancy grids.
- [ ] **Done:** explain in 2 sentences how `nvblox` plugs into Nav2.

> **Why it matters:** Wheeled robots live on flat 2D floors, but humanoids and manipulators need 3D distance fields to avoid overhanging tables and stairs.

### Day 5 (~20 min) — Map & Costmap Sanity Check

- [ ] Inspect `~/maps/my_map.yaml` and verify `resolution`, `origin`, and thresholds match your Gazebo world.
- [ ] **Focus:** confirming `use_sim_time:=true` across every node and noting your tuned `inflation_radius` (`~0.50 m`).
- [ ] **Done:** Saved map + working autonomous Nav2 run logged.

> **Why it matters:** Clean YAML hygiene turns one-off sim demos into repeatable experiments when you switch to Isaac Sim or real LiDAR later.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `SLAM` | Simultaneous Localization and Mapping — building a map while tracking your pose inside it |
| `Nav2` | Navigation2 — ROS 2's full stack for autonomous path planning, driving, and obstacle avoidance |
| `A*` / `NavFn` / `Smac` | Global planners finding the shortest room-scale path on a saved map |
| `DWB` / `MPPI` | Dynamic Window Approach / Model Predictive Path Integral — local controllers dodging live obstacles |
| `Hz` | Hertz (updates per second); `20 Hz` = one velocity command every 50 ms |
| `TF` | Transform tree linking coordinate frames together over time |
| `map → odom → base_link` | Frame chain: robot body (`base_link`), drifting wheel odometry (`odom`), SLAM/AMCL fix (`map`) |
| `.pgm` / `.yaml` | Saved map pair: grayscale image (white=free, black=wall, gray=unknown) + resolution metadata |
| `AMCL` | Adaptive Monte Carlo Localization — particle-filter matcher finding your pose on a saved map |
| `Costmap` | Danger grid combining `static` (map), `obstacle` (live sensors), and `inflation` (safety buffer) layers |
| `robot_radius` | Circular footprint radius of the robot (`~0.22 m` for TurtleBot3 Waffle Pi) |
| `inflation_radius` | How far safety cost expands outward around every wall or obstacle (`m`) |
| `cost_scaling_factor` | How steeply obstacle danger cost decays with distance |
| `NavigateToPose` | Nav2 Action taking a target pose on `map` and streaming `distance_remaining` feedback |
| `use_sim_time:=true` | Syncs nodes to Gazebo's simulated clock so TF timestamps never clash |
| `RViz2` | ROS 2's 3D viewer for maps, laser scans, costmaps, and navigation goals |
| `Gazebo` / `TurtleBot3` | 3D physics simulator and standard wheeled robot model (`waffle_pi`) |
| `teleop_twist_keyboard` | Keyboard driving tool publishing velocity commands to steer the robot manually |
| `nvblox` / `Isaac ROS` | NVIDIA's GPU-accelerated 3D mapping library |
| `ESDF` / `TSDF` | Euclidean / Truncated Signed Distance Fields — 3D grids storing exact distance to obstacles |
| `₹0` | Zero hardware cost — runs completely in simulation |

---

## 5. Next Module

← [[ros2_control & Hardware Interfaces]]  |  **Next:** [[Rerun, Foxglove & MoveIt 2]] — Inspect every stream in time-synced replay and plan arm trajectories.
