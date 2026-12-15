---
title: Farmer
source: XPHB
edition: 5.5e
origin_feat: Tough
abilities:
  - con
  - str
  - wis
skill_proficiencies:
  - animal handling
  - nature
tags:
  - background
  - ability/con
  - ability/str
  - ability/wis
  - feat/tough
  - 5-5e
  - xphb
aliases:
  - Farmer
  - Farmer (2024)
  - Farmer 5.5e
export_hash: sha256-6173e10b15cc
---

# Farmer

*Constitution/Strength/Wisdom · Tough | Source: XPHB (5.5e)*

- **Ability Scores:** Strength, Constitution, Wisdom
- **Feat:** Tough
- **Skill Proficiencies:** Animal Handling, Nature
- **Tool Proficiency:** Carpenter's Tools
- **Equipment:** Choose A or B: (A) Sickle, Carpenter's Tools, Healer's Kit, Iron Pot, Shovel, Traveler's Clothes, 30 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Strength, Constitution, Wisdom
      - **Feat:** Tough
      - **Skill Proficiencies:** Animal Handling, Nature
      - **Tool Proficiency:** Carpenter's Tools
      - **Equipment:** Choose A or B: (A) Sickle, Carpenter's Tools, Healer's Kit, Iron Pot, Shovel, Traveler's Clothes, 30 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - str
          - con
          - wis
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - str
          - con
          - wis
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - animal handling: true
    nature: true
tool_proficiencies:
  - carpenter's tools: true
starting_equipment:
  - A:
      - item: sickle|xphb
      - item: carpenter's tools|xphb
      - item: healer's kit|xphb
      - item: iron pot|xphb
      - item: shovel|xphb
      - item: traveler's clothes|xphb
      - value: 3000
    B:
      - value: 5000
```
