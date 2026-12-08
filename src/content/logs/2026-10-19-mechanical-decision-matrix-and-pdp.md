---
title: "Mechanical Decision Matrices and PDP Preparation"
date: 2026-10-19
summary: "Evaluated degrees of freedom, arm link lengths, actuators, and mobile base geometry in weighted decision matrices and wrote the mechanical sections of the Preliminary Design Presentation."
tags: ["mechanical", "design", "planning"]
---

**Author:** David · Oct 12 – 19

## Overview

Building on last week's feasibility study, I ran a structured set of mechanical decision matrices to lock down the robot's core architecture for our Preliminary Design Presentation (PDP). Because arm geometry, actuator torque, and mobile base stability are tightly coupled, we solved four decisions in dependency order — **Degrees of Freedom → Arm Link Lengths → Actuators → Mobile Base** — and checked how sensitive each winner is to criteria weight changes before writing the PDP slides.

## Methodology & Hard Constraints

Every candidate option had to pass four non-negotiable gates before being scored:
- **Moving payload:** ≥ 0.3 kg while both the arm and mobile base are moving
- **Loaded tip speed:** ≥ 0.30 m/s in the slowest required pose
- **Co-carry & braking load:** withstand 10 N lateral force at the gripper tip alongside 2.5 m/s² base acceleration without tipping
- **Thermal limit:** parts bolted directly to a servo must have heat deflection temperature (HDT) ≥ 80 °C

Passing options were scored from **0** (at the constraint limit) to **5** (at the design target) across weighted criteria, with weight-sensitivity checks verifying how much a weight would need to shift to flip the winning choice.

## Decision Matrices

#### 1. Degrees of Freedom — Selected: 5-DOF (Planar + Base Yaw)

We compared a 5-DOF arm (base yaw, shoulder pitch, elbow pitch, wrist pitch, wrist roll) against adding shoulder roll (6-DOF) or both shoulder roll and wrist yaw (7-DOF). While extra DOFs improve 3D orientation versatility, each additional geared joint adds mass, cost, wiring complexity, and cumulative backlash at full reach.

| Criterion | Weight | 5-DOF (Planar + Yaw) | 6-DOF (+Shoulder Roll) | 7-DOF (+Wrist Yaw) |
| :--- | :---: | :---: | :---: | :---: |
| Must: 0.3 kg moving payload | must | Pass (0.46 kg) | Pass (0.42 kg) | Pass (0.35 kg) |
| Reachability & orientation versatility | 25% | 1.25 (2.0) | 4.00 (4.20) | 5.00 (5.00) |
| Tip error at full stretch (35 → 15 mm) | 20% | 3.43 (22.9 mm) | 2.30 (25.8 mm) | 1.80 (27.8 mm) |
| Actuator & joint hardware cost | 20% | 3.92 ($304) | 2.96 ($352) | 2.00 ($400) |
| Sustained sideways co-carry force | 15% | 2.10 (14.2 N) | 0.40 (10.8 N) | 0.10 (10.2 N) |
| Mechanical, wiring & IK simplicity | 10% | 4.40 (4.50) | 2.50 (3.00) | 0.62 (1.50) |
| Arm mass (1.8 → 0.8 kg) | 10% | 4.56 (0.89 kg) | 1.47 (1.45 kg) | 1.00 (1.60 kg) |
| **Weighted Score (0–5)** | | **2.92 (Selected)** | **2.27** | **1.75** |

Because each arm sits on a holonomic mobile base, the base itself provides planar positioning and heading flexibility, making 5-DOF the cleanest, lightest, and stiffest choice.

#### 2. Arm Link Lengths — Selected: 0.50 m Upper Arm / 0.26 m Forearm

Swept five upper-arm (`L1`) and forearm (`L2`) pairs (with shoulder pivot 0.22 m above the floor on a 0.15 m base and 0.12 m wrist-to-grasp offset) against reaching every target from the floor up to 0.8 m height at 0.5 m horizontal reach:

