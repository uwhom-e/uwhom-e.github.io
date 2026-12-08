---
title: "Electrical Components and Sensor Suite Selection"
date: 2026-10-26
summary: "Selected motors, drivers, compute, power electronics, and the 2D LiDAR + 8× ToF sensor suite to meet project constraints within budget."
tags: ["electrical", "design", "research"]
---

**Author:** David · Oct 19 – 26

## Overview

With the PDP wrapped up and the mechanical build locked to a 5-DOF + yaw STS3215 arm on a 4-wheel X-omni base, I started selecting the electrical components, power electronics, and onboard sensor suite for one robot. Because we have to build two identical robots, every choice balanced electrical headroom and perception coverage against per-robot cost and vendor stock availability in Canada.

## What we did

#### Drivetrain, compute, and actuation electronics

- **Compute split (Raspberry Pi 5 + ESP32-S3):** Paired a Raspberry Pi 5 (5 V / 5 A) for high-level planning, perception, and ROS 2 with a Freenove ESP32-S3 development board (16 MB Flash, $35.95 CAD for a 2-pack—covering both robots) to handle deterministic low-level wheel PWM, quadrature encoder counting, IMU polling, and power safety logic.
- **Wheel motors & omni wheels:** Selected four **DFRobot FIT0186** 12 V geared DC motors ($26.12 CAD each, 7 A stall) paired with four **100 mm double-plastic omni wheels** ($36.04 CAD each). Each motor's 700 CPR encoder yields ~2,797 counts per output shaft revolution in full quadrature—roughly 0.09 mm linear resolution—giving solid wheel odometry. We chose 90° omni wheels over 45° mecanum wheels for cleaner X-drive omnidirectional kinematics.
- **Motor drivers:** Picked two **DFRobot DFR0601** dual-channel 12 A DC motor drivers ($43.63 CAD each; two motors per board), evaluated against the Cytron Shield-MDD10 as an alternative.
- **Arm servos & bus controllers:** Six **Feetech STS3215** servos (12 V, 2.7 A stall; $225.90 CAD/robot, targeted for sponsorship) driven through a **Waveshare serial servo control board** ($17.00 CAD each—budgeted two per robot so we have an immediate spare on hand).

#### Sensor suite selection

Following our obstacle-coverage trade-off, we avoided expensive 3D LiDARs (~$700+ per unit with stock risk) and assembled a layered sensing suite that meets our static mapping, dynamic obstacle avoidance, and grasping requirements at a fraction of the cost:

- **2D 360° LiDAR:** **SLAMTEC RPLiDAR** ($98.57 CAD, 5 V / 0.23 A). At 2 m range, adjacent scan points are ~2 cm apart—dense enough for 2D mapping, localization, and spotting the teammate's base.
- **3D close-range obstacle ring:** Eight **Pololu VL53L7CX** multizone ToF sensors ($28.50 CAD each, $228.00 CAD total; 3.3 V, 0.1 A each / 0.8 A total) arranged around the chassis perimeter to provide vertical and horizontal close-range coverage above and below the 2D LiDAR scan plane.
- **IMU:** **BNO055** 9-DOF IMU ($50.00 CAD). We already have driver experience from RoboCup and own one unit on hand, so we only need to purchase one more for the second robot.
- **Wrist RGB-D camera:** **Intel RealSense** mounted at the end-effector for grasping point clouds; we already have one unit and left the second unit open on the initial BOM while checking availability.
- **Current monitoring:** **INA226** I2C bidirectional current sensor ($13.69 CAD for a 2-pack) to measure pack current draw and monitor battery health.

#### Power electronics and protection

- **Regulated 5 V rails:** Two **DROK waterproof DC-DC buck converters** (11–90 V input to 5 V / 6 A output, 95% efficiency, $24.00 CAD each) so the compute rail (RPi 5 + ESP32-S3) and sensor rail stay isolated.
- **Reverse-polarity & overcurrent protection:** **Pololu 25 A ideal diode module** (4–60 V / 25 A, $12.00 CAD) on the battery input, backed by a **Nilight 120-piece blade fuse kit** (5 A – 30 A with 10 inline holders, $23.00 CAD).
- **Actuator safety cutoff:** **12 V 30 A SPDT relay** ($8.00 CAD) paired with a **Genmitsu push-button E-stop switch** ($13.99 CAD) so power to all motors and servos can be killed instantaneously without rebooting the Raspberry Pi.

#### Preliminary per-robot electrical & drive BOM (CAD)

| Category | Key components | Est. subtotal (CAD) |
| :--- | :--- | :---: |
| Mobile base & arm electronics | RPi 5, 6× STS3215, 2× Waveshare boards, 4× FIT0186, 2× DFR0601, 4× 100 mm omni wheels, ESP32-S3 | $1,231.75 ($1,005.85 w/o servos) |
| Sensors | SLAMTEC RPLiDAR, 8× VL53L7CX ToF, BNO055 IMU, INA226 current monitor (wrist camera TBD) | $390.26 |
| Power distribution | 2× DROK 5 V / 6 A bucks, 25 A ideal diode, 30 A relay, fuse kit, E-stop (battery TBD) | $104.99 |
| **Subtotal (excl. wiring & battery)** | | **$1,727.00 ($1,501.10 w/o servos)** |

## Next steps

- Finalize wiring consumables (cables, connectors, silicone wire) and lock the complete BOM
- Lay out the full power distribution and communication architecture diagram showing how every board, sensor, and actuator connects
