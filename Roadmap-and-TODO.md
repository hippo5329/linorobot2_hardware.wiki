# Linorobot2 Hardware Ongoing Plan & TODO List

This document tracks active development objectives, upcoming milestones, prioritized feature roadmaps, and tasks under review for the `linorobot2_hardware` ecosystem.

---

## 🧭 High-Level Milestones

```mermaid
flowchart TD
    subgraph P1["🚀 Phase 1: Upstream Sync & Web Studio (Completed)"]
        direction LR
        P1_1["✅ Modular .ino<br/>Arduino IDE & PlatformIO"]
        P1_2["✅ Diagnostics Suite<br/>test_sensors • test_motors • test_acc"]
        P1_3["✅ Web Config Studio<br/>5-Tab Studio • Live Kinematics HUD"]
        P1_4["✅ Pico W & Pico 2 W<br/>Infineon WiFi OTA & Syslog"]
        P1_1 ==> P1_2 ==> P1_3 ==> P1_4
    end

    subgraph P2["⚡ Phase 2: Firmware Latency & Dual-Core (Completed)"]
        direction LR
        P2_1["✅ Latency Elimination<br/>50Hz Loop • I2C Burst • Buffer Sizing"]
        P2_2["✅ Dual-Core FreeRTOS<br/>Core 1 Motor PID @ 50Hz • Core 0 Sensors/Comms"]
        P2_3["✅ Non-blocking Sonar<br/>Interrupt HC-SR04 • 30ms Timeout"]
        P2_1 ==> P2_2 ==> P2_3
    end

    subgraph P3["🌐 Phase 3: Web UI & Tooling Upgrades (Upcoming)"]
        direction LR
        P3_1["📊 Web Serial Plotter<br/>In-Browser Real-Time Telemetry"]
        P3_2["🤖 3D URDF Robot Preview<br/>Three.js Kinematics Visualizer"]
        P3_3["🎯 PID Auto-Tuner<br/>Step Response Profiler"]
        P3_1 ==> P3_2 ==> P3_3
    end

    subgraph P4["🦾 Phase 4: Outdoor GPS, Robot Arm & HIL CI (Planned)"]
        direction LR
        P4_1["🛰️ Outdoor GPS & RTK<br/>NavSatFix • Dual-EKF • Waypoint Nav"]
        P4_2["🦾 Robot Arm & Gripper<br/>Multi-DOF Servos • MoveIt 2 Trajectory"]
        P4_3["🔌 Smart Bus Drivers<br/>CAN bus & Serial Bus Servos"]
        P4_4["🧪 HIL Hardware Test Matrix<br/>Automated Hardware-in-the-Loop CI"]
        P4_1 ==> P4_2 ==> P4_3 ==> P4_4
    end

    P1 ===> P2 ===> P3 ===> P4

    classDef p1Header fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5,font-size:13px,font-weight:bold;
    classDef p2Header fill:#78350f,stroke:#fbbf24,stroke-width:2px,color:#fffbeb,font-size:13px,font-weight:bold;
    classDef p3Header fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff,font-size:13px,font-weight:bold;
    classDef p4Header fill:#4c1d95,stroke:#c084fc,stroke-width:2px,color:#faf5ff,font-size:13px,font-weight:bold;

    class P1_1,P1_2,P1_3,P1_4 p1Header;
    class P2_1,P2_2,P2_3 p2Header;
    class P3_1,P3_2,P3_3 p3Header;
    class P4_1,P4_2,P4_3,P4_4 p4Header;
```

---

## 📋 Task Status Board

### 🟢 Completed Milestones
- [x] **Universal Multi-Distro Support**: Universal codebase verified across ROS 2 Humble, Jazzy, Lyrical, and Rolling (`main` tracks upstream Jazzy, `devel` integrates queued PRs).
- [x] **Modular Arduino `.ino` Restoration**: Re-established `firmware.ino` and `calibration.ino` entry points for full Arduino IDE and PlatformIO compatibility.
- [x] **Standalone Hardware Diagnostics Suite**:
  - `test_sensors`: I2C scanner (`i2cdetect`) and 50Hz sensor polling loop with RPY readouts.
  - `test_motors`: Sequential motor spinning, CPR verification, and stopping distance profiler.
  - `test_acc`: Dynamic acceleration profiler with stepped PWM bursts (100%, 50%, 25%).
