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

### Daily milestones

- [ ] **Day 1 (~40 min) — Distributed ROS 2 Nodes:** Watch [Learn ROS 2 in 1 Hour — Crash Course](https://www.youtube.com/watch?v=0trcdQh0F7I) (pub/sub & QoS sections) and [Start Your First ROS 2 Node](https://www.youtube.com/watch?v=c5DRTN2b2kY), alongside the Python publisher/subscriber pages in [ROS 2 Jazzy Tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) and [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco).
	- **Learn specifically:** Using `BEST_EFFORT` QoS (depth 1) for real-time control loops so stale queued packets never cause oscillation.
	- **Done when:** Your **Ex 1** LOQ MuJoCo node and RPi 5 PID node close a stable loop over LAN.
- [ ] **Day 2 (~40 min) — Latency Profiling & Watchdog Safety:** Compare DDS transport with [How WebSockets Work — FastAPI & Python](https://www.youtube.com/watch?v=jQMl8E9hUp8) (why WebSockets suit browser telemetry while UDP/DDS fits low-latency control).
	- **Learn specifically:** Measuring round-trip time (RTT) with monotonic timestamps echoed back from the controller, and implementing a hardware-grade watchdog timeout (`safe-stop`).
	- **Done when:** You finish **Ex 2** (Wi-Fi vs Ethernet RTT plot) and **Ex 3** (300 ms fault triggers clean zero-torque safe-stop).

### Try it — Portfolio Stage 2

- [ ] **Ex 1 (Wire the Loop):** Publish cart-pole or 2-link arm `qpos/qvel` from MuJoCo on LOQ, compute PID torques on RPi 5, and send `ctrl` back to MuJoCo!

> [!check]- Solution — Ex 1
> **1. Run on LOQ (`loq_mujoco_sim.py`):**
> ```python
> import time
> import mujoco
> import rclpy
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
>         self.data.qpos[1] = 0.08  # small initial tilt
>         self.pub = self.create_publisher(Float64MultiArray, "/joint_state", 10)
>         self.sub = self.create_subscription(Float64MultiArray, "/joint_cmd", self.on_cmd, 10)
>         self.last_cmd_t = time.monotonic()
>         self.rtts_ms = []
>         self.timer = self.create_timer(0.01, self.tick)  # 100 Hz control loop
>
>     def on_cmd(self, msg):
>         now = time.monotonic()
>         self.last_cmd_t = now
>         tau, sent_t = msg.data[0], msg.data[1]
>         self.data.ctrl[0] = max(-25.0, min(25.0, tau))
>         self.rtts_ms.append((now - sent_t) * 1000.0)
>
>     def tick(self):
>         if (time.monotonic() - self.last_cmd_t) > 0.25:
>             self.data.ctrl[0] = 0.0  # watchdog safe-stop (Ex 3!)
>         for _ in range(2):  # 2 * 0.005s = 0.01s
>             mujoco.mj_step(self.model, self.data)
>         msg = Float64MultiArray()
>         # [x, theta, xdot, thetadot, loq_send_monotonic_s]
>         msg.data = [float(self.data.qpos[0]), float(self.data.qpos[1]),
>                     float(self.data.qvel[0]), float(self.data.qvel[1]),
>                     time.monotonic()]
>         self.pub.publish(msg)
>
> rclpy.init()
> rclpy.spin(MujocoBridge())
> ```
> **2. Run on RPi 5 (`rpi_pid_controller.py`):**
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
>
>     def on_state(self, msg):
>         x, th, xdot, thdot, sent_t = msg.data
>         # Inverted pendulum stabilizing PD law
>         tau = 35.0 * th + 8.0 * thdot + 2.5 * x + 3.0 * xdot
>         cmd = Float64MultiArray()
>         cmd.data = [float(tau), float(sent_t)]  # echo LOQ timestamp for RTT!
>         self.pub.publish(cmd)
>
> rclpy.init()
> rclpy.spin(RPiController())
> ```
> **Expected behavior:** With `ROS_DOMAIN_ID=42` on both hosts, the pole stays upright around `theta ≈ 0.0 rad` while the control law runs *physically* on the RPi 5 ARM64 CPU.

- [ ] **Ex 2 (Measure Round-Trip Delay):** Stamp messages with timestamps and plot round-trip latency distribution (**Wi-Fi vs Ethernet**).

> [!check]- Solution — Ex 2
> Save `self.rtts_ms` to CSV when shutting down (`np.savetxt("rtt_wifi.csv", self.rtts_ms)` and repeat over Ethernet as `rtt_eth.csv`), then plot percentiles:
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> wifi = np.loadtxt("rtt_wifi.csv")
> eth = np.loadtxt("rtt_eth.csv")
>
> for label, arr in [("Wi-Fi", wifi), ("Ethernet", eth)]:
>     p50, p95, p99 = np.percentile(arr, [50, 95, 99])
>     print(f"{label:8s} | mean={arr.mean():5.2f} ms | p50={p50:5.2f} | p95={p95:5.2f} | p99={p99:5.2f} | max={arr.max():6.2f} ms")
>
> plt.hist(wifi, bins=50, alpha=0.6, label="Wi-Fi")
> plt.hist(eth, bins=50, alpha=0.6, label="Ethernet")
> plt.xlabel("Round-Trip Latency (ms)"); plt.ylabel("Packet Count")
> plt.title("DDS Control Loop RTT: Wi-Fi vs Ethernet")
> plt.grid(True); plt.legend(); plt.show()
> ```
> **Expected result:** Ethernet stays tightly clustered at `~0.5–1.5 ms` (`p99 < 2 ms`), while Wi-Fi averages `~3–10 ms` with occasional tail spikes (`20–80+ ms`!).

- [ ] **Ex 3 (Fault Tolerance):** Unplug/throttle the Pi network for 300 ms — add a **watchdog timeout** in MuJoCo so the robot safely zeroes torque (`safe-stop`) instead of holding a stale dangerous command!

> [!check]- Solution — Ex 3
> Simulate a 300 ms network stall on the RPi 5 (or unplug Ethernet) while watching the watchdog inside `MujocoBridge.tick()` trigger at `0.25 s`:
> ```bash
> # On RPi 5: inject 300 ms delay on wlan0/eth0 (replace interface as needed)
> sudo tc qdisc add dev eth0 root netem delay 300ms
> # ...observe safe-stop log on LOQ...
> # Restore normal network immediately after testing:
> sudo tc qdisc del dev eth0 root
> ```
> Enhance the watchdog inside `tick()` with an explicit transition log:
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
> **Expected output:** Within `250 ms` of packet loss, LOQ logs `WATCHDOG SAFE-STOP: no /joint_cmd for 252 ms -> ctrl=0.0` and zeroes actuator torque safely instead of holding the last stale torque!

---

← [[Headless RPi 5 ROS 2 Setup]]  |  **Next:** [[ARM64 Edge Vision Benchmarking]] — Profile and quantize vision models to fit real ARM64 edge latency budgets.
