---
title: Scribe
source: XPHB
edition: 5.5e
origin_feat: Skilled
abilities:
  - dex
  - int
  - wis
skill_proficiencies:
  - investigation
  - perception
tags:
  - background
  - ability/dex
  - ability/int
  - ability/wis
  - feat/skilled
  - 5-5e
  - xphb
aliases:
  - Scribe
  - Scribe (2024)
  - Scribe 5.5e
export_hash: sha256-bae56495d79d
---

# Scribe

*Dexterity/Intelligence/Wisdom · Skilled | Source: XPHB (5.5e)*

- **Ability Scores:** Dexterity, Intelligence, Wisdom
- **Feat:** Skilled
- **Skill Proficiencies:** Investigation, Perception
- **Tool Proficiency:** Calligrapher's Supplies
- **Equipment:** Choose A or B: (A) Calligrapher's Supplies, Fine Clothes, Lamp, Oil (3 flasks), Parchment (12 sheets), 23 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Dexterity, Intelligence, Wisdom
      - **Feat:** Skilled
      - **Skill Proficiencies:** Investigation, Perception
      - **Tool Proficiency:** Calligrapher's Supplies
      - **Equipment:** Choose A or B: (A) Calligrapher's Supplies, Fine Clothes, Lamp, Oil (3 flasks), Parchment (12 sheets), 23 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - dex
          - int
          - wis
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - dex
          - int
          - wis
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - investigation: true
    perception: true
tool_proficiencies:
  - calligrapher's supplies: true
starting_equipment:
  - A:
      - item: calligrapher's supplies|xphb
      - item: fine clothes|xphb
      - item: lamp|xphb
      - item: oil|xphb
      - item: parchment|xphb
      - value: 2300
    B:
      - value: 5000
```
