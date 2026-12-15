---
title: Merchant
source: XPHB
edition: 5.5e
origin_feat: Lucky
abilities:
  - cha
  - con
  - int
skill_proficiencies:
  - animal handling
  - persuasion
tags:
  - background
  - ability/cha
  - ability/con
  - ability/int
  - feat/lucky
  - 5-5e
  - xphb
aliases:
  - Merchant
  - Merchant (2024)
  - Merchant 5.5e
export_hash: sha256-411ca3d9886c
---

# Merchant

*Charisma/Constitution/Intelligence · Lucky | Source: XPHB (5.5e)*

- **Ability Scores:** Constitution, Intelligence, Charisma
- **Feat:** Lucky
- **Skill Proficiencies:** Animal Handling, Persuasion
- **Tool Proficiency:** Navigator's Tools
- **Equipment:** Choose A or B: (A) Navigator's Tools, 2 Pouches, Traveler's Clothes, 22 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Constitution, Intelligence, Charisma
      - **Feat:** Lucky
      - **Skill Proficiencies:** Animal Handling, Persuasion
      - **Tool Proficiency:** Navigator's Tools
      - **Equipment:** Choose A or B: (A) Navigator's Tools, 2 Pouches, Traveler's Clothes, 22 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - con
          - int
          - cha
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - con
          - int
          - cha
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - animal handling: true
    persuasion: true
tool_proficiencies:
  - navigator's tools: true
starting_equipment:
  - A:
      - item: navigator's tools|xphb
      - item: pouch|xphb
        quantity: 2
      - item: traveler's clothes|xphb
      - value: 2200
    B:
      - value: 5000
```
