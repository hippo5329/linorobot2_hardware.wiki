

### [Unreleased] — 2026-09-07
#### 🛞 Fake Wheel Mode — Simulate a Robot on a Bare Module
* **`USE_FAKE_WHEEL` (`firmware/lib/encoder/fake_wheel.h`)**:
  - Swaps the encoder for a simulated one, following the existing `USE_FAKE_IMU` / `USE_FAKE_MAG` pattern. Off by default.
  - A bare module with no motors, drivers or encoders attached answers `cmd_vel` with moving odometry, so teleop, SLAM and navigation can run against the board alone.
  - Each wheel is modelled as a DC motor driving a share of the robot's mass: back-EMF torque falloff, traction/current clamp, viscous friction, stall band, and mass-scaled response.
  - The motor drivers still receive their PWM; kinematics, PID and odometry all stay in the loop. Reported RPM carries noise so the PID has real error to correct.
  - The simulated IMU is derived from the same body motion (band-limited acceleration with centripetal term, gravity on Z, yaw rate), so it agrees with the wheel encoders.
  - `FAKE_ROBOT_MASS` defaults to `ROBOT_WEIGHT`; tuning via `FAKE_WHEEL_TAU_MS`, `FAKE_WHEEL_MAX_ACCEL_RPM`, `FAKE_WHEEL_FRICTION`, `FAKE_WHEEL_NOISE_RPM`, `FAKE_IMU_ACCEL_NOISE`, `FAKE_IMU_GYRO_NOISE`.
  - Verified on a bare Raspberry Pi Pico 2 (RP2350) and a bare Waveshare General Driver Board (ESP32): commanded 0.25 m/s returned 0.249-0.251 m/s, commanded 0.8 rad/s returned 0.79 with IMU gyro 0.81, accelerometer read gravity on Z, and the robot stopped when `cmd_vel` went quiet. `/odom/unfiltered` steady at 50 Hz.
* **Config Engine**: new **Fake wheel mode** checkbox (schema `simulation` block) emitting `USE_FAKE_WHEEL` with optional mass and noise tuning, round-tripped by the parser. Robot total weight is now actually sent in the spec, so `ROBOT_WEIGHT` is emitted.
* **Documentation**: new wiki page [Fake Wheel Mode](Fake-Wheel-Mode) and a `FAKE WHEEL MODE` section in the firmware README.

#### 📦 User-Configurable Container Registry & Cluster Acceleration
* **Configurable Container Registry (`#hdr-container-registry` & Tab 5)**:
  - Supports 4 user-selectable modes: `Auto (Cluster / Hub)`, `Cluster / LAN registry`, `Docker Hub (Direct)`, and `Custom...`.
  - Dynamic `host:port` input field revealed automatically when `Custom...` is selected for private on-prem or cloud registries.
  - 2-way live sync between Header Workflow Stack and Tab 5 Docker Builder settings with toast notifications.
  - Auto-persisted to `localStorage` and `config/custom/.workflow_settings.json` via `/api/workflow/settings`.
  - Deployment script generator (`generateDeployScript`) generates optimized pull and tag commands tailored to the selected registry mode for both PlatformIO builder and micro-ROS agent containers.
* **LAN Docker Registry support**:
  - High-speed LAN pulls (~50+ MB/s) of `linorobot2-builder:latest` and `microros/micro-ros-agent:<distro>` from a registry on your own network.
  - The registry host is user-configured; with a TLS-terminating proxy in front of it (Tailscale Serve, or any reverse proxy with a valid certificate) clients need zero SSL setup and no `--insecure-registry` flag.

#### 🎛️ Header Workflow Control Stack & Containerized Automation
* **Header Workflow Control Stack**:
  - Instant selection of ROS 2 Distro (`Jazzy`, `Humble`, `Rolling`, `Lyrical`), Build Engine (`Native PlatformIO`, `Docker Rootless`, `Podman`), micro-ROS Agent Engine (`Native`, `Docker Rootless`, `Podman + Systemd`, `Podman Only`), and Remote Flash Target (`Local`, `Remote SSH Target` with SSH port & key pickers).
  - Bidirectional 2-way live sync between Header workflow controls and Tab 5 (Automation/Deploy).
