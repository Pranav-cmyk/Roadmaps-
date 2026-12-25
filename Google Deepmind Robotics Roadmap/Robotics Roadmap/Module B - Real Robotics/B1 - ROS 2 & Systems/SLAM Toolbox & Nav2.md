# SLAM Toolbox & Nav2 (Autonomous Navigation in Sim)

Before building a walking humanoid that navigates homes, master how mobile robots solve the two classic problems: **"Where am I & what does this room look like?" (SLAM)** and **"How do I drive there without hitting the chair?" (Nav2)**.

### Global Planner vs Local Controller

- **Global Planner (e.g., A* / NavFn / Smac):** draws the blue route from your living room to the kitchen using the map.
- **Local Controller (e.g., DWB / MPPI):** reacts at 20 Hz to the **cat that just walked in front of the robot**, smoothly steering around it while tracking the global path!

**Read / clone:** [SLAM Toolbox (`SteveMacenski/slam_toolbox`)](https://github.com/SteveMacenski/slam_toolbox) · [Nav2 Official Docs](https://docs.nav2.org/) · [ROS 2 TurtleBot3 Sim Demo Links](https://docs.ros.org/en/jazzy/Tutorials/Demos.html)

### Watch & learn

1. **Build Your First Map:** Follow [Nav2 Mapping with SLAM Toolbox (ROS 2 Open Class)](https://www.youtube.com/watch?v=rZOxPGCn4QM) and [ROS 2 SLAM Toolbox Tutorial — Mobile Robot Simulation](https://www.youtube.com/watch?v=0G6LDuslqmA) (plus [2D Mapping with TurtleBot3](https://www.youtube.com/watch?v=CAzx5L2gk8o)).
2. **Autonomous Navigation:** Watch [Articulated Robotics — Nav2 & ROS](https://www.youtube.com/watch?v=jkoGkAd0GYk) to connect your saved map to AMCL, costmaps, and `NavigateToPose`.
3. **GPU-Accelerated Peek:** Preview [Autonomous Navigation with nvblox, Isaac ROS & Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q) for where modern humanoids take mapping.

### Try it (100% Simulation, ₹0)

- [ ] **Ex 1 (Build a Map):** Launch a simulated differential-drive robot (Gazebo/TurtleBot3 or Isaac Sim) with `slam_toolbox`, teleop it around a room with keyboard, and save the `.pgm`/`.yaml` map!
- [ ] **Ex 2 (Autonomous Nav2 Goal):** Load your saved map, launch Nav2, click **2D Goal Pose** in RViz2, and watch the robot plan and drive there.
- [ ] **Ex 3 (Dynamic Obstacle Test):** Drop a box right onto the robot's path mid-run — inspect the **local costmap** and tune inflation radius so it replans cleanly instead of getting stuck.

---

← [[ros2_control & Hardware Interfaces]]  |  **Next:** [[Rerun, Foxglove & MoveIt 2]] — Inspect every stream in time-synced replay and plan arm trajectories.
