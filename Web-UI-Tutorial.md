# 🚀 Web UI User Guide & Tutorial

The **Linorobot2 Robot Configuration Engine** includes an interactive, browser-based graphical configuration studio that automates hardware rule validation, pin resolution, and 1-click firmware deployment.

---

## ⚡ Quick Start (Recommended Workflow)

> [!TIP]
> **Building a robot? Start here.** The fastest, most reliable way to bring a board up
> is **one click**, then refine **one subsystem at a time** as you wire it. You never
> have to fill in a whole config before flashing.

### A. First run — nothing wired yet (1 click)

Everything for the first run lives in the **header** — no tabs needed:

![Header quick-start: Robot Name → Branch (= name) → Run Full Deploy](images/webui_quickstart_header.png)

1. **Launch the studio on the Ubuntu robot PC** — `python3 server.py 8000` in
   `tools/robot_config_engine/web` — then open **`http://<robot-ip>:8000`** from your
   laptop's browser (Windows/Mac/Linux). The robot does the compiling and flashing; the
   laptop just drives the UI. (Working on the robot directly? Use `http://localhost:8000`.)
   See [§1 Launching the Web UI](#1-launching-the-web-ui) for details.
2. **Plug the board in.** The studio identifies the chip from its USB VID:PID and loads the
   **Bare Module** default: every pin `-1` (nothing driven), `USE_FAKE_IMU` / `USE_FAKE_MAG`,
   no battery, no sonar — a deterministic 50 Hz loop with zero I2C hang.

   **Using a Waveshare General Driver board?** Skip the bare default — click **Load Board
   Config** (header) and pick **`gendrv`**. That imports the board's fixed pinout: `GENDRV`
   MCU, BTS7960 motor driver, onboard INA219, I2C on GPIO 32/33, `LED_PIN -1`. The rest of
   the quick start is the same.

   **Already have a design?** **Load Board Config** (header) also imports any existing
   configuration listed in `firmware/platformio.ini` — the matching
   `config/custom/<env>_config.h` is parsed back into every form control, ready to adjust
   and re-deploy.
3. **Set the 🤖 Robot Name** (header) — e.g. `scout_gendrv`. Everything the deploy writes is
   named after it: `config/custom/<name>_config.h`, the `[env:<name>]` PlatformIO target,
   the URDF.
4. **(Optional) Put the config on its own branch.** Click **`= name`** next to the
   **⎇ Branch** field — it fills the field with the robot name *and* checks that branch
   out on the robot PC right away (creating it if new). Every later **Run Full Deploy**
   then commits there. Skip this to keep committing on the current branch.
5. **Click 🚀 Run Full Deploy** (bottom of the header). It runs the 9-step pipeline in
   order: verify the build toolchain (1) and the ROS 2 / `micro_ros_agent` workspace (2),
   confirm the current git branch (3 — Full Deploy commits *there* and never switches;
   use **`= name`** or **Merge & Commit** beforehand to target another branch), write
   `config/custom/<name>_config.h` and register it in `config/config.h` (4), append
   `[env:<name>]` to `firmware/platformio.ini` (5), write the URDF xacro (6), **git
   commit** the generated config (7), **build and flash** the firmware (8), then start
   `micro_ros_agent` and list the live graph (9):

   ```
   /cmd_vel   /odom/unfiltered   /imu/data   /battery
   ```
   *(the IMU topic is `/imu/data` on a bare board; it becomes `/imu/data_raw` + `/imu/mag` once you add a magnetometer. The same button also sits at the top of Tab 5, next to the target/port/OTA controls.)*

![Studio after Load Board Config → gendrv, renamed to scout_gendrv, Branch = name](images/webui_start_here.png)

![Once the agent connects, the Live ROS 2 Topic Monitor fills with the real graph — GenDrv @ 1.5 M baud: `/odom/unfiltered` and `/imu/data` at 50.0 Hz](images/webui_run_full_deploy.png)

```mermaid
flowchart LR
    Plug["Plug board<br/>(USB / BOOTSEL)"]
    Open["Open Web UI<br/>localhost:8000"]
    Name["Set Robot Name<br/>+ Branch = name"]
    Deploy["🚀 Run Full Deploy<br/>(header)"]
    Topics["Live ROS 2 topics<br/>/cmd_vel /odom /imu /battery"]
    Plug ==> Open ==> Name ==> Deploy ==> Topics
    classDef s fill:#0b3b8c,stroke:#7db8ff,stroke-width:3px,color:#ffffff,font-size:15px,font-weight:bold;
    class Plug,Open,Name,Deploy,Topics s;
```

### B. Build the robot one subsystem at a time

Wire **one** part, set **only that part's fields** in the studio, click **Run Full
Deploy**, and **verify before moving on**. Every step is independent and re-runnable —
a half-built robot still flashes and runs, because a pin left at `-1` (or a disabled
sensor) generates no code for it.

1. **Bare module — one click.** Flash the `bare` default. Confirm the agent connects
   and `/cmd_vel`, `/odom/unfiltered`, `/imu/data` appear (`/odom/unfiltered` at ~50 Hz).
   → [Home: Test micro-ROS agent connection](Home#test-micro-ros-agent-connection-before-wiring-and-building-the-robots---recommended)
2. **Wire the IMU (and any other I2C sensor).** Connect it to your chosen SDA/SCL pins
   (set them on **Tab 4**). On **Tab 3** press **⚡ Auto-Detect Sensors** — the one-click
   I2C scan identifies the chip and selects the driver. Re-deploy.
   → [Home: Connect the IMU](Home#connect-the-imu-and-test_sensors)
3. **`test_sensors`.** Flash the sensor-diagnostics binary (Tab 5 §5) and check the I2C
   scan + live IMU readings on the serial console. Back on `firmware`, confirm the IMU
   topic publishes — `/imu/data`, or `/imu/data_raw` + `/imu/mag` if your module also has
   a magnetometer.
   → [Home: Build and run test_sensors](Home#build-and-run-test_sensors)
4. **Wire the battery voltage detector + battery connector.** Choose `ADC divider` or
   `INA219` on Tab 3, set the ADC pin on Tab 4. Re-deploy.
   → [Home: Battery capacity percentage estimation](Home#battery-capacity-percentage-estimation---optional)
5. **ADC Calibrate** *(ADC divider only)*. Run the **`adc_calibrate`** target (Tab 5 §5) to
   build the linearisation LUT, then **Merge ADC_LUT into Config** (Tab 3) and re-deploy.
   → [Home: Improve esp32 ADC accuracy with calibration](Home#improve-esp32-adc-accuracy-with-calibration---optional)
6. **`test_sensors` again.** Confirm `/battery` reports a sane voltage under load.
   → [Home: Build and run test_sensors](Home#build-and-run-test_sensors)
7. **Wire the motor driver + the motor / encoder cable connectors** (leave the motors
   *unpowered* for now). Pick the driver type on Tab 2, set the motor + encoder pins and
   the **CPR** (Tab 2) and **Invert** flags (Tab 4). Re-deploy.
   → [Home: Motor driver configuration](Home#motor-driver-configuration--use_generic_2_in_motor_driver-l298n--tb6612---recommended-for-beginners)
8. **Connect the motors** (power on).
   → [Home: Test the motors and encoders](Home#test-the-motors-and-encoders)
9. **`test_motors`.** **Raise the robot so the wheels do not touch the ground.** Verify
   each wheel spins the commanded direction and its encoder count rises the right way;
   flip an **Invert** flag and re-deploy if not. A **laser tachometer** pointed at a wheel
   is a good way to verify the actual rotation speed against the commanded RPM. Then on
   `firmware`, drive `/cmd_vel` and watch `/odom/unfiltered`.
   → [Home: Test the motors and encoders](Home#test-the-motors-and-encoders)
10. **`test_acc`.** **Put the robot on the ground with its full load** (batteries, sensors,
    payload). Run the acceleration profiler to sanity-check the dynamics / PID under the
    weight it will actually carry.
    → [Home: Test the robot at maximum velocity and acceleration with full load](Home#test-the-robot-at-maximum-velocity-and-acceleration-with-full-load)
11. **Drive it with a gamepad** — `ros2 run joy joy_node` + `teleop_twist_joy` on the
    robot PC publishing `/cmd_vel`.
    → [Home: Drive the robot with a gamepad](Home#drive-the-robot-with-a-gamepad)
12. **Calibrate the magnetometer** — spin the robot through all orientations, capture the
    hard-iron offsets, and enter them as **MAG_BIAS X/Y/Z** on Tab 3; re-deploy.
    → [Home: Magnetometer calibration](Home#magnetometer-calibration)
13. **Test the LiDAR** — connect it to the robot PC's USB (`ldlidar` node) and confirm
    `/scan`. *(The studio's "LiDAR over WiFi UDP" option is only for PC-less robots.)*
    → [Home: LD19](Home#ld19---recommended)
14. **Proceed to Nav2 / linorobot2** — bring up `linorobot2_bringup`, the EKF, SLAM, and
    autonomous Nav2 navigation.
    → [Home: Linorobot SLAM and navigation](Home#linorobot-slam-and-navigation)

> [!NOTE]
> The generated `config/custom/<robot>_config.h` is the single source of truth.
> WiFi credentials live only in the **git-ignored** `config/custom/wifi_config.h`.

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

#### The header

A compact stack near the top-left holds what identifies a build:

* **🤖 Robot Name** — the lowercase identifier (e.g. `scout_pico2`, `rover_esp32`) that prefixes every generated artifact. Edit it here; board auto-detect proposes a `rover_<mcu>` name for a freshly plugged module.
* **⎇ Branch** — mirrors the Robot SBC's current git branch. Edit it to target another; **Run Merge & Commit** (Tab 5 §4) checks that branch out first, creating it if it doesn't exist. **`= name`** fills the field with the robot name **and immediately checks that branch out** (creating it if new). **Run Full Deploy** itself never switches — it commits on whatever branch is checked out.
* **The version badge** (7-char commit) — the repo commit the `server.py` web server started on. Click it for the current branch, the configured remotes, and the last 10 commits; it turns amber and says so when the working tree is dirty or `HEAD` has moved past the running build.
* **⚡ Reference Build** — the preset chooser (see Step 1).
* **🌐 Workflow Control Stack**:
  - **ROS 2 Distro**: Jazzy, Humble, Rolling, Lyrical.
  - **Build Engine**: Native PlatformIO, Docker Rootless, Podman.
  - **Agent Engine**: Native, Docker Rootless, Podman + Systemd, Podman Only.
  - **Remote Flash**: Local vs Remote SSH Target (IP, SSH Port, SSH Key).
  - **? Rootless Docker**: Opens the step-by-step setup guide and daemon test tool.
  - **Agent Port Check**: Live warning indicator and 1-click port release tool.
* **🚀 Run Full Deploy** — the one-click deploy (same action as the Tab 5 hero card); jumps to the Automation tab and streams the build/flash/agent lifecycle in the console.

![Header Workflow Control Stack](images/webui_workflow_header.png)

![Header: robot name, branch, version badge & the last-10-commits popover](images/webui_git_version_badge.png)

---

## 3. Step-by-Step Walkthrough

### Step 1: Load a Hardware Preset or Existing Configuration Header
You can initialize your robot build using two methods:
1. **Load a Hardware Preset** (dropdown at the top of the studio):
   * **🧩 Bare Module** (`bare`) — **the default the studio opens on, and what board auto-detect loads.** Every pin is `-1` (no connection), `USE_FAKE_IMU` / `USE_FAKE_MAG`, no battery/sonar. Flash it as-is to confirm the board + agent, then add peripherals one at a time (see *Quick Start → B* above).
   * **Waveshare General Driver** (`waveshare_gendrv`) — **the only preset with a real, fixed pinout:** GENDRV (ESP32), **BTS7960**, onboard **QMI8658** IMU + **AK09918** magnetometer + **INA219** monitor, I2C on GPIO 32/33, 1.5 Mbaud, dual-core, `LED_PIN -1`.
   * **Pico 2 · Differential / Mecanum / Skid** (`pico2_diff` / `pico2_mecanum` / `pico2_skid`) and the `scout_*` / `mech_*` / `crawler_*` entries are **kinematics + chassis templates** — driver, geometry and sensor picks are filled in, but their pins start at `-1` (a DIY build has no committed pinout). Set your pins on Tab 4.

2. **Import an Existing Board Configuration (`Load Board Config`)**:
   * Click **Load Board Config** in the top header. The list is populated from `firmware/platformio.ini` and each entry is named by its **`[env:…]`** (e.g. `gendrv`, `gendrv_wifi`, `esp32s3`, `pico2`, `vattenkar`), with the MCU family taken from that env's `platform =` / `board =` lines.
   * Pick an env and click **Load Config**. The matching `config/custom/<…>_config.h` is parsed and every form control is populated (kinematics, driver, sensors, pins, telemetry). Round-trip is lossless for the tracked macros — `BOARD_INIT`, covariance, `SYSLOG_PORT` / `LIDAR_*`, PID, etc.
   * **Import JSON** (top header) re-loads a spec you previously saved with **Export Spec**.
   * **Modify settings interactively**, e.g. switch Tab 3 from `USE_FAKE_IMU` to a real `QMI8658` + `AK09918`, add sonar, enable dual-core.
   * Click **Merge & Diff** to review, then **Save to Firmware** to write `config/custom/<name>_config.h`. WiFi credentials are written separately to the **git-ignored** `config/custom/wifi_config.h` (never into the tracked header — see Step 2 §5).

---

### Step 2: Configure Base & Microcontroller (Tab 1)

*(**Robot Name** is set in the header; **Kinematics Base Type** is at the top of Tab 2 — see Step 3.)*

1. **ROS 2 Topic Prefix *(Optional)***: Prepended to every published/subscribed topic (`#define TOPIC_PREFIX`). Leave blank for bare `/cmd_vel`, `/odom/unfiltered`, …
2. **Microcontroller Unit (MCU)**:
   - `PICO2` (RP2350) / `PICO2W` (RP2350 + CYW43439 Wi-Fi) — High performance with native USB CDC (`/dev/ttyACM0`).
   - `PICO` (RP2040) / `PICOW` (RP2040 + CYW43439 Wi-Fi) — Dual-core ARM Cortex-M0+ with PIO quadrature encoders.
   - `ESP32` — standard dual-core, WiFi / Bluetooth (DevKit-C or the Waveshare board).
   - `ESP32S3` — use a **full-size ESP32-S3 DevKit** (native USB CDC, all GPIO broken out). Avoid the *S3 SuperMini* — too few usable pins and a fragile USB connector for a robot.
   - `GENDRV` — Waveshare ESP32 General Driver Board (pick this, not bare `ESP32`, for that board).
3. **micro-ROS Transport**:
   - `SERIAL` *(default — use this if you have a robot PC)*: USB link to the robot PC. Native-USB boards (Pico 2, full-size ESP32-S3) appear as **`/dev/ttyACM*`**; boards behind a USB-UART bridge (classic ESP32 / GenDrv with CP2102/CH340) appear as **`/dev/ttyUSB*`**. The **Serial Interface** selector (S2/S3) switches the studio's expectation between the two.
   - `WIFI_UDP`: micro-ROS runs entirely over WiFi — **only for robots with no onboard PC.** Needs WiFi credentials (§4). Most builds should stay on `SERIAL`.
4. **Background Wi-Fi** — Tab 1, network settings. Tick **Enable Background WiFi** (WiFi-capable MCUs) to keep micro-ROS on USB while the board also joins WiFi for the features below.
   - **WiFi credentials** — SSID + password (with a *show password* toggle). These, plus the agent / syslog / LiDAR host IPs, are written **only** to the git-ignored `config/custom/wifi_config.h`; the tracked `<robot>_config.h` just `#include`s it via `#if __has_include`. `git add config/` will never commit your keys.
   - **1. Arduino OTA** — wireless firmware flashing. Set the device IP (auto-filled from the last syslog packet), an mDNS hostname (defaults to the robot name), and an optional OTA password. The **"Flash over WiFi (OTA)"** toggle that switches uploads to `espota` is on **Tab 5 → §5**.
   - **2. UDP Syslog** — the firmware streams debug telemetry to a UDP receiver. Click **Launch Syslog Server** (one click, Tab 1 *or* Tab 5) to start the built-in receiver on this host; it writes the bound IP + port back into the form (port falls back 514 → 5140 without root) so `SYSLOG_PORT` matches.
   - **3. LiDAR over WiFi UDP** — forwards raw LiDAR serial frames to a host over UDP. **Only useful when the robot has no onboard PC** (the PC-less `WIFI_UDP` case). It works well, but very few builds need it — leave it off if you have a robot PC. Enable + host IP + port + UART; the LiDAR **RX pin** is on Tab 4.
5. **Hardware Task Watchdog (WDT)**:
   - Check **Enable Hardware Task Watchdog (WDT)** to safeguard unattended operations.
   - Configurable timeout from 1 to 300 seconds (default: 60s). Automatically reboots the MCU if the main loop hangs or micro-ROS locks up.

---

### Step 3: Kinematics, Motor Driver & Chassis Geometry (Tab 2)

![Kinematics base, motor driver & chassis geometry](images/webui_drive_tab.png)

Tab 2 covers the drivetrain first, then the chassis dimensions:

1. **Kinematics Base Type** *(top of the tab)*:
   - **2WD Differential Drive**: 2 driving wheels + passive casters.
   - **4WD Skid Steer**: 4 fixed wheels turning via differential wheel slip.
   - **4WD Mecanum Drive**: 4 omnidirectional Mecanum roller wheels.
2. **Motor Driver Type** — framed by *wiring*, not by chip. The firmware reads up to three macros per motor (`MOTORx_PWM`, `MOTORx_IN_A`, `MOTORx_IN_B`); each driver uses only the ones it needs, and **the Pinout-tab motor matrix shows exactly those columns** (unused columns are hidden and their macro is emitted as `-1`):
   - **2 output pins — dual PWM, no enable — Recommended (saves I/O)**: two columns, **RPWM → `MOTORx_IN_A`** and **LPWM → `MOTORx_IN_B`**; `MOTORx_PWM` is a fixed `-1` placeholder. Covers BTS7960, DRV8833, and TB6612 / L298N driven PWM-only. This is the studio default.
   - **3 output pins — 2 direction + 1 enable/PWM**: three columns — `PWM` (speed), `IN_A` / `IN_B` (direction). L298N or TB6612 with its STBY/enable pin wired, VNH5019.
   - **2 output pins — PWM + single direction** (Cytron MD10C): two columns — `PWM` + `DIR`.
   - **1 output pin — RC / ESC servo PWM** for brushless ESCs: one column — `PWM`.
3. **Motor Max RPM & CPR**: Rated motor RPM and encoder Counts Per Revolution ($11\text{ PPR} \times 4 \times 30 = 1320\text{ CPR}$).
4. **Velocity PID Constants**: per-wheel closed-loop `K_P` / `K_I` / `K_D` (defaults 0.6 / 0.8 / 0.5).
5. **Motor Rated Torque & Voltage *(Optional)***: Rated or stall torque per motor (e.g. $1.5\text{ kg}\cdot\text{cm} = 0.147\text{ N}\cdot\text{m}$) and nominal motor operating voltage ($12.0\text{V}$).
6. **Direction Inversion**: the per-motor **Invert** checkboxes live on the **Pinout tab (Tab 4)** as a column of the motor-pin table, next to the encoder-invert column.
7. **Chassis Geometry & Physics** *(bottom of the tab)*:
   - **Wheel Diameter**: meters (e.g. $0.080\text{ m} = 80\text{ mm}$).
   - **Track Width**: center-to-center lateral distance between left and right wheels.
   - **Wheelbase** *(4WD/Mecanum only)*: center-to-center front-to-rear axle distance.
   - **Robot Total Weight *(Optional)***: total mass in kg — drives the live HUD's inertia, $a_{max}$ and forward-thrust figures.

---

### Step 4: Configure Sensors & Peripherals (Tab 3)

![IMU, Magnetometer, Battery & Sonar Sensor Settings](images/webui_sensors_tab.png)

1. **⚡ Auto-Detect Sensors (one click)** — with the board flashed and connected, press **Auto-Detect Sensors** at the top of Tab 3. It builds & flashes the `i2c_detect` scanner (using the I2C pins you set on Tab 4), probes every attached chip's `WHO_AM_I`, and auto-selects the matching IMU / magnetometer / current-sensor drivers in the form. Skip the manual dropdowns below if this finds your parts.
2. **IMU**: 6-DOF or 9-DOF motion sensor, or `Fake IMU` for a bare board. The dropdown is grouped — **Recommended (low drift / low noise): `BNO085`, `LSM6DSOX`, `ICM-20948`, `QMI8658`**; **Legacy (higher drift/noise, may cause SLAM drift): `MPU9250`, `MPU6050`, `GY-85`**. `BNO085` does its own fusion (quaternion); the others are raw accel+gyro filtered host-side.
3. **Magnetometer**: digital compass (`AK09918`, `ICM-20948` on-chip AK09916, `QMC5883L`, `HMC5883L`) or `Fake Magnetometer`. A real mag switches the IMU topic to `/imu/data_raw` + adds `/imu/mag` (for the host-side Madgwick filter).
4. **Battery Monitoring & Configurable Voltage Divider**:
   - `ADC Resistor Voltage Divider`: Automatically generates configurable $R_1$ (Upper) and $R_2$ (Lower) resistors, $1000\text{pF}$ filter capacitor, and dynamic voltage calculations.
   - **Configurable $R_1$ & $R_2$ Values**: Set custom upper resistor (e.g. $30\text{k}\Omega$, $33\text{k}\Omega$) and lower resistor (e.g. $7.5\text{k}\Omega$, $10\text{k}\Omega$) with live ratio computation ($K = \frac{R_2}{R_1 + R_2}$).
   - **$1000\text{pF}$ Filter Capacitor**: Adds parallel capacitor across the ADC pin to GND for high-frequency PWM noise suppression.
   - **⚡ 3.0V ADC Safety Limit Warning**: Real-time validation checks that max ADC voltage at full charge ($V_{ADC\_MAX} = V_{BAT\_MAX} \times \frac{R_2}{R_1 + R_2}$) **must NOT exceed $3.0\text{V}$** to protect the ESP32 ADC from saturation and non-linear distortion.
   - `INA219`: High-side I2C voltage and current monitor.
   - **Battery Rated Capacity ($Ah$)**: Configures nominal capacity (e.g. $2.2\text{ Ah}$) to populate remaining battery capacity in `sensor_msgs/msg/BatteryState` on the `/battery` ROS topic.
   - **Nominal & Cutoff Voltages ($V$)**: Configures Nominal ($11.1\text{V}$ for 3S LiPo), Min ($9.0\text{V}$ for 0% charge), and Max ($12.6\text{V}$ for 100% charge) thresholds.
   - **Voltage Drop Alert (DIP Ratio)**: Threshold ratio ($0.98$) to detect transient voltage sags under sudden motor acceleration loads.
5. **Ultrasonic Range Sensor**: publishes `sensor_msgs/msg/Range` on `/sonar`. Use an **HC-SR04+** (or any module whose Echo line is 3.3 V-safe — the classic HC-SR04's Echo is 5 V and needs a divider on an ESP32/Pico). Trigger and Echo pins are assigned on Tab 4.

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

The **motor-pin table adapts to the driver picked on Tab 2** — it shows only the columns that driver actually drives (2 for BTS7960: `RPWM → IN_A`, `LPWM → IN_B`; 3 for GENERIC_2_IN; 2 for the single-direction driver; 1 for ESC). Columns a driver doesn't use are hidden, and any blank value in them is parked at `-1` so it never lands on GPIO 0.

Click the **⚡ Smart Auto-Assign** button to instantly generate a verified, conflict-free pin layout customized to your selected MCU:
- Allocates hardware timer channels for motor PWM.
- Places encoder lines on hardware interrupt GPIOs (or hardware PIO blocks on Pico/Pico 2).
- Connects I2C SDA/SCL to the primary hardware bus (`GP0/GP1` on Pico series).
- Reserves analog pins exclusively for battery monitoring (`GP26-GP28` on Pico series, `GPIO 33` on ESP32).
- Assigns a free trigger / echo GPIO pair for sonar (exact pins vary with the board and what else is wired).
- Avoids internal wireless pins (`GP23, GP24, GP25, GP29`) on Pico W & Pico 2 W.
- Avoids ESP32 boot strapping pins (`GPIO 0, 2, 12, 15`) and internal SPI Flash (`GPIO 6-11`).

**Live pin-hazard inspector.** Every pin you type by hand is also checked against
the selected MCU's electrical rules and flagged inline, not just at auto-assign:

- **ESP32 strapping pin as a motor / PWM output** (`GPIO 0, 2, 5, 12, 15`) →
  **warning** — the level held at reset can block boot or select the wrong flash
  voltage (`GPIO 12` especially must be low at reset).
- **Battery ADC pin on ADC2 while Wi-Fi is enabled** (`GPIO 0, 2, 4, 12–15,
  25–27`) → **error** — ADC2 is taken over by the Wi-Fi radio and `analogRead()`
  returns noise once it is up; move the divider to an ADC1 pin (`GPIO 32–39`).
- **Input-only pin used as an output or with a pull-up** (`GPIO 34–39`) →
  **warning** — no internal pull resistors, cannot drive a load.

Warnings don't block code generation; errors are surfaced in the safety HUD and
in the `Deploy Script` preview so they get fixed before flashing.

---

### Step 6: Automation Hub & 1-Click Hero Deployment (Tab 5)

![Tab 5 Hero Deploy Card & Live Telemetry](images/webui_hero_deploy_tab5.png)

The **Automation Hub** provides instant, zero-friction 1-click deployment positioned prominently at the top of Tab 5:

1. **🚀 1-Click Full Deploy Hero Action (Top of Tab 5)**:
   - Immediately accessible without scrolling.
   - **Target Binary Selector**: Switch between `firmware` (main micro-ROS motor controller), `test_sensors`, `test_motors`, `test_acc`, `adc_calibrate`, or `bno085_cal`.
   - **Interactive USB Port & BOOTSEL Badges**: Click any detected USB device badge (e.g. `⚡ /dev/ttyACM0 [2e8a:000a] Pico`, `⚡📦 BOOTSEL`) to auto-select the port and target microcontroller.
   - Click **`🚀 Run Full Deploy`** to execute the complete automated 9-phase lifecycle: verify the toolchain (1) and ROS 2 / agent workspace (2), confirm the current git branch (3 — it commits there and never switches; use `= name` or Merge & Commit first to target another branch), write the config header (4), `[env:<name>]` (5) and URDF (6), git-commit the config (7), build and flash the firmware — releasing the serial port first (8), then launch `micro_ros_agent` and discover active ROS 2 topics (9).

![The Run Full Deploy button and live terminal on Tab 5](images/webui_run_full_deploy.png)

2. **⚡ Bare Module default (Zero-Hang / 50 Hz)**:
   - The studio opens on the **`bare`** preset — every pin `-1`, `USE_FAKE_IMU` / `USE_FAKE_MAG`, no battery/sonar — and board auto-detect re-loads it for a freshly plugged module.
   - Nothing is driven, no I2C bus is touched, so any bare board boots straight to a deterministic **50 Hz** loop. Add real pins/sensors on Tabs 2–4 as you wire them.

3. **🔌 Hardware USB Auto-Guessing Engine**:
   - Inspects Linux sysfs USB Vendor/Product IDs (`VID:PID`) in real time:
     - `2e8a:000f` / `2e8a:0005`: **Pico 2 (RP2350)**
     - `2e8a:0003` / `2e8a:000a`: **Pico (RP2040)**
     - `303a:1001` / `303a:1002`: **ESP32-S3 (Native USB CDC)**
     - `10c4:ea60`: **ESP32 / GenDrv** — Silicon Labs CP210x family. `10c4:ea60` is shared by both the plain **CP2102** and the faster **CP2102N**; the studio tells them apart from the USB *product string* (only the N-variant identifies itself as such).
     - `1a86:7523`: **CH340/CH341** USB-UART bridge (generic ESP32/Arduino boards).
     - `0403:6001` / `6010` / `6015`: **FTDI** FT232-family bridge.
   - Automatically pre-selects the matching target MCU and port, and the **Serial Communication Baud Rate** field reflects what the detected chip is actually rated for:
     - **CP2102N** or **FTDI** → suggests and pre-selects **`1500000`** (1.5M), HW-verified reliable at that rate.
     - **plain CP2102**, **CH340**, or anything unrecognized → stays at the **`921600`** baseline, and the **`1500000` option is hidden from the dropdown entirely** rather than just left unselected — you can't pick a speed the hardware isn't confirmed to support.
   - A small hint line under the baud selector names the detected chip and why (e.g. *"⚡ Detected: ESP32 DevKit (CP2102N) — 1.5M baud supported, suggested."*).

     | GenDrv — real CP2102N, 1.5M suggested | Bare ESP32 — plain CP2102, 1.5M hidden |
     |:--:|:--:|
     | ![Baud rate selector showing 1500000 selected and a hint confirming the detected chip is a CP2102N](images/webui_baud_cp2102n_1p5m.png) | ![Baud rate selector showing 921600 selected, the 1.5M option gone, and a hint explaining the detected plain CP2102 chip isn't confirmed at that speed](images/webui_baud_plain_cp2102_hidden.png) |

4. **📦 Raspberry Pi RP2 BOOTSEL ROM Bootloader Auto-Discovery**:
   - Automatically detects brand-new or reset Pico / Pico 2 boards in **BOOTSEL** mode (`2e8a:0003` / `2e8a:000f`) even before a CDC serial port (`/dev/ttyACM*`) exists!
   - Renders the animated badge: `⚡📦 BOOTSEL [2e8a:0003] Raspberry Pi Pico (RP2040) [BOOTSEL Mode]`.
   - Flashes directly using `picotool` over raw USB, waits for reboot, and connects `micro_ros_agent` to the newly enumerated `/dev/ttyACM0` port.

5. **📡 Phase 9 micro-ROS Agent Auto-Launch & Live Topic Discovery**:
   - Automatically launches `micro_ros_agent serial --dev <port> -b <baud>` in the background.
   - Performs XRCE-DDS connection handshake with the microcontroller.
   - After a **BOOTSEL** flash it waits for the board to re-enumerate and points the agent at the new `/dev/ttyACM*` (not the literal `BOOTSEL`).
   - Runs `ros2 node list` + `ros2 topic list -t` into the terminal. A bare board shows `/cmd_vel`, `/odom/unfiltered`, `/imu/data`; a magnetometer changes the IMU topic to `/imu/data_raw` and adds `/imu/mag`; a battery monitor adds `/battery`; sonar adds `/sonar`; a BMP280 / BME280 barometer adds `/pressure` + `/temperature` (and `/humidity` on a BME280) at 1 Hz.

#### Tab 5 sections in detail

1. **Client OS Auto-Detection**:
   - Automatically detects your client OS (Ubuntu 24.04/26.04/22.04, Debian, Fedora, Arch, macOS, WSL2) and CPU architecture (`x86_64` / `arm64`).
2. **Toolchain & Permissions Installer**:
   - Click **`▶️ Run Command`** to automatically install PlatformIO Core, configure USB `99-platformio-udev.rules`, and add user permissions to `dialout`/`plugdev`.
3. **ROS 2 Distribution Selector & Setup**:
   - Select your ROS 2 distro (**Jazzy**, **Lyrical**, **Rolling**, or **Standalone**).
   - Click **`▶️ Run Command`** to source underlays and compile the host `micro_ros_agent` workspace.
4. **Automated Header Merging & Git Commit**:
   - Click **`▶️ Run Merge & Commit`** to write `config/custom/<robot>_config.h`, register it in `config/config.h`, append `[env:<robot>]` to `firmware/platformio.ini`, generate the URDF xacro, and create a git commit.
   - **Branch**: it first checks out the branch named in the **header ⎇ Branch** field — `git checkout -b "<branch>" 2>/dev/null || git checkout "<branch>"` — creating it if it's new. That field starts as the SBC's current branch; leave it to commit in place, edit it (or press **`= name`** in the header) to land the config on its own branch. Full Deploy (§ Hero card) never switches branches — it runs on whatever is checked out.
   - The **Git Commit Message** field is on this panel; the commit identity falls back to a repo-local `Linorobot2 Deploy Engine` placeholder if the SBC has no `user.name` / `user.email` configured.
   - *Note*: `test_motors`, `test_acc`, `test_sensors` and `adc_calibrate` inherit `[env:<robot>]` from `firmware/platformio.ini` via `extra_configs`, so they build with your exact config.
5. **🚀 Standalone Diagnostics & Direct Microcontroller Uploads** (Tab 5 §5):
   - One button per target — **`Upload firmware`**, **`test_sensors`**, **`test_motors`**, **`test_acc`**, **`adc_calibrate`** — each compiles *and* flashes in one click. **`🔨 Run Build`** compiles only.
   - **Flash over WiFi (OTA)** — tick this checkbox and give it the board's **device IP** (auto-filled from the last syslog packet, or type it) to switch every upload here from serial to WiFi. The board must **already be running OTA-capable firmware** (any config built with Background WiFi enabled), and be on the same network. Use it to reflash a robot without unplugging it. An OTA password, if you set one on Tab 1, is passed automatically.
   - **Remote Flash over SSH (`esptool` / `picotool`)** — tick **Remote Flash (SSH)** when the studio is driving configuration from a workstation/laptop while the microcontroller is physically wired to a remote robot SBC (`user@robot-host`). The workstation compiles the firmware locally; only lightweight binary artifacts are transferred over `scp` to `remoteHost:remotePath`. Flashing executes via remote `esptool` (ESP32/ESP32-S2/ESP32-S3, with Docker container fallback if uninstalled) or `picotool` (RP2040/RP2350 with 1200-baud BOOTSEL touch reset and automatic standalone tool binary sync). Zero PlatformIO or CMake toolchains required on the robot computer.
   - **🐳 Build & Flash inside Docker ("Docker Anywhere")** — tick this to compile *and* flash every target (firmware, `test_*`, `adc_calibrate`, `i2c_detect`) inside the `linorobot2-builder:latest` container instead of a local PlatformIO. The repo is bind-mounted and `/dev` passed through, so the toolchain never has to exist on your laptop or the robot PC — useful on a fresh machine or a locked-down CI box. **`Test Docker Builder`** checks the engine and image; the image name is editable. Works together with Remote Flash (SSH) — the container builds, the binary still `scp`s to the robot.
   - **Docker micro-ROS Agent (Zero Source Build)** — Phase 2 detects Docker/Podman to pull the official `microros/micro-ros-agent:$ROS_DISTRO` image (fallback `:rolling`), bypassing the 20-minute `~/uros_ws` source compilation. Phase 9 launches the containerized agent with host networking and `/dev` device passthrough, with transparent fallback to native `colcon build` if Docker is unavailable.
   - **📦 Container Registry Mode** — choose where `linorobot2-builder:latest` and `microros/micro-ros-agent:$ROS_DISTRO` are retrieved from. Configurable from the Header Workflow Stack (`📦 Registry:`) and Tab 5:
     - `Auto (Cluster / Hub)`: Smart auto-probe. Queries the LAN registry host you configured. If online, images pull at high LAN speeds (~50+ MB/s). If it is unreachable, or you left the field empty, it seamlessly falls back to Docker Hub and local container compilation.
     - `Cluster / LAN registry`: Reveals a `host:port` field and pulls only from that registry. With a TLS-terminating proxy in front of it, clients validate the certificate natively — no `--insecure-registry`.
     - `Docker Hub (Direct)`: Bypasses cluster probes and pulls official upstream images directly from Docker Hub (`docker.io`).
     - `Custom...`: Opens a dynamic `host:port` input for user-specified registries (e.g. `192.168.1.50:5000` or private cloud registries).
6. **Live console** — one panel streams `stdout`/`stderr` from every command (colour, timestamps, **`⏹️ Stop`**) **and** doubles as a direct in-browser serial monitor at `921600` baud (Web Serial) for live odometry / IMU / battery packets. Drag its bottom-right corner to resize it for long topic dumps.

7. **Progress indicator**: every long action (build, flash, Full Deploy, i2c-detect, ADC calibrate, ROS install, agent start) shows a pill in the console toolbar with the task name, an elapsed timer, and a coarse live phase scraped from the output (*installing packages*, *compiling firmware*, *linking*, *flashing MCU*, *starting micro-ROS agent*, *step N/9*, …).

---

## 4. Hardware Diagnostic Utilities

Before launching full ROS 2 navigation stacks, verify your wiring and sensors with the standalone test utilities (flash them one-click from **Tab 5 §5**, or by hand):

### 1. `test_motors` (Motor & Encoder Diagnostics)
```bash
cd test_motors
export ROS_DISTRO=jazzy
pio run -e <your_board> -t upload --upload-port /dev/ttyACM0
```
- Sequences each motor individually: runs Motor 1 forward for 8s, then reverse, then moves to Motor 2, Motor 3, Motor 4.
- Prints real-time RPM, direction, stopping distance, and calculated linear velocity to the serial console (921600 baud).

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

---

## 5. One-Click Feature Reference

The workflow above already uses these; this is the detail.

### ⚡ 1-Click I2C Sensor Auto-Detection (Tab 3)

![AI I2C Sensor Auto-Detection](images/41_gendrv_i2c_auto_detected.png)

The Web UI Studio features an AI-maintained hardware scanner (`i2c_detect/`) that automatically identifies plugged I2C sensors and selects corresponding drivers:
1. Navigate to the **Sensors tab**.
2. Click the **`⚡ Auto-Detect Sensors`** button.
3. The Web UI compiles and flashes `i2c_detect` to the connected board, queries hardware `WHO_AM_I` registers, and receives the structured `[I2C_JSON]` stream. It builds with `PLATFORMIO_BUILD_FLAGS="-D I2C_SDA_OVERRIDE=<sda> -D I2C_SCL_OVERRIDE=<scl>"` taken straight from the **Pinout tab**, so the scan uses the pins you configured (not whatever the tracked board header defines); the firmware also prints the pins it actually scanned. A progress pill shows *"scanning I2C bus"* while it runs.
4. Matching drivers are auto-selected in the form and the config headers regenerated: **IMU** (e.g. `QMI8658` @ `0x6B`), **Magnetometer** (e.g. `AK09918` @ `0x0C`), **Current / power monitor** (`INA219` @ `0x40–0x4F`), and **Environmental barometer** (`BMP280` / `BME280` @ `0x76`/`0x77`). Each detected device is also listed with its address, category and `USE_*` macro. On a Waveshare GenDrv board a full scan finds `QMI8658 + AK09918 + INA219 + BMP280` and fills Tab 3 in one click.
5. In **Remote Target Mode** the same button builds `i2c_detect` on the workstation, `scp`s the binary to the robot SBC, flashes it there (`esptool` / `picotool`), and reads the scan back over the robot's serial port — no toolchain on the robot.


### 📡 1-Click UDP Syslog Server & Wireless Telemetry Streamer

![UDP Syslog Server & Live Streamer](images/43_syslog_server_live_stream.png)

When using wireless-enabled microcontrollers (such as ESP32 or Waveshare General Driver Board `GENDRV`), the Web UI Studio includes an integrated UDP Syslog server:
1. On **Tab 1 (Base & MCU)**, verify **"Enable Background WiFi"** is ticked or transport is **WiFi UDP** — this reveals the network settings block.
2. In the **"UDP Syslog Server & Telemetry Logger"** card, set the port (or leave `514`) and click **`▶️ Launch Syslog Server`**.
3. The server binds `0.0.0.0` (514 needs root, so it falls back to `5140`); the studio writes the bound IP:port back into the **Syslog Server IP / Port** fields so the generated config matches.
4. As the robot microcontroller boots and operates, incoming wireless logs (WiFi connection status, battery voltages, INA219 current draw, and IMU health) stream live directly into the Web UI terminal screen with `[SYSLOG]` badges.
5. All telemetry is concurrently written to disk under `logs/syslog_YYYYMMDD.log` for durable records.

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
