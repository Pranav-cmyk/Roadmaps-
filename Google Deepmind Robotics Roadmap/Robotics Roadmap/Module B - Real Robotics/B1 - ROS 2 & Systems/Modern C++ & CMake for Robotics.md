# Modern C++ & CMake for Robotics

*1-Week Module · Module B1 · Goal: Build deterministic, zero-GC-pause C++17/20 & CMake nodes for ROS 2 and MuJoCo control loops*

## 1. Introduction

Research prototypes use Python and PyTorch, but **production control loops** (at DeepMind, Figure, Boston Dynamics, and inside MuJoCo and `ros2_control`) run in **Modern C++ (C++17/20)** for predictable timing and zero garbage-collection pauses.

At **500 Hz** (one 2 ms tick every cycle), a single 15 ms Python **GC** (garbage collection) pause drops 7 ticks and topples a humanoid. Modern C++ avoids that with **RAII** (deterministic scope cleanup), stack allocation, and smart pointers (`std::unique_ptr`, `std::shared_ptr`).

**How this builds toward Sim → Humanoid:** Every real-time layer between your AI policy and a humanoid's actuators—`ros2_control`, `rclcpp`, and MuJoCo physics—runs in C++. Writing zero-allocation C++ now means your balance controller won't stall when it leaves simulation for real hardware.

