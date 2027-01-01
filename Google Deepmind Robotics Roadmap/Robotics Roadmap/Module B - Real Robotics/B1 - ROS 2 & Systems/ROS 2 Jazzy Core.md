# ROS 2 Jazzy Core (`ros2/ros2`)

> [!important] 2027 Container Standard ([[2027-2028 Master Plan]])
> Run **ROS 2 Jazzy in Docker** as your pinned environment (supported to May 2029). Move to Lyrical only once your packages support it.


*1-Week Module · Module B1 · Goal: Connect perception, planning, simulation, and motor nodes cleanly across machines with ROS 2 Jazzy*

## 1. Introduction

**ROS 2** (Robot Operating System 2) connects perception, planning, simulation, and motors across separate programs and computers (such as your **LOQ laptop ↔ Raspberry Pi 5**).

- **Topic (Pub/Sub):** Continuous broadcast streams (camera 30 Hz, **IMU** [inertial sensor] 200 Hz, joint states 500 Hz).
- **Service (Req/Res):** Quick one-shot **RPC** (Remote Procedure Call — e.g., *"reset simulation"*).
- **Action (Goal/Feedback/Result):** Long-running, cancelable tasks with progress feedback (e.g., *"walk to kitchen"*).

**How this builds toward Sim → Humanoid:** Your final humanoid won't be one giant Python script—it's a distributed graph of camera, policy, control, and motor nodes communicating reliably over DDS. Mastering topics, QoS, and MCAP bags now gives you the nervous system for everything that follows.

