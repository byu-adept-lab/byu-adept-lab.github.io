---
title: Language model reasoning
card_title: LLM reasoning
eyebrow: Research &middot; Language model reasoning
framing: Training language models to reason more effectively, efficiently, and reliably.
summary: >-
  RL, distillation, and inference-aware training methods for more efficient and
  reliable multi-step reasoning in language models.
order: 6
tags:
  - LLMs
  - Reasoning
  - RL
---

## Overview

Multi-step reasoning in language models is a sequential decision problem: the model generates tokens one at a time, often gets feedback only at the end of a full trace, and has to trade off exploration, accuracy, response length, and compute. Our work looks at making RL and distillation loops more sample-efficient and more reliable, including fixing subtle bugs caused by mismatches between training and inference stacks.

## Themes

- **Reasoning distillation.** Transferring problem-solving behavior from a stronger teacher to a smaller student without wasting rollout or training compute.
- **Rollout efficiency.** Reusing trajectories across updates, allocating sampling budgets well ([IsoCompute Playbook](https://arxiv.org/abs/2603.12151)), and focusing compute on informative problems.
- **Training-inference mismatch.** Correcting probability discrepancies when one engine generates rollouts and another computes policy updates ([CIS](https://arxiv.org/abs/2609.32444)).
- **Reliable termination.** Handling equivalent end-of-sequence tokens consistently during distillation so models stop cleanly instead of inflating response length ([When EOS Tokens Disagree](https://arxiv.org/abs/2609.20511)).
- **Monitorable and compositional reasoning.** Shaping reasoning traces so they can be inspected, supervised, and recombined across tasks.

## Open questions

- How can we estimate the learning value of a reasoning trajectory before paying to train on it?
- Which forms of off-policy trajectory reuse save rollouts without collapsing policy diversity?
- How do we separate genuine model improvements from quirks of the training and inference stack?
- How should we evaluate reasoning quality, token efficiency, and reliability together?
