---
title: Entertainer
source: XPHB
edition: 5.5e
origin_feat: Musician
abilities:
  - cha
  - dex
  - str
skill_proficiencies:
  - acrobatics
  - performance
tags:
  - background
  - ability/cha
  - ability/dex
  - ability/str
  - feat/musician
  - 5-5e
  - xphb
aliases:
  - Entertainer
  - Entertainer (2024)
  - Entertainer 5.5e
export_hash: sha256-5d081720cbcc
---

# Entertainer

*Charisma/Dexterity/Strength · Musician | Source: XPHB (5.5e)*

- **Ability Scores:** Strength, Dexterity, Charisma
- **Feat:** Musician
- **Skill Proficiencies:** Acrobatics, Performance
- **Tool Proficiency:** Choose one kind of Musical Instrument
- **Equipment:** Choose A or B: (A) Musical Instrument (same as above), 2 Costumes, Mirror, Perfume, Traveler's Clothes, 11 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Strength, Dexterity, Charisma
      - **Feat:** Musician
      - **Skill Proficiencies:** Acrobatics, Performance
      - **Tool Proficiency:** Choose one kind of Musical Instrument
      - **Equipment:** Choose A or B: (A) Musical Instrument (same as above), 2 Costumes, Mirror, Perfume, Traveler's Clothes, 11 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - str
          - dex
          - cha
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - str
          - dex
          - cha
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - acrobatics: true
    performance: true
tool_proficiencies:
  - anyMusicalInstrument: 1
starting_equipment:
  - A:
      - equipmentType: instrumentMusical
      - item: costume|xphb
        quantity: 2
      - item: mirror|xphb
      - item: perfume|xphb
      - item: traveler's clothes|xphb
      - value: 1100
    B:
      - value: 5000
```
