# AI Robot Configuration Engine Tutorial

The **Linorobot2 Robot Configuration Engine** (`tools/robot_config_engine/`) is an automated hardware rule validation, kinematics calculation, and multi-artifact code generation system. It eliminates manual C++ configuration errors, visually detects electrical and microcontroller hazards, and generates production-ready firmware headers, PlatformIO build targets, and ROS 2 URDF descriptions.

The Configuration Engine provides two complementary workflows:
1. **🌐 Interactive Web UI**: A 100% client-side, zero-dependency visual configurator with real-time physics HUD and safety inspector.
2. **💻 Python CLI Engine**: A scriptable JSON validator and code generator for terminal power users and CI/CD pipelines.

---

## 1. Why Use the Configuration Engine?

Configuring a custom mobile robot manually often leads to subtle hardware and software bugs:
- **ESP32 Boot Strapping Pin Conflicts**: Connecting encoders to `GPIO 0, 2, 12, 14, or 15` can pull pins LOW during power-on reset, causing the microcontroller to hang in UART bootloader mode or brown out.
- **Input-Only Pins**: Assigning ESP32 `GPIO 34–39` to motor PWM, direction, or sonar trigger outputs results in silent motor failures because these pins lack internal output drivers.
- **RP2040 ADC Bounds**: Assigning non-ADC pins (outside `GP26–GP29`) for battery voltage divider monitoring.
- **Physical Mismatches**: Inaccuracies in wheel diameter, encoder CPR, and track width that cause odometry drift and Nav2 path-following oscillations.
- **Manual Repetition**: Having to manually write `<robot>_config.h`, `platformio.ini`, and `urdf/<robot>_properties.urdf.xacro` separately.

---


## 🧠 Why is it Named the "AI Robot Configuration Engine & Web UI Studio"?

The term **AI Robot Configuration Engine** reflects the engine's embedded **heuristic constraint solver, automated hardware reasoning system, and intelligent code synthesis pipeline** that replaces error-prone manual robot bring-up:

```mermaid
flowchart TD
    subgraph Reasoning ["🤖 AI Reasoning & Constraint Engine"]
        R1["⚡ Smart Auto-Assign Heuristics<br/>(Constraint Satisfaction Solver for Multi-Pin Allocations)"]
        R2["🛡️ Silicon Constraint Reasoning<br/>(Strapping Pins, ADC2 Wi-Fi Conflicts, Input-Only GPIOs)"]
        R3["📐 Real-Time Physics Modeling<br/>(RPM Headroom, Motor Saturation, Acceleration Curves)"]
        R4["🔄 Bidirectional AST Header Parsing<br/>(Semantic Extraction & Non-Destructive C++ Merging)"]
    end

    subgraph Output ["📦 Automated Code Synthesis"]
        O1["C++ Firmware Headers"]
        O2["PlatformIO Environments"]
        O3["ROS 2 URDF / Xacro Models"]
        O4["Live micro-ROS CLI Commands"]
    end

    Reasoning ==> Output

    classDef rStyle fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5,font-size:13px,font-weight:bold;
    classDef oStyle fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px,color:#eff6ff,font-size:13px,font-weight:bold;
    class Reasoning,R1,R2,R3,R4 rStyle;
    class Output,O1,O2,O3,O4 oStyle;
```

### 1. Intelligent Hardware Constraint Solving (`Smart Auto-Assign`)
Unlike static configuration forms, the engine acts as an embedded **expert system** encoded with deep knowledge of microcontroller silicon topologies:
- **Espressif ESP32 / S2 / S3**: Understands boot strapping states (GPIO 0, 2, 12, 15), ADC2 channels disabled when Wi-Fi is active, and input-only pins (GPIO 34–39).
- **Raspberry Pi RP2040 / RP2350**: Maps PIO encoder state machines and PWM counter slices.
- When you click **`⚡ Smart Auto-Assign`**, a heuristic constraint solver automatically searches the feasible combinatorial state space to assign collision-free, electrically safe pin mappings across 4WD motors, encoders, ultrasonic sonars, and I2C/SPI buses.

