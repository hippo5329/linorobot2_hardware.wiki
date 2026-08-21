# Linorobot2 Hardware Development Guide

This guide outlines the development workflow, coding standards, branch management strategy, and verification procedures for the `linorobot2_hardware` project.

---

## 1. Repository & Branching Strategy

To combine rapid internal prototyping, cluster CI validation, and upstream stability, development follows a structured **multi-tier repository and branch management workflow**:

```mermaid
flowchart TD
    subgraph InternalDev ["🔒 Internal Workspace (Gitea - baobao)"]
        GB["Feature & Topic Branches<br/>• Rapid prototyping & testing<br/>• No forced rebase requirement"]
        GCI["Distributed Gitea Actions CI<br/>• 3-Node Cluster (dino, a20, a21)<br/>• 48-Core parallel firmware build"]
    end

    subgraph GitHubStaging ["🌐 Public Staging & Review (GitHub - hippo5329)"]
        MAIN["main (Stable Universal)<br/>• Default universal branch<br/>• Tracks upstream jazzy<br/>• Force push STRICTLY PROHIBITED"]
        DEVEL["devel (Cumulative Unified Dev)<br/>• Integrates queued PRs & features<br/>• Force rebase explicitly ALLOWED"]
        PR["upstream-pr/* (Queued PR Branches)<br/>• Atomic squashed commits<br/>• Force rebase ALLOWED & ENCOURAGED<br/>• Pruned/deleted regularly on merge"]
    end

    subgraph UpstreamRelease ["🚀 Upstream Master (linorobot/linorobot2_hardware)"]
        UP["Upstream jazzy / master<br/>• Reviewed & merged by maintainers<br/>• Releases & packaging"]
    end

    GB --> GCI
    GCI -->|Green Checkmark Gate| PR
    PR -->|Cumulative Integration| DEVEL
    PR -->|Pull Request Review| UP
    UP -->|Sync / Track| MAIN

    classDef giteaStyle fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc,font-weight:bold;
    classDef mainStyle fill:#064e3b,stroke:#10b981,stroke-width:3px,color:#ecfdf5,font-weight:bold;
    classDef develStyle fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#faf5ff,font-weight:bold;
    classDef prStyle fill:#78350f,stroke:#f59e0b,stroke-width:2px,color:#fffbeb,font-weight:bold;
    classDef upStyle fill:#831843,stroke:#f43f5e,stroke-width:3px,color:#fff1f2,font-weight:bold;

    class GB,GCI giteaStyle;
    class MAIN mainStyle;
    class DEVEL develStyle;
    class PR prStyle;
    class UP upStyle;
```

### Multi-Tier Remote Roles

1. **Internal Remote (Gitea - `baobao`)**:
   - Primary workspace for rapid development, experimental prototyping, and local testing.
   - Work branches can be freely created and pushed; **no need to force rebase on private development branches**.
   - Triggers distributed local cluster CI (`dino-runner`, `a21-runner`, `a20-runner`) across **48 AMD Ryzen 9 9950X cores / 96 threads** before submitting PRs.

2. **Public Remote (GitHub - `origin` / `hippo5329`)**:
   - Public staging and upstream PR staging hub.
   - Changes and PR branches are synchronized and pushed to GitHub **ONLY after tasks pass local CI matrices/hardware validation and undergo strict self-review**.
   - **Zero Leaks**: Sensitive information (Wi-Fi passwords, internal IPs, API keys, credentials) is strictly sanitized using standard placeholders (`YOUR_WIFI_SSID`, `YOUR_WIFI_PASSWORD`, `192.168.1.50`).

### GitHub Branch Roles (`hippo5329`)

* **`main` (Stable Universal Upstream Mirror)**:
  - Default stable universal branch on `hippo5329`, **exactly identical to upstream stable `jazzy`** (`upstream/jazzy`).
  - Represents pristine upstream baseline code.
  - Force push on `main` is strictly prohibited except when mirroring upstream releases.
