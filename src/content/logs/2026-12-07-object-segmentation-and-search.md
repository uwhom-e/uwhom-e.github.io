---
title: "Object Segmentation and Object Search"
date: 2026-12-07
summary: "Built the two camera services the planner needs: segmenting an object for grasping, and searching for labelled objects for the find skill."
tags: ["software", "perception", "testing"]
---

**Author:** Tong · Dec 1 – 7

## Overview

The last part of the perception stack is the wrist camera. This week built two services on it: **segmentation** gives the grasp planner an object's points, and **search** lets the "find" skill look for objects by name.

## What we did

**Object segmentation (grasping)**

- The request is a label, such as "orange box", plus the time window of the scan. It returns the object's points with normals, nearby points, the support plane, the camera poses and the pose covariance
- Computer vision is a plug in module - for simplicity, just a simple color detector for now
- Perception decides whether it found the object. It only returns one when it's confident, and otherwise says to scan again
- Added depth noise to the sim camera

**Object search (find)**

- The "find" skill moves the robot and camera, then asks for one or more labels. Perception returns a label and an upright box in `map` for each object it found
- Perception owns the confidence thresholds
- One node now serves both services from the same frame buffer
- The sim got labelled objects (a green cylinder and a blue box) and a truth version of the search to compare against

## Results

With sensor noise, seeds 0–2, using the sim's own robot pose:

|                                     | Result                                                                    |
| :---------------------------------- | :------------------------------------------------------------------------ |
| Segmentation, "orange box"          | Found on all 3 seeds, median 0.2 mm from the true payload, largest 1.9 mm |
| Segmentation, wrong labels          | "orange cylinder" and "blue box" not found, "purple box" unknown          |
| Segmentation time                   | About 1.1 s per request                                                   |
| Search, green cylinder and blue box | Found on all 3 seeds, box centres 0 cm off                                |
| Search, orange box                  | Found on 2 of 3 seeds                                                     |
| Search time, three labels           | 1.0 – 1.2 s                                                               |

## Next steps

- Profile runtime on the PI and depth camera
- Build a more robust CV model for real world perception

