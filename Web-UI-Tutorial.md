# 🚀 Web UI User Guide & Tutorial

The **Linorobot2 Robot Configuration Engine** includes an interactive, browser-based graphical configuration studio that automates hardware rule validation, pin resolution, and 1-click firmware deployment.

---

## ⚡ Quick Start (Recommended Workflow)

> [!TIP]
> **Building a robot? Start here.** The fastest, most reliable way to bring a board up
> is **one click**, then refine **one subsystem at a time** as you wire it. You never
> have to fill in a whole config before flashing.

### A. First run — nothing wired yet (1 click)

1. **Launch the studio on the Ubuntu robot PC** — `python3 server.py 8000` in
   `tools/robot_config_engine/web` — then open **`http://<robot-ip>:8000`** from your
   laptop's browser (Windows/Mac/Linux). The robot does the compiling and flashing; the
   laptop just drives the UI. (Working on the robot directly? Use `http://localhost:8000`.)
   See [§1 Launching the Web UI](#1-launching-the-web-ui) for details.
2. **Plug the board in.** The studio identifies the chip from its USB VID:PID and loads the
   **Bare Module** default: every pin `-1` (nothing driven), `USE_FAKE_IMU` / `USE_FAKE_MAG`,
   no battery, no sonar — a deterministic 50 Hz loop with zero I2C hang.
   *Waveshare General Driver board?* Pick **Load board config → `gendrv`** instead — that
   board has a fixed, known pinout.
3. **Tab 5 → 🚀 Run Full Deploy.** The hero card at the top of the tab compiles the
   firmware, flashes the MCU, starts `micro_ros_agent`, and lists the live graph:

   ```
   /cmd_vel   /odom/unfiltered   /imu/data   /battery
   ```
   *(the IMU topic is `/imu/data` on a bare board; it becomes `/imu/data_raw` + `/imu/mag` once you add a magnetometer.)*

![Start here — pick a preset or import a board config](images/webui_start_here.png)

![Tab 5 → Run Full Deploy](images/webui_run_full_deploy.png)

```mermaid
flowchart LR
    Plug["Plug board<br/>(USB / BOOTSEL)"]
    Open["Open Web UI<br/>localhost:8000"]
    Deploy["Tab 5<br/>Run Full Deploy"]
    Topics["Live ROS 2 topics<br/>/cmd_vel /odom /imu"]
    Plug ==> Open ==> Deploy ==> Topics
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:3px,color:#ffffff,font-size:15px,font-weight:bold;
    class Plug,Open,Deploy,Topics s;
```

### B. Fine-tune step by step — as you build the hardware

Wire **one** part, set **only that part's fields**, click **Run Full Deploy** again,
and verify before moving on. Each step is independent and re-runnable.

| You just wired… | Set (tab) | Re-deploy, then verify |
|---|---|---|
| **Motor driver + motors** | Driver type (Tab 2) · motor pins (Tab 4) | `test_motors` — motors spin the commanded direction |
| **Wheel encoders** | CPR (Tab 2) · encoder pins (Tab 4) · invert flags (Tab 4) | `test_motors` — counts rise the right way; `/odom/unfiltered` moves |
| **IMU / magnetometer** | Sensor model (Tab 3) · **I2C SDA/SCL pins** (Tab 4) | `test_sensors` (I2C scan) · `/imu/data` (or `/imu/data_raw` + `/imu/mag` with a mag) publishes |
| **Battery monitor** | ADC divider *or* INA219 (Tab 3) · battery pin (Tab 4) | `/battery` shows a sane voltage; `test_acc` for the ADC sweep |
| **Sonar** | Enable (Tab 3) · TRIG/ECHO pins (Tab 4) | `/sonar` range updates |
| **LiDAR over WiFi** | Enable + host IP/port/UART (Tab 1) · RX pin (Tab 4) | frames arrive on the host UDP port |
| **Going wireless (OTA + Syslog)** | Tab 1 → *Enable Background WiFi*, SSID/password, Syslog IP/port | deploy **once over USB**; afterwards tick *Flash over WiFi (OTA)* on Tab 5 §5 and flash wirelessly |

> [!NOTE]
> **Only set what you have wired.** A field left at `-1` / disabled generates no code for
> that pin, so a half-built robot still flashes and runs. The generated
> `config/custom/<robot>_config.h` is the single source of truth — re-importing it
> reproduces every setting exactly.

The rest of this page is the full reference for every tab and control.

---

## 1. Launching the Web UI

The built-in zero-dependency Python runner goes **on the machine the microcontroller is
connected to** — that machine compiles the firmware, flashes it, and runs
`micro_ros_agent`, so it must be **Linux**.

**Typical setup:** an **Ubuntu robot PC** (Raspberry Pi 4/5, Jetson, mini-PC) plus a
**Windows / macOS / Linux laptop** that only runs a browser.

1. On the **Ubuntu robot PC**, with the microcontroller plugged in:
   ```bash
   cd tools/robot_config_engine/web && python3 server.py 8000
   ```
2. On your **laptop**, open
   **`http://<robot-ip>:8000/?tab=tab-automation&artifact=tab-code-deploy`**
   (find `<robot-ip>` with `hostname -I` on the robot; or use `http://localhost:8000`
   if you are working directly on the robot PC).

| Where `server.py` runs | Open in browser | When |
|---|---|---|
| **Ubuntu robot PC** (Raspberry Pi 4/5, Jetson, mini-PC) | `http://<robot-ip>:8000` from a Windows/Mac/Linux laptop | **most builds** — the robot compiles, flashes and runs the agent; the laptop just drives the UI |
| Your laptop | `http://localhost:8000` | MCU plugged into the laptop, or you only want to generate config files |

Robot PCs are slower than a laptop, so the first build takes 2–4 min (then it is cached);
driving the UI from a laptop browser keeps it responsive meanwhile. You can also draft the
config on a laptop, **Export spec JSON**, and **Import** it on the robot for the deploy.

> [!NOTE]
> **Raspberry Pi 4 / 5 (4 GB)** runs the studio fine — `server.py` is stdlib Python (~30 MB),
> and you view it from a laptop browser. The cost is the **first** firmware build: the
> engine compiles `libmicroros` (and, once, the micro-ROS agent workspace) from source —
> a few minutes on a Pi. On hosts with **< 6 GB RAM the deploy script auto-caps builds at
> 2 parallel jobs** to avoid running out of memory; later builds are incremental and quick.
> 8 GB and NVMe are more comfortable but not required. Leave ~4 GB free disk for ROS +
> toolchains + build caches.

---

## 2. Interface Overview

![Linorobot2 Web UI Main Dashboard](images/webui_overview.png)

The interface is structured into three main visual workspaces:
1. **Configurator Workspace (Left Panel)**: 5 sequential tabs guiding you from mechanical geometry to 1-click deployment.
2. **Live Physics & Safety Inspector HUD (Top-Right Panel)**: Real-time telemetry displaying calculated linear/angular velocities, odometry resolution (ticks/meter), and instant electrical safety checks.
3. **Artifact Code Previews (Bottom-Right Panel)**: Live-updating code generators for C++ config headers, PlatformIO environments, URDF xacros, physical wiring charts, deploy scripts, and spec JSON.

---

## 3. Step-by-Step Walkthrough

### Step 1: Load a Hardware Preset or Existing Configuration Header
You can initialize your robot build using two methods:
1. **Load a Hardware Preset** (dropdown at the top of the studio):
   * **🧩 Bare Module** (`bare`) — **the default the studio opens on, and what board auto-detect loads.** Every pin is `-1` (no connection), `USE_FAKE_IMU` / `USE_FAKE_MAG`, no battery/sonar. Flash it as-is to confirm the board + agent, then add peripherals one at a time (see *Quick Start → B* above).
   * **Waveshare General Driver** (`waveshare_gendrv`) — **the only preset with a real, fixed pinout:** GENDRV (ESP32), **BTS7960**, onboard **QMI8658** IMU + **AK09918** magnetometer + **INA219** monitor, I2C on GPIO 32/33, 1.5 Mbaud, dual-core, `LED_PIN -1`.
   * **Pico 2 · Differential / Mecanum / Skid** (`pico2_diff` / `pico2_mecanum` / `pico2_skid`) and the `scout_*` / `mech_*` / `crawler_*` entries are **kinematics + chassis templates** — driver, geometry and sensor picks are filled in, but their pins start at `-1` (a DIY build has no committed pinout). Set your pins on Tab 4.

2. **Import an Existing Board Configuration (`Load board config`)**:
   * Click **Load board config** in the top header. The list is populated from `firmware/platformio.ini` and each entry is named by its **`[env:…]`** (e.g. `gendrv`, `gendrv_wifi`, `esp32s3`, `pico2`, `vattenkar`), with the MCU family taken from that env's `platform =` / `board =` lines.
   * Pick an env and click **Load Config**. The matching `config/custom/<…>_config.h` is parsed and every form control is populated. Round-trip is lossless — regenerating the header reproduces `BOARD_INIT`, the covariance/telemetry macros, `SYSLOG_*` / `LIDAR_*` / `AGENT_IP`, etc.
   * Or click **Import .h / JSON** to upload any custom C++ configuration header.
   * Or click **Import .h / JSON** to upload any custom C++ configuration header.
   * The Web UI automatically parses all macros and populates all form controls (kinematics, motor drivers, sensor choices, pins, and telemetry settings).
   * **Modify settings interactively**: e.g., if you started with `USE_FAKE_IMU` and `USE_FAKE_MAG`, switch in Tab 3 to physical sensors like `QMI8658` + `AK09918`, configure Sonar pins (`TRIG 19`/`ECHO 18`), or enable FreeRTOS Dual-Core.
   * Click **Merge & Diff** to review changes, then click **Save to Firmware** to update `config/custom/<name>_config.h`.

---

### Step 2: Configure Base & Microcontroller (Tab 1)
1. **Robot Name**: Lowercase identifier (e.g. `scout_pico2`, `rover_bot`). Prefixes all generated artifacts.
2. **Kinematics Base Type**:
   - **2WD Differential Drive**: 2 driving wheels + passive casters.
   - **4WD Skid Steer**: 4 fixed wheels turning via differential wheel slip.
   - **4WD Mecanum Drive**: 4 omnidirectional Mecanum roller wheels.
3. **Microcontroller Unit (MCU)**:
   - `PICO2` (RP2350) / `PICO2W` (RP2350 + CYW43439 Wi-Fi) — High performance with native USB CDC (`/dev/ttyACM0`).
   - `PICO` (RP2040) / `PICOW` (RP2040 + CYW43439 Wi-Fi) — Dual-core ARM Cortex-M0+ with PIO quadrature encoders.
   - `ESP32` — Standard dual-core with WiFi / Bluetooth.
   - `ESP32S3` — SuperMini with native USB CDC.
   - `GENDRV` — Waveshare ESP32 Robot Driver Board.
4. **micro-ROS Transport**:
   - `SERIAL`: High-speed USB CDC Serial connected directly to onboard SBC (Raspberry Pi / Jetson).
   - `WIFI_UDP`: Standalone wireless micro-ROS connection via UDP.
5. **Background Wi-Fi (OTA & Syslog)** — Tab 1 (Base & MCU), in the network settings:
   - With `SERIAL` transport, tick **Enable Background WiFi** to keep USB micro-ROS running while adding wireless ArduinoOTA flashing and UDP Syslog.
   - **Syslog Server IP / Port** — the IP defaults to this host's LAN address; clicking **Launch Syslog Server** sets it (and the bound port, which falls back 514 → 5140 without root) so the generated `SYSLOG_SERVER` / `SYSLOG_PORT` match the running receiver.
   - **LiDAR over WiFi UDP** — enable + server IP (defaults to host) + port + UART number; the LiDAR serial **RX pin** is set on the Pinout tab (Tab 4).
   - **Arduino OTA** — device IP (auto-filled from the last syslog client), mDNS hostname (mirrors the robot name), optional password. The **"Flash over WiFi (OTA)"** toggle that actually switches uploads to `espota` lives on **Tab 5 → "5. Standalone Diagnostics & Direct Microcontroller Uploads"**, next to the flash buttons.
6. **Hardware Task Watchdog (WDT)**:
   - Check **Enable Hardware Task Watchdog (WDT)** to safeguard unattended operations.
   - Configurable timeout from 1 to 300 seconds (default: 60s). Automatically reboots the MCU if the main loop hangs or micro-ROS locks up.

---

### Step 3: Set Chassis Geometry, Motors & Dynamics (Tab 2)

![Chassis Geometry, Kinematics & Motor Driver Configuration](images/webui_drive_tab.png)

1. **Wheel Diameter**: Diameter in meters (e.g. $0.080\text{ m} = 80\text{ mm}$).
2. **Track Width**: Center-to-center lateral distance between left and right wheels in meters.
3. **Wheelbase** *(4WD/Mecanum only)*: Center-to-center longitudinal distance between front and rear axles.
4. **Robot Total Weight *(Optional)***: Total vehicle mass in kilograms (e.g. $3.5\text{ kg}$). Used to compute vehicle inertia, maximum acceleration ($a_{max}$), and total forward thrust in the live HUD.
5. **Motor Driver Type** — framed by *wiring*, not by chip. The firmware always reads three macros per motor (`MOTORx_PWM`, `MOTORx_IN_A`, `MOTORx_IN_B`); each driver just uses them differently:
   - **2 output pins — dual PWM, no enable — Recommended (saves I/O)**: `MOTORx_PWM` is an unused placeholder, `IN_A` / `IN_B` are the two half-bridge PWM inputs. Covers BTS7960, DRV8833, and TB6612 / L298N driven PWM-only. This is the studio default.
   - **3 output pins — 2 direction + 1 enable/PWM**: `PWM` = speed, `IN_A` / `IN_B` = direction. L298N or TB6612 with its STBY/enable pin wired, VNH5019.
   - **2 output pins — PWM + single direction** (Cytron MD10C): `PWM` + `IN_A` (as `DIR`).
   - **1 output pin — RC / ESC servo PWM** for brushless ESCs.
6. **Motor Max RPM & CPR**: Rated motor RPM and encoder Counts Per Revolution ($11\text{ PPR} \times 4 \times 30 = 1320\text{ CPR}$).
7. **Motor Rated Torque & Voltage *(Optional)***: Rated or stall torque per motor (e.g. $1.5\text{ kg}\cdot\text{cm} = 0.147\text{ N}\cdot\text{m}$) and nominal motor operating voltage ($12.0\text{V}$).
8. **Direction Inversion**: the per-motor **Invert** checkboxes now live on the **Pinout tab (Tab 4)** as a column of the motor-pin table, next to the encoder-invert column.

---

### Step 4: Configure Sensors & Peripherals (Tab 3)

![IMU, Magnetometer, Battery & Sonar Sensor Settings](images/webui_sensors_tab.png)

1. **IMU**: Select 6-DOF or 9-DOF motion sensor (`BNO085`, `MPU6050`, `QMI8658`, `MPU9250`).
2. **Magnetometer**: Select digital compass (`QMC5883L`, `AK09918`, `HMC5883L`) or `Fake Magnetometer`.
3. **Battery Monitoring & Configurable Voltage Divider**:
   - `ADC Resistor Voltage Divider`: Automatically generates configurable $R_1$ (Upper) and $R_2$ (Lower) resistors, $1000\text{pF}$ filter capacitor, and dynamic voltage calculations.
   - **Configurable $R_1$ & $R_2$ Values**: Set custom upper resistor (e.g. $30\text{k}\Omega$, $33\text{k}\Omega$) and lower resistor (e.g. $7.5\text{k}\Omega$, $10\text{k}\Omega$) with live ratio computation ($K = \frac{R_2}{R_1 + R_2}$).
   - **$1000\text{pF}$ Filter Capacitor**: Adds parallel capacitor across the ADC pin to GND for high-frequency PWM noise suppression.
   - **⚡ 3.0V ADC Safety Limit Warning**: Real-time validation checks that max ADC voltage at full charge ($V_{ADC\_MAX} = V_{BAT\_MAX} \times \frac{R_2}{R_1 + R_2}$) **must NOT exceed $3.0\text{V}$** to protect the ESP32 ADC from saturation and non-linear distortion.
   - `INA219`: High-side I2C voltage and current monitor.
   - **Battery Rated Capacity ($Ah$)**: Configures nominal capacity (e.g. $2.2\text{ Ah}$) to populate remaining battery capacity in `sensor_msgs/msg/BatteryState` on the `/battery` ROS topic.
   - **Nominal & Cutoff Voltages ($V$)**: Configures Nominal ($11.1\text{V}$ for 3S LiPo), Min ($9.0\text{V}$ for 0% charge), and Max ($12.6\text{V}$ for 100% charge) thresholds.
   - **Voltage Drop Alert (DIP Ratio)**: Threshold ratio ($0.98$) to detect transient voltage sags under sudden motor acceleration loads.
4. **Ultrasonic Range Sensor**: Publishes `sensor_msgs/msg/Range` on `/sonar` via HC-SR04 trigger (`GPIO 5`) and echo (`GPIO 15`) pins.

#### 🔋 Interactive ADC Calibration Studio & LUT Visualizer
When configuring an ESP32 with ADC voltage divider monitoring, the Web UI Studio features an integrated ADC calibration and compensation visualizer:
* **Real-time Dual-Trace Canvas**: Visually contrasts the uncalibrated raw SAR ADC response against the inverted compensation curve.
* **Hover Crosshair & HUD**: Inspect exact input voltage, raw ADC counts, calibrated counts, and correction offset $\Delta$.
* **1-Click Config Merge**: Clicking **Merge ADC_LUT into Config** automatically populates `#define USE_ADC_LUT` and the 4096-element calibration array into your custom header (`config.h`).
* *For complete details on hardware calibration wiring and mathematical modeling, see the [[🔋 ADC Calibration & LUT Guide|ADC-Calibration-Tutorial]].*

---

### Step 5: Allocate MCU Pins with Smart Auto-Assign (Tab 4)

![Microcontroller Pin Allocation & Smart Auto-Assign Matrix](images/webui_pinout_matrix.png)

The Pinout tab holds the **motor-pin table** (with per-motor **Invert** checkboxes), the **encoder-pin table** (with encoder-invert), and the **I2C Bus & Sensor Pins** group — I2C SDA/SCL, battery ADC pin, sonar trigger/echo, and the **LiDAR Serial RX pin**. A **negative pin value means "not connected"** and is skipped by the conflict checker, so several unused slots can all be `-1`.

Click the **⚡ Smart Auto-Assign** button to instantly generate a verified, conflict-free pin layout customized to your selected MCU:
- Allocates hardware timer channels for motor PWM.
- Places encoder lines on hardware interrupt GPIOs (or hardware PIO blocks on Pico/Pico 2).
- Connects I2C SDA/SCL to the primary hardware bus (`GP0/GP1` on Pico series).
- Reserves analog pins exclusively for battery monitoring (`GP26-GP28` on Pico series, `GPIO 33` on ESP32).
- Allocates ultrasonic sonar trigger (`GPIO 5`) and echo (`GPIO 15`) pins.
- Avoids internal wireless pins (`GP23, GP24, GP25, GP29`) on Pico W & Pico 2 W.
- Avoids ESP32 boot strapping pins (`GPIO 0, 2, 12, 15`) and internal SPI Flash (`GPIO 6-11`).

---

### Step 6: Automation Hub & 1-Click Hero Deployment (Tab 5)

![Tab 5 Hero Deploy Card & Live Telemetry](images/webui_hero_deploy_tab5.png)

The **Automation Hub** provides instant, zero-friction 1-click deployment positioned prominently at the top of Tab 5:

1. **🚀 1-Click Full Deploy Hero Action (Top of Tab 5)**:
   - Immediately accessible without scrolling.
   - **Target Binary Selector**: Switch between `firmware` (main micro-ROS motor controller), `test_sensors`, `test_motors`, `test_acc`, `adc_calibrate`, or `bno085_cal`.
   - **Interactive USB Port & BOOTSEL Badges**: Click any detected USB device badge (e.g. `⚡ /dev/ttyACM0 [2e8a:000a] Pico`, `⚡📦 BOOTSEL`) to auto-select the port and target microcontroller.
   - Click **`🚀 Run Full Deploy`** to execute the complete automated 9-phase lifecycle: merge headers, build firmware, release serial ports, flash the MCU, launch `micro_ros_agent`, and discover active ROS 2 topics.

![The Run Full Deploy button and live terminal on Tab 5](images/webui_run_full_deploy.png)

2. **⚡ Bare Module default (Zero-Hang / 50 Hz)**:
   - The studio opens on the **`bare`** preset — every pin `-1`, `USE_FAKE_IMU` / `USE_FAKE_MAG`, no battery/sonar — and board auto-detect re-loads it for a freshly plugged module.
   - Nothing is driven, no I2C bus is touched, so any bare board boots straight to a deterministic **50 Hz** loop. Add real pins/sensors on Tabs 2–4 as you wire them.

3. **🔌 Hardware USB Auto-Guessing Engine**:
   - Inspects Linux sysfs USB Vendor/Product IDs (`VID:PID`) in real time:
     - `2e8a:000f` / `2e8a:0005`: **Pico 2 (RP2350)**
     - `2e8a:0003` / `2e8a:000a`: **Pico (RP2040)**
     - `303a:1001` / `303a:1002`: **ESP32-S3 (Native USB CDC)**
     - `10c4:ea60` / `1a86:7523`: **ESP32 / GenDrv**
   - Automatically pre-selects the matching target MCU, port, and high-speed baud rate (`921600` / `1500000`).

4. **📦 Raspberry Pi RP2 BOOTSEL ROM Bootloader Auto-Discovery**:
   - Automatically detects brand-new or reset Pico / Pico 2 boards in **BOOTSEL** mode (`2e8a:0003` / `2e8a:000f`) even before a CDC serial port (`/dev/ttyACM*`) exists!
   - Renders the animated badge: `⚡📦 BOOTSEL [2e8a:0003] Raspberry Pi Pico (RP2040) [BOOTSEL Mode]`.
   - Flashes directly using `picotool` over raw USB, waits for reboot, and connects `micro_ros_agent` to the newly enumerated `/dev/ttyACM0` port.

5. **📡 Phase 9 micro-ROS Agent Auto-Launch & Live Topic Discovery**:
   - Automatically launches `micro_ros_agent serial --dev <port> -b <baud>` in the background.
   - Performs XRCE-DDS connection handshake with the microcontroller.
   - Executes `ros2 node list` and `ros2 topic list -t`, streaming active topics (`/cmd_vel`, `/odom/unfiltered`, `/imu/data` — `/imu/data_raw` + `/imu/mag` with a magnetometer —, `/battery`) directly to the Web UI terminal.

6. **Client OS Auto-Detection & Advanced Settings**:

1. **Client OS Auto-Detection**:
   - Automatically detects your client OS (Ubuntu 24.04/26.04/22.04, Debian, Fedora, Arch, macOS, WSL2) and CPU architecture (`x86_64` / `arm64`).
2. **Toolchain & Permissions Installer**:
   - Click **`▶️ Run Command`** to automatically install PlatformIO Core, configure USB `99-platformio-udev.rules`, and add user permissions to `dialout`/`plugdev`.
3. **ROS 2 Distribution Selector & Setup**:
   - Select your ROS 2 distro (**Jazzy**, **Lyrical**, **Rolling**, **Humble**, or **Standalone**).
   - Click **`▶️ Run Command`** to source underlays and compile the host `micro_ros_agent` workspace.
4. **Automated Header Merging & Git Commit**:
   - Click **`▶️ Run Merge & Commit`** to automatically write `config/custom/<robot>_config.h`, register in `config/config.h`, append `[env:<robot>]` to `firmware/platformio.ini`, generate the URDF xacro, and commit to an isolated Git branch (e.g. `config/<robot>`).
   - *Note*: Both `test_motors` and `test_sensors` automatically inherit the configuration from `firmware/platformio.ini` via `extra_configs`.
5. **🚀 Direct 1-Click Microcontroller Uploads & Compilation Hub**:
   - **Direct 1-Click Upload Buttons**: Instantly flash any diagnostics or robot firmware directly from the browser:
     - 🧭 **`Upload test_sensors`**: Compiles and flashes I2C scanner & real-time telemetry readout.
     - ⚙️ **`Upload test_motors`**: Compiles and flashes sequential motor & CPR tester.
     - 📈 **`Upload test_acc`**: Compiles and flashes dynamic acceleration profiler.
     - 🔋 **`Upload adc_calibrate`**: Compiles and flashes ESP32 hardware DAC ADC calibration & linearization sweep.
     - 🏎️ **`Upload firmware`**: Compiles and flashes main micro-ROS robot motor controller.
   - Click **`🔨 Run Build`** to compile without flashing, or **`🚀 Run Full Deploy`** to execute the complete end-to-end deployment lifecycle.
6. **Live Interactive Terminal Console**:
   - Displays real-time streaming `stdout` and `stderr` from all command executions with color highlights, timestamps, and process abort control (**`⏹️ Stop Process`**).
7. **Browser Web Serial Console**:
   - Direct in-browser serial monitor at **`921600`** baud to view live odometry, IMU, sonar, and battery packets over USB CDC / UART.
8. **Tab 5 section order** (headings run 1–9): **1** Robot Host OS & Workspace · **2** Toolchain & Permissions Installer · **3** ROS 2 Distribution Setup · **4** Merge Headers & Git Commit · **5** Standalone Diagnostics & Direct Microcontroller Uploads (with the *Flash over WiFi (OTA)* checkbox) · **6** ESP32 ADC Calibration Studio & LUT Linearizer · **7** micro-ROS Agent Host Bridge · **8** Live ROS 2 Topic Monitor & Frequency (Hz) Table · **9** Live Interactive Terminal & Robot SBC Console.

9. **Progress indicator**: every long action (build, flash, Full Deploy, i2c-detect, ADC calibrate, ROS install, agent start) shows a pill in the console toolbar with the task name, an elapsed timer, and a coarse live phase scraped from the output (*installing packages*, *compiling firmware*, *linking*, *flashing MCU*, *starting micro-ROS agent*, *step N/9*, …).

---

## 4. Hardware Diagnostic Utilities

Before launching full ROS 2 navigation stacks, verify your wiring and sensors with the two standalone test utilities:

### 1. `test_motors` (Motor & Encoder Diagnostics)
```bash
cd test_motors
export ROS_DISTRO=jazzy
pio run -e <your_board> -t upload --upload-port /dev/ttyACM0
```
- Sequences each motor individually: runs Motor 1 forward for 8s, then reverse, then moves to Motor 2, Motor 3, Motor 4.
- Prints real-time RPM, direction, stopping distance, and calculated linear velocity to the serial console (115200 baud).

### 2. `test_sensors` (Sensor Diagnostics & I2C Scanner)
```bash
cd test_sensors
export ROS_DISTRO=jazzy
pio run -e <your_board> -t upload --upload-port /dev/ttyACM0
```
- Scans I2C addresses `0x03` to `0x77`, displaying all discovered sensors.
- Runs a 50Hz sensor polling loop with 1Hz throttled logging (preventing BNO085 state-machine starvation) and converts orientation quaternions into Roll, Pitch, and Yaw degrees.
- Streams real-time 6-DOF/9-DOF orientation, acceleration, magnetic field vectors, analog battery voltage, and sonar distance.

### 3. `test_acc` (Dynamic Acceleration Profiler)
```bash
cd test_acc
export ROS_DISTRO=jazzy
pio run -e <your_board> -t upload --upload-port /dev/ttyACM0
```
- Measures velocity and acceleration curves under dynamic PWM ramp tests.
- Computes discrete derivatives ($\Delta v / \Delta t$) into circular kinematic buffers to verify maximum robot linear acceleration.

---

## 6. Exporting & Deploying Generated Code

### Artifact Preview Tabs
1. **`C++ Header`**: Complete C++ configuration (`<robot_name>_config.h`) ready for `config/custom/`.
2. **`PlatformIO`**: Ready-to-use build environment block for `firmware/platformio.ini`.
3. **`ROS 2 URDF`**: Precise geometry xacro properties file for ROS 2 robot state publisher and Nav2 footprint.
4. **`Wiring Chart`**: Formatted markdown table mapping each physical wire from your MCU to the motor driver, encoder, IMU, and battery divider.
5. **`Deploy Script`**: Complete, self-contained `deploy_robot.sh` bash script.
6. **`Spec JSON`**: Portable JSON specification.

### One-Click Actions
- **📋 Copy**: Copies the active artifact code to your clipboard with a confirmation toast.
- **💾 Download**: Downloads the active file (`.h`, `.ini`, `.xacro`, `.md`, `.sh`, `.json`).
- **📥 Export Spec**: Exports the full specification as `<robot_name>_spec.json`.
- **📤 Import JSON**: Drag or select any existing `spec.json` to reload and resume editing.

---

## 7. Advanced: Automated CLI & Headless Pipeline

For headless servers and CI/CD pipelines:
* **Command-Line Validator & Generator**:
  ```bash
  python3 tools/robot_config_engine/generate_config.py tools/robot_config_engine/examples/scout_pico2.json --merge --commit
  ```

For complete CLI documentation, schema specifications, and hardware templates, see the [[CLI Configuration Engine Reference|Robot-Config-Engine-Tutorial]].

---

## 8. Navigation

* [[← Back to Linorobot2 Wiki Home|Home]]
* [[Recommended MCU (Pico 2)|Home#recommended-mcu-for-beginners--pico2-pico]]
* [[Motor Drivers (L298N / TB6612)|Home#motor-driver-configuration--use_generic_2_in_motor_driver-l298n--tb6612---recommended-for-beginners]]
* [[Supported Sensors|Home#supported-sensors]]
* [[Hardware Diagnostic Tools|Home#hardware-diagnostic-utilities-test_motors--test_sensors]]
* [[Troubleshooting Guide|Home#troubleshooting-guide]]
* [[CLI Engine Reference|Robot-Config-Engine-Tutorial]]


### ⚡ 1-Click AI I2C Sensor Auto-Detection (Sensors tab)

![AI I2C Sensor Auto-Detection](images/41_gendrv_i2c_auto_detected.png)

The Web UI Studio features an AI-maintained hardware scanner (`i2c_detect/`) that automatically identifies plugged I2C sensors and selects corresponding drivers:
1. Navigate to the **Sensors tab**.
2. Click the **`⚡ Auto-Detect Sensors`** button.
3. The Web UI compiles and flashes `i2c_detect` to the connected board, queries hardware `WHO_AM_I` registers, and receives the structured `[I2C_JSON]` stream. It builds with `PLATFORMIO_BUILD_FLAGS="-D I2C_SDA_OVERRIDE=<sda> -D I2C_SCL_OVERRIDE=<scl>"` taken straight from the **Pinout tab**, so the scan uses the pins you configured (not whatever the tracked board header defines); the firmware also prints the pins it actually scanned. A progress pill shows *"scanning I2C bus"* while it runs.
4. Matching drivers for IMU (e.g. `QMI8658`), Magnetometer (e.g. `AK09918`), and Power (e.g. `INA219`) are automatically selected in the UI form, and configuration headers are instantly regenerated.


### 📡 1-Click UDP Syslog Server & Wireless Telemetry Streamer

![UDP Syslog Server & Live Streamer](images/43_syslog_server_live_stream.png)

When using wireless-enabled microcontrollers (such as ESP32 or Waveshare General Driver Board `GENDRV`), the Web UI Studio includes an integrated UDP Syslog server:
1. On **Tab 1 (Base & MCU)**, verify **"Enable Background WiFi"** is ticked or transport is **WiFi UDP** — this reveals the network settings block.
2. In the **"UDP Syslog Server & Telemetry Logger"** card, set the port (or leave `514`) and click **`▶️ Launch Syslog Server`**.
3. The server binds `0.0.0.0` (514 needs root, so it falls back to `5140`); the studio writes the bound IP:port back into the **Syslog Server IP / Port** fields so the generated config matches.
4. As the robot microcontroller boots and operates, incoming wireless logs (WiFi connection status, battery voltages, INA219 current draw, and IMU health) stream live directly into the Web UI terminal screen with `[SYSLOG]` badges.
5. All telemetry is concurrently written to disk under `logs/syslog_YYYYMMDD.log` for durable records.
