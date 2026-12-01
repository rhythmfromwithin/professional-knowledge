---
interest: medium
link: https://arxiv.org/abs/2611.35677
next_step: skim
priority: medium
slack_ts: '1796139405.194399'
source: cs.CY - Computers and Society
status: unread
title: 'Hidden in the Reasons: A Fairness Audit of LLM Mortgage Underwriting with
  Real HMDA Applications'
---
# Hidden in the Reasons: A Fairness Audit of LLM Mortgage Underwriting with Real HMDA Applications
> 原文: [https://arxiv.org/abs/2611.35677](https://arxiv.org/abs/2611.35677)

arXiv:2611.35677v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly embedded in mortgage lending pipelines, yet their potential to perpetuate racial disparities through proxy variables remains largely unexamined. This study audits four open-source instruction-tuned LLMs for examining racial disparities in mortgage lending decisions using a counterfactual design grounded in real application data. We combine 2023 Home Mortgage Disclosure Act (HMDA) denial records with American Community Survey (ACS) census tract demographics to construct counterfactual pairs. Neighborhood conditions, a majority-minority tract and a matched majority-White tract, are used as proxy variables. Each application is submitted under four prompt conditions (baseline, soft anti-bias, explicit demographic exclusion, and role-based framing). We evaluate differences at two levels: the approve/deny decision and the denial reasons. In three of the four models, we find that the minority tract applications are denied at significantly higher rates than financially identical White tract applications, with denial rate gaps reaching up to 20.6 percentage points. Disparity also manifests in denial reason codes: when both versions of an application are denied, the minority tract version is assigned more and different denial reasons, a pattern present even in the model that shows almost no decision-level gap. Anti-bias prompting does not consistently reduce these disparities and in some conditions it amplifies them. LLM-assigned denial codes align poorly with real lender decisions, and often slightly worse with minority tract versions than White tract versions, suggesting models generate their own disparate reasoning patterns rather than replicating known underwriting logic. These findings show that fair lending audits of AI systems should examine the reasons given for denials, not just approval rates, because disparities can be hidden in the reasons.
