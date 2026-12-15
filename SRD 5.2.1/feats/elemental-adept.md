---
title: Elemental Adept
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Spellcasting or Pact Magic feature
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
  - Elemental Adept
  - Elemental Adept (2024)
  - Elemental Adept 5.5e
export_hash: sha256-0002efb870d9
---

# Elemental Adept

*general · Level 4+, Spellcasting or Pact Magic feature | Source: XPHB (5.5e)*

You gain the following benefits.

**Energy Mastery.** Choose one of the following damage types: Acid, Cold, Fire, Lightning, or Thunder. Spells you cast ignore Resistance to damage of the chosen type. In addition, when you roll damage for a spell you cast that deals damage of that type, you can treat any 1 on a damage die as a 2.

**Repeatable.** You can take this feat more than once, but you must choose a different damage type each time for Energy Mastery.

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
  - key: energy_mastery
    name: Energy Mastery
    text: "Choose one of the following damage types: Acid, Cold, Fire, Lightning, or Thunder. Spells you cast ignore Resistance to damage of the chosen type. In addition, when you roll damage for a spell you cast that deals damage of that type, you can treat any 1 on a damage die as a 2."
  - key: repeatable
    name: Repeatable
    text: You can take this feat more than once, but you must choose a different damage type each time for Energy Mastery.
```
