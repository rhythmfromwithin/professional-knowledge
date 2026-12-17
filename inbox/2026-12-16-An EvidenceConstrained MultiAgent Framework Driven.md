---
interest: medium
link: https://arxiv.org/abs/2612.22966
next_step: skim
priority: high
slack_ts: '1797485423.845639'
source: cs.AI - Artificial Intelligence
status: unread
title: An Evidence-Constrained Multi-Agent Framework Driven by LLM for Auditable Mechanical
  Design with Closed-Loop Design-Analysis Verification
---
# An Evidence-Constrained Multi-Agent Framework Driven by LLM for Auditable Mechanical Design with Closed-Loop Design-Analysis Verification
> 原文: [https://arxiv.org/abs/2612.22966](https://arxiv.org/abs/2612.22966)

arXiv:2612.22966v1 Announce Type: new
Abstract: To address issues in applying large language model (LLM) agents to long-cycle mechanical design, such as knowledge retrieved via retrieval-augmented generation (RAG) not being enforced as computational prerequisites, unreliable representation of engineering states through dialogue history, outdated results propagating due to lack of dependency-aware failure mechanisms for parameter changes, and process standards relying on fragile prompting rather than code-level enforcement, this paper proposes an evidence-constrained multi-agent framework based on LLMs to support auditable mechanical design. The framework introduces a constructive auditability paradigm comprising three interrelated mechanisms: evidence admission rules, which require every parameter to carry source, justification, rationale, and lifecycle status before downstream propagation; a dependency-aware recursive failure mechanism that recursively flags affected computations and geometric data as expired upon input changes; and a hard-coded gating mechanism at the code level that rejects invalid or incomplete operations at the tool layer. A master design agent coordinates CAD modeling and CAE analysis agents, driving Autodesk Inventor and ANSYS Workbench through an MCP bridge. Frozen parameters are compiled into modeling contracts, structurally preventing geometry generation from invalid data. The effectiveness of this approach is validated through four institutional experiments and two engineering case studies. The recursive failure mechanism reduces downstream leakage of stale values by 86.9% without any false positives. The code-level gating mechanism lowers the success rate of incorrect tool execution sequences from 9.2% to 2.6%. Both cases achieve closed-loop integration between Inventor and ANSYS with full parameter traceability.
