---
title: Martial Weapon Training
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - dex
  - str
benefit_count: 2
modelled_count: 2
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Martial Weapon Training
  - Martial Weapon Training (2024)
  - Martial Weapon Training 5.5e
export_hash: sha256-a188c563cd25
---

# Martial Weapon Training

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Weapon Proficiency.** You gain proficiency with Martial weapons.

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
  - key: weapon_proficiency
    name: Weapon Proficiency
    text: You gain proficiency with Martial weapons.
    effects:
      - type: weapon_proficiency
        category: martial
```
