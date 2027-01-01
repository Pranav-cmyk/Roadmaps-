# Real-Time Telemetry & Logging (Rerun / Foxglove / MCAP)

*1-Week Module · Module B6 — RPi 5 Edge Track · Goal: Stream live system health from a headless RPi 5 to Foxglove/Rerun and record structured `MCAP` black-box bags for post-run debugging.*

---

## 1. Introduction

Instead of squinting at scrolling terminal text over SSH, real robotics teams stream structured **`MCAP` / ROS 2 bags / `Rerun` logs** from headless onboard computers to a live visual dashboard. Think of it as your robot's black-box flight data recorder: log timestamps, joint targets vs actuals, battery/temp, and camera frames so crashes are **replayed once** instead of reproduced 20 times.

**How this builds toward Sim → Humanoid:** When a real humanoid stumbles, you cannot just pause physics and print variables. Having `foxglove_bridge` live telemetry and crash-resilient `MCAP` replay wired up early lets you diagnose every real-world joint spike, thermal throttle, or latency glitch cleanly in seconds.

---

## 2. Quickstart — Jump Straight to What We're Building

Stream a live sine wave from your headless RPi 5 straight into a Rerun viewer on your LOQ in 7 lines of Python (`pip install rerun-sdk`):

```python
import math, time, rerun as rr
rr.init("rpi5_live", spawn=False)
rr.serve_grpc(grpc_port=9876)
for k in range(200):
    rr.set_time_sequence("step", k)
    rr.log("signal/sin", rr.Scalars(math.sin(0.1 * k)))
    time.sleep(0.05)
```

