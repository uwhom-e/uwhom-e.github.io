---
title: "Designing the Cycloidal Gearboxes"
date: 2026-11-23
summary: "Modeled the Base Yaw (12:1), Shoulder Pitch (16:1), and Elbow Pitch (10:1) single-stage PAHT-CF cycloidal gearboxes in Onshape using a nested-bearing rotating-outer-ring architecture."
tags: ["mechanical", "design"]
---

**Author:** David · Nov 16 – 23

## Overview

This week I designed the three high-torque proximal gearboxes for the arm—**Base Yaw**, **Shoulder Pitch**, and **Elbow Pitch**—in Onshape. All three joints use a unified **single-stage, nested-bearing, rotating-outer-ring ("Fix 2") cycloidal architecture** printed in **PAHT-CF** with pressed hardened steel dowel pins and steel ball bearings, driven by **Feetech STS3215** servos.

## What we did

#### Unified "Fix 2" cycloidal gearbox architecture

Early packaging checks showed that a traditional rotating-output-carrier cycloidal layout caused tight radial interference between the output pins and the large output support bearing. Switching to the **rotating-outer-ring ("Fix 2")** layout solved both packaging and torque ratio at once:

- **Stationary inner output pins, rotating outer ring:** Holding the inner output pins fixed to the stationary base/clevis and taking output from the outer ring-pin housing yields a true external reduction of **(N + 1):1** for a single cycloidal disc with `N` lobes and `N + 1` ring pins, rotating in the **same direction** as the servo shaft.
- **Radially nested output bearing:** The thin-section steel output support bearing sits radially *outside* the stationary output pins and *inside* the rotating outer ring pins, maintaining at least **3.0–3.5 mm** of solid PAHT-CF wall on both sides of the bearing.
- **Shaft load isolation:** Each gearbox uses a single PAHT-CF cycloidal disc driven by an eccentric shaft supported at both ends (bottom input bearing + top pilot bearing), isolating the STS3215 output shaft from radial and cantilevered arm bending moments.
- **Print clearances for PAHT-CF:** Because carbon-fiber nylon absorbs ambient moisture and swells ~0.3–0.6%, I built parametric radial clearances of **0.12 mm** on the cycloidal spline profile and **0.08 mm** (+0.16 mm diameter) on the output pin holes directly into the Onshape FeatureScript geometry, with PTFE/silicone grease planned for assembly.

#### Gearbox sizing & torque summary

Assuming a conservative **60% running efficiency** (50% breakaway) for greased PAHT-CF discs sliding on pressed steel dowel pins with steel ball bearings:

| Joint | Lobes (`N`) / Ring Pins | External Ratio (Total w/ 345:1) | ±7 Turn Travel | Output / Eccentric Bearings | Peak Static Load | Cont. / Stall Capacity (η = 60%) |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: |
| **Base Yaw** | 11 / 12 × Ø6 mm | **12:1** (4,140:1) | ±210° | `6814-2RS` / `6805-2RS` (alt. `6911`/`6803`) | 8.8 N·m (10 N @ 0.88 m) | 7.1 / 21.2 N·m |
| **Shoulder Pitch** | 15 / 16 × Ø5 mm | **16:1** (5,520:1) | ±157.5° | `6812-2RS` / `6804-2RS` | 9.1–9.5 N·m (gravity) | 9.4 / 28.3 N·m |
| **Elbow Pitch** | 9 / 10 × Ø4 mm | **10:1** (3,450:1) | ±252° | `6810-2RS` / `6802-2RS` | ~3.0 N·m (gravity) | 5.9 / 17.7 N·m |

Because the STS3215 only retains single-turn (0–360°) position across power cycles, all three geared joints are also being laid out for startup **homing limit switches** (plus a ±170° mechanical hard stop on Base Yaw to protect the cable harness).

#### Initial CAD renders

##### Base Yaw gearbox (12:1)

The Base Yaw assembly mounts centrally onto the mobile base via a 4-tab base flange (blue), with bolted outer housing halves (gray/orange) and dual parallel mounting rails on the top output cap to seat the shoulder clevis plates. At 12:1, it hits ~0.30–0.34 m/s slewing speed while using internal gearbox friction to help hold static 10 N lateral co-carry loads.

![Initial Onshape CAD of the 12:1 Base Yaw cycloidal gearbox with 4-tab mounting flange and top shoulder-clevis rails](./2026-11-23-base-yaw-gearbox-initial.png)

##### Shoulder Pitch gearbox (16:1)

The Shoulder Pitch joint takes the highest continuous gravity torque (~9.1–9.5 N·m at full horizontal extension). The initial CAD pairs dual stationary A-frame clevis plates (purple/blue, holding 8 stationary output pins) with a 16-pin rotating outer housing (orange/gray) that transitions directly into an integrated square clamping socket at the top for the 0.50 m upper arm link.

![Initial Onshape CAD of the 16:1 Shoulder Pitch cycloidal gearbox showing the dual stationary clevis plates, nested bearing, 16-pin rotating outer housing, and upper-arm socket](./2026-11-23-shoulder-pitch-gearbox-initial.png)

##### Elbow Pitch gearbox (10:1)

The compact 10:1 Elbow Pitch gearbox (~90–94 mm outer diameter) drives the 0.26 m forearm with ample continuous margin (~51% utilization under gravity). The stationary side (purple/blue, 6 output pins) integrates the clamping socket for the upper arm, while the 10-pin rotating outer housing (orange/gray) forms the mounting body for the forearm link.

![Initial Onshape CAD of the 10:1 Elbow Pitch cycloidal gearbox with stationary upper-arm socket and 10-pin rotating forearm housing](./2026-11-23-elbow-pitch-gearbox-initial.png)

#### Parallel procurement update

On November 23 we also placed our Wave 2 sensor and hardware orders—splitting the eight **Pololu VL53L7CX** ToF sensors across RobotShop ($191.33 CAD, including 4× motor shaft mounting hubs) and DigiKey ($146.09 CAD)—bringing cumulative project spend to **$1,217.26 CAD** of our $3,435.00 CAD budget ($2,217.74 CAD remaining).

## Next steps

- Finalize internal bearing retention caps, bolt patterns, and axial preload details on all three cycloidal gearboxes
- Design the direct-drive wrist and parallel-jaw gripper in Onshape
- Prepare the mechanical and electrical sections of the Final Design Presentation (FDP)
