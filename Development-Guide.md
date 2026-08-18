# Linorobot2 Hardware Development Guide

This guide outlines the development workflow, coding standards, branch management strategy, and verification procedures for the `linorobot2_hardware` project.

---

## 1. Repository & Branching Strategy

To combine rapid innovation with upstream stability, development follows a two-tier repository model:

```
┌─────────────────────────────────────────────────────────────┐
│    hippo5329/linorobot2_hardware (Active Development)       │
│  - Fast-paced development, experimental features & Web UI   │
│  - master / main: Always green, multi-distro unified       │
└──────────────────────────────┬──────────────────────────────┘
                               │ Atomic, squashed PRs
                               ▼
┌─────────────────────────────────────────────────────────────┐
│    linorobot/linorobot2_hardware (Upstream Stable)          │
│  - Reviewed and accepted stable releases                    │
│  - Maintained by Juan Jimenes & Paul Bouchier               │
└─────────────────────────────────────────────────────────────┘
```

- **Active Development (`hippo5329/linorobot2_hardware`)**:
  - `master`: Main integration branch reflecting the latest firmware features, Web UI tools, board presets, and hardware diagnostics.
  - Features, presets, and documentation are committed here first and validated across all hardware targets.
- **Upstream PR Workflow (`linorobot/linorobot2_hardware`)**:
  - Upstream contributions are staged on dedicated `upstream-pr/<feature-name>` branches.
  - Each PR branch is squashed into **1 single atomic commit** on top of upstream `lino/jazzy` (or `lino/master`).
  - **Stable Branch Protection**: Forced rebase / force push on **stable branches** (`master`, `main`, `jazzy`, `humble`, `rolling`) is **strictly prohibited**, unless critical private or sensitive credentials were accidentally released.
  - **Forced Rebase Policy on PR Branches**: Force-rebasing topic/PR branches (`git push --force origin <pr-branch>`) is explicitly **allowed and standard practice** whenever rebasing onto updated upstream targets or squashing review iterations into single atomic commits.
  - **Branch Pruning Policy**: PR branches are **pruned and deleted regularly** from all remotes (`origin`, `baobao`) once accepted and merged upstream to keep repositories clean and uncluttered.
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

## 3. Universal Multi-Distro Micro-ROS Architecture

In `linorobot2_hardware`, the C++ firmware and `rclc` client APIs are **100% distribution-agnostic**.

- **Single Branch Strategy**: We maintain **one single unified branch** (`master`) across all active ROS 2 distributions:
  - **ROS 2 Humble** (Ubuntu 22.04 LTS)
  - **ROS 2 Jazzy** (Ubuntu 24.04 LTS)
  - **ROS 2 Lyrical** (Ubuntu 26.04 LTS)
  - **ROS 2 Rolling** (Rolling development branch)
- **Zero `#ifdef ROS_DISTRO` in Firmware**: Micro-ROS transport decoupling is handled cleanly via `micro_ros_platformio`, which detects `$ROS_DISTRO` or `board_microros_distro` at build time without requiring separate firmware branches.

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
