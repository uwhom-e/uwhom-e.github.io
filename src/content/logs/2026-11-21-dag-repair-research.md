---
title: "Researching Alternative DAG Repair Methods"
date: 2026-11-21
summary: "Researched alternatives for recovering from failed skills and unsuitable task graphs, with a focus on how much of the original plan to preserve."
tags: ["software", "planning", "research"]
---

**Author:** Karthigan · November 15–21, 2026

## Overview

Following the [DAG implementation and failed-grasp demonstration](/logs/2026-11-14-dag-execution-and-goal-based-recovery/), this week was mainly research into alternative repair methods. The question was how the robots should continue when the original plan no longer works, especially when the problem goes beyond one unavailable skill.

## Research focus

The existing demonstration restores a failed action's promised outcome: if a combined grasp is unavailable, the engine can find separate alignment and gripper-closure actions, verify the hold, and resume the original graph. That provides a starting point for considering different repair scopes:

| Repair scope | Question to investigate |
| --- | --- |
| Retry or replace one skill | Can the same required outcome still be achieved with the available capabilities? |
| Repair the affected branch | Can a missing prerequisite be restored while the other robot continues useful work? |
| Replan the remaining task | If the remaining graph is unsuitable, what sequence can still reach the mission goal from the current state? |
| Ask the LLM for a new plan | When does another model call add useful reasoning, and what validation must happen before its proposal can run? |

The main comparison was how much valid work each approach preserves. A repair should account for what the robots have already accomplished, what they still hold, and which actions remain possible. Reaching the end of a replacement graph also needs to be distinguished from actually completing the requested task.

## Questions carried into testing

- Can repair stay local when only one robot's branch is affected?
- When should the engine replace the remaining plan instead of trying to restore the original action?
- How should decision time, physical completion, and a controlled stop be measured separately?
- How much search is practical before the engine should report that it has exhausted its available options or planning budget?

## Next steps

Turn these alternatives into controlled co-carry experiments: remove a required step, give the graph an incorrect ending, and block the transport route. Compare the responses from the same observed starting state, with physics continuing while the engine decides what to do.

The implementation and results are covered in the [following week's update](/logs/2026-11-28-dag-repair-and-controller-integration/).
