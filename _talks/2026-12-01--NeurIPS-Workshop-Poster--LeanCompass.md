---
title: "[Poster Presentation] LeanCompass: Direction Emerges from Distance-Only Contrastive Learning of Proof-State Embeddings"
collection: talks
type: "Poster"
permalink: /talks/2026-12-01--NeurIPS-Workshop-Poster--LeanCompass
venue: "Workshop on AI for Verifiable Coding @ NeurIPS 2026"
date: 2026-12-01
location: "Atlanta, USA"
---

Guiding proof search or RL for interactive theorem proving needs a dense progress signal. We train an embedding for Lean 4 proof states with a contrastive triplet loss that supervises only relative proof-distance ordering, never direction, and find that a genuine directional structure emerges anyway: A step's embedding displacement is reliably more aligned with the direction toward the finished-proof state for genuine progress than for a wrong-but-legal tactic step. This separation holds robustly across training-set size (5.7k–91k triplets). The embedding's distance ordering, the property it was directly trained for, shows the same pattern. Including such wrong-but-legal steps explicitly as training negatives, rather than leaving them out, raises accuracy at separating genuine progress from these to 99.8% (up from 61.1%), and shrinks a wrong-but-legal step's directional alignment by roughly a factor of four, while a genuine-progress step's alignment stays comparable. This is an intrinsic evaluation. A downstream demonstration is future work.

[[OpenReview](https://openreview.net/forum?id=tIYGO9yTM0)]
[[Workshop](https://vericodegen.github.io/)]
[[NeurIPS Poster Page](https://neurips.cc/virtual/2026/loc/atlanta/171435)]