* **`devel` (Accumulated PR Integration Branch)**:
  - Cumulative development branch integrating all active queued PRs, hardware configurations, and experimental features on top of `main`.
  - **Forced rebase is explicitly ALLOWED on `devel`** to keep the cumulative stack cleanly rebased on `main`.
* **`upstream-pr/*` (Queued Topic PR Branches)**:
  - Ephemeral topic branches prepared for upstream review (e.g. `upstream-pr/picow-support`, `upstream-pr/adc-calibrate`, `upstream-pr/robot-config-webui`, `upstream-pr/ci-build-targets`).
  - **PR branches MUST ALWAYS be force-rebased to a single atomic squashed commit against `main`**.
  - **Forced rebase is ALLOWED and ENCOURAGED** on PR branches to maintain clean, atomic alignment against upstream review targets.
  - **Branch Pruning Policy**: PR branches **MUST be pruned / deleted regularly** from all remotes once accepted and merged upstream.
* **`master` (Removed)**:
  - The legacy `master` branch has been completely removed to avoid ambiguity. Development uses `main` for upstream stable mirroring and `devel` for cumulative feature integration.

---

## 2. ROS 2 Code Style Guidelines

All code in this repository adheres to official **ROS 2 C++ and Python Style Standards**:

### C / C++ Firmware Code Style
- **Indentation**: 2 spaces (no tab characters).
- **Line Length**: Maximum 100 characters per line.
- **Trailing Whitespace**: **STRICTLY PROHIBITED**. Every line must end cleanly without trailing spaces or tabs. Files must end with a single newline (`\n`).
- **Naming Conventions**:
  - **Files**: `snake_case.cpp`, `snake_case.h`, `snake_case.ino`
  - **Classes & Structs**: `PascalCase` (e.g., `Kinematics`, `MotorDriver`)
  - **Methods & Functions**: `camelCase()` or `snake_case()` (C-style micro-ROS handlers)
  - **Constants & Macros**: `ALL_CAPS_WITH_UNDERSCORES` (e.g., `MOTOR_MAX_RPM`, `USE_GENERIC_2_IN_MOTOR_DRIVER`)
  - **Variables**: `snake_case` (e.g., `current_rpm`, `wheel_diameter`)
- **Header Guards**: All headers must use standard include guards:
  ```cpp
  #ifndef ROBOT_CONFIG_H
  #define ROBOT_CONFIG_H

  // Declarations

  #endif // ROBOT_CONFIG_H
  ```
- **Compiler Warnings**: Code must compile cleanly with 0 warnings under `-Wall -Wextra`.

### Python Toolchain Code Style
- Follow **PEP 8** and ROS 2 Python conventions (`flake8`, `black`).
- Type hints are required for public functions and generator APIs (`from typing import Dict, Any, List`).
- Docstrings required for modules, classes, and helper functions.
- 4 spaces indentation for Python files. Zero trailing whitespace.

---

## 3. Universal Single-Branch Architecture for Multi-Distro ROS 2 Support

### The Multi-Branch Problem in Micro-ROS
Traditionally, micro-ROS firmware repositories maintain separate git branches for each ROS 2 distribution (e.g., `humble`, `iron`, `jazzy`, `rolling`). This legacy branching approach introduces severe maintenance hurdles:
- **Severe Code Divergence**: Bug fixes, board pinout updates, and diagnostics tools must be manually cherry-picked across 4+ branches.
- **Merge Conflicts**: Header reorganizations and library version bumps create massive merge conflicts.
- **Upstream PR Fragmentation**: Contributors must duplicate PRs for each individual ROS 2 release branch.

### Our Solution: Universal Multi-Distro Architecture

In `hippo5329/linorobot2_hardware`, our universal codebase natively compiles and operates across all active ROS 2 distributions without any code modifications:

```mermaid
flowchart TD
    subgraph UnifiedCodebase ["🌳 Universal Multi-Distro Codebase (main / devel)"]
        FW["C++ Firmware Core & Diagnostics<br/>(firmware.ino • test_sensors • test_motors)"]
        CFG["Modular Config & Pinout Matrix<br/>(config.h • Pico 2 / ESP32 / S3 Presets)"]
        WEB["AI Robot Configuration Engine & Web Studio<br/>(tools/robot_config_engine/)"]
    end

    subgraph DistroEngine ["⚙️ Dynamic Distro Injection (${sysenv.ROS_DISTRO})"]
        ENV["PlatformIO Build Toolchain<br/>board_microros_distro = ${sysenv.ROS_DISTRO}"]
    end

    subgraph SupportedDistros ["🚀 Verified ROS 2 Target Distributions"]
        D1["🟢 ROS 2 Humble LTS<br/>(Ubuntu 22.04 • micro-ROS Humble)"]
        D2["🟢 ROS 2 Jazzy LTS<br/>(Ubuntu 24.04 • micro-ROS Jazzy)"]
        D3["🟢 ROS 2 Lyrical LTS<br/>(Ubuntu 26.04 • micro-ROS Lyrical)"]
        D4["🟢 ROS 2 Rolling<br/>(Continuous Dev • micro-ROS Rolling)"]
    end

    UnifiedCodebase ==> DistroEngine
    DistroEngine ==> D1
    DistroEngine ==> D2
    DistroEngine ==> D3
    DistroEngine ==> D4

    classDef masterStyle fill:#1e1b4b,stroke:#818cf8,stroke-width:3px,color:#ffffff,font-size:14px,font-weight:bold;
    classDef engineStyle fill:#78350f,stroke:#fbbf24,stroke-width:2px,color:#fffbeb,font-size:14px,font-weight:bold;
    classDef humbleStyle fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5,font-size:13px,font-weight:bold;
    classDef jazzyStyle fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff,font-size:13px,font-weight:bold;
    classDef lyricalStyle fill:#4c1d95,stroke:#c084fc,stroke-width:2px,color:#faf5ff,font-size:13px,font-weight:bold;
    classDef rollingStyle fill:#831843,stroke:#f472b6,stroke-width:2px,color:#fdf2f8,font-size:13px,font-weight:bold;

    class FW,CFG,WEB masterStyle;
    class ENV engineStyle;
    class D1 humbleStyle;
    class D2 jazzyStyle;
    class D3 lyricalStyle;
    class D4 rollingStyle;
```

---

### Key Architectural Pillars of the Multi-Distro Plan

1. **Dynamic Environment Variable Distro Injection**:
   In `firmware/platformio.ini`, `board_microros_distro = ${sysenv.ROS_DISTRO}` dynamically binds the micro-ROS builder to whatever ROS 2 distribution is present in the host environment or build container. If `$ROS_DISTRO` is unset, developers can pass `-e <board>` with standard environment overrides without editing source code.
2. **Stable Message Interface Standardization**:
   All telemetry and control topics use core, universally stable ROS 2 message types:
   - `geometry_msgs/msg/Twist` (`/cmd_vel`)
   - `nav_msgs/msg/Odometry` (`/odom/unfiltered`)
   - `sensor_msgs/msg/Imu` (`/imu/data`)
   - `sensor_msgs/msg/BatteryState` (`/battery`)
   - `sensor_msgs/msg/Range` (`/range/sonar`)
   These schemas have guaranteed binary compatibility across all supported ROS 2 distros.
3. **Zero Hardcoded Distro Macros (`#ifdef ROS_DISTRO`)**:
   Firmware business logic is completely isolated from ROS 2 distribution branching. Hardware drivers, PID kinematics, encoder counting, and diagnostics run identically regardless of the underlying ROS 2 distribution.
4. **Automated Multi-Distro CI Verification Matrix**:
   GitHub Actions workflows automatically validate clean compilation against multiple ROS 2 distributions on every push, ensuring changes never break compatibility with older or newer ROS 2 versions.
5. **Seamless Upstream Synchronization**:
   Features developed and validated on `devel` and topic PR branches can be submitted as clean single atomic commits to upstream (`linorobot/linorobot2_hardware:jazzy`) with zero code adaptation.

---

---

## 4. Comprehensive Sensor & Driver CI Test Matrix Architecture

