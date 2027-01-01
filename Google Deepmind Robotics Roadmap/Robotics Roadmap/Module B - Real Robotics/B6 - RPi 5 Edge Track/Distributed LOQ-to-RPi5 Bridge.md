# Distributed LOQ ↔ RPi 5 Control Bridge (Stage 2!)

*1-Week Module · Module B6 — RPi 5 Edge Track · Goal: Close a Hardware-in-the-Loop (HIL) MuJoCo ↔ RPi 5 control bridge over DDS, measure real latency jitter, and add a safe-stop watchdog.*

---

## 1. Introduction

This is **Hardware-in-the-Loop (`HIL`) without buying motors**: your **LOQ** laptop runs **MuJoCo** physics while your **Raspberry Pi 5** runs the onboard controller over your local network (`LAN`). It exposes real Wi-Fi/Ethernet delay and packet jitter before you ever risk physical hardware.

**How this builds toward Sim → Humanoid:** Real humanoids rarely fail because of clean simulation math—they fail because of dropped packets, Wi-Fi jitter, and stale motor commands. Closing a real distributed loop between your workstation simulator and your onboard Pi proves your control architecture survives real-world networking faults before you ever bolt on expensive actuators.

---

## 2. Quickstart — Jump Straight to What We're Building

Here is the split architecture and the 3-line proportional-derivative law the RPi 5 runs to keep the simulated MuJoCo cart-pole upright over the network:

```
[LOQ Workstation]                          [Raspberry Pi 5 (SSH)]
  MuJoCo Physics  --- /joint_state (DDS) --->   PID / MPC Controller
                  <-- /joint_cmd   (DDS) ----
```

```python
x, th, xdot, thdot, sent_t = msg.data
tau = 35.0 * th + 8.0 * thdot + 2.5 * x + 3.0 * xdot  # send [tau, sent_t] back over /joint_cmd
```

*Expected output:* With `ROS_DOMAIN_ID=42` on both hosts, the pole stays upright (`theta ≈ 0.0 rad`) while the Pi drives MuJoCo live over LAN.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco) · [ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html)

#### Day 1 (~55 min) — Distributed ROS 2 Pub/Sub & QoS

