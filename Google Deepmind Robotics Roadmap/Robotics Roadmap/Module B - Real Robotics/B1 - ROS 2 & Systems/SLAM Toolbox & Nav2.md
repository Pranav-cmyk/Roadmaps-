# SLAM Toolbox & Nav2 (Autonomous Navigation in Sim)

Before building a walking humanoid that navigates homes, master how mobile robots solve the two classic problems: **"Where am I & what does this room look like?" (SLAM)** and **"How do I drive there without hitting the chair?" (Nav2)**.

### Global Planner vs Local Controller

- **Global Planner (e.g., A* / NavFn / Smac):** draws the blue route from your living room to the kitchen using the map.
- **Local Controller (e.g., DWB / MPPI):** reacts at 20 Hz to the **cat that just walked in front of the robot**, smoothly steering around it while tracking the global path!

**Read / clone:** [SLAM Toolbox (`SteveMacenski/slam_toolbox`)](https://github.com/SteveMacenski/slam_toolbox) · [Nav2 Official Docs](https://docs.nav2.org/) · [ROS 2 TurtleBot3 Sim Demo Links](https://docs.ros.org/en/jazzy/Tutorials/Demos.html)

### Try it (100% Simulation, ₹0)

- [ ] **Ex 1 (Build a Map):** Launch a simulated differential-drive robot (Gazebo/TurtleBot3 or Isaac Sim) with `slam_toolbox`, teleop it around a room with keyboard, and save the `.pgm`/`.yaml` map!
- [ ] **Ex 2 (Autonomous Nav2 Goal):** Load your saved map, launch Nav2, click **2D Goal Pose** in RViz2, and watch the robot plan and drive there.
- [ ] **Ex 3 (Dynamic Obstacle Test):** Drop a box right onto the robot's path mid-run — inspect the **local costmap** and tune inflation radius so it replans cleanly instead of getting stuck.

---

← [[ros2_control & Hardware Interfaces]]  |  **Next:** [[Rerun, Foxglove & MoveIt 2]] — Inspect every stream in time-synced replay and plan arm trajectories.
