# linorobot2_hardware with esp32 support

This is a fork of the [linorobot/linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware) project which builds firmware for micro-controllers to control mobile robots based on micro-ROS with various sensors support. The esp32 support is added in this fork.

## Supported micro-controllers

- [teensy](https://www.pjrc.com/teensy/) - the original micro-controller supported in the linorobot/linorobot2_hardware project. The teensy dose not support WIFI.
- [esp32](https://en.wikipedia.org/wiki/ESP32) - support added in this fork. There are many variants. The RISC-V variant esp32-c3 does not support PCNT (hardware pulse counters), which is needed for encoders. So the esp32-c3 is not recommended.

You will need to specify the [board variant](https://docs.platformio.org/en/latest/boards/index.html#espressif-32) in the project configuration file linorobot2_hardware/firmware/platformio.ini.

## Why esp32

The WIFI capability of the esp32 can be used to build low-cost mobile robots with navigation control under ROS2.

- remote development - develop on your desktop with powerful [PlatformIO IDE for VSCode](https://platformio.org/install/ide?install=vscode).
- remote firmware update - with ArduinoOTA.
- remote debug messages - with remote syslog.
- remote lidar server - lidar raw data is forwarded to a server to publish laser scan data.
- remote ROS2/NAV2 stack - with micro ROS wifi transport.
- no robot computer is required - a single esp32 will serve the robot.

In traditional robot builds, there are robot computers (such as raspberry pi, jetson nono or mini PC) running the build tools and ROS2/NAV2 navigation stack. With the WIFI capability of the esp32, the robot firmware can be developed on your laptop or desktop PC. After the firmware is written to the esp32 using USB cable, the following firmware updates can be performed remotely using ArduinoOTA. The debug messages can be read using remote syslog server. Using the WIFI transport of the micro ROS, the navigation packages NAV2 / SLAM and visualization tool RVIZ2 can be served on your laptop or desktop PC. This is a more comfortable development environment than the more restricted robot computers. No robot computer is required on the robot now. Just an esp32 micro-controller will serve. And the cost of the robot will be a little cheaper.

If you are new to esp32, you may check the [guide to esp32](https://randomnerdtutorials.com/getting-started-with-esp32/) and others on this site.

## Supported robot types

- 2wd - 2 wheel drive robot.
- 4wd - 4 wheel drive robot.
- mecanum - Mecanum drive robot.

The PID algorithm is used to control the motors speed.

## Supported motor drivers

- 2 Direction pins(INA, INB) and 1 PWM(ENABLE) pin - L298, L293, VNH5019, TB6612
- 1 Direction pin(INA) and 1 PWM(ENABLE) pin
- 2 PWM pins (INA, INB) - BTS7970, A4950 (<40V), DRV8833 (<10V), TB6612 with PWM pin pull-high
- ESC - brush-less motor

The 2 PWM pins driver is recommended for esp32 to reduce the number of I/O pins used.

## Supported sensors

- IMU - GY85, MPU6050, MPU9150, MPU9250, QMI8658.
- compass - HMC5883L, AK8963, AK 8975, AK09918, QMC5883L.
- encoder - PCNT (hardware pulse counter on esp32), interrupt driven
- battery - on-chip ADC, INA219
- ultrasonic - SR-04
- lidar - ldlidar LD19/D300

## Configuration examples

The firmware is configured with a configuration file in the linorobot2_hardware/config/custom/ directory. There is a configuration file for each robot. The configuration file contains various C macro to define the options. The following are examples which you may modify or copy to create your own.

- gendrv_config.h - 2WD, [waveshare general driver for robots](https://www.waveshare.com/general-driver-for-robots.htm) is an all-in-one esp32 board. It can save some work if you are new to esp32 and hardware stuff.
- esp32tank_config.h - 2WD, esp32 dev board and MPU6050.
- esp32meca_config.h - Mecanum, esp32 dev board and MPU6050.

The esp32meca example can be modified to 4WD by changing the LINO_BASE macro,

    #define LINO_BASE SKID_STEER            // 4WD robot
    // #define LINO_BASE MECANUM               // Mecanum drive robot

## Quick start

Install essential build tools. Remove brltty package which interferes with CH340 USB serial on some esp32 boards.

    sudo apt remove brltty -y
    sudo apt install python3-venv build-essential cmake git curl -y

Install [PlatformIO IDE for VSCode](https://platformio.org/install/ide?install=vscode) (which will install PlatformIO CLI automatically). Or install only [PlatformIO CLI](https://docs.platformio.org/en/latest/core/installation/methods/installer-script.html#super-quick-macos-linux) with the following,

    curl -fsSL -o get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
    python3 get-platformio.py

Add platformio to $PATH in ~/.bashrc or ~/.profile .

    echo "PATH=\"\$PATH:\$HOME/.platformio/penv/bin\"" >> $HOME/.bashrc
    source $HOME/.bashrc

Install [PlatformIO udev rules](https://docs.platformio.org/en/latest/core/installation/udev-rules.html).

    curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/system/99-platformio-udev.rules | sudo tee /etc/udev/rules.d/99-platformio-udev.rules
    sudo service udev restart
    sudo usermod -a -G dialout $USER
    sudo usermod -a -G plugdev $USER

Clone the source.

    git clone https://github.com/hippo5329/linorobot2_hardware.git

Assume we are using the esp32tank configuration. Update the configuration file with your wifi keys and servers IP.

    linorobot2_hardware/config/custom/esp32tank_config.h

    #define AGENT_IP { 192, 168, 1, 100 }  // eg IP of the desktop computer
    #define WIFI_AP_LIST {{"WIFI_SSID", "WIFI_PASSWORD"}, {NULL}}
    #define SYSLOG_SERVER { 192, 168, 1, 100 }  // eg IP of the desktop computer
    #define LIDAR_SERVER { 192, 168, 1, 100 }  // eg IP of the desktop computer

Build and upload with USB cable connected to the esp32 board. You should try this on the esp32 dev board before building the robot.

    cd linorobot2_hardware/firmware
    pio run -e esp32tank -t upload

The serial monitor will print the IP of esp32 (here 192.168.1.101) after connected to the wifi.

    WIFI connected
    IP address: 192.168.1.101

The LED on the esp32 dev board may flash three times per second, that means the IMU (MPU6050) is not detected. Add the IMU, then the it will try to connect to the [micro-ROS agent](https://github.com/micro-ROS/micro_ros_setup?tab=readme-ov-file#building-micro-ros-agent) with wifi transport.

    # Run a micro-ROS agent
    ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888

After it is connected to the agent, you may check the topics it published.

    ros2 topic list
    ros2 topic echo /imu/data

## Enable remote syslog server

Edit syslog server config. Add udp setup and template to the end of this file.

    sudo nano /etc/rsyslog.conf

    # provides UDP syslog reception
    module(load="imudp")
    input(type="imudp" port="514")

    $template Incoming-logs,"/var/log/%HOSTNAME%/%PROGRAMNAME%.log"
    *.* ?Incoming-logs

Restart the syslog service

    sudo systemctl restart rsyslog

To view the log file of previous *esp32tank* example,

    less /var/log/esp32tank/hardware.log

If WIFI is setup correctly, you should see syslog messages like this

    Dec 23 16:49:48 esp32tank hardware initWifis ssid labwifi rssi -51 ip 192.168.1.101

Here 192.168.1.101 is the ip address of the esp32 controller.

## Switch to remote upload using ArduinoOTA

After the esp32 connected to wifi. Find the esp32 IP address from serial monitor or syslog messages. Modify the project configuration to espota protocol and the esp32 IP address.

    firmware/platformio.ini

    [env:esp32tank]

    ; upload_port = /dev/ttyUSB0
    ; upload_protocol = esptool
    upload_protocol = espota
    upload_port = 192.168.1.101

Save this file. Build and upload again. Then the esp32 firmware will be updated remotely with OTA.

    pio run -e esp32tank -t upload

You will see upload command messages,

    Configuring upload protocol...
    AVAILABLE: cmsis-dap, esp-bridge, esp-prog, espota, esptool, iot-bus-jtag, jlink, minimodule, olimex-arm-usb-ocd, olimex-arm-usb-ocd-h, olimex-arm-usb-tiny-h, olimex-jtag-tiny, tumpa
    CURRENT: upload_protocol = espota
    Uploading .pio/build/myrobot/firmware.bin
    14:34:22 [DEBUG]: Options: {'esp_ip': '192.168.1.101', 'host_ip': '0.0.0.0', 'esp_port': 3232, 'host_port': 54252, 'auth': '', 'image': '.pio/build/myrobot/firmware.bin', 'spiffs': False, 'debug': True, 'progress': True, 'timeout': 10}
    14:34:22 [INFO]: Starting on 0.0.0.0:54252
    14:34:22 [INFO]: Upload size: 951408
    Sending invitation to 192.168.1.101
    14:34:22 [INFO]: Waiting for device...

    Uploading: [                                                            ] 0%
    Uploading: [=                                                           ] 0%
    ...
    Uploading: [============================================================] 99%
    Uploading: [============================================================] 100% Done...

    14:34:33 [INFO]: Waiting for result...
    14:34:34 [INFO]: Result: OK
    14:34:34 [INFO]: Success
    ========================= [SUCCESS] Took 20.84 seconds =========================

## Software installation

You may go to [linorobot2](https://github.com/linorobot/linorobot2) package for installation guide. Or check the following to learn more details.

## PlatformIO IDE for VSCode installation

This firmware project is based on the [micro ROS for PlatformIO](https://github.com/micro-ROS/micro_ros_platformio). We have installed the tools in the [Quick start](https://github.com/hippo5329/linorobot2_hardware/wiki#quick-start).
You may check the guide [VSCode and Docker](https://docs.ros.org/en/iron/How-To-Guides/Setup-ROS-2-with-VSCode-and-Docker-Container.html).
You may install the the Gitlens, markdownlint and ROS extensions. They are very helpful.

Be sure to enable [trailing whitespace trimming](https://linux.how2shout.com/remove-trailing-spaces-automatically-in-visual-code-studio/).

## ROS2 installation

Follow the ROS2 [Instation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).
And walk through the tutorial [Beginner: CLI tools](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html).

## Build micro ROS agent

Follow the [micro ROS agent](https://github.com/micro-ROS/micro_ros_setup?tab=readme-ov-file#building-micro-ros-agent)
to setup and build agent. Skip the steps to build firmware, as we will build the firmware from another source.

Then run the agent app,

    # Run a micro-ROS agent
    ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888

Or you may use [micro ROS docker](https://github.com/micro-ROS/docker).

You should see the agent start up messages like this,

    [1686587945.807239] info     | UDPv4AgentLinux.cpp | init                     | running...             | port: 8888
    [1686587945.807411] info     | Root.cpp           | set_verbose_level        | logger setup           | verbose_level: 4

When the micro ROS of the esp32 is connected to the agent,

    [1686588315.310850] info     | Root.cpp           | create_client            | create                 | client_key: 0x0C7BC5A9, session_id: 0x81
    [1686588315.310892] info     | SessionManager.hpp | establish_session        | session established    | client_key: 0x0C7BC5A9, address: 192.168.1.101:47138
    [1686588315.327314] info     | ProxyClient.cpp    | create_participant       | participant created    | client_key: 0x0C7BC5A9, participant_id: 0x000(1)
    [1686588315.332840] info     | ProxyClient.cpp    | create_topic             | topic created          | client_key: 0x0C7BC5A9, topic_id: 0x000(2), participant_

Now you may check topics created on the robot.

    ros2 topic list
    ros2 topic echo /imu/data

## Gamepad installation

The robot listens to topic /cmdvel. You may control the robot with a gamepad. You may check the buttons assignment with the jstest-gtk utility. Check this guide on [using gamepad to move the robot](https://github.com/ros2/teleop_twist_joy).

    sudo usermod -aG input ubuntu
    sudo apt install -y jstest-gtk
    sudo apt-get install ros-humble-teleop-twist-joy

Switch gamepad

    ros2 launch teleop_twist_joy teleop-launch.py joy_config:='atk3'

Xbox gamepad

    ros2 launch teleop_twist_joy teleop-launch.py joy_config:='xbox'

## NAV2 installation

Follow the NAV2 [Getting started](https://navigation.ros.org/getting_started/index.html#).
And walk through the [First-Time Robot Setup Guide](https://navigation.ros.org/setup_guides/index.html)
and [(SLAM) Navigating While Mapping](https://navigation.ros.org/tutorials/docs/navigation2_with_slam.html).

## Setup lidar udp server (for ldlidar LD19 connected to the esp32)

The esp32 does not have the speed/space to process the lidar data. I wrote a driver to forward the serial raw data to server in udp. The server will reassembily the lidar data to ROS2 messages. I used the LD19 from ldlidar because the server code is easier to use. So if you want to build an esp32 based robot without a robot computer on it, please note that only ldlidar is supported and only LD19 is tested.

    cd ~
    mkdir -p ldlidar_ros2_ws/src
    cd ldlidar_ros2_ws/src
    git clone  https://github.com/hippo5329/ldlidar_stl_ros2.git
    cd ..
    colcon build
    source install/setup.bash
    ros2 launch ldlidar_stl_ros2 ld19_udp_server.launch.py

## Hardware requirements to build mobile robots with navigation control under ROS2

### 1. odometry and localization sensors

The following sensors are required for a typical navigation robot setup:

- wheel encoder: e.g. motor with hall-effect senosrs
- IMU sensor: e.g. MPU6050
- lidar sensor: e.g. ldlidar LD19

### 2. power and motor driver

- battery: e.g. 3s (12.6V) or 2s (8.4V) li-ion rechargeable battery
- motor driver: e.g. A4950 (<40V), DRV8833 (<10V)
- motors: e.g. gear motors with encoder
- power regulator: for 5V supply
- wheels
- chassis

### 3. controller boards

- all-in-one: e.g. [waveshare general driver for robots](https://www.waveshare.com/general-driver-for-robots.htm) is recommended if you are new to esp32 and micro ROS. This board is supported using the *gendrv* configuration to build the firmware.
- build-it-yourself: you may build controller on prototyping boards or design your own PCBs. This is the way for experiences designers. Please check the [esp32 pinout](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/) for available pins. The popular esp32 modules may have 30 pins or 38 pins. Some have external WIFI antenna connectors, which will be helpful to extended ranges or when the controller is covered by metal chassis. You may create your own firmware configuration from the *esp32tank* configuration.

The esp32tank and esp32meca i/o pins assignment

    motor 19 18 16 17 13 12 4 23, power 12V gnd, driver A4950
    encoder 35 34 39 36 32 27 26 25, power 3.3V gnd
    i2c scl 22 sda 21, power 3.3v gnd
    battery adc 33,  divider 12V-33k-10k-gnd (dac 25, used only during calibration)
    lidar 14

## Building the robot

### Robot orientation

Robot Orientation:

-------------FRONT-------------

WHEEL1 WHEEL2 (2WD)

WHEEL3 WHEEL4 (4WD)

--------------BACK--------------

If you're building a 2 wheel drive robot, assign `MOTOR1` and `MOTOR2` to the left and right motors respectively.

For mecanum robots, follow the wheels' orientation below.

![mecanum_wheels_orientation](https://github.com/hippo5329/linorobot2_hardware/assets/3335/a76bf3d9-4a1a-4017-9b26-551aae2aebd6)

### Connection Diagram

Below are connection diagrams you can follow for each supported motor driver and IMU. For simplicity, only one motor connection is provided but the same diagram can be used to connect the rest of the motors. You are free to decide which microcontroller pin to use just ensure that the following are met:

- Reserve SCL0 and SDA0 (pins 18 and 19 on Teensy boards) for IMU.

- When connecting the motor driver's EN/PWM pin, ensure that the microcontroller pin used is PWM enabled. You can check out PJRC's [pinout page](https://www.pjrc.com/teensy/pinout.html) for more info.

Alternatively, you can also use the pre-defined pin assignments in lino_base_config.h. Teensy 3.x and 4.x have different mapping of PWM pins, read the notes beside each pin assignment in [lino_base_config.h](https://github.com/linorobot/linorobot2_hardware/blob/master/config/lino_base_config.h#L112) carefully to avoid connecting your driver's PWM pin to a non PWM pin on Teensy.

All diagrams below are based on Teensy 4.0 microcontroller and GY85 IMU. Click the images for higher resolution.

#### GENERIC 2 IN

![generic_2_in_connection](https://github.com/hippo5329/linorobot2_hardware/assets/3335/2ed2d573-7494-46db-9b6b-60ab504bc5d0)

#### GENERIC 1 IN

![generic_1_in_connection](https://github.com/hippo5329/linorobot2_hardware/assets/3335/ce941fcb-9f29-436d-9847-d90467503ae6)

#### BTS7960

![bts7960_connection](https://github.com/hippo5329/linorobot2_hardware/assets/3335/1953c29f-6c1d-42fe-887a-9f64e8c23bab)

#### IMU

![imu_connection](https://github.com/hippo5329/linorobot2_hardware/assets/3335/6cb088f8-ef28-4b99-a587-d88d8513e32f)

Take note of the IMU's correct orientation when mounted on the robot. Ensure that the IMU's axes are facing the correct direction:

- **X** - Front
- **Y** - Left
- **Z** - Up

#### System Diagram

Reference designs you can follow in building your robot.

A minimal setup with a 5V powered robot computer.

![minimal_setup](https://github.com/hippo5329/linorobot2_hardware/assets/3335/f49f1675-9ce2-4be7-b415-9712ebe6420b)

A more advanced setup with a 19V powered computer and USB hub connected to sensors.

![advanced_setup](https://github.com/hippo5329/linorobot2_hardware/assets/3335/f2fb5289-b219-4602-8145-5d0af23cf6fe)

For bigger robots, you can add an emergency switch in between the motor drivers' power supply and motor drivers.

## Test the motors and all the sensors

There are two diagnosis utilities for the testing of motors and all the sensors, including encoder, IMU, MAG, battery and ultrasonic range sensors. The syslog and OTA are supported in these two utilities. You may switch between firmware with OTA and read the result from syslog without an USB cable connected.

### test the motors and encoders

Before proceeding, **ensure that your robot is elevated and the wheels aren't touching the ground**.

The test_motors utility will spin the motors forward and backward alternately without user intervetion. The motors will run one by one after power on. Then it will display the motors linear velocity, angular velocity and stopping distance. Make sure the motors are running at the correct direction and the encoders get the correct speed reading, which is the maximum speed of the motors. If you have enough space, you may put the robot on the ground to watch it spin.

Build and upload with

    cd test_motors
    pio run -e myrobot -t upload
    pio device monitor

Result with USE_SHORT_BRAKE

    MOTOR1 FWD RPM    155.2     -8.3      0.0      0.0
    MOTOR1 FWD RPM    160.9      0.0      0.0      0.0
    MOTOR1 FWD RPM    160.6      0.0      0.0      0.0
    MOTOR1 FWD RPM    161.2      0.0      0.0      0.0
    MOTOR1 FWD RPM    160.9      0.0      0.0      0.0
    MOTOR1 FWD RPM    160.7      0.0      0.0      0.0
    MOTOR1 FWD RPM    158.6      0.0      0.0      0.0
    MOTOR1 FWD RPM    157.8      0.0      0.0      0.0
    MOTOR1 SPEED   0.46 m/s   4.13 rad/s STOP  0.014 m
    MOTOR2 FWD RPM      4.8    143.2      0.0      0.0
    MOTOR2 FWD RPM      0.0    166.9      0.0      0.0
    MOTOR2 FWD RPM      0.0    166.9      0.0      0.0
    MOTOR2 FWD RPM      0.0    166.8      0.0      0.0
    MOTOR2 FWD RPM      0.0    166.8      0.0      0.0
    MOTOR2 FWD RPM      0.0    166.8      0.0      0.0
    MOTOR2 FWD RPM      0.0    166.8      0.0      0.0
    MOTOR2 FWD RPM      0.0    166.5      0.0      0.0
    MOTOR2 SPEED   0.49 m/s   4.36 rad/s STOP  0.024 m
    MOTOR1 REV RPM   -153.1      8.2      0.0      0.0
    MOTOR1 REV RPM   -159.8      0.0      0.0      0.0
    MOTOR1 REV RPM   -159.4      0.0      0.0      0.0
    MOTOR1 REV RPM   -159.9      0.0      0.0      0.0
    MOTOR1 REV RPM   -159.8      0.0      0.0      0.0
    MOTOR1 REV RPM   -159.8      0.0      0.0      0.0
    MOTOR1 REV RPM   -159.8      0.0      0.0      0.0
    MOTOR1 REV RPM   -159.9      0.0      0.0      0.0
    MOTOR1 SPEED  -0.47 m/s  -4.19 rad/s STOP -0.014 m
    MOTOR2 REV RPM     -4.7   -122.6      0.0      0.0
    MOTOR2 REV RPM      0.0   -162.1      0.0      0.0
    MOTOR2 REV RPM      0.0   -162.0      0.0      0.0
    MOTOR2 REV RPM      0.0   -162.0      0.0      0.0
    MOTOR2 REV RPM      0.0   -162.2      0.0      0.0
    MOTOR2 REV RPM      0.0   -162.7      0.0      0.0
    MOTOR2 REV RPM      0.0   -162.4      0.0      0.0
    MOTOR2 REV RPM      0.0   -162.3      0.0      0.0
    MOTOR2 SPEED  -0.48 m/s  -4.25 rad/s STOP -0.023 m
    MOTOR1 FWD RPM    154.6     -7.8      0.0      0.0

Result without USE_SHORT_BRAKE

    MOTOR1 SPEED   0.46 m/s   4.10 rad/s STOP  0.135 m
    MOTOR2 SPEED   0.49 m/s   4.40 rad/s STOP  0.171 m

You can see that the stopping distance is much longer without USE_SHORT_BRAKE. It can be dangerous in some case. The short brake also provides better speed control. Check this [current decay mode](https://learn.adafruit.com/improve-brushed-dc-motor-performance/current-decay-mode).

### test all the other sensors

The test_sensors utility will display IMU, MAG, battery and range sensors data every second, in x y z sequence.

Build and upload with

    cd test_sensors
    pio run -e myrobot -t upload
    pio device monitor
Output

    ACC -0.77  0.69  9.47 GYR  0.00 -0.01  0.00 MAG -239.00 -326.00 -3.00
     BAT 12.59V RANGE  0.22m

Move the robot forward and backward quickly. And rotate the robot in all direction to see the IMU reading changed. Make sure the IMU and MAG sensors reading is in the correct orientaion.

## Custom configuration

It is suggested to create a custom configuration for your robot. This will minimize the merge conflicts from future pulling the upstream. Add an entry to the end of platformio.ini. Add an entry to ../config/config.h before the LINO_BASE. Take the esp32tank_config.h as a template and add your custom configuration file to ../config/custom/ . Make changes to your custom configuration file. The following is an example for esp32 project.

platformio.ini

    [env:myrobot]
    platform = espressif32
    board = esp32dev
    board_build.f_flash = 80000000L
    board_build.flash_mode = qio
    board_build.partitions = min_spiffs.csv
    monitor_speed = 115200
    upload_port = /dev/ttyUSB0
    upload_protocol = esptool
    ; upload_protocol = espota
    ; upload_port = 192.168.1.101
    board_microros_transport = wifi
    lib_deps =
        ${env.lib_deps}
        madhephaestus/ESP32Servo
        madhephaestus/ESP32Encoder
    build_flags =
        -I ../config
        -D USE_MYROBOT_CONFIG

../config/config.h

    // Add myrobot here
    #ifdef USE_MYROBOT_CONFIG
        #include "custom/myrobot_config.h"
    #endif

    // this should be the last one
    #ifndef LINO_BASE
        #include "lino_base_config.h"
    #endif

../config/custom/myrobot_config.h

    #ifndef MYROBOT_CONFIG_H
    #define MYROBOT_CONFIG_H

    #define LED_PIN 2 //used for debugging status
    ...
    ...
    #endif

### 1. Robot Settings

Open your custom configuration file. Uncomment the base, motor driver and IMU you want to use for your robot. For example:

    #define LINO_BASE DIFFERENTIAL_DRIVE
    #define USE_GENERIC_2_IN_MOTOR_DRIVER
    #define USE_GY85_IMU

Constants' Meaning:

#### ROBOT TYPE (LINO_BASE)

- **DIFFERENTIAL_DRIVE** - 2 wheel drive or tracked robots w/ 2 motors.

- **SKID_STEER** - 4 wheel drive robots.

- **MECANUM** - 4 wheel drive robots using mecanum wheels.

#### MOTOR DRIVERS

- **USE_GENERIC_2_IN_MOTOR_DRIVER** - Motor drivers that have EN (pwm) pin, and 2 direction pins (usually DIRA, DIRB pins).

- **USE_GENERIC_1_IN_MOTOR_DRIVER** - Motor drivers that have EN (pwm) pin, and 1 direction pin (usual DIR pin). These drivers usually have logic gates included to lessen the pins required in controlling the driver.

- **USE_BTS7960_MOTOR_DRIVER** - BTS7960 motor driver.

- **USE_ESC_MOTOR_DRIVER** - Bi-directional (forward/reverse) electronic speed controllers.

#### INERTIAL MEASUREMENT UNIT (IMU)

- **USE_GY85_IMU** - GY-85 IMUs.

- **USE_MPU6050_IMU** - MPU6060 IMUs.

- **USE_MPU9150_IMU** - MPU9150 IMUs.

- **USE_MPU9250_IMU** - MPU9250 IMUs.

- **USE_HMC5883L_IMU** - HMC5883L MAGs.

- **USE_AK8963_MAG** - AK8963 MAGs.

- **USE_AK8975_MAG** - AK8975 MAGs.

- **USE_AK09918_MAG** - AK09918 MAGs.

- **USE_QMC5883L_MAG** - QMC5883L MAGs.

- **MAG_BIAS** - Magnetometer calibration, eg { -352, -382, -10 }.

Next, fill in the robot settings accordingly:

    #define K_P 0.6
    #define K_I 0.8
    #define K_D 0.5

    #define MOTOR_MAX_RPM 100
    #define MAX_RPM_RATIO 0.85
    #define MOTOR_OPERATING_VOLTAGE 24
    #define MOTOR_POWER_MAX_VOLTAGE 12
    #define MOTOR_POWER_MEASURED_VOLTAGE 11.7

    #define COUNTS_PER_REV1 2200
    #define COUNTS_PER_REV2 2200
    #define COUNTS_PER_REV3 2200
    #define COUNTS_PER_REV4 2200

    #define WHEEL_DIAMETER 0.09
    #define LR_WHEELS_DISTANCE 0.2

    #define PWM_BITS 10
    #define PWM_FREQUENCY 20000

Constants' Meaning:

- **K_P, K_I, K_D** - [PID](https://en.wikipedia.org/wiki/PID_controller) constants used to translate the robot's target velocity to motor speed. These values would likely work on your build, change these only if you experience jittery motions from the robot or you'd want to fine-tune it further.

- **MOTOR_MAX_RPM** - Motor's maximum number of rotations it can do in a minute specified by the manufacturer.

- **MAX_RPM_RATIO** - Percentage of the motor's maximum RPM that the robot is allowed to move. This parameter ensures that the user-defined velocity will not be more than or equal the motor's max RPM, allowing the PID to have ample space to add/subtract RPM values to reach the target velocity. For instance, if your motor's maximum velocity is 0.5 m/s with `MAX_RPM_RATIO` set to 0.85, and you asked the robot to move at 0.5 m/s, the robot's maximum velocity will be capped at 0.425 m/s (0.85 * 0.5m/s). You can set this parameter to 1.0 if your wheels can spin way more than your operational speed.

Wheel velocity can be computed as:

    MAX_WHEEL_VELOCITY = (`MOTOR_MAX_RPM` / 60.0) * PI * `WHEEL_DIAMETER`

- **MOTOR_OPERATING_VOLTAGE** - Motor's operating voltage specified by the manufacturer (usually 5V/6V, 12V, 24V, 48V). This parameter is used to calculate the motor encoder's `COUNTS_PER_REV` constant during calibration and actual maximum RPM of the motors. For instance, a robot with `MOTOR_OPERATING_VOLTAGE` of 24V with a `MOTOR_POWER_MAX_VOLTAGE` of 12V, will only have half of the manufacturer's specified maximum RPM ((`MOTOR_POWER_MAX_VOLTAGE` / `MOTOR_OPERATING_VOLTAGE`) * `MOTOR_MAX_RPM`).

- **MOTOR_POWER_MAX_VOLTAGE** - Maximum voltage of the motor's power source. This parameter is used to calculate the actual maximum RPM of the motors.

- **MOTOR_POWER_MEASURED_VOLTAGE** - Measured voltage of the motor's power source. If you don't have a multimeter, it's best to fully charge your battery and set this parameter to your motor's operating voltage (`MOTOR_OPERATING_VOLTAGE`). This parameter is used to calculate the motor encoder's `COUNTS_PER_REV` constant. You can ignore this if you're using the manufacturer's specified counts per rev.

- **COUNTS_PER_REVX** - The total number of pulses the encoder has to read to be considered as one revolution. You can either use the manufacturer's specification or the calibrated value in the next step. If you're planning to use the calibrated value, ensure that you have defined the correct values for `MOTOR_OPERATING_VOLTAGE` and `MOTOR_POWER_MEASURED_VOLTAGE`.

- **WHEEL_DIAMETER** - Diameter of the wheels in meters.

- **LR_WHEELS_DISTANCE** - The distance between the center of left and right wheels in meters.

- **PWM_BITS** - Number of bits in generating the PWM signal. You can use the default value if you're unsure what to put here. More info [here](https://www.pjrc.com/teensy/td_pulse.html).

- **PWM_FREQUENCY** - Frequency of the PWM signals used to control the motor drivers. You can use the default value if you're unsure what to put here. More info [here](https://www.pjrc.com/teensy/td_pulse.html).

#### WIFI related settings, only for esp32

- **USE_WIFI_TRANSPORT** - use micro ros wifi transport.

- **AGENT_IP** - micro ros agent IP. eg. { 192, 168, 1, 100 }

- **AGENT_PORT** - micro ros agent port. default 8888

- **WIFI_AP_LIST** - Enable WiFi with null terminated list of multiple APs SSID and password. eg. {{"WIFI_SSID1", "WIFI_PASSWORD1"}, {"WIFI_SSID2", "WIFI_PASSWORD2"}, {NULL}} . The AP with strongest signal will be used. When wifi signal is too low, the current AP will be disconnected and reconnect the AP with the strongest signal.

- **USE_ARDUINO_OTA** - Arduino OTA up load protocol support

- **USE_SYSLOG** - logging to remote syslog server.

- **SYSLOG_SERVER** - syslog server name or IP.

- **SYSLOG_PORT** - syslog server udp port. default 514

- **DEVICE_HOSTNAME** - my device name to syslog. default "linorobot2"

- **APP_NAME** - my app name to syslog. default "hardware"

- **USE_LIDAR_UDP** - push Lidar data to UDP server, which will decode the data and publish laser scan message.

- **LIDAR_RXD** - RXD pin for serial data from Lidar

- **LIDAR_BAUDRATE**

- **LIDAR_SERVER** - Lidar server IP address, eg. { 192, 168, 1, 100 }

- **LIDAR_PORT** - Lidar server UDP port, eg. 8889

#### Optional settings

- **BAUDRATE** - serial baudrate. default 115200 is a bit tight. recommanded 230400.

- **NODE_NAME** - ROS2 node name. default "linorobot_base_node"

- **SDA_PIN/SCL_PIN** - I2C pins assignment

- **TOPIC_PREFIX** - Namespace prefix to topic, eg "turtle1/". Useful when there are multiple robots running.

- **BATTERY_PIN** - ADC pin for battery voltage measurement through a 33K/10K resistors voltage divider.

- **BATTERY_ADJUST** - ADC reading adjustment to battery voltage.

- **USE_INA219** - use INA219 chip for battery voltage measurement.

- **TRIG_PIN/ECHO_PIN** - HC-SR04 Ultrasonic sensor trigger and echo pins. The echo pin needs a 6.8K/10K voltage divider, because the esp32 I/O pins are 3.3V tolerance. The pulse width reading is hard coded timeout 5000uS in driver, so it is roughly 75cm range.

- **USE_SHORT_BRAKE** - Short brake for shorter stopping distance, only for generic_2 BT6612 and BTS7960 like motor drivers

- **WDT_TIMEOUT** - Hardware watchdog timeout period, only for esp32.

- **BOARD_INIT** - board specific setup, eg I/O ports mode or extra startup delay, sleep(5)

### 2. Hardware Pin Assignments

Only modify the pin assignments under the motor driver constant that you are using ie. `#ifdef USE_GENERIC_2_IN_MOTOR_DRIVER`. You can check out PJRC's [pinout page](https://www.pjrc.com/teensy/pinout.html) for each board's pin layout.

The pin assignments found in lino_base_config.h are based on Linorobot's PCB board. You can wire up your electronic components based on the default pin assignments but you're also free to modify it depending on your setup. Just ensure that you're connecting MOTORX_PWM pins to a PWM enabled pin on the microcontroller and reserve SCL and SDA pins for the IMU, and pin 13 (built-in LED) for debugging.

    // INVERT ENCODER COUNTS
    #define MOTOR1_ENCODER_INV false
    #define MOTOR2_ENCODER_INV false
    #define MOTOR3_ENCODER_INV false
    #define MOTOR4_ENCODER_INV false

    // INVERT MOTOR DIRECTIONS
    #define MOTOR1_INV false
    #define MOTOR2_INV false
    #define MOTOR3_INV false
    #define MOTOR4_INV false

    // ENCODER PINS
    #define MOTOR1_ENCODER_A 14
    #define MOTOR1_ENCODER_B 15

    #define MOTOR2_ENCODER_A 11
    #define MOTOR2_ENCODER_B 12

    #define MOTOR3_ENCODER_A 17
    #define MOTOR3_ENCODER_B 16

    #define MOTOR4_ENCODER_A 9
    #define MOTOR4_ENCODER_B 10

    // MOTOR PINS
    #ifdef USE_GENERIC_2_IN_MOTOR_DRIVER
        #define MOTOR1_PWM 21 //Pin no 21 is not a PWM pin on Teensy 4.x, you can swap it with pin no 1 instead.
        #define MOTOR1_IN_A 20
        #define MOTOR1_IN_B 1

        #define MOTOR2_PWM 5
        #define MOTOR2_IN_A 6
        #define MOTOR2_IN_B 8

        #define MOTOR3_PWM 22
        #define MOTOR3_IN_A 23
        #define MOTOR3_IN_B 0

        #define MOTOR4_PWM 4
        #define MOTOR4_IN_A 3
        #define MOTOR4_IN_B 2

        #define PWM_MAX pow(2, PWM_BITS) - 1
        #define PWM_MIN -PWM_MAX
    #endif

Constants' Meaning:

- **MOTORX_ENCODER_A** - Microcontroller pin that is connected to the first read pin of the motor encoder. This pin is usually labelled as A pin on the motor encoder board.

- **MOTORX_ENCODER_B** - Microcontroller pin that is connected to the second read pin of the motor encoder. This pin is usually labelled as B pin on the motor encoder board.

- **MOTORX_ENCODER_INV** - Flag used to change the sign of the encoder value. More on that later.

- **MOTORX_PWM** - Microcontroller pin that is connected to the PWM pin of the motor driver. This pin is usually labelled as EN or ENABLE pin on the motor driver board.

- **MOTORX_IN_A** - Microcontroller pin that is connected to one of the motor driver's direction pins. This pin is usually labelled as DIRA or DIR1 pin on the motor driver board. On BTS7960 driver, this is one of the two PWM pins connected to the driver (RPWM/LPWM).

- **MOTORX_IN_B** - Microcontroller pin that is connected to one of the motor driver's direction pins. This pin is usually labelled as DIRB or DIR2 pin on the motor driver board. On BTS7960 driver, this is one of the two PWM pins connected to the driver (RPWM/LPWM).

- **MOTORX_INV** - Flag used to invert the direction of the motor. More on that later.

## Parts and sample robots builds

[Waveshare General Driver for Robot](https://www.amazon.com/gp/product/B0BTBTLNFC/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
![81NATUuUNKL _AC_SL1500_](https://github.com/hippo5329/linorobot2_hardware/assets/3335/93bdd5fb-4970-4e39-8006-daab70f26e6a)

[ldlidar LD19](https://www.amazon.com/gp/product/B0B1V8D36H/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
![61KEOAQzjoL _AC_SL1500_](https://github.com/hippo5329/linorobot2_hardware/assets/3335/6a3243a3-eb09-467f-8c00-1e34c017e7c3)

[Robot tank chassis](https://www.amazon.com/gp/product/B09KL2DP68/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
![71kH5Hl2rhL _AC_SL1500_](https://github.com/hippo5329/linorobot2_hardware/assets/3335/85e640ee-41d3-44e5-9252-102b7244de80)

Video of [A ROS2 robot tank built on esp32. Navigating..](https://www.youtube.com/watch?v=wmI4SzyXW6o)

## URDF

Once the hardware is done, you can go back to [linorobot2](https://github.com/linorobot/linorobot2#urdf) package and start defining the robot's URDF.

## Troubleshooting Guide

### 1. One of my motor isn't spinning

- Check if the motors are powered.
- Check if you have bad wiring.
- Check if you have misconfigured the motor's pin assignment in lino_base_config.h.
- Check if you uncommented the correct motor driver (ie. `USE_GENERIC_2_IN_MOTOR_DRIVER`)
- Check if you assigned the motor driver pins under the correct motor driver constant. For instance, if you uncommented `USE_GENERIC_2_IN_MOTOR_DRIVER`, all the pins you assigned must be inside the `ifdef USE_GENERIC_2_IN_MOTOR_DRIVER` macro.

### 2. Wrong wheel is spinning during calibration process

- Check if the motor drivers have been connected to the correct microcontroller pin.
- Check if you have misconfigured the motor's pin assignment in lino_base_config.h.

### 3 One of my encoders has no reading (0 value)

- Check if the encoders are powered.
- Check if you have bad wiring.
- Check if you have misconfigured the encoder's pin assignment in lino_base_config.h.

### 4. The wheels only spin in one direction

- Check if the Teensy's GND pin is connected to the motor driver's GND pin.

### 5. The motor doesn't change it's direction after setting the INV to true

- Check if the Teensy's GND pin is connected to the motor driver's GND pin.

### 6. Nothing's printing when I run the screen app

- Check if you're passing the correct serial port. Run:

        ls /dev/ttyACM*

    and ensure that the available serial port matches the port you're passing to the screen app.

- Check if you forgot to [copy the udev rule](https://github.com/linorobot/linorobot2_hardware#3-udev-rule):

        ls /etc/udev/rules.d/00-teensy.rules

    Remember to restart your computer if you just copied the udev rule.

### 7. The firmware was uploaded but nothing's happening

- Check if you're assigning the correct Teensy board when uploading the firmware. If you're unsure which Teensy board you're using, take a look at the label on the biggest chip found in your Teensy board and compare it with the boards shown on PJRC's [website](https://www.pjrc.com/teensy/).

### 8. The robot's forward motion is not straight

- This happens when the target velocity is more than or equal the motor's RPM (usually happens on low RPM motors). To fix this, set the `MAX_RPM_RATIO` lower to allow the PID controller to compensate for errors.

### 9. The robot rotates after braking

- This happens due to the same reason as 7. When the motor hits its maximum rpm and fails to reach the target velocity, the PID controller's error continously increases. The abrupt turning motion is due to the PID controller's attempt to further compensate the accumulated error. To fix this, set the `MAX_RPM_RATIO` lower to allow the PID controller to compensate for errors while moving to avoid huge accumulative errors when the robot stops.
