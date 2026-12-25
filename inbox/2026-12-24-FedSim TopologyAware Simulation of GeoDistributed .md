---
interest: medium
link: https://arxiv.org/abs/2612.37848
next_step: skim
priority: medium
slack_ts: '1798176865.383159'
source: cs.DC - Distributed Computing
status: unread
title: 'FedSim: Topology-Aware Simulation of Geo-Distributed Federated Learning'
---
# FedSim: Topology-Aware Simulation of Geo-Distributed Federated Learning
> 原文: [https://arxiv.org/abs/2612.37848](https://arxiv.org/abs/2612.37848)

arXiv:2612.37848v1 Announce Type: new
Abstract: In federated learning, clients train a model together by sharing updates with servers while keeping their data local. When servers operate across regions, their coordination protocol affects how much training they complete by a given deadline. We present FedSim, a discrete-event simulation framework for comparing hierarchical and asynchronous federated learning. Researchers specify client placement and network conditions in a graph editor. FedSim records when updates reach each server and evaluates the regional models separately. We use these records to study how asynchronous servers weight updates that become stale as the server model changes during local training. In a controlled CIFAR-10 study with 140 of 200 clients on one server, normalizing staleness by each server's client count raised mean test accuracy by 25.10 percentage points over reciprocal weighting. The mean update weight rose 48.4-fold. On the largest server, each rule assigned a constant weight once all its clients had reported. We therefore cannot separate the effect of normalization from that of taking larger steps. Without bandwidth contention, asynchronous training with normalized staleness led hierarchical training by 4.75 points at 300 simulated seconds. At equal update counts, hierarchical training led by 3.48 points. In an exploratory study with three classes per client, we lowered the server learning rate. Averaged over three seeds, accuracy rose in Hong Kong, which served 70% of clients, and fell in the other three regions. The overall gain was 5.45 points with client weighting and 0.39 points with equal server weights.
