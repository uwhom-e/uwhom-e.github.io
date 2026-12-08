---
title: "Initial Mobile Base CAD Design"
date: 2026-11-16
summary: "Designed the initial 4-omniwheel X-drive mobile base in Onshape, split into four 3D-printable quadrants with top-mounted RPLiDAR placement."
tags: ["mechanical", "design"]
---

**Author:** David · Nov 9 – 16

## Overview

With the master layout and imported vendor STEP models in place, I spent this week modeling the initial **4-omniwheel X-drive mobile base** in Onshape. The focus was establishing the overall structural envelope, making the circular chassis printable on standard desktop 3D printers, positioning the four radial drive motors and 100 mm omni wheels, and reserving clear deck real estate for both the central arm mount and the 2D LiDAR.

## What we did

#### Initial chassis geometry and layout

![Initial Onshape CAD of the 4-omniwheel X-drive mobile base showing the four printable quadrants, radial omniwheel layout, and top-mounted RPLiDAR](./2026-11-16-mobile-base-initial.png)

- **450 mm X-drive footprint:** Sized the wheel-to-wheel diameter to **450 mm (`R = 0.225 m`)** with four **100 mm double-plastic omni wheels** spaced at 90° around the perimeter. Expanding slightly from the 400 mm PDP baseline gave us the radial length needed for the four **DFRobot FIT0186** geared motors and shaft hubs inside the chassis without colliding at the center.
- **Four-quadrant printable split:** Because a 450 mm circular deck exceeds standard 3D-printer build beds, I split both the top deck plate and lower structural tray into **four symmetric quadrants** that bolt together across the seams. This also makes iterating or replacing a damaged corner far faster than reprinting a full chassis.
- **Open-rim lower tray:** Left wide perimeter cutouts between the four wheel positions to reduce print mass and material cost, improve airflow around the motor drivers and buck converters, and leave clean access for wiring during integration.
- **RPLiDAR and central arm reservation:** Mounted the **SLAMTEC RPLiDAR** near the forward edge of the top plate where it gets an unobstructed horizontal scan plane, while leaving the center of the top deck clear for the centrally mounted Base Yaw cycloidal gearbox (keeping arm tipping moments symmetric in all directions).

#### Tipping stability check

With the 450 mm X-drive wheel circle, the four wheel contact patches form a square support polygon whose worst-case tipping edge is the flat side between two adjacent wheels:

- **Tipping lever arm:** `d_tip = R × cos(45°) = 0.225 m × 0.7071 = 0.159 m`
- **Static overturning moment (extended arm + 0.3 kg payload):** ~7.0 N·m about the tipping edge
- **Unballasted restoring moment (5–6 kg base + 0.4 kg yaw mount):** 8.4–10.0 N·m (**1.20–1.43×** static safety factor)

That confirms the base won't tip statically on its own, but a 10 N lateral push at full height adds 8.0–9.5 N·m of tipping moment. We therefore planned room inside the lower tray for **2–3 kg of low-mounted ballast** (targeting ~8 kg total base mass, ~1.8× static safety factor) to keep all four omni wheels planted during braking and co-carry forces.

## Next steps

- Design the three high-torque proximal cycloidal gearboxes (Base Yaw, Shoulder Pitch, and Elbow Pitch) in Onshape
- Revisit the mobile base internals to add enclosed motor clamp blocks, the central Base Yaw servo cradle, 8× VL53L7CX ToF perimeter brackets, and deck wire-routing slots