**Read / clone:** [ROS 2 C++ Pub/Sub Tutorial](https://docs.ros.org/en/jazzy/Tutorials.html) *(Beginner Client Libraries — C++)* · [ROS 2 Composable Nodes & Real-Time Demos](https://docs.ros.org/en/jazzy/Tutorials/Demos.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Before diving into Day 1, compile and run this 10-line zero-allocation 1 kHz timing heartbeat—a taste of the jitter benchmark you'll complete by the end of the week:

```cpp
// quick_tick.cpp
#include <chrono>
#include <iostream>
int main() {
  using clk = std::chrono::steady_clock;
  auto next = clk::now();
  double max_us = 0.0;
  for (int i = 0; i < 500; ++i) {
    next += std::chrono::milliseconds(1);
    while (clk::now() < next) {}
    double us = std::chrono::duration<double, std::micro>(clk::now() - next).count();
    if (us > max_us) max_us = us;
  }
  std::cout << "500 ticks @ 1 kHz | max jitter = " << max_us << " us\n";
}
```
```bash
g++ -std=c++17 -O2 quick_tick.cpp -o quick_tick && ./quick_tick
```
**Expected output:** `500 ticks @ 1 kHz | max jitter = 0.8 us` (exact value varies slightly on non-RT Linux, typically `< 5 µs`).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — C++ Essentials: Refs, Const & RAII

- [ ] Watch [freeCodeCamp C++ Course](https://www.youtube.com/watch?v=vLnPwxZdW4Y) *(Part 1: selected refs/pointers & functions segments, ≤ 30 min)* and [The Cherno Intro](https://www.youtube.com/watch?v=18c3MTX0PK0).
- [ ] **Focus:** `const double&` (zero-copy read-only ref), stack vs heap, and **RAII** (scope-bound cleanup).
- [ ] **Done:** **Ex 2** compiles clean under `-Wall -Wextra -Werror`.

> **Why it matters:** A single accidental copy or heap allocation (`new`/`malloc`) inside a 500–1000 Hz loop can stall a real robot joint mid-step.

**Try it:**

- [ ] **Ex 2 (Smart Pointers & Const Ref):** Write a C++ `PIDController` (Proportional-Integral-Derivative feedback loop) class accepting `const double&` references and storing a pre-allocated buffer (zero `new`/`malloc` inside `update()`!).

> [!check]- Solution — Ex 2
> `pid_demo.cpp`:
> ```cpp
> #include <algorithm>
> #include <array>
> #include <cstddef>
> #include <iostream>
> #include <memory>
>
> template <std::size_t HistorySize = 1024>
> class PIDController {
> public:
>   PIDController(double kp, double ki, double kd, double u_max)
>     : kp_(kp), ki_(ki), kd_(kd), u_max_(u_max) {}
>   double update(const double & target, const double & meas, const double & dt) {
>     const double err = target - meas;
>     const double deriv = has_prev_ ? (err - prev_err_) / dt : 0.0;
>     const double candidate_i = integral_ + err * dt;
>     const double u_unsat = kp_ * err + ki_ * candidate_i + kd_ * deriv;
>     const double u = std::clamp(u_unsat, -u_max_, u_max_);
>     if (u == u_unsat || (err * u_unsat < 0.0)) integral_ = candidate_i;
>     prev_err_ = err; has_prev_ = true;
>     error_buf_[head_] = err;
>     head_ = (head_ + 1) % HistorySize;
>     return u;
>   }
>   const std::array<double, HistorySize> & history() const { return error_buf_; }
> private:
>   double kp_, ki_, kd_, u_max_, integral_{0.0}, prev_err_{0.0};
>   bool has_prev_{false};
>   std::array<double, HistorySize> error_buf_{};
>   std::size_t head_{0};
> };
>
> int main() {
>   auto pid = std::make_unique<PIDController<256>>(8.0, 2.0, 1.5, 15.0);
>   double y = 0.0, v = 0.0;
>   constexpr double dt = 0.01;
>   for (int i = 0; i < 400; ++i) {
>     const double u = pid->update(1.0, y, dt);
>     v += u * dt; y += v * dt;
>     if (i % 100 == 0 || i == 399)
>       std::cout << "t=" << i * dt << "s  y=" << y << "  u=" << u << "\n";
>   }
>   return 0;
> }
> ```
> ```bash
> g++ -std=c++17 -O2 -Wall -Wextra -Werror pid_demo.cpp -o pid_demo && ./pid_demo
> ```
> **Expected:** Zero warnings, zero heap allocations in `update()`, `y → ~1.0` by `t=3.99s`.

### Day 2 (~45 min) — Smart Pointers & Project Setup

- [ ] Watch [freeCodeCamp C++ Course](https://www.youtube.com/watch?v=vLnPwxZdW4Y) *(Part 2: classes/RAII/smart pointers segments, ≤ 30 min)* and [Project Setup](https://www.youtube.com/watch?v=5glH8dGoeCA).
- [ ] **Focus:** `std::unique_ptr` (sole-owner smart pointer), `std::shared_ptr` (used by ROS 2 callbacks), and pre-allocated `std::array` / `reserve`.
- [ ] **Done:** You can explain when to pick `std::unique_ptr` vs `std::shared_ptr` vs a plain reference in a control node.

> **Why it matters:** Smart pointers eliminate memory leaks and dangling pointers in long-running robot nodes without paying Python's GC pause penalty.

### Day 3 (~45 min) — Modern CMake & `ament_cmake`

- [ ] Watch [CMake Practical Guide](https://www.youtube.com/watch?v=IBgfeZME2Vw), skim [CMake Tutorial](https://www.youtube.com/watch?v=A735Y4kMIPM) *(first 20 min)* & [Modern CMake](https://www.youtube.com/watch?v=JnuqMEC7p9E) *(first 20 min)*.
- [ ] **Focus:** `add_executable`, `target_include_directories`, `ament_target_dependencies`, and `install(TARGETS ...)`.
- [ ] **Done:** `CMakeLists.txt` understood & **Ex 1** builds cleanly.

> **Why it matters:** Nearly every C++ robotics library (`rclcpp`, MuJoCo, `ros2_control`) builds with CMake — knowing target wiring saves hours of linker errors.

**Try it:**

- [ ] **Ex 1 (Port Your ROS 2 Node):** Rewrite your Python joint-angle publisher/subscriber from [[ROS 2 Jazzy Core]] in **C++** using `rclcpp` (ROS 2's C++ library), `CMakeLists.txt`, and `colcon build`.

> [!check]- Solution — Ex 1
> ```bash
> cd ~/ros2_ws/src
> ros2 pkg create --build-type ament_cmake joint_sim_cpp --dependencies rclcpp sensor_msgs
> ```
> `src/joint_pub.cpp`:
> ```cpp
> #include <chrono>
> #include <cmath>
> #include <memory>
> #include "rclcpp/rclcpp.hpp"
> #include "sensor_msgs/msg/joint_state.hpp"
> using namespace std::chrono_literals;
>
> class JointPub : public rclcpp::Node {
> public:
>   JointPub() : Node("joint_pub_cpp"), start_(this->now()) {
>     pub_ = this->create_publisher<sensor_msgs::msg::JointState>("/sim/joint_states", 10);
>     msg_.name = {"shoulder_pitch"};
>     msg_.position.resize(1);
>     timer_ = this->create_wall_timer(20ms, [this]() { tick(); });
>   }
> private:
>   void tick() {
>     const auto now = this->now();
>     msg_.header.stamp = now;
>     msg_.position[0] = std::sin((now - start_).seconds());
>     pub_->publish(msg_);
>   }
>   rclcpp::Time start_;
>   sensor_msgs::msg::JointState msg_;
>   rclcpp::Publisher<sensor_msgs::msg::JointState>::SharedPtr pub_;
>   rclcpp::TimerBase::SharedPtr timer_;
> };
>
> int main(int argc, char ** argv) {
>   rclcpp::init(argc, argv);
>   rclcpp::spin(std::make_shared<JointPub>());
>   rclcpp::shutdown();
>   return 0;
> }
> ```
> `src/joint_vel_sub.cpp`:
> ```cpp
> #include <memory>
> #include "rclcpp/rclcpp.hpp"
> #include "sensor_msgs/msg/joint_state.hpp"
>
> class JointVelSub : public rclcpp::Node {
> public:
>   JointVelSub() : Node("joint_vel_sub_cpp") {
>     sub_ = this->create_subscription<sensor_msgs::msg::JointState>(
>       "/sim/joint_states", 10,
>       [this](const sensor_msgs::msg::JointState::ConstSharedPtr msg) { cb(msg); });
>   }
> private:
>   void cb(const sensor_msgs::msg::JointState::ConstSharedPtr & msg) {
>     if (msg->position.empty()) return;
>     const double t = rclcpp::Time(msg->header.stamp).seconds();
>     const double q = msg->position[0];
>     if (has_prev_ && (t - prev_t_) > 1e-6) {
>       const double dt = t - prev_t_;
>       if (++count_ % 25 == 0)
>         RCLCPP_INFO(this->get_logger(), "q=%+.3f rad  dq/dt=%+.3f rad/s  dt=%.1f ms",
>                     q, (q - prev_q_) / dt, dt * 1e3);
>     }
>     prev_t_ = t; prev_q_ = q; has_prev_ = true;
>   }
>   bool has_prev_{false};
>   double prev_t_{0.0}, prev_q_{0.0};
>   size_t count_{0};
>   rclcpp::Subscription<sensor_msgs::msg::JointState>::SharedPtr sub_;
> };
>
> int main(int argc, char ** argv) {
>   rclcpp::init(argc, argv);
>   rclcpp::spin(std::make_shared<JointVelSub>());
>   rclcpp::shutdown();
>   return 0;
> }
> ```
> `CMakeLists.txt`:
> ```cmake
> cmake_minimum_required(VERSION 3.16)
> project(joint_sim_cpp)
> set(CMAKE_CXX_STANDARD 17)
> set(CMAKE_CXX_STANDARD_REQUIRED ON)
> if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
>   add_compile_options(-Wall -Wextra -Wpedantic)
> endif()
> find_package(ament_cmake REQUIRED)
> find_package(rclcpp REQUIRED)
> find_package(sensor_msgs REQUIRED)
> add_executable(joint_pub src/joint_pub.cpp)
> ament_target_dependencies(joint_pub rclcpp sensor_msgs)
> add_executable(joint_vel_sub src/joint_vel_sub.cpp)
> ament_target_dependencies(joint_vel_sub rclcpp sensor_msgs)
> install(TARGETS joint_pub joint_vel_sub DESTINATION lib/${PROJECT_NAME})
> ament_package()
> ```
> ```bash
> cd ~/ros2_ws && colcon build --packages-select joint_sim_cpp && source install/setup.bash
> ros2 run joint_sim_cpp joint_pub      # Terminal A
> ros2 run joint_sim_cpp joint_vel_sub  # Terminal B
> ```
> **Expected:** Zero warnings; `dt=20.0 ms`, `dq/dt ≈ cos(t)`. Interoperates directly with the Python `joint_vel_sub` over DDS.

### Day 4 (~45 min) — `rclcpp` & Jitter Bench

- [ ] Port your [[ROS 2 Jazzy Core]] Python node to C++ using `rclcpp` (ROS 2 C++ client library) and benchmark loop jitter vs Python.
- [ ] **Focus:** monotonic `std::chrono::steady_clock` & `p99`/`max` latency spikes.
- [ ] **Done:** **Ex 1** & **Ex 3** complete with `p50`/`p99`/`max` recorded.

> **Why it matters:** Measuring real tail latency (`p99`/`max`) turns "C++ is faster" from a slogan into hard timing data you can verify on your own machine.

**Try it:**

- [ ] **Ex 3 (Benchmark Loop Jitter):** Measure max/`p99` (worst 1%) loop latency of a 1 kHz control loop in Python vs C++ over 10,000 ticks and compare worst-case spikes.

> [!check]- Solution — Ex 3
> `jitter_bench.py`:
> ```python
> import time
> import numpy as np
>
> N, period_ns = 10_000, 1_000_000
> jitter_us = np.empty(N, dtype=np.float64)
> next_t = time.perf_counter_ns()
> for i in range(N):
>     next_t += period_ns
>     while time.perf_counter_ns() < next_t:
>         pass
>     jitter_us[i] = (time.perf_counter_ns() - next_t) / 1e3
> print(f"Python | p50={np.percentile(jitter_us, 50):.2f} us  p99={np.percentile(jitter_us, 99):.2f} us  max={jitter_us.max():.2f} us")
> ```
> `jitter_bench.cpp`:
> ```cpp
> #include <algorithm>
> #include <array>
> #include <chrono>
> #include <iostream>
>
> int main() {
>   using clock = std::chrono::steady_clock;
>   constexpr int N = 10000;
>   constexpr auto period = std::chrono::microseconds(1000);
>   std::array<double, N> jitter_us{};
>   auto next_t = clock::now();
>   for (int i = 0; i < N; ++i) {
>     next_t += period;
>     while (clock::now() < next_t) {}
>     jitter_us[i] = std::chrono::duration<double, std::micro>(clock::now() - next_t).count();
>   }
>   std::sort(jitter_us.begin(), jitter_us.end());
>   std::cout << "C++    | p50=" << jitter_us[N / 2] << " us  p99=" << jitter_us[static_cast<int>(N * 0.99)]
>             << " us  max=" << jitter_us[N - 1] << " us\n";
>   return 0;
> }
> ```
> ```bash
> python3 jitter_bench.py
> g++ -std=c++17 -O2 jitter_bench.cpp -o jitter_bench && ./jitter_bench
> ```
> **Expected:** Non-RT Linux: C++ `p50 ~0.1–0.5 µs`, `p99 ~1–5 µs`; Python `p99`/`max` 5–50× higher (add `tmp = [0] * 10_000` in Python loop to trigger GC spikes).

### Day 5 (~25 min) — Review & C++ ↔ Python Interop Check

- [ ] Run your Python `joint_vel_sub` alongside the C++ `joint_pub` over DDS and confirm identical `dt ≈ 20.0 ms` and `dq/dt ≈ cos(t)`.
- [ ] **Focus:** strict warnings (`-Wall -Wextra -Wpedantic`), zero heap allocations in hot loops, and target-based CMake hygiene.
- [ ] **Done:** Week 1 artifact checklist signed off before moving to URDF & TF2.

> **Why it matters:** Real robotics stacks mix Python (AI policies, tooling) with C++ (control, hardware drivers) seamlessly over DDS—proving both talk cleanly locks in the pattern.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `C++17/20` | Modern C++ language versions (2017 and 2020) with safer memory tools and cleaner syntax |
| `GC` | Garbage Collection — automatic background memory cleanup (like Python's) that causes sudden pauses |
| `Hz` | Hertz (cycles per second); `500 Hz` = 500 loop updates every second |
| `ms` / `µs` (`us`) | Milliseconds (thousandths of a second) / microseconds (millionths of a second) |
| `RAII` | Resource Acquisition Is Initialization — tying memory or device cleanup to a variable's scope so it happens deterministically |
| `const double&` | Read-only reference to a decimal number — avoids copying data and prevents accidental edits |
| `std::unique_ptr` / `std::shared_ptr` | Smart pointers that free memory automatically (sole owner vs shared ownership) |
| `SharedPtr` / `ConstSharedPtr` | ROS 2 shorthand aliases for `std::shared_ptr` (writable vs read-only shared message) |
| `std::array` / `reserve` | Fixed-size stack buffer / pre-allocating memory ahead of time so loops never stall on the heap |
| `new` / `malloc` | Manual heap memory requests that can cause unpredictable stalls in real-time loops |
| `CMake` / `CMakeLists.txt` | Build-system generator and its config file listing how to compile and link C++ code |
| `ament_cmake` | ROS 2's CMake helper layer for building and installing C++ robot packages |
| `colcon build` | ROS 2's command-line builder that compiles packages in your workspace |
| `rclcpp` | ROS 2's official C++ client library for nodes, publishers, subscribers, and timers |
| `DDS` | Data Distribution Service — the peer-to-peer messaging layer underneath ROS 2 |
| `Pub/Sub` | Publish/Subscribe — one-way streaming pattern between senders and listeners on named topics |
| `ros2_control` | ROS 2's standard hardware abstraction and controller framework |
| `MuJoCo` | Fast physics simulator widely used in robotics and RL research |
| `RCLCPP_INFO` | ROS 2 C++ logging macro that prints timestamped info lines |
| `std::chrono::steady_clock` | Monotonic C++ clock that only moves forward, safe for measuring elapsed durations |
| `p50` / `p99` / `max` | Latency percentiles: median (50%), worst 1% (99%), and single worst spike |
| `jitter` | Timing drift — how late a loop wakes up compared to its ideal scheduled tick |
| `RT` (Non-RT Linux) | Real-Time — standard desktop Linux isn't strict real-time, so rare OS spikes still appear |
| `q` / `dq/dt` / `dt` | Joint angle (`rad`) / joint angular velocity (`rad/s`) / time step between samples |
| `rad` / `rad/s` | Radians (angle unit; π rad = 180°) / radians per second (rotational speed) |
| `PID` | Proportional-Integral-Derivative controller — classic feedback loop driving error to zero |
| `kp` / `ki` / `kd` / `u_max` | PID tuning gains (proportional, integral, derivative) and max actuator output clamp |
| `-Wall -Wextra -Werror` | Compiler flags enabling strict warnings (`-Wpedantic` too) and treating warnings as errors |
| `-O2` | Compiler optimization level producing fast, realistic runtime performance |

---

## 5. Next Module

← [[ROS 2 Jazzy Core]]  |  **Next:** [[URDF, TF2 & RViz2]] — Describe physical robot bodies, joints, and live frame trees.
