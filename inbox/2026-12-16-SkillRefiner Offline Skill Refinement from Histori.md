---
interest: medium
link: https://arxiv.org/abs/2612.22969
next_step: skim
priority: high
slack_ts: '1797569738.742219'
source: cs.AI - Artificial Intelligence
status: unread
title: 'SkillRefiner: Offline Skill Refinement from Historical Agent Traces'
---
# SkillRefiner: Offline Skill Refinement from Historical Agent Traces
> 原文: [https://arxiv.org/abs/2612.22969](https://arxiv.org/abs/2612.22969)

arXiv:2612.22969v1 Announce Type: new
Abstract: Skills capture procedural knowledge that helps agents solve complex tasks. Existing skill-refinement methods improve these instructions by generating new rollouts with candidate skills, which can be costly or impractical when environments are not replayable or supervision arrives only after deployment. We introduce SkillRefiner, an offline method that refines deployed agent skills from historical execution traces and observed outcomes. SkillRefiner summarizes long trajectories, clusters recurring behaviors and failure modes, and derives targeted edits from each cluster. Successful clusters reinforce effective behavior, while failure clusters produce guardrails and procedural corrections that are checked against supporting evidence. We evaluate SkillRefiner on spreadsheet manipulation, mathematical reasoning, and production pull-request review. SkillRefiner improves over both LLM- and human-authored skills across all settings while using 1.4-42x fewer refinement tokens than competing refinement methods.
