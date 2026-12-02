---
interest: medium
link: https://arxiv.org/abs/2611.38443
next_step: skim
priority: medium
slack_ts: '1796245925.103419'
source: cs.DC - Distributed Computing
status: unread
title: 'A Match Made in Hell: Perpetual Exploration with a Gray Hole and Byzantine
  Agents'
---
# A Match Made in Hell: Perpetual Exploration with a Gray Hole and Byzantine Agents
> 原文: [https://arxiv.org/abs/2611.38443](https://arxiv.org/abs/2611.38443)

arXiv:2611.38443v1 Announce Type: new
Abstract: Mobile agents can monitor a network by revisiting its nodes to assess changing local conditions. We study how a team of such agents can monitor a ring with at most $f$ \emph{Byzantine} agents, which are controlled by an adversary and may deviate arbitrarily from the algorithm; the other agents are honest. The agents act in common rounds, agree on a clockwise direction, and start together at a safe home node. The ring has one \emph{gray hole}, a node that the same adversary may activate in any round to destroy every honest agent on it; all other nodes are safe. The goal of \emph{perpetual exploration} is that every safe node is visited infinitely often by at least one honest agent. A Byzantine agent can deliberately fail to return, and its absence is then indistinguishable from the destruction of an honest agent. We consider the \emph{whiteboard} model, in which agents communicate through whiteboards at the nodes, and the \emph{face-to-face} model, in which agents communicate only when they meet. In the whiteboard model, $2f+3$ agents are necessary and sufficient when the ring size $n\ge4$ is known. On a triangle ($n=3$), $2f+2$ agents are necessary and sufficient. When $n$ is unknown, $3f+3$ or fewer agents do not suffice, whereas $3f+5$ agents suffice. In the face-to-face model, $2f+2$ or fewer agents do not suffice for $n\ge4$, whereas $3f+3$ agents suffice when $n$ is known. For $f=0$ and known $n\ge4$, three agents are necessary and sufficient, improving the upper bound of four agents of Bhattacharya et al.\ [DISC~2025]. On known rings of four or five nodes, five agents tolerate one Byzantine agent, which is optimal. When $n$ is unknown and all agents are honest, five agents are necessary and sufficient - two more than for known $n\ge4$. Finally, with up to $f$ Byzantine agents and unknown $n$, $3f+3$ or fewer agents do not suffice, whereas $5f+5$ agents suffice.
