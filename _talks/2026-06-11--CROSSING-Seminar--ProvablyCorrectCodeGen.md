---
title: "Provably Correct Code Generation"
collection: talks
type: "Talk"
permalink: /talks/2026-06-11--CROSSING-Seminar--ProvablyCorrectCodeGen
venue: "CROSSING Research Seminar"
date: 2026-06-11
location: "TU Darmstadt, Germany"
---

Large language models tend to generate incorrect or vulnerable code, e.g., containing buffer overflows. A promising mitigation is to have the model generate both code and a formal proof of correctness, which can then be mechanically verified. In existing verifiers, source-level control flow does often not align with the underlying proof tree. This makes it hard for LLMs to reason about proofs. Moreover, training via reinforcement learning is slow due to sparse, delayed reward signals.

This talk presents work-in-progress on an LLM-first, verification-aware programming language designed to make proof reasoning easier for LLMs. Its key feature is the alignment of source-level control flow with the underlying proof tree, giving the model clearer learning signals. To address the slow training, we further propose to exploit the verifier's proof state to compute immediate, dense rewards, aiming to accelerate reinforcement learning training. The language targets heap-manipulating programs and is backed by a separation logic-based verifier, checking functional correctness and memory safety.
