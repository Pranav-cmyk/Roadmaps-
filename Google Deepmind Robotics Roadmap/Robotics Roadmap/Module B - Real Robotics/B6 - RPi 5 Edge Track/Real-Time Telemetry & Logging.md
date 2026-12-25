# Real-Time Telemetry & Logging (Rerun / Foxglove / MCAP)

Field robotics engineers never SSH in and guess blindly — they stream structured **MCAP / ROS 2 bags / Rerun logs** from headless onboard computers straight to a rich dashboard on their workstation!

### Flight Data Recorder (Black Box)

Every humanoid run should leave behind a replayable timeline: timestamps, joint targets vs actuals, battery/CPU temp, and camera frames. When something falls over, you **replay the black box** instead of trying to reproduce the bug 20 times!

**Read / clone:** [Foxglove](https://foxglove.dev/) · [Rerun](https://rerun.io/)

### Watch & learn

1. **Foxglove Web Dashboard:** Watch [Foxglove Visualization — 5-Minute Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg) and [Monitor Your Robots from the Web with Foxglove](https://www.youtube.com/watch?v=S0dwRNwI050) to stream MCAP/live telemetry over Wi-Fi.
2. **Rerun Multimodal Logs:** Watch [A Gentle Introduction to Rerun](https://www.youtube.com/watch?v=kzafl642qqs) for synchronized camera + IMU + latency timelines.

### Try it

- [ ] **Ex 1 (Live Remote Stream):** Run `foxglove_bridge` (or Rerun gRPC stream) on your headless **RPi 5** and connect your **LOQ** desktop viewer over LAN!
- [ ] **Ex 2 (System Health Topic):** Publish RPi 5 CPU usage, RAM, temperature, and Wi-Fi latency every 1 second and plot live dashboard gauges in Foxglove.
- [ ] **Ex 3 (Record & Replay):** Record a 60-second session from your Stage 2 bridge (`LOQ ↔ RPi 5`) into an MCAP/bag file and inspect the exact frame where disturbance recovery peaked.

---

← [[ARM64 Edge Vision Benchmarking]]  |  **Next:** [[Circuits & Electronics Fundamentals]] — Start preparing the hardware layer you'll build once funds arrive.
