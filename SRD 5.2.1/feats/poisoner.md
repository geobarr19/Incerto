---
title: Poisoner
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - dex
  - int
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Poisoner
  - Poisoner (2024)
  - Poisoner 5.5e
export_hash: sha256-e194beaac795
---

# Poisoner

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Potent Poison.** When you make a damage roll that deals Poison damage, it ignores Resistance to Poison damage.

**Brew Poison.** You gain proficiency with the Poisoner's Kit. With 1 hour of work using such a kit and expending 50 GP worth of materials, you can create a number of poison doses equal to your Proficiency Bonus. As a Bonus Action, you can apply a poison dose to a weapon or piece of ammunition. Once applied, the poison retains its potency for 1 minute or until you deal damage with the poisoned item, whichever is shorter. When a creature takes damage from the poisoned item, that creature must succeed on a Constitution saving throw (DC 8 plus the modifier of the ability increased by this feat and your Proficiency Bonus) or take 2d8 Poison damage and have the [[Poisoned]] condition until the end of your next turn.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Dexterity or Intelligence score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - dex
          - int
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: potent_poison
    name: Potent Poison
    text: When you make a damage roll that deals Poison damage, it ignores Resistance to Poison damage.
  - key: brew_poison
    name: Brew Poison
    text: You gain proficiency with the Poisoner's Kit. With 1 hour of work using such a kit and expending 50 GP worth of materials, you can create a number of poison doses equal to your Proficiency Bonus. As a Bonus Action, you can apply a poison dose to a weapon or piece of ammunition. Once applied, the poison retains its potency for 1 minute or until you deal damage with the poisoned item, whichever is shorter. When a creature takes damage from the poisoned item, that creature must succeed on a Constitution saving throw (DC 8 plus the modifier of the ability increased by this feat and your Proficiency Bonus) or take 2d8 Poison damage and have the Poisoned condition until the end of your next turn.
```
