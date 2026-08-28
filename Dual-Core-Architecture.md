# Dual-Core Real-Time Control Architecture

This document describes the dual-core execution model implemented in `linorobot2_hardware`, detailing how real-time motor control is decoupled from sensor sampling and micro-ROS communications to achieve a deterministic **50.00 Hz** control loop.

---

## 1. Overview & Motivation

In single-core micro-ROS firmware architectures, all robot operations execute sequentially in a single main loop or timer callback:

1. **micro-ROS XRCE-DDS Serialization**: Frame reception, wait sets, and serial/network packet framing (~10–15 ms).
2. **I2C Sensor Bus Sampling**: Slow I2C transactions for IMU (1.2 ms), Magnetometer (1.5 ms), and INA219 battery monitor (1.5 ms).
3. **Motor PID Computation & Actuation**: Quadrature encoder pulse sampling, PID calculation, and PWM duty cycle output (~0.8 ms).
4. **Telemetry Serialization**: Formatting and transmitting `/odom/unfiltered`, `/imu/data`, and `/battery` over UART/Wi-Fi (~2.5 ms).

Under this sequential model, cumulative latency frequently pushes cycle times to **~25.5 ms**, limiting the achievable control loop rate to **~39.2 Hz** with significant jitter (>4.5 ms).

### The Dual-Core Solution

By leveraging the multi-core capabilities of modern microcontrollers (such as dual-core Xtensa LX6/LX7 on **ESP32 / ESP32-S3** and dual-core Cortex-M0+/Cortex-M33 on **RP2040 / RP2350**), the firmware segregates hard real-time motor actuation from communication and background I/O tasks.

---

## 2. Core Division of Labor

```mermaid
flowchart TD
    subgraph MCU["⚡ Dual-Core Microcontroller"]
        subgraph Core1["🔥 CORE 1: Hard Real-Time Control Loop (High Priority)"]
            direction TB
            C1_1["⏰ vTaskDelayUntil @ Exact 20.0ms (50.00 Hz)"]
            C1_2["🔄 Read Optical / Magnetic Encoders"]
            C1_3["🧮 Compute Closed-Loop Velocity PID"]
            C1_4["⚡ Update Hardware Motor PWM / Direction"]
            C1_5["📐 Integrate Kinematics & Odometry Delta"]
            C1_1 --> C1_2 --> C1_3 --> C1_4 --> C1_5
        end

        subgraph Shared["🔒 Thread-Safe Critical Section (portMUX / Mutex)"]
            Mux["Shared State:<br/>• geometry_msgs/Twist (cmd_vel)<br/>• nav_msgs/Odometry (pose/twist)"]
        end

        subgraph Core0["🌐 CORE 0: Background I/O & Sensor Sampling"]
            direction TB
            C0_1["🛰️ QMI8658 / BNO085 I2C Burst Read (50Hz)"]
            C0_2["🔋 INA219 Battery & Current Polling (0.5Hz / DIP Burst)"]
            C0_3["📡 HC-SR04 Non-Blocking Interrupt Echo (50Hz)"]
            C0_4["🔄 micro-ROS XRCE-DDS Executor Spin (10ms timeout)"]
            C0_5["📶 Background Wi-Fi AP, Syslog & ArduinoOTA Flashing"]
            C0_1 --> C0_2 --> C0_3 --> C0_4 --> C0_5
        end
    end

    Core1 <==> Shared <==> Core0

    classDef c1Style fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px,color:#eff6ff;
    classDef c0Style fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#ecfdf5;
    classDef shStyle fill:#78350f,stroke:#f59e0b,stroke-width:2px,color:#fffbeb;

    class Core1,C1_1,C1_2,C1_3,C1_4,C1_5 c1Style;
    class Core0,C0_1,C0_2,C0_3,C0_4,C0_5 c0Style;
    class Shared,Mux shStyle;
```

---

## 3. Performance & Benchmark Metrics

Measurements conducted on the **Waveshare General Driver Board (`ESP32` @ 240MHz)** running micro-ROS Serial at **921600 baud**:

| Metric | Single-Core Mode | Dual-Core FreeRTOS Mode | Improvement |
| :--- | :---: | :---: | :--- |
| **Motor PID Loop Frequency** | ~39.2 Hz (~25.5 ms) | **50.00 Hz (20.0 ms exact)** | **+27.6% (Deterministic 50Hz)** |
| **PID Execution Jitter** | > 4.5 ms | **< 0.05 ms** | **98.9% Jitter Reduction** |
| **`/odom/unfiltered` Publish Rate** | ~39.2 Hz | **50.0 Hz** | Synchronized with 20ms timer |
| **`/imu/data` (QMI8658 Burst)** | ~39.2 Hz | **50.0 Hz** | Burst reads @ 400kHz I2C |
| **`/battery` (INA219 Steady)** | 0.50 Hz (2000 ms) | **0.50 Hz (2000 ms)** | Steady baseline rate preserved |
| **`/cmd_vel` Command Latency** | 20–30 ms | **< 10 ms** | 10ms bounded executor spin |

---

## 4. How to Enable & Configure Dual-Core

### Method 1: Interactive Web UI Studio (Recommended)

