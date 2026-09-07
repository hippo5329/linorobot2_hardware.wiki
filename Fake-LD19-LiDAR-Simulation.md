# 📡 Fake LD19 LiDAR Simulation — Raycast Laser Emulator on a Bare Module

The **Fake LD19 LiDAR Simulator** embeds a real-time, 2D geometric raycasting LiDAR emulator directly inside the microcontroller firmware (`linorobot2_hardware`).

It transforms a bare microcontroller into a self-contained robot simulation platform:
1. **Drivetrain Simulation**: Software DC motor back-EMF, inertia, and encoders (`USE_FAKE_WHEEL`) advance $(x, y, \theta)$ odometry following `/cmd_vel`.
2. **LiDAR Simulation**: The firmware raycasts 456 points per revolution at 10 Hz against a simulated room boundary with an interior obstacle wall.
3. **Protocol Authenticity**: Outputs authentic 47-byte LDROBOT LD19 binary packets (`0x54 0x2C` header, 12 distance/confidence points, start/end angles, CRC8 checksum) @ 230,400 baud over the physical `LIDAR_RXD` pin (and optionally over Wi-Fi UDP port 8889).
4. **Closed-Loop SLAM & Nav2**: Standard ROS 2 drivers (`ldlidar_stl_ros2_node`) connect to the serial stream just like a physical laser sensor, enabling full SLAM mapping, obstacle avoidance, and Nav2 navigation on a bare board without purchasing a LiDAR.

![Web UI Studio Fake LD19 Controls](images/fake_ld19_webui_verified.png)

---

## 1. Why Embed LiDAR on the Microcontroller?

Traditional robot simulation requires heavy desktop stacks (Gazebo / Ignition) with GPU simulation, high CPU loads, and synthetic clock domains (`use_sim_time:=true`). 

With embedded **Fake Wheel** + **Fake LD19**, the simulation runs **in firmware on the actual hardware MCU**:
- **Zero latency**: Direct access to the robot's real $(x, y, \theta)$ odometry poses without IPC or ROS 2 transport overhead.
- **Physical Baudrate & Buffer Verification**: Exercises the real UART FIFOs, DMA, and baud rate clocks (1.5M baud for micro-ROS, 230.4k baud for LiDAR).
- **Runs on Real Clock**: Executes at true deterministic 50.0 Hz loop rate and 10.0 Hz LiDAR rotation speed.
- **Perfect for Bench Testing**: Allows students, developers, and CI test pipelines to develop and tune Nav2, SLAM Toolbox, and autonomous behaviors on a desktop with a single MCU board.

---

## 2. Architecture & Data Flow

```mermaid
flowchart TD
    CMD["/cmd_vel (ROS 2)"] -->|micro-ROS 1.5M| MCU["Microcontroller (ESP32 / RP2040)"]
    MCU --> FW["FakeEncoder & Kinematics<br/>(DC motor inertia & friction)"]
    FW --> ODOM["Odometry Engine<br/>(x, y, theta) @ 50 Hz"]
    ODOM --> RAY["2D Geometric Raycaster<br/>(Room walls + Obstacle wall)"]
    RAY --> PKT["LD19 Packet Serializer<br/>(47 bytes @ 230.4k baud)"]
    PKT -->|GPIO 4 (LIDAR_RXD)| BRG["USB Serial Bridge (/dev/ttyUSB1)"]
    BRG --> DRV["ldlidar_stl_ros2_node"]
    DRV --> SCAN["/scan (sensor_msgs/LaserScan @ 10 Hz)"]
    SCAN --> SLAM["SLAM Toolbox / Nav2"]

    classDef ros fill:#7c3aed,stroke:#4c1d95,stroke-width:2px,color:#ffffff,font-weight:bold
    classDef mcu fill:#0891b2,stroke:#155e75,stroke-width:2px,color:#ffffff,font-weight:bold
    classDef sim fill:#ea580c,stroke:#9a3412,stroke-width:2px,color:#ffffff,font-weight:bold
    classDef hw fill:#059669,stroke:#065f46,stroke-width:2px,color:#ffffff,font-weight:bold

    class CMD,DRV,SCAN,SLAM ros
    class MCU,FW,ODOM mcu
    class RAY,PKT sim
    class BRG hw
```

---

## 3. Geometric Room & Obstacle Model

The raycaster computes line-segment intersections in the robot coordinate frame:

