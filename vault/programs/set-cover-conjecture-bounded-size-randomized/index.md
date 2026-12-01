---
id: "prog:set-cover-conjecture-bounded-size-randomized"
type: program
slug: "set-cover-conjecture-bounded-size-randomized"
title: "Set Cover Conjecture (SeCoCo)"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/set-cover-conjecture-bounded-size-randomized/"
repo: "https://github.com/AIignment/set-cover-conjecture-bounded-size-randomized"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Set Cover Conjecture (SeCoCo)

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/set-cover-conjecture-bounded-size-randomized/)

For every fixed epsilon in(0,1), does there exist a fixed positive integer k such that no classical bounded-error randomized algorithm solves k-Set Cover in worst-case time O*(2^((1-epsilon)n))? An instance consists of an n-element universe U, an explicitly listed family F of subsets of U each of cardinality at most k, and an integer t; the decision is whether at most t members of F cover U. The algorithm must succeed with probability at least2/3 on every instance. O* hides polynomial factors in the input length. Preserve the quantifier order: k may depend on epsilon; the assertion does not prohibit a k-dependent improvement for each separately fixed k.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/set-cover-conjecture-bounded-size-randomized/pm-188-formalize|Formalize Set Cover Conjecture (SeCoCo) in Lean 4]] `open` · w20
- [[programs/set-cover-conjecture-bounded-size-randomized/pm-188-frontier|Map barriers, subcases & attack frontier for Set Cover Conjecture (SeCoCo)]] `open` · w30

<!-- agihome:end -->

## Notes
