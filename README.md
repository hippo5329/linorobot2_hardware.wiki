# linorobot2_hardware

> **Merged back into upstream.** The `hippo5329/linorobot2` and `hippo5329/linorobot2_hardware`
> forks have been merged back into the upstream repositories
> ([linorobot/linorobot2](https://github.com/linorobot/linorobot2) and
> [linorobot/linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware)).
> Please use the **upstream repositories directly**; the `hippo5329` forks are maintained
> **only for submitting pull requests** to upstream.
>
> **Try [linorobot2-cockpit](https://github.com/hippo5329/linorobot2-cockpit)** (and its
> [Wiki](https://github.com/hippo5329/linorobot2-cockpit/wiki)): actively maintained, built on
> [native Micro-XRCE-DDS](https://github.com/hippo5329/linorobot2-cockpit/wiki/Native-XRCE-DDS)
> (no micro-ROS dependency — one distro-independent binary per MCU for ROS 2 Jazzy, Lyrical and
> Rolling, 22–45% less static RAM, up to 83–199 Hz uncapped `odom + imu`), with a unified
> configuration driving both the ROS 2 / Nav2 stack and the firmware, prebuilt multi-arch Docker
> images and firmware images (no compiling), Web UI & 1-Click Bringup, realistic simulation /
> bare-module mode, and built-in safety with 10 reference designs.
> The Robot Config Engine and Web UI have been retired from `linorobot2_hardware` and moved
> to linorobot2-cockpit. See the [Wiki](https://github.com/hippo5329/linorobot2_hardware/wiki)
> for the full legacy guides.

This project builds firmware for micro-controllers to control mobile robots based on micro ROS.
It started as a fork of the [linorobot/linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware)
project which added esp32 support. The WIFI capability of the esp32 can be used to build low-cost
mobile robots with navigation control under ROS2. All of it now lives in the upstream repositories.

Questions (via [Discussions](https://github.com/linorobot/linorobot2_hardware/discussions)),
bug reports (via [Issues](https://github.com/linorobot/linorobot2_hardware/issues)) and
code contributions (via [Pull requests](https://github.com/linorobot/linorobot2_hardware/pulls))
to the upstream repositories are welcome.

Video clip of [A ROS2 robot tank built on esp32. Navigating..](https://www.youtube.com/watch?v=wmI4SzyXW6o)

## Supported robot types

- 2wd - 2 wheel drive robot.
- 4wd - 4 wheel drive robot.
- mecanum - Mecanum drive robot.

## Supported micro-controllers

- [teensy](https://www.pjrc.com/teensy/): the original micro-controller supported in the linorobot2 project. The teensy does not support Wi-Fi.
- [esp32](https://en.wikipedia.org/wiki/ESP32) and [esp32-s3](https://www.espressif.com/en/products/socs/esp32-s3): support added in this fork, now merged into upstream. The esp32's Wi-Fi can carry the micro-ROS transport, so no robot computer is needed on the robot. There are many variants: the RISC-V variant esp32-c3 does not support PCNT (hardware pulse counters), which is needed for encoders, so it is not recommended.
- Raspberry Pi **pico** family (`pico`, `picow`, `pico2`, `pico2w`): supported over USB serial (envs `pico`, `picow`, `pico2`, `pico2w`). In [linorobot2-cockpit](https://github.com/hippo5329/linorobot2-cockpit) each of the four variants ships its own prebuilt firmware image. The pico family is not the beginner recommendation: start with the MC200 + Yahboom YB-EET01 kit below.

## Quick start

Install [PlatformIO IDE for VSCode](https://platformio.org/install/ide?install=vscode). The PlatformIO core CLI will be installed automatically.

Clone the source.

    git clone https://github.com/linorobot/linorobot2_hardware.git

Select robot configuration (eg. *esp32*), build and upload.

    cd linorobot2_hardware/firmware
    pio run -e esp32 -t upload


## Hardware requirements to build mobile robots with navigation control under ROS2

### 1. odometry and localization sensors

The following sensors are required for a typical navigation robot setup:

- wheel encoder: eg. motor with hall-effect senosrs
- IMU sensor: eg. MPU6050
- lidar sensor: eg. ldlidar LD19

The esp32 does not have the speed/space to process the lidar data. I wrote a driver to forward the serial raw data to server in udp. The server will reassemble the lidar data to ROS2 messages. I used the ld19 from ldlidar because the server code is easier to use. So if you want to build an esp32 based robot without a robot computer on it, please note that only ldlidar is supported and only LD19 is tested.

The [ldlidar LD19](https://www.amazon.com/gp/product/B0B1V8D36H/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) which I used.

### 2. power and movement

- battery: eg. 3s (12.6V) or 2s (8.4V) li-ion rechageable batterys
- motor driver: eg. A4950 (<40V), DRV8833 (<10V)
- motors: eg. gear motors with encoder
- wheels
- chassis

A low-cost [robot tank chassis](https://www.amazon.com/gp/product/B09KL2DP68/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) which I used.

### 3. controller board

- Recommended starter: the **MC200 Mecanum chassis kit** (plate, four gear motors with encoders, four mecanum wheels, battery) with the **Yahboom microROS Control Board (YB-EET01, ESP32-S3)** all-in-one board: four AT8236 dual-PWM motor channels with encoder inputs, an onboard ICM-42670-P IMU, a battery monitor and a LiDAR header (LD19 or the bundled Oradar MS200) are all on the board. It is supported using the *yahboom* / *yahboom_wifi* configurations. With the micro-ROS wifi transport no robot computer is needed on the robot. Mount the wheels in the X pattern, see the [Mecanum X-Pattern Wheel Setup](https://github.com/hippo5329/linorobot2_hardware/wiki/Home#mecanum-x-pattern-wheel-setup) guide in the Wiki.
- all-in-one 2WD alternative: eg. [waveshare general driver for robots](https://www.waveshare.com/general-driver-for-robots.htm) is an alternative 2WD option if you are new to esp32 and micro ROS. This board is supported using the *gendrv* configuration to build the firmware.
- build-it-yourself: you may build controller on prototyping boards or design your own PCBs. This is the way for experiences designers. Please check the [esp32 pinout](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/) for avaible pins. The popular esp32 modules may have 30 pins or 38 pins. Some have external WIFI antenna connectors, which will be helpful to extended ranges or when the controller is covered by metal chassis. You may create your own firmware configuration from the *esp32* configuration.

## Software installation on your laptop or desktop PC

Depend on the use cases, you may choose where to install the softwares.

With the WIFI capability of the esp32, the robot firmware can be developed on your laptop or desktop PC. After the firmware is written to the esp32 using USB cable, the following firmware updates can be performed remotely using ArduinoOTA. The debug messages can be read using remote syslog server. Using the WIFI transport of the micro ROS, the navigation packages NAV2 / SLAM and visulization tool RVIZ2 can be served on your laptop or desktop PC. This is a more comfortable development enviroment than the restricted robot computer. The cost of the robot will be a little cheaper, as no robot computer is needed on the robot.

### 1. PlatformIO IDE for VSCode installation

The VSCode is a powerful and popular IDE tool. Please follow the guide to install VSCode [VSCode and Docker](https://docs.ros.org/en/iron/How-To-Guides/Setup-ROS-2-with-VSCode-and-Docker-Container.html).

Then follow the guide to install the PlatformIO extension [PlatformIO IDE for VSCode](https://platformio.org/install/ide?install=vscode). The PlatformIO core CLI will be installed automatically.

You may also install the C++, Gitlens, markdownlint and ROS extensions. They are very helpful.

Be sure to enable [trailing whitespaces trimming](https://linux.how2shout.com/remove-trailing-spaces-automatically-in-visual-code-studio/).

### 2. ROS2 installation

Follow the ROS2 [Instation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).
And walk through the tutorial [Beginner: CLI tools](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html).

### 3. NAV2 installation

Follow the NAV2 [Getting started](https://navigation.ros.org/getting_started/index.html#).
And walk through the [First-Time Robot Setup Guide](https://navigation.ros.org/setup_guides/index.html).

### 4. Enable remote syslog server

Only for the Wi-Fi transport. The setup (rsyslog UDP receiver on port 514) is in the
[wiki](https://github.com/hippo5329/linorobot2_hardware/wiki#enable-remote-syslog-server---recommended-for-wifi-transport),
section "Enable remote syslog server".

### 5. Build micro ROS agent

Follow the [micro ROS agent](https://github.com/micro-ROS/micro_ros_setup?tab=readme-ov-file#building-micro-ros-agent)
to setup and build agent. Skip the steps to build firmware, as we will build the firmware from another source.

Then run the agent app,

    # Run a micro-ROS agent
    ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888

### 6. Clone the linorobot2_hardware source

    cd $HOME
    git clone https://github.com/linorobot/linorobot2_hardware.git

In VSCOde, from the File pull-down menu, Open Folder, select the linorobot_hardware directory.

## Software installation on the robot computer (if you have one and want to build firmware there)

### 1. ROS2 and linorobot2 installation

It is assumed that you already have ROS2 and linorobot2 package installed. If you haven't, go to [linorobot2](https://github.com/linorobot/linorobot2) package for installation guide.

### 2. Clone the linorobot2_hardware git repo

    cd $HOME
    git clone https://github.com/linorobot/linorobot2_hardware.git

### 3. Install PlatformIO

Download and install platformio. [Platformio](https://platformio.org/) allows you to develop, configure, and upload the firmware without the Arduino IDE. This means that you can upload the firmware remotely which is ideal on headless setup especially when all components have already been fixed.

    sudo apt-get install python3-venv

    curl -fsSL -o get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
    python3 get-platformio.py

Add platformio to your $PATH:

    echo "PATH=\"\$PATH:\$HOME/.platformio/penv/bin\"" >> $HOME/.bashrc
    source $HOME/.bashrc

### 4. UDEV Rule

Download the udev rules from Teensy's website:

    wget https://www.pjrc.com/teensy/00-teensy.rules

and copy the file to /etc/udev/rules.d :

    sudo cp 00-teensy.rules /etc/udev/rules.d/

### 5. Install Screen Terminal

    sudo apt install screen

## Building the robot

### 1. Robot orientation

Robot Orientation:

-------------FRONT-------------

WHEEL1 WHEEL2 (2WD)

WHEEL3 WHEEL4 (4WD)

--------------BACK--------------

If you're building a 2 wheel drive robot, assign `MOTOR1` and `MOTOR2` to the left and right motors respectively.

For 4 wheel drive and mecanum robots, the wheel order is MOTOR1 = front-left, MOTOR2 = front-right, MOTOR3 = rear-left, MOTOR4 = rear-right.

For mecanum robots, follow the wheels' orientation below. The four wheels must be mounted so their rollers form an **X pattern** seen from above: FL matches RR and FR matches RL, with the two diagonals tilting opposite ways. If the robot drives and strafes but cannot rotate in place (wheels slip, chassis rocks), the wheels are mounted in the O pattern instead - see the [Mecanum X-Pattern Wheel Setup](https://github.com/hippo5329/linorobot2_hardware/wiki/Home#mecanum-x-pattern-wheel-setup) guide in the Wiki.

![mecanum_wheels_orientation](https://github.com/hippo5329/linorobot2_hardware/assets/3335/a76bf3d9-4a1a-4017-9b26-551aae2aebd6)

### 2. Motor Drivers

Supported Motor Drivers:

- **USE_GENERIC_2_IN_MOTOR_DRIVER** - Motor drivers that have EN (pwm) pin, and 2 direction pins (usually DIRA, DIRB pins). Example: L298 Breakout boards.

- **USE_GENERIC_1_IN_MOTOR_DRIVER** - Motor drivers that have EN (pwm) pin, and 1 direction pin (usual DIR pin). These drivers usually have logic gates included to lessen the pins required in controlling the driver. Example: Pololu MC33926 Motor Driver Shield.

- **USE_BTS7960_MOTOR_DRIVER** - BTS7960 motor driver.

- **USE_ESC_MOTOR_DRIVER** - Bi-directional (forward/reverse) electronic speed controllers.

The motor drivers are configurable from the config file, see the [wiki - Configuration details](https://github.com/hippo5329/linorobot2_hardware/wiki#configuration-details).

### 3. Inertial Measurement Unit (IMU)

Supported IMUs:

- **GY-85**
- **MPU6050**
- **MPU9150**
- **MPU9250**
- **BNO085**
- **QMI8658** (onboard the Waveshare General Driver board)
- **ICM42670** (onboard the Yahboom YB-EET01 board)

Supported MAGs:

- **HMC5883L**
- **AK8963**
- **AK8975**
- **AK09918**
- **QMC5883L**

### 4. Connection Diagram

Below are connection diagrams you can follow for each supported motor driver and IMU. For simplicity, only one motor connection is provided but the same diagram can be used to connect the rest of the motors. You are free to decide which microcontroller pin to use just ensure that the following are met:

- Reserve SCL0 and SDA0 (pins 18 and 19 on Teensy boards) for IMU.

- When connecting the motor driver's EN/PWM pin, ensure that the microcontroller pin used is PWM enabled. You can check out PJRC's [pinout page](https://www.pjrc.com/teensy/pinout.html) for more info.

Alternatively, you can also use the pre-defined pin assignments in lino_base_config.h. Teensy 3.x and 4.x have different mapping of PWM pins, read the notes beside each pin assignment in [lino_base_config.h](https://github.com/linorobot/linorobot2_hardware/blob/master/config/lino_base_config.h#L112) carefully to avoid connecting your driver's PWM pin to a non PWM pin on Teensy.

All diagrams below are based on Teensy 4.0 microcontroller and GY85 IMU. Click the images for higher resolution.

#### 4.1 GENERIC 2 IN

![generic_2_in_connection](https://github.com/hippo5329/linorobot2_hardware/assets/3335/2ed2d573-7494-46db-9b6b-60ab504bc5d0)

#### 4.2 GENERIC 1 IN

![generic_1_in_connection](https://github.com/hippo5329/linorobot2_hardware/assets/3335/ce941fcb-9f29-436d-9847-d90467503ae6)

#### 4.3 BTS7960

![bts7960_connection](https://github.com/hippo5329/linorobot2_hardware/assets/3335/1953c29f-6c1d-42fe-887a-9f64e8c23bab)

#### 4.4 IMU

![imu_connection](https://github.com/hippo5329/linorobot2_hardware/assets/3335/6cb088f8-ef28-4b99-a587-d88d8513e32f)

Take note of the IMU's correct orientation when mounted on the robot. Ensure that the IMU's axes are facing the correct direction:

- **X** - Front
- **Y** - Left
- **Z** - Up

#### 4.5 System Diagram

Reference designs you can follow in building your robot.

A minimal setup with a 5V powered robot computer.

![minimal_setup](https://github.com/hippo5329/linorobot2_hardware/assets/3335/f49f1675-9ce2-4be7-b415-9712ebe6420b)

A more advanced setup with a 19V powered computer and USB hub connected to sensors.

![advanced_setup](https://github.com/hippo5329/linorobot2_hardware/assets/3335/f2fb5289-b219-4602-8145-5d0af23cf6fe)

For bigger robots, you can add an emergency switch in between the motor drivers' power supply and motor drivers.

## Setting up the firmware

The build environment is set up by the [wiki](https://github.com/hippo5329/linorobot2_hardware/wiki), not here.
Before touching any code, try building a sample firmware to verify everything is set up properly:

    cd firmware
    pio run -e teensy41
    # Or if you are using esp32
    pio run -e esp32

Then create a **custom configuration** for your robot (a copy of an example configuration
renamed to your robot, plus an env entry below the user barriers in `config/config.h` and
`firmware/platformio.ini`). The full procedure, the meaning of every constant (robot type,
motor driver, IMU, PID, RPM, encoder counts, wheel diameter, Wi-Fi, OTA, syslog, LiDAR UDP,
battery) and the pin assignment rules are in the wiki:

- [Custom configuration file](https://github.com/hippo5329/linorobot2_hardware/wiki#custom-configuration-file---recommended)
- [Configuration details](https://github.com/hippo5329/linorobot2_hardware/wiki#configuration-details) (robot settings, constants' meaning, hardware pin assignments)

## Test the motors and all the sensors

The `test_motors` and `test_sensors` utilities test the motors, encoders, IMU, magnetometer,
battery and ultrasonic sensors, with the expected serial output and the `USE_SHORT_BRAKE`
stopping-distance comparison. Build and run them with `pio run -e <env> -t upload` from
`test_motors/` and `test_sensors/`. Full guide:
[wiki - Test the motors and sensors](https://github.com/hippo5329/linorobot2_hardware/wiki#test-the-motors-and-sensors).

## Upload the firmware

Ensure that the robot pass all the requirements before uploading the firmware:

- Defined the correct motor rpm.
- Motors' IDs are correct.
- Motors spin in the right direction.
- Encoders' signs are correct.
- Defined the correct encoder's COUNTS_PER_REV.
- Defined the correct robot type.
- Defined the correct motor driver.
- Defined the correct IMU.
- Defined the correct wheel diameter.
- Defined the correct distance between wheels.

Run:

    cd linorobot2_hardware/firmware
    pio run --target upload -e <your_teensy_board>

## Testing the robot

### 1. Run the micro-ROS agent

This will allow the robot to receive Twist messages to control the robot, and publish odometry and IMU data straight from the microcontroller. Compared to Linorobot's ROS1 version, the odometry and IMU data published from the microcontroller use standard ROS2 messages and do not require any relay nodes to reconstruct the data to complete [sensor_msgs/Imu](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Imu.html) and [nav_msgs/Odometry](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Odometry.html) messages.

Run the agent for serial transport:

    ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0

Or for wifi transport:

    ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888

### 2. Drive around

Run teleop_twist_keyboard package and follow the instructions on the terminal on how to drive the robot:

    ros2 run teleop_twist_keyboard teleop_twist_keyboard

### 3. Check the topics

Check if the odom and IMU data are published:

    ros2 topic list

Now you should see the following topics:

    /battery
    /cmd_vel
    /imu/data
    /imu/mag
    /odom/unfiltered
    /parameter_events
    /rosout
    /ultrasound

Echo odometry data:

    ros2 topic echo /odom/unfiltered

Echo IMU data:

    ros2 topic echo /imu/data
    ros2 topic echo /imu/mag

Echo battery state:

    ros2 topic echo /battery

Echo Ultrasonic range:

    ros2 topic echo /ultrasound

## Magnetometer calibration

Magnetometer calibration is done on board with all hardware installed, with the
`robot_calibration` package. Procedure and `MAG_BIAS` setup:
[wiki - Magnetometer calibration](https://github.com/hippo5329/linorobot2_hardware/wiki#magnetometer-calibration).

## Use esp32 with micro ros wifi transport, OTA, syslog and Lidar UDP transport

The esp32 can run micro-ROS over Wi-Fi, so the robot can be built without a robot computer:
all the ROS 2 packages and PlatformIO run on your desktop, firmware updates go remotely with
ArduinoOTA, debug messages go to a remote syslog server, and the LiDAR's serial data is
forwarded to a UDP server that publishes the laser scan.

The full setup (Wi-Fi agent, custom configuration, first USB upload, OTA upload, LiDAR UDP
transport and the `ldlidar_stl_ros2` UDP server) is in the wiki:
[Use esp32 with micro-ROS Wi-Fi transport](https://github.com/hippo5329/linorobot2_hardware/wiki#use-esp32-with-micro-ros-wifi-transport-ota-syslog-and-lidar-udp-transport).

## Troubleshooting Guide

The full troubleshooting guide (motors not spinning, encoders with no reading, wheels
spinning one way only, serial port problems, firmware uploaded but nothing happening, motion
not straight, rotation after braking, PlatformIO stuck downloading micro-ROS dependencies) is
in the wiki: [Troubleshooting Guide](https://github.com/hippo5329/linorobot2_hardware/wiki#troubleshooting-guide).
