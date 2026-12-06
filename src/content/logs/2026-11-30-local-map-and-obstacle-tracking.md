---
title: "Rolling 3D Local Map and Obstacle Tracking"
date: 2026-11-30
summary: "Built a rolling 3D map from the ToF sensors, and an obstacle tracker on top of it that gives the controller each moving obstacle's position and velocity."
tags: ["software", "perception", "testing"]
---

**Author:** Tong · Nov 24 – 30

## Overview

The 2D lidar map only shows the static layout, so the robots need something to respond to dynamic obstacles as per the constraints. This week I built a rolling 3D map from the eight ToF sensors, and a tracker that turns moving obstacles into tracks with a position and velocity.

## What we did

**Rolling 3D local map**

- A 4 × 4 m window around the robot, from 5 cm to 1 m high, in 5 cm cells. It's built only from the ToF readings
- Each reading is placed using the transform at its own timestamp. Cells stay fixed in the odometry frame, and expire 1 s after they were last detected

**Obstacle tracking**

- Takes fresh ToF points, removes the ones on the static map and on the teammate robot, and groups the rest that are within 0.3 m
- Each group is tracked with a constant-velocity Kalman filter. A track is confirmed after 3 sightings within 0.5 s and dropped 0.5 s after the last
- Publishes `/rN/obstacles`: an ID, the position and velocity with covariance, and the visible points. Users such as the ADMM controller can fit heir own shapes to the points
- Added RViz markers (ID, speed, velocity arrow, forecast positions) and a walker that crosses the scene for testing

## Results

- **Local map:** each of the 8 sensors saw the pillar in its own sector, and 0 of 28,929 cells were more than 10 cm from something real
- **Tracking a walker** crossing at 0.8 m/s, with the tracker on its own: one ID throughout, a median speed of 0.70 m/s, a direction within 3° (median), and no false tracks

## Known limits

- Speed reads about 12% low on a person passing by
- Long, partly seen objects get spurious speeds and several IDs
- In the doorway scene, tracks can appear on walls and the pillar when driving close to them