- [x] **Telemetry Expansion**: Implemented `#ifdef`-guarded `BatteryState` and `Range` micro-ROS publishers.
- [x] **Raspberry Pi Pico W & Pico 2 W Support**: Background WiFi OTA and Syslog telemetry over WiFi while micro-ROS runs on USB Serial.
- [x] **AI Robot Configuration Engine & Web UI Studio**: 5-tab visual configuration studio with kinematics HUD, electrical safety inspector, MCU pin auto-allocator, and zero-dependency Python backend runner (`server.py`).
- [x] **Smart Auto-Assign Pinout Algorithm**: Conflict-free 4WD Mecanum and Skid Steer GPIO allocation on RP2040/RP2350 (4 PIO encoders, I2C, Sonar, Battery ADC, LED).
- [x] **ESP32 Dual-Core FreeRTOS Task Architecture**: Dedicated Core 1 `controlTask` running at deterministic 50.0 Hz (20.0 ms via `vTaskDelayUntil`) for motor PID and odometry, with Core 0 handling I2C sensor reads, micro-ROS XRCE DDS communication, Wi-Fi, OTA, and syslog.
- [x] **Web UI Dual-Core Configuration**: Web UI studio toggle and automated `#define USE_DUAL_CORE` C++ header generation with 100% test coverage.
- [x] **Non-Blocking Interrupt HC-SR04 Sonar**: Interrupt-driven 3-state state machine with 30ms timeout handling in `range.cpp`.
- [x] **Overnight Hardware Telemetry Monitor**: Autonomous daemon (`monitor_gendrv_overnight.py`) tracking GenDrv health every 10 min with 3-way notification alerts (`notify-agent`).
- [x] **Upstream PR Merges**: PR #140 (`ci-workflow-fix`), PR #142 (`test_motors`), PR #143 (`test_sensors`), PR #147 (`picow-support`), PR #153 (`ci-build-targets`) merged into `linorobot/linorobot2_hardware:jazzy`.
- [x] **Wiki Overhaul**: Published Development Guide, Changelog, Web UI Tutorial, and Pico 4WD Pin Matrix.

---

### 🟡 In Progress / Current Sprint

#### 1. Firmware Main Loop Latency Benchmarking & Profiling (Completed - PR #156)
- **Target Boards**: Waveshare General Driver (ESP32-WROOM), RP2350 Pico 2, ESP32-S3.
- **Objective**: Measure exact jitter, loop latency, and execution bottlenecks in the 50Hz control callback.
- **Accomplishments & Action Items**:
  - [x] Implemented single 12-byte contiguous burst read (`Wire.requestFrom(0x6B, 12)`) in `QMI8658.cpp` to eliminate 6-pass register reading and trailing bus restarts.
  - [x] Preserved 400kHz fast I2C bus clock by removing redundant `Wire.begin()` in `QMI8658IMU::startSensor()`.
  - [x] Throttled INA219 battery telemetry polling in `publishData()` to `BATTERY_TIMER` interval (2000ms), eliminating 5 I2C register reads on every 20ms tick.
  - [x] Pre-allocated ESP32 UART RX/TX ring buffers (1024 bytes) before `Serial.begin(BAUDRATE)` to prevent serial blocking during multi-message XRCE-DDS bursts.
  - [x] Reduced control loop callback duration from >22ms to <4ms, achieving deterministic **50.0 Hz** loop rate on `/dev/ttyUSB0` (`gendrv`).

#### 2. Dual-Core & FreeRTOS Architecture Optimization (Completed - PR #156 & PR #154)
- **Target Boards**: ESP32, ESP32-S3 (FreeRTOS dual-core task separation), Waveshare GenDrv.
- **Accomplishments & Action Items**:
  - [x] Dedicated Core 1 exclusively to high-frequency motor PID computation, encoder counting, and hardware PWM generation (`controlTask` via `vTaskDelayUntil(20ms)` @ 50.0 Hz).
  - [x] Offloaded I2C IMU polling (`QMI8658` 12-byte burst read), magnetometer, INA219 battery polling, micro-ROS agent transport, Syslog telemetry, and OTA server to Core 0.
  - [x] Protected shared odometry and `twist_msg` states with lightweight FreeRTOS `portMUX_TYPE` critical sections.
  - [x] Added visual dual-core configuration toggle in Web UI Studio (`tools/robot_config_engine/web/`) and Python generator (`generator.py`).
  - [x] Verified 10/10 passing unit tests in `test_config_engine.py` and validated on physical GenDrv hardware (`/dev/ttyUSB0`).

