# SLAM Toolbox & Nav2 (Autonomous Navigation in Sim)

Before building a walking humanoid that navigates homes, master how mobile robots solve the two classic problems: **"Where am I & what does this room look like?" (SLAM)** and **"How do I drive there without hitting the chair?" (Nav2)**.

### Global Planner vs Local Controller

- **Global Planner (e.g., A* / NavFn / Smac):** draws the blue route from your living room to the kitchen using the map.
- **Local Controller (e.g., DWB / MPPI):** reacts at 20 Hz to the **cat that just walked in front of the robot**, smoothly steering around it while tracking the global path!

**Read / clone:** [SLAM Toolbox (`SteveMacenski/slam_toolbox`)](https://github.com/SteveMacenski/slam_toolbox) · [Nav2 Official Docs](https://docs.nav2.org/) · [ROS 2 TurtleBot3 Sim Demo Links](https://docs.ros.org/en/jazzy/Tutorials/Demos.html)

### Daily milestones

- [ ] **Day 1 (~50 min) — 2D SLAM & Map Saving:** Watch [Nav2 Mapping with SLAM Toolbox (ROS 2 Open Class)](https://www.youtube.com/watch?v=rZOxPGCn4QM) (first ~40 min: scan matching & loop closure) and skim [ROS 2 SLAM Toolbox Tutorial — Mobile Robot Simulation](https://www.youtube.com/watch?v=0G6LDuslqmA) + [2D Mapping with TurtleBot3](https://www.youtube.com/watch?v=CAzx5L2gk8o).
	- **Learn specifically:** Why `map → odom` is published by SLAM (correcting drift) while `odom → base_link` comes from wheel odometry; how `map_saver_cli` encodes free/occupied/unknown pixels in `.pgm` + resolution/origin in `.yaml`.
	- **Done when:** You drive the simulated robot around the full loop and save `my_map.pgm` + `my_map.yaml` (**Ex 1**).
- [ ] **Day 2 (~50 min) — AMCL, Costmaps & Nav2 Stack:** Watch [Articulated Robotics — Nav2 & ROS](https://www.youtube.com/watch?v=jkoGkAd0GYk) (focus on global vs local costmaps, inflation radius, and `NavigateToPose`).
	- **Learn specifically:** Difference between static layer, obstacle layer, and inflation layer; how `robot_radius` + `inflation_radius` + `cost_scaling_factor` keep the robot from hugging walls or getting trapped in narrow doorways.
	- **Done when:** You execute **Ex 2** (send a **2D Goal Pose** in RViz2) and **Ex 3** (drop a box in front of the robot and watch it replan cleanly).
- [ ] **Day 3 (~20 min) — GPU 3D Mapping Preview:** Watch [Autonomous Navigation with nvblox, Isaac ROS & Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q).
	- **Learn specifically:** How signed-distance fields (ESDF/TSDF) replace 2D occupancy grids when a humanoid needs 3D obstacle avoidance from depth cameras.
	- **Done when:** You can explain in 2 sentences how 2D costmaps in Nav2 upgrade to 3D `nvblox` costmaps without replacing the Nav2 behavior tree.

### Try it (100% Simulation, ₹0)

- [ ] **Ex 1 (Build a Map):** Launch a simulated differential-drive robot (Gazebo/TurtleBot3 or Isaac Sim) with `slam_toolbox`, teleop it around a room with keyboard, and save the `.pgm`/`.yaml` map!

> [!check]- Solution — Ex 1
> ```bash
> sudo apt update && sudo apt install -y \
>   ros-jazzy-turtlebot3-gazebo ros-jazzy-turtlebot3-navigation2 \
>   ros-jazzy-slam-toolbox ros-jazzy-nav2-map-server \
>   ros-jazzy-teleop-twist-keyboard
>
> export TURTLEBOT3_MODEL=waffle_pi
>
> # Terminal A: launch simulated TurtleBot3 in a furnished world
> source /opt/ros/jazzy/setup.bash
> ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
>
> # Terminal B: start online async SLAM Toolbox using sim time
> source /opt/ros/jazzy/setup.bash
> ros2 launch slam_toolbox online_async_launch.py use_sim_time:=true
>
> # Terminal C: open RViz2 (add Map -> /map, LaserScan -> /scan, TF)
> rviz2
>
> # Terminal D: drive around the room until walls close cleanly
> ros2 run teleop_twist_keyboard teleop_twist_keyboard
>
> # Terminal E: save the completed map to disk
> mkdir -p ~/maps
> ros2 run nav2_map_server map_saver_cli -f ~/maps/my_map
> ls -lh ~/maps/my_map.*
> ```
> **Expected output:** `my_map.pgm` (grayscale occupancy grid: white=free, black=wall, gray=unknown) and `my_map.yaml` (`resolution: 0.05`, `origin: [...]`, `occupied_thresh: 0.65`, `free_thresh: 0.25`). Always pass `use_sim_time:=true` to every ROS 2 node in simulation, or TF lookups will fail with timestamp extrapolation errors!

- [ ] **Ex 2 (Autonomous Nav2 Goal):** Load your saved map, launch Nav2, click **2D Goal Pose** in RViz2, and watch the robot plan and drive there.

> [!check]- Solution — Ex 2
> Keep Terminal A (`turtlebot3_world.launch.py`) running, stop SLAM Toolbox (Ctrl+C in Terminal B) so it stops competing on the `map → odom` TF transform, then:
> ```bash
> export TURTLEBOT3_MODEL=waffle_pi
> source /opt/ros/jazzy/setup.bash
>
> # Launch Nav2 + AMCL localization + RViz2 using your saved map
> ros2 launch turtlebot3_navigation2 navigation2.launch.py \
>   use_sim_time:=true \
>   map:=$HOME/maps/my_map.yaml
> ```
> In RViz2:
> 1. Click **2D Pose Estimate** on the map where the robot sits in Gazebo and drag the arrow to match its heading (initializes AMCL particle cloud — check that the red laser scan dots snap right onto the black walls!).
> 2. Click **Nav2 Goal** (or **2D Goal Pose**) across the room and drag the target heading.
>
> **CLI equivalent (scriptable goal via Action):**
> ```bash
> ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
>   "{pose: {header: {frame_id: 'map'}, pose: {position: {x: 1.8, y: 0.5, z: 0.0}, orientation: {w: 1.0}}}}" \
>   --feedback
> ```
> **Expected output:** Live feedback streams `distance_remaining` counting down to `~0.0`, the blue global path connects start→goal, and the robot steers smoothly around pillars to park at the target pose.

- [ ] **Ex 3 (Dynamic Obstacle Test):** Drop a box right onto the robot's path mid-run — inspect the **local costmap** and tune inflation radius so it replans cleanly instead of getting stuck.

> [!check]- Solution — Ex 3
> While Nav2 is driving toward a goal, spawn a 0.4 m obstacle box directly in front of the robot in Gazebo Harmonic:
> ```bash
> # Option A: drag a Box in the Gazebo GUI directly onto the blue path.
> # Option B: inspect & live-tune local costmap inflation radius while running:
> ros2 param get /local_costmap/local_costmap inflation_layer.inflation_radius
> ros2 param set /local_costmap/local_costmap inflation_layer.inflation_radius 0.55
> ros2 param set /local_costmap/local_costmap inflation_layer.cost_scaling_factor 3.0
>
> # Check global costmap too so the global planner routes around wide obstacles:
> ros2 param set /global_costmap/global_costmap inflation_layer.inflation_radius 0.55
> ```
> In RViz2, enable **Local Costmap** (`/local_costmap/costmap`) and verify:
> - **Too large** `inflation_radius` (e.g., `1.2 m` in a `1.0 m` corridor): costs bleed across the whole gap → robot freezes and triggers spin/backup recovery!
> - **Too small** `inflation_radius` (`< robot_radius` ≈ `0.22 m` for Waffle Pi): robot clips the box corner!
> - **Sweet spot:** `inflation_radius ≈ 2 × robot_radius` (`0.45–0.55 m`) with `cost_scaling_factor: 3.0–5.0` — gives a smooth gradient pushing the robot down the corridor centerline while letting it squeeze past the box.
>
> Save permanent values in your Nav2 params YAML under `local_costmap.local_costmap.ros__parameters.inflation_layer`.

---

← [[ros2_control & Hardware Interfaces]]  |  **Next:** [[Rerun, Foxglove & MoveIt 2]] — Inspect every stream in time-synced replay and plan arm trajectories.
