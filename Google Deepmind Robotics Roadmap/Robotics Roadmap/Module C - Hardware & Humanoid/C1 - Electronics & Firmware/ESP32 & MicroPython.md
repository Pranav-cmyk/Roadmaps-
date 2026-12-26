# ESP32, MicroPython & Arduino IDE (Deferred Hardware)

> **Parked until you buy an ESP32/Arduino board (~₹400–₹800).** Covers X post repos #01–03.

### Why Microcontrollers Sit *Under* Raspberry Pi 5

Linux (RPi 5) has millisecond scheduling jitter. An **ESP32 / STM32** runs **microsecond-accurate** PWM, encoders, and E-stops, streaming packets to the RPi 5 over USB/UART/CAN.

**Read / clone:** [Arduino IDE (`arduino/arduino-ide`)](https://github.com/arduino/arduino-ide) · [MicroPython (`micropython/micropython`)](https://github.com/micropython/micropython) · [ESP32 Arduino Core (`espressif/arduino-esp32`)](https://github.com/espressif/arduino-esp32) · [Random Nerd ESP32 Guide](https://randomnerdtutorials.com/)

### Daily milestones

- [ ] **Day 1 (~45 min) — ESP32 Pins & Toolchain:** [DroneBot Workshop ESP32](https://www.youtube.com/watch?v=Pr7b_Tx_ilE) + skim [ESP32 Step-by-Step](https://www.youtube.com/watch?v=tc3Qnf79Ny8). *Focus:* strapping pins (`GPIO0`, `2`, `12`, `15`), `3.3 V` limits, dual-core FreeRTOS, Arduino Core vs ESP-IDF. *Done:* pick valid I2C/PWM/button GPIOs using [Random Nerd Tutorials](https://randomnerdtutorials.com/).
- [ ] **Day 2 (~40 min) — Non-Blocking C++:** Timing/buttons/PWM sections of [Arduino Full Course](https://www.youtube.com/watch?v=9sbdzBAFqTw). *Focus:* why `delay()` breaks safety loops; rollover-safe `(uint32_t)(now - last) >= interval`. *Done:* **Ex 1** runs PWM + debounce in Tinkercad with zero `delay()`.
- [ ] **Day 3 (~35 min) — MicroPython & Telemetry:** [ESP32 & MicroPython (Thonny)](https://www.youtube.com/watch?v=U-_W2WzajPY) + [MicroPython Projects](https://www.youtube.com/watch?v=7FinwfZxsLk). *Focus:* rapid MicroPython bring-up (`I2C`, UDP) vs C++ (`arduino-esp32`) kHz loops. *Done:* **Ex 2** I2C IMU → UDP sender + receiver ready to flash.

### Try it — Once Funded / Tinkercad Now

- [ ] **Ex 1 (In Tinkercad Now):** Write a non-blocking `millis()` PWM + button debounce sketch (never use `delay()` in robot firmware!).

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

- [ ] **Ex 2 (Once Bought):** Read an IMU over I2C on ESP32 and stream orientation packets over Wi-Fi/UDP to your LOQ!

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

← [[KiCad PCB Design]]  |  **Next:** [[BLDC Motors & SimpleFOC]] — Upgrade from hobby servos to smooth, backdrivable brushless torque control.
