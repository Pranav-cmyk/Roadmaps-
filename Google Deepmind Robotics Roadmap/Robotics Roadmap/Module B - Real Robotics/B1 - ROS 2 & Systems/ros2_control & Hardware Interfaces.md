# `ros2_control` & Hardware Interfaces

The superpower of `ros2_control` is **swap-without-rewriting**: the exact same controller code drives a simulated Gazebo/MuJoCo/Isaac robot today and real BLDC motors tomorrow just by swapping one `HardwareInterface` plugin!

### The Driver Pattern

- **Controllers** read `state_interfaces` (position, velocity, torque) and write `command_interfaces` (desired torque/position).
- **HardwareInterface** translates those numbers to either (a) simulator API or (b) CAN/USB motor commands.
Your brain (planning/RL) never cares whether it's talking to pixels or steel!

**Read / clone:** [`ros2_control` Jazzy Getting Started](https://control.ros.org/jazzy/doc/getting_started/getting_started.html) · [`ros2_control` Jazzy Demos (DiffBot, RRBot, 6-DOF)](https://control.ros.org/jazzy/doc/ros2_control_demos/doc/index.html) · [`gz_ros2_control` Integration Docs](https://control.ros.org/jazzy/doc/gz_ros2_control/doc/index.html)

### Daily milestones

- [ ] **Day 1 (~45 min) — Architecture & State/Command Interfaces:** Watch Articulated Robotics' [ros2_control Overview & Architecture](https://www.youtube.com/watch?v=4QKsDf1c4hc) (full video) + [Brian Douglas — PID Control: A Brief Introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0) to connect controller YAML gains to physical behavior.
	- **Learn specifically:** The exact loop executed by `controller_manager`: `read()` → `update()` → `write()`; how `state_interfaces` (read-only sensors) and `command_interfaces` (write-only actuators) decouple controllers from real motors.
	- **Done when:** You run **Ex 1** (`RRBot`) and see both `joint_state_broadcaster` and `forward_position_controller` reported as `active`.
- [ ] **Day 2 (~50 min) — Hands-On Setup, YAML & Live Switching:** Watch [ros2_control Hands-On Setup](https://www.youtube.com/watch?v=4VVrTCnxvSw) (full walkthrough: `<ros2_control>` URDF tags, controller YAML, and `spawner` nodes).
	- **Learn specifically:** Why two controllers cannot claim the same `command_interface` simultaneously, and how `ros2 control switch_controllers` atomically deactivates one and activates another without restarting the process.
	- **Done when:** You complete **Ex 2** and **Ex 3** — switch `position` ↔ `velocity` live and sketch your `SimpleFOC`/CAN `SystemInterface` skeleton.

### Try it

- [ ] **Ex 1 (Run RRBot Demo):** Install `ros-jazzy-ros2-control` and `ros-jazzy-ros2-controllers`, run the 2-joint `RRBot` demo, and list active controllers with `ros2 control list_controllers`.

> [!check]- Solution — Ex 1
> ```bash
> sudo apt update && sudo apt install -y \
>   ros-jazzy-ros2-control ros-jazzy-ros2-controllers \
>   ros-jazzy-ros2-control-demos ros-jazzy-xacro
>
> # Terminal A: launch the 2-joint RRBot demo (uses mock hardware interface)
> source /opt/ros/jazzy/setup.bash
> ros2 launch ros2_control_demo_example_1 rrbot.launch.py
>
> # Terminal B: inspect loaded controllers and hardware interfaces
> source /opt/ros/jazzy/setup.bash
> ros2 control list_controllers
> ros2 control list_hardware_interfaces
>
> # Send a joint position command (radians) to joint1 & joint2
> ros2 topic pub --once /forward_position_controller/commands \
>   std_msgs/msg/Float64MultiArray "{data: [0.5, -0.7]}"
> ```
> **Expected output:**
> - `ros2 control list_controllers` shows:
>   `joint_state_broadcaster  joint_state_broadcaster/JointStateBroadcaster  active`
>   `forward_position_controller  forward_command_controller/ForwardCommandController  active`
> - `ros2 control list_hardware_interfaces` shows `joint1/position` and `joint2/position` under **command interfaces [claimed]** and **state interfaces [available]**.
> - In RViz2, RRBot moves immediately to `[0.5, -0.7]` rad!

- [ ] **Ex 2 (Controller Switching):** Switch dynamically between two controllers (e.g., `position` ↔ `velocity` controller) without restarting the robot node!

> [!check]- Solution — Ex 2
> First define both controllers in `rrbot_controllers.yaml` (if using `example_1`, add a `forward_velocity_controller` block; or use `ros2_control_demo_example_1`'s built-in `switch_controllers` flow):
> ```yaml
> controller_manager:
>   ros__parameters:
>     update_rate: 100
>     joint_state_broadcaster:
>       type: joint_state_broadcaster/JointStateBroadcaster
>     forward_position_controller:
>       type: forward_command_controller/ForwardCommandController
>     forward_velocity_controller:
>       type: forward_command_controller/ForwardCommandController
>
> forward_position_controller:
>   ros__parameters:
>     joints: [joint1, joint2]
>     interface_name: position
>
> forward_velocity_controller:
>   ros__parameters:
>     joints: [joint1, joint2]
>     interface_name: velocity
> ```
>
> Load the second controller as **inactive**, then swap atomically with zero restart:
> ```bash
> # 1) Load & configure the velocity controller (do NOT activate yet)
> ros2 control load_controller --set-state inactive forward_velocity_controller
>
> # 2) Confirm position is active, velocity is inactive
> ros2 control list_controllers
>
> # 3) Atomically swap: deactivate position, activate velocity
> ros2 control switch_controllers \
>   --deactivate forward_position_controller \
>   --activate forward_velocity_controller
>
> # 4) Command joint velocities (rad/s)
> ros2 topic pub --rate 10 /forward_velocity_controller/commands \
>   std_msgs/msg/Float64MultiArray "{data: [0.3, -0.3]}"
>
> # 5) Swap back to position control
> ros2 control switch_controllers \
>   --deactivate forward_velocity_controller \
>   --activate forward_position_controller
> ```
> **Expected output:** `Successfully switched controllers`. Note that your hardware interface must export both `position` and `velocity` command interfaces (otherwise `switch_controllers` fails cleanly during resource claiming rather than silently overwriting commands!).

- [ ] **Ex 3 (Mock vs Sim):** Map out how your future real humanoid's `SimpleFOC`/CAN motor bus would plug into `SystemInterface::read()` and `SystemInterface::write()`.

> [!check]- Solution — Ex 3
> Minimal C++ `hardware_interface::SystemInterface` lifecycle mapping for a CAN / `SimpleFOC` BLDC actuator bus (e.g., SocketCAN `can0` on RPi 5):
> ```cpp
> #include <vector>
> #include "hardware_interface/system_interface.hpp"
> #include "hardware_interface/types/hardware_interface_type_values.hpp"
>
> class CanBldcSystem : public hardware_interface::SystemInterface {
> public:
>   hardware_interface::CallbackReturn on_init(const hardware_interface::HardwareInfo & info) override {
>     if (SystemInterface::on_init(info) != CallbackReturn::SUCCESS) return CallbackReturn::ERROR;
>     const size_t n = info_.joints.size();
>     pos_.assign(n, 0.0); vel_.assign(n, 0.0); eff_.assign(n, 0.0);
>     cmd_tau_.assign(n, 0.0);
>     can_ids_.assign(n, 0);
>     for (size_t i = 0; i < n; ++i) {
>       can_ids_[i] = std::stoi(info_.joints[i].parameters.at("can_id"));
>     }
>     return CallbackReturn::SUCCESS;
>   }
>
>   hardware_interface::CallbackReturn on_configure(const rclcpp_lifecycle::State &) override {
>     // Open SocketCAN socket (can0) or USB-serial SimpleFOC port once (non-RT!)
>     return CallbackReturn::SUCCESS;
>   }
>
>   std::vector<hardware_interface::StateInterface> export_state_interfaces() override {
>     std::vector<hardware_interface::StateInterface> out;
>     for (size_t i = 0; i < info_.joints.size(); ++i) {
>       out.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_POSITION, &pos_[i]);
>       out.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_VELOCITY, &vel_[i]);
>       out.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_EFFORT,   &eff_[i]);
>     }
>     return out;
>   }
>
>   std::vector<hardware_interface::CommandInterface> export_command_interfaces() override {
>     std::vector<hardware_interface::CommandInterface> out;
>     for (size_t i = 0; i < info_.joints.size(); ++i) {
>       out.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_EFFORT, &cmd_tau_[i]);
>     }
>     return out;
>   }
>
>   // Called at 500 Hz BEFORE controllers->update(): unpack latest encoder/current frames
>   hardware_interface::return_type read(const rclcpp::Time &, const rclcpp::Duration &) override {
>     for (size_t i = 0; i < can_ids_.size(); ++i) {
>       // Non-blocking SocketCAN recv() -> decode packed int16 q, dq, iq into pos_[i], vel_[i], eff_[i]
>     }
>     return hardware_interface::return_type::OK;
>   }
>
>   // Called at 500 Hz AFTER controllers->update(): clamp torque & transmit motor commands
>   hardware_interface::return_type write(const rclcpp::Time &, const rclcpp::Duration &) override {
>     for (size_t i = 0; i < can_ids_.size(); ++i) {
>       // Clamp cmd_tau_[i] to rated motor limit, check watchdog timeout, send CAN frame
>     }
>     return hardware_interface::return_type::OK;
>   }
>
> private:
>   std::vector<int> can_ids_;
>   std::vector<double> pos_, vel_, eff_, cmd_tau_;
> };
> ```
> **Key swap rule:** Your URDF simply swaps `<plugin>mock_components/GenericSystem</plugin>` → `<plugin>gz_ros2_control/GazeboSimSystem</plugin>` → `<plugin>my_hw/CanBldcSystem</plugin>`. **Zero** controller code changes! Keep `read()`/`write()` strictly non-blocking with a communication watchdog that zeros `cmd_tau_` if no CAN feedback arrives for >20 ms.

---

← [[URDF, TF2 & RViz2]]  |  **Next:** [[SLAM Toolbox & Nav2]] — Put the robot inside a map and let it navigate around obstacles autonomously.
