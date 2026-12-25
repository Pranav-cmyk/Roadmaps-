# Rerun, Foxglove & MoveIt 2

You can't debug what you can't see. **Rerun** & **Foxglove** are the modern replacements for clunky legacy debugging — **MoveIt 2** is the open-source standard for collision-free robot arm motion planning.

### Why Time-Synced Replay Saves Weeks

When a robot drops a mug at `t = 4.32 s`, printing `std::cout` numbers won't show you *why*. In **Rerun / Foxglove**, you scrub the timeline backwards to `t = 4.25 s` and see **camera image + joint torque spike + planned vs actual pose** synced to the millisecond!

**Read / clone:** [Rerun — Fast Multimodal Robotics Visualizer](https://rerun.io/) · [Foxglove — Robot Data & Telemetry Studio](https://foxglove.dev/) · [MoveIt 2 Motion Planning Docs](https://moveit.picknik.ai/)

### Watch & learn

1. **MoveIt 2 Crash Course (1h):** Start with [ROS 2 MoveIt 2 — 1-Hour Crash Course](https://www.youtube.com/watch?v=-xDyxxRiW7M), then configure your own simulated arm with [Configure MoveIt 2 for a Simulated Robot Arm — ROS 2 Jazzy](https://www.youtube.com/watch?v=c2Cm5bYHNFo) and [Pick & Place Using MoveIt 2 and Perception](https://www.youtube.com/watch?v=SqVqyGrzpag).
2. **Foxglove Studio:** Watch [Foxglove Visualization — 5-Minute Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg) and [Monitor Your Robots from the Web with Foxglove](https://www.youtube.com/watch?v=S0dwRNwI050).
3. **Rerun for Physical AI:** Watch [A Gentle Introduction to Rerun](https://www.youtube.com/watch?v=kzafl642qqs) — the go-to logger for vision + VLA datasets.

### Try it

- [ ] **Ex 1 (First Rerun Log):** `pip install rerun-sdk` and log a 3D animated point cloud + your webcam image + a live sine-wave joint angle scalar curve in one Python viewer.
- [ ] **Ex 2 (Foxglove ROS 2 Bridge):** Connect Foxglove to your running ROS 2 topics via `foxglove_bridge` (works over LAN to your **RPi 5** too!).
- [ ] **Ex 3 (MoveIt 2 Quickstart):** Run the MoveIt 2 Panda arm demo in RViz2, drag the interactive 3D gripper marker around an obstacle, and watch **OMPL (RRT-Connect)** solve collision-free joint trajectories!

---

← [[SLAM Toolbox & Nav2]]  |  **Next:** [[Modern Robotics (Kinematics & Dynamics)]] — Ground all that middleware in the formal kinematics and dynamics behind motion.
