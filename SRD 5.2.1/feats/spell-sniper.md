---
title: Spell Sniper
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Spellcasting or Pact Magic feature
abilities:
  - cha
  - int
  - wis
benefit_count: 4
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Spell Sniper
  - Spell Sniper (2024)
  - Spell Sniper 5.5e
export_hash: sha256-6e6a95ccc017
---

# Spell Sniper

*general · Level 4+, Spellcasting or Pact Magic feature | Source: XPHB (5.5e)*

You gain the following benefits.

**Bypass Cover.** Your attack rolls for spells ignore Half Cover and Three-Quarters Cover.

**Casting in Melee.** Being within 5 feet of an enemy doesn't impose Disadvantage on your attack rolls with spells.

**Increased Range.** When you cast a spell that has a range of at least 10 feet and requires you to make an attack roll, you can increase the spell's range by 60 feet.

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
  - key: bypass_cover
    name: Bypass Cover
    text: Your attack rolls for spells ignore Half Cover and Three-Quarters Cover.
  - key: casting_in_melee
    name: Casting in Melee
    text: Being within 5 feet of an enemy doesn't impose Disadvantage on your attack rolls with spells.
  - key: increased_range
    name: Increased Range
    text: When you cast a spell that has a range of at least 10 feet and requires you to make an attack roll, you can increase the spell's range by 60 feet.
```
