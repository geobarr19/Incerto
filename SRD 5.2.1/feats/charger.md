---
title: Charger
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
  - Charger
  - Charger (2024)
  - Charger 5.5e
export_hash: sha256-9a7111e1177f
---

# Charger

*general · Level 4+, Strength 13+, Dexterity 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Improved Dash.** When you take the Dash action, your Speed increases by 10 feet for that action.

**Charge Attack.** If you move at least 10 feet in a straight line toward a target immediately before hitting it with a melee attack roll as part of the Attack action, choose one of the following effects: gain a 1d8 bonus to the attack's damage roll, or push the target up to 10 feet away if it is no more than one size larger than you. You can use this benefit only once on each of your turns.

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
  - key: improved_dash
    name: Improved Dash
    text: When you take the Dash action, your Speed increases by 10 feet for that action.
  - key: charge_attack
    name: Charge Attack
    text: "If you move at least 10 feet in a straight line toward a target immediately before hitting it with a melee attack roll as part of the Attack action, choose one of the following effects: gain a 1d8 bonus to the attack's damage roll, or push the target up to 10 feet away if it is no more than one size larger than you. You can use this benefit only once on each of your turns."
```
