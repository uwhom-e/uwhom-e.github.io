---
title: "Finalizing Gearboxes, Gripper CAD, and Final Design Presentation"
date: 2026-11-30
summary: "Finished the cycloidal gearbox assemblies, designed the direct-drive rack-and-pinion parallel gripper, and prepared the Final Design Presentation."
tags: ["mechanical", "design", "planning"]
---

**Author:** David · Nov 23 – 30

## Overview

This week I wrapped up the detailed CAD for all three cycloidal gearboxes, designed the initial **rack-and-pinion parallel-jaw gripper** for the distal end of the arm, and spent the latter half of the week preparing and writing our **Final Design Presentation (FDP)**.

## What we did

#### Completing the cycloidal gearbox assemblies

Finished the remaining mechanical integration details across the Base Yaw (12:1), Shoulder Pitch (16:1), and Elbow Pitch (10:1) gearboxes:
- **Axial retention & moment stiffness:** Added mechanical retention caps and spaced dual output bearing seats so cantilevered loads across the 0.88 m reach cannot lift or tilt the rotating outer ring-pin housing.
- **Link clamping interfaces:** Refined the integrated PAHT-CF square sockets on the shoulder and elbow housings to provide **35–40 mm** of engagement depth with dual spaced M5 bolt holes, ensuring rigid moment transfer into the arm links without relying on single-bolt brackets.
- **Hardware standardization:** Verified pin lengths, press-fit pocket depths, and fastener access for all hardened steel dowel pins (`Ø4 mm`, `Ø5 mm`, `Ø6 mm`) and thin-section steel ball bearings.

#### Direct-drive wrist and rack-and-pinion gripper CAD

To keep distal mass as low as possible—directly protecting our shoulder pitch continuous torque margin—we kept **Wrist Pitch**, **Wrist Roll**, and the **Gripper** at **1:1 direct drive** on STS3215 servos (`0.98 N·m` continuous / `2.94 N·m` stall, comfortably covering the `0.54 N·m` wrist pitch gravity load and `1.2 N·m` peak 10 N lateral load).

For the end-effector, I designed a compact **rack-and-pinion parallel-jaw gripper** in Onshape:

![Initial Onshape CAD of the direct-drive rack-and-pinion parallel gripper showing the enclosed servo housing, miniature linear rail, spur pinion drive, and serrated parallel fingers](./2026-11-30-gripper-initial.png)

- **Parallel motion via miniature linear rail:** Rather than a four-bar linkage (whose jaws arc inward and lose parallelism across different object thicknesses), the gripper uses a single centrally mounted STS3215 driving a **spur pinion** that meshes simultaneously with **two opposing linear racks**. Both racks ride on dual carriages along a miniature linear guide rail (visible inside the housing), keeping the jaws strictly parallel with low friction and minimal slop.
- **Modular serrated fingers:** Modeled contoured red jaw fingers with serrated vertical gripping ribs and side lightening pockets, bolted cleanly to the gray jaw carriers. Separating the fingers from the rack carriages lets us swap jaw lengths or print TPU/compliant gripping pads later for co-carrying cardboard tubes, foam boards, and smaller handover objects.
- **Compact enclosed body:** Wrapped the servo and rack-and-pinion transmission in a chamfered protective housing to keep fingers and cables away from the meshing gear teeth while leaving a flat top deck ready for the wrist-mounted Intel RealSense camera.

#### Final Design Presentation (FDP) preparation

Put together the mechanical and electrical design review package for the Final Design Presentation:
- Assembled updated Onshape renders and cross-sections of the mobile base, the three "Fix 2" cycloidal gearboxes, and the rack-and-pinion gripper.
- Summarized our torque, efficiency (60% running / 50% breakaway), link deflection, and mobile base tipping/ballast calculations in a clear verification table against every project requirement.
- Presented our finalized electrical power distribution schematic (30 A fuse → ideal diode → INA226 → split 5 V bucks + E-stop/ESP32-controlled 30 A actuator relay + 14–16 AWG servo power trunk) alongside our live procurement and budget status (**$1,217.26 CAD** spent of **$3,435.00 CAD**).

## Next steps

- Run a full DFM/DFA and cost-efficiency review across the CAD assembly before freezing parts for 3D printing and hardware fabrication
- Finalize mobile base internal mounts (motor clamps, ToF brackets, yaw servo cradle, wire-routing slots) and integrate the RealSense camera onto the wrist/gripper assembly
- Order the Raspberry Pi 5 and remaining mechanical fasteners/bearings
