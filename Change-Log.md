# Linorobot2 Hardware Changelog

All notable changes, architectural improvements, and new features in the `linorobot2_hardware` project are documented in this log.

---

## [Unreleased / Latest] — 2026-08-19

### 🚀 Major Highlights

- **AI Robot Configuration Engine & Interactive Web UI Studio**:
  - Full client-side 5-tab Configuration Studio in `tools/robot_config_engine/web/` (`index.html`, `app.js`, `style.css`).
  - Real-time kinematics HUD with linear/angular speed, CPR, ticks/m, and maximum acceleration ($a_{max}$) estimation badge.
  - Interactive electrical safety inspector preventing pin collisions, invalid ADC channels, and strapping pin hazards.
  - Multi-artifact generation: C++ configuration header, PlatformIO environment, and ROS 2 URDF Xacro descriptions.
  - Built-in zero-dependency Python backend runner (`server.py`) with real-time SSE streaming terminal output and process abort control.
  - 1-Click execution buttons: Toolchain setup, configuration merge & commit, firmware build, MCU flash, and standalone diagnostics.

- **Smart Auto-Assign Pinout Algorithm for Raspberry Pi Pico & Pico 2**:
  - Implemented conflict-free 4WD Mecanum and Skid Steer GPIO auto-allocation across all 26 GPIOs of RP2040/RP2350.
  - Allocates 4 motor drivers (12 PWM/DIR lines), 4 hardware PIO quadrature encoders (8 GPIOs decoded in parallel with zero CPU load), I2C (`GP0`/`GP1`), Sonar (`GP22`/`GP27`), Battery ADC (`GP26`), and Status LED (`GP25`).
  - Added reference preset `mech_pico2` (`tools/robot_config_engine/examples/mech_pico2.json`).

- **Standalone Hardware Diagnostics Utilities**:
  - **`test_sensors`**: Standalone I2C bus scanner (`i2cdetect`) and 50Hz sensor polling loop with 1Hz throttled log output, Euler RPY orientation readouts, battery telemetry, and sonar range.
  - **`test_motors`**: Sequential motor verification spinning each motor forward/reverse, verifying CPR and directional inversion, and measuring maximum linear speed ($m/s$) and stopping distance.
  - **`test_acc`**: Dynamic acceleration and velocity profiling executing stepped PWM bursts (100%, 50%, 25%), calculating discrete derivative accelerations ($m/s^2$, $rad/s^2$), and correlating with IMU linear acceleration.

- **Micro-ROS Telemetry & Upstream Refinements**:
  - Implemented `#ifdef`-guarded `sensor_msgs/msg/BatteryState` (`/battery`) and `sensor_msgs/msg/Range` (`/range/sonar`) publishers in main firmware.
  - Added battery capacity (Ah), nominal voltage, and low-voltage alert threshold configurations.
  - Fixed ultrasonic HC-SR04 `ECHO_PIN` `pinMode(INPUT)` initialization.
  - Fixed BNO085 state-machine starvation by maintaining 50Hz non-blocking polling loops.

- **Raspberry Pi Pico W & Pico 2 W Support**:
  - Added build environments and pinouts for `picow` and `pico2w`.
  - Enabled background WiFi OTA update server (`PicoOTA`) and Syslog telemetry (`Syslog`) while micro-ROS runs on high-speed USB Serial.

- **ROS 2 Universal Multi-Distro Compatibility**:
  - Verified full micro-ROS compatibility across **ROS 2 Humble**, **ROS 2 Jazzy**, **ROS 2 Lyrical**, and **ROS 2 Rolling** with a single unified codebase.
  - Standardized timer callback function pointers with explicit `(rcl_timer_callback_t)` casts.

---

## [Upstream Merged Releases]

### Merged into `linorobot/linorobot2_hardware:jazzy`
- **PR #140 (`0afacf0`)**: `ci: fix ROS 2 RMW package resolution and add branch triggers in GitHub workflows`.
- **PR #142 (`b0a4bfc`, `72c5842`)**: `feat(test_motors): standalone motor diagnostics utility and Paul Bouchier co-authorship attribution`.
- **PR #143 (`a9768bb`)**: `feat(tools): add test_sensors standalone I2C scanner, sensor diagnostics utility, and sonar pinMode fix`.

---

## 🛠️ Detailed Component Changes

### Firmware & Drivers
- Restored standard Arduino `.ino` entry points (`firmware/src/firmware.ino`, `calibration/calibration.ino`) for full Arduino IDE and PlatformIO parity.
- Re-architected motor driver abstractions for BTS7960, Generic 2-IN (L298N / TB6612), and Generic 1-IN drivers.
- Added `-1` fallback pin handling for 2WD differential drive configurations on 4-motor headers.

### Tools & Configuration Engine
- Implemented JSON schema validator (`tools/robot_config_engine/validator.py`) with MCU-specific electrical safety checks (ESP32 strapping pins, input-only pins, RP2040 ADC bounds).
- Created automated reference specifications:
  - `scout_pico2.json`: 2WD Differential Drive on Raspberry Pi Pico 2
  - `mech_pico2.json`: 4WD Mecanum on Raspberry Pi Pico 2
  - `mech_esp32.json`: 4WD Mecanum on ESP32
  - `crawler_esp32s3.json`: 4WD Skid Steer on ESP32-S3
  - `scout_pico2w.json`: 2WD Differential Drive on Pico 2 W with WiFi telemetry
- Added comprehensive unit test suite (`test_config_engine.py`) covering schema validation, kinematic math, pin collision prevention, and code generation.
