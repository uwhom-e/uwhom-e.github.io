---
title: "Parts Procurement, Budget Tracking, and Preliminary CAD"
date: 2026-11-09
summary: "Tracked $3,435 in project funding, placed the first $879.84 wave of electrical and drive orders, and kicked off preliminary mechanical CAD in Onshape."
tags: ["planning", "electrical", "mechanical", "design"]
---

**Author:** David · Nov 2 – 9

## Overview

With the hardware architecture finalized, this week shifted into execution: organizing our funding pools, placing the first major batch of parts orders so long-lead components arrive on time, and setting up the preliminary mechanical CAD structure in Onshape.

## What we did

#### Budget setup and funding tracker

I set up a centralized finance sheet to track incoming funding and every vendor purchase against our remaining balance. Across three funding sources, we confirmed **$3,435.00 CAD** available for the build:

| Date | Funding source | Amount (CAD) | Running balance (CAD) | Notes |
| :--- | :--- | :---: | :---: | :--- |
| Sep 9, 2026 | Capstone Base Funding | +$750.00 | $750.00 | Core course allocation |
| Oct 31, 2026 | RoboCup (Non-WEEF Funding) | +$1,685.00 | $2,435.00 | Hardware purchased from this pool returns to UW after capstone |
| Nov 3, 2026 | Capstone Alumni Funding | +$1,000.00 | $3,435.00 | Additional prototyping grant |

#### Wave 1 parts procurement

We finalized vendor carts across Amazon, RobotShop, and DigiKey (processed Nov 9–10) totaling **$879.84 CAD**, leaving **$2,555.16 CAD** in the budget for ToF sensors, compute, mechanical hardware, filament, and the second robot:

| Vendor | Amount (CAD) | Items ordered | Sourcing notes |
| :--- | :---: | :--- | :--- |
| **Amazon** | $345.77 | 2× Waveshare servo boards, 2× ESP32-S3, 2× INA226, 2× DROK 5 V bucks, fuse kit, E-stop, Wago 221 kit, 12× 900 mm servo cables, 64 GB microSD, micro-HDMI, 20 AWG wire kit | Grabbed the last 2 packs of 900 mm servo cables in stock |
| **Amazon** | $106.21 | 1× SLAMTEC RPLiDAR | Ordered on Amazon since RobotShop was out of stock |
| **Amazon** | $18.07 | 1× 25 A ideal diode module | Replacement sourced after the Pololu diode became unavailable |
| **RobotShop** | $162.90 | 4× 100 mm double-plastic omni wheels | Core mobile base drivetrain |
| **DigiKey** | $246.89 | 4× DFRobot FIT0186 wheel motors, 2× DFR0601 dual-channel 12 A motor drivers | Bundled with another capstone group's small order ($16.90) to split shipping |
| **Wave 1 Total** | **$879.84** | | **Remaining balance: $2,555.16 CAD** |

We held off on ordering the 8× VL53L7CX ToF sensors, motor shaft mounting hubs, and Raspberry Pi 5 until the next order wave so we could split ToF quantities across RobotShop and DigiKey stock and confirm exact mechanical hub dimensions.

#### Preliminary mechanical CAD setup in Onshape

Started translating our locked mechanical specifications into a parametric Onshape workspace:
- **Vendor STEP library:** Imported reference STEP models for the Feetech STS3215 servo, DFRobot FIT0186 geared motor, 100 mm double-plastic omni wheels, SLAMTEC RPLiDAR, and Intel RealSense so mounting hole patterns and physical clearances are driven by real parts from day one.
- **Chassis master layout:** Laid out the 4-omniwheel X-drive footprint in Onshape, expanding the wheel-to-wheel diameter slightly from the 400 mm nominal PDP target to **450 mm (`R = 225 mm`)** to give adequate radial clearance for the FIT0186 motor bodies, shaft hubs, 100 mm omni wheels, and internal power electronics.
- **Arm kinematic skeleton & parametric gearboxes:** Built master layout sketches for the 0.50 m upper arm, 0.26 m forearm, and ~0.12 m wrist-to-gripper reach (~0.88 m total horizontal reach), and configured our parametric Onshape cycloidal FeatureScript variables (lobe count `N`, ring-pin radius `Rp`, eccentricity `E`, and PAHT-CF moisture-swell print clearances) ready for detailed joint modeling.

## Next steps

- Complete the initial CAD of the 4-omniwheel mobile base chassis (split into printable quadrants with motor mounts and RPLiDAR deck layout)
- Begin detailed CAD of the Base Yaw, Shoulder Pitch, and Elbow Pitch cycloidal gearboxes
