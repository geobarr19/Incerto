---
title: Observant
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Intelligence 13+, Wisdom 13+
abilities:
  - int
  - wis
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Observant
  - Observant (2024)
  - Observant 5.5e
export_hash: sha256-9836ac87afc3
---

# Observant

*general · Level 4+, Intelligence 13+, Wisdom 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Keen Observer.** Choose one of the following skills: Insight, Investigation, or Perception. If you lack proficiency with the chosen skill, you gain proficiency in it, and if you already have proficiency in it, you gain Expertise in it.

**Quick Search.** You can take the Search action as a Bonus Action.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Intelligence or Wisdom score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - int
          - wis
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: keen_observer
    name: Keen Observer
    text: "Choose one of the following skills: Insight, Investigation, or Perception. If you lack proficiency with the chosen skill, you gain proficiency in it, and if you already have proficiency in it, you gain Expertise in it."
  - key: quick_search
    name: Quick Search
    text: You can take the Search action as a Bonus Action.
```
