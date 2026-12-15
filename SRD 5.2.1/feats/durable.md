---
title: Durable
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - con
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Durable
  - Durable (2024)
  - Durable 5.5e
export_hash: sha256-4b6f0cc07d92
---

# Durable

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Defy Death.** You have Advantage on Death Saving Throws.

**Speedy Recovery.** As a Bonus Action, you can expend one of your Hit Point Dice, roll the die, and regain a number of Hit Points equal to the roll.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Constitution score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - con
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: defy_death
    name: Defy Death
    text: You have Advantage on Death Saving Throws.
  - key: speedy_recovery
    name: Speedy Recovery
    text: As a Bonus Action, you can expend one of your Hit Point Dice, roll the die, and regain a number of Hit Points equal to the roll.
```