#### 3. Pico / Pico 2 Dual-Core Architecture (Roadmap - Pending Physical I2C Sensors)
- **Target Boards**: Raspberry Pi Pico (`RP2040`), Pico 2 (`RP2350`).
- **Objective**: Decouple motor control loop from slow I2C sensor bus transactions on RP2040/RP2350 when physical I2C chips are attached.
- **Action Items**:
  - [ ] Implement `setup1()` / `loop1()` dual-core offloading in Earle Philhower core (`arduino-pico`) for Pico 2.
  - [ ] Use `pico/multicore.h` hardware spinlocks / mutexes (`mutex_enter_blocking(&mux)`) for thread-safe state sharing.
  - [ ] Validate on live Pico 2 hardware test bench with physical I2C IMU, Magnetometer, and INA219 sensor harness.

#### 4. Non-Blocking Sensor Drivers & Starvation Prevention (Completed - PR #157)
- **Target Sensors**: HC-SR04 ultrasonic sonar, INA219 battery monitor, BNO085/BNO080 IMU.
- **Accomplishments & Action Items**:
  - [x] Replaced blocking HC-SR04 `pulseIn()` with non-blocking timer interrupt driver and 3-state state machine in `range.cpp`.
  - [x] Handled 30ms far-away / late-echo timeout cleanly without starving the main loop.
  - [x] Throttled INA219 battery I2C reads with `BATTERY_DIP` transient load sag detection.
  - [ ] Optimize BNO085 I2C burst reads to avoid starving sensor fusion state machine.

#### 4. 🧪 ROS 2 Lyrical (Ubuntu 26.04) Physical Hardware Verification
- **Target Hardware & Test Bench Mapping**:
  - **RP2350 & GenDrv Test Harness**: Bare Raspberry Pi Pico 2 (`rpipico2` / RP2350) on `/dev/ttyACM0` (bare MCU mode `#define USE_FAKE_IMU`, 921600 baud, 50Hz sensor stream) and Waveshare General Driver Board (`gendrv` ESP32) on `/dev/ttyUSB0` with integrated `QMI8658` 6-DoF IMU, `AK09918` magnetometer, `INA219` battery monitor, and on-board dual motor H-bridges.
  - **ESP32 Sensor Test Bench**: Bare ESP32 DevKit with DAC 1 (`GPIO 25`) wired to Battery ADC (`GPIO 33`) for `adc_calibrate`, HC-SR04 ultrasonic sonar on Trigger `GPIO 19` / Echo `GPIO 18` (hardware verified: 63cm distance & 1676mV ADC), and Syslog collector (:514).
  - **ROS 2 Lyrical Environment**: ROS 2 Lyrical container environment (Ubuntu 26.04, Foxglove :8765, Rosbridge :9090).
- **Objective**: Conduct physical hardware validation of micro-ROS motor controller, odometry, and telemetry under **ROS 2 Lyrical**.
- **Action Items**:
  - [ ] Validate XRCE-DDS serial agent connectivity over `/dev/ttyUSB0` / `/dev/ttyACM0` at 921600 baud under ROS 2 Lyrical.
  - [ ] Verify 50Hz motor closed-loop PID control and `/odom/unfiltered` odometry publishing on physical hardware (`gendrv` / `pico2`).
  - [ ] Verify `/imu/data` (`QMI8658`), `/imu/mag` (`AK09918`), and `/battery` (`INA219`) telemetry publishing on physical hardware.
  - [ ] Verify bare ESP32 telemetry, ADC calibration, Sonar (GPIO 19/18), and remote Syslog delivery.
  - [ ] Verify wireless micro-ROS UDP transport and Arduino OTA under ROS 2 Lyrical.

---

### 🔵 Upcoming Features & Next Sprints

