# ROS 2 Jazzy Core (`ros2/ros2`)

**ROS 2** is the nervous system of modern robotics — gluing perception, planning, simulation, and real motors across separate processes (and across your **LOQ ↔ Raspberry Pi 5**!).

### Topics vs Services vs Actions

- **Topic (Pub/Sub):** Like a radio broadcast — continuous streams (camera frames at 30 Hz, IMU at 200 Hz, joint states at 500 Hz).
- **Service (Req/Res):** Like asking a waiter *"reset simulation"* — quick, blocking/one-shot.
- **Action (Goal/Feedback/Result):** Like ordering pizza delivery — *"walk to the kitchen"*, gives live progress feedback, can be **canceled** if a human steps in front!

**Read / clone:** [ROS 2 GitHub (`ros2/ros2`)](https://github.com/ros2/ros2) · [Official ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) · [Basic Concepts (Nodes, Topics, Services, Actions)](https://docs.ros.org/en/jazzy/Concepts/Basic.html)

### Daily milestones

- [ ] **Day 1 (~45 min) — Core Concepts, CLI & First Node:** Watch [Learn ROS 2 in 1 Hour — Crash Course](https://www.youtube.com/watch?v=0trcdQh0F7I) (first 30 min: architecture, DDS, nodes/topics) + [Start Your First ROS 2 Node](https://www.youtube.com/watch?v=c5DRTN2b2kY) (full walkthrough).
	- **Learn specifically:** Difference between Topics (pub/sub streams), Services (req/res), and Actions (goal/feedback/cancel); how `source /opt/ros/jazzy/setup.bash`, `ROS_DOMAIN_ID`, and `ros2` CLI introspection (`node`, `topic`, `service`, `interface`) work.
	- **Done when:** You can run **Ex 1** (`turtlesim` + `ros2 topic pub` + `rqt_graph`) without peeking at docs.
- [ ] **Day 2 (~55 min) — Pub/Sub, QoS & Workspaces:** Watch Kevin Wood's [Learn ROS 2: Beginner to Advanced Course (Concepts and Code)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) (first ~50 min: workspace layout, `rclpy` publisher/subscriber, parameters, and QoS reliability profiles).
	- **Learn specifically:** Why `colcon build --symlink-install` speeds up Python iteration, how `create_timer` drives fixed-rate loops, and when to pick `RELIABLE` (commands/states) vs `BEST_EFFORT` (high-rate camera/IMU streams).
	- **Done when:** You finish **Ex 2** (50 Hz joint angle publisher + finite-difference velocity subscriber) and **Ex 3** (QoS rate measurement).
- [ ] **Day 3 (~45 min) — Bags, Replay & Full Robot Context:** Watch the second half (bags, launch files, debugging) of Kevin Wood's [Learn ROS 2: Beginner to Advanced Course (Concepts and Code)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw), then skim [Articulated Robotics — Playlists](https://www.youtube.com/@ArticulatedRobotics/playlists) (*Getting Ready for ROS* & *Building a Mobile Robot*) and [Building Your First ROS 2 Robot Ep. 2](https://www.youtube.com/watch?v=Yfw8yvkbipw) to preview how nodes compose on a real robot.
	- **Learn specifically:** How `ros2 bag record` saves MCAP files with exact nanosecond timestamps so downstream nodes can be debugged deterministically offline.
	- **Done when:** You complete **Ex 4** — kill your live publisher and watch your subscriber print smooth velocities from the replayed bag.

### Try it — Linux LOQ

- [ ] **Ex 1 (CLI Mastery):** Install ROS 2 Jazzy (Ubuntu 24.04 or Docker) and complete the official *Beginner: CLI tools* tutorials (`turtlesim`, `rqt`, `ros2 node/topic/service`).

> [!check]- Solution — Ex 1
> ```bash
> # 1) Quick Docker option on any Linux host (or use native apt on Ubuntu 24.04)
> docker run -it --rm --net=host -e DISPLAY=$DISPLAY \
>   -v /tmp/.X11-unix:/tmp/.X11-unix osrf/ros:jazzy-desktop bash
>
> # Native Ubuntu 24.04 check (if installed via apt: ros-jazzy-desktop)
> source /opt/ros/jazzy/setup.bash
> ros2 --help
>
> # 2) Terminal A: start turtlesim
> ros2 run turtlesim turtlesim_node
>
> # 3) Terminal B: inspect graph, topics, services, and send one velocity command
> source /opt/ros/jazzy/setup.bash
> ros2 node list                       # /turtlesim
> ros2 topic list -t                   # /turtle1/cmd_vel [geometry_msgs/msg/Twist] ...
> ros2 topic echo /turtle1/pose --once
> ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist \
>   "{linear: {x: 1.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.0}}"
>
> # 4) Terminal C: call a service & visualize the node graph
> ros2 service list -t                 # /spawn, /clear, /reset, ...
> ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.5, name: 'bot2'}"
> rqt_graph
> ```
> **Expected output:** `turtlesim` draws a circle in Terminal A, `bot2` spawns at `(2.0, 2.0)`, and `rqt_graph` shows your CLI publisher connected to `/turtlesim` over `/turtle1/cmd_vel`. Press `Ctrl+C` in Terminal B to stop publishing.

- [ ] **Ex 2 (First Pub/Sub):** Write a Python publisher sending simulated joint angles (`sin(t)`) at 50 Hz and a subscriber computing angular velocity via finite differences.

> [!check]- Solution — Ex 2
> Create a ROS 2 Python package and add both nodes:
> ```bash
> mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
> ros2 pkg create --build-type ament_python joint_sim --dependencies rclpy sensor_msgs
> ```
>
> Save as `~/ros2_ws/src/joint_sim/joint_sim/joint_pub.py`:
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
>         self.timer = self.create_timer(1.0 / 50.0, self.tick)  # 50 Hz
>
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
>
> Save as `~/ros2_ws/src/joint_sim/joint_sim/joint_vel_sub.py`:
> ```python
> import math
> import rclpy
> from rclpy.node import Node
> from sensor_msgs.msg import JointState
>
> class JointVelSub(Node):
>     def __init__(self):
>         super().__init__("joint_vel_sub")
>         self.sub = self.create_subscription(JointState, "/sim/joint_states", self.cb, 10)
>         self.prev_t = None
>         self.prev_q = None
>         self.count = 0
>
>     def cb(self, msg: JointState):
>         t = msg.header.stamp.sec + msg.header.stamp.nanosec * 1e-9
>         q = msg.position[0]
>         if self.prev_t is not None and (t - self.prev_t) > 1e-6:
>             dt = t - self.prev_t
>             dq_dt = (q - self.prev_q) / dt
>             self.count += 1
>             if self.count % 25 == 0:  # log every ~0.5 s
>                 self.get_logger().info(
>                     f"q={q:+.3f} rad  dq/dt={dq_dt:+.3f} rad/s  dt={dt*1e3:.1f} ms"
>                 )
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
>
> Register entry points in `~/ros2_ws/src/joint_sim/setup.py` under `entry_points["console_scripts"]`:
> ```python
> "console_scripts": [
>     "joint_pub = joint_sim.joint_pub:main",
>     "joint_vel_sub = joint_sim.joint_vel_sub:main",
> ],
> ```
>
> Build and run in two terminals:
> ```bash
> cd ~/ros2_ws && colcon build --packages-select joint_sim --symlink-install
> source install/setup.bash
> # Terminal A:
> ros2 run joint_sim joint_pub
> # Terminal B:
> source ~/ros2_ws/install/setup.bash && ros2 run joint_sim joint_vel_sub
> ```
> **Expected output:** Every 0.5 s, Terminal B logs `q` oscillating in `[-1, +1]`, `dq/dt` matching `cos(t)` (leading `q` by 90°), and `dt≈20.0 ms`. Verify rate with `ros2 topic hz /sim/joint_states` → `average rate: ~50.000`.

- [ ] **Ex 3 (Latency & QoS):** Experiment with `RELIABLE` vs `BEST_EFFORT` QoS on a high-rate topic and measure actual Hz with `ros2 topic hz`.

> [!check]- Solution — Ex 3
> Save as `~/ros2_ws/src/joint_sim/joint_sim/qos_pub.py` (publish at 200 Hz with a selectable `reliability` parameter):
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
>             reliability=(
>                 ReliabilityPolicy.BEST_EFFORT
>                 if mode == "best_effort"
>                 else ReliabilityPolicy.RELIABLE
>             ),
>         )
>         self.pub = self.create_publisher(Float64, "/imu/sim_rate", qos)
>         self.seq = 0
>         self.timer = self.create_timer(1.0 / 200.0, self.tick)  # 200 Hz
>         self.get_logger().info(f"Publishing /imu/sim_rate with QoS={mode.upper()}")
>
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
>
> Add `"qos_pub = joint_sim.qos_pub:main"` to `setup.py`, rebuild (`colcon build --packages-select joint_sim --symlink-install`), and compare:
> ```bash
> # Test 1: RELIABLE publisher
> ros2 run joint_sim qos_pub --ros-args -p reliability:=reliable
> # Terminal B:
> ros2 topic info -v /imu/sim_rate
> ros2 topic hz /imu/sim_rate
>
> # Test 2: BEST_EFFORT publisher (restart qos_pub)
> ros2 run joint_sim qos_pub --ros-args -p reliability:=best_effort
> # Terminal B (must match sensor-data QoS, otherwise expect a warning/0 msgs!):
> ros2 topic hz /imu/sim_rate --qos-reliability best_effort
> # Also verify the incompatible QoS case:
> ros2 topic hz /imu/sim_rate --qos-reliability reliable
> ```
> **Expected result:** `ros2 topic hz` works on both compatible pairs (`~200 Hz`, slightly lower jitter with `BEST_EFFORT` over congested Wi-Fi/Pi links because DDS skips retransmits). Pairing a `BEST_EFFORT` publisher with a `RELIABLE` subscriber prints an incompatible-QoS warning and delivers **0 messages** — the classic #1 ROS 2 debugging gotcha!

- [ ] **Ex 4 (ROS 2 Bag):** Record 10 seconds with `ros2 bag record -a`, kill the publisher, and replay it into your subscriber!

> [!check]- Solution — Ex 4
> ```bash
> # Terminal A: run your 50 Hz publisher from Ex 2
> source ~/ros2_ws/install/setup.bash
> ros2 run joint_sim joint_pub
>
> # Terminal B: record all topics for 10 seconds (Jazzy stores MCAP by default)
> mkdir -p ~/ros2_bags && cd ~/ros2_bags
> timeout 10s ros2 bag record -a -o joint_run
>
> # Inspect what was recorded (confirm ~500 messages on /sim/joint_states)
> ros2 bag info joint_run
>
> # Kill joint_pub in Terminal A (Ctrl+C), then verify no live publisher exists:
> ros2 topic info /sim/joint_states   # Publisher count: 0
>
> # Terminal C: start your velocity subscriber
> source ~/ros2_ws/install/setup.bash
> ros2 run joint_sim joint_vel_sub
>
> # Terminal B: replay the recorded bag (add --rate 0.5 for slow-motion debugging)
> ros2 bag play joint_run
> ```
> **Expected output:** `ros2 bag info joint_run` shows `Duration: ~10s`, `Storage id: mcap`, and ~`500` messages on `/sim/joint_states`. During `ros2 bag play joint_run`, Terminal C prints the exact same `q`, `dq/dt`, and `dt≈20.0 ms` logs with **zero live publisher running**.

---

← [[Diffusion, Flow Matching & GenAI]]  |  **Next:** [[Modern C++ & CMake for Robotics]] — Drop those ROS 2 nodes into deterministic, low-latency Modern C++.
