---
title: "Mechanical Feasibility and Gearbox Research"
date: 2026-10-12
summary: "Researched arm-on-mobile-base mechanics, gearbox architectures, material limits, and tipping constraints following the pivot to bimanual manipulation."
tags: ["mechanical", "research", "design"]
---

**Author:** David · Oct 5 – 12

## Overview

Following the team's pivot to two independent single-arm mobile robots working together as a bimanual system, I spent this week researching the mechanical fundamentals of putting a multi-DOF robotic arm on a compact holonomic mobile base. Before jumping into CAD, the goal was to identify the key failure modes—actuator torque limits, gearbox trade-offs, base stability, thermal limits, and homing—so our sizing calculations and decision matrices start from realistic constraints.

## What we did

#### Gearbox architecture research

A direct-drive serial-bus servo arm (similar to the SO-101 reference) cannot handle our co-carry requirements: holding 0.3–0.5 kg at ~0.5 m reach requires roughly 4.5 N·m or more at the shoulder, and sustaining a 10 N lateral force during co-carry overwhelms a direct-drive yaw joint. With low-cost 12 V serial bus servos like the Feetech STS3215 (~0.98 N·m continuous, 2.94 N·m stall), the proximal joints need external mechanical reduction. I compared the realistic gearbox options for a student-built, 3D-printable arm:

| Gearbox type | Typical single-stage ratio | Backlash | Pros | Cons / feasibility risks |
| :--- | :---: | :---: | :--- | :--- |
| **Spur / helical stage** | 3:1 – 5:1 | Moderate–high | Simple to print and model | Large radial footprint for >10:1; requires multi-stage stacking |
| **Printed planetary** | 3:1 – 10:1 | Moderate (~0.5°+) | Compact coaxial layout; easy to check with Lewis tooth bending | Ratios above 10:1 need two stages, increasing length, mass, and backlash |
| **Single-stage cycloidal** | 10:1 – 20:1 | Low | High single-stage reduction, load shared across many pins, high shock tolerance | Tighter print tolerances, sliding friction unless greased with steel pins/bearings |
| **Belt / pulley** | 3:1 – 6:1 | Low (tensioned) | Quiet, allows remote motor placement | Bulky for >10:1; requires tensioning hardware and wide pulleys |
| **Harmonic / strain wave** | 30:1 – 100:1 | Very low | Compact and near-zero backlash | Too expensive off-the-shelf; 3D-printed flexsplines suffer rapid fatigue |

**Takeaway:** Printed planetary and single-stage cycloidal gearboxes are the two viable paths for the high-torque proximal joints (base yaw, shoulder pitch, elbow pitch), while keeping the distal wrist and gripper direct-drive (1:1) saves critical mass at the tip of the arm. Between planetary and cycloidal, single-stage cycloidals stand out when ratios push past 10:1 because they avoid two-stage stackup and absorb impact loads better during co-carry contact.

#### Key feasibility checks for a mobile manipulator

- **Base tipping happens before parts break.** On a 3-wheel Kiwi base at 0.15 m wheel radius, the worst-case tipping edge is only 75 mm from the center—meaning the arm tips at roughly 1 N of lateral force when extended. Base geometry (3-wheel Kiwi vs. 4-wheel X omni), wheel-circle radius, and low-mounted ballast have to be sized jointly with arm reach and payload.
- **Heat deflection rules out standard filaments.** STS3215 servos cut out around 70 °C, so any gearbox housing or structural mount bolted directly to a servo needs a heat deflection temperature (HDT) of at least 80 °C. Standard PLA and PETG (69 °C HDT) fail this filter, pushing us toward engineering filaments such as PAHT-CF, PA6-GF, PET-CF, or PPA-CF for load-bearing, servo-adjacent parts.
- **Backlash dominates positioning error.** Early rough estimates showed that joint backlash (~0.5°–1° per stage) contributes far more to tip positioning error than elastic bending of the links, making bearing support and tight print tolerances more impactful than chasing ultra-stiff link cross-sections.
- **Multi-turn homing and cable stops.** Serial bus servos like the STS3215 support multi-turn positioning (±7 turns) for geared joints, but they do not retain turn count across a power cycle—only the single-turn 0–360° magnetic angle. Any geared joint will therefore need a homing limit switch on startup, plus a physical hard stop on base yaw to protect the wiring harness.

## Next steps

- Formalize the mechanical requirements and run coupled MATLAB trade studies across DOF count, link lengths, actuators, materials, and base layout
- Build the weighted decision matrices for the Preliminary Design Presentation (PDP)
