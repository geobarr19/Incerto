---
title: Slasher
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - dex
  - str
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Slasher
  - Slasher (2024)
  - Slasher 5.5e
export_hash: sha256-b6fc66bb9072
---

# Slasher

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Hamstring.** Once per turn when you hit a creature with an attack that deals Slashing damage, you can reduce the Speed of that creature by 10 feet until the start of your next turn.

**Enhanced Critical.** When you score a Critical Hit that deals Slashing damage to a creature, it has Disadvantage on attack rolls until the start of your next turn.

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
  - key: hamstring
    name: Hamstring
    text: Once per turn when you hit a creature with an attack that deals Slashing damage, you can reduce the Speed of that creature by 10 feet until the start of your next turn.
  - key: enhanced_critical
    name: Enhanced Critical
    text: When you score a Critical Hit that deals Slashing damage to a creature, it has Disadvantage on attack rolls until the start of your next turn.
```
