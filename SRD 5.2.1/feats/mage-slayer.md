---
title: Mage Slayer
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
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
  - Mage Slayer
  - Mage Slayer (2024)
  - Mage Slayer 5.5e
export_hash: sha256-fd0b1a129278
---

# Mage Slayer

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Concentration Breaker.** When you damage a creature that is Concentration, it has Disadvantage on the saving throw it makes to maintain Concentration.

**Guarded Mind.** If you fail an Intelligence, a Wisdom, or a Charisma saving throw, you can cause yourself to succeed instead. Once you use this benefit, you can't use it again until you finish a Short or Long Rest.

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
  - key: concentration_breaker
    name: Concentration Breaker
    text: When you damage a creature that is Concentration, it has Disadvantage on the saving throw it makes to maintain Concentration.
  - key: guarded_mind
    name: Guarded Mind
    text: If you fail an Intelligence, a Wisdom, or a Charisma saving throw, you can cause yourself to succeed instead. Once you use this benefit, you can't use it again until you finish a Short or Long Rest.
```
