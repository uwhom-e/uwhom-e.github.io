---
title: "Scoping the Bimanual Manipulation Project"
date: 2026-10-12
summary: "Turning the bimanual pivot into a defined project scope."
tags: ["planning", "proposal", "research"]
---

**Author:** Team · Oct 6 – 12.

## Overview

The team decided to pivot to bimanual manipulation after determing that it was suited to members' interests. Worked on scoping the bimanual manipulation project: what the two robots must do, what is out of scope, and how success will be measured.

## What we did

#### Camron

- Scoped the bimanual manipulation project around two identical single-arm mobile robots coordinating as one system
- Defined what is in and out of scope (onboard sensing only, two robots, no human-video learning or voice control)
- Drafted criteria, constraints, and the demonstration tasks for the proposal
- Reviewed papers framing the gap between shared-body two-arm research and multi-robot transport research: [Mobile ALOHA](https://arxiv.org/abs/2401.02117), Khatib et al. (1996), [CHORUS](https://arxiv.org/abs/2606.12352), and [Body Extension by Using Two Mobile Manipulators](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10022877/)
- Searched related patents; the closest each cover one part of the idea:
    - [US11772269B2](https://patents.google.com/patent/US11772269B2/en) (Dexterity): robots that work alone and team up with a leader/follower scheme, but in a shared workspace with a common camera
    - [US12263599B2](https://patents.google.com/patent/US12263599B2/en) (Intel): multi-robot tasks built from reusable action primitives
    - [US10456912B2](https://patents.google.com/patent/US10456912): auction-based task allocation, choosing one robot per task rather than a team

#### Tong

- Wrote proposal comparison advocating for martian habitation:
    - **Feasibility.** One big technical gap would be great to solve, prefer a clear iteration path with a series of smaller challenges over an open-ended problem.
    - **Mechanical.** It's a simpler build with less room for innovation, since it's an arm on a wheeled base. A rover chassis invites more innovation, with a rich literature on mechanisms.
    - **Compute.** The task probably needs a large model, which means training and compute to deploy. Lava tubes is more algorithmic.
- Suggested action was doing lava tubes but dropping the collective transport part