*Expected output:* Run `rerun rerun+http://<RPI5_IP>:9876/proxy` on your LOQ to watch the live plot stream at 20 Hz over LAN.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Foxglove](https://foxglove.dev/) · [Rerun](https://rerun.io/)

#### Day 1 (~35 min) — Foxglove Live Dashboard

- [ ] Watch [Foxglove 5-Min Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg)
- [ ] Watch [Monitor Robots from Web](https://www.youtube.com/watch?v=S0dwRNwI050)
- [ ] Browse [Foxglove](https://foxglove.dev/)
- [ ] Complete **Ex 1** (live remote stream from headless RPi 5 to LOQ)

> **Why it matters:** Streaming `foxglove_bridge` on `:8765` gives you live health gauges from a headless Pi—and knowing why `MCAP` beats older SQLite bags avoids broken logs on sudden power loss.

**Try it:**

- [ ] **Ex 1 (Live Remote Stream):** Run `foxglove_bridge` (or Rerun gRPC stream) on your headless **RPi 5** and connect your **LOQ** desktop viewer over LAN!

> [!check]- Solution — Ex 1
> **Foxglove Bridge (ROS 2):**
> ```bash
> sudo apt install -y ros-jazzy-foxglove-bridge && source /opt/ros/jazzy/setup.bash
> export ROS_DOMAIN_ID=42
> ros2 launch foxglove_bridge foxglove_bridge_launch.xml port:=8765
> ```
> Connect LOQ Foxglove → **Foxglove WebSocket** → `ws://<RPI5_IP>:8765`.
> **Rerun gRPC (pure Python, `pip install rerun-sdk`):**
> ```python
> import math, time, rerun as rr
> rr.init("rpi5_live", spawn=False)
> rr.serve_grpc(grpc_port=9876)
> for k in range(200):
>     rr.set_time_sequence("step", k)
>     rr.log("signal/sin", rr.Scalars(math.sin(0.1 * k)))
>     time.sleep(0.05)
> ```
> On LOQ: `rerun rerun+http://<RPI5_IP>:9876/proxy`.

#### Day 2 (~30 min) — Live System Health Gauges

- [ ] Complete **Ex 2** (`1 Hz` CPU, RAM, temperature & Wi-Fi latency gauges live on LOQ)

> **Why it matters:** Plotting onboard temperature, RAM, and network ping right next to controller error catches thermal throttling or Wi-Fi dropouts immediately during a test run.

**Try it:**

- [ ] **Ex 2 (System Health Topic):** Publish RPi 5 CPU usage, RAM, temperature, and Wi-Fi latency every 1 second (`1 Hz`) and plot live dashboard gauges in Foxglove.

> [!check]- Solution — Ex 2
> Run on RPi 5 (`pip install psutil`):
> ```python
> import json, re, subprocess, psutil, rclpy
> from rclpy.node import Node
> from std_msgs.msg import String
>
> LOQ_IP = "192.168.1.10"
>
> def read_temp_c() -> float:
>     try:
>         return float(re.search(r"([\d.]+)", subprocess.check_output(["vcgencmd", "measure_temp"], text=True)).group(1))
>     except Exception:
>         with open("/sys/class/thermal/thermal_zone0/temp") as f:
>             return int(f.read().strip()) / 1000.0
>
> def ping_ms(host: str) -> float:
>     try:
>         m = re.search(r"time=([\d.]+)", subprocess.check_output(["ping", "-c", "1", "-W", "1", host], text=True))
>         return float(m.group(1)) if m else -1.0
>     except Exception:
>         return -1.0
>
> class HealthPublisher(Node):
>     def __init__(self):
>         super().__init__("rpi_health_pub")
>         self.pub = self.create_publisher(String, "/rpi_health", 10)
>         self.timer = self.create_timer(1.0, self.publish_health)
>     def publish_health(self):
>         payload = {
>             "cpu_pct": psutil.cpu_percent(interval=None),
>             "ram_pct": psutil.virtual_memory().percent,
>             "temp_c": round(read_temp_c(), 1),
>             "ping_ms": round(ping_ms(LOQ_IP), 2),
>         }
>         msg = String()
>         msg.data = json.dumps(payload)
>         self.pub.publish(msg)
>         self.get_logger().info(msg.data)
>
> rclpy.init()
> rclpy.spin(HealthPublisher())
> ```
> Bind Foxglove Plot/Gauge panels to `/rpi_health.data` (or use `diagnostic_msgs/DiagnosticArray` for typed numeric fields).

#### Day 3 (~35 min) — Rerun & MCAP Black-Box Replay

- [ ] Watch [Rerun Intro](https://www.youtube.com/watch?v=kzafl642qqs)
- [ ] Browse [Rerun Docs](https://rerun.io/) (gRPC & `.rrd`)
- [ ] Complete **Ex 3** (replay peak-error frame beside `/joint_cmd`)

> **Why it matters:** Recording your Stage 2 bridge into `MCAP` and querying exact timestamps in Python turns debugging into repeatable evidence rather than guesswork.

**Try it:**

- [ ] **Ex 3 (Record & Replay):** Record a 60-second session from your Stage 2 bridge (`LOQ ↔ RPi 5`) into an `MCAP`/bag file and inspect the exact frame where disturbance recovery peaked.

> [!check]- Solution — Ex 3
> ```bash
> sudo apt install -y ros-jazzy-rosbag2-storage-mcap
> timeout 60s ros2 bag record -s mcap -o stage2_run_01 /joint_state /joint_cmd /rpi_health
> ros2 bag info stage2_run_01
> ```
> Drag `stage2_run_01/*.mcap` into Foxglove, or query peak error (`pip install mcap-ros2-support`):
> ```python
> import glob
> from mcap_ros2.reader import read_ros2_messages
>
> mcap_file = glob.glob("stage2_run_01/*.mcap")[0]
> peak_err, peak_t, peak_tau = -1.0, 0, None
> for msg in read_ros2_messages(mcap_file, topics=["/joint_state", "/joint_cmd"]):
>     if msg.channel.topic == "/joint_state":
>         theta = abs(msg.ros_msg.data[1])
>         if theta > peak_err:
>             peak_err, peak_t = theta, msg.log_time_ns
>     elif msg.channel.topic == "/joint_cmd" and msg.log_time_ns >= peak_t and peak_tau is None:
>         peak_tau = msg.ros_msg.data[0]
> print(f"Peak |theta|={peak_err:.4f} rad at log_time_ns={peak_t} | next recovery torque={peak_tau}")
> ```
> *Expected:* Prints the exact `log_time_ns` matching the deflection spike in Foxglove.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Telemetry` | Live robot health and sensor data streamed from the onboard computer to your laptop |
| `MCAP` | Modern fast binary log file format (replaces older SQLite `.db3` bags) for timestamped robot replay |
| `ROS 2 bag` | Recording of live ROS 2 topics to disk so you can play back or inspect a run offline |
| `Foxglove` | Desktop/web robotics visualization dashboard for plots, gauges, 3D views, and MCAP replay |
| `foxglove_bridge` | ROS 2 node exposing topics over a WebSocket server (default port `:8765`) for live viewing |
| `WebSocket` (`ws://...:8765`) | Live two-way network connection streaming robot messages to Foxglove over LAN |
| `Rerun` / `.rrd` | Visual debugger for synced scalars, images, and 3D logs; `.rrd` is its saved recording format |
| `gRPC` (`:9876`) | Fast binary streaming protocol Rerun uses to send live plots from RPi 5 to your laptop |
| `SQLite` | Older database storage backend for ROS 2 bags (slower and less portable than `MCAP`) |
| `ROS_DOMAIN_ID` | Numeric channel (e.g. `42`) isolating ROS 2 traffic on your LAN |
| `Hz` | Update frequency in messages per second (`1 Hz` = once per second) |
| `psutil` | Python library reading live CPU usage % and RAM usage % |
| `vcgencmd measure_temp` | Raspberry Pi command reading live CPU temperature in °C |
| `ping_ms` | One-shot network round-trip latency from the Pi to your LOQ in milliseconds |
| `JSON` / `DiagnosticArray` | Text key-value format (`JSON`) vs ROS 2's typed numeric health message (`diagnostic_msgs/DiagnosticArray`) |
| `log_time_ns` | Exact nanosecond timestamp recorded when each message entered the MCAP bag |
| `theta` (`\|theta\|`) / `rad` | Pole tilt angle in radians (`0 rad` = perfectly upright) |

---

## 5. Next Module

← [[ARM64 Edge Vision Benchmarking]]  |  **Next:** [[Circuits & Electronics Fundamentals]] — Start preparing the hardware layer you'll build once funds arrive.
