---
title: Defensive Duelist
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Dexterity 13+
abilities:
  - dex
benefit_count: 2
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Defensive Duelist
  - Defensive Duelist (2024)
  - Defensive Duelist 5.5e
export_hash: sha256-110bcebc8234
---

# Defensive Duelist

*general · Level 4+, Dexterity 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Parry.** If you're holding a Finesse weapon and another creature hits you with a melee attack, you can take a Reaction to add your Proficiency Bonus to your Armor Class, potentially causing the attack to miss you. You gain this bonus to your AC against melee attacks until the start of your next turn.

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
  - key: parry
    name: Parry
    text: If you're holding a Finesse weapon and another creature hits you with a melee attack, you can take a Reaction to add your Proficiency Bonus to your Armor Class, potentially causing the attack to miss you. You gain this bonus to your AC against melee attacks until the start of your next turn.
```
