---
title: Telekinetic
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - cha
  - int
  - wis
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Telekinetic
  - Telekinetic (2024)
  - Telekinetic 5.5e
export_hash: sha256-5bea8d06e9b0
---

# Telekinetic

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Minor Telekinesis.** You learn the Mage Hand spell. You can cast it without Verbal or Somatic components, you can make the spectral hand [[Invisible]], and its range and the distance it can be away from you both increase by 30 feet when you cast it. The spell's spellcasting ability is the ability increased by this feat.

**Telekinetic Shove.** As a Bonus Action, you can telekinetically shove one creature you can see within 30 feet of yourself. When you do so, the target must succeed on a Strength saving throw (DC 8 plus the ability modifier of the score increased by this feat and your Proficiency Bonus) or be moved 5 feet toward or away from you.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Intelligence, Wisdom, or Charisma score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - int
          - wis
          - cha
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: minor_telekinesis
    name: Minor Telekinesis
    text: You learn the Mage Hand spell. You can cast it without Verbal or Somatic components, you can make the spectral hand Invisible, and its range and the distance it can be away from you both increase by 30 feet when you cast it. The spell's spellcasting ability is the ability increased by this feat.
  - key: telekinetic_shove
    name: Telekinetic Shove
    text: As a Bonus Action, you can telekinetically shove one creature you can see within 30 feet of yourself. When you do so, the target must succeed on a Strength saving throw (DC 8 plus the ability modifier of the score increased by this feat and your Proficiency Bonus) or be moved 5 feet toward or away from you.
```
