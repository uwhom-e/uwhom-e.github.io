---
title: "Designing the Action Graph Node"
date: 2026-11-09
summary: "Worked out what a node in the action graph is, what it declares, and who owns state, so the engine can validate a plan before running it."
tags: ["software", "design", "architecture"]
---

**Author:** Tong and Karthigan · Nov 3 – 9

## Overview

The action graph is how the LLM's plan reaches the robots. We decided on the node schema for the action graph and how to implement it.

## Design

**Skills**

- A skill is the API that low-level control provides
- The skill library is what the LLM is given to build an action graph
- Each skill declares its inputs and outputs

**Nodes**

- A node wraps a skill so it can be executed
- Nodes represent physical actions, not logical items
- A node is done when it returns to the engine, and a state transition has to happen when it does

**The engine owns the logic**

- Nodes return their data to the engine
- The engine updates the state graph, then either makes a state transition or asks the LLM to update the action graph

**What a node declares**

- **Name:** matches the skill name
- **Inputs:** all possible inputs to all possible nodes are part of one global state. The engine checks that a node's inputs are valid before it runs
- **Outputs:** declared up front. They go back to the engine, which updates the global state
- **Outbound edges:** the node each edge points to, with a condition based on robot state that the LLM determines

## Next steps

- How do we validate that a state transition is always possible?
- What do we do when a state transition isn't possible?

