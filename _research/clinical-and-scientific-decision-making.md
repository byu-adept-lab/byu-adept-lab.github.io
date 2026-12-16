---
title: Clinical and scientific decision-making
card_title: Clinical &amp; scientific
eyebrow: Research &middot; Clinical and scientific decision-making
framing: Applied problems in clinical care and automated experimentation that motivate our methods.
summary: >-
  Clinical care and automated experimentation, where sequential decisions face
  partial observability, delay, and real-world risk.
order: 5
tags:
  - Healthcare
  - Clinical
  - Scientific Discovery
---

## Overview

Clinical care and automated experimentation motivate much of the lab's methodological work. Medical records combine almost every hard constraint at once: irregular and incomplete observations, treatment logs confounded by clinician judgment, delayed outcomes, irreversible patient states, and multi-part interventions. Automated experimentation shares much of that sequential structure, with the added twist of selecting new experiments under a tight budget while earlier runs are still pending.

## Themes

- **State representation for clinical time series.** Irregularly sampled medical records require learned state summaries, and those modeling choices measurably affect downstream policies ([An Empirical Study of Representation Learning for Reinforcement Learning in Healthcare](https://twkillian.github.io/papers/KillianZhangSubramanianFatemiGhassemi_2020ML4H.pdf)).
- **Confounded observational logs.** Treatment decisions depend on unobserved patient context, so making identifying assumptions explicit is essential; see [offline RL]({{ '/research/offline-reinforcement-learning/' | relative_url }}).
- **Transfer across populations and sites.** Using counterfactual reasoning and structural inductive biases to transfer policies across clinical settings ([Counterfactual Transfer via Inductive Bias in Clinical Settings](https://biases-invariances-generalization.github.io/pdf/big_40.pdf)).
- **High-risk and unrecoverable states.** Learning which treatments to avoid from negative outcomes ([Medical Dead-ends](https://twkillian.github.io/papers/FatemiKillianSubramanianGhassemi_2021NeurIPS.pdf)); see [irreversibility and risk]({{ '/research/irreversibility-and-risk/' | relative_url }}).
- **Multi-part interventions.** Handling treatments and experimental protocols that set several interacting choices at once; see [structured action spaces]({{ '/research/structured-action-spaces/' | relative_url }}).
- **Person-centered adaptation.** Building policies that adapt to individual patients and local constraints, rather than optimizing only for population averages.
- **Sequential experimental design.** Planning experiments under delayed, noisy proxies and pending trials; see [delayed and unreliable feedback]({{ '/research/delayed-and-unreliable-feedback/' | relative_url }}).

## Open questions

- How can we state the assumptions behind a decision-support method clearly enough that clinicians or experimentalists can tell when they apply?
- How do we separate physiological variation from clinician habits or resource constraints in medical records so policies do not copy institutional artifacts?
- What evidence should an offline-learned policy clear before prospective evaluation?
- Which parts of our clinical methodology transfer cleanly to automated experimental pipelines, and where do the two settings diverge?

See also my PhD thesis, [Clinically Motivated Sequential Decision Making Under Uncertainty in Offline Settings](https://utoronto.scholaris.ca/items/dba5032c-47a8-4ed2-9cb3-2cbf90d26e11).