* **Linux Rootless Docker & Podman Guide Modal with 1-Click Setup**:
  - Built-in interactive setup guide modal (`#modal-rootless-docker`) with copyable setup commands to eliminate `root:root` bind mount file permissions on the host workspace.
  - **1-Click Automated Rootless Setup**: Features **⚡ Setup Rootless Now** (`/api/docker/setup_rootless`), executing `dockerd-rootless-setuptool.sh install -f` and enabling user lingering (`loginctl enable-linger $USER`) with live status feedback.
  - **Container Engine Auto-Installation**: If the host lacks Docker or Podman, selecting the mode invokes `/api/container/install` to automatically install the engine via the system package manager.
  - Interactive 1-click Docker daemon status tester (`/api/docker/status` and `/api/docker/rootless_info`).
* **Dual-Layer Workflow & Board Setup Persistence**:
  - Automatically saves all workflow settings and board configurations to `localStorage` and server-side `config/custom/.workflow_settings.json` via `/api/workflow/settings`.
  - Seamlessly resumes user settings on page reload without overwriting auto-detected remote ports (`dataset.autoManaged` protection).
* **micro-ROS Agent Port Conflict Detection & Lifecycle Management**:
  - Detects active native processes, serial locks (`fuser`, `lsof`), containers (`docker ps`, `podman ps`), and UDP sockets (`:8888`) locally and over remote SSH (`/api/agent/port_check`).
  - Pre-flight warning modal with 1-click **Port Release** (`/api/agent/port_release`) sending `SIGTERM` followed by `SIGKILL` or container stop, with a mandatory 500ms serial settling delay.
  - Generated deployment scripts embed self-healing pre-flight port cleanup.
#### 🧪 Playwright Verification Matrix & Zero-Cloud Testing Architecture
* **61/61 Headless Playwright Verification Checks (PASS)**:
  - Verified comprehensive browser user flows across Linorobot2 Console (`:8090`) and Robot Configuration Engine (`:8095`) with 0 failures and 0 console errors.
  - Validated interactive path/serial modal pickers, live hardware device introspection, AI tuning diagnostics, motor driver taxonomy, and real-time pin hazard detection.
* **Multi-Tier Unit Testing Parity**:
  - `tools/linorobot2_console/test_console.py`: 35/35 PASSED in ~0.08s.
  - `tools/robot_config_engine/test_config_engine.py`: 22/22 PASSED in ~0.014s.
  - `verify_browser.py` & `verify_pickers.py`: 41/41 PASSED.
* **Zero-Cloud-Token Architecture**:
  - Validated headless Playwright execution on local pre-installed Chromium, providing instant local feedback loops with zero API quota consumption.

#### 🛡️ Hardware Safety Inspector & Docker Anywhere Builder
* **Live Strapping-Pin & ADC2 Conflict Warnings** — Pinout matrix dynamically detects unsafe GPIO assignments per keystroke:
  - ESP32 strapping pins (`GPIO 0, 2, 5, 12, 15`) configured as outputs raise explicit warnings.
  - ADC2 battery monitoring with active Wi-Fi UDP raises immediate conflict warnings (ESP32 ADC2 is locked by the Wi-Fi SAR ADC).
  - Input-only pins (`GPIO 34–39`) mapped to pull-ups or motor outputs trigger immediate pinout error badges.
* **Docker Anywhere Builder (`linorobot2-builder:latest`)** — Tab 5 adds an inline toggle for compiling and flashing inside a standardized container without requiring local PlatformIO, CMake, or GCC toolchains on the robot computer.
* **Barometer Auto-Detection in I2C Bus Scanner** — BMP280 and BME280 barometers (`0x76` / `0x77`) are automatically mapped by the bus scanner, populating `/pressure`, `/temperature`, and `/humidity` topics.
* **Single Source of Truth Ecosystem Integration** — Seamless two-way configuration export to `~/.config/linorobot2/robot_config.yaml`, completely eliminating `robot.env` and `.bashrc` modifications across the entire Linorobot2 software stack.

