---
title: "Task Planning Architecture Options"
date: 2026-10-19
summary: "Broke the software architecture into four stages, listed the options for each, and chose a DAG run by an orchestrator. Synchronization is still open."
tags: ["research", "design", "software"]
---

**Author:** Tong · Oct 13 – 19

## Overview

We need a way to turn a request like "hold the tape measure while I pull it" into actions for two robots. I split the problem into four stages and looked at the options for each, with the papers behind them.

## 1. Input comprehension

Turn the command and sensor data into something the planner can use.

- **Direct API calls** ([Code as Policies](https://arxiv.org/abs/2209.07753)): the LLM calls our functions and does the spatial maths. Flexible, but raw metric data can overflow the context window and hallucinated logic is a safety risk
- **3D scene graph** ([SayPlan](https://arxiv.org/abs/2307.06135)): the LLM works on a small graph of the scene and expands only the parts it needs, cutting input tokens by up to 82%. We would have to design the graph alongside the low-level planners
- **Task classification** ([SMART-LLM](https://arxiv.org/abs/2309.10062), [CoMuRoS](https://arxiv.org/abs/2511.22354)): a task manager labels the task as sequential, independent or coordinated. We aren't doing task allocation, but the cooperative control nodes are worth investigating. Complex tasks may need several LLM calls, which adds latency

## 2. Task decomposition

The hand-off between the LLM and the low-level planners.

- **Generated code** (Code as Policies, [ProgPrompt](https://arxiv.org/abs/2209.11302)): handles complex control, but a generated script is hard to test and sandbox and carries the same safety risk
- **JSON dependency graph** ([DART-LLM](https://arxiv.org/abs/2411.09022)): the LLM outputs a fixed schema of nodes (subtask, robot, skill, depends on). It's easy to validate and test, and robot B can't act until robot A's prerequisite succeeds. It's less flexible in a changing environment and needs an execution engine
- **Agent negotiation** ([RoCo](https://arxiv.org/abs/2307.04738)): one LLM per robot, debating until they agree. No central coordinator, but high latency and token cost
- **Task memoization** ([MeCo](https://arxiv.org/abs/2601.20577)), a bonus: cache successful plans and reuse them. Mainly useful for demos

## 3. Validation and orchestration

Check a plan before it reaches the hardware.

- **Deterministic orchestrator with behavior trees** ([SAGE](https://arxiv.org/abs/2609.34268)): the LLM has no authority to actuate. It hands its graph to a deterministic node that wraps the low-level planners as action servers and checks preconditions before each goal. Very safe, but needs a solid translation layer
- **Simulation in the loop** ([LLM³](https://arxiv.org/abs/2403.11552)): test the plan against a solver first and feed failures back to the LLM as text. Fewer failures on the robot, but it adds compute time and needs planners that report readable errors
- **Second LLM as safety auditor** ([SAFER](https://arxiv.org/abs/2503.15707)): catches semantic hazards a solver wouldn't, but adds latency and relies on that LLM not hallucinating
- **Local fault recovery**, a bonus (SAGE, [ITP](https://arxiv.org/abs/2310.10645)): when a node fails, regenerate only the rest of that sub-goal instead of replanning everything

## 4. Synchronization

Without motion capture, the two bases drift apart, so they have to stay in sync through local interaction.

- **Leader-follower impedance control**: the follower yields to the force it feels. Needs little networking, but the impedance parameters need careful tuning to avoid oscillation
- **Haptic handshaking**: release or take over when the force on the object changes. No network latency, but sensitive to noise and needs thresholds calibrated per object weight
- **Semantic messages between robots**: short intent messages like "holding tape, waiting for pull". Low bandwidth, but dropped packets are a risk
- **Visual servoing**: track the held object with the wrist camera. Avoids drift between the bases, but is affected by occlusion, lighting and motion blur

## Decision

**A JSON DAG (2.2) run by a deterministic orchestrator (3.1).** The DAG makes plans easy to validate and test, and the orchestrator keeps the LLM away from the hardware. The cost is that we have to build the execution engine, and the graph is less flexible than generated code.

**Synchronization is still open.** None of the four options has been picked.

