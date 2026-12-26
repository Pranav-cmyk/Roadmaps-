# `ros2_control` & Hardware Interfaces

`ros2_control` lets the same controller drive Gazebo/MuJoCo/Isaac today and real BLDC motors tomorrow by swapping one `HardwareInterface` plugin.

### The Driver Pattern

- **Controllers** read `state_interfaces` (pos, vel, torque) and write `command_interfaces` (desired torque/pos).
- **HardwareInterface** translates those to a simulator API or CAN/USB motor commands.

**Read / clone:** [`ros2_control` Jazzy Getting Started](https://control.ros.org/jazzy/doc/getting_started/getting_started.html) · [`ros2_control` Jazzy Demos (DiffBot, RRBot, 6-DOF)](https://control.ros.org/jazzy/doc/ros2_control_demos/doc/index.html) · [`gz_ros2_control` Integration Docs](https://control.ros.org/jazzy/doc/gz_ros2_control/doc/index.html)

### Daily milestones

- [ ] **Day 1 (~45 min) — Architecture & Interfaces:** [ros2_control Overview](https://www.youtube.com/watch?v=4QKsDf1c4hc) + [Brian Douglas PID Intro](https://www.youtube.com/watch?v=UR0hOmjaHp0). *Focus:* `read() → update() → write()` loop, `state_interfaces` vs `command_interfaces`. *Done:* **Ex 1** (`RRBot`) lists both controllers `active`.
- [ ] **Day 2 (~50 min) — YAML & Live Switching:** [ros2_control Hands-On Setup](https://www.youtube.com/watch?v=4VVrTCnxvSw). *Focus:* exclusive command-interface claiming & atomic `switch_controllers`. *Done:* **Ex 2** (`position ↔ velocity` live swap) & **Ex 3** (`SystemInterface` skeleton).

### Try it

- [ ] **Ex 1 (Run RRBot Demo):** Install `ros-jazzy-ros2-control` and `ros-jazzy-ros2-controllers`, run the 2-joint `RRBot` demo, and list active controllers with `ros2 control list_controllers`.

> [!check]- Solution — Ex 1
> ```bash
> sudo apt update && sudo apt install -y \
>   ros-jazzy-ros2-control ros-jazzy-ros2-controllers \
>   ros-jazzy-ros2-control-demos ros-jazzy-xacro
> source /opt/ros/jazzy/setup.bash
> ros2 launch ros2_control_demo_example_1 rrbot.launch.py  # Terminal A
> # Terminal B:
> source /opt/ros/jazzy/setup.bash
> ros2 control list_controllers
> ros2 control list_hardware_interfaces
> ros2 topic pub --once /forward_position_controller/commands \
>   std_msgs/msg/Float64MultiArray "{data: [0.5, -0.7]}"
> ```
> **Expected:** `joint_state_broadcaster` and `forward_position_controller` `active`; `joint1/2/position` claimed; RRBot moves to `[0.5, -0.7]` rad in RViz2.

- [ ] **Ex 2 (Controller Switching):** Switch dynamically between two controllers (e.g., `position` ↔ `velocity` controller) without restarting the robot node!

> [!check]- Solution — Ex 2
> Define both in `rrbot_controllers.yaml`:
> ```yaml
> controller_manager:
>   ros__parameters:
>     update_rate: 100
>     joint_state_broadcaster: { type: joint_state_broadcaster/JointStateBroadcaster }
>     forward_position_controller: { type: forward_command_controller/ForwardCommandController }
>     forward_velocity_controller: { type: forward_command_controller/ForwardCommandController }
> forward_position_controller:
>   ros__parameters: { joints: [joint1, joint2], interface_name: position }
> forward_velocity_controller:
>   ros__parameters: { joints: [joint1, joint2], interface_name: velocity }
> ```
> ```bash
> ros2 control load_controller --set-state inactive forward_velocity_controller
> ros2 control list_controllers
> ros2 control switch_controllers --deactivate forward_position_controller --activate forward_velocity_controller
> ros2 topic pub --rate 10 /forward_velocity_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.3, -0.3]}"
> ros2 control switch_controllers --deactivate forward_velocity_controller --activate forward_position_controller
> ```
> **Expected:** `Successfully switched controllers` (hardware interface must export both `position` and `velocity` command interfaces).

- [ ] **Ex 3 (Mock vs Sim):** Map out how your future real humanoid's `SimpleFOC`/CAN motor bus would plug into `SystemInterface::read()` and `SystemInterface::write()`.

> [!check]- Solution — Ex 3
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
>     cmd_tau_.assign(n, 0.0); can_ids_.assign(n, 0);
>     for (size_t i = 0; i < n; ++i)
>       can_ids_[i] = std::stoi(info_.joints[i].parameters.at("can_id"));
>     return CallbackReturn::SUCCESS;
>   }
>   hardware_interface::CallbackReturn on_configure(const rclcpp_lifecycle::State &) override {
>     // Open SocketCAN (can0) or USB-serial SimpleFOC once (non-RT)
>     return CallbackReturn::SUCCESS;
>   }
>   std::vector<hardware_interface::StateInterface> export_state_interfaces() override {
>     std::vector<hardware_interface::StateInterface> out;
>     for (size_t i = 0; i < info_.joints.size(); ++i) {
>       out.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_POSITION, &pos_[i]);
>       out.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_VELOCITY, &vel_[i]);
>       out.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_EFFORT, &eff_[i]);
>     }
>     return out;
>   }
>   std::vector<hardware_interface::CommandInterface> export_command_interfaces() override {
>     std::vector<hardware_interface::CommandInterface> out;
>     for (size_t i = 0; i < info_.joints.size(); ++i)
>       out.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_EFFORT, &cmd_tau_[i]);
>     return out;
>   }
>   hardware_interface::return_type read(const rclcpp::Time &, const rclcpp::Duration &) override {
>     // Non-blocking recv(): unpack int16 q, dq, iq into pos_, vel_, eff_
>     return hardware_interface::return_type::OK;
>   }
>   hardware_interface::return_type write(const rclcpp::Time &, const rclcpp::Duration &) override {
>     // Clamp cmd_tau_, enforce watchdog (>20 ms stale -> zero torque), send CAN frames
>     return hardware_interface::return_type::OK;
>   }
> private:
>   std::vector<int> can_ids_;
>   std::vector<double> pos_, vel_, eff_, cmd_tau_;
> };
> ```
> **Swap rule:** Change `<plugin>` in URDF (`mock_components/GenericSystem` → `gz_ros2_control/GazeboSimSystem` → `my_hw/CanBldcSystem`) with zero controller edits.

---

← [[URDF, TF2 & RViz2]]  |  **Next:** [[SLAM Toolbox & Nav2]] — Put the robot inside a map and let it navigate around obstacles autonomously.