| Criterion | Weight | 0.46 / 0.22 m | 0.46 / 0.26 m | **0.50 / 0.26 m** | 0.50 / 0.30 m | 0.54 / 0.30 m |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Must: reach floor to 0.8 m at 0.5 m out | must | Fail | Pass | **Pass** | Pass | Pass |
| Must: 0.3 kg payload & ≥ 0.30 m/s tip | must | — | Fail (0.29 m/s) | **Pass (0.30 m/s)** | Fail (0.28 m/s) | Fail (0.29 m/s) |
| Tip error at full stretch | 35% | — | 5.0 (15.1 mm) | **4.7 (16.0 mm)** | 4.3 (17.0 mm) | 4.0 (17.9 mm) |
| Loaded tip speed (slowest pose) | 25% | — | 0.0 (0.29 m/s) | **0.0 (0.30 m/s)** | 0.0 (0.28 m/s) | 0.0 (0.29 m/s) |
| Moving / holding payload | 20% | — | 4.0 (0.46 kg) | **3.9 (0.46 kg)** | 3.8 (0.45 kg) | 3.7 (0.45 kg) |
| Arm mass | 20% | — | 4.1 (1.09 kg) | **3.9 (1.11 kg)** | 3.7 (1.13 kg) | 3.5 (1.15 kg) |
| **Weighted Score (0–5)** | | Excluded | Excluded | **3.21 (Selected)** | Excluded | Excluded |

**0.50 m / 0.26 m** is the only length combination that passes both workspace reach and the 0.30 m/s tip speed gate, so no reweighting alters the outcome.

#### 3. Actuators — Selected: Feetech STS3215 on All Joints

Compared using **Feetech STS3215** servos across all six joints (with single-stage cycloidal gearboxes on proximal joints) against higher-tier **Feetech HLS3960** servos (which add current-mode torque control and higher speed at ~4× the price):

| Criterion | Weight | **STS3215 (Selected)** | HLS3960 |
| :--- | :---: | :---: | :---: |
| Must: reach, ≥ 0.3 kg payload, ≥ 0.30 m/s tip | must | Pass (0.46 kg, 0.30 m/s) | Pass (0.81 kg, 0.99 m/s) |
| Actuator cost per robot (6 servos) | 60% | **5.0 ($168)** | 2.0 ($696) |
| Payload (lower of moving & holding) | 15% | **4.0 (0.46 kg)** | 5.0 (0.81 kg) |
| Torque & force control (current mode) | 10% | **0.0 (no)** | 5.0 (yes) |
| Loaded tip speed (slowest pose) | 15% | **0.0 (0.30 m/s)** | 5.0 (0.99 m/s) |
| **Weighted Score (0–5)** | | **3.60** | **3.22** |

Because we are building two identical robots under a tight capstone budget, cost dominates; the STS3215 remains ahead unless cost weighting drops below 54%, force control rises above 16%, or tip speed rises above 21%.

#### 4. Mobile Base — Selected: 4-Wheel X Omni (r = 0.20 m)

Evaluated 3-wheel Kiwi and 4-wheel X-omni layouts across wheel-circle radii, computing the minimum ballast needed to resist 10 N lateral tip force and 2.5 m/s² acceleration:

| Criterion | Weight | Kiwi r 0.15 m | Kiwi r 0.20 m | Kiwi r 0.25 m | 4-Wheel X r 0.15 m | **4-Wheel X r 0.20 m** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Must: 10 N & 2.5 m/s², ballast ≤ 6 kg | must | Fail (8.6 N @ 8 kg) | Pass (5.4 kg) | Pass (2.8 kg) | Pass (4.0 kg) | **Pass (1.0 kg)** |
| Footprint (wheel circle diameter) | 50% | — | 5.0 (0.40 m) | 3.3 (0.50 m) | 5.0 (0.30 m) | **5.0 (0.40 m)** |
| Robot mass with ballast | 50% | — | 2.9 (12.5 kg) | 5.0 (9.9 kg) | 3.6 (11.7 kg) | **5.0 (8.7 kg)** |
| **Weighted Score (0–5)** | | Excluded | 3.96 | 4.17 | 4.29 | **5.00 (Selected)** |

The **4-wheel X omni at r = 0.20 m** scores a perfect 5.00 — it is the lightest layout that passes the tipping constraint and hits the 0.40 m footprint target cleanly, making it completely insensitive to weight changes. Supporting filament checks also confirmed **PAHT-CF** as the top printed gearbox material (170 °C HDT, low moisture uptake compared to PA6) and ruled out PETG HF (69 °C HDT) on servo-adjacent structural parts.

#### PDP Presentation Preparation

Spent the second half of the week turning these MATLAB study outputs and decision matrices into the mechanical section of the Preliminary Design Presentation deck:
- Organized the four sequential decision slides with clear pass/fail gates, weighted scores, and robustness callouts.
- Added the workspace reach plot and summary slide highlighting the locked preliminary build (**0.46 kg** moving payload, **0.30 m/s** slowest loaded tip speed, **$168** in arm servos per robot, **4-wheel X-omni base**).
- Rehearsed the mechanical presentation flow alongside the software and perception sections with the team.

## Next steps

- Select specific electrical components, power electronics, wheel drive hardware, and onboard sensors that fit the locked mechanical envelope and budget
- Build out the per-robot bill of materials (BOM) and electrical power budget
