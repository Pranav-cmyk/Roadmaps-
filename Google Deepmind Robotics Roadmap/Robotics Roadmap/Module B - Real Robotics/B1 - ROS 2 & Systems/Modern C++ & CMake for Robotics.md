# Modern C++ & CMake for Robotics

Research prototypes happen in Python/PyTorch. **Production robot loops** (Figure, DeepMind, Boston Dynamics, MuJoCo internals, `ros2_control`) run in **Modern C++ (C++17/20)** for deterministic latency and zero garbage-collection pauses!

### Why Real-Time Loops Hate Python GC

Imagine balancing a humanoid at **500 Hz** (one loop every **2 milliseconds**).
If Python's garbage collector pauses for 15 ms to free memory, the robot misses 7 control ticks and falls face-first! C++ uses **RAII** (deterministic cleanup when variables go out of scope), stack allocation, and smart pointers (`std::unique_ptr`, `std::shared_ptr`).

**Read / clone:** [ROS 2 C++ Pub/Sub Tutorial](https://docs.ros.org/en/jazzy/Tutorials.html) *(Beginner Client Libraries — C++)* · [ROS 2 Composable Nodes & Real-Time Demos](https://docs.ros.org/en/jazzy/Tutorials/Demos.html)

### Watch & learn

1. **Fast C++ Foundations:** If C++ feels rusty, run [C++ Tutorial for Beginners — Full 4h Course (freeCodeCamp)](https://www.youtube.com/watch?v=vLnPwxZdW4Y) and supplement key concepts (pointers, classes, memory, smart pointers) with [The Cherno — Welcome to C++](https://www.youtube.com/watch?v=18c3MTX0PK0) and [How to Properly Setup C++ Projects](https://www.youtube.com/watch?v=5glH8dGoeCA).
2. **Modern CMake (No Guesswork):** Watch [CMake FULL Practical Guide](https://www.youtube.com/watch?v=IBgfeZME2Vw) followed by [The Only CMake Tutorial You Will Ever Need](https://www.youtube.com/watch?v=A735Y4kMIPM) and [How to: Modern CMake](https://www.youtube.com/watch?v=JnuqMEC7p9E) — everything `ament_cmake` expects will suddenly make sense.

### Try it

- [ ] **Ex 1 (Port Your ROS 2 Node):** Rewrite your Python joint-angle publisher/subscriber from [[ROS 2 Jazzy Core]] in **C++** using `rclcpp`, `CMakeLists.txt`, and `colcon build`.
- [ ] **Ex 2 (Smart Pointers & Const Ref):** Write a C++ `PIDController` class accepting `const double&` references and storing a pre-allocated buffer (zero `new`/`malloc` inside `update()`!).
- [ ] **Ex 3 (Benchmark Loop Jitter):** Measure max/p99 loop latency of a 1 kHz control loop in Python vs C++ over 10,000 ticks and compare worst-case spikes.

---

← [[ROS 2 Jazzy Core]]  |  **Next:** [[URDF, TF2 & RViz2]] — Describe physical robot bodies, joints, and live frame trees.