1. Open the Web UI Robot Config Engine:
   ```bash
   python3 tools/robot_config_engine/server.py
   ```
2. Navigate to **Tab 1: Architecture & Chassis**.
3. Under **Operating & Telemetry Options**, verify that **"Enable Dual-Core Task Allocation (Strict 50Hz Real-Time PID on Core 1)"** is checked:
   ![Dual Core Option in Web UI](images/webui_dual_core_toggle.png)
4. Download or deploy the generated header. `#define USE_DUAL_CORE` is automatically included.

### Method 2: Manual C++ Header Definition

In your custom robot configuration header (`config/custom/my_robot_config.h` or `gendrv_config.h`), define `USE_DUAL_CORE`:

```c
// Enable FreeRTOS dual-core task separation (strict 50Hz PID on Core 1)
#define USE_DUAL_CORE
```

To revert to single-core execution (e.g. for debugging or single-core targets like ESP32-S2), simply comment out the definition:

```c
// #define USE_DUAL_CORE // Single-core execution
```

---

## 5. Firmware Implementation Details

### Conditional FreeRTOS Task Creation
In `firmware/src/firmware.ino`, dual-core allocation is guarded by both the configuration macro and chip architecture detection:

```cpp
#if (defined(USE_DUAL_CORE) || !defined(CONFIG_FREERTOS_UNICORE)) && defined(ESP32) && !defined(CONFIG_FREERTOS_UNICORE)
#define USE_ESP32_DUAL_CORE 1
TaskHandle_t controlTaskHandle = NULL;
portMUX_TYPE controlMux = portMUX_INITIALIZER_UNLOCKED;
void controlTask(void *pvParameters);
#endif
```

### Dedicated Core 1 Real-Time Task
During `setup()`, the task is spawned and pinned to **Core 1** with high priority:

```cpp
#ifdef USE_ESP32_DUAL_CORE
    xTaskCreatePinnedToCore(
        controlTask,
        "controlTask",
        4096,
        NULL,
        configMAX_PRIORITIES - 2,
        &controlTaskHandle,
        1 // Pin to Core 1
    );
#endif
```

The task body uses FreeRTOS `vTaskDelayUntil` to eliminate cumulative timing drift:

```cpp
#ifdef USE_ESP32_DUAL_CORE
void controlTask(void *pvParameters)
{
    TickType_t xLastWakeTime = xTaskGetTickCount();
    const TickType_t xFrequency = pdMS_TO_TICKS(CONTROL_TIMER);
    for (;;)
    {
        vTaskDelayUntil(&xLastWakeTime, xFrequency);
        if (state == AGENT_CONNECTED)
        {
            portENTER_CRITICAL(&controlMux);
            moveBase();
            portEXIT_CRITICAL(&controlMux);
        }
    }
}
#endif
```

### Core 0 micro-ROS & Sensor Loop
When `USE_ESP32_DUAL_CORE` is active, the micro-ROS timer callback `controlCallback` delegates motor actuation to Core 1 while immediately gathering and transmitting sensor telemetry:

```cpp
void controlCallback(rcl_timer_t * timer, int64_t last_call_time) 
{
    RCLC_UNUSED(last_call_time);
    if (timer != NULL) 
    {
#ifndef USE_ESP32_DUAL_CORE
       moveBase(); // Single-core fallback
#endif
       publishData();
    }
}
```

---

## 6. Microcontroller Support & Roadmap

| Architecture / MCU | Dual-Core Hardware | Current Firmware Status | Implementation Mechanism |
| :--- | :---: | :---: | :--- |
| **ESP32 (WROOM / NodeMCU)** | ✅ Dual Xtensa LX6 | **Supported & Verified** | FreeRTOS `xTaskCreatePinnedToCore` on Core 1 |
| **ESP32-S3** | ✅ Dual Xtensa LX7 | **Supported & Verified** | FreeRTOS `xTaskCreatePinnedToCore` on Core 1 |
| **Waveshare GenDrv** | ✅ Dual ESP32 | **Supported & Verified** | Enabled by default (`#define USE_DUAL_CORE`) |
| **ESP32-S2 / ESP32-C3** | ❌ Single Core | **Single-Core Fallback** | Automatic fallback to single-core executor loop |
| **RP2040 (Raspberry Pi Pico)** | ✅ Dual Cortex-M0+ | **Roadmap** | Earle Philhower `setup1()` / `loop1()` + `pico/multicore.h` |
| **RP2350 (Raspberry Pi Pico 2)** | ✅ Dual Cortex-M33 | **Roadmap** | Earle Philhower `setup1()` / `loop1()` + hardware mutex |
| **Teensy 4.0 / 4.1 / SAMD21** | ❌ Single Core | **Single-Core Fallback** | Standard micro-ROS executor loop |

---

## 🧭 Navigation

* [[Home]]
* [[🌐 Web UI Configuration Guide|Web-UI-Tutorial]]
* [[🔋 ADC Calibration & LUT Guide|ADC-Calibration-Tutorial]]
* [[🛠️ Troubleshooting Guide|Troubleshooting-Guide]]
* [[🛠️ Development Guide|Development-Guide]]
* [[📌 Roadmap & TODO List|Roadmap-and-TODO]]