With the introduction of the **AI Robot Configuration Engine & Web UI Studio**, user robot configurations are now generated dynamically in the browser rather than relying on static template headers. Consequently, maintainer configuration headers in `config/custom/` and `firmware/platformio.ini` serve as **CI Test Build Targets** engineered to maximize compile and regression coverage across diverse hardware combinations.

```mermaid
flowchart LR
    subgraph MatrixTargets ["🧪 Distributed CI Build Targets"]
        T1["Pico / Pico W<br/>(RP2040)"]
        T2["Pico 2 / Pico 2 W<br/>(RP2350)"]
        T3["ESP32 / GenDrv<br/>(Xtensa Dual-Core)"]
        T4["ESP32-S2 / S3<br/>(Single/Dual-Core)"]
        T5["Teensy 4.0 / 4.1<br/>(Cortex-M7)"]
    end

    subgraph HardwareDrivers ["⚙️ 100% Driver & Sensor Matrix Coverage"]
        K["Kinematics Bases<br/>• 2WD Differential Drive<br/>• 4WD Skid Steer<br/>• 4WD Mecanum Drive"]
        M["Motor Drivers<br/>• BTS7960 (H-Bridge)<br/>• Generic 2-IN (L298/L293)<br/>• Generic 1-IN (Dir + PWM)<br/>• ESC (Brushless PWM)"]
        I["IMU & Magnetometers<br/>• MPU6050 / MPU9250<br/>• QMI8658 / BNO085<br/>• GY-85 (ADXL345+ITG3200)<br/>• HMC5883L / AK8963 / AK09918"]
        P["Peripherals & Telemetry<br/>• HC-SR04 Ultrasonic Sonar<br/>• INA219 Current/Power<br/>• ESP32 ADC Linearization LUT<br/>• Remote Syslog & ArduinoOTA"]
    end

    MatrixTargets ==> HardwareDrivers

    classDef targetStyle fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc,font-weight:bold;
    classDef driverStyle fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#ffffff,font-weight:bold;

    class T1,T2,T3,T4,T5 targetStyle;
    class K,M,I,P driverStyle;
```

### Comprehensive CI Test Matrix

