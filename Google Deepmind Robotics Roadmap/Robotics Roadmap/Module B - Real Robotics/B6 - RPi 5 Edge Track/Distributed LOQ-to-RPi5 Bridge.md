# Distributed LOQ ↔ RPi 5 Control Bridge (Stage 2!)

This is **Hardware-in-the-Loop (`HIL`) without buying motors**: your **LOQ** laptop runs **MuJoCo** physics while your **Raspberry Pi 5** runs the onboard controller over your local network (`LAN`). It exposes real Wi-Fi/Ethernet delay and packet jitter before you ever risk physical hardware.

---

### Terms used here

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

### Split Architecture

```
[LOQ Workstation]                          [Raspberry Pi 5 (SSH)]
  MuJoCo Physics  --- /joint_state (DDS) --->   PID / MPC Controller
                  <-- /joint_cmd   (DDS) ----
```

---

### Read / clone

- [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco)

- [ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html)

---

### Daily milestones

#### Day 1 (~40 min) — Distributed ROS 2 Nodes

- [ ] Watch [ROS 2 in 1 Hour](https://www.youtube.com/watch?v=0trcdQh0F7I) (pub/sub & QoS)

- [ ] Watch [First ROS 2 Node](https://www.youtube.com/watch?v=c5DRTN2b2kY)

- [ ] Browse [ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) and [MuJoCo](https://github.com/google-deepmind/mujoco)

- [ ] Complete **Ex 1** (closed control loop stable over LAN)

> **Why it matters:** Using `BEST_EFFORT` `QoS` (depth 1) prevents stale queued packets from piling up—a real robot must always act on the *newest* sensor state, never a delayed one from 50 ms ago.

#### Day 2 (~40 min) — Latency & Watchdog

- [ ] Watch [WebSockets — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8) (vs UDP/DDS)

- [ ] Complete **Ex 2** (Wi-Fi vs Ethernet RTT plot)

- [ ] Complete **Ex 3** (300 ms network fault triggers zero-torque watchdog)

> **Why it matters:** A monotonic `RTT` echo measures real control jitter, and a watchdog `safe-stop` keeps a real robot from blindly holding dangerous motor torque if the network drops.

---

### Try it — Portfolio Stage 2

- [ ] **Ex 1 (Wire the Loop):** Publish cart-pole or 2-link arm `qpos/qvel` (positions/velocities) from MuJoCo on LOQ, compute PID torques on RPi 5, and send `ctrl` (commands) back to MuJoCo!

> [!check]- Solution — Ex 1
> **1. LOQ (`loq_mujoco_sim.py`):**
> ```python
> import time, mujoco, rclpy
> from rclpy.node import Node
> from std_msgs.msg import Float64MultiArray
>
> CARTPOLE_XML = """
> <mujoco model="hil_cartpole">
>   <option timestep="0.005"/>
>   <worldbody>
>     <body name="cart" pos="0 0 1">
>       <joint name="slider" type="slide" axis="1 0 0" range="-2 2"/>
>       <geom type="box" size="0.2 0.1 0.1" mass="1.0"/>
>       <body name="pole" pos="0 0 0">
>         <joint name="hinge" type="hinge" axis="0 1 0"/>
>         <geom type="capsule" fromto="0 0 0 0 0 1" size="0.04" mass="0.5"/>
>       </body>
>     </body>
>   </worldbody>
>   <actuator><motor joint="slider" ctrlrange="-25 25"/></actuator>
> </mujoco>
> """
>
> class MujocoBridge(Node):
>     def __init__(self):
>         super().__init__("loq_mujoco_sim")
>         self.model = mujoco.MjModel.from_xml_string(CARTPOLE_XML)
>         self.data = mujoco.MjData(self.model)
>         self.data.qpos[1] = 0.08
>         self.pub = self.create_publisher(Float64MultiArray, "/joint_state", 10)
>         self.sub = self.create_subscription(Float64MultiArray, "/joint_cmd", self.on_cmd, 10)
>         self.last_cmd_t, self.rtts_ms = time.monotonic(), []
>         self.timer = self.create_timer(0.01, self.tick)
>     def on_cmd(self, msg):
>         now = time.monotonic()
>         self.last_cmd_t = now
>         self.data.ctrl[0] = max(-25.0, min(25.0, msg.data[0]))
>         self.rtts_ms.append((now - msg.data[1]) * 1000.0)
>     def tick(self):
>         if (time.monotonic() - self.last_cmd_t) > 0.25:
>             self.data.ctrl[0] = 0.0
>         for _ in range(2):
>             mujoco.mj_step(self.model, self.data)
>         msg = Float64MultiArray()
>         msg.data = [float(self.data.qpos[0]), float(self.data.qpos[1]),
>                     float(self.data.qvel[0]), float(self.data.qvel[1]), time.monotonic()]
>         self.pub.publish(msg)
>
> rclpy.init()
> rclpy.spin(MujocoBridge())
> ```
> **2. RPi 5 (`rpi_pid_controller.py`):**
> ```python
> import rclpy
> from rclpy.node import Node
> from std_msgs.msg import Float64MultiArray
>
> class RPiController(Node):
>     def __init__(self):
>         super().__init__("rpi_pid_controller")
>         self.pub = self.create_publisher(Float64MultiArray, "/joint_cmd", 10)
>         self.sub = self.create_subscription(Float64MultiArray, "/joint_state", self.on_state, 10)
>     def on_state(self, msg):
>         x, th, xdot, thdot, sent_t = msg.data
>         tau = 35.0 * th + 8.0 * thdot + 2.5 * x + 3.0 * xdot
>         cmd = Float64MultiArray()
>         cmd.data = [float(tau), float(sent_t)]
>         self.pub.publish(cmd)
>
> rclpy.init()
> rclpy.spin(RPiController())
> ```
> *Expected:* With `ROS_DOMAIN_ID=42` on both hosts, pole stays upright (`theta ≈ 0.0 rad`) via RPi 5 control.

- [ ] **Ex 2 (Measure Round-Trip Delay):** Stamp messages with timestamps and plot round-trip latency (`RTT`) distribution (**Wi-Fi vs Ethernet**).

> [!check]- Solution — Ex 2
> Save `self.rtts_ms` to `rtt_wifi.csv` / `rtt_eth.csv`, then plot:
> ```python
> import numpy as np, matplotlib.pyplot as plt
>
> wifi, eth = np.loadtxt("rtt_wifi.csv"), np.loadtxt("rtt_eth.csv")
> for label, arr in [("Wi-Fi", wifi), ("Ethernet", eth)]:
>     p50, p95, p99 = np.percentile(arr, [50, 95, 99])
>     print(f"{label:8s} | mean={arr.mean():5.2f} ms | p50={p50:5.2f} | p95={p95:5.2f} | p99={p99:5.2f} | max={arr.max():6.2f} ms")
> plt.hist(wifi, bins=50, alpha=0.6, label="Wi-Fi")
> plt.hist(eth, bins=50, alpha=0.6, label="Ethernet")
> plt.xlabel("Round-Trip Latency (ms)"); plt.ylabel("Packet Count")
> plt.title("DDS Control Loop RTT: Wi-Fi vs Ethernet")
> plt.grid(True); plt.legend(); plt.show()
> ```
> *Expected:* Ethernet `~0.5–1.5 ms` (`p99 < 2 ms`); Wi-Fi `~3–10 ms` with `20–80+ ms` spikes.

- [ ] **Ex 3 (Fault Tolerance):** Unplug/throttle the Pi network for 300 ms — add a **watchdog timeout** (auto-stop safety timer) in MuJoCo so the robot safely zeroes torque (`safe-stop`) instead of holding a stale dangerous command!

> [!check]- Solution — Ex 3
> ```bash
> sudo tc qdisc add dev eth0 root netem delay 300ms   # test 300 ms stall on RPi 5
> sudo tc qdisc del dev eth0 root                     # restore afterward
> ```
> Transition-logged watchdog inside `MujocoBridge.tick()`:
> ```python
> age = time.monotonic() - self.last_cmd_t
> if age > 0.25:
>     self.data.ctrl[0] = 0.0
>     if not getattr(self, "_safestop_active", False):
>         self.get_logger().warn(f"WATCHDOG SAFE-STOP: no /joint_cmd for {age*1000:.0f} ms -> ctrl=0.0")
>         self._safestop_active = True
> else:
>     self._safestop_active = False
> ```
> *Expected:* Logs `WATCHDOG SAFE-STOP` and zeroes torque within `250 ms` of packet loss.

---

← [[Headless RPi 5 ROS 2 Setup]]  |  **Next:** [[ARM64 Edge Vision Benchmarking]] — Profile and quantize vision models to fit real ARM64 edge latency budgets.