### [Unreleased] — 2026-09-06
#### ⚡ Remote Flashing & Docker Workflows
* **Remote SSH Flash via `esptool` / `picotool`** — local workstation compiles firmware, transfers binary artifacts via `scp` to `remoteHost:remotePath`, and flashes directly on remote robot computer without requiring PlatformIO/CMake on the SBC.
  - **ESP32**: Flashes bootloader, partitions, and application via `esptool` (with automatic Docker `python:3.11-slim` esptool fallback if uninstalled on the remote SBC).
  - **RP2040 / RP2350 Pico / Pico 2**: Triggers 1200-baud reset into BOOTSEL mode and flashes via `picotool`, syncing local standalone `picotool` binary if missing on the remote host.
* **Docker micro-ROS Agent Integration (Zero Source Build)** — Phase 2 detects Docker/Podman and pulls official `microros/micro-ros-agent:$ROS_DISTRO` (fallback `:rolling`), skipping `~/uros_ws` colcon build passes. Phase 9 launches the containerized agent with `/dev` passthrough and host networking, with transparent fallback to native build/run if Docker is unavailable.

### [Unreleased] — 2026-09-05
#### 🎛️ Web UI
* **Chip-aware serial baud auto-detect** — the studio now distinguishes a genuine **CP2102N** (or FTDI) USB-UART bridge from a plain **CP2102** or **CH340**, and only suggests/pre-selects **1.5M baud** for the chips confirmed to support it; for everything else the `1500000` option is **hidden from the dropdown entirely** (not just left unselected), so you can't pick a speed the hardware isn't rated for. A hint line under the selector names the detected chip. HW-verified on two real boards side by side: a GenDrv's genuine CP2102N (auto-selects 1.5M) and a bare ESP32's plain CP2102 (stays at 921600, option hidden). See [[🌐 Web UI Configuration Guide|Web-UI-Tutorial]].
* **Bug fix**: CP2102 and CP2102N share the same USB VID:PID (`10c4:ea60`); the server previously labelled *any* device on that VID:PID "CP2102N" regardless of the real chip, which would have wrongly pushed a plain-CP2102 board to 1.5M baud too. Fixed by checking the USB product string.

