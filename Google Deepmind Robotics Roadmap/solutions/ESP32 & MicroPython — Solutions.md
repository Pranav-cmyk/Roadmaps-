# ESP32 & MicroPython — Solutions
*Back to note: [[ESP32 & MicroPython]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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

