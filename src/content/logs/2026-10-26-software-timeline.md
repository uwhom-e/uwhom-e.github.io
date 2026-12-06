---
title: "Software Timeline and Dependencies"
date: 2026-10-26
summary: "Set a four-milestone software timeline based on the chosen architecture, and met with teammates on what it depends on."
tags: ["planning", "software"]
---

**Author:** Tong · Oct 20 – 26

## Overview

With the high level software control architecture chosen, this was spent deciding on the timeline and aligning with teammates on how to build it.

## Timeline

| Milestone                              | Dates           | What                                                                                                                                                                                    |
| :------------------------------------- | :-------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Scaffolding and schema              | Oct 25 – Dec 8  | Define the DAG schema and the fields each node carries (subtask, assigned robot, skill, depends on). Scaffold the state machine engine. Set up the ROS 2 workspace and BehaviorTree.CPP |
| 2. Kinematics and middleware           | Dec 8 – Jan 12  | Set up the simulator with the robot CAD and kinematic limits. Wrap the low-level planners as action servers. Code the safety preconditions                                              |
| 3. Task decomposition and LLM pipeline | Jan 12 – Feb 10 | Test action primitives with hardware and mechanical. Connect the planning layer to execution. Run the full pipeline in sim, from prompt to simulated actuation                          |
| 4. Bimanual synchronization            | Feb 10 – 28     | Full policy, sim to real                                                                                                                                                                |

## Blockers

Three parts of the timeline depend on teammates, so we met on them:

- **Karthigan:** the DAG schema
- **Ethan:** how the LLM outputs nodes and their parameters
- **David:** the robot CAD and kinematic limits, needed before the simulator work in Milestone 2

## Next steps

- Define node and DAG schema
