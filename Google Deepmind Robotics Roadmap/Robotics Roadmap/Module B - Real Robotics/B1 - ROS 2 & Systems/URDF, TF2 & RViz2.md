# URDF, TF2 & RViz2

**URDF** describes *what* your robot is (links, joints, masses, collision meshes). **TF2** tracks *where every frame is right now* over time. **RViz2** lets you *see inside your robot's brain*!

### TF Tree = Family Tree of Frames

A humanoid's TF tree looks like:
`odom → base_link → torso → shoulder → elbow → wrist → gripper_tip`
Ask TF2 *"where is `gripper_tip` relative to `camera_optical_frame`?"* and it walks up and down the tree multiplying every 4×4 transform automatically — **even using exact timestamps** so moving arms don't blur coordinates!

**Read / clone:** [ROS 2 Jazzy — Building a Visual Robot Model with URDF](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/Building-a-Visual-Robot-Model-with-URDF-from-Scratch.html) · [ROS 2 Jazzy — Intermediate Tutorials (TF2 & RViz)](https://docs.ros.org/en/jazzy/Tutorials/Intermediate.html)

### Watch & learn

1. **URDF & RViz2 From Zero:** Watch [Basics of URDF Robot Modeling for ROS 2 Jazzy](https://www.youtube.com/watch?v=Nwr4VvJ17uM) and [Basics of URDF in ROS 2](https://www.youtube.com/watch?v=6vW-iJil6q4) (plus the URDF/RViz chapters of Kevin Wood's [Learn ROS 2: Beginner to Advanced](https://www.youtube.com/watch?v=HJAE5Pk8Nyw)).
2. **Master TF2 (Saves Hours of Debugging):** Watch [All You Need to Know About TF and TF2 in ROS](https://www.youtube.com/watch?v=_t4HZ8r_qFM) and [ROS 2 — How to Publish TFs Using URDF and Robot State Publisher](https://www.youtube.com/watch?v=V_C8Cmv4fgk).
3. **Full Verification Walkthrough:** Follow [ROS 2 URDF, Xacro and tf2: Build a Robot Model and Verify Frames](https://www.youtube.com/watch?v=tEVa6h8OxgQ).

### Try it

- [ ] **Ex 1 (Build a 3-Link Arm URDF):** Create a `my_arm.urdf` with base + 2 revolute joints + a camera link, and drag sliders in `joint_state_publisher_gui` inside **RViz2**.
- [ ] **Ex 2 (Inspect the TF Tree):** Generate a live TF graph PDF (`ros2 run tf2_tools view_frames`) and verify there are no disconnected roots or cycles.
- [ ] **Ex 3 (URDF → MJCF Awareness):** Compare a simple URDF side-by-side with a MuJoCo XML (`.xml` MJCF) file from `mujoco_menagerie` — list 3 differences (e.g., collision/inertial defaults, actuator definitions, closed kinematic loops).

---

← [[Modern C++ & CMake for Robotics]]  |  **Next:** [[ros2_control & Hardware Interfaces]] — Abstract motor drivers cleanly behind hardware-agnostic controllers.
