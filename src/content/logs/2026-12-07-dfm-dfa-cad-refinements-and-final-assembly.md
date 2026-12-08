---
title: "DFM/DFA CAD Refinements and Finalized Robot Assembly"
date: 2026-12-07
summary: "Refined the full Onshape assembly for DFM, DFA, and cost efficiency—upgrading to 2020 aluminum extrusion links, steel bearings/dowels, modular base internals, and clean wrist-camera integration."
tags: ["mechanical", "design"]
---

**Author:** David · Nov 30 – Dec 7

## Overview

Before locking our hardware freeze for fabrication, I spent this week running a full **Design for Manufacturing (DFM), Design for Assembly (DFA), and cost-efficiency pass** across the entire robot CAD. Several changes came straight out of print-bed, tolerance, stiffness, and assembly checks—simplifying how the arm and mobile base bolt together while cutting expensive filament usage and improving mechanical reliability.

## What we did

#### Key DFM / DFA and cost-efficiency changes

1. **Switched arm links from printed PAHT-CF/PPA-CF tubes to 2020 aluminum extrusion:** Printing two-half bolted square tubes for a 0.50 m upper arm would have required staggered print-bed splices, expensive carbon-fiber filament, and high assembly bolt counts. Replacing both links with off-the-shelf **2020 aluminum extrusion** (6063-T5/T6; ~460 mm cut for `L1 = 0.50 m`, ~230 mm cut for `L2 = 0.26 m`) seated into **35–40 mm deep PAHT-CF clamping sockets** with dual M5 T-nuts:
   - Cut filament cost and print time dramatically
   - Increased bending stiffness by **~28%** (`EI ≈ 476 N·m²`), holding elastic tip deflection to **~3.1 mm** under a 10 N side load
   - Eliminated long-term gravity creep and moisture-dependent stiffness loss
   - Simplified wire management via external snap-in T-slot cable clips
2. **Standardized on steel ball bearings and hardened steel dowel pins:** Upgraded away from plastic bearings and aluminum pins across all three cycloidal gearboxes. This added negligible gravity torque (<5% at the elbow, 0% at base yaw and shoulder) while boosting gearbox efficiency by **~15–20%**, reducing backlash, and preventing aluminum-oxide abrasive wear against PAHT-CF.
3. **Finalized mobile base internal packaging and sensor mounts:** Reworked the 4-quadrant mobile base so every electrical and mechanical subassembly has a dedicated mounting feature rather than ad-hoc brackets:
   - Added enclosed rectangular **motor clamp blocks** for all four DFRobot FIT0186 drive motors
   - Added a dedicated **central Base Yaw servo cradle** and alignment bosses tying the four bottom quadrants together
   - Integrated **eight perimeter mounting brackets** on the top deck for the Pololu VL53L7CX ToF sensor ring
   - Cut clean **wire-routing slots** and a central pass-through cutout into the top deck so motor, sensor, and arm harnesses route cleanly without pinching when the top plate bolts down

![Exploded inside view of the finalized 4-omniwheel mobile base showing the four FIT0186 motor clamp blocks, central yaw servo cradle, perimeter VL53L7CX ToF mounts, RPLiDAR, and top-deck cable routing slots](./2026-12-07-mobile-base-inside-finalized.png)

4. **Compacted the direct-drive wrist and integrated the RealSense wrist camera:** Streamlined the 2020-to-wrist clamping socket and direct-drive STS3215 wrist pitch/roll clevis brackets to trim overhang length and distal mass, and integrated a rigid top mount for the **Intel RealSense** RGB-D camera directly onto the rack-and-pinion gripper body with unobstructed downward/forward sightlines over the serrated jaws.

![Close-up of the finalized 2020 aluminum forearm socket, direct-drive 2-DOF STS3215 wrist, top-mounted RealSense RGB-D camera, and rack-and-pinion parallel gripper](./2026-12-07-wrist-gripper-finalized.png)

#### Finalized full-robot assembly

Completed top-level assembly mates, joint travel checks, and collision/interference verification across the full robot (`~0.88 m` total horizontal reach, `450 mm` wheel-to-wheel X-drive base, `12:1` Base Yaw / `16:1` Shoulder Pitch / `10:1` Elbow Pitch / `1:1` Wrist & Gripper):

![Isometric view of the finalized 5-DOF + yaw mobile manipulator assembly in Onshape](./2026-12-07-full-robot-isometric-finalized.png)

#### Budget checkpoint

On December 1 we placed our DigiKey order for the **Raspberry Pi 5 (8 GB)** and power adapter (**$313.81 CAD**), bringing total procurement spend so far to **$1,531.07 CAD** out of **$3,435.00 CAD** (**$1,903.93 CAD** remaining for bearings, steel dowels, 2020 extrusion, PAHT-CF filament, batteries, and Robot 2 hardware).

## Next steps

- Export STLs for the finalized mobile base quadrants, PAHT-CF cycloidal gearboxes, clamping sockets, and gripper housing and kick off 3D printing
- Order the standardized steel bearings (`68xx`/`69xx-2RS`), hardened steel dowel pins, 2020 aluminum extrusion, and fasteners for Robot 1 assembly
- Bench-test the first printed cycloidal gearbox for clearance, backlash, and homing switch repeatability before full arm assembly
