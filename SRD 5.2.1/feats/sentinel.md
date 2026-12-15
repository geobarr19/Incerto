---
title: Sentinel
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
  - Sentinel
  - Sentinel (2024)
  - Sentinel 5.5e
export_hash: sha256-66e596f1514c
---

# Sentinel

*general · Level 4+, Strength 13+, Dexterity 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Guardian.** Immediately after a creature within 5 feet of you takes the Disengage action or hits a target other than you with an attack, you can make an Opportunity Attack against that creature.

**Halt.** When you hit a creature with an Opportunity Attack, the creature's Speed becomes 0 for the rest of the current turn.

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
  - key: guardian
    name: Guardian
    text: Immediately after a creature within 5 feet of you takes the Disengage action or hits a target other than you with an attack, you can make an Opportunity Attack against that creature.
  - key: halt
    name: Halt
    text: When you hit a creature with an Opportunity Attack, the creature's Speed becomes 0 for the rest of the current turn.
```