| Target Environment | MCU / Board | Kinematics Base | Motor Driver | IMU Sensor | Magnetometer | Battery & Range Sensors | Transport & Telemetry |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `[env:pico]` | **RP2040** | `DIFFERENTIAL_DRIVE` (2WD) | `BTS7960` (H-Bridge) | `MPU6050` | `HMC5883L` | ADC Pin 28 + Sonar (6/7) | Serial USB CDC |
| `[env:picow]` | **RP2040 W** | `SKID_STEER` (4WD) | `Generic 2-IN` (L298/L293) | `MPU9250` (9-DOF) | `AK8963` | ADC Pin 28 + Sonar (6/7) | Serial USB CDC |
| `[env:picow_wifi]` | **RP2040 W** | `SKID_STEER` (4WD) | `Generic 2-IN` (L298/L293) | `MPU9250` (9-DOF) | `AK8963` | ADC Pin 28 + Sonar (6/7) | Wi-Fi UDP + Syslog + OTA |
| `[env:pico2]` | **RP2350** | `MECANUM` (4WD) | `Generic 1-IN` (Dir + PWM) | `QMI8658` (6-DOF) | `AK09918` | ADC Pin 28 + Sonar (6/7) | Serial USB CDC |
| `[env:pico2w]` | **RP2350 W** | `MECANUM` (4WD) | `ESC` (Brushless PWM) | `BNO085` (AHRS) | Integrated | ADC Pin 28 + Sonar (6/7) | Serial USB CDC |
| `[env:pico2w_wifi]` | **RP2350 W** | `MECANUM` (4WD) | `ESC` (Brushless PWM) | `BNO085` (AHRS) | Integrated | ADC Pin 28 + Sonar (6/7) | Wi-Fi UDP + Syslog + OTA |
| `[env:esp32]` | **ESP32** | `DIFFERENTIAL_DRIVE` (2WD) | `BTS7960` (H-Bridge) | `MPU6050` | `HMC5883L` | ADC Pin 33 (LUT) + Sonar (19/18) | Serial UART (921600) |
| `[env:esp32_wifi]` | **ESP32** | `DIFFERENTIAL_DRIVE` (2WD) | `BTS7960` (H-Bridge) | `MPU6050` | `HMC5883L` | ADC Pin 33 (LUT) + Sonar (19/18) | Wi-Fi UDP + Syslog + OTA |
| `[env:gendrv]` | **ESP32** (Waveshare) | `DIFFERENTIAL_DRIVE` (2WD) | `Generic 2-IN` (L298/DRV) | `QMI8658` | `AK09918` | **INA219** (I2C) + Sonar (18/19) | Serial UART (921600) |
| `[env:gendrv_wifi]`| **ESP32** (Waveshare) | `DIFFERENTIAL_DRIVE` (2WD) | `Generic 2-IN` (L298/DRV) | `QMI8658` | `AK09918` | **INA219** (I2C) + Sonar (18/19) | Wi-Fi UDP + Syslog + OTA |
| `[env:esp32s2]` / `_wifi`| **ESP32-S2** | `SKID_STEER` (4WD) | `Generic 1-IN` (Dir + PWM) | `MPU9250` | `AK8963` | ADC Battery Pin + Sonar (10/11) | Serial / Wi-Fi UDP |
| `[env:esp32s3]` / `_wifi`| **ESP32-S3** | `MECANUM` (4WD) | `ESC` (Brushless PWM) | `BNO085` | Integrated | ADC Battery Pin + Sonar (10/11) | Serial / Wi-Fi UDP |
| `[env:vattenkar]` | **Teensy 4.0** | `SKID_STEER` (4WD) | `Generic 1-IN` (Dir + PWM) | `GY85` (ADXL345 + ITG3200) | `HMC5883L` | ADC Battery Pin | Teensy Serial |
| `[env:dev]` | **Teensy 4.0** | `MECANUM` (4WD) | `Generic 2-IN` (L298/L293) | `MPU9250` | `AK8963` | ADC Battery Pin | Teensy Serial |

---

### Hardware Architectural Differences & Hardware-Assisted Drivers

To ensure optimal real-time performance, firmware development distinguishes between microcontroller family architectures and peripheral subsystems:

#### 1. ESP32 Microcontroller Family
- **ESP32 (Classic)**:
  - Dual Xtensa 32-bit LX6 cores @ 240MHz.
  - MCPWM & RMT peripherals for motor and sensor timing.
  - Dual 12-bit SAR ADCs with non-linear response, compensated via our built-in `USE_ADC_LUT` calibration lookup table.
  - Standard Sonar Pins: `TRIG_PIN 19`, `ECHO_PIN 18`.
- **ESP32-S2**:
  - Single Xtensa 32-bit LX7 core @ 240MHz.
  - Native USB OTG / CDC support with dedicated GPIO routing matrix.
  - Standard Sonar Pins: `TRIG_PIN 10`, `ECHO_PIN 11`.
- **ESP32-S3**:
  - Dual Xtensa 32-bit LX7 cores @ 240MHz with vector instructions (DSP/AI acceleration).
  - Dedicated hardware RMT / LEDC channels with high-resolution edge capture.
  - Standard Sonar Pins: `TRIG_PIN 10`, `ECHO_PIN 11`.
- **Waveshare GenDrv Board (ESP32)**:
  - Integrated dual H-bridge motor driver, power management, and on-board I2C INA219 high-side current and voltage sensor (`USE_INA219`).
  - Standard Sonar Pins: `TRIG_PIN 18`, `ECHO_PIN 19`.

#### 2. Raspberry Pi Pico & Pico 2 Family
- **RP2040 (Pico / Pico W)**:
  - Dual ARM Cortex-M0+ cores @ 133MHz.
  - 8 Programmable I/O (PIO) state machines across 2 PIO blocks, offloading encoder pulse counting and high-precision pulse timing from the main CPU cores.
  - Standard Sonar Pins: `TRIG_PIN 6`, `ECHO_PIN 7`.
