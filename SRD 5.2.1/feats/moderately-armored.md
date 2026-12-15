---
title: Moderately Armored
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Proficiency with light armor
abilities:
  - dex
  - str
benefit_count: 2
modelled_count: 2
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Moderately Armored
  - Moderately Armored (2024)
  - Moderately Armored 5.5e
export_hash: sha256-6334ad41a5c9
---

# Moderately Armored

*general · Level 4+, Proficiency with light armor | Source: XPHB (5.5e)*

You gain the following benefits.

**Armor Training.** You gain training with Medium armor.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Strength or Dexterity score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - str
          - dex
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: armor_training
    name: Armor Training
    text: You gain training with Medium armor.
    effects:
      - type: armor_training
        category: medium
```
