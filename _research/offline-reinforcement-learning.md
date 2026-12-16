---
title: Offline reinforcement learning
card_title: Offline RL
eyebrow: Research &middot; Offline RL
framing: Learning and evaluating policies from fixed logs of past decisions without further interaction.
summary: >-
  Learning and evaluating policies from historical decision logs when you cannot
  collect new online data.
order: 1
tags:
  - RL
  - Offline RL
---

## Overview

Offline reinforcement learning trains policies from fixed logs of prior decisions, without querying the environment for new data. Because coverage reflects whatever behavior policy generated the log, unconstrained value updates tend to overestimate actions with the least support. Our work focuses on staying within what the data supports and being honest about what can and cannot be concluded from a finite, confounded dataset.

## Themes

- **Support and pessimism.** Separating genuinely high-value actions from poorly covered ones, and tuning conservatism so it avoids extrapolation errors without collapsing back to the logging policy.
- **Confounding in observational logs.** Clinical and scientific logs are collected by people conditioning on factors that never make it into the record. We study counterfactual transfer and explicit identifying assumptions, as in [Counterfactually Guided Policy Transfer in Clinical Settings](https://twkillian.github.io/papers/KillianGhassemiJoshi_2022CHIL.pdf).
- **Off-policy evaluation.** Importance-weighted and doubly-robust estimators over long horizons with limited overlap, emphasizing confidence intervals and safe-policy-improvement bounds over point estimates.
- **Partial observability.** Offline policies act on learned summaries of incomplete histories, and representation choices change the resulting policy substantially ([An Empirical Study of Representation Learning for Reinforcement Learning in Healthcare](https://twkillian.github.io/papers/KillianZhangSubramanianFatemiGhassemi_2020ML4H.pdf)).
- **Small-data regimes.** When a dataset is too small to identify an optimal policy, negative outcomes can still identify actions to avoid ([Medical Dead-ends and Learning to Identify High-Risk States and Treatments](https://twkillian.github.io/papers/FatemiKillianSubramanianGhassemi_2021NeurIPS.pdf)).
- **Large action spaces.** Scoring every action becomes intractable well before statistical limits hit; see [structured action spaces]({{ '/research/structured-action-spaces/' | relative_url }}) and [BraVE](https://twkillian.github.io/papers/BraVE_LandersKillianBarnesHartvigsenDoryab_NeurIPS25.pdf).

## Open questions

- Do method rankings from standard offline RL benchmarks still hold at the smaller dataset sizes common in practice?
- How should pessimism behave when uncertainty comes from unobserved confounding alongside sampling noise?
- What can off-policy evaluation establish when outcomes are delayed, proxied, or irregularly observed? See [delayed and unreliable feedback]({{ '/research/delayed-and-unreliable-feedback/' | relative_url }}).
- How should value estimates behave near states where good outcomes are no longer reachable? See [irreversibility and risk]({{ '/research/irreversibility-and-risk/' | relative_url }}).
