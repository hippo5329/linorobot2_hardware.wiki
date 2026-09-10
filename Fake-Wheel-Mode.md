# 🛞 Fake Wheel Mode — Simulate a Robot on a Bare Module

**Fake wheel mode** turns a bare microcontroller — no motors, no drivers, no encoders, nothing
but a USB cable — into something that behaves like a robot. `cmd_vel` drives simulated wheels,
their encoders report back through the real PID, and `/odom/unfiltered` and `/imu/data` move the
way they do on real hardware.

That means you can run **teleop, SLAM and navigation against the board alone**, on a desk, before
a chassis exists.

Enable it with a single define. It is **off by default**, so a real robot is unaffected:

```c
#define USE_FAKE_WHEEL
```

In the [Robot Config Engine](Robot-Config-Engine-Tutorial), tick **Fake wheel mode** in the
Geometry section instead.

---

## Why it exists

A bare board reports **zero RPM** on every wheel, because there are no encoders to read. Zero RPM
means the odometry never moves, and everything downstream is dead:

* teleop appears to do nothing
* SLAM has no motion to build a map from
* Nav2 never believes the robot left the origin
* RViz shows a robot frozen at the start point

Fake wheel mode closes that loop in software so the whole stack becomes exercisable.

---

## What actually runs

Only the encoder is replaced. The motor drivers still receive their PWM, and the kinematics, PID
and odometry are all the real code paths:

```mermaid
flowchart LR
    CMD["/cmd_vel"] --> KIN["Kinematics<br/>target RPM"]
    KIN --> PID["PID<br/>controller"]
    PID -->|PWM| MOT["Motor driver<br/>real GPIO"]
    PID -->|PWM| SIM["Simulated wheel<br/>mass · torque · friction"]
    SIM -->|"RPM + noise"| ENC["Fake encoder"]
    ENC --> PID
    ENC --> ODO["Odometry<br/>/odom/unfiltered"]
    ODO --> IMUS["Simulated IMU<br/>/imu/data"]

    classDef cmd fill:#7c3aed,stroke:#4c1d95,stroke-width:3px,color:#ffffff,font-weight:bold
    classDef real fill:#0891b2,stroke:#155e75,stroke-width:3px,color:#ffffff,font-weight:bold
    classDef fake fill:#ea580c,stroke:#9a3412,stroke-width:3px,color:#ffffff,font-weight:bold
    classDef out fill:#059669,stroke:#065f46,stroke-width:3px,color:#ffffff,font-weight:bold

    class CMD cmd
    class KIN,PID,MOT real
    class SIM,ENC fake
    class ODO,IMUS out
```

🟠 **Orange** is the only simulated part. 🔵 Blue is untouched production firmware.

---

## The wheel model

Each wheel is a **DC motor driving a share of the robot's mass**, not a perfect integrator:

| Behaviour | Effect you can observe |
| :--- | :--- |
| **Back-EMF torque falloff** | Accelerates hard from rest, tails off approaching top speed |
| **Traction / current clamp** | Acceleration is limited; it cannot step instantly to full speed |
| **Viscous friction** | Cutting power coasts the wheel down to rest instead of stopping dead |
| **Stall band** | A very weak duty cannot break static friction, so the robot does not creep |
| **Mass scaling** | A heavier robot accelerates measurably more slowly |
| **Encoder noise** | The PID has real error to correct, and odometry drifts as on hardware |

The **simulated IMU** is derived from the same body motion — band-limited acceleration including
the centripetal term while turning, gravity on Z, and the yaw rate — so the accelerometer and
gyroscope **agree with the wheel encoders** instead of reading zero.

---

## Tuning

All optional, all with sane defaults:

| Define | Default | Meaning |
| :--- | :--- | :--- |
| `FAKE_ROBOT_MASS` | `ROBOT_WEIGHT`, else `3.5` | Simulated mass in kg — heavier accelerates slower |
| `FAKE_WHEEL_TAU_MS` | `150` | Spin-up time constant in ms at the reference mass |
| `FAKE_WHEEL_MAX_ACCEL_RPM` | `900.0` | Traction / current limit, RPM per second |
| `FAKE_WHEEL_FRICTION` | `0.06` | Viscous drag, fraction of current RPM per second |
| `FAKE_WHEEL_NOISE_RPM` | `1.0` | Peak encoder noise, RPM |
| `FAKE_IMU_ACCEL_NOISE` | `0.05` | Peak accelerometer noise, m/s² |
| `FAKE_IMU_GYRO_NOISE` | `0.005` | Peak gyroscope noise, rad/s |

