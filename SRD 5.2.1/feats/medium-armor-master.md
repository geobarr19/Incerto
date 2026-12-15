---
title: Medium Armor Master
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Proficiency with medium armor
abilities:
  - dex
  - str
benefit_count: 2
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Medium Armor Master
  - Medium Armor Master (2024)
  - Medium Armor Master 5.5e
export_hash: sha256-db49edf7cda8
---

# Medium Armor Master

*general · Level 4+, Proficiency with medium armor | Source: XPHB (5.5e)*

You gain the following benefits.

**Dexterous Wearer.** While you're wearing Medium armor, you can add 3, rather than 2 to your AC if you have a Dexterity score of 16 or higher.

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
  - key: dexterous_wearer
    name: Dexterous Wearer
    text: While you're wearing Medium armor, you can add 3, rather than 2 to your AC if you have a Dexterity score of 16 or higher.
```
