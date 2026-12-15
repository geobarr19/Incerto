---
title: Dual Wielder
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
  - Dual Wielder
  - Dual Wielder (2024)
  - Dual Wielder 5.5e
export_hash: sha256-f546a0fcb495
---

# Dual Wielder

*general · Level 4+, Strength 13+, Dexterity 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Enhanced Dual Wielding.** When you take the Attack action on your turn and attack with a weapon that has the Light property, you can make one extra attack as a Bonus Action later on the same turn with a different weapon, which must be a Melee weapon that lacks the Two-Handed property. You don't add your ability modifier to the extra attack's damage unless that modifier is negative.

**Quick Draw.** You can draw or stow two weapons that lack the Two-Handed property when you would normally be able to draw or stow only one.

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
  - key: enhanced_dual_wielding
    name: Enhanced Dual Wielding
    text: When you take the Attack action on your turn and attack with a weapon that has the Light property, you can make one extra attack as a Bonus Action later on the same turn with a different weapon, which must be a Melee weapon that lacks the Two-Handed property. You don't add your ability modifier to the extra attack's damage unless that modifier is negative.
  - key: quick_draw
    name: Quick Draw
    text: You can draw or stow two weapons that lack the Two-Handed property when you would normally be able to draw or stow only one.
```
