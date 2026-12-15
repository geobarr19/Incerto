---
title: Piercer
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - dex
  - str
benefit_count: 3
modelled_count: 2
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Piercer
  - Piercer (2024)
  - Piercer 5.5e
export_hash: sha256-d640b49dd356
---

# Piercer

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Puncture.** Once per turn, when you hit a creature with an attack that deals Piercing damage, you can reroll one of the attack's damage dice, and you must use the new roll.

**Enhanced Critical.** When you score a Critical Hit that deals Piercing damage to a creature, you can roll one additional damage die when determining the extra Piercing damage the target takes.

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
  - key: puncture
    name: Puncture
    text: Once per turn, when you hit a creature with an attack that deals Piercing damage, you can reroll one of the attack's damage dice, and you must use the new roll.
    effects:
      - mode: reroll
        type: dice_intervention
        scope: damage
        frequency: per_turn
        damageType: piercing
  - key: enhanced_critical
    name: Enhanced Critical
    text: When you score a Critical Hit that deals Piercing damage to a creature, you can roll one additional damage die when determining the extra Piercing damage the target takes.
```
