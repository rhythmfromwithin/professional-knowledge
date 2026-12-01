---
interest: medium
link: https://arxiv.org/abs/2611.35246
next_step: skim
priority: low
slack_ts: '1796139402.374789'
source: cs.SE - Software Engineering
status: unread
title: Do Language Models Still Need the Compiler? Direct Editing of Executables and
  the Decoding Bottleneck
---
# Do Language Models Still Need the Compiler? Direct Editing of Executables and the Decoding Bottleneck
> 原文: [https://arxiv.org/abs/2611.35246](https://arxiv.org/abs/2611.35246)

arXiv:2611.35246v1 Announce Type: new
Abstract: Context: Software must sometimes be changed without its source code, which is lost, cannot be rebuilt or belongs to a third party. Maintenance then means patching the executable, and a language model could make that edit itself.
Objectives: To measure how often language models change the behaviour of a small executable by editing its bits, with and without source code and a disassembler listing, and where failed runs fail.
Methods: Six models receive an AArch64 executable of about 1.5 kilobytes, written as bits, and a short change request. Each answers once, without tools and under an output limit, with edits on the bits; hidden tests run the edited file. Over 100 tasks and 6,000 runs, the prompt varies in source information and in whether it adds a disassembler listing.
Results: With the bits only, the models solve 5 to 98 percent. The listing raises the runs solved for five models (McNemar, adjusted $p < 0.001$) and takes DeepSeek-V4.1-Flash from 48 to 98 percent; the other four solve at most 38 percent with it. Claude Opus 5.5 solves 98 percent with the bits only, and ten of its 11 failures are one bit off the compiled change. The pattern holds with no source code. Source information changes the result for two models, both with the bits only. With the bits only, five models solve data edits far more often than instruction edits.
Conclusion: Whether a model still needs the compiler depends on the model: one edits these executables with the bits alone, one needs only a disassembler, and four fail most runs even with it. Two bottlenecks appear: decoding the bits into instructions and producing a correct edit once they are given. For patching without source, a disassembler should run before the model. Tasks, scoring and runs are released.
