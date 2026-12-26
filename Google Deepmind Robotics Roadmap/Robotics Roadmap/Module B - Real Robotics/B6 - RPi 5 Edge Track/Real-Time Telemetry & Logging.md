# Real-Time Telemetry & Logging (Rerun / Foxglove / MCAP)

Field robotics engineers never SSH in and guess blindly — they stream structured **MCAP / ROS 2 bags / Rerun logs** from headless onboard computers straight to a rich dashboard on their workstation!

### Flight Data Recorder (Black Box)

Every humanoid run should leave behind a replayable timeline: timestamps, joint targets vs actuals, battery/CPU temp, and camera frames. When something falls over, you **replay the black box** instead of trying to reproduce the bug 20 times!

**Read / clone:** [Foxglove](https://foxglove.dev/) · [Rerun](https://rerun.io/)

### Daily milestones

- [ ] **Day 1 (~30 min) — Live Web Dashboard (Foxglove):** Watch [Foxglove Visualization — 5-Minute Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg) and [Monitor Your Robots from the Web with Foxglove](https://www.youtube.com/watch?v=S0dwRNwI050), bookmarking [Foxglove](https://foxglove.dev/).
	- **Learn specifically:** Launching `foxglove_bridge` on port `8765`, building plot/gauge panels for live ROS 2 topics, and choosing MCAP over legacy SQLite bags for fast random-access scrubbing.
	- **Done when:** You finish **Ex 1** and **Ex 2** (live CPU/RAM/temp/ping gauges updating every 1 s on your LOQ).
- [ ] **Day 2 (~30 min) — Multimodal Rerun & Black-Box Replay:** Watch [A Gentle Introduction to Rerun](https://www.youtube.com/watch?v=kzafl642qqs) and skim [Rerun](https://rerun.io/) docs on gRPC streaming & `.rrd` recording.
	- **Learn specifically:** Recording a synchronized Stage 2 bridge run into MCAP and querying exact timestamps programmatically to pinpoint peak disturbance recovery.
	- **Done when:** You finish **Ex 3** and replay the peak-error frame side by side with `/joint_cmd`.

### Try it

- [ ] **Ex 1 (Live Remote Stream):** Run `foxglove_bridge` (or Rerun gRPC stream) on your headless **RPi 5** and connect your **LOQ** desktop viewer over LAN!

> [!check]- Solution — Ex 1
> **Option A — ROS 2 Foxglove Bridge (recommended for ROS 2 topics):**
> ```bash
> # On RPi 5:
> sudo apt install -y ros-jazzy-foxglove-bridge
> source /opt/ros/jazzy/setup.bash
> export ROS_DOMAIN_ID=42
> ros2 launch foxglove_bridge foxglove_bridge_launch.xml port:=8765
> ```
> On your **LOQ**, open Foxglove Desktop (or web app) → **Open connection** → **Foxglove WebSocket** → `ws://<RPI5_IP>:8765`.
>
> **Option B — Pure Python Rerun gRPC stream (no ROS needed):**
> ```python
> # On RPi 5 (pip install rerun-sdk):
> import math, time, rerun as rr
> rr.init("rpi5_live", spawn=False)
> rr.serve_grpc(grpc_port=9876)
> for k in range(200):
>     rr.set_time_sequence("step", k)
>     rr.log("signal/sin", rr.Scalars(math.sin(0.1 * k)))
>     time.sleep(0.05)
> ```
> On your **LOQ**, connect with: `rerun rerun+http://<RPI5_IP>:9876/proxy` (check your `rerun --version` CLI syntax if using an older release).

- [ ] **Ex 2 (System Health Topic):** Publish RPi 5 CPU usage, RAM, temperature, and Wi-Fi latency every 1 second and plot live dashboard gauges in Foxglove.

> [!check]- Solution — Ex 2
> Run `rpi_health_pub.py` on the RPi 5 (`pip install psutil`):
> ```python
> import json, re, subprocess
> import psutil
> import rclpy
> from rclpy.node import Node
> from std_msgs.msg import String
>
> LOQ_IP = "192.168.1.10"  # replace with your LOQ's LAN IP
>
> def read_temp_c() -> float:
>     try:
>         out = subprocess.check_output(["vcgencmd", "measure_temp"], text=True)
>         return float(re.search(r"([\d.]+)", out).group(1))
>     except Exception:
>         with open("/sys/class/thermal/thermal_zone0/temp") as f:
>             return int(f.read().strip()) / 1000.0
>
> def ping_ms(host: str) -> float:
>     try:
>         out = subprocess.check_output(["ping", "-c", "1", "-W", "1", host], text=True)
>         m = re.search(r"time=([\d.]+)", out)
>         return float(m.group(1)) if m else -1.0
>     except Exception:
>         return -1.0
>
> class HealthPublisher(Node):
>     def __init__(self):
>         super().__init__("rpi_health_pub")
>         self.pub = self.create_publisher(String, "/rpi_health", 10)
>         self.timer = self.create_timer(1.0, self.publish_health)
>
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
> **In Foxglove:** Add a **Plot** or **Gauge** panel and bind message paths `/rpi_health.data` (or switch to `diagnostic_msgs/DiagnosticArray` / custom typed message for native numeric paths without JSON parsing). Values stream cleanly at `1 Hz`!

- [ ] **Ex 3 (Record & Replay):** Record a 60-second session from your Stage 2 bridge (`LOQ ↔ RPi 5`) into an MCAP/bag file and inspect the exact frame where disturbance recovery peaked.

> [!check]- Solution — Ex 3
> Record a 60-second MCAP bag while poking the simulated cartpole/arm:
> ```bash
> sudo apt install -y ros-jazzy-rosbag2-storage-mcap
> timeout 60s ros2 bag record -s mcap -o stage2_run_01 /joint_state /joint_cmd /rpi_health
> ros2 bag info stage2_run_01
> ```
> Drag `stage2_run_01/*.mcap` into Foxglove to scrub visually, **or** pinpoint the exact peak-error timestamp programmatically (`pip install mcap-ros2-support`):
> ```python
> import glob
> from mcap_ros2.reader import read_ros2_messages
>
> mcap_file = glob.glob("stage2_run_01/*.mcap")[0]
> peak_err, peak_t, peak_tau = -1.0, 0, None
>
> for msg in read_ros2_messages(mcap_file, topics=["/joint_state", "/joint_cmd"]):
>     if msg.channel.topic == "/joint_state":
>         theta = abs(msg.ros_msg.data[1])  # pole angle |theta|
>         if theta > peak_err:
>             peak_err = theta
>             peak_t = msg.log_time_ns
>     elif msg.channel.topic == "/joint_cmd" and msg.log_time_ns >= peak_t:
>         if peak_tau is None:
>             peak_tau = msg.ros_msg.data[0]
>
> print(f"Peak |theta|={peak_err:.4f} rad at log_time_ns={peak_t} | next recovery torque={peak_tau}")
> ```
> **Expected output:** Prints the exact `log_time_ns` of maximum disturbance deflection (matching the spike you see when scrubbing the MCAP timeline in Foxglove!).

---

← [[ARM64 Edge Vision Benchmarking]]  |  **Next:** [[Circuits & Electronics Fundamentals]] — Start preparing the hardware layer you'll build once funds arrive.
