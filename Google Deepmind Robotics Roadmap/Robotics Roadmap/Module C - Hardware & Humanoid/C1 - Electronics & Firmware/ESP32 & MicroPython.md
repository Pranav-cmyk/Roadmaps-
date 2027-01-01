# ESP32, MicroPython & Arduino IDE (Deferred Hardware)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Write non-blocking `millis()` PWM firmware and a 100 Hz MicroPython IMU → UDP telemetry bridge ready to flash.*

---

## 1. Introduction

This module explains why microcontrollers handle fast low-level motor and sensor loops underneath a Raspberry Pi 5, and prepares both non-blocking C++ (`millis()`) and MicroPython IMU telemetry scripts before you buy a board.

> **Parked until you buy an ESP32/Arduino board (~₹400–₹800).** Covers X post repos #01–03.

Linux (RPi 5) has millisecond scheduling jitter (unpredictable timing delays). An **ESP32 / STM32** runs **microsecond-accurate** PWM (fast on/off control signals), encoders, and E-stops (emergency stops), streaming packets to the RPi 5 over USB/UART/CAN (serial and robot fieldbus links).

**How this builds toward Sim → Humanoid:** Humanoids pair a high-level Linux brain (vision, planning, RL policies) with low-level microcontrollers executing deterministic kHz loops right next to the sensors and motors. Practicing non-blocking timing and UDP packet streaming now prepares the exact firmware layer you'll use on every joint node.

---

## 2. Quickstart — Jump Straight to What We're Building

Test the binary packet format (`<Ifff` = timestamp + roll + pitch + yaw-rate) that your ESP32 will stream at 100 Hz over Wi-Fi/UDP to your LOQ:

```python
import struct
pkt = struct.pack("<Ifff", 12345, 2.50, -1.25, 18.40)
t_ms, roll, pitch, gz = struct.unpack("<Ifff", pkt)
print(f"[{t_ms:>7d} ms] roll={roll:+6.2f}°  pitch={pitch:+6.2f}°  gz={gz:+6.2f}°/s ({len(pkt)} bytes)")
```

