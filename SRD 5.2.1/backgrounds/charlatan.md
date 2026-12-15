---
title: Charlatan
source: XPHB
edition: 5.5e
origin_feat: Skilled
abilities:
  - cha
  - con
  - dex
skill_proficiencies:
  - deception
  - sleight of hand
tags:
  - background
  - ability/cha
  - ability/con
  - ability/dex
  - feat/skilled
  - 5-5e
  - xphb
aliases:
  - Charlatan
  - Charlatan (2024)
  - Charlatan 5.5e
export_hash: sha256-1a4ede0f1677
---

# Charlatan

*Charisma/Constitution/Dexterity · Skilled | Source: XPHB (5.5e)*

- **Ability Scores:** Dexterity, Constitution, Charisma
- **Feat:** Skilled
- **Skill Proficiencies:** Deception, Sleight of Hand
- **Tool Proficiency:** Forgery Kit
- **Equipment:** Choose A or B: (A) Forgery Kit, Costume, Fine Clothes, 15 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Dexterity, Constitution, Charisma
      - **Feat:** Skilled
      - **Skill Proficiencies:** Deception, Sleight of Hand
      - **Tool Proficiency:** Forgery Kit
      - **Equipment:** Choose A or B: (A) Forgery Kit, Costume, Fine Clothes, 15 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - dex
          - con
          - cha
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - dex
          - con
          - cha
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - deception: true
    sleight of hand: true
tool_proficiencies:
  - forgery kit: true
starting_equipment:
  - A:
      - item: forgery kit|xphb
      - item: costume|xphb
      - item: fine clothes|xphb
      - value: 1500
    B:
      - value: 5000
```
