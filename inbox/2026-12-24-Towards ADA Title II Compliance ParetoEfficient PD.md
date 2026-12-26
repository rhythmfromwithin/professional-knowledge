---
interest: medium
link: https://arxiv.org/abs/2612.38002
next_step: skim
priority: low
slack_ts: '1798263031.952009'
source: cs.HC - Human-Computer Interaction
status: unread
title: 'Towards ADA Title II Compliance: Pareto-Efficient PDF Accessibility for Blind
  and Low-Vision Users'
---
# Towards ADA Title II Compliance: Pareto-Efficient PDF Accessibility for Blind and Low-Vision Users
> 原文: [https://arxiv.org/abs/2612.38002](https://arxiv.org/abs/2612.38002)

arXiv:2612.38002v1 Announce Type: new
Abstract: Objectives. Blind and low-vision users rely on screen readers to access Portable Document Format (PDF) files, which require embedded structure tags that most public documents lack. Vision-language models and document parsers can recover document structure accurately, but at substantial latency and cost. We propose a geometry-based, CPU-only tool for tagging PDFs and compare its accuracy, latency, and cost against existing methods.
Methods. We constructed a benchmark of 167 held-out government documents (90 synthetic, 77 real) and evaluated our tool against 15 existing tools and models on text coverage, reading order, headings, lists, and tables, in accordance with criteria from the Web Content Accessibility Guidelines (WCAG) 2.1.
Results. Our tool achieved an overall score of 93.1 (95% CI 89.8-95.6), compared to 98.5 for the best-performing vision-language model and 66.5 for the best open-source tagging tool. Differences between our tool and the leading open-source document parsers (93.1-95.4) were not statistically significant. Our tool required a median of 0.006 seconds per digital page and 0.11 seconds per scanned page, at an estimated cost of $0.0026 per 1,000 pages, making it the fastest and least expensive method evaluated. Relative to the leading parsers, our tool was 31-65 times less expensive and 46-912 times faster on digital pages; relative to the best-performing vision-language model, it was approximately 34,000 times less expensive. In an external test set of 50 real documents, our tool trailed the leading parsers (88.3 compared to 92.5-93.9), primarily due to errors in tables.
Conclusion. Geometry-based tagging may substantially lower the latency and cost of PDF accessibility relative to both open-source tools and vision-language models, with accuracy comparable to that of leading parsers. Human review remains necessary, particularly for tables.
