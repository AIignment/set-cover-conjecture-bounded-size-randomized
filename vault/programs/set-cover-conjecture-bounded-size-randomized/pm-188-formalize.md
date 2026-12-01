---
id: "pm-188-formalize"
type: step
program: "set-cover-conjecture-bounded-size-randomized"
title: "Formalize Set Cover Conjecture (SeCoCo) in Lean 4"
kind: "think"
status: "open"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/set-cover-conjecture-bounded-size-randomized/#step-pm-188-formalize"
tags:
  - agihome/step
  - agihome/program/set-cover-conjecture-bounded-size-randomized
  - agihome/status/open
---

# Formalize Set Cover Conjecture (SeCoCo) in Lean 4

Program: [[programs/set-cover-conjecture-bounded-size-randomized/index|Set Cover Conjecture (SeCoCo)]] · Status: `open` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Set Cover Conjecture (SeCoCo): For every fixed epsilon in(0,1), does there exist a fixed positive integer k such that no classical bounded-error randomized algorithm solves k-Set Cover in worst-case time O*(2^((1-epsilon)n))? An instance consists of an n-element universe U, an explicitly listed family F of subsets of U each of cardinality at most k, and an integer t; the decision is whether at most t members of F cover U. The algorithm must succeed with probability at least2/3 on every instance. O* hides polynomial factors in the input length. Preserve the quantifier order: k may depend on epsilon; the assertion does not prohibit a k-dependent improvement for each separately fixed k.

## Dependencies

### Unlocks

- [[programs/set-cover-conjecture-bounded-size-randomized/pm-188-frontier|Map barriers, subcases & attack frontier for Set Cover Conjecture (SeCoCo)]]

<!-- agihome:end -->

## Notes
