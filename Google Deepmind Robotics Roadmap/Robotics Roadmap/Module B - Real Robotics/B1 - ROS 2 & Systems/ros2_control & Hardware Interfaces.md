# `ros2_control` & Hardware Interfaces

*1-Week Module · Module B1 · Goal: Swap seamlessly between mock, simulated, and real CAN/BLDC motors behind one controller interface*

## 1. Introduction

`ros2_control` separates control math from motor hardware, so the same controller can drive Gazebo, MuJoCo, or Isaac today and real **BLDC** (brushless DC) motors tomorrow by swapping one `HardwareInterface` plugin.

- **Controllers** read `state_interfaces` (position, velocity, torque) and write `command_interfaces` (desired torque or position).
- **HardwareInterface** translates those values into a simulator API or **CAN** (Controller Area Network) / USB motor commands.

**How this builds toward Sim → Humanoid:** Sim-to-real deployment only stays clean if your control loop doesn't care whether `joint1` is a physics joint in Gazebo or a real BLDC actuator on `can0`. `ros2_control` enforces that boundary.

**Read / clone:** [`ros2_control` Jazzy Getting Started](https://control.ros.org/jazzy/doc/getting_started/getting_started.html) · [`ros2_control` Jazzy Demos (DiffBot, RRBot, 6-DOF)](https://control.ros.org/jazzy/doc/ros2_control_demos/doc/index.html) · [`gz_ros2_control` Integration Docs](https://control.ros.org/jazzy/doc/gz_ros2_control/doc/index.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Inspect live hardware interfaces and move the 2-joint RRBot demo in 3 lines:

```bash
source /opt/ros/jazzy/setup.bash
ros2 control list_controllers
ros2 topic pub --once /forward_position_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.5, -0.7]}"
```
**Expected output:** `joint_state_broadcaster` and `forward_position_controller` print `active`, and RRBot moves to `[0.5, -0.7]` rad in RViz2.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Architecture & Interfaces

- [ ] Watch [ros2_control Overview](https://www.youtube.com/watch?v=4QKsDf1c4hc) + [Brian Douglas PID Intro](https://www.youtube.com/watch?v=UR0hOmjaHp0).
- [ ] **Focus:** `read() → update() → write()` loop and `state_interfaces` vs `command_interfaces`.
- [ ] **Done:** **Ex 1** (`RRBot`) lists both controllers `active`.

> **Why it matters:** Once your controller only talks to generic interfaces, sim-to-real hardware swaps stop requiring controller rewrites.

**Try it:**

- [ ] **Ex 1 (Run RRBot Demo):** Install `ros-jazzy-ros2-control` and `ros-jazzy-ros2-controllers`, run the 2-joint `RRBot` (Revolute-Revolute Robot) demo, and list active controllers with `ros2 control list_controllers`.

> **Solution (Solution — Ex 1):** [[ros2_control & Hardware Interfaces — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — YAML Config & Live Switching

- [ ] Watch [ros2_control Hands-On Setup](https://www.youtube.com/watch?v=4VVrTCnxvSw).
- [ ] **Focus:** exclusive command-interface claiming & atomic `switch_controllers`.
- [ ] **Done:** **Ex 2** (`position ↔ velocity` live swap) completes without restarting the node.

> **Why it matters:** Exclusive ownership guarantees two controllers never fight over the same motor torque at the same millisecond.

**Try it:**

- [ ] **Ex 2 (Controller Switching):** Switch dynamically between two controllers (e.g., `position` ↔ `velocity` controller) without restarting the robot node!

> **Solution (Solution — Ex 2):** [[ros2_control & Hardware Interfaces — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~45 min) — Hardware Interfaces (`SystemInterface`)

- [ ] **Focus:** `on_init`, `on_configure` (non-RT setup), `export_state_interfaces`, `export_command_interfaces`, `read()`, and `write()`.
- [ ] **Done:** **Ex 3** (`CanBldcSystem` skeleton) mapped out for your future actuator bus.

> **Why it matters:** Keeping blocking OS calls (opening `can0` sockets) inside `on_configure()` ensures your real-time `read()/write()` loop stays fast and deterministic.

**Try it:**

- [ ] **Ex 3 (Mock vs Sim):** Map out how your future real humanoid's `SimpleFOC` (BLDC motor firmware) / **CAN** (Controller Area Network) motor bus would plug into `SystemInterface::read()` and `SystemInterface::write()`.

> **Solution (Solution — Ex 3):** [[ros2_control & Hardware Interfaces — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~25 min) — Safety Watchdogs & Plugin Swaps

- [ ] Review torque clamping (`cmd_tau_`) and watchdog timeouts (`> 20 ms` stale command → zero torque) inside `write()`.
- [ ] **Focus:** verifying your URDF `<ros2_control>` plugin swap rule (`mock → Gazebo → real CAN`).
- [ ] **Done:** short safety checklist jotted down for future hardware tests.

> **Why it matters:** On real BLDC actuators, a crashed high-level Python policy must never leave the last commanded torque latched on the motors.

### Day 5 (~20 min) — Integration Review

- [ ] Re-verify `ros2 control list_hardware_interfaces` shows clean separation of read-only states vs exclusive commands.
- [ ] **Focus:** how `gz_ros2_control` and `controller_manager` connect to Nav2 next.
- [ ] **Done:** Ready to put a robot in a map and drive autonomously!

> **Why it matters:** Every mobile robot and humanoid stack you'll touch pairs `ros2_control` with higher-level navigation or whole-body planners.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ros2_control` | ROS 2's standard framework separating controllers from simulators or real motor drivers |
| `BLDC` | Brushless DC motor — high-efficiency electric actuator used in modern robot joints |
| `HardwareInterface` / `SystemInterface` | C++ plugin translating generic controller values to a simulator or real motor bus |
| `state_interfaces` | Read-only sensor measurements exposed by hardware (position, velocity, effort) |
| `command_interfaces` | Writable motor targets claimed exclusively by one active controller at a time |
| `read() → update() → write()` | Real-time cycle: read sensors, run controller math, write actuator commands |
| `controller_manager` | Core node running the loop, loading plugins, and switching controllers live |
| `YAML` | Human-readable config file listing controllers, update rate (`Hz`), and joint names |
| `URDF` / `xacro` | Robot description XML and macro tool declaring `<ros2_control>` plugin tags |
| `RRBot` | Revolute-Revolute Robot — simple 2-joint demo arm bundled with `ros2_control_demos` |
| `JointStateBroadcaster` | Read-only controller publishing live hardware states to `/joint_states` |
| `ForwardCommandController` | Pass-through controller writing topic values straight to a command interface |
| `gz_ros2_control` | Plugin connecting `ros2_control` to Gazebo Sim |
| `SimpleFOC` | Open-source Field-Oriented Control firmware for smooth BLDC motor control |
| `CAN` / `SocketCAN` (`can0`) | Controller Area Network — differential wiring bus for motors, exposed as `can0` on Linux |
| `q` / `dq` / `iq` | Joint angle, joint velocity, and motor quadrature current (proportional to torque) |
| `cmd_tau_` / `effort` | Commanded joint torque (`τ`, Newton-meters) |
| `HW_IF_POSITION` / `VELOCITY` / `EFFORT` | Standard `ros2_control` labels naming position, velocity, and torque interfaces |
| `non-RT` | Non-Real-Time lifecycle hooks (like `on_configure()`) safe for slow OS calls like opening sockets |
| `watchdog` | Safety timer zeroing motor torque if fresh commands stop arriving (e.g., `> 20 ms` old) |
| `int16` | 16-bit signed integer packed tightly into CAN bus frames |

---

## 5. Next Module

← [[URDF, TF2 & RViz2]]  |  **Next:** [[SLAM Toolbox & Nav2]] — Put the robot inside a map and let it navigate around obstacles autonomously.
