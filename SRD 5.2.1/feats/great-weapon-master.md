---
title: Great Weapon Master
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Strength 13+
abilities:
  - str
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Great Weapon Master
  - Great Weapon Master (2024)
  - Great Weapon Master 5.5e
export_hash: sha256-a89076617ce6
---

# Great Weapon Master

*general · Level 4+, Strength 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Heavy Weapon Mastery.** When you hit a creature with a weapon that has the Heavy property as part of the Attack action on your turn, you can cause the weapon to deal extra damage to the target. The extra damage equals your Proficiency Bonus.

**Hew.** Immediately after you score a Critical Hit with a Melee weapon or reduce a creature to 0 Hit Points with one, you can make one attack with the same weapon as a Bonus Action.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Strength score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - str
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: heavy_weapon_mastery
    name: Heavy Weapon Mastery
    text: When you hit a creature with a weapon that has the Heavy property as part of the Attack action on your turn, you can cause the weapon to deal extra damage to the target. The extra damage equals your Proficiency Bonus.
  - key: hew
    name: Hew
    text: Immediately after you score a Critical Hit with a Melee weapon or reduce a creature to 0 Hit Points with one, you can make one attack with the same weapon as a Bonus Action.
```
