---
interest: medium
link: https://arxiv.org/abs/2612.17485
next_step: skim
priority: low
slack_ts: '1797420917.892199'
source: cs.CR - Cryptography and Security
status: unread
title: 'What OpenAI Privacy Filter Leaves Behind: Removes identifiers yet leaks identities'
---
# What OpenAI Privacy Filter Leaves Behind: Removes identifiers yet leaks identities
> 原文: [https://arxiv.org/abs/2612.17485](https://arxiv.org/abs/2612.17485)

arXiv:2612.17485v1 Announce Type: new
Abstract: The OpenAI Privacy Filter (OPF) is an open-weight model that detects and redacts per- sonally identifiable information in text. Its model card describes it as a data-minimization component, not an anonymization guarantee. We examine the gap between the two. On 254 court judgments from the Text Anonymization Benchmark with human labels, 51% of direct identifiers and 73% of quasi-identifiers survive OPF. Fine-tuning OPF on the domain removes most of what its labels cover (direct identifiers fall to 7%), but quasi-identifiers of a type it has no label for still survive 97% of the time. To ask what a better taxonomy would achieve, we per- fectly remove an extended set of quasi-identifiers (name, contact, location, age, dates, education, occupation, employer) from 300 synthetic professional profiles with census-drawn attributes. An attacker still recovers occupation in 99% of profiles and age to within two years in 58%, from attributes the taxonomy did not list, and picks the right person out of 100,000 candidates in 27% of cases, against 92% after OPF. A fixed taxonomy, however complete, minimizes what it lists but leaves the text far from anonymous.
