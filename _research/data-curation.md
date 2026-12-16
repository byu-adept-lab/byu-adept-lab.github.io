---
title: Data curation
card_title: Data curation
eyebrow: Research &middot; Data curation
framing: Selecting training data and reasoning trajectories for efficient mid-training.
summary: >-
  Learnability-aware data and trajectory selection for budgeted mid-training
  and reasoning distillation.
order: 7
tags:
  - LLMs
  - Data Curation
  - Mid-training
---

## Overview

The examples a model sees during mid-training and supervised fine-tuning heavily shape what it learns and how much compute it takes. Simple surface-quality filters miss an important part of the picture: whether an example is useful depends on the current student model, what has already been selected, and which skills are still underrepresented under a fixed budget.

## Themes

- **Learnability-aware selection.** Selecting examples that measurably reduce the student's loss, rather than relying only on teacher confidence or heuristic quality scores ([LARK](https://arxiv.org/abs/2605.30651)).
- **Coverage and diversity.** Balancing high-value examples against redundancy so a curated dataset spans the behaviors the student actually needs.
- **Trajectory curation.** Selecting and weighting full reasoning traces based on the training signal they provide.
- **Budgeted mid-training.** Keeping selection practical at scale while putting limited data and compute where they move the model most.

## Open questions

- How can we estimate an example's marginal learning value without repeatedly retraining the model?
- How should we define and measure coverage for reasoning behaviors that are hard to label directly?
- When does optimizing for immediate loss reduction diverge from durable generalization?
