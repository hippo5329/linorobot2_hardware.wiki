# Linorobot2 Hardware Changelog

All notable changes, architectural improvements, and new features in the `linorobot2_hardware` project are documented in this log.

---

## [Unreleased / Latest] — 2026-08-21

### 🚀 Major Highlights

- **Unified 921600 Baud Rate Standard Across Entire Repository**:
  - Replaced legacy 115200 baud with high-speed **`921600`** baud across all diagnostics utilities (`adc_calibrate`, `test_sensors`, `test_motors`, `bno085_cal`), configuration headers (`pico2_config.h`, `gendrv_config.h`), code generator (`generator.py`), and the Web UI studio.
  - Ensures ultra-low latency serial micro-ROS XRCE-DDS transport and high-frequency telemetry streaming.

- **ESP32 ADC Calibration Studio & Interactive CAD Circuit Schematic**:
  - Added standalone `adc_calibrate` utility utilizing hardware DAC Channel 1 (`GPIO 25`) to sweep analog voltages across the ADC input (`GPIO 33`).
  - Generates a 4096-entry linearized lookup table (`ADC_LUT`) correcting ESP32 non-linearities and knee deadbands (<0.15V and >3.15V).
  - Integrated interactive vector CAD Circuit Schematic into the Web UI displaying Battery $(+V_{BAT}) \to R_1 \to \text{ADC Node} \to R_2 \to \text{GND}$, $1000\text{pF}$ filter capacitor, and DAC calibration jumper.
  - Implemented dynamic **3.0V ADC input safety warning** ($V_{ADC\_MAX} \le 3.0\text{V}$) across Python validator and Web UI.

- **Configurable Battery Resistor Dividers & 1000pF Noise Filter Capacitor**:
  - Added user-configurable upper resistor $R_1$ (default $30\text{k}\Omega$), lower resistor $R_2$ (default $7.5\text{k}\Omega$), and parallel noise filter capacitor $C_{filter}$ (default $1000\text{pF}$ / 1nF) in Tab 3 and schema.
  - Dynamic `BATTERY_ADJUST` calculation in generated C++ headers.

- **ESP32 Ultrasonic Sonar Default Pin Allocation**:
  - Standardized HC-SR04 sonar pinout to `Trigger: GPIO 5` and `Echo: GPIO 15` across all ESP32 and Waveshare General Driver configurations.
  - Verified strapping pin safety and documented 5V $\to$ 3.3V voltage divider protection for legacy 5V echo pulses.

- **Multi-Tier Git Repository Workflow & Clear Branch Roles**:
  - Updated [[🛠️ Development Guide|Development-Guide]] with structured multi-tier workflow:
    - **Internal Remote (Gitea - `baobao`)**: Rapid prototyping, private testing, and 48-core distributed CI validation without force-rebase constraints.
    - **Public Remote (GitHub - `hippo5329`)**:
      - `main`: Default stable universal branch tracking upstream `jazzy`. Force push strictly prohibited.
      - `devel`: Cumulative development branch integrating queued PRs. Force rebase explicitly allowed.
      - `upstream-pr/*`: Topic PR branches for upstream review. Force rebase allowed; pruned regularly on merge.

- **Roadmap Expansion: Podman & Docker Containerized Support**:
  - Added "Containerized Development Support with Podman & Docker" to the active roadmap for zero-friction local setup and reproducible multi-distro builds.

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