**Read / clone:** [ROS 2 GitHub (`ros2/ros2`)](https://github.com/ros2/ros2) · [Official ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) · [Basic Concepts (Nodes, Topics, Services, Actions)](https://docs.ros.org/en/jazzy/Concepts/Basic.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Verify ROS 2 Jazzy is alive and watch messages flow in 2 commands (works natively or inside the `osrf/ros:jazzy-desktop` Docker container):

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_cpp talker & ros2 topic echo /chatter --once
```
**Expected output:** `data: 'Hello World: 1'` printed once from `/chatter`, proving DDS discovery and Pub/Sub work.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — CLI & First Node

- [ ] Watch [Crash Course](https://www.youtube.com/watch?v=0trcdQh0F7I) *(first 30 min)* + [First ROS 2 Node](https://www.youtube.com/watch?v=c5DRTN2b2kY).
- [ ] **Focus:** Topics vs Services vs Actions, **DDS** (ROS 2's messaging layer), `ROS_DOMAIN_ID`, and the `ros2` **CLI** (terminal tools).
- [ ] **Done:** **Ex 1** (`turtlesim` + `rqt_graph`) completed without docs.

> **Why it matters:** Being fluent with `ros2 node/topic/service` lets you debug any broken robot pipeline in seconds before touching code.

**Try it:**

- [ ] **Ex 1 (CLI Mastery):** Install ROS 2 Jazzy (Ubuntu 24.04 or Docker) and complete the official *Beginner: CLI tools* tutorials (`turtlesim`, `rqt`, `ros2 node/topic/service`).

> **Solution (Solution — Ex 1):** [[ROS 2 Jazzy Core — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~50 min) — Python Pub/Sub (`rclpy`)

- [ ] Watch [Kevin Wood ROS 2 Course](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(Part 1: 0:00–0:50)*.
- [ ] **Focus:** `colcon build --symlink-install`, `create_timer`, and publishing `sensor_msgs/JointState`.
- [ ] **Done:** **Ex 2** (50 Hz pub/sub) runs cleanly.

> **Why it matters:** Every simulated and real robot streams joint angles over `/joint_states`—building this pair gives you a reusable test harness for all of Module B1.

**Try it:**

- [ ] **Ex 2 (First Pub/Sub):** Write a Python publisher sending simulated joint angles (`sin(t)`) at 50 Hz (updates/sec) and a subscriber computing angular velocity via finite differences (`(q - prev_q) / dt`).

> **Solution (Solution — Ex 2):** [[ROS 2 Jazzy Core — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~40 min) — QoS & Reliability Rules

- [ ] **Focus:** `RELIABLE` vs `BEST_EFFORT` **QoS** (Quality of Service delivery rules) and `KEEP_LAST` queue depth.
- [ ] **Done:** **Ex 3** (QoS `hz` comparison + intentional mismatch test).

> **Why it matters:** Mismatched QoS silently drops topics to 0 Hz — knowing why saves hours of debugging cameras and IMUs over Wi-Fi.

**Try it:**

- [ ] **Ex 3 (Latency & QoS):** Experiment with `RELIABLE` vs `BEST_EFFORT` **QoS** (delivery reliability policy) on a high-rate topic and measure actual Hz with `ros2 topic hz`.

> **Solution (Solution — Ex 3):** [[ROS 2 Jazzy Core — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~50 min) — Services, Launch & Composition

- [ ] Watch [Kevin Wood ROS 2 Course](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(Part 2: 0:50–1:40, ≤ 50 min)*.
- [ ] **Focus:** multi-node launch files, parameters, and workspace sourcing.
- [ ] **Done:** you can explain when to pick a Topic vs Service vs Action.

> **Why it matters:** Launch files turn a 6-terminal startup ritual into one reproducible command you can run on both your laptop and Raspberry Pi 5.

### Day 5 (~45 min) — `ros2 bag` MCAP Recording & Replay

- [ ] Skim [Articulated Robotics](https://www.youtube.com/@ArticulatedRobotics/playlists) & watch [First Robot Ep. 2](https://www.youtube.com/watch?v=Yfw8yvkbipw) *(≤ 30 min)*.
- [ ] **Focus:** `ros2 bag` **MCAP** recording/replay & offline debugging.
- [ ] **Done:** **Ex 4** (replay bag into `joint_vel_sub` with publisher stopped).

> **Why it matters:** Recording real sensor runs lets you debug crashes offline on your desk instead of chasing live hardware bugs.

**Try it:**

- [ ] **Ex 4 (ROS 2 Bag):** Record 10 seconds with `ros2 bag record -a`, kill the publisher, and replay it into your subscriber!

> **Solution (Solution — Ex 4):** [[ROS 2 Jazzy Core — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ROS 2` | Robot Operating System 2 — middleware gluing robot software modules together |
| `Jazzy` | ROS 2 Jazzy Jalisco — the Long-Term Support release for Ubuntu 24.04 |
| `LOQ` / `RPi 5` | Your Linux Lenovo LOQ laptop and Raspberry Pi 5 onboard computer |
| `Pub/Sub` (`Topic`) | Publish/Subscribe — continuous one-way broadcast stream on a named channel |
| `Service` (`Req/Res`) | Request/Response — quick one-shot call that waits for one reply |
| `Action` | Long-running, cancelable task with `Goal`, live `Feedback`, and final `Result` |
| `RPC` | Remote Procedure Call — asking another program/machine to run one function and return |
| `Hz` | Hertz (updates per second); `50 Hz` = 50 messages per second (`dt = 20 ms`) |
| `IMU` | Inertial Measurement Unit — sensor measuring acceleration and rotation rate |
| `DDS` | Data Distribution Service — underlying peer-to-peer network layer inside ROS 2 |
| `ROS_DOMAIN_ID` | Integer ID isolating groups of ROS 2 robots sharing the same network |
| `CLI` | Command-Line Interface — terminal tools like `ros2 topic list` and `ros2 node list` |
| `rqt_graph` | Visual GUI showing active nodes and the topic arrows linking them |
| `colcon build` | ROS 2 build tool; `--symlink-install` links Python files so edits apply without rebuilding |
| `QoS` | Quality of Service — delivery rules trading reliability against latency |
| `RELIABLE` / `BEST_EFFORT` | QoS modes: resend dropped packets vs skip drops for lower latency |
| `KEEP_LAST` / `depth` | Queue setting keeping only the newest `depth` messages |
| `MCAP` | Modern bag-file format used by `ros2 bag` to record and replay messages |
| `rclpy` | ROS 2's official Python client library |
| `JointState` | Standard message carrying joint names, positions, velocities, and efforts |
| `Twist` / `cmd_vel` | Standard velocity command message with linear (`x,y,z`) and angular (`x,y,z`) speeds |
| `q` / `dq/dt` / `dt` | Joint angle (`rad`) / angular velocity (`rad/s`) / elapsed time between samples |
| `X11` (`DISPLAY`) | Linux windowing socket mounted into Docker so GUI tools appear on screen |

---

## 5. Next Module

← [[Diffusion, Flow Matching & GenAI]]  |  **Next:** [[Modern C++ & CMake for Robotics]] — Drop those ROS 2 nodes into deterministic, low-latency Modern C++.
