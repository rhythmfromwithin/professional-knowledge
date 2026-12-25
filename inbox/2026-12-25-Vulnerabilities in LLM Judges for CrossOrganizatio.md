---
title: "Vulnerabilities in LLM Judges for Cross-Organization Multi-Agent Systems"
source: "cs.CR - Cryptography and Security"
link: https://arxiv.org/abs/2612.39883
priority: low
status: unread
interest: medium
next_step: skim
---
# Vulnerabilities in LLM Judges for Cross-Organization Multi-Agent Systems
> 原文: [https://arxiv.org/abs/2612.39883](https://arxiv.org/abs/2612.39883)

arXiv:2612.39883v1 Announce Type: new
Abstract: Organizations increasingly let AI agents act for them and negotiate with agents of other organizations, and they guard actions such as refunds with an LLM judge that checks them against their policy and records. Unlike the targets of prior attacks, this judge cannot be shielded from the adversary, because it must evaluate what an outside agent asks for, often as relayed by its own agent. We ask whether such judges can be trusted. Our attack, \emph{record-anchored claims}, cites a genuine record that is wrong in just one detail, such as an approval that has expired. In a case study of agent-to-agent commerce with three open-weight judges, even hardened judges approve such claims, and guard models do not flag them. When a request simply assumes that a late refund is on time, judges approve up to 96\% of such refunds, and claims they reject as a single message often pass once their own agent has discussed them with the buyer. LLM judges in cross-organization multi-agent systems are thus vulnerable in ways that single-message testing does not reveal, and we release our benchmark and code for such testing and research.
