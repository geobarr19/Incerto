---
title: Noble
source: XPHB
edition: 5.5e
origin_feat: Skilled
abilities:
  - cha
  - int
  - str
skill_proficiencies:
  - history
  - persuasion
tags:
  - background
  - ability/cha
  - ability/int
  - ability/str
  - feat/skilled
  - 5-5e
  - xphb
aliases:
  - Noble
  - Noble (2024)
  - Noble 5.5e
export_hash: sha256-cb9e8c6196b8
---

# Noble

*Charisma/Intelligence/Strength · Skilled | Source: XPHB (5.5e)*

- **Ability Scores:** Strength, Intelligence, Charisma
- **Feat:** Skilled
- **Skill Proficiencies:** History, Persuasion
- **Tool Proficiency:** Choose one kind of Gaming Set
- **Equipment:** Choose A or B: (A) Gaming Set (same as above), Fine Clothes, Perfume, 29 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Strength, Intelligence, Charisma
      - **Feat:** Skilled
      - **Skill Proficiencies:** History, Persuasion
      - **Tool Proficiency:** Choose one kind of Gaming Set
      - **Equipment:** Choose A or B: (A) Gaming Set (same as above), Fine Clothes, Perfume, 29 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - str
          - int
          - cha
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - str
          - int
          - cha
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - history: true
    persuasion: true
tool_proficiencies:
  - anyGamingSet: 1
starting_equipment:
  - A:
      - equipmentType: setGaming
      - item: fine clothes|xphb
      - item: perfume|xphb
      - value: 2900
    B:
      - value: 5000
```
