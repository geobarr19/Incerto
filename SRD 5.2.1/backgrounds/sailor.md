---
title: Sailor
source: XPHB
edition: 5.5e
origin_feat: Tavern Brawler
abilities:
  - dex
  - str
  - wis
skill_proficiencies:
  - acrobatics
  - perception
tags:
  - background
  - ability/dex
  - ability/str
  - ability/wis
  - feat/tavern-brawler
  - 5-5e
  - xphb
aliases:
  - Sailor
  - Sailor (2024)
  - Sailor 5.5e
export_hash: sha256-fc8dc5489e68
---

# Sailor

*Dexterity/Strength/Wisdom · Tavern Brawler | Source: XPHB (5.5e)*

- **Ability Scores:** Strength, Dexterity, Wisdom
- **Feat:** Tavern Brawler
- **Skill Proficiencies:** Acrobatics, Perception
- **Tool Proficiency:** Navigator's Tools
- **Equipment:** Choose A or B: (A) Dagger, Navigator's Tools, Rope, Traveler's Clothes, 20 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Strength, Dexterity, Wisdom
      - **Feat:** Tavern Brawler
      - **Skill Proficiencies:** Acrobatics, Perception
      - **Tool Proficiency:** Navigator's Tools
      - **Equipment:** Choose A or B: (A) Dagger, Navigator's Tools, Rope, Traveler's Clothes, 20 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - str
          - dex
          - wis
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - str
          - dex
          - wis
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - acrobatics: true
    perception: true
tool_proficiencies:
  - navigator's tools: true
starting_equipment:
  - A:
      - item: dagger|xphb
      - item: navigator's tools|xphb
      - item: rope|xphb
      - item: traveler's clothes|xphb
      - value: 2000
    B:
      - value: 5000
```
