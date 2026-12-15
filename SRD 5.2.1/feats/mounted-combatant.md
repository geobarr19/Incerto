---
title: Mounted Combatant
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - dex
  - str
  - wis
benefit_count: 4
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Mounted Combatant
  - Mounted Combatant (2024)
  - Mounted Combatant 5.5e
export_hash: sha256-e33f88fb07f0
---

# Mounted Combatant

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Mounted Strike.** While mounted, you have Advantage on attack rolls against any unmounted creature within 5 feet of your mount that is at least one size smaller than the mount.

**Leap Aside.** If your mount is subjected to an effect that allows it to make a Dexterity saving throw to take only half damage, it instead takes no damage if it succeeds on the saving throw and only half damage if it fails. For your mount to gain this benefit, you must be riding it, and neither of you can have the [[Incapacitated]] condition.

**Veer.** While mounted, you can force an attack that hits your mount to hit you instead if you don't have the [[Incapacitated]] condition.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Strength, Dexterity, or Wisdom score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - str
          - dex
          - wis
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: mounted_strike
    name: Mounted Strike
    text: While mounted, you have Advantage on attack rolls against any unmounted creature within 5 feet of your mount that is at least one size smaller than the mount.
  - key: leap_aside
    name: Leap Aside
    text: If your mount is subjected to an effect that allows it to make a Dexterity saving throw to take only half damage, it instead takes no damage if it succeeds on the saving throw and only half damage if it fails. For your mount to gain this benefit, you must be riding it, and neither of you can have the Incapacitated condition.
  - key: veer
    name: Veer
    text: While mounted, you can force an attack that hits your mount to hit you instead if you don't have the Incapacitated condition.
```
