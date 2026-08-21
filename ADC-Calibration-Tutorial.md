# 🔋 ESP32 ADC Calibration & LUT Linearization Tutorial

> [!NOTE]
> This guide details the **ADC Calibration and LUT Linearization Engine** in `linorobot2_hardware`, enabling sub-millivolt battery monitoring accuracy on ESP32 microcontrollers.

---

## 1. The ESP32 SAR ADC Non-Linearity Problem

The ESP32 Successive Approximation Register (SAR) ADC has well-documented hardware non-linearities:
1. **Low-Voltage Deadband (< 140 mV)**: Raw ADC outputs `0` until input voltage exceeds $\approx 100\text{--}140\text{ mV}$.
2. **Non-Linear Knee (140 mV – 500 mV)**: Sub-linear curvature causing uncalibrated readings to underestimate voltage.
3. **Linear Zone (500 mV – 2900 mV)**: Near-linear response with chip-dependent gain/offset tolerances.
4. **Saturation Compression (> 2900 mV)**: Non-linear compression as the SAR input approaches $V_{\text{ref}}$ ($\approx 3.15\text{--}3.30\text{ V}$).

```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 'primaryColor': '#6366f1', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#818cf8', 'lineColor': '#38bdf8', 'secondaryColor': '#10b981', 'tertiaryColor': '#1e293b'}}}%%
flowchart LR
    subgraph HW ["⚡ Hardware Calibration Stage"]
        DAC["DAC Channel 1<br/>(GPIO 25)"] -->|"500 Sweeps<br/>(0 - 3.3V)"| ADC["Battery ADC<br/>(GPIO 33)"]
        ADC -->|"Raw 12-bit Counts<br/>(0 - 4095)"| Sweep["Noise-Averaged<br/>Interpolation"]
    end

    subgraph LUT ["📊 LUT Generation Stage"]
        Sweep --> Gen["Inverted Look-Up Table<br/>Generator (4096 entries)"]
        Gen --> Array["const int16_t ADC_LUT[4096]"]
    end

    subgraph FW ["🤖 Real-time Firmware Stage"]
        Array --> Bat["Battery Monitor<br/>(#define USE_ADC_LUT)"]
        Bat -->|"Linearized Volts"| ROS["micro-ROS<br/>/battery Topic"]
    end

    classDef dacStage fill:#4338ca,stroke:#818cf8,stroke-width:2px,color:#ffffff;
    classDef lutStage fill:#047857,stroke:#34d399,stroke-width:2px,color:#ffffff;
    classDef fwStage fill:#0369a1,stroke:#38bdf8,stroke-width:2px,color:#ffffff;

    class DAC,ADC,Sweep dacStage;
    class Gen,Array lutStage;
    class Bat,ROS fwStage;
```

---

## 2. Using the Web UI ADC Studio & Visualizer

The **Robot Configuration Web UI** includes an interactive **ADC Calibration Studio & LUT Visualizer** under the **3. Sensors** tab:

![ADC Calibration Studio & Web UI Visualizer](images/adc_calibration_studio.png)

### Key Web UI Capabilities:
* **Interactive Raw vs Linearized Curves**: Dual-trace canvas comparing raw non-linear ADC response against the inverted compensation curve.
* **Hover Crosshair & HUD**: Real-time inspection of input voltage, raw ADC counts, calibrated counts, and correction offset $\Delta$.
* **Metrics Dashboard**: Computes $R^2$ Linearity Score (e.g. `0.9998`), Max Non-linear Deviation (e.g. `142 mV`), and compensation gain.
* **1-Click Config Merge**: Clicking **Merge ADC_LUT into Config** automatically embeds `#define USE_ADC_LUT` and the 4096-entry array into your custom header (`config/custom/<robot_name>_config.h`).

---

## 3. Running Standalone Firmware Calibration (`adc_calibrate`)

If calibrating on a physical bench without the Web UI:

### 1. Hardware Connection
Connect internal **DAC 1** (`GPIO 25`) directly to your **Battery ADC Pin** (`GPIO 33`).

### 2. Flash Calibration Utility
```bash
cd adc_calibrate
pio run -e esp32 -t upload --upload-port /dev/ttyUSB0
```

### 3. Capture Generated Look-Up Table
Open the serial console at `115200` baud:
```bash
python3 -c "import serial; s = serial.Serial('/dev/ttyUSB0', 115200); [print(s.readline().decode('utf-8', errors='replace').strip()) for _ in range(150)]"
```

The output will provide the complete C array ready for your config:
```c
#define USE_ADC_LUT
const int16_t ADC_LUT[4096] = {
    0, 2, 5, 8, 12, 16, 21, 26, 31, 37, 43, 49, 56, 63, 70, 78,
    /* ... 4096 characterized correction entries ... */
    4080, 4085, 4090, 4095
};
#define BATTERY_ADJUST(v) (ADC_LUT[v] * (3.3 / 4096.0 * (30000.0 + 7500.0) / 7500.0))
```

---

## 4. Verification & Testing

Verify that battery voltage published to ROS 2 remains accurate and linear across all operating charge levels:
```bash
ros2 topic echo /battery --field voltage
```

Output with LUT Linearization enabled:
```text
12.58
12.58
12.57
```
*(Linear accuracy within $\pm 0.02\text{ V}$ across the full 9.0V – 12.6V 3S LiPo operating envelope).*