### 2. Real-Time Dynamic Physics & Kinematics AI Modeling
The studio models the physical dynamics of mobile robot kinematics in real time:
- Calculates **85% PID PWM saturation headroom**, wheel RPM limits, ticks-per-meter scaling factors, and angular velocity limits.
- Validates electrical safety rules (such as the **3.0V ADC input ceiling** and **5V $	o$ 3.3V sonar level shifting**) before firmware is even compiled.

### 3. Bidirectional AST Parsing & Non-Destructive Merging
The engine features a bidirectional semantic parser (`parser.py`) that:
- Ingests raw legacy C++ `#define` files and reconstructs their underlying robot specification.
- Safely merges user UI modifications back into the base configuration while preserving custom tuning constants, preprocessor formatting, and column-0 alignment.

### 4. Multi-Artifact Code Synthesis
With a single click, the engine simultaneously generates three distinct engineering artifacts:
1. **C++ Firmware Header** (`config/custom/<robot>_config.h`)
2. **PlatformIO Environment** (`platformio.ini`)
3. **ROS 2 URDF / Xacro Geometry Description** (`<robot>_properties.urdf.xacro`)

---

## 2. Configuration Engine Architecture

```mermaid
flowchart TD
    subgraph Input_Modes ["📥 Configuration Input Modes"]
        W["🌐 Interactive Web UI<br/>(tools/robot_config_engine/web/)"]
        C["💻 JSON Specification<br/>(spec.json Schema)"]
    end

    subgraph Core_Engine ["⚙️ Validation & Kinematics Engine"]
        V["🛡️ Hardware Safety Validator<br/>(validator.py • Strapping / ADC Rules)"]
        K["📐 Kinematics & Physics Engine<br/>(85% Headroom • Ticks/m • Max Speed)"]
    end

    subgraph Generated_Artifacts ["📦 Generated Production Artifacts"]
        D1["📄 C++ Firmware Header<br/>(config/custom/&lt;robot&gt;_config.h)"]
        D2["🔧 PlatformIO Environment<br/>(platformio_section.ini)"]
        D3["🤖 ROS 2 URDF Description<br/>(&lt;robot&gt;_properties.urdf.xacro)"]
        D4["📋 Hardware Pinout Table<br/>(wiring_table.md)"]
    end

    W ==> V & K
    C ==> V & K
    V & K ==> D1 & D2 & D3 & D4

    classDef inputStyle fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff,font-size:13px,font-weight:bold;
    classDef engineStyle fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5,font-size:13px,font-weight:bold;
    classDef artifactStyle fill:#4c1d95,stroke:#c084fc,stroke-width:2px,color:#faf5ff,font-size:13px,font-weight:bold;

    class W,C inputStyle;
    class V,K engineStyle;
    class D1,D2,D3,D4 artifactStyle;
```

---

## 3. Option A: Interactive Web UI (Visual Configurator)

The Configuration Engine includes a modern, dark-theme **100% client-side Web Application** located in `tools/robot_config_engine/web/`. It runs completely in the user's browser with zero external dependencies.

```
linorobot2_hardware/tools/robot_config_engine/web/
├── index.html   # Main HTML5 application shell
├── style.css    # Modern dark glassmorphism stylesheet
└── app.js       # Client-side validation, kinematics math & code generators
```