#### 1. 🛰️ Outdoor GPS / GNSS & RTK Navigation Support
- **Scope**: Native GPS / GNSS module integration on micro-ROS and host navigation for outdoor autonomous ground vehicles (AGVs) and field robotics.
- **Features**:
  - **ROS 2 NavSatFix Telemetry**: `#ifdef USE_GPS`-guarded `sensor_msgs/msg/NavSatFix` (`/gps/fix`) publisher broadcasting latitude, longitude, altitude, status fix level, and position covariance.
  - **GNSS Hardware Backends**:
    - Standard UART NMEA GNSS modules (u-blox NEO-6M, NEO-7M, NEO-M8N, NEO-M9N).
    - High-precision RTK GNSS receivers (u-blox ZED-F9P, RTK centimetre accuracy, RTCM3 correction input).
    - Lightweight non-blocking NMEA 0183 / UBX parser with ring-buffered hardware UART interrupts.
  - **Outdoor Dual-EKF Sensor Fusion**: Seamless integration with `robot_localization` (`navsat_transform_node` + `ekf_node`) fusing wheel odometry, 9-DOF IMU orientation, and GPS UTM coordinates into continuous `map ➔ odom ➔ base_link` TF transforms.
  - **Nav2 GPS Waypoint Follower**: Native support for `nav2_waypoint_follower` and `nav2_gps_waypoint_follower` for outdoor autonomous patrol and field waypoint tracking.
  - **Web UI Outdoor GPS Preset**: In Tab 3 (Sensors & Telemetry), toggle GPS driver, baud rate (9600 / 38400 / 115200), update rate (1Hz–10Hz), and auto-assign hardware UART TX/RX pins.

#### 2. 🦾 Multi-DOF Robot Arm & Manipulator Support
- **Scope**: Native robotic arm, end-effector gripper, and pan-tilt turret support for mobile manipulation.
- **Features**:
  - **ROS 2 Joint State Feedback**: `sensor_msgs/msg/JointState` publisher broadcasting real-time joint positions, velocities, and effort.
  - **MoveIt 2 Trajectory Execution**: `trajectory_msgs/msg/JointTrajectory` subscriber for smooth trajectory following and motion planning from MoveIt 2.
  - **Actuator Hardware Backends**:
    - **I2C PWM Drivers**: 16-channel PCA9685 servo driver support for standard RC PWM servos.
    - **Smart Serial Bus Servos**: Half-duplex UART driver support for position-feedback smart servos (e.g. Waveshare ST3215, Dynamixel XL/XC, Feetech STS/SCS).
    - **Stepper / Closed-Loop Joints**: TMC2209 silent stepper driver control with micro-stepping.
  - **Gripper & End-Effector Control**: Support for parallel jaw grippers, servo pinchers, and solenoid suction grippers.
  - **Web UI Manipulator Studio**: 3D interactive forward kinematics arm visualizer and joint angle slider calibration tab.

#### 3. 🐳 Containerized Development Support with Podman & Docker
- **Scope**: Seamless, rootless containerized development environments and CI pipelines using **Podman** and **Docker** for zero-friction local setup and reproducible multi-distro builds across ROS 2 Humble, Jazzy, Lyrical, and Rolling.
- **Features**:
  - **Standardized Multi-Distro Containerfiles**: Official rootless Containerfiles / Dockerfiles for ROS 2 Humble (`Ubuntu 22.04`), Jazzy (`Ubuntu 24.04`), and Lyrical (`Ubuntu 26.04`) pre-configured with PlatformIO toolchains, micro-ROS agent builders, and Python 3 dependencies.
  - **Rootless Podman with USB Passthrough**: Native support for rootless Podman execution on Linux desktops and robot SBCs with clean USB serial passthrough (`--device /dev/ttyUSB0`, `--device /dev/ttyACM0`) and user namespace preservation (`--userns=keep-id`).
  - **Distrobox & Docker Compose Recipes**: 1-click startup scripts (`tools/docker/run_podman.sh`, `compose.yml`) bundling the Web UI Studio, PlatformIO compilation engine, and micro-ROS agent bridge.
  - **Zero Host Toolchain Pollution**: Developers can build, flash, and test robot firmware without needing to install local ROS 2 distributions, udev rules, or toolchains on the host operating system (ideal for immutable/atomic OS like Bluefin/Silverblue, macOS, Windows WSL2).

