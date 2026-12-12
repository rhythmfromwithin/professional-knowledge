---
interest: medium
link: https://arxiv.org/abs/2612.13716
next_step: skim
priority: medium
slack_ts: '1797085834.367419'
source: cs.DC - Distributed Computing
status: unread
title: 'SCRIBE: A Source-Cumulative Retrospective Incident-Briefing Engine for Automated
  Postmortem Generation'
---
# SCRIBE: A Source-Cumulative Retrospective Incident-Briefing Engine for Automated Postmortem Generation
> 原文: [https://arxiv.org/abs/2612.13716](https://arxiv.org/abs/2612.13716)

arXiv:2612.13716v1 Announce Type: new
Abstract: Incident postmortems are institutional memory for large cloud operations, but authoring remains manual, slow, and inconsistent. We present SCRIBE, an agent orchestrated pipeline that generates structured postmortems from incident evidence. A cumulative source addition study shows that layering higher signal evidence substantially improves quality. Adding an automatically generated incident summary increases quality from 3.0/5, while adding incident bridge transcripts and bridge chat increases quality to 4.2/5, representing approximately 40% relative improvement. Workplace collaboration signals are the single largest contributor. Section wise generation and human in the loop pool correction further improve quality to 4.6/5. Unlocking compliant access to bridge call evidence, previously unavailable in many organizations, is a key enabler. Human in the loop pool correction produces the largest recall improvement, increasing recall by 9.9 points to 49.3%, with corrections written back to a shared evidence pool so that each fix benefits downstream sections. SCRIBE outperforms its previous version (4.2/5), a general purpose LLM assistant baseline (3.5/5), and a production incident management agent (3.0/5). Two on call engineers rated satisfaction at 95/100 and unanimously judged the system ready for deployment, reducing authoring time from hours to minutes. We evaluate the system using complementary measures of quality, atomic fact precision, question answering based recall, and agreement, providing confidence that no single metric dominates. Because incident evidence contains personal and commercially sensitive information, we also describe the system's access controls, data handling practices, and disclosure safeguards.
