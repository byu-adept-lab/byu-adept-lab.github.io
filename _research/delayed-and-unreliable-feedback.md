---
title: Delayed and unreliable feedback
card_title: Delayed feedback
eyebrow: Research &middot; Delayed and unreliable feedback
framing: Credit assignment when outcomes arrive late, noisily, or only through imperfect proxies.
summary: >-
  Credit assignment and exploration when outcomes arrive long after a decision
  or only through noisy proxies.
order: 3
tags:
  - RL
  - Delayed Feedback
  - Scientific Discovery
---

## Overview

Many RL algorithms expect dense, immediate, clean rewards. In clinical care and lab experimentation, outcomes often resolve days or weeks after a decision, and the available readout may be a noisy proxy. Delay lengthens the effective horizon, inflates estimator variance, and makes exploration expensive because you cannot quickly check whether a new choice worked. When feedback is also noisy, you have to figure out which earlier decisions actually caused the signal before you can average out the noise.

## Themes

- **Delay thresholds.** Understanding when delay causes an algorithm to fail outright, what governs that threshold, and how delayed feedback biases updates.
- **Long-horizon credit assignment.** Attributing an outcome across several plausible preceding decisions while tracking how uncertain that attribution is.
- **Sparse terminal feedback.** Propagating terminal outcomes back early enough to matter, including distributional methods ([Risk Sensitive Dead-end Identification](https://twkillian.github.io/papers/KillianParbhooGhassemi_2023TMLR.pdf)) that connect to [irreversibility and risk]({{ '/research/irreversibility-and-risk/' | relative_url }}).
- **Irregular observations.** Weighting training signals by measurement timing and fidelity when readouts arrive at uneven intervals.
- **Surrogate signals.** Learning from faster proxy metrics when true outcomes are too slow or expensive, and testing when the proxy preserves policy rankings.
- **Budgeted exploration and pending decisions.** Deciding how many candidates to test, how long to wait for results, and how to include still-pending experiments in the state description.

## Open questions

- Can we predict delay failure thresholds from properties of the environment and estimator ahead of time?
- How should delayed credit assignment interact with coverage limits in [off-policy evaluation]({{ '/research/offline-reinforcement-learning/' | relative_url }})?
- How can we detect from logged data when a fast surrogate disagrees with the true delayed outcome?
- What is the cleanest way to represent pending, unresolved decisions in [clinical and experimental pipelines]({{ '/research/clinical-and-scientific-decision-making/' | relative_url }})?