*Expected output:* `[  12345 ms] roll= +2.50°  pitch= -1.25°  gz=+18.40°/s (16 bytes)` — tiny, fast, zero JSON overhead.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Arduino IDE (`arduino/arduino-ide`)](https://github.com/arduino/arduino-ide) · [MicroPython (`micropython/micropython`)](https://github.com/micropython/micropython) · [ESP32 Arduino Core (`espressif/arduino-esp32`)](https://github.com/espressif/arduino-esp32) · [Random Nerd ESP32 Guide](https://randomnerdtutorials.com/)

#### Day 1 (~45 min) — ESP32 Pins & Toolchain

- [ ] Watch [DroneBot Workshop ESP32](https://www.youtube.com/watch?v=Pr7b_Tx_ilE) + skim [ESP32 Step-by-Step](https://www.youtube.com/watch?v=tc3Qnf79Ny8).
- [ ] *Focus:* strapping pins (`GPIO0`, `2`, `12`, `15` — checked at boot), `3.3 V` limits, dual-core FreeRTOS, Arduino Core vs ESP-IDF.
- [ ] *Done:* pick valid I2C/PWM/button GPIOs using [Random Nerd Tutorials](https://randomnerdtutorials.com/).

> **Why it matters:** Picking a safe pin layout up front avoids mysterious boot failures and fried `3.3 V` inputs later.

#### Day 2 (~40 min) — Non-Blocking C++

- [ ] Watch timing/buttons/PWM sections *(≤40 min)* of [Arduino Full Course](https://www.youtube.com/watch?v=9sbdzBAFqTw).
- [ ] *Focus:* why `delay()` breaks safety loops; rollover-safe `(uint32_t)(now - last) >= interval`.
- [ ] *Done:* **Ex 1** runs PWM + debounce (ignoring button bounce) in Tinkercad with zero `delay()`.

> **Why it matters:** A single `delay(500)` makes your robot completely deaf to E-stops and falling tilt sensors for half a second.

**Try it:**

- [ ] **Ex 1 (In Tinkercad Now):** Write a non-blocking `millis()` (clock-based, non-freezing) PWM + button debounce sketch (never use `delay()` in robot firmware!).

> [!check]- Solution — Ex 1
> Works on **Tinkercad Uno** (`PWM_PIN=9`, `BTN_PIN=2`) and **ESP32 Core** (`PWM_PIN=25`, `BTN_PIN=4`; for custom freq use `ledcAttach(PWM_PIN, 20000, 8);`):
> ```cpp
> #include <Arduino.h>
> constexpr uint8_t PWM_PIN = 9, BTN_PIN = 2;
> constexpr uint32_t DEBOUNCE_MS = 25, PWM_STEP_MS = 10;
> bool lastRaw = HIGH, stableState = HIGH, ledEnabled = true;
> uint32_t lastEdgeMs = 0, lastPwmMs = 0;
> uint8_t duty = 0;
> int8_t dir = 1;
> void setup() {
>   pinMode(BTN_PIN, INPUT_PULLUP);
>   pinMode(PWM_PIN, OUTPUT);
>   Serial.begin(115200);
> }
> void loop() {
>   const uint32_t now = millis();
>   const bool raw = digitalRead(BTN_PIN);
>   if (raw != lastRaw) { lastRaw = raw; lastEdgeMs = now; }
>   if ((now - lastEdgeMs) >= DEBOUNCE_MS && raw != stableState) {
>     stableState = raw;
>     if (stableState == LOW) {
>       ledEnabled = !ledEnabled;
>       Serial.println(ledEnabled ? "PWM ON" : "PWM OFF");
>     }
>   }
>   if ((now - lastPwmMs) >= PWM_STEP_MS) {
>     lastPwmMs = now;
>     if (ledEnabled) {
>       if (duty == 255) dir = -1;
>       else if (duty == 0) dir = 1;
>       duty += dir;
>       analogWrite(PWM_PIN, duty);
>     } else analogWrite(PWM_PIN, 0);
>   }
> }
> ```
> Unsigned subtraction `(now - lastEdgeMs)` wraps mod $2^{32}$, staying rollover-safe past `49.7` days — never use `now >= last + interval`.

#### Day 3 (~35 min) — MicroPython & Telemetry

- [ ] Watch [ESP32 & MicroPython (Thonny)](https://www.youtube.com/watch?v=U-_W2WzajPY) + [MicroPython Projects](https://www.youtube.com/watch?v=7FinwfZxsLk).
- [ ] *Focus:* rapid MicroPython bring-up (`I2C`, UDP) vs C++ (`arduino-esp32`) kHz loops.
- [ ] *Done:* **Ex 2** I2C IMU → UDP sender + receiver ready to flash.

> **Why it matters:** MicroPython gets sensors talking in minutes, while C++ scales cleanly when your control loop needs kilohertz speed.

**Try it:**

- [ ] **Ex 2 (Once Bought):** Read an IMU (motion sensor) over I2C (2-wire bus) on ESP32 and stream orientation packets over Wi-Fi/UDP (fast fire-and-forget packets) to your LOQ!

> [!check]- Solution — Ex 2
> **Wiring (`MPU-6050`, `3.3 V` only):** `VCC→3V3`, `GND→GND`, `SDA→GPIO 21`, `SCL→GPIO 22` (`0x68`, `AD0→GND`).
> **ESP32 MicroPython (`main.py`, 100 Hz UDP):**
> ```python
> import math, network, socket, struct, time
> from machine import I2C, Pin
> WIFI_SSID, WIFI_PASS = "YOUR_WIFI", "YOUR_PASS"
> LOQ_IP, UDP_PORT, MPU_ADDR = "192.168.1.50", 5005, 0x68
> wlan = network.WLAN(network.STA_IF)
> wlan.active(True)
> wlan.connect(WIFI_SSID, WIFI_PASS)
> while not wlan.isconnected():
>     time.sleep_ms(200)
> print("ESP32 IP:", wlan.ifconfig()[0])
> i2c = I2C(0, scl=Pin(22), sda=Pin(21), freq=400_000)
> i2c.writeto_mem(MPU_ADDR, 0x6B, b"\x00")
> sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
> roll = pitch = 0.0
> t_prev = time.ticks_us()
> while True:
>     raw = i2c.readfrom_mem(MPU_ADDR, 0x3B, 14)
>     ax, ay, az, _t, gx, gy, gz = struct.unpack(">hhhhhhh", raw)
>     ax, ay, az = ax / 16384.0, ay / 16384.0, az / 16384.0
>     gx, gy, gz = gx / 131.0, gy / 131.0, gz / 131.0
>     t_now = time.ticks_us()
>     dt = time.ticks_diff(t_now, t_prev) * 1e-6
>     t_prev = t_now
>     acc_roll = math.degrees(math.atan2(ay, az))
>     acc_pitch = math.degrees(math.atan2(-ax, math.sqrt(ay*ay + az*az)))
>     roll = 0.98 * (roll + gx * dt) + 0.02 * acc_roll
>     pitch = 0.98 * (pitch + gy * dt) + 0.02 * acc_pitch
>     sock.sendto(struct.pack("<Ifff", time.ticks_ms(), roll, pitch, gz), (LOQ_IP, UDP_PORT))
>     time.sleep_ms(10)
> ```
> **LOQ receiver (`udp_rx.py`):**
> ```python
> import socket, struct
> sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
> sock.bind(("0.0.0.0", 5005))
> while True:
>     data, _ = sock.recvfrom(64)
>     t_ms, roll, pitch, gz = struct.unpack("<Ifff", data)
>     print(f"[{t_ms:>7d} ms] roll={roll:+6.2f}°  pitch={pitch:+6.2f}°  gz={gz:+6.2f}°/s")
> ```
> **Tip:** Use **UDP** (not TCP) — dropping a stale frame beats head-of-line blocking a control loop.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ESP32` / `STM32` | Low-cost microcontroller chips running exact, microsecond-level loops |
| `RPi 5` | Raspberry Pi 5 — Linux computer great for AI/comms, weak at hard microsecond timing |
| `Jitter` | Random small delays between loop ticks caused by Linux background tasks |
| `PWM` / `duty` | Pulse-Width Modulation — fast on/off signal; `duty` (`0–255`) is how long each cycle stays ON |
| `E-stop` | Emergency stop switch that immediately cuts power to actuators |
| `USB` / `UART` / `CAN` | Wired data links (USB = PC/Pi cable; UART = TX/RX serial; CAN = noise-proof robot bus) |
| `I2C` (`SDA`/`SCL`) | 2-wire sensor bus (`SDA` = data, `SCL` = clock; `0x68` = sensor's hex address) |
| `GPIO` | General-Purpose Input/Output pin on a microcontroller |
| `Strapping pins` | Boot-config pins (`GPIO0, 2, 12, 15`) checked at power-up — avoid tying heavy loads to them |
| `FreeRTOS` | Real-time OS built into ESP32 for splitting tasks cleanly across 2 CPU cores |
| `Arduino Core` / `ESP-IDF` | Simple C++ wrapper library vs Espressif's full low-level official SDK |
| `MicroPython` / `Thonny` | Lightweight Python running right on the chip; beginner-friendly editor for it |
| `delay()` vs `millis()` | `delay()` freezes the whole chip; `millis()` reads elapsed clock time so loops stay live |
| `Debounce` | Ignoring brief bouncy electrical chatter (`~25 ms`) when a mechanical button clicks |
| `INPUT_PULLUP` | Internal resistor holding an unpressed button pin HIGH until pressed to `GND` |
| `Rollover-safe` (`uint32_t`) | Unsigned 32-bit subtraction `(now - last)` stays accurate even past `49.7` days |
| `IMU` (`MPU-6050`) | Inertial Measurement Unit chip measuring acceleration + rotation rate |
| `ax, ay, az` / `gx, gy, gz` | 3-axis acceleration (in `g`) and gyroscope rotation rate (in `°/s`) |
| `dt` | Elapsed time between loop updates, in seconds |
| `Complementary filter` | Simple blend (`0.98` gyro + `0.02` accel) giving smooth, drift-free tilt angle |
| `UDP` vs `TCP` | Fast fire-and-forget packets (best for live control) vs retry-on-loss packets (can stall) |
| `Head-of-line blocking` | One delayed old packet blocking all fresh packets queued behind it |
| `LOQ` | Your host laptop receiving the live UDP telemetry stream |
| `struct.pack` / `unpack` | Python helper encoding/decoding compact binary packets (`<Ifff` = uint32 + 3 floats) |

---

## 5. Next Module

← [[KiCad PCB Design]]  |  **Next:** [[BLDC Motors & SimpleFOC]] — Upgrade from hobby servos to smooth, backdrivable brushless torque control.
