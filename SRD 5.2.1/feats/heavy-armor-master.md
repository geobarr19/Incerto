---
title: Heavy Armor Master
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Proficiency with heavy armor
abilities:
  - con
  - str
benefit_count: 2
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Heavy Armor Master
  - Heavy Armor Master (2024)
  - Heavy Armor Master 5.5e
export_hash: sha256-675cbe2f064a
---

# Heavy Armor Master

*general · Level 4+, Proficiency with heavy armor | Source: XPHB (5.5e)*

You gain the following benefits.

**Damage Reduction.** When you're hit by an attack while you're wearing Heavy armor, any Bludgeoning, Piercing, and Slashing damage dealt to you by that attack is reduced by an amount equal to your Proficiency Bonus.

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
  - key: damage_reduction
    name: Damage Reduction
    text: When you're hit by an attack while you're wearing Heavy armor, any Bludgeoning, Piercing, and Slashing damage dealt to you by that attack is reduced by an amount equal to your Proficiency Bonus.
```
