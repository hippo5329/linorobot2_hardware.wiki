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

## Configuration

## Parts and sample robots builds

### esp32tank and esp32meca i/o pins assignment

    motor 19 18 16 17 13 12 4 23, power 12V gnd, driver A4950
    encoder 35 34 39 36 32 27 26 25, power 3.3V gnd
    i2c scl 22 sda 21, power 3.3v gnd
    battery adc 33,  divider 12V-33k-10k-gnd (dac 25, used only during calibration)
    lidar 14

[Waveshare General Driver for Robot](https://www.amazon.com/gp/product/B0BTBTLNFC/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
![81NATUuUNKL _AC_SL1500_](https://github.com/hippo5329/linorobot2_hardware/assets/3335/93bdd5fb-4970-4e39-8006-daab70f26e6a)

[ldlidar LD19](https://www.amazon.com/gp/product/B0B1V8D36H/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
![61KEOAQzjoL _AC_SL1500_](https://github.com/hippo5329/linorobot2_hardware/assets/3335/6a3243a3-eb09-467f-8c00-1e34c017e7c3)

[Robot tank chassis](https://www.amazon.com/gp/product/B09KL2DP68/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
![71kH5Hl2rhL _AC_SL1500_](https://github.com/hippo5329/linorobot2_hardware/assets/3335/85e640ee-41d3-44e5-9252-102b7244de80)

Video of [A ROS2 robot tank built on esp32. Navigating..](https://www.youtube.com/watch?v=wmI4SzyXW6o)
