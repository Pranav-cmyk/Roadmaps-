# `ros2_control` & Hardware Interfaces

The superpower of `ros2_control` is **swap-without-rewriting**: the exact same controller code drives a simulated Gazebo/MuJoCo/Isaac robot today and real BLDC motors tomorrow just by swapping one `HardwareInterface` plugin!

### The Driver Pattern

- **Controllers** read `state_interfaces` (position, velocity, torque) and write `command_interfaces` (desired torque/position).
- **HardwareInterface** translates those numbers to either (a) simulator API or (b) CAN/USB motor commands.
Your brain (planning/RL) never cares whether it's talking to pixels or steel!

**Read / clone:** [`ros2_control` Jazzy Getting Started](https://control.ros.org/jazzy/doc/getting_started/getting_started.html) · [`ros2_control` Jazzy Demos (DiffBot, RRBot, 6-DOF)](https://control.ros.org/jazzy/doc/ros2_control_demos/doc/index.html) · [`gz_ros2_control` Integration Docs](https://control.ros.org/jazzy/doc/gz_ros2_control/doc/index.html)

### Watch & learn

1. **Core Architecture (Must-Watch Pair):** Follow Articulated Robotics' two-part walkthrough — [ros2_control Overview & Architecture](https://www.youtube.com/watch?v=4QKsDf1c4hc) and [ros2_control Hands-On Setup](https://www.youtube.com/watch?v=4VVrTCnxvSw).
2. **Control Loop Context:** Pair this with [Brian Douglas — PID Control: A Brief Introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0) so the controller parameters inside your YAML make physical sense.

### Try it

- [ ] **Ex 1 (Run RRBot Demo):** Install `ros-jazzy-ros2-control` and `ros-jazzy-ros2-controllers`, run the 2-joint `RRBot` demo, and list active controllers with `ros2 control list_controllers`.
- [ ] **Ex 2 (Controller Switching):** Switch dynamically between two controllers (e.g., `position` ↔ `velocity` controller) without restarting the robot node!
- [ ] **Ex 3 (Mock vs Sim):** Map out how your future real humanoid's `SimpleFOC`/CAN motor bus would plug into `SystemInterface::read()` and `SystemInterface::write()`.

---

← [[URDF, TF2 & RViz2]]  |  **Next:** [[SLAM Toolbox & Nav2]] — Put the robot inside a map and let it navigate around obstacles autonomously.
