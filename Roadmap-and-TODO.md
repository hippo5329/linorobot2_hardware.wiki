# Linorobot2 Hardware Ongoing Plan & TODO List

This document tracks active development objectives, upcoming milestones, prioritized feature roadmaps, and tasks under review for the `linorobot2_hardware` ecosystem.

---

## 🧭 High-Level Milestones

```mermaid
gantt
    title Linorobot2 Hardware Development Roadmap
    dateFormat  YYYY-MM-DD
    section Phase 1: Upstream Sync & Web UI
    Modular .ino & Diagnostics Suite           :done,    des1, 2026-08-01, 2026-08-15
    AI Config Engine & Web UI Studio          :done,    des2, 2026-08-10, 2026-08-18
    Smart Pinout & Pico 4WD Presets           :done,    des3, 2026-08-16, 2026-08-19
    section Phase 2: Firmware Latency & Optimization
    Gendrv Hardware Latency Profiling         :active,  des4, 2026-08-19, 2026-08-25
    Dual-Core / FreeRTOS Task Offloading       :         des5, 2026-08-21, 2026-09-01
    Non-blocking Sensor State Machines         :         des6, 2026-08-24, 2026-09-05
    section Phase 3: Web UI & Tooling Upgrades
    Web Serial In-Browser Live Plotter        :         des7, 2026-09-01, 2026-09-15
    Interactive 3D URDF Robot Preview         :         des8, 2026-09-10, 2026-09-25
    section Phase 4: Advanced Hardware & CI
    Intelligent UART/CAN Motor Drivers        :         des9, 2026-09-20, 2026-10-10
    Automated HIL Hardware Test Matrix        :         des10, 2026-10-01, 2026-10-20
```

---

## 📋 Task Status Board

### 🟢 Completed Milestones
- [x] **Universal Multi-Distro Support**: Single `master` branch verified across ROS 2 Humble, Jazzy, Lyrical, and Rolling.
- [x] **Modular Arduino `.ino` Restoration**: Re-established `firmware.ino` and `calibration.ino` entry points for full Arduino IDE and PlatformIO compatibility.
- [x] **Standalone Hardware Diagnostics Suite**:
  - `test_sensors`: I2C scanner (`i2cdetect`) and 50Hz sensor polling loop with RPY readouts.
  - `test_motors`: Sequential motor spinning, CPR verification, and stopping distance profiler.
  - `test_acc`: Dynamic acceleration profiler with stepped PWM bursts (100%, 50%, 25%).
- [x] **Telemetry Expansion**: Implemented `#ifdef`-guarded `BatteryState` and `Range` micro-ROS publishers.
- [x] **Raspberry Pi Pico W & Pico 2 W Support**: Background WiFi OTA and Syslog telemetry over WiFi while micro-ROS runs on USB Serial.
- [x] **AI Robot Configuration Engine & Web UI Studio**: 5-tab visual configuration studio with kinematics HUD, electrical safety inspector, MCU pin auto-allocator, and zero-dependency Python backend runner (`server.py`).
- [x] **Smart Auto-Assign Pinout Algorithm**: Conflict-free 4WD Mecanum and Skid Steer GPIO allocation on RP2040/RP2350 (4 PIO encoders, I2C, Sonar, Battery ADC, LED).
- [x] **Upstream PR Merges**: PR #140 (`ci-workflow-fix`), PR #142 (`test_motors`), PR #143 (`test_sensors`) merged into `linorobot/linorobot2_hardware:jazzy`.
- [x] **Wiki Overhaul**: Published Development Guide, Changelog, Web UI Tutorial, and Pico 4WD Pin Matrix.

---

### 🟡 In Progress / Current Sprint

#### 1. Firmware Main Loop Latency Benchmarking & Profiling
- **Target Boards**: Waveshare General Driver (ESP32-WROOM), RP2350 Pico 2, ESP32-S3.
- **Objective**: Measure exact jitter, loop latency, and execution bottlenecks in the 50Hz control callback.
- **Action Items**:
  - [ ] Add discrete execution time microsecond instrumentation (`micros()`) across motor PID calculations, encoder sampling, IMU reading, and ROS 2 publish calls.
  - [ ] Stream real-time loop timing metrics over Syslog / Serial for latency profiling.
  - [ ] Identify any blocking I/O operations (e.g. slow I2C sensor transfers or serial waits).

#### 2. Dual-Core & FreeRTOS Architecture Optimization
- **Target Boards**: RP2040/RP2350 (Core 0/Core 1), ESP32/ESP32-S3 (FreeRTOS dual-core).
- **Objective**: Decouple high-frequency motor PID control from sensor acquisition.
- **Action Items**:
  - [ ] Offload I2C IMU polling (BNO085/MPU6050) and Sonar readings to Core 1 / background FreeRTOS task.
  - [ ] Keep Core 0 dedicated strictly to high-priority motor PID control (50Hz–100Hz) and encoder counting.
  - [ ] Implement thread-safe ring buffers / mutex-guarded state structs for inter-core communication.
  - [ ] Convert ultrasonic HC-SR04 distance measurement to a non-blocking interrupt/timer state machine (eliminating blocking `pulseIn()` calls).

---

### 🔵 Planned / Next Up

#### 1. Web UI In-Browser Web Serial Diagnostics & Live HUD
- **Objective**: Allow users to calibrate and diagnose robots directly inside the browser using the Web Serial API without opening external terminal programs.
- **Action Items**:
  - [ ] Add Web Serial connect button in Web UI Tab 5 (Automation Hub).
  - [ ] Stream real-time motor velocity, PID error curves, and IMU Euler angles directly to interactive Canvas charts.
  - [ ] Add 1-click calibration trigger (`spin`, `sample`) directly from browser interface.

#### 2. Interactive 3D Robot Model Preview (Web UI Tab 1)
- **Objective**: Provide a real-time 3D visual preview of the robot chassis, wheels, and sensors as geometry dimensions are edited.
- **Action Items**:
  - [ ] Integrate lightweight Three.js renderer into Tab 1 (Physical Geometry).
  - [ ] Render 2WD / 4WD / Mecanum chassis dynamically based on entered track width, wheelbase, and wheel diameter.
  - [ ] Visualize sensor placement coordinates and LiDAR scan clearance.

#### 3. PID Auto-Tuning Wizard
- **Objective**: Automated velocity PID parameter identification ($K_p$, $K_i$, $K_d$).
- **Action Items**:
  - [ ] Implement Ziegler-Nichols step-response diagnostic routine in `test_motors`.
  - [ ] Output suggested PID gains directly to Web UI and configuration header.

---

### 🟣 Backlog & Research Ideas

#### 1. Intelligent Serial & CAN Bus Motor Drivers
- Support UART and CAN bus motor controllers (e.g., ODrive, Robomaster C620/M3508, MKS SERVO42C) alongside PWM drivers.
- Direct velocity and torque control via packetized serial communication.

#### 2. Hardware-in-the-Loop (HIL) Automated CI Matrix
- Connect physical bench testing microcontrollers (ESP32 / Pico 2) to dedicated self-hosted CI runners.
- Automatically flash and verify firmware build artifacts against real microcontrollers on every pull request.

---

## 🤝 Review & Feedback Process

This roadmap is reviewed and updated after each development cycle. To suggest features or report architecture improvements:
1. File an issue on [hippo5329/linorobot2_hardware](https://github.com/hippo5329/linorobot2_hardware/issues).
2. Propose implementation details in the [Development Guide](Development-Guide).
