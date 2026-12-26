# ESP32, MicroPython & Arduino IDE (Deferred Hardware)

> **Parked until you buy an ESP32/Arduino board (~₹400–₹800).** Includes repos #01–03 from your X post!

### Why Microcontrollers Sit *Under* Raspberry Pi 5

Linux (RPi 5) can pause for milliseconds scheduling background tasks. An **ESP32 / STM32** microcontroller runs tight **microsecond-accurate** PWM, encoder reads, and safety E-stops — streaming sensor packets up to the RPi 5 over USB/UART/CAN!

**Read / clone:** [Arduino IDE (`arduino/arduino-ide`)](https://github.com/arduino/arduino-ide) · [MicroPython (`micropython/micropython`)](https://github.com/micropython/micropython) · [ESP32 Arduino Core (`espressif/arduino-esp32`)](https://github.com/espressif/arduino-esp32) · [Random Nerd ESP32 Guide](https://randomnerdtutorials.com/)

### Daily milestones

- [ ] **Day 1 (~45 min) — ESP32 Architecture & Toolchain:** Watch [DroneBot Workshop — ESP32 for Beginners (Arduino & ESP-IDF)](https://www.youtube.com/watch?v=Pr7b_Tx_ilE) (hardware pins, PWM/ADC/I2C/SPI overview) and skim [Getting Started with ESP32 Step-by-Step](https://www.youtube.com/watch?v=tc3Qnf79Ny8).
	- **Learn specifically:** Which GPIOs are safe vs strapping pins (`GPIO0`, `2`, `12`, `15`), `3.3 V`-only logic limits, dual-core FreeRTOS architecture, and the difference between Arduino Core and ESP-IDF.
	- **Done when:** You can pick valid I2C, PWM, and button GPIOs on paper using [Random Nerd Tutorials](https://randomnerdtutorials.com/) without triggering boot-mode lockouts.
- [ ] **Day 2 (~40 min) — Non-Blocking Arduino C++ Timing:** Watch the timing, buttons, and PWM sections of [Arduino Full Course for Absolute Beginners](https://www.youtube.com/watch?v=9sbdzBAFqTw).
	- **Learn specifically:** Why `delay()` freezes safety loops and encoder interrupts; replacing blocking waits with `(uint32_t)(now - last) >= interval` (rollover-safe!).
	- **Done when:** **Ex 1** compiles cleanly and toggles PWM brightness + debounced button presses smoothly in Tinkercad with zero `delay()` calls.
- [ ] **Day 3 (~35 min) — MicroPython & Telemetry Path:** Watch [Getting Started with ESP32 & MicroPython (Thonny)](https://www.youtube.com/watch?v=U-_W2WzajPY) and the sensor/Wi-Fi walkthrough in [ESP32 MicroPython Projects for Beginners](https://www.youtube.com/watch?v=7FinwfZxsLk).
	- **Learn specifically:** When to prototype quickly in MicroPython (`I2C` bring-up, UDP streaming) vs dropping into C++ (`arduino-esp32`) for deterministic kHz loops.
	- **Done when:** You have the complete **Ex 2** I2C IMU → Wi-Fi/UDP sender + Python receiver ready to flash the day your board arrives.

### Try it — Once Funded / Tinkercad Now

- [ ] **Ex 1 (In Tinkercad Now):** Write a non-blocking `millis()` PWM + button debounce sketch (never use `delay()` in robot firmware!).

> [!check]- Solution — Ex 1
> Complete, non-blocking Arduino C++ sketch (works directly on **Tinkercad Arduino Uno** — pin `9` PWM, pin `2` button to `GND` — and on **ESP32 Arduino Core** by swapping `PWM_PIN = 25`, `BTN_PIN = 4`):
> ```cpp
> #include <Arduino.h>
>
> constexpr uint8_t  PWM_PIN     = 9;     // ESP32: use GPIO 25 (or any output-capable pin)
> constexpr uint8_t  BTN_PIN     = 2;     // ESP32: use GPIO 4 (internal pull-up, active LOW)
> constexpr uint32_t DEBOUNCE_MS = 25;    // ignores mechanical bounce under 25 ms
> constexpr uint32_t PWM_STEP_MS = 10;    // 100 Hz smooth ramp update
>
> // Button debounce state
> bool     lastRaw     = HIGH;
> bool     stableState = HIGH;
> uint32_t lastEdgeMs  = 0;
>
> // PWM state
> bool     ledEnabled  = true;
> uint8_t  duty        = 0;
> int8_t   dir         = 1;
> uint32_t lastPwmMs   = 0;
>
> void setup() {
>   pinMode(BTN_PIN, INPUT_PULLUP);       // pressed == LOW
>   pinMode(PWM_PIN, OUTPUT);
>   Serial.begin(115200);
>   // Note: On ESP32 Core v3.x, analogWrite() works out of the box.
>   // For custom frequency/resolution use: ledcAttach(PWM_PIN, 20000, 8);
> }
>
> void loop() {
>   const uint32_t now = millis();        // subtraction handles 49.7-day uint32 rollover!
>
>   // 1) Non-blocking button debounce
>   const bool raw = digitalRead(BTN_PIN);
>   if (raw != lastRaw) {
>     lastRaw = raw;
>     lastEdgeMs = now;
>   }
>   if ((now - lastEdgeMs) >= DEBOUNCE_MS && raw != stableState) {
>     stableState = raw;
>     if (stableState == LOW) {           // trigger once per clean press
>       ledEnabled = !ledEnabled;
>       Serial.println(ledEnabled ? "PWM ON" : "PWM OFF");
>     }
>   }
>
>   // 2) Non-blocking PWM triangle ramp (100 Hz update rate)
>   if ((now - lastPwmMs) >= PWM_STEP_MS) {
>     lastPwmMs = now;
>     if (ledEnabled) {
>       if (duty == 255) dir = -1;
>       else if (duty == 0) dir = 1;
>       duty += dir;
>       analogWrite(PWM_PIN, duty);
>     } else {
>       analogWrite(PWM_PIN, 0);
>     }
>   }
>   // Loop stays <10 us/iteration -> free to poll encoders, I2C, or E-stop!
> }
> ```
> **Why `(now - lastEdgeMs) >= DEBOUNCE_MS` matters:** Unsigned subtraction wraps modulo $2^{32}$, so it stays bug-free even when `millis()` overflows after `49.7` days — never write `if (now >= last + interval)`!

- [ ] **Ex 2 (Once Bought):** Read an IMU over I2C on ESP32 and stream orientation packets over Wi-Fi/UDP to your LOQ!

> [!check]- Solution — Ex 2
> **Wiring (`MPU-6050` → ESP32 DevKit, strictly `3.3 V`):** `VCC → 3V3`, `GND → GND`, `SDA → GPIO 21`, `SCL → GPIO 22` (I2C address `0x68` with `AD0 → GND`).
>
> **MicroPython (`main.py` on ESP32 via Thonny) — 100 Hz IMU → UDP streamer:**
> ```python
> import math, network, socket, struct, time
> from machine import I2C, Pin
>
> WIFI_SSID, WIFI_PASS = "YOUR_WIFI", "YOUR_PASS"
> LOQ_IP, UDP_PORT     = "192.168.1.50", 5005   # laptop IP on same LAN
> MPU_ADDR             = 0x68
>
> wlan = network.WLAN(network.STA_IF)
> wlan.active(True)
> wlan.connect(WIFI_SSID, WIFI_PASS)
> while not wlan.isconnected():
>     time.sleep_ms(200)
> print("ESP32 IP:", wlan.ifconfig()[0])
>
> i2c = I2C(0, scl=Pin(22), sda=Pin(21), freq=400_000)
> i2c.writeto_mem(MPU_ADDR, 0x6B, b"\x00")      # wake MPU-6050 (PWR_MGMT_1 = 0)
> sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
>
> roll = pitch = 0.0
> t_prev = time.ticks_us()
>
> while True:
>     raw = i2c.readfrom_mem(MPU_ADDR, 0x3B, 14)  # 6B accel + 2B temp + 6B gyro
>     ax, ay, az, _t, gx, gy, gz = struct.unpack(">hhhhhhh", raw)
>     ax, ay, az = ax / 16384.0, ay / 16384.0, az / 16384.0   # ±2g
>     gx, gy, gz = gx / 131.0,   gy / 131.0,   gz / 131.0     # ±250 deg/s
>
>     t_now = time.ticks_us()
>     dt = time.ticks_diff(t_now, t_prev) * 1e-6
>     t_prev = t_now
>
>     acc_roll  = math.degrees(math.atan2(ay, az))
>     acc_pitch = math.degrees(math.atan2(-ax, math.sqrt(ay*ay + az*az)))
>     roll  = 0.98 * (roll  + gx * dt) + 0.02 * acc_roll
>     pitch = 0.98 * (pitch + gy * dt) + 0.02 * acc_pitch
>
>     pkt = struct.pack("<Ifff", time.ticks_ms(), roll, pitch, gz)  # 16 bytes
>     sock.sendto(pkt, (LOQ_IP, UDP_PORT))
>     time.sleep_ms(10)                                               # ~100 Hz
> ```
> **Receiver on your LOQ laptop (`udp_rx.py`):**
> ```python
> import socket, struct
> sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
> sock.bind(("0.0.0.0", 5005))
> while True:
>     data, addr = sock.recvfrom(64)
>     t_ms, roll, pitch, gz = struct.unpack("<Ifff", data)
>     print(f"[{t_ms:>7d} ms] roll={roll:+6.2f}°  pitch={pitch:+6.2f}°  gz={gz:+6.2f}°/s")
> ```
> **Tip:** Prefer **UDP** (not TCP) for real-time telemetry — dropping 1 stale packet is far better than head-of-line blocking a control loop waiting for retransmission!

---

← [[KiCad PCB Design]]  |  **Next:** [[BLDC Motors & SimpleFOC]] — Upgrade from hobby servos to smooth, backdrivable brushless torque control.
