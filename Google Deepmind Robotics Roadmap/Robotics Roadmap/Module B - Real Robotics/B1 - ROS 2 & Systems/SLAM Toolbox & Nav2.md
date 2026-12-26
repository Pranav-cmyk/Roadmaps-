# SLAM Toolbox & Nav2 (Autonomous Navigation in Sim)

Master the two core mobile-robot loops: **"Where am I & what's the map?" (SLAM)** and **"How do I drive there collision-free?" (Nav2)**.

### Global Planner vs Local Controller

- **Global Planner (A* / NavFn / Smac):** Computes the room-scale route on the map.
- **Local Controller (DWB / MPPI):** Tracks it at 20 Hz while dodging dynamic obstacles.

**Read / clone:** [SLAM Toolbox (`SteveMacenski/slam_toolbox`)](https://github.com/SteveMacenski/slam_toolbox) · [Nav2 Official Docs](https://docs.nav2.org/) · [ROS 2 TurtleBot3 Sim Demo Links](https://docs.ros.org/en/jazzy/Tutorials/Demos.html)

### Daily milestones

- [ ] **Day 1 (~50 min) — 2D SLAM & Map Saving:** [SLAM Toolbox Open Class](https://www.youtube.com/watch?v=rZOxPGCn4QM) (first ~40 min), skim [SLAM Sim Tutorial](https://www.youtube.com/watch?v=0G6LDuslqmA) & [TurtleBot3 Mapping](https://www.youtube.com/watch?v=CAzx5L2gk8o). *Focus:* `map → odom` (SLAM drift fix) vs `odom → base_link`, `.pgm`/`.yaml` map format. *Done:* **Ex 1** saves `my_map.pgm` + `.yaml`.
- [ ] **Day 2 (~50 min) — AMCL, Costmaps & Nav2:** [Articulated Robotics Nav2](https://www.youtube.com/watch?v=jkoGkAd0GYk). *Focus:* static/obstacle/inflation layers, `robot_radius` + `inflation_radius` + `cost_scaling_factor`, `NavigateToPose`. *Done:* **Ex 2** (2D Goal Pose) & **Ex 3** (box replan).
- [ ] **Day 3 (~20 min) — GPU 3D Mapping Preview:** [nvblox + Isaac ROS + Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q). *Focus:* 3D ESDF/TSDF vs 2D occupancy grids. *Done:* explain in 2 sentences how `nvblox` plugs into Nav2.

### Try it (100% Simulation, ₹0)

- [ ] **Ex 1 (Build a Map):** Launch a simulated differential-drive robot (Gazebo/TurtleBot3 or Isaac Sim) with `slam_toolbox`, teleop it around a room with keyboard, and save the `.pgm`/`.yaml` map!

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

- [ ] **Ex 2 (Autonomous Nav2 Goal):** Load your saved map, launch Nav2, click **2D Goal Pose** in RViz2, and watch the robot plan and drive there.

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

- [ ] **Ex 3 (Dynamic Obstacle Test):** Drop a box right onto the robot's path mid-run — inspect the **local costmap** and tune inflation radius so it replans cleanly instead of getting stuck.

> [!check]- Solution — Ex 3
> Drag a 0.4 m Box onto the path in Gazebo while Nav2 drives, then live-tune inflation:
> ```bash
> ros2 param get /local_costmap/local_costmap inflation_layer.inflation_radius
> ros2 param set /local_costmap/local_costmap inflation_layer.inflation_radius 0.55
> ros2 param set /local_costmap/local_costmap inflation_layer.cost_scaling_factor 3.0
> ros2 param set /global_costmap/global_costmap inflation_layer.inflation_radius 0.55
> ```
> In RViz2 (`/local_costmap/costmap`): too large (`1.2 m` in `1.0 m` gap) freezes/recovers; too small (`< robot_radius` ≈ `0.22 m`) clips corners; sweet spot ≈ `2 × robot_radius` (`0.45–0.55 m`, `cost_scaling_factor: 3.0–5.0`). Save in Nav2 params YAML.

---

← [[ros2_control & Hardware Interfaces]]  |  **Next:** [[Rerun, Foxglove & MoveIt 2]] — Inspect every stream in time-synced replay and plan arm trajectories.