- **RP2350 (Pico 2 / Pico 2 W)**:
  - Dual ARM Cortex-M33 cores @ 150MHz with DSP and TrustZone security extensions.
  - 12 PIO state machines across 3 PIO blocks.
  - Standard Sonar Pins: `TRIG_PIN 6`, `ECHO_PIN 7`.

> [!TIP]
> **Hardware-Assisted Sonar Driver Roadmap**: Non-blocking ultrasonic range pulse capture will utilize PIO state machines on RP2040/RP2350 and RMT/MCPWM timer capture on the ESP32 family. This eliminates `pulseIn()` CPU blocking and delivers jitter-free microsecond timing during high-frequency ROS 2 control loops.

---

## 5. Verification & Testing Protocol

Before pushing any commit or submitting an upstream PR, execute the complete verification test matrix:

### 1. Python Configuration Engine Unit Tests
```bash
python3 tools/robot_config_engine/test_config_engine.py
```
*Expected: 100% tests passing.*

### 2. Distributed 3-Node Parallel Compilation Protocol
Whenever running full matrix verification, distribute multi-target builds across the cluster (`dino`, `a20`, `a21`) for high-speed parallel compilation:
```bash
# Node 1 (dino @ 100.93.127.16): Pico & Pico 2 Families
pio run -d firmware -e pico -e picow -e picow_wifi -e pico2

# Node 2 (a20 @ 100.96.255.6): Pico 2W & ESP32-S2 Families
pio run -d firmware -e pico2w -e pico2w_wifi -e esp32s2 -e esp32s2_wifi

# Node 3 (a21 @ 100.101.238.39): ESP32, ESP32-S3 & GenDrv Families
pio run -d firmware -e esp32 -e esp32_wifi -e esp32s3 -e esp32s3_wifi -e gendrv -e gendrv_wifi
```

### 3. Diagnostics Suite Compilation
```bash
pio run -d test_sensors -e pico2
pio run -d test_motors -e pico2
pio run -d test_acc -e pico2
```

### 4. Whitespace & Formatting Linter
Check for any trailing whitespaces or formatting issues:
```bash
git diff --check
```
*Expected: Clean output with 0 whitespace errors.*

---

## 5. AI-Assisted Development with Google Antigravity

In `linorobot2_hardware`, we utilize **Google Antigravity** as an autonomous AI agent to accelerate development, streamline architectural brainstorming, and maintain high engineering rigor:

- **Architectural Brainstorming & System Design**: Rapidly conceptualizing and validating firmware designs, such as dual-core FreeRTOS task decoupling, non-blocking I2C state machines, and universal single-branch micro-ROS compatibility across ROS 2 Humble, Jazzy, Lyrical, and Rolling.
- **AI Robot Configuration Engine & Web Studio**: Designing and implementing the schema-validated 5-tab browser configurator (`tools/robot_config_engine/`), real-time kinematics HUD, conflict-free pinout allocation algorithms, and automated multi-artifact code generators (C++ headers, PlatformIO envs, URDF Xacro).
- **Rigorous ROS 2 Code Standards & Clean PRs**: Automating strict ROS 2 style compliance, zero trailing whitespace linting, atomic squashed commit staging, and seamless upstream GitHub pull request synchronization.
- **Automated Verification & Diagnostics**: Developing standalone hardware diagnostic suites (`test_sensors`, `test_motors`, `test_acc`) and verifying clean-slate firmware compilations across RP2040, RP2350, ESP32, ESP32-S3, and Waveshare hardware.

---

## 🧭 Navigation

* [[Home]]
* [[🌐 Web UI Configuration Guide|Web-UI-Tutorial]]
* [[📋 Changelog|Change-Log]]
* [[📌 Roadmap & TODO List|Roadmap-and-TODO]]
* [[🛠️ Troubleshooting Guide|Troubleshooting-Guide]]
* [[🤖 AI Configuration Engine Tutorial|Robot-Config-Engine-Tutorial]]
