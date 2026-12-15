---
title: Hermit
source: XPHB
edition: 5.5e
origin_feat: Healer
abilities:
  - cha
  - con
  - wis
skill_proficiencies:
  - medicine
  - religion
tags:
  - background
  - ability/cha
  - ability/con
  - ability/wis
  - feat/healer
  - 5-5e
  - xphb
aliases:
  - Hermit
  - Hermit (2024)
  - Hermit 5.5e
export_hash: sha256-2b074fad89c8
---

# Hermit

*Charisma/Constitution/Wisdom · Healer | Source: XPHB (5.5e)*

- **Ability Scores:** Constitution, Wisdom, Charisma
- **Feat:** Healer
- **Skill Proficiencies:** Medicine, Religion
- **Tool Proficiency:** Herbalism Kit
- **Equipment:** Choose A or B: (A) Quarterstaff, Herbalism Kit, Bedroll, Book (philosophy), Lamp, Oil (3 flasks), Traveler's Clothes, 16 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Constitution, Wisdom, Charisma
      - **Feat:** Healer
      - **Skill Proficiencies:** Medicine, Religion
      - **Tool Proficiency:** Herbalism Kit
      - **Equipment:** Choose A or B: (A) Quarterstaff, Herbalism Kit, Bedroll, Book (philosophy), Lamp, Oil (3 flasks), Traveler's Clothes, 16 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - con
          - wis
          - cha
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - con
          - wis
          - cha
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - medicine: true
    religion: true
tool_proficiencies:
  - herbalism kit: true
starting_equipment:
  - A:
      - item: quarterstaff|xphb
      - item: herbalism kit|xphb
      - item: bedroll|xphb
      - item: book|xphb
      - item: lamp|xphb
      - item: oil|xphb
        quantity: 3
      - item: traveler's clothes|xphb
      - value: 1600
    B:
      - value: 5000
```
