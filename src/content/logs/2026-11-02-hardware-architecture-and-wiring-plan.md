---
title: "Finalizing Electrical Components and Hardware Architecture"
date: 2026-11-02
summary: "Finalized the electrical BOM with wiring consumables and mapped out the complete power distribution, safety cutoff, and compute-to-sensor wiring architecture."
tags: ["electrical", "design", "architecture"]
---

**Author:** David · Oct 26 – Nov 2

## Overview

This week I finalized the remaining electrical and assembly items on our per-robot BOM and worked through the full hardware architecture—defining how power flows from the battery through protection and switching stages to every load, and how every sensor and actuator communicates with the Raspberry Pi 5 and ESP32-S3.

## What we did

#### Finalizing the BOM and wiring consumables

To bridge the gap between major boards and a real, serviceable robot harness, I rounded out the Assembly & Misc section of the BOM (+$154.40 CAD, bringing the single-robot baseline BOM to **$1,881.40 CAD** or **$1,655.50 CAD** without sponsored servos, excluding the battery pack):
- **Wago 221 lever-nut splicing kit** ($21.95 CAD) for clean, reconfigurable power distribution buses without permanent solder joints during bench bring-up
- **Waveshare 5264-3PIN 900 mm servo cables** (2 packs of 6, $65.18 CAD) to span the 0.50 m upper arm and 0.26 m forearm—flagged as urgent to order because only two packs remained in stock
- **20 AWG silicone wire kit** (6 colors, 10 ft each, $21.39 CAD) for signal and medium-current runs, plus a **64 GB microSD card** ($19.99 CAD) and **micro-HDMI cable** ($8.99 CAD) for Raspberry Pi 5 bring-up

#### Hardware architecture: power and signal layout

Working together on the electrical system schematic, we split the architecture into a protected power distribution stage on the left and a two-tier compute/control hierarchy on the right:

![Hardware architecture diagram for one robot, showing power distribution on the left and compute, sensors, and actuators on the right](./2026-11-02-electrical-system.png)

##### Power distribution & safety cutoff

1. **Main input protection:** A 12 V 3S battery feeds into a **30 A main blade fuse**, followed by a **25 A ideal diode module** (4–60 V rated) for low-loss reverse-polarity protection, and a **2 mΩ shunt resistor** monitored by the **INA226** over I2C to the ESP32-S3.
2. **Always-on logic & sensor rails:** Upstream of the actuator relay, a **5 A fused branch** feeds a dedicated **5 V / 6 A DROK buck** powering the Raspberry Pi 5 and ESP32-S3. A second **5 V / 6 A buck** feeds the sensor rail (RPLiDAR and ToF power) so compute current spikes cannot brown out sensing.
3. **Relay-switched actuator bus:** A **30 A relay** feeds three separate **10 A fused branches**—one for the arm servo power bus and one for each dual-channel wheel motor driver board. The relay coil is switched on the low side by an **ESP32-S3 GPIO + MOSFET**, with the physical **E-stop push button** wired in series with the coil supply (`86 Coil+`). Pressing the E-stop or de-asserting the GPIO immediately drops power to all four wheel motors and all six arm servos while leaving the Raspberry Pi, ESP32, and sensors online for logging and diagnostics.

##### Arm servo power-injection plan

Checking peak actuator currents flagged an important harness constraint: six STS3215 servos can pull **12–16 A combined peak**, well above the **2–3 A** limit of stock 24–26 AWG Molex 5264 daisy-chain jumpers. Rather than daisy-chaining power through the first joint, we planned a dedicated **14–16 AWG 12 V + GND power trunk** (paired with a 1000 µF, 25 V+ low-ESR bulk capacitor) injecting power directly at Base Yaw, Shoulder Pitch, and Elbow Pitch while carrying **DATA + GND only** between those heavy joints, then reverting to standard 3-wire daisy-chaining from the elbow out to the lighter wrist and gripper servos.

##### Communication & bus allocation

| Controller | Connected peripherals | Interface | Role |
| :--- | :--- | :--- | :--- |
| **Raspberry Pi 5** | Waveshare servo board | USB 3.0 | Arm joint commands & encoder feedback |
| **Raspberry Pi 5** | RealSense wrist camera | USB 3.0 | On-demand RGB-D point clouds for grasping |
| **Raspberry Pi 5** | ESP32-S3 | USB 3.0 → USB-C | High-level velocity commands & odometry/telemetry bridge |
| **Raspberry Pi 5** | SLAMTEC RPLiDAR | UART (GPIO header) | 360° 2D scan for mapping & localization |
| **Raspberry Pi 5** | 8× Pololu VL53L7CX ToF | I2C1 + 8× GPIO (`LPn`) | Close-range 3D obstacle ring (per-sensor address init via `LPn`) |
| **ESP32-S3** | 2× DFR0601 motor drivers (M1–M4) | PWM + DIR + encoder GPIOs | Real-time omnidirectional base velocity control |
| **ESP32-S3** | BNO055 IMU & INA226 monitor | I2C | Orientation/heading telemetry & pack current monitoring |
| **ESP32-S3** | 30 A actuator relay | GPIO → MOSFET | Software watchdog / E-stop actuator cutoff |

## Next steps

- Consolidate project funding sources into a single finance tracker and place the first wave of parts orders
- Set up the Onshape workspace and start preliminary mechanical layout CAD using vendor STEP models
