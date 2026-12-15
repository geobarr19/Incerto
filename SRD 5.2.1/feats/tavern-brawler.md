---
title: Tavern Brawler
source: XPHB
edition: 5.5e
kind: origin
benefit_count: 4
modelled_count: 2
tags:
  - feat
  - feat/origin
  - 5-5e
  - xphb
aliases:
  - Tavern Brawler
  - Tavern Brawler (2024)
  - Tavern Brawler 5.5e
export_hash: sha256-66c21a557f46
---

# Tavern Brawler

*origin | Source: XPHB (5.5e)*

You gain the following benefits.

**Enhanced Unarmed Strike.** When you hit with your Unarmed Strike and deal damage, you can deal Bludgeoning damage equal to 1d4 plus your Strength modifier instead of the normal damage of an Unarmed Strike.

**Damage Rerolls.** Whenever you roll a damage die for your Unarmed Strike, you can reroll the die if it rolls a 1, and you must use the new roll.

**Improvised Weaponry.** You have proficiency with improvised weapons.

**Push.** When you hit a creature with an Unarmed Strike as part of the Attack action on your turn, you can deal damage to the target and also push it 5 feet away from you. You can use this benefit only once per turn.

```vault-feat
benefits:
  - key: overview
    text: You gain the following benefits.
  - key: enhanced_unarmed_strike
    name: Enhanced Unarmed Strike
    text: When you hit with your Unarmed Strike and deal damage, you can deal Bludgeoning damage equal to 1d4 plus your Strength modifier instead of the normal damage of an Unarmed Strike.
    effects:
      - type: unarmed_strike_die
        die: 4
  - key: damage_rerolls
    name: Damage Rerolls
    text: Whenever you roll a damage die for your Unarmed Strike, you can reroll the die if it rolls a 1, and you must use the new roll.
  - key: improvised_weaponry
    name: Improvised Weaponry
    text: You have proficiency with improvised weapons.
    effects:
      - type: weapon_proficiency
        category: improvised
  - key: push
    name: Push
    text: When you hit a creature with an Unarmed Strike as part of the Attack action on your turn, you can deal damage to the target and also push it 5 feet away from you. You can use this benefit only once per turn.
```
