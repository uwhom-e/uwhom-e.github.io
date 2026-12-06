---
title: "Perception Architecture and Local Odometry"
date: 2026-11-16
summary: "Took on vision for the perception stack, wrote the perception architecture, and built the local odometry node."
tags: ["software", "design", "perception"]
---

**Author:** Tong · Nov 10 – 16

## Overview

At the Nov 3 meeting my action item was perception. This week I wrote the perception architecture and built its first piece, local odometry.

## What we did

**Perception architecture.** The doc covers how raw sensor data becomes navigation, task, and grasping inputs. It assumes the room's structure is static with transient obstacles, and that onboard compute is limited, so instead of one monolithic 3D semantic map, each output is tailored to what uses it.

- Always running: **local odometry** (wheel encoders and IMU in an EKF), a **2D global map** from the 360° lidar for path planning, and a **3D local map** from the 8 ToF sensors for dynamic obstacles
- On demand: **object search**, which only runs segmentation when the "find" node asks, and **grasp points**, which need a point cloud from the wrist camera instead of a waypoint
- The LLM is called once to generate the task graph with conditional nodes, and those conditions are evaluated deterministically at runtime

**Local odometry node.** It fuses the wheel encoders and the IMU with `robot_localization` and publishes `/rN/odom` and the `rN/odom → rN/base_link` transform.

- A wheel node turns the four wheel encoders into body velocity. Four wheels measure three motions, so the leftover error shows when the wheels slip
- The IMU gives heading, z turn rate and x/y acceleration. Roll and pitch are only used to remove gravity. The raw magnetometer isn't used, because we expect the BNO055 to run in NDOF mode, where its orientation already includes it

**Sim setup.** Added the simulated sensors, a wheeled base under the arm, and a switch that lets perception replace one sim-truth output at a time. Existing workflows keep working without perception.

## Next steps

- Implement the localization algorithm

