---
title: Heavily Armored
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Proficiency with medium armor
abilities:
  - con
  - str
benefit_count: 2
modelled_count: 2
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Heavily Armored
  - Heavily Armored (2024)
  - Heavily Armored 5.5e
export_hash: sha256-7ddb779428c0
---

# Heavily Armored

*general · Level 4+, Proficiency with medium armor | Source: XPHB (5.5e)*

You gain the following benefits.

**Armor Training.** You gain training with Heavy armor.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Constitution or Strength score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - con
          - str
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: armor_training
    name: Armor Training
    text: You gain training with Heavy armor.
    effects:
      - type: armor_training
        category: heavy
```