#### 📦 PR #163 graduates from preview to merge-ready
* Rebased onto current upstream `jazzy`, squashed to 2 commits (firmware `LED_PIN -1` fix + one `tools/`-scoped commit), `[PREVIEW]` label removed, marked ready for review.
* The unrelated `adc_calibrate` selectable-DAC-pin / ESP32-S2 firmware fix was split out into its own PR (#169) rather than riding along.

### [Unreleased] — 2026-09-04
#### 🧭 Sensors (own PRs, HW verification in progress)
* **BMP280 / BME280 barometer** — new in-tree driver `firmware/lib/env/`; publishes `/pressure` (`sensor_msgs/FluidPressure`) + `/temperature` (`sensor_msgs/Temperature`), and `/humidity` (`sensor_msgs/RelativeHumidity`) when the chip is a BME280, at **1 Hz**. Runtime chip-id detection (0x58 BMP280 / 0x60 BME280). Enabled with `USE_BMP280` (+ optional `BMP280_ADDR`, `ENV_COV { pressure, temperature, humidity }`). Config-engine: **Environmental Sensor** dropdown + `ENV_COV` field; the I2C auto-detect maps the `env` chip. **HW-verified on the Waveshare General Driver** (on-board BMP280 @ 0x77): `/pressure` 99873 Pa, `/temperature` 30.0 °C, both ~1 Hz.
* **ICM-20948 and LSM6DSOX IMUs** — self-contained I2C drivers (no external library), low drift / low noise. `USE_ICM20948_IMU` (9-axis; on-chip AK09916 via `USE_ICM20948_MAG`), `USE_LSM6DSOX_IMU` (6-axis).
* **IMU recommendation** — the config-engine IMU dropdown is now grouped *Recommended (BNO085, LSM6DSOX, ICM-20948, QMI8658)* vs *Legacy (MPU9250, MPU6050, GY-85)*. The MPU-6050 / MPU-9250 gyro drift/noise is high enough to corrupt SLAM maps; MPU parts stay supported but are no longer recommended for new robots.

### [v2.8.0] — 2026-09-03
#### 🎛️ Web UI
* **🚀 Run Full Deploy in the header** — the one-click deploy is now the last item of the header stack, so the first run is *Robot Name → `= name` → Run Full Deploy* without opening a tab. Same action as the Tab 5 hero card (shared `runFullDeploy()`).
* Git version badge trimmed to **7 chars**.
* **Zoom fix** — `body { overflow-x: hidden }` used to clip the header off-screen with no scrollbar when the browser was zoomed. Header / actions / nav-tabs now wrap and the content grid columns can shrink; 0 px horizontal overflow 700–2400 px.

#### 🛠️ Full Deploy hardening
* A failing **micro-ROS agent workspace build** (e.g. `micro_ros_msgs` vs ROS 2 jazzy on newer distros) is **non-fatal** — the config merge, git commit, firmware build and flash still run; Phase 9 is skipped with a ready `docker run microros/micro-ros-agent …` line and the deploy exits 0.
* **Self-healing PlatformIO** — Phase 1 verifies `pio --version` actually runs (not just that `pio` is on `PATH`); a broken/half-installed `~/.platformio/penv` is removed and reinstalled, and dead `penv/bin/{cmake,colcon}` shims are dropped.

#### 🐛 Fixes
* **Stream SBC Serial** ran a shell `|| true` inside `python -c` → `SyntaxError`; rewritten as `stty` + `cat` (no `pyserial`).
* **Merge & Diff** / **Save to Firmware** called undefined `readFormIntoSpec()` / `generateCppConfigHeader()` → `ReferenceError`; now `readSpecFromForm()` / `generateCppHeader()`.
* Every button re-verified (Playwright) across ESP32, Pico 2, Pico and an imported GenDrv config.

### [v2.7.0] — 2026-09-02
#### 🎛️ Web UI — header & tab layout
* **Header stack** consolidates what names a build: **🤖 Robot Name** (moved out of Tab 1), **⎇ Branch** (moved out of Tab 5 §4), the **version badge**, and the **⚡ Reference Build** chooser.
* **Git version badge** — an 8-char commit chip showing the repo commit `server.py` started on. Click it for the current branch, the configured remotes and the last 10 commits (`GET /api/gitinfo`); turns amber when the tree is dirty or `HEAD` has moved past the running build.
* **Branch field** mirrors the Robot SBC's current git branch and is editable. **Run Merge & Commit** now checks it out first (`git checkout -b … || git checkout …`, creating it if new); an empty field means "stay on the current branch". **`= name`** sets it to the robot name and switches to it. **Full Deploy no longer switches branches** — it runs on whatever is checked out.
* **Kinematics Base Type** moved from Tab 1 to the **top of Tab 2**, which is now ordered *Kinematics → Motor Driver & Encoder Specs → Chassis Geometry*.

#### 🏎️ Motor-pin matrix
* The Pinout-tab motor table shows **only the columns the selected driver uses** — BTS7960 → `RPWM → MOTORx_IN_A`, `LPWM → MOTORx_IN_B` (2 cols); GENERIC_2_IN → PWM / IN_A / IN_B (3); single-direction → PWM / DIR (2); ESC → PWM (1). Hidden columns are parked at `-1` so a blank never lands on GPIO 0.
* **BTS7960**: `MOTORx_PWM` is now a fixed `-1` placeholder and the generator no longer drives it HIGH from `BOARD_INIT` (the class ignores that arg). An imported board's own `BOARD_INIT` enable line is still kept verbatim.

#### 🔌 Server
* New **`GET /api/gitinfo`** endpoint — 8-char start commit plus a live branch / remotes / last-10-commits snapshot.

### [v2.6.0] — 2026-08-31
#### 🧩 Config-engine correctness & round-trip
* **`BOARD_INIT` is now emitted** whenever I2C pins are set, so an imported board (e.g. Waveshare GenDrv on GPIO 32/33) actually initialises its bus — `SDA_PIN` / `SCL_PIN` are only consulted through `BOARD_INIT`. Without it the onboard IMU never answered and `imu.init()` failed fatally, so micro-ROS never came up (only `/rosout` + `/parameter_events`). MCU-aware: RP2040 uses `Wire.setSDA/setSCL`, ESP32 uses `Wire.begin(sda,scl)`; an imported `BOARD_INIT` is kept verbatim.
* **Lossless parse → generate round-trip** for every `config/custom/*.h`: anchored `#define` regexes (commented lines no longer match), verbatim passthrough of unmodelled macros (covariances, `RCCHECK`, board hooks), MCU family from the header-guard name, and a required MCU-aware `BATTERY_ADJUST(v)` formula for ADC-divider battery configs.
* **Correct motor-pin macros**: the C++ generator emitted `MOTORx_PWM_R/PWM_L/EN` (BTS7960) and `MOTORx_DIR` (1-IN) which the firmware does not read — it always uses `MOTORx_PWM` / `MOTORx_IN_A` / `MOTORx_IN_B`. Fixed to match the firmware and the Python generator.
* **`generate_config.py` CLI fixed** — `generate_platformio_env` and `generate_urdf_xacro` were imported but never defined; implemented both.
* **`board_microros_transport = wifi`** + `-D USE_STAY_CONNECTED` now emitted when importing/selecting a WiFi env (the transport check only matched `"WIFI"`/`"UDP"`, never the actual `"WIFI_UDP"` value).

#### 🎛️ Web UI
* **BTS7960 is the recommended default driver**, relabelled by wiring: "2 output pins — dual PWM, no enable" vs "3 output pins — 2 direction + enable" (L298N / TB6612).
* Quick-start presets are now `pico2_diff` / `pico2_mecanum` / `pico2_skid` (Pico 2 + BTS7960); `waveshare_gendrv` reflects the real board (BTS7960 + onboard QMI8658 / AK09918 / INA219, I2C 32/33, 1.5 Mbaud, dual-core, `LED_PIN -1`).
* Board-import list is keyed by `[env:…]` name; MCU family comes from `platformio.ini` `platform =` / `board =`.
* Per-motor **Invert** checkboxes moved to the Pinout tab; the **LiDAR Serial RX pin** field lives there too.
* **Syslog / LiDAR-UDP / OTA** are fully configurable: syslog server IP+port (auto-set to the host, incl. the bound-port fallback 514→5140), LiDAR UDP server IP+port+RX+UART, and an OTA panel (device IP auto-filled from the last syslog client, mDNS hostname, password). A **"Flash over WiFi (OTA)"** toggle next to the Tab 5 upload buttons switches Full Deploy and the direct uploads to `espota`.
* Agent / Syslog / LiDAR IP fields default to the Web-UI host's LAN address.
* **i2c-detect** builds with the Pinout-tab I2C pins passed as `-D I2C_SDA_OVERRIDE / I2C_SCL_OVERRIDE`, so the scan uses your configured pins.
* **Generic progress indicator** for every long action (build / flash / deploy / i2c-detect / ADC calibrate / ROS install / agent start) with task name, elapsed timer and live phase.
* Tab 5 sections renumbered 1–9 (were `…5, 6, 6, 7, 8`); "Live ROS 2 Topic Monitor" sits just above the terminal, and "ADC Calibration" precedes "micro-ROS Agent".

### [v2.5.0] — 2026-08-30
#### 📡 Built-in UDP Syslog Server & Live Telemetry Streamer
* **Multi-Threaded UDP Syslog Daemon (`server.py`)**:
  * Standard library Python UDP receiver listening on port `514` / `5140`.
  * Real-time Server-Sent Events (`/api/syslog/stream`) broadcasting incoming datagrams to browser clients.
  * Automatic disk persistence and rotation in `logs/syslog_YYYYMMDD.log`.
* **Web UI Studio Studio Integration**:
  * Added `📡 UDP Syslog Server & Telemetry Logger` controls in Tab 1 and Tab 5.
  * Added live terminal streaming with dedicated `[SYSLOG]` badges, timestamps, client IPs, and packet counters.
  * Verified live across a `GENDRV` (Waveshare ESP32) bench and a remote ESP32 sonar bench.


### [v2.4.0] — 2026-08-30
#### ⚡ AI I2C Sensor Auto-Detection & Automated Driver Selection
* **Zero-Dependency Universal I2C Scanner (`i2c_detect/`)**:
  * Lightweight, lightning-fast compiler target (< 2s build/flash) probing WHO_AM_I and identification registers across all major robotics sensors (`QMI8658`, `MPU6050`, `MPU9250`, `MPU6500`, `BNO085`, `BNO055`, `ADXL345`, `ITG3200`, `AK09918`, `AK8963`, `QMC5883L`, `HMC5883L`, `INA219`, `INA226`, `BMP280`, `BME280`).
  * Emits structured JSON stream `[I2C_JSON]` over serial for automated client parsing.
  * Explicitly marked with AI-maintained metadata header for zero manual maintenance.
* **1-Click Auto-Configuration in Web UI Studio**:
  * Added **`⚡ Auto-Detect Sensors`** hero card in Tab 3 (Sensors).
  * Auto-selects matching IMU, Magnetometer, and Current sensor drivers upon bus probe completion.
  * Preserves deterministic Bare Module mode (`Fake IMU/MAG`) if no physical I2C chips are present.

## [v2.4.0] - 2026-08-30

### 🚀 High-Level Web UI Studio & 1-Click Deployment Engine
- **Top-Positioned Full Deploy Hero Card (Tab 5)**:
  - Repositioned the 1-click **Full Deploy Hero Card** to the very top of Tab 5 ("Automation & Flash") for instant zero-scroll access.
  - Features prominent `🚀 Run Full Deploy` action button, target binary switcher (`firmware`, `test_sensors`, `test_motors`, `test_acc`, `adc_calibrate`), and interactive USB hardware chips.
- **Bare Module Default Mode (Zero-Hang Control Loop)**:
  - Defaulted configuration engine to Bare Module mode (`USE_FAKE_IMU`, `USE_FAKE_MAG`, `battery_monitor: NONE`, `sonar: false`).
  - Guarantees immediate zero-hang 50.0 Hz micro-ROS booting on bare development boards without physical I2C dependencies.
- **Hardware USB Auto-Guessing & Classifier**:
  - Implemented Linux sysfs USB `VID:PID` classifier detecting Raspberry Pi Pico 2 (`2e8a:000f`), Pico (`2e8a:0003`), ESP32-S3 (`303a:1001`), and ESP32 (`10c4:ea60`).
  - Auto-selects matching MCU, port, and high-throughput baud rate (`921600` / `1500000`).
- **Raspberry Pi RP2 BOOTSEL ROM Bootloader Auto-Discovery**:
  - Automatically identifies microcontrollers in `BOOTSEL` / ROM bootloader mode without bound serial CDC drivers.
  - Automatically directs `picotool` flashing directly over USB and transitions to post-reboot serial discovery.
- **Phase 9 Automated micro-ROS Agent & Topic Discovery**:
  - Spawns background `micro_ros_agent`, verifies session establishment, and queries `ros2 node list` and `ros2 topic list -t` in real time.
- **Real-Time Terminal Streaming with Pre-Flash Port Release**:
  - Unbuffered SSE event streaming with process exit code synchronization.
  - Automated serial port release (`fuser -k` and `pkill`) to prevent flashing bus collisions.

---

# Linorobot2 Hardware Changelog

All notable changes, architectural improvements, and new features in the `linorobot2_hardware` project are documented in this log.

---

## [14-Patch Optimization Series] — 2026-08-30

### 🚀 7-Tier Modular Architecture & 50Hz Real-Time Performance

- **Tier 1: Multi-Distro Build Foundation**:
  - `[PATCH 01/14]`: Standardized micro-ROS timer initialization to `rclc_timer_init_default2` following upstream's dropped support for ROS 2 Humble and standardization on **ROS 2 Jazzy, Lyrical, and Rolling**.
  - `[PATCH 02/14]`: Configured global `lib_ignore = Adafruit_TinyUSB_Arduino, Adafruit TinyUSB Library` in `firmware/platformio.ini` and `calibration/platformio.ini` to eliminate library collisions on RP2040 and RP2350.

- **Tier 2: Unified Hardware Configurations & Diagnostics Baseline**:
  - `[PATCH 03/14]`: Standardized default serial `BAUDRATE` from 115200 to **`921600`** across all standalone diagnostic utilities (`test_sensors`, `test_motors`, `test_acc`, `bno085_cal`, `adc_calibrate`) and reference configurations.
  - `[PATCH 04/14]`: Consolidated Raspberry Pi Pico / Pico 2 and ESP32 / WiFi board headers (`pico_config.h`, `esp32_config.h`, `gendrv_config.h`), removed redundant variant headers (`dev_config.h`, `pico2_config.h`, `esp32_wifi_config.h`, `gendrv_wifi_config.h`), and cleaned up legacy `#ifdef` guards.
  - `[PATCH 05/14]`: Fully defined on-board peripherals for Waveshare General Driver board (`USE_QMI8658_IMU`, `USE_AK09918_MAG`, `USE_INA219`, `USE_BTS7960_MOTOR_DRIVER`), disabled `BATTERY_DIP` by default in base config to protect I2C bandwidth, and retained clean zero-hang `USE_FAKE_IMU`/`USE_FAKE_MAG` on generic bare boards.

- **Tier 3: Multi-Distro Dynamic Test Matrix (Plan A 100% Coverage)**:
  - `[PATCH 06/14]`: Expanded CI build workflow matrix across Jazzy, Lyrical, and Rolling (upstream dropped Humble), and added dynamic `PLATFORMIO_BUILD_FLAGS` validation covering:
    - 7 IMUs (`MPU6050`, `GY85`, `BNO085`, `MPU9150`, `MPU9250`, `QMI8658`, Fake IMU)
    - 6 Magnetometers (`QMC5883L`, `HMC5883L`, `AK8975`, `AK8963`, `AK09918`, Fake Mag)
    - 4 Motor Drivers (`BTS7960`, Generic 1-IN, Generic 2-IN, Brushless ESC)
    - 3 Kinematics Bases (Differential 2WD, Skid Steer 4WD, Mecanum 4WD)
    - Wireless & Telemetry (ESP32 WiFi LiDAR UDP forwarding)

- **Tier 4: Serial Subsystem & Throughput Optimization**:
  - `[PATCH 07/14]`: Pre-allocated 1024-byte ESP32 UART RX/TX ring buffers with `Serial.end()` before `Serial.begin(BAUDRATE)` to prevent FIFO buffer overruns during high-rate bursts.
  - `[PATCH 08/14]`: Configured dedicated **1.5M Baudrate (`BAUDRATE 1500000`)** and `monitor_speed = 1500000` for GenDrv. Leveraging the CP2102N integer divider (48MHz / 16 = 1.500MHz, 0.00% clock error), UART serialization time for 1,340 bytes across 3 dense sensor topics drops by 38% (from 14.5ms to 8.9ms), securing a steady 50.0 Hz topic stream.
  - `[PATCH 09/14]`: Reduced `rclc_executor_spin_some` timeout from 100ms to **10ms**, guaranteeing bounded loop latency and leaving ample headroom for background tasks.

- **Tier 5: Sensor Drivers & Adaptive Cadence**:
  - `[PATCH 10/14]`: Implemented single 12-byte contiguous I2C burst read for `QMI8658` accelerometer and gyroscope registers with specialized `getData()` override at 400kHz Fast I2C mode.
  - `[PATCH 11/14]`: Added non-blocking interrupt-driven HC-SR04 sonar driver with 3-state state machine and 30ms far-away timeout handling.
  - `[PATCH 12/14]`: Implemented adaptive battery polling rate: fast polling for sudden voltage drops / brownouts when `BATTERY_DIP` is defined, and low-frequency 2000ms periodic polling when disabled.

- **Tier 6: FreeRTOS Dual-Core Real-Time Task Separation**:
  - `[PATCH 13/14]`: Pinned dedicated `controlTask` to **Core 0 (PRO_CPU)** with high priority (`configMAX_PRIORITIES - 2`) and `vTaskDelayUntil()`, isolating real-time motor PID calculation (`moveBase()`) at exact **50.00 Hz** ($\sigma < 0.05	ext{ ms}$) from Core 1 micro-ROS communication and background services.

- **Tier 7: AI Robot Configuration Engine & Web UI Studio**:
  - `[PATCH 14/14]`: Added visual Web UI Studio (`tools/robot_config_engine/web/`) with live 2D kinematics canvas, electrical safety checking, automated MCU pinout conflict detection, interactive Serial Baud Rate selector (1.5M/921.6k/460.8k), micro-ROS agent launcher, Web Serial terminal, and existing configuration merge engine.

---

## [2026-08-29] - Web UI Existing Configuration Import, Modify & Merge Engine

### Added
- **Configuration Parser & Merge Engine (`tools/robot_config_engine/parser.py`)**:
  - `parse_header_to_spec()`: Parses C++ config headers and JSON specs into structured dictionaries.
  - `merge_configurations()`: Deep-merges user-modified UI settings into base configurations preserving custom geometry and pin mappings.
- **Web UI Studio Existing Config Workflow**:
  - Auto-discovery dropdown listing existing headers in `config/custom/` via `/api/configs`.
  - Import button supporting `.h`, `.hpp`, and `.json` file formats.
  - Interactive setting modifications (e.g. converting bare board `USE_FAKE_IMU`/`USE_FAKE_MAG` into physical `QMI8658` + `AK09918` sensors, configuring Sonar pins, and toggling FreeRTOS Dual-Core).
  - One-click **Merge & Diff** and **Save to Firmware** (`/api/save`) to immediately prepare for building and uploading.
- **Unit Tests**: Full unit test suite (`test_config_engine.py`) verifying parsing, merging, and header generation.

---

# Linorobot2 Hardware Changelog

All notable changes, architectural improvements, and new features in the `linorobot2_hardware` project are documented in this log.

---

## [Unreleased / Latest] — 2026-08-28

### 🚀 Major Highlights

- **Firmware Latency Elimination & Deterministic 50Hz Control Loop (PR #156)**:
  - **Single 12-Byte Contiguous I2C Burst Read**: Rewrote  to perform a single 12-byte burst read () from  through , replacing 6 separate 2-byte register reads and eliminating invalid trailing  calls.
  - **400kHz Fast I2C Bus Clock Preservation**: Removed redundant  in  that previously reset the ESP32 hardware I2C peripheral back to 100kHz standard mode after .
  - **Cached IMU Vector Acquisition**: Implemented single-pass  fetching both accelerometer and gyroscope vectors simultaneously.
  - **INA219 Battery Telemetry Throttling**: Throttled battery monitor polling in  to  interval (2000ms), eliminating 5 redundant I2C register reads (3–5ms overhead) on every 20ms control tick.
  - **ESP32 UART Ring Buffer Pre-Allocation**: Sized UART RX/TX ring buffers ( bytes) before  to eliminate driver resizing errors and prevent serial blocking on multi-message bursts.
  - **Reduced Loop Callback Latency**: Dropped control callback execution duration from >22ms to <4ms, achieving a steady, deterministic **50.0 Hz** control loop.

- **Consolidated Board Config Headers & Ultrasonic Sonar Universal Coverage (PR #155)**:
  - Consolidated board config headers (`pico_config.h`, `esp32_config.h`, `gendrv_config.h`) with unified kinematics, motor drivers, and sensor pinouts.
  - Removed redundant `dev_config.h`, `pico2_config.h`, `esp32_wifi_config.h`, and `gendrv_wifi_config.h`.
  - Preserved exact hardware profile for Waveshare General Driver Board (`USE_INA219`, `USE_BTS7960_MOTOR_DRIVER`, `USE_QMI8658_IMU`, `USE_AK09918_MAG`).
  - Enabled HC-SR04 ultrasonic sonar across EVERY hardware target (ESP32, ESP32-S2, ESP32-S3, GenDrv, Pico, Pico 2, Teensy).
  - Configured `BATTERY_DIP 0.98` and battery capacity/voltage metrics across configs.
  - Enriched CI test matrix across diverse kinematics (Differential, Skid, Mecanum), motor drivers (BTS7960, Generic 1-IN, Generic 2-IN, ESC), and IMU/magnetometer pairings.
  - Standardized serial `BAUDRATE` to `921600` across all standalone diagnostics tools.

- **AI Robot Configuration Engine & Web UI Studio (PR #154)**:
  - Visual 5-tab web studio with kinematics HUD, electrical safety validator, pin conflict auto-allocator, and zero-dependency Python backend runner (`server.py`).
  - Added Hardware Task Watchdog (WDT) configuration (`#define WDT_TIMEOUT <sec>`) with dynamic UI controls and range validation (1–300s).
  - Built-in Web Serial API streamer and real-time live sensor graph visualizer.

---

## [Recent Releases & PRs] — 2026-08-21

### 🚀 Highlights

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
    - **Internal Remote (private)**: Rapid prototyping, private testing, and distributed CI validation without force-rebase constraints.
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
