---
interest: medium
link: https://arxiv.org/abs/2612.27494
next_step: skim
priority: low
slack_ts: '1797655715.728709'
source: cs.CR - Cryptography and Security
status: unread
title: 'Robustness Evaluation of LLMs Unlearning: An Empirical Study of Forgotten
  Knowledge Recovery with RECAP'
---
# Robustness Evaluation of LLMs Unlearning: An Empirical Study of Forgotten Knowledge Recovery with RECAP
> 原文: [https://arxiv.org/abs/2612.27494](https://arxiv.org/abs/2612.27494)

arXiv:2612.27494v1 Announce Type: new
Abstract: Large language models (LLMs) unlearning seeks to remove targeted knowledge from trained models. However, existing evaluations often assess forgetting under benign conditions, leaving robustness to adversarial recovery unclear. We introduce RECAP (RECovery via Adversarial Probing), a systematic robustness evaluation protocol covering seven black-box attack methods and three prompting strategies across recall-based and recognition-based recovery. Our empirical study with RECAP shows that black-box adversarial probing can recover knowledge deemed forgotten under standard evaluation. Our experiments span five backbones and seven unlearning baselines, covering 252,000 instances from TOFU, a question-answering benchmark for targeted knowledge forgetting, and 1,072,980 instances from WMDP, a multiple-choice benchmark for hazardous knowledge unlearning. On TOFU, adversarial probing increases ROUGE-L by 21.6% and USECS by 26.7% relative to benign evaluation, while WMDP forget-set accuracy increases by 19.6%, shifting from below to above random matching. We further observe that instruction-tuned backbones are more susceptible to adversarial recovery than base models, and that several unlearning methods, particularly SimNPO and UNDIAL, remain vulnerable under black-box probing. We also propose Step Jailbreaking, a new attack template that achieves the strongest recognition-based recovery on WMDP. Overall, RECAP reveals vulnerabilities overlooked by benign evaluation, highlighting the need for robustness evaluation in LLMs unlearning.
