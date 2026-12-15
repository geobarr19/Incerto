---
title: Shield Master
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Proficiency with shield armor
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
  - Shield Master
  - Shield Master (2024)
  - Shield Master 5.5e
export_hash: sha256-d59e5be00970
---

# Shield Master

*general · Level 4+, Proficiency with shield armor | Source: XPHB (5.5e)*

You gain the following benefits.

**Shield Bash.** If you attack a creature within 5 feet of you as part of the Attack action and hit with a Melee weapon, you can immediately bash the target with your Shield if it's equipped, forcing the target to make a Strength saving throw (DC 8 plus your Strength modifier and Proficiency Bonus). On a failed save, you either push the target 5 feet from you or cause it to have the [[Prone]] condition (your choice). You can use this benefit only once on each of your turns.

**Interpose Shield.** If you're subjected to an effect that allows you to make a Dexterity saving throw to take only half damage, you can take a Reaction to take no damage if you succeed on the saving throw and are holding a Shield.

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
  - key: shield_bash
    name: Shield Bash
    text: If you attack a creature within 5 feet of you as part of the Attack action and hit with a Melee weapon, you can immediately bash the target with your Shield if it's equipped, forcing the target to make a Strength saving throw (DC 8 plus your Strength modifier and Proficiency Bonus). On a failed save, you either push the target 5 feet from you or cause it to have the Prone condition (your choice). You can use this benefit only once on each of your turns.
  - key: interpose_shield
    name: Interpose Shield
    text: If you're subjected to an effect that allows you to make a Dexterity saving throw to take only half damage, you can take a Reaction to take no damage if you succeed on the saving throw and are holding a Shield.
```
