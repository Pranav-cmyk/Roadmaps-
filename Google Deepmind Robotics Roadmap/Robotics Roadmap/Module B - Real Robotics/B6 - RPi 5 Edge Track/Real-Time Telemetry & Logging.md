# Real-Time Telemetry & Logging (Rerun / Foxglove / MCAP)

Stream structured **MCAP / ROS 2 bags / Rerun logs** from headless onboard computers to a live dashboard instead of guessing over SSH.

### Flight Data Recorder (Black Box)

Log timestamps, joint targets vs actuals, battery/temp, and camera frames so crashes are **replayed once** instead of reproduced 20 times.

**Read / clone:** [Foxglove](https://foxglove.dev/) · [Rerun](https://rerun.io/)

### Daily milestones

- [ ] **Day 1 (~30 min) — Foxglove Dashboard:** [Foxglove 5-Min Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg), [Monitor Robots from Web](https://www.youtube.com/watch?v=S0dwRNwI050), [Foxglove](https://foxglove.dev/). *Focus:* `foxglove_bridge` on `:8765`, live gauges, MCAP vs SQLite bags. *Done:* **Ex 1** + **Ex 2** 1 Hz health gauges live on LOQ.
- [ ] **Day 2 (~30 min) — Rerun & Replay:** [Rerun Intro](https://www.youtube.com/watch?v=kzafl642qqs), [Rerun Docs](https://rerun.io/) (gRPC & `.rrd`). *Focus:* Stage 2 MCAP recording + programmatic timestamp queries. *Done:* **Ex 3** peak-error frame replayed beside `/joint_cmd`.

### Try it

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

- [ ] **Ex 2 (System Health Topic):** Publish RPi 5 CPU usage, RAM, temperature, and Wi-Fi latency every 1 second and plot live dashboard gauges in Foxglove.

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

- [ ] **Ex 3 (Record & Replay):** Record a 60-second session from your Stage 2 bridge (`LOQ ↔ RPi 5`) into an MCAP/bag file and inspect the exact frame where disturbance recovery peaked.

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

← [[ARM64 Edge Vision Benchmarking]]  |  **Next:** [[Circuits & Electronics Fundamentals]] — Start preparing the hardware layer you'll build once funds arrive.
