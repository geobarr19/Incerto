---
title: Crusher
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - con
  - str
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Crusher
  - Crusher (2024)
  - Crusher 5.5e
export_hash: sha256-d4ff8b7465da
---

# Crusher

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Push.** Once per turn, when you hit a creature with an attack that deals Bludgeoning damage, you can move it 5 feet to an unoccupied space if the target is no more than one size larger than you.

**Enhanced Critical.** When you score a Critical Hit that deals Bludgeoning damage to a creature, attack rolls against that creature have Advantage until the start of your next turn.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Strength or Constitution score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - str
          - con
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: push
    name: Push
    text: Once per turn, when you hit a creature with an attack that deals Bludgeoning damage, you can move it 5 feet to an unoccupied space if the target is no more than one size larger than you.
  - key: enhanced_critical
    name: Enhanced Critical
    text: When you score a Critical Hit that deals Bludgeoning damage to a creature, attack rolls against that creature have Advantage until the start of your next turn.
```
