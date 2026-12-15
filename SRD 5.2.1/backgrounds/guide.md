---
title: Guide
source: XPHB
edition: 5.5e
origin_feat: Magic Initiate (Druid)
abilities:
  - con
  - dex
  - wis
skill_proficiencies:
  - stealth
  - survival
tags:
  - background
  - ability/con
  - ability/dex
  - ability/wis
  - feat/magic-initiate-druid
  - 5-5e
  - xphb
aliases:
  - Guide
  - Guide (2024)
  - Guide 5.5e
export_hash: sha256-f922537a8f3e
---

# Guide

*Constitution/Dexterity/Wisdom · Magic Initiate (Druid) | Source: XPHB (5.5e)*

- **Ability Scores:** Dexterity, Constitution, Wisdom
- **Feat:** Magic Initiate (Druid)
- **Skill Proficiencies:** Stealth, Survival
- **Tool Proficiency:** Cartographer's Tools
- **Equipment:** Choose A or B: (A) Shortbow, 20 Arrows, Cartographer's Tools, Bedroll, Quiver, Tent, Traveler's Clothes, 3 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Dexterity, Constitution, Wisdom
      - **Feat:** Magic Initiate (Druid)
      - **Skill Proficiencies:** Stealth, Survival
      - **Tool Proficiency:** Cartographer's Tools
      - **Equipment:** Choose A or B: (A) Shortbow, 20 Arrows, Cartographer's Tools, Bedroll, Quiver, Tent, Traveler's Clothes, 3 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - dex
          - con
          - wis
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - dex
          - con
          - wis
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - stealth: true
    survival: true
tool_proficiencies:
  - cartographer's tools: true
starting_equipment:
  - A:
      - item: shortbow|xphb
      - item: arrows (20)|xphb
      - item: cartographer's tools|xphb
      - item: bedroll|xphb
      - item: quiver|xphb
      - item: tent|xphb
      - item: traveler's clothes|xphb
      - value: 300
    B:
      - value: 5000
```
