---
title: "2D Global Map and AMCL Localization"
date: 2026-11-23
summary: "Built the map-once, localize-per-robot pipeline in the sim: a lidar map of the doorway scene, and AMCL to place each robot on it."
tags: ["software", "perception", "testing"]
---

**Author:** Tong · Nov 17 – 23

## Overview

I worked on mapping and localization this week. The plan is to build the map once, then have each robot localize against it with Adaptive Monte Carlo Localization (AMCL) from a rough starting pose.

## What we did

**2D map**

- Added a `doorway` scene to the sim, the two-room layout from the path planner. The sim also publishes a sim-truth map of the walls, pillar and stands, so mapping can be scored
- Mapping runs `slam_toolbox` on the lidar and odometry as a setup step. The map being built stays on its own topic, and Nav2's `map_server` serves the finished map to everything else
- A mapping run drives one robot about 32 m through both rooms, saves the map, and scores it against the truth map

**Localization**

- One Nav2 AMCL per robot, with the omnidirectional motion model. A node of ours sends AMCL the rough starting pose once odometry is running, and publishes `/rN/pose` at the odometry rate by combining AMCL's latest correction with each odometry message
- A localization run drives one robot about 25 m through the door and back, and compares the pose to the true pose

## Results

- **Mapping:** on seeds 0 and 6, at least 99.7% of the mapped walls are within 10 cm of a true wall and the doorway stays open
- **AMCL:** the pose matches AMCL's own to a median 0.5 cm. Starting 25 cm and 10° off, it recovers to the same error as from the right pose. Both robots start correctly when launched together
- **Accuracy:** with Nav2's default settings, 9.7 cm and 0.80° at the 95th percentile, against proposed limits of 5 cm and 2°. Tuning the laser and motion noise got it to 6.1 cm, but we're leaving the defaults until we tune properly

## Next steps

- Tune on hardware

