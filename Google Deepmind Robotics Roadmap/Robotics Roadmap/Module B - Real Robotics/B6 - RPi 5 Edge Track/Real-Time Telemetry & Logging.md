# Real-Time Telemetry & Logging (Rerun / Foxglove / MCAP)

**Why this matters:** Field robotics engineers never SSH in and guess blindly — they stream structured **MCAP / ROS 2 bags / Rerun logs** from headless onboard computers straight to a rich dashboard on their workstation!

## Verified Tools
- [Foxglove](https://foxglove.dev/)
- [Rerun](https://rerun.io/)

## Intuitive Example: Flight Data Recorder (Black Box)
Every humanoid run should leave behind a replayable timeline: timestamps, joint targets vs actuals, battery/CPU temp, and camera frames. When something falls over, you **replay the black box** instead of trying to reproduce the bug 20 times!

## Exercises
- [ ] **Ex 1 (Live Remote Stream):** Run `foxglove_bridge` (or Rerun gRPC stream) on your headless **RPi 5** and connect your **LOQ** desktop viewer over LAN!
- [ ] **Ex 2 (System Health Topic):** Publish RPi 5 CPU usage, RAM, temperature, and Wi-Fi latency every 1 second and plot live dashboard gauges in Foxglove.
- [ ] **Ex 3 (Record & Replay):** Record a 60-second session from your Stage 2 bridge (`LOQ ↔ RPi 5`) into an MCAP/bag file and inspect the exact frame where disturbance recovery peaked.
