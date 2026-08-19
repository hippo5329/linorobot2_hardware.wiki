# Linorobot2 Hardware Development Guide

This guide outlines the development workflow, coding standards, branch management strategy, and verification procedures for the `linorobot2_hardware` project.

---

### 1. Repository & Branching Strategy

To combine rapid innovation, safe internal experimentation, and flawless upstream stability, development follows a structured three-tier repository workflow:

```
┌─────────────────────────────────────────────────────────────┐
│  Tier 1: Internal Gitea (baobao / gitea.tail711f99.ts.net)  │
│  - Fast-paced active development & rapid prototyping        │
│  - Firmware latency profiling & multi-cycle test suites     │
│  - Local hardware-in-the-loop validation                    │
└──────────────────────────────┬──────────────────────────────┘
                               │ Verified 100% Green CI & Tested
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  Tier 2: Staging GitHub (origin / hippo5329)                │
│  - Synced ONLY when fully tested and ready for review       │
│  - Atomic, squashed PR branches (upstream-pr/<feature>)     │
│  - GitHub Actions multi-target CI matrices                  │
└──────────────────────────────┬──────────────────────────────┘
                               │ Mergify Queue & Maintainer Review
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  Tier 3: Upstream Stable (linorobot/linorobot2_hardware)    │
│  - Formal releases & production stable branches             │
│  - Reviewed and maintained by Juan Jimenes & Paul Bouchier  │
└─────────────────────────────────────────────────────────────┘
```

- **Tier 1: Internal Development on Gitea (`baobao`)**:
  - Most active day-to-day firmware development, diagnostic tooling, and prototyping occur here.
  - Features are committed and iterated rapidly, tested across physical test benches, and validated across all target MCUs.
- **Tier 2: Staging & Validation on GitHub (`hippo5329`)**:
  - Changes are synchronized and pushed to GitHub **only after** passing full local multi-target CI compilation and hardware verification.
  - PR branches (`upstream-pr/<feature-name>`) are staged as **1 single atomic squashed commit** on top of upstream `lino/jazzy` (or `lino/master`).
- **Tier 3: Upstream PR Workflow (`linorobot/linorobot2_hardware`)**:
  - **Stable Branch Protection**: Forced rebase / force push on **stable branches** (`master`, `main`, `jazzy`, `humble`, `rolling`) is **strictly prohibited**, unless critical private or sensitive credentials were accidentally released.
  - **Forced Rebase Policy on PR Branches**: Force-rebasing topic/PR branches (`git push --force origin <pr-branch>`) is explicitly **allowed and standard practice** whenever rebasing onto updated upstream targets or squashing review iterations into single atomic commits.
  - **Branch Pruning Policy**: PR branches are **pruned and deleted regularly** from remote repositories once accepted and merged upstream to keep branches clean and uncluttered.
  - Commit messages follow standard Conventional Commits (`feat(tools): ...`, `fix(firmware): ...`, `docs: ...`).
  - Co-authorship credits are included where applicable (`Co-authored-by: Paul Bouchier <paul.bouchier@gmail.com>`).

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

### Our Solution: Universal Single-Branch Architecture
In `hippo5329/linorobot2_hardware`, we maintain **one single, unified `master` branch** that natively compiles and operates across all active ROS 2 distributions without any code modifications:

```mermaid
flowchart TD
    subgraph MasterBranch ["🌳 Unified Single Codebase (master)"]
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

    MasterBranch ==> DistroEngine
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

### Key Architectural Pillars of the Single-Branch Plan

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
   Features developed and validated on `master` can be cherry-picked or backported as clean single atomic commits to any upstream branch (`linorobot/linorobot2_hardware:jazzy`, `humble`, `rolling`) with zero code adaptation.

---

## 4. Verification & Testing Protocol

Before pushing any commit or submitting an upstream PR, execute the complete verification test matrix:

### 1. Python Configuration Engine Unit Tests
```bash
python3 tools/robot_config_engine/test_config_engine.py
```
*Expected: 100% tests passing.*

### 2. Multi-Target Firmware Clean-Slate Matrix
Validate build success across all supported microcontrollers:
```bash
# RP2040 / RP2350
pio run -d firmware -e pico
pio run -d firmware -e pico2
pio run -d firmware -e scout_pico2
pio run -d firmware -e mech_pico2

# Espressif ESP32 & ESP32-S3
pio run -d firmware -e esp32
pio run -d firmware -e esp32s3
pio run -d firmware -e mech_esp32
pio run -d firmware -e crawler_esp32s3

# Waveshare General Driver
pio run -d firmware -e gendrv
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