#### 4. In-Browser Web Serial Live Plotting & Telemetry Studio
- **Scope**: Direct browser-to-robot Web Serial connection via Web Serial API in Tab 5.
- **Features**:
  - Real-time oscilloscope-style plotting of motor RPM, target velocity, and PWM duty cycles.
  - Real-time 3D orientation visualization from live IMU quaternions.
  - One-click PID parameter tuning with live step-response graphs.

#### 5. Three.js 3D Robot URDF Visualizer
- **Scope**: Interactive 3D robot preview in Tab 1 (Chassis & Kinematics).
- **Features**:
  - Live 3D model rendering matching user-specified wheelbase, track width, wheel diameter, and chassis clearance.
  - Visual wheel rotation and steering kinematics preview.

#### 6. Hardware-in-the-Loop (HIL) Automated Testing Matrix
- **Scope**: Dedicated hardware test bench running continuous automated integration tests on real MCUs.
- **Features**:
  - Automated physical flashing and verification across RP2040, RP2350, ESP32, and ESP32-S3 targets on each pull request.

#### 7. Additional IMU Driver Support
- **Scope**: Expand the `IMUInterface` driver set beyond MPU6050 / MPU9250 / BNO085 / QMI8658 / GY-85.
- **Action Items**:
  - [ ] **ICM-20948** (TDK InvenSense 9-axis: 3-axis accel + gyro + on-die AK09916 magnetometer). Successor to the MPU-9250; common on modern breakouts (SparkFun, Adafruit, Waveshare). Add `ICM20948IMU : IMUInterface` in `firmware/lib/imu/`, map `USE_ICM20948_IMU` in `imu.h`, wire the on-die AK09916 magnetometer path, add `ICM20948` to the Web UI IMU dropdown + the i2c-detect WHO_AM_I table (`0xEA` @ `0x68`/`0x69`), and round-trip `USE_ICM20948_IMU` through `generator.py` / `parser.py`.
  - [ ] **LSM6DSOX** (STMicroelectronics 6-axis: 3-axis accel + gyro, no on-die magnetometer). On Arduino Nano 33 IoT / RP2040 Connect and Adafruit breakouts; pairs with an external LIS3MDL for 9-DOF. Add `LSM6DSOXIMU : IMUInterface` in `firmware/lib/imu/`, map `USE_LSM6DSOX_IMU` in `imu.h`, add `LSM6DSOX` to the Web UI IMU dropdown + i2c-detect WHO_AM_I table (`0x6C` @ `0x6A`/`0x6B`), and round-trip `USE_LSM6DSOX_IMU` through `generator.py` / `parser.py`.

#### 8. High-Rate IMU Telemetry (100 Hz+)
- **Scope**: Decouple the IMU sample/publish rate from the 50 Hz motor-control loop so `/imu/data*` can be published at 100 Hz (or higher) for tighter host-side EKF / Madgwick fusion.
- **Action Items**:
  - [ ] Add an `IMU_PUBLISH_RATE` config macro (default 50; Web UI field in Tab 3, round-tripped via `generator.py` / `parser.py`).
  - [ ] Drive IMU read + publish from its own timer / Core-0 task at `IMU_PUBLISH_RATE`, independent of the 20 ms `controlTask` tick; keep odometry/`/odom` at 50 Hz.
  - [ ] Verify per-driver ODR supports it (QMI8658 / ICM-20948 / LSM6DSOX ≥ 100 Hz; BNO085 report interval) and that XRCE-DDS serial bandwidth at 921600 / 1.5 M holds the extra rate without loop jitter.
  - [ ] Validate on GenDrv hardware: `/imu/data` at 100.0 Hz, `/odom/unfiltered` still 50.0 Hz, control-loop std-dev unchanged.

---

## 🧭 Navigation

* [[Home]]
* [[🌐 Web UI Configuration Guide|Web-UI-Tutorial]]
* [[🛠️ Development Guide|Development-Guide]]
* [[📋 Changelog|Change-Log]]
* [[🛠️ Troubleshooting Guide|Troubleshooting-Guide]]
* [[🤖 AI Configuration Engine Tutorial|Robot-Config-Engine-Tutorial]]
