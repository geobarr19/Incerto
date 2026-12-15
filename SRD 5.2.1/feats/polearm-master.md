---
title: Polearm Master
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Strength 13+, Dexterity 13+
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
  - Polearm Master
  - Polearm Master (2024)
  - Polearm Master 5.5e
export_hash: sha256-ffacc8462df2
---

# Polearm Master

*general · Level 4+, Strength 13+, Dexterity 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Pole Strike.** Immediately after you take the Attack action and attack with a Quarterstaff, a Spear, or a weapon that has the Heavy and Reach properties, you can use a Bonus Action to make a melee attack with the opposite end of the weapon. The weapon deals Bludgeoning damage, and the weapon's damage die for this attack is a d4.

**Reactive Strike.** While you're holding a Quarterstaff, a Spear, or a weapon that has the Heavy and Reach properties, you can take a Reaction to make one melee attack against a creature that enters the reach you have with that weapon.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Dexterity or Strength score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - dex
          - str
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: pole_strike
    name: Pole Strike
    text: Immediately after you take the Attack action and attack with a Quarterstaff, a Spear, or a weapon that has the Heavy and Reach properties, you can use a Bonus Action to make a melee attack with the opposite end of the weapon. The weapon deals Bludgeoning damage, and the weapon's damage die for this attack is a d4.
  - key: reactive_strike
    name: Reactive Strike
    text: While you're holding a Quarterstaff, a Spear, or a weapon that has the Heavy and Reach properties, you can take a Reaction to make one melee attack against a creature that enters the reach you have with that weapon.
```
