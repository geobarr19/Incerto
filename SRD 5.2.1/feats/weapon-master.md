---
title: Weapon Master
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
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
  - Weapon Master
  - Weapon Master (2024)
  - Weapon Master 5.5e
export_hash: sha256-4bc7ad141e9a
---

# Weapon Master

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Mastery Property.** Your training with weapons allows you to use the mastery property of one kind of Simple or Martial weapon of your choice, provided you have proficiency with it. Whenever you finish a Long Rest, you can change the kind of weapon to another eligible kind.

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
  - key: mastery_property
    name: Mastery Property
    text: Your training with weapons allows you to use the mastery property of one kind of Simple or Martial weapon of your choice, provided you have proficiency with it. Whenever you finish a Long Rest, you can change the kind of weapon to another eligible kind.
```