$$\text{Ray}(\alpha) = (x_{\text{odom}}, y_{\text{odom}}) + t \cdot (\cos(\theta_{\text{odom}} + \alpha), \sin(\theta_{\text{odom}} + \alpha))$$

It checks intersection against:
1. **Outer Boundary Walls**: Four enclosing walls forming a rectangular room of dimensions $\text{width} \times \text{height}$ centered at $(0, 0)$.
2. **Interior Obstacle Wall**: A configurable segment from $(X_1, Y_1)$ to $(X_2, Y_2)$ placed inside the room (by default, from $(1.0, -0.8)$ to $(1.0, 0.8)$, a 1.6m barrier positioned 1.0m directly ahead of the robot's initial pose).

When the robot moves forward toward the wall via `/cmd_vel`, the measured distance drops from $1.00\text{ m}$ down to near-field ranges. When turning, the wall rotates in the scan profile.

---

## 4. Configuration & C++ Defines

In the **Robot Configuration Engine Studio**, navigate to **2. Drive & Motors** and check **Fake LD19 LiDAR Mode**.

The generated `robot_config.h` produces:

```c
// Drivetrain Simulation (Bare Module Mode)
#define USE_FAKE_WHEEL
#define ROBOT_WEIGHT 3.5

// Fake LD19 LiDAR Simulation Mode
#define USE_FAKE_LD19
#define FAKE_MAP_WIDTH 6.0       // Room width in meters (X: -3m to +3m)
#define FAKE_MAP_HEIGHT 4.0      // Room height in meters (Y: -2m to +2m)
#define FAKE_WALL_OBSTACLE 1     // Enable interior obstacle wall
#define FAKE_WALL_X1 1.0         // Wall start X
#define FAKE_WALL_Y1 -0.8        // Wall start Y
#define FAKE_WALL_X2 1.0         // Wall end X
#define FAKE_WALL_Y2 0.8         // Wall end Y

// Physical Pin & Baudrate
#define LIDAR_RXD 4              // Pin emitting the packet stream
#define LIDAR_SERIAL 1           // Hardware UART index
#define LIDAR_BAUDRATE 230400    // Standard LD19 baudrate
```

---

## 5. Hardware Wiring (Waveshare General Driver Board Example)

The **Waveshare General Driver Board (`gendrv` ESP32)** is ideally suited for this test because it features **two onboard USB-to-UART serial bridges**:
- **Bridge 1 (`/dev/ttyUSB0`)**: Connected to the ESP32 programming & micro-ROS console.
- **Bridge 2 (`/dev/ttyUSB1`)**: Connected to the LiDAR connector port.

By wiring **`LIDAR_RXD` (GPIO 4)** to the RX line of Bridge 2, the board streams simulated LD19 data directly into `/dev/ttyUSB1` as a physical hardware peripheral!

```
+-----------------------------------------------------------+
| Waveshare General Driver Board (ESP32)                    |
|                                                           |
|  [ESP32] -- GPIO 4 (LIDAR_RXD) ---> Bridge 2 RX           |
|                                         |                 |
|  USB Port 1 -----------------------> /dev/ttyUSB0 (micro-ROS 1.5M)
|  USB Port 2 -----------------------> /dev/ttyUSB1 (LD19 230.4k)
+-----------------------------------------------------------+
```

---

## 6. Generated SLAM Map Result

Using `slam_toolbox` and driving the simulated robot around the obstacle wall produced the following authentic $0.05\text{ m/pixel}$ 2D occupancy grid map:

![Generated SLAM Map](images/fake_ld19_slam_map.png)

The map cleanly delineates:
- The outer boundary walls of the simulated room.
- The 1.6m barrier obstacle in the center.
- The cleared free space explored by the robot.

---

## 7. Verification Checklist

| Step | Verification Command | Expected Output |
| :--- | :--- | :--- |
| **Packet Stream** | `python3 -c "import serial; s=serial.Serial('/dev/ttyUSB1', 230400); print(s.read(47).hex())"` | `542c...` (Valid 47-byte packet) |
| **ROS 2 Topic** | `ros2 topic hz /scan` | `10.0 Hz` (456 points per scan) |
| **Obstacle Distance** | `ros2 topic echo /scan --once` | Range at $0^\circ$ reads $\approx 1.00\text{ m}$ |
| **SLAM Mapping** | `ros2 launch slam_toolbox online_async_launch.py` | `Registering sensor: [Custom Described Lidar]` |
| **Map Saving** | `ros2 run nav2_map_server map_saver_cli -f my_map` | Writes `my_map.yaml` and `my_map.pgm` |