- [ ] Watch [ROS 2 in 1 Hour](https://www.youtube.com/watch?v=0trcdQh0F7I) *(focus on first ~55 min: pub/sub & QoS)*
- [ ] Watch [First ROS 2 Node](https://www.youtube.com/watch?v=c5DRTN2b2kY)
- [ ] Browse [ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) and [MuJoCo](https://github.com/google-deepmind/mujoco)
- [ ] Complete **Ex 1** (closed control loop stable over LAN)

> **Why it matters:** Using `BEST_EFFORT` `QoS` (depth 1) prevents stale queued packets from piling up—a real robot must always act on the *newest* sensor state, never a delayed one from 50 ms ago.

**Try it:**

- [ ] **Ex 1 (Wire the Loop):** Publish cart-pole or 2-link arm `qpos/qvel` (positions/velocities) from MuJoCo on LOQ, compute PID torques on RPi 5, and send `ctrl` (commands) back to MuJoCo!

> **Solution (Solution — Ex 1):** [[Distributed LOQ-to-RPi5 Bridge — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~40 min) — Round-Trip Latency (Wi-Fi vs Ethernet)

- [ ] Watch [WebSockets — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8) (vs UDP/DDS)
- [ ] Complete **Ex 2** (Wi-Fi vs Ethernet RTT plot)

> **Why it matters:** A monotonic `RTT` echo measures real control jitter—knowing your `p95`/`p99` tail spikes shows why real robots prefer wired Ethernet or CAN over Wi-Fi for tight feedback loops.

**Try it:**

- [ ] **Ex 2 (Measure Round-Trip Delay):** Stamp messages with timestamps and plot round-trip latency (`RTT`) distribution (**Wi-Fi vs Ethernet**).

> **Solution (Solution — Ex 2):** [[Distributed LOQ-to-RPi5 Bridge — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~30 min) — Watchdog Safe-Stop & Fault Injection

- [ ] Complete **Ex 3** (300 ms network fault triggers zero-torque watchdog)

> **Why it matters:** A watchdog `safe-stop` keeps a real robot from blindly holding dangerous motor torque if the network drops or a controller crashes mid-motion.

**Try it:**

- [ ] **Ex 3 (Fault Tolerance):** Unplug/throttle the Pi network for 300 ms — add a **watchdog timeout** (auto-stop safety timer) in MuJoCo so the robot safely zeroes torque (`safe-stop`) instead of holding a stale dangerous command!

> **Solution (Solution — Ex 3):** [[Distributed LOQ-to-RPi5 Bridge — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 4 (~20 min) — Weekly Checkpoint

- [ ] Verify you can restore normal networking (`sudo tc qdisc del dev eth0 root`) and confirm your RTT histogram + watchdog log are saved in your project folder.

> **Why it matters:** Documented latency and fault-recovery plots prove your distributed stack is tested like real robotics firmware, not just a happy-path demo.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `HIL` | **Hardware-in-the-Loop**: real onboard computer controlling simulated physics to test timing and faults safely |
| `LOQ` / `RPi 5` | Your Lenovo LOQ workstation (runs MuJoCo physics) and Raspberry Pi 5 (runs the controller) |
| `LAN` / `SSH` | Local area network (Wi-Fi or Ethernet cable) and remote terminal login (`SSH`) into the headless Pi |
| `DDS` | **Data Distribution Service**: ROS 2's peer-to-peer messaging layer that streams topics across machines |
| `ROS_DOMAIN_ID` | Numeric channel (e.g. `42`) isolating your ROS 2 traffic; must match on both LOQ and RPi 5 |
| `Pub/Sub` | **Publish / Subscribe** messaging pattern: physics publishes `/joint_state`, controller sends back `/joint_cmd` |
| `QoS` / `BEST_EFFORT` | **Quality of Service** delivery rule; `BEST_EFFORT` (depth 1) drops stale old packets instead of queuing delays |
| `UDP` / `WebSockets` | Low-latency fire-and-forget network packets (`UDP`, used by DDS) vs browser-friendly TCP streams (`WebSockets`) |
| `PID` / `MPC` | Classic feedback controller (`PID`: error + slope + integral) and look-ahead optimizer (`MPC`: Model Predictive Control) |
| `qpos`, `qvel`, `ctrl`, `tau` | Joint positions (`qpos`), velocities (`qvel`), actuator command (`ctrl`), and applied torque (`tau`) |
| `RTT` | **Round-Trip Time**: total milliseconds from sending `/joint_state` until `/joint_cmd` echoes back |
| `time.monotonic()` | Stopwatch clock that never jumps backwards (unlike wall-clock time), ideal for measuring latency |
| `p50` / `p95` / `p99` | Latency percentiles: 50% (median), 95%, and 99% of packets arrive faster than this (shows tail spikes) |
| `Jitter` | Unpredictable variation in packet arrival delay (Wi-Fi has high jitter; Ethernet is rock steady) |
| `Watchdog` / `safe-stop` | Safety timer that zeroes motor torque (`ctrl = 0.0`) automatically if commands stop arriving (e.g. `> 250 ms`) |
| `tc qdisc netem` | Linux network testing command used to inject artificial packet delay (e.g. `300 ms`) to test safety logic |
| `Float64MultiArray` | Built-in ROS 2 message carrying a flat list of 64-bit floating-point numbers |
| `rclpy` | ROS 2's official Python client library |

---

## 5. Next Module

← [[Headless RPi 5 ROS 2 Setup]]  |  **Next:** [[ARM64 Edge Vision Benchmarking]] — Profile and quantize vision models to fit real ARM64 edge latency budgets.
