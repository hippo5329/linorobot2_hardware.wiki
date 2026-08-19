# 🛠️ Linorobot2 Hardware Troubleshooting Guide

This troubleshooting guide provides solutions to real-world issues, error codes, and symptoms encountered during the setup, flashing, bringup, and navigation of modern Raspberry Pi Pico / Pico 2 (RP2040 / RP2350), ESP32 / ESP32-S3, and micro-ROS robotics hardware.

---

## 🧭 Troubleshooting Category Index

```mermaid
flowchart TD
    Root["🛠️ Linorobot2 Hardware Diagnostic Flowchart"]
    Root ==> Comms["1️⃣ micro-ROS Agent & Serial Comms<br/>Permission Denied • Baud Rate Mismatch • Port Locking"]
    Comms ==> Flash["2️⃣ Flashing & Bootloader Recovery<br/>BOOT Button Sequence • udev Rules • BOOTSEL Reset"]
    Flash ==> Power["3️⃣ ESP32 Strapping Pins & Boot Hangs<br/>GPIO 0, 2, 12, 15 Flash Voltage Collisions"]
    Power ==> Sensors["4️⃣ IMU Orientation & I2C Bus Detection<br/>test_sensors Scanner • BNO085 50Hz Polling Starvation"]
    Sensors ==> Motors["5️⃣ Motor Inversion & CPR Tuning<br/>test_motors Diagnostic • Odometry Direction Verification"]
    Motors ==> Sonar["6️⃣ Sonar 3.3V Safety & Latency Spikes<br/>3.3V Wide Voltage Sensors • pulseIn 1s Timeout Hangs"]
    Sonar ==> Nav["7️⃣ ROS 2 TF & SLAM Bringup<br/>robot_description • Odom Transform Tree Broadcast"]
    Nav ==> Build["8️⃣ PlatformIO Build Errors<br/>ROS_DISTRO Environment Detection • KeyError Resolution"]

    classDef rootNode fill:#1e1b4b,stroke:#818cf8,stroke-width:3px,color:#ffffff,font-size:16px,font-weight:bold;
    classDef commsNode fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff,font-size:14px,font-weight:bold;
    classDef flashNode fill:#701a75,stroke:#e879f9,stroke-width:2px,color:#fdf4ff,font-size:14px,font-weight:bold;
    classDef powerNode fill:#7c2d12,stroke:#fb923c,stroke-width:2px,color:#fff7ed,font-size:14px,font-weight:bold;
    classDef sensorNode fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5,font-size:14px,font-weight:bold;
    classDef motorNode fill:#831843,stroke:#f472b6,stroke-width:2px,color:#fdf2f8,font-size:14px,font-weight:bold;
    classDef sonarNode fill:#78350f,stroke:#fbbf24,stroke-width:2px,color:#fffbeb,font-size:14px,font-weight:bold;
    classDef navNode fill:#14532d,stroke:#4ade80,stroke-width:2px,color:#f0fdf4,font-size:14px,font-weight:bold;
    classDef buildNode fill:#312e81,stroke:#a5b4fc,stroke-width:2px,color:#eef2ff,font-size:14px,font-weight:bold;

    class Root rootNode;
    class Comms commsNode;
    class Flash flashNode;
    class Power powerNode;
    class Sensors sensorNode;
    class Motors motorNode;
    class Sonar sonarNode;
    class Nav navNode;
    class Build buildNode;
```

---

### ⚡ Interactive Navigation Directory & Category Hub

| Category & Domain | Primary Symptoms & Targeted Diagnostics | Quick Section Link |
| :--- | :--- | :---: |
| [🔌 **1. Serial & micro-ROS Comms**](#1-micro-ros-agent-connection-failures) | `Permission denied`, `[termios] error`, baud rate mismatch, port locking (`fuser`) | [👉 **Section 1: Serial Comms**](#1-micro-ros-agent-connection-failures) |
| [⚡ **2. Upload & Flashing**](#2-microcontroller-upload--flashing-errors) | `Failed to connect to ESP32`, BOOT button sequence, PlatformIO udev rules, BOOTSEL | [👉 **Section 2: Flashing & Upload**](#2-microcontroller-upload--flashing-errors) |
| [🔋 **3. ESP32 Strapping Pins**](#3-esp32-boot-hangs--strapping-pin-collisions) | Boot failure on battery, GPIO 0, 2, 12, 15 flash voltage collisions, input-only pins | [👉 **Section 3: Strapping Pins**](#3-esp32-boot-hangs--strapping-pin-collisions) |
| [🧭 **4. IMU & Sensors**](#4-imu-orientation-magnetometer--bno085-i2c-starvation) | `test_sensors` I2C scanner, BNO085 50Hz starvation, ROS REP 103 orientation | [👉 **Section 4: IMU & Sensors**](#4-imu-orientation-magnetometer--bno085-i2c-starvation) |
| [⚙️ **5. Motors & Encoders**](#5-motor-spinning-inversion--incorrect-odometry-direction) | `test_motors` direction check, CPR formula, 3.3V encoder electrical safety | [👉 **Section 5: Motors & Encoders**](#5-motor-spinning-inversion--incorrect-odometry-direction) |
| [📡 **6. Sonar Safety & Latency**](#6-ultrasonic-range-finder-hc-sr04-hangs--electrical-safety) | 3.3V wide-voltage sensors, `pulseIn` 1-second timeout loop hang fix, 5V level shifter | [👉 **Section 6: Sonar Safety**](#6-ultrasonic-range-finder-hc-sr04-hangs--electrical-safety) |
| [🗺️ **7. ROS 2 TF & SLAM**](#7-slam--nav2-pausing-missing-robot-description--tf) | `[joint_state_publisher]: Waiting for robot_description`, missing `odom` TF | [👉 **Section 7: SLAM & TF**](#7-slam--nav2-pausing-missing-robot-description--tf) |
| [📦 **8. PlatformIO Build**](#8-platformio-build--dependency-errors) | `ROS_DISTRO` environment detection, `KeyError: ''` resolution, clean rebuilds | [👉 **Section 8: PlatformIO Build**](#8-platformio-build--dependency-errors) |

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
3. **Check Baud Rate Alignment**: Ensure the micro-ROS agent baud rate matches `firmware/platformio.ini` (`monitor_speed = 115200` by default):
   ```bash
   ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0 -b 115200
   ```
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

## 🧭 Navigation

* [[Home]]
* [[🌐 Web UI Configuration Guide|Web-UI-Tutorial]]
* [[🛠️ Development Guide|Development-Guide]]
* [[📋 Changelog|Change-Log]]
* [[📌 Roadmap & TODO List|Roadmap-and-TODO]]
* [[🤖 AI Configuration Engine Tutorial|Robot-Config-Engine-Tutorial]]
