---
title: Crossbow Expert
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Dexterity 13+
abilities:
  - dex
benefit_count: 4
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Crossbow Expert
  - Crossbow Expert (2024)
  - Crossbow Expert 5.5e
export_hash: sha256-56c0fa20d0f4
---

# Crossbow Expert

*general · Level 4+, Dexterity 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Ignore Loading.** You ignore the Loading property of the Hand Crossbow, Heavy Crossbow, and Light Crossbow (all called crossbows elsewhere in this feat). If you're holding one of them, you can load a piece of ammunition into it even if you lack a free hand.

**Firing in Melee.** Being within 5 feet of an enemy doesn't impose Disadvantage on your attack rolls with crossbows.

**Dual Wielding.** When you make the extra attack of the Light property, you can add your ability modifier to the damage of the extra attack if that attack is with a crossbow that has the Light property and you aren't already adding that modifier to the damage.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Dexterity score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - dex
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: ignore_loading
    name: Ignore Loading
    text: You ignore the Loading property of the Hand Crossbow, Heavy Crossbow, and Light Crossbow (all called crossbows elsewhere in this feat). If you're holding one of them, you can load a piece of ammunition into it even if you lack a free hand.
  - key: firing_in_melee
    name: Firing in Melee
    text: Being within 5 feet of an enemy doesn't impose Disadvantage on your attack rolls with crossbows.
  - key: dual_wielding
    name: Dual Wielding
    text: When you make the extra attack of the Light property, you can add your ability modifier to the damage of the extra attack if that attack is with a crossbow that has the Light property and you aren't already adding that modifier to the damage.
```
