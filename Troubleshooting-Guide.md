# 🛠️ Linorobot2 Hardware Troubleshooting Guide

This troubleshooting guide provides solutions to real-world issues, error codes, and symptoms encountered during the setup, flashing, bringup, and navigation of modern Raspberry Pi Pico / Pico 2 (RP2040 / RP2350), ESP32 / ESP32-S3, and micro-ROS robotics hardware.

---

## 🧭 Troubleshooting Category Index & Quick Navigation Hub

Select your hardware symptom or diagnostic domain below to jump directly to verified troubleshooting procedures, code fixes, and safety rules:

| Diagnostic Category & Domain | Primary Symptoms, Common Error Codes & Targeted Solutions |
| :--- | :--- |
| [🔌 **1. micro-ROS Agent & Serial Comms**](#1-micro-ros-agent-connection-failures) | `Permission denied`, `[termios] error`, baud rate mismatch, port locking (`fuser`) |
| [⚡ **2. Microcontroller Upload & Flashing**](#2-microcontroller-upload--flashing-errors) | `Failed to connect to ESP32`, BOOT button sequence, PlatformIO udev rules, BOOTSEL |
| [🔋 **3. ESP32 Strapping Pins & Boot Hangs**](#3-esp32-boot-hangs--strapping-pin-collisions) | Boot failure on battery, GPIO 0, 2, 12, 15 flash voltage collisions, input-only pins |
| [🧭 **4. IMU Orientation & I2C Bus Detection**](#4-imu-orientation-magnetometer--bno085-i2c-starvation) | `test_sensors` I2C scanner, BNO085 50Hz starvation, ROS REP 103 orientation |
| [⚙️ **5. Motor Inversion & CPR Tuning**](#5-motor-spinning-inversion--incorrect-odometry-direction) | `test_motors` direction check, CPR formula, 3.3V encoder electrical safety |
| [📡 **6. Sonar 3.3V Safety & Latency Spikes**](#6-ultrasonic-range-finder-hc-sr04-hangs--electrical-safety) | 3.3V wide-voltage sensors, `pulseIn` 1-second timeout loop hang fix, 5V level shifter |
| [🗺️ **7. ROS 2 TF & SLAM Bringup**](#7-slam--nav2-pausing-missing-robot-description--tf) | `[joint_state_publisher]: Waiting for robot_description`, missing `odom` TF |
| [📦 **8. PlatformIO Build & Dependency Errors**](#8-platformio-build--dependency-errors) | `ROS_DISTRO` environment detection, `KeyError: ''` resolution, clean rebuilds |
| [🧪 **9. Hardware Bench Test & Bring-up**](#9-hardware-bench-test--bringup) | `test_sensors` per-board procedure, expected bare-board results, USB recovery (`usbreset`) |
| [⚡ **10. Firmware Latency & 50Hz Control Loop**](#10-firmware-latency--control-loop-timing-bottlenecks--50-hz-loop) | I2C clock degradation, contiguous burst read, INA219 50Hz starvation, UART ring buffer sizing |

---

<a id="comms"></a>
<a id="1-micro-ros-agent-connection-failures"></a>
## 1. micro-ROS Agent Connection Failures

### Symptoms:
- Running `ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0` produces:
  ```text
  [1737425652.773743] error    | Termios.cpp | open_port | open error [/dev/ttyACM0] -> Permission denied
  ```
- Or the agent starts, but prints `Waiting for agent...` continuously and fails to establish an XRCE-DDS session.

### Solutions:
1. **Fix Serial Port Permissions**: Add your Linux user account to the `dialout` and `plugdev` groups:
   ```bash
   sudo usermod -a -G dialout,plugdev $USER
   ```
   *Note: Log out and log back in (or run `newgrp dialout`) for group changes to take effect.*
2. **Verify Correct Serial Device**:
   - **Raspberry Pi Pico / Pico 2**: Uses USB CDC ACM (`/dev/ttyACM0` or `/dev/ttyACM1`).
   - **ESP32 / NodeMCU / General Driver**: Uses USB-UART CP2102/CH340 (`/dev/ttyUSB0` or `/dev/ttyUSB1`).
   - Check available serial ports:
     ```bash
     ls /dev/tty* | grep -E 'ACM|USB'
     ```
3. **Check Baud Rate Alignment**: Ensure the micro-ROS agent baud rate matches `firmware/platformio.ini` (the project standardizes the serial `BAUDRATE` at **921600**):
    ```bash
    ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0 -b 921600
    ```

> [!NOTE]
> **Native USB CDC vs. USB-to-UART Bridges**:
> - **Raspberry Pi Pico / Pico 2 (RP2040/RP2350)** and **ESP32-S3** use native on-chip **USB CDC ACM** (`/dev/ttyACM0`), which transfers data via USB DMA at Full-Speed (12 Mbps) with **no physical UART baud rate limits**. The `-b 921600` flag is merely dummy line-coding metadata.
> - **Standard ESP32** (e.g. NodeMCU, Waveshare GenDrv) uses physical **USB-to-UART Bridge ICs** (`/dev/ttyUSB0`, CP2102N / CH340), which are strictly constrained by the physical baud rate clock divider (e.g. 921600 or 1500000 baud).

4. **Close Conflicting Serial Monitors**: Only **one** process can access a serial port at a time. Close Arduino IDE Serial Monitor, `screen`, `miniterm`, or previous background agent processes:
   ```bash
   sudo fuser -k /dev/ttyACM0
   ```

[🔝 Back to Navigation Hub](#-troubleshooting-category-index)

---

<a id="flashing"></a>
<a id="2-microcontroller-upload--flashing-errors"></a>
## 2. Microcontroller Upload & Flashing Errors

### Symptoms:
- PlatformIO flashing fails on ESP32 or Waveshare General Driver boards with:
  ```text
  A fatal error occurred: Failed to connect to ESP32: No serial data received.
  ```

### Solutions:
1. **Hold BOOT Button**: On many ESP32 boards (and the Waveshare General Driver board), hold the physical **`BOOT`** button (pulls GPIO 0 LOW) while PlatformIO displays `Connecting........_____`, then release it once flashing starts.
2. **Install PlatformIO udev Rules**:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/master/scripts/99-platformio-udev.rules | sudo tee /etc/udev/rules.d/99-platformio-udev.rules
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```
3. **Pico / Pico 2 Bootloader Reset**: If `picotool` fails to reset a Raspberry Pi Pico automatically over USB, unplug the cable, hold the white **`BOOTSEL`** button while reconnecting USB, then run `pio run -t upload` again.

[🔝 Back to Navigation Hub](#-troubleshooting-category-index)

---

<a id="strapping"></a>
<a id="3-esp32-boot-hangs--strapping-pin-collisions"></a>
## 3. ESP32 Boot Hangs & Strapping Pin Collisions

### Symptoms:
- ESP32 works normally while connected to USB, but fails to boot when powered on by battery.
- Or flashing succeeds, but upon reboot, the MCU outputs garbage characters in the serial monitor or hangs in download mode.

### Root Cause:
GPIO 0, 2, 12, and 15 are **hardware strapping pins** on the ESP32. Connecting encoder pull-up resistors or motor driver signals to GPIO 12 alters the internal flash voltage (switching from 3.3V to 1.8V), preventing SPI flash read on boot.

### Solutions:
- **Use Web UI Smart Auto-Assign**: In Tab 4 (MCU Pinout Matrix), click **`⚡ Smart Auto-Assign`** to compute conflict-free pin maps that automatically avoid all strapping pins.
- **Safe ESP32 GPIOs for Encoders & Drivers**:
  - `GPIO 4, 13, 14, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, 32, 33`.
  - *Avoid using GPIO 34, 35, 36, 39 for motor drivers (they are input-only ADC pins).*

[🔝 Back to Navigation Hub](#-troubleshooting-category-index)

---

<a id="sensors"></a>
<a id="4-imu-orientation-magnetometer--bno085-i2c-starvation"></a>
## 4. IMU Orientation, Magnetometer & BNO085 I2C Starvation

### Symptoms:
- RViz TF frames show the robot upside down or drifting when stationary.
- Or the BNO085 IMU reports `dataAvailable: false` and stops publishing motion data.

### Solutions:
1. **Run Standalone `test_sensors` Utility**: Flash `test_sensors` to run the built-in I2C bus scanner:
   ```bash
   pio run -d test_sensors -e <your_board> -t upload
   ```
   Verify that your IMU is detected at I2C address `0x68` (MPU6050/MPU9250) or `0x4A`/`0x4B` (BNO080/BNO085).
2. **Verify ROS REP 103 Coordinate Orientation**:
   - **X axis**: Forward (+)
   - **Y axis**: Left (+)
   - **Z axis**: Up (+)
   - On flat ground, the Z-axis linear acceleration must read approximately **$+9.81 m/s^2$** (or $0 rad/s$ angular velocity when still).
3. **Prevent BNO085 State-Machine Starvation**: The BNO085 sensor processor requires continuous non-blocking polling at 50Hz. Never insert blocking `delay()` calls into the main control loop.

[🔝 Back to Navigation Hub](#-troubleshooting-category-index)

---

<a id="motors"></a>
<a id="5-motor-spinning-inversion--incorrect-odometry-direction"></a>
## 5. Motor Spinning Inversion & Incorrect Odometry Direction

### Symptoms:
- When sending forward `/cmd_vel` (`linear.x: 0.2`), one wheel spins backward, causing the robot to spin in place.
- Or wheel odometry values on `/odom/unfiltered` decrease instead of increasing during forward motion.

### Solutions:
1. **Run `test_motors` Diagnostic Utility**:
   ```bash
   pio run -d test_motors -e <your_board> -t upload
   ```
   The utility spins Motor 1 through Motor 4 forward sequentially for 3 seconds each.
2. **Invert Motor Direction**: If Motor 1 spins backward, set `MOTOR1_INV true` in your configuration header.
3. **Invert Encoder Direction**: If the motor spins forward but the reported RPM/speed is negative, set `MOTOR1_ENCODER_INV true`.
4. **Accurate Counts Per Revolution (CPR) Formula**:
   $$\text{CPR} = \text{Encoder PPR (Pulses Per Revolution)} \times 4 \times \text{Gearbox Ratio}$$
   *(e.g., 11 PPR encoder with a 30:1 gearbox has $\text{CPR} = 11 \times 4 \times 30 = 1320$).*
5. **⚡ Encoder 3.3V Electrical Safety**:
   > [!WARNING]
   > Do **NOT** connect encoder VCC to 5V if the encoder output pins feed directly into the MCU. Modern Pico and ESP32 GPIOs are **NOT 5V-tolerant**. Always power encoder logic from the MCU's **3.3V** output pin.

[🔝 Back to Navigation Hub](#-troubleshooting-category-index)

---

<a id="sonar"></a>
<a id="6-ultrasonic-range-finder-hc-sr04-hangs--electrical-safety"></a>
## 6. Ultrasonic Range Finder (HC-SR04) Hangs & Electrical Safety

### Symptoms:
- Main control loop frequency drops drastically from 50Hz (20ms) to 1Hz (1000ms).
- Or microcontroller GPIO fails permanently after connecting an HC-SR04 sensor.

### Root Causes & Solutions:
1. **⚡ 5V Overvoltage Hazard on ECHO Pin**:
   > [!CAUTION]
   > Standard 5V HC-SR04 sensors output a **5V logic pulse on the `ECHO` pin** that will destroy 3.3V GPIOs on Raspberry Pi Pico and ESP32.
   > - **Recommended**: Use native 3.3V-compatible sensors like **HC-SR04P**, **RCWL-1601**, or **US-100**.
   > - If using legacy 5V HC-SR04, connect a 1kΩ / 2kΩ resistor voltage divider or logic level shifter to scale the `ECHO` signal down to 3.3V.
2. **Missing Sensor Timeout (1000ms Hang)**:
   - If `#define USE_SONAR` is enabled without an HC-SR04 sensor physically connected, `pulseIn(ECHO_PIN, HIGH)` blocks execution for 1 full second every cycle.
   - **Fix**: Disable `#define USE_SONAR` when no physical sonar is wired.

[🔝 Back to Navigation Hub](#-troubleshooting-category-index)

---

<a id="nav"></a>
<a id="7-slam--nav2-pausing-missing-robot-description--tf"></a>
## 7. SLAM / Nav2 Pausing (Missing Robot Description & TF)

### Symptoms:
- `linorobot2_bringup` launches, but SLAM or Nav2 navigation does not start. RViz reports missing transform from `odom` to `base_link`.

### Solution:
- The ROS 2 Navigation stack requires an initial pose estimate (or active SLAM node publishing `map ➔ odom`).
- Ensure the generated URDF Xacro file from the Web UI (`tools/robot_config_engine/generate_config.py --merge`) is installed in your robot description package so `robot_state_publisher` can broadcast the full transform tree.

[🔝 Back to Navigation Hub](#-troubleshooting-category-index)

---

<a id="build"></a>
<a id="8-platformio-build--dependency-errors"></a>
## 8. PlatformIO Build & Dependency Errors

### Symptoms:
```text
Configuring rpipico2 with transport serial
KeyError: ''
File ".../platformio/builder/main.py", line 173
```

### Solution:
This error occurs when `board_microros_distro` cannot be detected from the environment.
- Export your ROS 2 distribution before building:
  ```bash
  export ROS_DISTRO=jazzy
  ```
- Or specify `board_microros_distro = jazzy` in `firmware/platformio.ini`.

[🔝 Back to Navigation Hub](#-troubleshooting-category-index)

---

<a id="bench"></a>
<a id="9-hardware-bench-test--bringup"></a>

### 8.3 Multi-Distro micro-ROS Timer Initialization (`rclc_timer_init_default` vs `default2`)

**Symptom**: Compilation error on ROS 2 Humble when compiling firmware timer callbacks:
```text
error: 'rclc_timer_init_default2' was not declared in this scope
```

**Root Cause**: `rclc_timer_init_default2` was introduced in newer micro-ROS distributions (Jazzy/Rolling) and does not exist in ROS 2 Humble.

**Solution**: The firmware uses `rclc_timer_init_default` with an explicit cast `(rcl_timer_callback_t)`:
```c
rclc_timer_init_default(
    &control_timer,
    &support,
    RCL_MS_TO_NS(CONTROL_TIMER),
    (rcl_timer_callback_t) controlCallback
);
```
This guarantees 100% build compatibility across all active ROS 2 distributions: **Humble, Jazzy, Lyrical, and Rolling**.

---

## 9. Hardware Bench Test & Bring-up

### Procedure (one MCU, one bench port)

1. **Build inside an isolated sandbox** (Distrobox `jazzy` for ROS 2 Jazzy, or a KVM with ROS — never pollute the host toolchain):
   ```bash
   distrobox enter jazzy -- bash -lc "cd <repo> && . /opt/ros/jazzy/setup.bash && ROS_DISTRO=jazzy pio run -e <env> -d test_sensors"
   ```
2. **Flash to the attached MCU** (repeat 3–4 times with a short pause between; the MCU may need a reset to enter download mode):
   ```bash
   distrobox enter jazzy -- bash -lc "cd <repo> && pio run -e <env> -d test_sensors -t upload --upload-port /dev/ttyUSB0"
   ```
3. **Capture serial for ~20 s at 921600 baud** (the unified project `BAUDRATE`), then read the diagnostics banner:
   ```bash
   python3 -c "import serial,time as t; s=serial.Serial('/dev/ttyUSB0',921600,timeout=1); end=t.time()+20
   while t.time()<end:
       if s.in_waiting: print(s.read_all().decode('utf8','replace'))"
   ```
   - `pyserial` install under PEP 668-managed sandboxes: use your distro's `apt`/`dnf` package (e.g. `python3-serial`), not `pip`.

### Expected results on a **bare** MCU (no peripherals wired)

| Board target | Serial | I2C scanner | IMU | Magnetometer | Battery | Sonar |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Pico / Pico 2 (`/dev/ttyACM0`) | OK at 921600 | empty bus | `[-] FAILED` **expected** | `[-] FAILED` **expected** | `0 V` (no wiring) | `inf m` |
| ESP32 / NodeMCU (`/dev/ttyUSB0`) | OK at 921600 | empty bus | `[-] FAILED` **expected** (Wire err 263) | `[-] FAILED` **expected** | live reading if a divider/loop is wired to the ADC pin | live distance if HC-SR04 wired (`inf` if not) |
| Waveshare General Driver Board (ESP32) | OK at 921600 | onboard IMU + INA219 detected | `[+] initialized successfully` | `[+] initialized successfully` | INA219 reading (real supply) | `inf m` (no sonar on board) |

> [!NOTE]
> A bare MCU with no I2C IMU must be flashed with a `USE_FAKE_IMU` configuration to run the full firmware; `test_sensors` legitimately reports IMU/magnetometer failure until an IMU is present on the bus.

### Recover a stuck USB CDC / UART MCU (no unplug needed)

```bash
lsusb                                   # identify VID:PID
usbreset 2e8a:000f                      # Raspberry Pi Pico / Pico 2 (PICOBOOT)
usbreset 10c4:ea60                      # Silicon Labs CP210x (ESP32 UART)
usbreset 303a:0009                      # ESP32-S3 native USB-Serial/JTAG
```

### Wi-Fi bring-up (ESP32 targets)

Create `config/custom/wifi_config.h` from `wifi_config.h.template` **with your own values** (never commit credentials):

```c
#define WIFI_AP_LIST {{"YOUR_WIFI_SSID", "YOUR_WIFI_PASSWORD"}, {NULL, NULL}}
#define AGENT_IP { 192, 168, 1, 100 }      // ROS 2 host IP
#define SYSLOG_SERVER { 192, 168, 1, 100 } // Syslog server IP
```

---

## 🧭 Navigation

* [[Home]]
* [[🌐 Web UI Configuration Guide|Web-UI-Tutorial]]
* [[🛠️ Development Guide|Development-Guide]]
* [[📋 Changelog|Change-Log]]
* [[📌 Roadmap & TODO List|Roadmap-and-TODO]]
* [[🤖 AI Configuration Engine Tutorial|Robot-Config-Engine-Tutorial]]

---

<a id="10-firmware-latency--control-loop-timing-bottlenecks--50-hz-loop"></a>
## 10. Firmware Latency & Control Loop Timing Bottlenecks (< 50 Hz Loop)

### Symptoms:
- micro-ROS control loop output (`/odom/unfiltered`, `/imu/data_raw`) hovers around **~35–40 Hz** instead of the configured 50 Hz (`20ms` cycle).
- Serial monitor outputs runtime errors on ESP32 startup:
  ```text
  [    25][E][HardwareSerial.cpp:526] setRxBufferSize(): RX Buffer can't be resized when Serial is already running. Set it before calling begin().
  [    27][E][HardwareSerial.cpp:543] setTxBufferSize(): TX Buffer can't be resized when Serial is already running. Set it before calling begin().
  ```
- Control callback execution time exceeds 20ms due to multi-byte I2C register poll loops.

### Root Causes & Solutions:

1. **I2C Clock Frequency Degradation (100 kHz Reset)**:
   - *Problem*: Calling `Wire.begin()` inside sensor driver initialization methods (e.g. `QMI8658IMU::startSensor()`) after board initialization resets the ESP32 hardware I2C peripheral from 400 kHz fast mode back to 100 kHz standard mode.
   - *Fix*: Rely on `BOARD_INIT` to initialize `Wire.begin()` and `Wire.setClock(400000)`. Do not call parameterless `Wire.begin()` inside individual sensor classes.

2. **Multi-Pass Register Reads vs Contiguous Burst Reads**:
   - *Problem*: Reading Ax, Ay, Az, Gx, Gy, Gz using 6 separate 2-byte register queries generates 6 individual I2C start/stop sequences and bus turnarounds, taking ~2.5ms.
   - *Fix*: Use a single 12-byte contiguous burst read (`Wire.requestFrom((uint8_t)QMI8658_ADDR, (uint8_t)12)`) starting from `Qmi8658Register_Ax_L`. Never call `Wire.endTransmission()` after `Wire.requestFrom()`.

3. **High-Frequency Battery Telemetry Polling**:
   - *Problem*: Calling `getBattery()` (INA219 5-register read) on every 20ms control loop tick introduces 3–5ms of bus blocking, starving the PID control callback.
   - *Fix*: Throttle battery reading inside `publishData()` to `BATTERY_TIMER` interval (2000ms) using `EXECUTE_EVERY_N_MS(BATTERY_TIMER, { ... })`.

4. **UART Ring Buffer Sizing Before `Serial.begin()`**:
   - *Problem*: Calling `Serial.setRxBufferSize()` or `Serial.setTxBufferSize()` on ESP32 after `Serial.begin()` fails silently or throws runtime errors, causing serial write blocking during multi-message micro-ROS publishing bursts.
   - *Fix*: Place `Serial.setRxBufferSize(1024)` and `Serial.setTxBufferSize(1024)` *before* `Serial.begin(BAUDRATE)`.

[🔝 Back to Navigation Hub](#-troubleshooting-category-index)
