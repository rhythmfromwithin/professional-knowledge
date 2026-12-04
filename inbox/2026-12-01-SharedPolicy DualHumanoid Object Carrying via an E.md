---
interest: medium
link: https://arxiv.org/abs/2611.37971
next_step: skim
priority: medium
slack_ts: '1796345271.250819'
source: cs.RO - Robotics
status: unread
title: Shared-Policy Dual-Humanoid Object Carrying via an End-to-End Whole-Body Control
  Pipeline
---
# Shared-Policy Dual-Humanoid Object Carrying via an End-to-End Whole-Body Control Pipeline
> 原文: [https://arxiv.org/abs/2611.37971](https://arxiv.org/abs/2611.37971)

arXiv:2611.37971v1 Announce Type: new
Abstract: Humanoids that manipulate objects in human environments must coordinate locomotion, posture, arm motion and contact; when two humanoids carry one object, their motions are additionally coupled through the object. We present an end-to-end pipeline that turns human-object and human-object-human motion capture into whole-body tracking policies for the 29-DoF Unitree G1, trained with PPO in Isaac Sim: source motions are converted to a common convention, retargeted with an interaction-preserving retargeter, turned into object assets and references, and tracked by policies in which the object is simulated dynamically. We validate the single-humanoid path on eight OMOMO objects and extend it to two-person carrying from CORE4D with one shared 29-DoF policy: the actor is evaluated once per robot, both actions are executed in the same scene, each robot contributes its own on-policy sample, and coordination emerges from the synchronized references and the physical object. A synchronized dual-person retargeting procedure keeps a common floor, scale and object trajectory. Three object classes with different contact geometry (box, bucket and chair) are learned with one common tracking reward plus a few demonstration-gated, class-conditional terms (hand-object proximity, a wider contact gate, a feet-footprint penalty) and scene-level termination rules. We report training curves, tracking statistics and a diagnosed case study of the chair, including the alternatives that were discarded.