### Quick Start (Launch Locally)
```bash
cd linorobot2_hardware/tools/robot_config_engine/web
python3 server.py 8000        # run on the Ubuntu robot PC (the MCU is plugged in there)
# then browse from your laptop:  http://<robot-ip>:8000   (or http://localhost:8000)
```
The **recommended workflow** — 1-click first run on the Bare Module default, then
fine-tune one subsystem at a time as you wire the robot — is in the
[[Web UI User Guide → Quick Start|Web-UI-Tutorial#-quick-start-recommended-workflow]].
Use `server.py` (not `http.server`): the exec/deploy backend needs it.

---

### Key Web UI Features

#### 0. Hardware Task Watchdog (WDT) & Safety Guards
- Built-in watchdog timer configuration (`#define WDT_TIMEOUT <sec>`) for ESP32 and RP2040 microcontrollers.
- Automatically resets the board in the event of an unhandled exception, micro-ROS network stall, or task lockup.
- Fully validated against minimum/maximum safety thresholds (1–300s).

#### 1. Reference Build Preset Quick-Loader
- 🧩 **Bare Module** (`bare`) — **the studio default**, and what board auto-detect loads: every pin `-1`, Fake IMU/MAG, no battery/sonar. Flash as-is to confirm the board + agent, then add peripherals one at a time.
- ⚡ **Waveshare General Driver Board** (`waveshare_gendrv`) — **the only preset with a real, fixed pinout**: GENDRV (ESP32) + BTS7960 + onboard QMI8658 + AK09918 + INA219, I2C on GPIO 32/33.
- **Chassis templates** — `pico2_diff` / `pico2_mecanum` / `pico2_skid`, `scout_*`, `mech_esp32`, `crawler_esp32s3`: kinematics, geometry, driver and sensor picks are filled in, but pins start at `-1` (a DIY build has no committed pinout). Set your pins on Tab 4.

#### 2. Live Kinematics & Performance HUD
As you adjust wheel size, track width, or motor RPM, the HUD calculates and displays real-time metrics:
- **Max Linear Speed**: Factoring 85% PID headroom ($\text{Speed} = \frac{\pi \cdot D \cdot \text{RPM}}{60} \cdot 0.85$) in m/s and km/h.
- **Max Angular Velocity**: ($\omega = \frac{2 \cdot v_{\text{max}}}{W}$) in rad/s and deg/s.
- **Resolution (Ticks Per Meter)**: Wheel encoder ticks per meter traveled.
- **Wheel Circumference**: Exact rolling distance per single revolution.

#### 3. Real-Time Hardware & Electrical Safety Inspector
Instantly warns about electrical mistakes before you solder or compile:
- 🟢 **Passed**: All assigned GPIOs, timers, and electrical limits are verified conflict-free.
- 🔴 **Duplicate Pin Collision**: Alerts if any single GPIO is assigned to multiple functions (e.g. `GP14` for both LED and PWM).
- 🔴 **ESP32 Input-Only GPIOs**: Blocks using `GPIO 34–39` as motor PWM, direction, or trigger outputs, and warns when one is given a pull-up.
- 🔴 **SPI Flash Memory Pins**: Strictly forbids using internal flash memory pins `GPIO 6–11`.
- ⚠️ **ESP32 Strapping Pins**: Warns when `GPIO 0, 2, 5, 12, 15` is used as a motor / PWM output — the level held at reset can block boot or select the wrong flash voltage (`GPIO 12` must be low at reset).
- 🔴 **ESP32 ADC2 vs Wi-Fi**: Errors when the battery divider sits on an ADC2 pin (`GPIO 0, 2, 4, 12–15, 25–27`) with Wi-Fi enabled — ADC2 is claimed by the radio; move it to an ADC1 pin (`GPIO 32–39`).
- 🔴 **Pico Series ADC Bounds**: Enforces battery divider connection exclusively to external analog pins `GP26 (ADC0), GP27 (ADC1), GP28 (ADC2)`.
- ⚠️ **Pico W / Pico 2 W CYW43439 Reservations**: Warns if internal wireless pins `GP23, GP24, GP25, GP29` are assigned to peripherals, and notes that the onboard status LED is mapped to `WL_GPIO0` (`LED_BUILTIN`).

#### 4. ⚡ Smart Auto-Assign Pinout Button
Click the **⚡ Smart Auto-Assign** button to automatically populate an optimal, verified, conflict-free pinout layout tailored to your selected microcontroller.

#### 5. Multi-Artifact Live Preview & Export
Live syntax-highlighted tabs for:
- `custom/<robot>_config.h` (C++ Firmware)
- `platformio_section.ini` (PlatformIO Environment)
- `<robot>_properties.urdf.xacro` (ROS 2 Description)
- `wiring_table.md` (Markdown wiring chart)
- `spec.json` (Specification file)

Buttons to **Copy to Clipboard**, **Download Individual Files**, or **Export Specification JSON**.

#### 6. Header Workflow Control Stack & Universal ROS 2 Distro Selection
The studio features a top-level header control stack that configures the entire build, execution, and deployment pipeline without switching tabs:

![Header Workflow Control Stack](images/webui_workflow_header.png)

- **ROS 2 Distro Selection**: Instant switching between **Jazzy** (Default LTS), **Humble**, **Rolling**, and **Lyrical**. Automatically synchronizes the PlatformIO `board_microros_distro` build flag and selects the matching `microros/micro-ros-agent:<distro>` container image.
- **Build Engine**:
  - `Native PlatformIO`: Compiles directly on the host using local `pio` in Python venv.
  - `Docker Rootless`: Compiles inside isolated `linorobot2-builder:latest` container via unprivileged rootless Docker daemon.
  - `Podman`: Compiles inside rootless Podman container with user UID/GID mapping.
- **micro-ROS Agent Engine**:
  - `Native`: Runs native `micro_ros_agent` built from source (`~/uros_ws`).
  - `Docker (Rootless)`: Runs official containerized `microros/micro-ros-agent:$ROS_DISTRO`.
  - `Podman + Systemd`: Manages the containerized agent via user-level systemd service (`uros-agent.service`).
  - `Podman Only`: Launches standalone container with `--replace` lifecycle management.
- **Remote Flash Target**:
  - `Local`: Flashes directly to `/dev/ttyACM*` or `/dev/ttyUSB*` on the local machine.
  - `Remote SSH Target`: Compiles locally and deploys to a remote robot SBC over SSH via `scp` and `esptool`/`picotool`. Includes interactive SSH Port and SSH Key selection modals.
- **Bidirectional Header ↔ Automation Tab Synchronization**: Any change in the header controls immediately mirrors in Tab 5 (Automation), and vice-versa.

![Header Workflow Settings Synchronized to Automation Tab](images/webui_workflow_automation_synced.png)

#### 7. Dual-Layer Workflow & Hardware Settings Persistence
To prevent configuration loss across browser sessions, the studio incorporates dual-layer persistence:
- **Dual-Layer Storage Architecture**:
  - **Browser Layer**: All workflow settings (distro, build engine, agent engine, flash target, SSH parameters) and robot hardware selections (kinematics, motor driver, wheel diameter, CPR, pinouts) are continuously saved to browser `localStorage`.
  - **Server Layer**: Automatically synchronizes with the server-side backend via `/api/workflow/settings`, storing persistent profiles in `config/custom/.workflow_settings.json`.
- **Intelligent Session Resume**:
  - Upon reloading the page or reconnecting from another browser, the studio resumes your previous workflow settings without resetting your selections.
  - **Auto-Detection Preservation**: Protects user-configured remote host and port selections from being clobbered by background hardware probe events (`dataset.autoManaged` protection guard).

![Workflow Resumed and Persisted](images/webui_workflow_persistence.png)

#### 8. micro-ROS Agent Port Conflict Detection & Lifecycle Management
Hardware serial buses (such as RP2040/RP2350 USB-CDC or CP2102 UART on ESP32) are exclusive resources that can only be claimed by a single process at a time. If an existing micro-ROS agent, serial monitor, or container holds the serial port, subsequent flashing or agent launches fail.

The studio incorporates proactive lifecycle detection and 1-click conflict resolution:

![micro-ROS Agent Port Conflict Modal](images/webui_agent_port_conflict.png)

- **Proactive Port Inspection (`/api/agent/port_check`)**:
  - Automatically queries active locks on serial ports (`/dev/ttyACM*`, `/dev/ttyUSB*`) and UDP sockets (`:8888`).
  - Inspects `fuser`, `lsof`, `docker ps`, and `podman ps` both locally and across remote robot SBCs over SSH.
- **Conflict Warning Modal**:
  - Instantly displays the conflicting PID, command name, or container ID.
  - Features an explicit **Release Port & Stop Agent** action button.
- **1-Click Port Release (`/api/agent/port_release`)**:
  - Sends graceful `SIGTERM` to the conflicting process, escalating to `SIGKILL` or container stop if needed.
  - Implements a mandatory 500ms kernel serial settling delay to ensure the OS completely releases the device lock before flashing commences.
- **Self-Healing Deployment Scripts**:
  - The generated deploy scripts (`microRosAgentCmd`) embed self-healing pre-flight checks (`fuser -k -TERM`, `docker rm -f`, `podman --replace`) ensuring reliable, hands-free automation.

#### 9. Linux Rootless Docker & Podman Setup Guide
When compiling firmware or running agents inside containers, standard Docker runs as the root user. This causes bind-mounted directories (`firmware/.pio/`, generated headers) to be written with `root:root` ownership, preventing regular users from editing or deleting files without `sudo`.

The studio provides an in-app interactive **Rootless Docker Guide Modal** (`? Rootless Docker` button in header) to configure unprivileged container execution:

![Linux Rootless Docker Daemon Guide Modal](images/webui_rootless_docker_modal.png)

##### Step-by-Step Setup:
```bash
# 1. Install rootless Docker packages (Ubuntu/Debian)
sudo apt-get update && sudo apt-get install -y docker-ce-rootless-extras uidmap dbus-user-session

# 2. Run the rootless installer
dockerd-rootless-setuptool.sh install

# 3. Enable user systemd service and persistent user lingering
systemctl --user enable --now docker
sudo loginctl enable-linger $USER

# 4. Configure environment variables in ~/.bashrc
export DOCKER_HOST="unix://$XDG_RUNTIME_DIR/docker.sock"
```

##### 1-Click Automated Setup & Verification:
- **⚡ Setup Rootless Now**: Click the **"⚡ Setup Rootless Now"** button inside the studio modal (`/api/docker/setup_rootless`) to automatically configure rootless Docker (`install -f`), enable lingering, and start the user systemd daemon.
- **Auto-Installation**: If neither Docker nor Podman is present on the host, the engine automatically installs the selected engine via `/api/container/install`.
- **Status Checker**: Click **"🔍 Test Daemon"** to verify socket connectivity, subuid/subgid mapping, and non-root user permissions before running builds.

##### 🔄 Setup Resumption on Web UI Relaunch
When you reload the browser tab or restart the studio server, your entire configuration — including the selected ROS 2 distro, build engine, micro-ROS agent runtime mode, remote target host, and board parameters — is automatically resumed via `localStorage` and `config/custom/.workflow_settings.json`.

---

## 4. Option B: Python CLI Engine (Terminal & Automation)

For command-line users, headless servers, and CI/CD testing pipelines, the Python CLI tool provides identical validation and generation.

### Step 1: Create or Edit Specification (`my_robot.json`)

```json
{
  "robot_name": "scout_pico2",
  "kinematics": "DIFFERENTIAL_DRIVE",
  "mcu": "PICO2",
  "transport": "SERIAL",
  "geometry": {
    "wheel_diameter": 0.080,
    "track_width": 0.220
  },
  "motors": {
    "driver_type": "BTS7960",
    "max_rpm": 400,
    "cpr": 1440,
    "operating_voltage": 12.0,
    "max_voltage": 12.0,
    "pwm_frequency": 20000,
    "motor1_inv": false,
    "motor2_inv": true
  },
  "sensors": {
    "imu": "BNO085",
    "mag": "NONE",
    "battery_monitor": "ADC_DIVIDER",
    "sonar": true
  },
  "pins": {
    "led": 25,
    "motor1": { "pwm_r": 14, "pwm_l": 15, "en": 13 },
    "motor2": { "pwm_r": 16, "pwm_l": 17, "en": 12 },
    "encoders": { "m1_a": 2, "m1_b": 3, "m2_a": 4, "m2_b": 5 },
    "i2c": { "sda": 8, "scl": 9 },
    "battery_pin": 26,
    "sonar": { "trig": 18, "echo": 19 }
  }
}
```

---

### Step 2: Validate and Generate Code

Run `generate_config.py`:

```bash
python3 tools/robot_config_engine/generate_config.py examples/scout_pico2.json --out-dir ./output/
```

#### Output:
```text
==========================================
 Validating: scout_pico2
==========================================

✅ Hardware rule validation PASSED!

Kinematics & Performance Summary:
 - Wheel Circumference: 0.2513 m
 - Max Linear Velocity (85% headroom): 1.424 m/s (5.13 km/h)
 - Max Angular Velocity: 12.947 rad/s (741.8 deg/s)
 - Ticks Per Meter: 5729.6 ticks/m

Generated Artifacts in './output/':
 1. C++ Header: ./output/scout_pico2_config.h
 2. PlatformIO Env: ./output/platformio_section.ini
 3. URDF Description: ./output/scout_pico2_properties.urdf.xacro
```

---

### Step 3: Run Unit Test Suite & Automated Playwright Verification

The Configuration Engine and Web UI are thoroughly tested through automated suites:

1. **Python Unit Tests (`test_config_engine.py`)**:
   ```bash
   python3 -m unittest tools/robot_config_engine/test_config_engine.py
   ```
   Validates 22 unit tests in ~0.014s (kinematics bounds, silicon constraints, AST C++ header parsing, and PlatformIO environment generation).

2. **Automated Playwright Browser Suite**:
   ```bash
   python3 tools/linorobot2_console/verify_browser.py
   python3 tools/linorobot2_console/verify_pickers.py
   ```
   Validates end-to-end browser workflows (all tabs, reference presets, live pin hazard warnings, and deploy script generation).

---

## 5. Deploying Generated Artifacts to Firmware & ROS 2

Whether generated via the **Web UI** or the **CLI Tool**, follow these 4 simple steps to integrate your new robot into the firmware:

### 1. Copy C++ Configuration Header
```bash
cp scout_pico2_config.h linorobot2_hardware/config/custom/
```

### 2. Register Header in `config/config.h`
Add your robot macro to `linorobot2_hardware/config/config.h`:
```cpp
#ifdef USE_SCOUT_PICO2_CONFIG
    #include "custom/scout_pico2_config.h"
#endif
```

### 3. Add Environment to `firmware/platformio.ini`
Append the generated snippet to `linorobot2_hardware/firmware/platformio.ini`:
```ini
[env:scout_pico2]
platform = https://github.com/maxgerhardt/platform-raspberrypi.git
board = rpipico2
board_build.core = earlephilhower
board_build.filesystem_size = 0.5m
build_flags =
    -I ../config
    -D PICO
    -D USE_SCOUT_PICO2_CONFIG
```

### 4. Deploy ROS 2 URDF Properties
Copy the geometry file to your description package:
```bash
cp scout_pico2_properties.urdf.xacro linorobot2_description/urdf/robots/
```

### 5. Build and Flash Firmware
```bash
cd linorobot2_hardware/firmware
pio run -e scout_pico2 -t upload
```

---

## 6. Remote Flashing & Docker Anywhere Architecture

The Configuration Engine supports four distinct execution topologies, allowing developers to configure, compile, and deploy firmware seamlessly regardless of host environment constraints:

```mermaid
flowchart TD
    subgraph DevMachine ["💻 Development Workstation / Laptop"]
        UI["🌐 Web UI Studio / CLI<br/>(tools/robot_config_engine/)"]
        DockerBuilder["🐳 Docker Anywhere Builder<br/>(linorobot2-builder:latest)"]
        LocalPIO["⚡ Host PlatformIO<br/>(Native Toolchain)"]
        Binary["📦 Compiled Artifacts<br/>(firmware.bin / firmware.uf2)"]
    end

    subgraph RobotSBC ["🤖 Robot Computer (SBC)"]
        SSH["🔒 SSH / SCP Transport<br/>(user@robot-host)"]
        ESPTool["⚡ esptool.py<br/>(ESP32 Flashing)"]
        PicoTool["⚡ picotool<br/>(RP2040/RP2350 Flashing)"]
        Agent["🚀 micro-ROS Agent<br/>(Docker / Native)"]
    end

    subgraph Hardware ["🔌 Target Microcontroller"]
        MCU["ESP32 / RP2040 / RP2350"]
    end

    UI --> LocalPIO & DockerBuilder
    LocalPIO & DockerBuilder --> Binary
    Binary -->|Local USB| MCU
    Binary -->|SCP Transfer| SSH
    SSH --> ESPTool & PicoTool
    ESPTool & PicoTool -->|Hardware USB| MCU
    Agent <-->|micro-ROS Topics| MCU

    classDef devStyle fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff;
    classDef sbcStyle fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5;
    classDef hwStyle fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff;
    class DevMachine,UI,DockerBuilder,LocalPIO,Binary devStyle;
    class RobotSBC,SSH,ESPTool,PicoTool,Agent sbcStyle;
    class Hardware,MCU hwStyle;
```

### 1. Remote SSH Flashing (`esptool` / `picotool`)
When the microcontroller is physically connected to a remote robot SBC (`user@robot-host`), remote flashing compiles firmware on the fast developer workstation and flashes over the network:
- **Zero Toolchain Overhead on Robot SBC**: The robot computer does **not** need PlatformIO, CMake, Python virtual environments, or GCC toolchains installed.
- **Fast Local Compilation**: Multi-core workstations compile in seconds, avoiding slow compilation passes on ARM single-board computers (Raspberry Pi, Jetson).
- **Microcontroller-Specific Flashing Protocols**:
  - **ESP32 / ESP32-S2 / ESP32-S3**: Flashes application, partition table, and bootloader via remote `esptool.py`. If `esptool` is missing on the remote host, an automatic Docker `python:3.11-slim` runner transparently executes the flash.
  - **RP2040 / RP2350 (Pico / Pico 2)**: Issues a 1200-baud touch on the serial port to trigger a clean reset into USB BOOTSEL mode, then executes remote `picotool load -f` (syncing the standalone `picotool` binary automatically if absent on the remote SBC).

### 2. Docker Anywhere Builder (`linorobot2-builder:latest`)
To avoid host toolchain version mismatches, missing Python packages, or CMake version conflicts (e.g. on immutable OS like Fedora Silverblue / Bluefin or locked-down CI machines):
- **Standardized Container**: Runs builds inside `linorobot2-builder:latest` (or `python:3.11-slim` with PlatformIO Core, CMake, and micro-ROS IDL tools pre-configured).
- **Device Passthrough**: Bind mounts local devices (`--device=/dev/ttyUSB0` or `--device=/dev/ttyACM0`) for direct local flashing.
- **Zero Host Mutation**: Keeps the host operating system 100% clean.
- **Combined Workflow**: Can build inside Docker Anywhere locally and stream the resulting binary to a Remote Robot SBC over SSH!

### 3. Configurable Container Registry & Cluster Acceleration

![Container Registry Configuration](images/webui_container_registry_config.png)

Both the firmware builder image (`linorobot2-builder:latest`) and the runtime micro-ROS agent image (`microros/micro-ros-agent:<distro>`) can be retrieved from multiple container registry sources. The registry mode is user-configurable from both the **Header Workflow Stack** (`📦 Registry:`) and **Tab 5 (Target & Deployment Host)**:

| Mode | Option Label | Description & Network Flow |
| :--- | :--- | :--- |
| **`auto`** | `Auto (Cluster / Hub)` | **Default intelligent mode**: Probes the LAN registry host you configured (`https://<your-registry>/v2/`). If reachable, images are pulled at LAN speeds (~50+ MB/s) without consuming external bandwidth or Docker Hub rate limits. If the host is unreachable — or you left it empty — it falls back seamlessly to upstream Docker Hub and local container building. |
| **`cluster`** | `Cluster / LAN registry` | **Forces the LAN pull**: Reveals a `host:port` field and pulls only from that registry, with no Docker Hub fallback probe. Use it when you run a registry on your own network. |
| **`dockerhub`** | `Docker Hub (Direct)` | **Upstream direct**: Bypasses cluster probes completely and pulls images straight from Docker Hub (`docker.io`). Builds `linorobot2-builder:latest` locally from `tools/robot_config_engine/docker/Dockerfile.builder`. |
| **`custom`** | `Custom Registry...` | **Custom endpoint**: Dynamically opens an editable `host:port` input (e.g. `myregistry.local:5000`, `ghcr.io`, or `192.168.1.50:5000`) for private on-prem or corporate registries. |

> [!TIP]
> **Zero SSL configuration**:
> If your registry host is fronted by a proxy that provisions real TLS certificates — for example Tailscale Serve with ACME DNS-01 Let's Encrypt, or any reverse proxy with a valid certificate — Docker and Podman clients validate it natively, with no `--insecure-registry` flag and no custom CA to install on every SBC.

### 4. 4-Mode Execution Taxonomy

| Mode | Build Location | Flash Target | Network / Transport |
| :--- | :--- | :--- | :--- |
| **Mode 1: Local Native** | Local host PlatformIO | Local USB port | Direct `/dev/tty*` |
| **Mode 2: Local Docker** | Local Docker builder | Local USB port | Passthrough container |
| **Mode 3: Remote Native** | Local host PlatformIO | Remote robot SBC | SSH + `scp` + `esptool`/`picotool` |
| **Mode 4: Remote Docker** | Local Docker builder | Remote robot SBC | Docker build + SSH transfer |

---

## 7. Specification Generator Template (Natural Language to Robot Spec)

You can use this template to structure your hardware parts list into a validated JSON specification or paste it directly into the Web UI:

```text
You are a Linorobot2 hardware configuration assistant. Generate a valid JSON specification matching the schema for the following robot:

Robot Description:
- Name: scout_pico2
- Microcontroller: Raspberry Pi Pico 2 (RP2350)
- Kinematics: 2WD Differential Drive
- Wheel Diameter: 80 mm, Track Width: 220 mm
- Motors: 12V 400 RPM DC motors with 1440 CPR quadrature encoders
- Driver: BTS7960 (2 output pins — dual PWM, no enable; the firmware reads `MOTORx_PWM` as an unused placeholder and `MOTORx_IN_A` / `MOTORx_IN_B` as the two half-bridge PWM inputs)
- Pins:
  * Motor 1 (Left): PWM(n/c), IN_A GP15, IN_B GP13
  * Motor 2 (Right): PWM(n/c), IN_A GP17, IN_B GP12
  * Encoders: Left GP2/GP3, Right GP4/GP5
  * I2C: SDA GP8, SCL GP9
  * IMU: BNO085
  * Battery: ADC divider on GP26
  * Sonar: Trig GP18, Echo GP19
  * LED: GP25

Output ONLY the JSON object.
```

---

## 8. Hardware Safety Rules Reference Table

| Check Type | Severity | Target MCU | Rule Description |
| :--- | :---: | :---: | :--- |
| **Duplicate Pin** | `ERROR` | All | Fails if any single GPIO pin is allocated to multiple functions. |
| **Input-Only Pin** | `ERROR` | ESP32 | Fails if GPIO 34, 35, 36, 39 are assigned as PWM or direction outputs. |
| **Flash SPI Pin** | `ERROR` | ESP32 | Fails if internal flash memory pins GPIO 6–11 are used. |
| **ADC Pin Bounds** | `ERROR` | RP2040/RP2350 | Fails if battery monitor is assigned to pins other than GP26, GP27, GP28, GP29. |
| **Strapping Pin** | `WARNING` | ESP32 | Flagged if GPIO 0, 2, 12, 14, 15 are used for encoders (risk of boot failure). |
| **S3 Strapping Pin**| `WARNING` | ESP32-S3 | Flagged if GPIO 0, 3, 45, 46 are used for encoders. |
| **PID Headroom** | `INFO` | All | Calculates max speed with 85% rated RPM margin (`MAX_RPM_RATIO = 0.85`). |

---

## 9. Navigation

* [[← Back to Linorobot2 Wiki Home|Home]]
* [[Recommended MCU|Home#recommended-mcu-for-beginners--pico2-pico]]
* [[Motor Drivers|Home#motor-driver-configuration--use_bts7960_motor_driver---recommended]]
* [[Supported Sensors|Home#supported-sensors]]
* [[I/O Pin Assignments|Home#io-pins-assignment]]
* [[Troubleshooting Guide|Home#troubleshooting-guide]]
