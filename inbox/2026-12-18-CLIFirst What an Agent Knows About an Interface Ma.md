---
interest: medium
link: https://arxiv.org/abs/2612.25155
next_step: skim
priority: low
slack_ts: '1797741469.130069'
source: cs.HC - Human-Computer Interaction
status: unread
title: 'CLI-First: What an Agent Knows About an Interface Matters More Than Its Protocol'
---
# CLI-First: What an Agent Knows About an Interface Matters More Than Its Protocol
> 原文: [https://arxiv.org/abs/2612.25155](https://arxiv.org/abs/2612.25155)

arXiv:2612.25155v1 Announce Type: new
Abstract: Coding agents now build and operate much of the software they touch, mostly from a terminal. We propose CLI-first development: a capability is done only when it works from the product's command-line interface (CLI), and that CLI is the reference client against which the other clients are checked. In a personal-finance product that adopted the rule, coverage fell behind until a dedicated phase restored it, and an agent's pass through the CLI found a safety control that held only on the web path. We then test a popular claim: that CLIs cost agents less than Model Context Protocol (MCP) servers. In 704 runs on one product, we varied the protocol, what the agent knew about the interface, and whether it could compose operations. Knowledge mattered more than protocol. On chains of dependent steps, agents that learned the CLI from its help cost 1.6 to 2 times as much as agents given the curated MCP server, while a composed CLI with a compact command sheet could not be told apart from the server for the stronger model. On two tasks that repeat an operation, the composed CLI cost 36 to 39% less, at the price of coarser oversight. In 1,440 follow-up runs, the parts of the sheet that mattered depended on the model. On the product's rewritten version, the composed CLI with a sheet cost less than its MCP server, partly because that server had grown.
