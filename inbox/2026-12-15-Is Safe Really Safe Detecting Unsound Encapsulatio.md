---
interest: medium
link: https://arxiv.org/abs/2612.19207
next_step: skim
priority: low
slack_ts: '1797420924.584579'
source: cs.CR - Cryptography and Security
status: unread
title: Is Safe Really Safe? Detecting Unsound Encapsulation of Unsafe Function Calls
  in Rust Library Crates
---
# Is Safe Really Safe? Detecting Unsound Encapsulation of Unsafe Function Calls in Rust Library Crates
> 原文: [https://arxiv.org/abs/2612.19207](https://arxiv.org/abs/2612.19207)

arXiv:2612.19207v1 Announce Type: new
Abstract: Rust developers routinely use library crates to build applications, whose memory safety thus depends on how those crates implement their safe APIs. When a safe API calls an unsafe function, the crate must uphold the callee's safety contracts for every use of its APIs permitted by safe Rust. Unsound encapsulation can expose Rust applications to memory errors even when the applications are written entirely in safe Rust.
This paper presents ruKLEE, a fully automated tool for detecting unsound encapsulation of unsafe calls in Rust crates. ruKLEE uses a large language model (LLM) to extract safety contracts from unsafe functions' documentation comments and translate them into a domain-specific language (DSL). ruKLEE maps the entities in each DSL specification to program values at each call site and generates a symbolic constraint capturing contract violations. ruKLEE then uses field-dependence-guided compositional symbolic execution to find a sequence of safe client operations that reaches the call in a state satisfying the constraint. We evaluate ruKLEE on 30 Rust crates. It detects 179 violations of safety contracts for unsafe standard library functions and reports no false positives, demonstrating its effectiveness. To date, crate maintainers have fixed 57 of the detected violations and confirmed another 57. RustSec has accepted 33 violations under nine advisories.
