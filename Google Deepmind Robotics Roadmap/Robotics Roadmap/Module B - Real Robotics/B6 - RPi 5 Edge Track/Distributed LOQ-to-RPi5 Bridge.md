# Distributed LOQ ↔ RPi 5 Control Bridge (Stage 2!)

**Hardware-in-the-Loop (HIL) without buying motors!** Your **LOQ** pretends to be the physical world (running **MuJoCo** physics), while your **RPi 5** acts as the real onboard robot brain reading sensor topics and sending torque commands back over LAN!

### Split Architecture

```
[LOQ Workstation]                          [Raspberry Pi 5 (SSH)]
  MuJoCo Physics  --- /joint_state (DDS) --->   PID / MPC Controller
                  <-- /joint_cmd   (DDS) ----
```
Real robots experience network jitter & packet delay. Running the controller on the Pi exposes those real-world timing bugs **before you ever break a real servo!**

**Read / clone:** [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco) · [ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html)

### Watch & learn

1. **Multi-Machine ROS 2 Basics:** Review [Learn ROS 2 in 1 Hour — Crash Course](https://www.youtube.com/watch?v=0trcdQh0F7I) and [Start Your First ROS 2 Node](https://www.youtube.com/watch?v=c5DRTN2b2kY) (focusing on `ROS_DOMAIN_ID` and DDS discovery).
2. **Real-Time Transport Comparison:** For non-ROS telemetry (like Gaurav's startup edge box), compare with [How WebSockets Work — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8).

### Try it — Portfolio Stage 2

- [ ] **Ex 1 (Wire the Loop):** Publish cart-pole or 2-link arm `qpos/qvel` from MuJoCo on LOQ, compute PID torques on RPi 5, and send `ctrl` back to MuJoCo!
- [ ] **Ex 2 (Measure Round-Trip Delay):** Stamp messages with timestamps and plot round-trip latency distribution (**Wi-Fi vs Ethernet**).
- [ ] **Ex 3 (Fault Tolerance):** Unplug/throttle the Pi network for 300 ms — add a **watchdog timeout** in MuJoCo so the robot safely zeroes torque (`safe-stop`) instead of holding a stale dangerous command!

---

← [[Headless RPi 5 ROS 2 Setup]]  |  **Next:** [[ARM64 Edge Vision Benchmarking]] — Profile and quantize vision models to fit real ARM64 edge latency budgets.