> 💡 `FAKE_ROBOT_MASS` follows `ROBOT_WEIGHT` when the Config Engine has emitted it, so the
> simulated robot has the inertia of the one you actually configured.

**Encoder pins still select which wheels exist.** A motor whose encoder pins are unset stays at
zero RPM, so a 2WD configuration simulates two wheels, not four.

---

## Verified behaviour

Measured on a bare **Raspberry Pi Pico 2 (RP2350)** and a bare **Waveshare General Driver Board
(ESP32)**, nothing attached to the motor or encoder pins:

| Commanded | Measured on `/odom/unfiltered` |
| :--- | :--- |
| `linear.x` 0.25 m/s | **0.249 – 0.251 m/s**, position integrating |
| `angular.z` 0.8 rad/s | **0.79 rad/s**, IMU gyro **0.81 rad/s** |
| at rest | IMU accelerometer Z **9.78 – 9.85** (gravity + noise) |
| `cmd_vel` goes quiet | velocity returns to zero, position holds |

`/odom/unfiltered` publishes at a steady **50 Hz** throughout.

---

## Driving it

1. Flash the firmware with `USE_FAKE_WHEEL` enabled.
2. Start the micro-ROS agent as usual for your board and transport.
3. Drive it — a joystick, `teleop_twist_keyboard`, or the Console's on-screen virtual gamepad.
4. Watch it in RViz with the fixed frame set to **`odom`**, so the robot is seen driving away
   from where it started rather than staying pinned under the camera.

> ⚠️ **Fixed frame matters.** With the fixed frame left on `base_footprint` the robot never
> appears to move, because the camera moves with it.

---

## Gotcha worth knowing

`PWM_MAX` is defined as an **unparenthesized** expression:

```c
#define PWM_MAX pow(2, PWM_BITS) - 1
```

Every existing use passes it as a *function argument*, where precedence never bites. Use it
inline in arithmetic and the `- 1` escapes:

```c
(float)pwm / (float)PWM_MAX   // → (pwm / 1024.0) - 1  → nearly full REVERSE
(float)pwm / (float)(PWM_MAX) // → correct
```

This cost a flash-and-test cycle: the robot drove backwards and stalled with the PID pinned,
while the odometry merely looked "stuck near zero". Wrap it.

---

## The pose is board state

The simulated robot's position is not held by the host. `pose_x_`, `pose_y_` and
`pose_theta_` live in `fake_ld19.h`, fed from the odometry, and the odometry is only
zeroed when the MCU boots. Stopping the container, restarting the micro-ROS agent and
rebuilding the entire ROS stack all leave the robot exactly where the previous run
parked it.

That matters because the default room has an obstacle wall at **x = 2.0 m**. Drive into
it once and the next run starts hard against it, where `USE_SAFETY_STOP` correctly zeroes
forward velocity — reverse and rotation stay available. Nav2 then fails in two ways that
point nowhere near a stale position:

| Symptom | Error | What is really happening |
| --- | --- | --- |
| Goal rejected immediately | `204 GOAL_OUTSIDE_MAP` | SLAM's map begins where the robot stands and cannot grow past the wall, so a goal 1 m ahead is off the map |
| Goal accepted, robot still | `105 FAILED_TO_MAKE_PROGRESS` | The planner plans and the controller commands, but the firmware discards the forward component |

Measured on a board left against the wall: `/odom/unfiltered` at **x = 1.79 m** while the
EKF `/odom` read **~0.00** — a 1.8 m disagreement is the tell — with **0.092 m** of range
ahead, `/safety_stop true`, and a hand-published `cmd_vel linear.x 0.2` producing
**±0.001 m/s**, i.e. noise. After a reset, range ahead **1.875 m** and the walls back at
3.00 / 3.00 / 5.12 m.

**The firmware now re-zeros the pose whenever a new agent session is created**, so
reconnecting the agent gives you a fresh robot. The reset sits behind `USE_FAKE_WHEEL`
deliberately: a real robot must keep its odometry continuous across a reconnect, or the
transform tree jumps under whatever is localising against it.

Before diagnosing a "robot does not move" result, check `ros2 topic echo /safety_stop
--once`.

---

## See also

* [🤖 Robot Config Engine Tutorial](Robot-Config-Engine-Tutorial) — tick the checkbox instead of editing defines
* [🛠️ Troubleshooting Guide](Troubleshooting-Guide)
