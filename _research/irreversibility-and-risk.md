---
title: Irreversibility and risk
card_title: Irreversibility &amp; risk
eyebrow: Research &middot; Irreversibility and risk
framing: Detecting states where good outcomes are no longer reachable, early enough to act.
summary: >-
  Identifying high-risk states and irreversible transitions before an acceptable
  outcome falls out of reach.
order: 2
tags:
  - RL
  - Healthcare
  - Uncertainty
---

## Overview

In safety-critical settings, knowing which actions lead to unrecoverable states is often more practical than trying to learn an optimal policy. Dead-ends are states from which no available sequence of actions leads to an acceptable outcome. Because negative outcomes in historical logs can flag high-risk transitions even when positive trajectories are sparse, reachability and avoidance are often tractable in [offline RL]({{ '/research/offline-reinforcement-learning/' | relative_url }}) regimes where standard value estimation is too noisy to trust.

## Themes

- **Dead-end identification.** Learning separate value functions over failure and success signals to flag states and actions on the path to unrecoverable outcomes ([Medical Dead-ends and Learning to Identify High-Risk States and Treatments](https://twkillian.github.io/papers/FatemiKillianSubramanianGhassemi_2021NeurIPS.pdf)).
- **Risk-sensitive detection.** Using distributional value estimation to model the low-return tail directly, flagging high-risk states earlier at a tunable risk threshold ([Risk Sensitive Dead-end Identification in Safety-Critical Offline Reinforcement Learning](https://twkillian.github.io/papers/KillianParbhooGhassemi_2023TMLR.pdf)).
- **Irregular observation timing.** Confidence in a reachability estimate depends on how recently the state was observed. In [Continuous Time Evidential Distributions for Irregular Time Series](https://twkillian.github.io/papers/KillianZhangHartvigsenAmini_2023IMLH.pdf), uncertainty widens naturally as time passes without new measurements.
- **Action validity.** Learning which actions are safe or admissible separately from expected return, which connects directly to [structured action spaces]({{ '/research/structured-action-spaces/' | relative_url }}).
- **Failure modes under misspecification.** Measuring how reachability constraints degrade when value estimates are biased, especially false-positive rates that could flag recoverable states as unsafe.

## Open questions

- How well does dead-end identification transfer to smaller cohorts or populations with different physiology and dosing?
- How can we constrain policies away from irreversible transitions without making them overly passive?
- How do dead-ends, gradual loss of control, and rare catastrophic events fit inside one unified framework?
- Can safe-policy-improvement bounds be stated in terms of reachability alongside expected return, particularly in [clinical settings]({{ '/research/clinical-and-scientific-decision-making/' | relative_url }})?
