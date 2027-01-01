# ROS 2 Jazzy Core (`ros2/ros2`)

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

> [!check]- Solution — Ex 1
> ```bash
> # Docker option (or native Ubuntu 24.04: ros-jazzy-desktop)
> docker run -it --rm --net=host -e DISPLAY=$DISPLAY \
>   -v /tmp/.X11-unix:/tmp/.X11-unix osrf/ros:jazzy-desktop bash
> source /opt/ros/jazzy/setup.bash
> # Terminal A:
> ros2 run turtlesim turtlesim_node
> # Terminal B:
> source /opt/ros/jazzy/setup.bash
> ros2 node list && ros2 topic list -t
> ros2 topic echo /turtle1/pose --once
> ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist \
>   "{linear: {x: 1.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.0}}"
> # Terminal C:
> ros2 service list -t
> ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.5, name: 'bot2'}"
> rqt_graph
> ```
> **Expected:** Turtle draws a circle, `bot2` spawns at `(2, 2)`, and `rqt_graph` links CLI publisher → `/turtlesim`.

### Day 2 (~50 min) — Python Pub/Sub (`rclpy`)

- [ ] Watch [Kevin Wood ROS 2 Course](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(Part 1: 0:00–0:50)*.
- [ ] **Focus:** `colcon build --symlink-install`, `create_timer`, and publishing `sensor_msgs/JointState`.
- [ ] **Done:** **Ex 2** (50 Hz pub/sub) runs cleanly.

> **Why it matters:** Every simulated and real robot streams joint angles over `/joint_states`—building this pair gives you a reusable test harness for all of Module B1.

**Try it:**

- [ ] **Ex 2 (First Pub/Sub):** Write a Python publisher sending simulated joint angles (`sin(t)`) at 50 Hz (updates/sec) and a subscriber computing angular velocity via finite differences (`(q - prev_q) / dt`).

> [!check]- Solution — Ex 2
> ```bash
> mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
> ros2 pkg create --build-type ament_python joint_sim --dependencies rclpy sensor_msgs
> ```
> `~/ros2_ws/src/joint_sim/joint_sim/joint_pub.py`:
> ```python
> import math
> import rclpy
> from rclpy.node import Node
> from sensor_msgs.msg import JointState
>
> class JointPub(Node):
>     def __init__(self):
>         super().__init__("joint_pub")
>         self.pub = self.create_publisher(JointState, "/sim/joint_states", 10)
>         self.t0 = self.get_clock().now()
>         self.timer = self.create_timer(1.0 / 50.0, self.tick)
>     def tick(self):
>         now = self.get_clock().now()
>         t = (now - self.t0).nanoseconds * 1e-9
>         msg = JointState()
>         msg.header.stamp = now.to_msg()
>         msg.name = ["shoulder_pitch"]
>         msg.position = [math.sin(t)]
>         self.pub.publish(msg)
>
> def main():
>     rclpy.init()
>     node = JointPub()
>     try:
>         rclpy.spin(node)
>     except KeyboardInterrupt:
>         pass
>     finally:
>         node.destroy_node()
>         rclpy.shutdown()
> ```
> `~/ros2_ws/src/joint_sim/joint_sim/joint_vel_sub.py`:
> ```python
> import rclpy
> from rclpy.node import Node
> from sensor_msgs.msg import JointState
>
> class JointVelSub(Node):
>     def __init__(self):
>         super().__init__("joint_vel_sub")
>         self.sub = self.create_subscription(JointState, "/sim/joint_states", self.cb, 10)
>         self.prev_t = self.prev_q = None
>         self.count = 0
>     def cb(self, msg: JointState):
>         t = msg.header.stamp.sec + msg.header.stamp.nanosec * 1e-9
>         q = msg.position[0]
>         if self.prev_t is not None and (t - self.prev_t) > 1e-6:
>             dt = t - self.prev_t
>             dq_dt = (q - self.prev_q) / dt
>             self.count += 1
>             if self.count % 25 == 0:
>                 self.get_logger().info(f"q={q:+.3f} rad  dq/dt={dq_dt:+.3f} rad/s  dt={dt*1e3:.1f} ms")
>         self.prev_t, self.prev_q = t, q
>
> def main():
>     rclpy.init()
>     node = JointVelSub()
>     try:
>         rclpy.spin(node)
>     except KeyboardInterrupt:
>         pass
>     finally:
>         node.destroy_node()
>         rclpy.shutdown()
> ```
> `setup.py` `entry_points`:
> ```python
> "console_scripts": [
>     "joint_pub = joint_sim.joint_pub:main",
>     "joint_vel_sub = joint_sim.joint_vel_sub:main",
> ],
> ```
> ```bash
> cd ~/ros2_ws && colcon build --packages-select joint_sim --symlink-install
> source install/setup.bash
> ros2 run joint_sim joint_pub      # Terminal A
> ros2 run joint_sim joint_vel_sub  # Terminal B (after sourcing install/setup.bash)
> ```
> **Expected:** `q` in `[-1, +1]`, `dq/dt ≈ cos(t)`, `dt ≈ 20.0 ms`, `ros2 topic hz /sim/joint_states` ≈ `50.0 Hz`.

### Day 3 (~40 min) — QoS & Reliability Rules

- [ ] **Focus:** `RELIABLE` vs `BEST_EFFORT` **QoS** (Quality of Service delivery rules) and `KEEP_LAST` queue depth.
- [ ] **Done:** **Ex 3** (QoS `hz` comparison + intentional mismatch test).

> **Why it matters:** Mismatched QoS silently drops topics to 0 Hz — knowing why saves hours of debugging cameras and IMUs over Wi-Fi.

**Try it:**

- [ ] **Ex 3 (Latency & QoS):** Experiment with `RELIABLE` vs `BEST_EFFORT` **QoS** (delivery reliability policy) on a high-rate topic and measure actual Hz with `ros2 topic hz`.

> [!check]- Solution — Ex 3
> `~/ros2_ws/src/joint_sim/joint_sim/qos_pub.py`:
> ```python
> import rclpy
> from rclpy.node import Node
> from rclpy.qos import QoSProfile, ReliabilityPolicy, HistoryPolicy
> from std_msgs.msg import Float64
>
> class QoSPub(Node):
>     def __init__(self):
>         super().__init__("qos_pub")
>         self.declare_parameter("reliability", "reliable")
>         mode = self.get_parameter("reliability").value
>         qos = QoSProfile(
>             history=HistoryPolicy.KEEP_LAST,
>             depth=10,
>             reliability=ReliabilityPolicy.BEST_EFFORT if mode == "best_effort" else ReliabilityPolicy.RELIABLE,
>         )
>         self.pub = self.create_publisher(Float64, "/imu/sim_rate", qos)
>         self.seq = 0
>         self.timer = self.create_timer(1.0 / 200.0, self.tick)
>         self.get_logger().info(f"QoS={mode.upper()}")
>     def tick(self):
>         msg = Float64()
>         msg.data = float(self.seq)
>         self.seq += 1
>         self.pub.publish(msg)
>
> def main():
>     rclpy.init()
>     node = QoSPub()
>     try:
>         rclpy.spin(node)
>     except KeyboardInterrupt:
>         pass
>     finally:
>         node.destroy_node()
>         rclpy.shutdown()
> ```
> Add `"qos_pub = joint_sim.qos_pub:main"` to `setup.py`, rebuild (`colcon build --packages-select joint_sim --symlink-install`), then compare:
> ```bash
> ros2 run joint_sim qos_pub --ros-args -p reliability:=reliable
> ros2 topic info -v /imu/sim_rate && ros2 topic hz /imu/sim_rate
> ros2 run joint_sim qos_pub --ros-args -p reliability:=best_effort
> ros2 topic hz /imu/sim_rate --qos-reliability best_effort  # ~200 Hz
> ros2 topic hz /imu/sim_rate --qos-reliability reliable     # incompatible QoS -> 0 msgs
> ```
> **Expected:** Matching QoS hits ~200 Hz (`BEST_EFFORT` lowers Wi-Fi/Pi jitter); `BEST_EFFORT` pub + `RELIABLE` sub logs a warning and delivers 0 messages.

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

> [!check]- Solution — Ex 4
> ```bash
> source ~/ros2_ws/install/setup.bash
> ros2 run joint_sim joint_pub                                    # Terminal A
> mkdir -p ~/ros2_bags && cd ~/ros2_bags
> timeout 10s ros2 bag record -a -o joint_run && ros2 bag info joint_run  # Terminal B (MCAP, ~500 msgs)
> # Ctrl+C Terminal A; verify Publisher count: 0
> ros2 topic info /sim/joint_states
> ros2 run joint_sim joint_vel_sub                                # Terminal C
> ros2 bag play joint_run                                         # Terminal B (add --rate 0.5 for slow-mo)
> ```
> **Expected:** `Storage id: mcap`, ~10 s / ~500 msgs; `joint_vel_sub` prints identical `q`, `dq/dt`, `dt ≈ 20.0 ms` with no live publisher.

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
