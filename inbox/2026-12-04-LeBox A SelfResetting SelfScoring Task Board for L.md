---
interest: medium
link: https://arxiv.org/abs/2612.02474
next_step: skim
priority: medium
slack_ts: '1796540434.080289'
source: cs.RO - Robotics
status: unread
title: 'LeBox: A Self-Resetting, Self-Scoring Task Board for Low-Cost Real-World Evaluation
  of Robot Manipulation Policies'
---
# LeBox: A Self-Resetting, Self-Scoring Task Board for Low-Cost Real-World Evaluation of Robot Manipulation Policies
> 原文: [https://arxiv.org/abs/2612.02474](https://arxiv.org/abs/2612.02474)

arXiv:2612.02474v1 Announce Type: new
Abstract: Measuring the real-world success rate of any robot policy (including learned manipulation) requires many physical trials, and every trial ends with a person returning the scene to a start state (resetting the environment) and judging the outcome (scoring). For low-cost arms this human time, not robot time or compute, limits how many trials are run. We present the design of LeBox, an open task board for the LeRobot ecosystem and the SO-101 arm in which the environment resets and scores itself, completely independent of human interaction. Every manipulable element is built around the same serial bus servo that drives the arm, and that one servo has three roles: with torque disabled it is a passive, back-drivable joint that the robot operates; its absolute encoder reports the element's state as ground truth for scoring; and with torque enabled it returns the element to any commanded or randomised start state. LeBox is modular: each element is a self-contained tile with its own servo, and tiles interlock in any number and arrangement on a single daisy-chained bus. The first configuration is a 2x2 block of four modules (a knife switch, a rotary dial, a push-pull plunger and a linear slider) with printed markings so that goals can be specified in language. The modules reuse the tile interface of Microsoft's BusyBox benchmark. To our knowledge, LeBox is the first open-source task board whose elements reset and score themselves with on-board actuation, requiring neither an operator nor a robot-executed reset policy, and no operator or camera system for scoring. The same automatic reset removes the operator's reset work when recording teleoperated demonstrations. The parametric CAD source is released with the paper. This is a design paper: the hardware build, software, testing and experimental results will be released in a subsequent version of this paper.
