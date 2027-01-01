# SLAM Toolbox & Nav2 — Solutions
*Back to note: [[SLAM Toolbox & Nav2]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3

> [!check]- Solution — Ex 3
> Drag a 0.4 m Box onto the path in Gazebo while Nav2 drives, then live-tune inflation:
> ```bash
> ros2 param get /local_costmap/local_costmap inflation_layer.inflation_radius
> ros2 param set /local_costmap/local_costmap inflation_layer.inflation_radius 0.55
> ros2 param set /local_costmap/local_costmap inflation_layer.cost_scaling_factor 3.0
> ros2 param set /global_costmap/global_costmap inflation_layer.inflation_radius 0.55
> ```
> In RViz2 (`/local_costmap/costmap`): too large (`1.2 m` in `1.0 m` gap) freezes/recovers; too small (`< robot_radius` ≈ `0.22 m`) clips corners; sweet spot ≈ `2 × robot_radius` (`0.45–0.55 m`, `cost_scaling_factor: 3.0–5.0`). Save in Nav2 params YAML.

