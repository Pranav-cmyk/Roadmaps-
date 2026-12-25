# ROS 2 Jazzy Core (`ros2/ros2`)

**ROS 2** is the nervous system of modern robotics — gluing perception, planning, simulation, and real motors across separate processes (and across your **LOQ ↔ Raspberry Pi 5**!).

### Topics vs Services vs Actions

- **Topic (Pub/Sub):** Like a radio broadcast — continuous streams (camera frames at 30 Hz, IMU at 200 Hz, joint states at 500 Hz).
- **Service (Req/Res):** Like asking a waiter *"reset simulation"* — quick, blocking/one-shot.
- **Action (Goal/Feedback/Result):** Like ordering pizza delivery — *"walk to the kitchen"*, gives live progress feedback, can be **canceled** if a human steps in front!

**Read / clone:** [ROS 2 GitHub (`ros2/ros2`)](https://github.com/ros2/ros2) · [Official ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) · [Basic Concepts (Nodes, Topics, Services, Actions)](https://docs.ros.org/en/jazzy/Concepts/Basic.html)

### Watch & learn

1. **Primary Full Course (Theory + Code, 2h 37m):** Follow Kevin Wood's [Learn ROS 2: Beginner to Advanced Course (Concepts and Code)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) — covers Jazzy & Humble end to end in one clean playlist anchor.
2. **Fast Warm-Up:** If you want a shorter first run, start with [Learn ROS 2 in 1 Hour — Crash Course](https://www.youtube.com/watch?v=0trcdQh0F7I) and [Start Your First ROS 2 Node](https://www.youtube.com/watch?v=c5DRTN2b2kY).
3. **Deep Project Follow-Up:** Continue with [Articulated Robotics — Playlists](https://www.youtube.com/@ArticulatedRobotics/playlists) (*Getting Ready for ROS* & *Building a Mobile Robot*) and [Building Your First ROS 2 Robot Ep. 2](https://www.youtube.com/watch?v=Yfw8yvkbipw).

### Try it — Linux LOQ

- [ ] **Ex 1 (CLI Mastery):** Install ROS 2 Jazzy (Ubuntu 24.04 or Docker) and complete the official *Beginner: CLI tools* tutorials (`turtlesim`, `rqt`, `ros2 node/topic/service`).
- [ ] **Ex 2 (First Pub/Sub):** Write a Python publisher sending simulated joint angles (`sin(t)`) at 50 Hz and a subscriber computing angular velocity via finite differences.
- [ ] **Ex 3 (Latency & QoS):** Experiment with `RELIABLE` vs `BEST_EFFORT` QoS on a high-rate topic and measure actual Hz with `ros2 topic hz`.
- [ ] **Ex 4 (ROS 2 Bag):** Record 10 seconds with `ros2 bag record -a`, kill the publisher, and replay it into your subscriber!

---

← [[Diffusion, Flow Matching & GenAI]]  |  **Next:** [[Modern C++ & CMake for Robotics]] — Drop those ROS 2 nodes into deterministic, low-latency Modern C++.
