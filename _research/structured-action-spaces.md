---
title: Structured action spaces
card_title: Structured actions
eyebrow: Research &middot; Structured action spaces
framing: Policy learning when each decision combines many interacting choices that cannot be enumerated.
summary: >-
  Policy learning for combinatorial and factored actions that are far too large
  to enumerate exhaustively.
order: 4
tags:
  - RL
  - Offline RL
---

## Overview

Most RL algorithms assume a small discrete action set that can be scored exhaustively at every step. Real decisions are often factored: a clinical plan sets a drug, dose, concurrent treatments, and duration at once, and an experimental protocol specifies a full configuration. Because the joint action space grows multiplicatively, any update that maximizes over all actions breaks down computationally. In [SAINT](https://arxiv.org/abs/2505.12109), for example, we evaluate environments with up to 1.35 &times; 10<sup>18</sup> joint actions.

## Methods

- **Pre-training action structure.** In [SPIN](https://twkillian.github.io/papers/SPIN_LandersKillianHartvigsenDoryab_ICLR26.pdf), we first train an Action Structure Model on valid joint action patterns and then learn lightweight control heads on top, reaching up to 39% higher reward and up to 12.8&times; faster convergence.
- **Separating validity from value.** Modeling whether a joint action is admissible separately from its expected return keeps invalid combinations out of the search early and connects to constraints in [irreversibility and risk]({{ '/research/irreversibility-and-risk/' | relative_url }}).
- **Set-structured policies.** [SAINT](https://arxiv.org/abs/2505.12109) treats a joint action as an unordered set and uses self-attention across sub-actions, sharing statistical strength across combinations never seen in the dataset.
- **Tree-structured traversal.** [BraVE](https://twkillian.github.io/papers/BraVE_LandersKillianBarnesHartvigsenDoryab_NeurIPS25.pdf) organizes combinatorial actions into a tree so the policy captures sub-action dependence while evaluating only a linear number of joint actions.
- **Offline coverage.** In [offline RL]({{ '/research/offline-reinforcement-learning/' | relative_url }}), fixed logs cover only a tiny fraction of a combinatorial action space, so candidate combinations cannot simply be tested online.

## Open questions

- How should we measure dataset coverage and apply pessimism when almost every joint action is unobserved?
- Do learned action-validity models transfer across tasks with similar sub-actions but different dynamics?
- When is a factored discrete action space better than modeling continuous control directly?
- How can we run off-policy evaluation in [clinical and scientific settings]({{ '/research/clinical-and-scientific-decision-making/' | relative_url }}) where the logging policy covers a vanishing slice of the joint action space?
