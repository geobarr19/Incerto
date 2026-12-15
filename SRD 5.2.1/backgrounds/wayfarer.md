---
title: Wayfarer
source: XPHB
edition: 5.5e
origin_feat: Lucky
abilities:
  - cha
  - dex
  - wis
skill_proficiencies:
  - insight
  - stealth
tags:
  - background
  - ability/cha
  - ability/dex
  - ability/wis
  - feat/lucky
  - 5-5e
  - xphb
aliases:
  - Wayfarer
  - Wayfarer (2024)
  - Wayfarer 5.5e
export_hash: sha256-4500ed69dec7
---

# Wayfarer

*Charisma/Dexterity/Wisdom · Lucky | Source: XPHB (5.5e)*

- **Ability Scores:** Dexterity, Wisdom, Charisma
- **Feat:** Lucky
- **Skill Proficiencies:** Insight, Stealth
- **Tool Proficiency:** Thieves' Tools
- **Equipment:** Choose A or B: (A) 2 Daggers, Thieves' Tools, Gaming Set (any), Bedroll, 2 Pouches, Traveler's Clothes, 16 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Dexterity, Wisdom, Charisma
      - **Feat:** Lucky
      - **Skill Proficiencies:** Insight, Stealth
      - **Tool Proficiency:** Thieves' Tools
      - **Equipment:** Choose A or B: (A) 2 Daggers, Thieves' Tools, Gaming Set (any), Bedroll, 2 Pouches, Traveler's Clothes, 16 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - dex
          - wis
          - cha
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - dex
          - wis
          - cha
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - insight: true
    stealth: true
tool_proficiencies:
  - thieves' tools: true
starting_equipment:
  - A:
      - item: dagger|xphb
        quantity: 2
      - item: thieves' tools|xphb
      - equipmentType: setGaming
      - item: bedroll|xphb
      - item: pouch|xphb
        quantity: 2
      - item: traveler's clothes|xphb
      - value: 1600
    B:
      - value: 5000
```
