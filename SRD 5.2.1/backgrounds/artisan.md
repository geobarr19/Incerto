---
title: Artisan
source: XPHB
edition: 5.5e
origin_feat: Crafter
abilities:
  - dex
  - int
  - str
skill_proficiencies:
  - investigation
  - persuasion
tags:
  - background
  - ability/dex
  - ability/int
  - ability/str
  - feat/crafter
  - 5-5e
  - xphb
aliases:
  - Artisan
  - Artisan (2024)
  - Artisan 5.5e
export_hash: sha256-29a4d3e36598
---

# Artisan

*Dexterity/Intelligence/Strength · Crafter | Source: XPHB (5.5e)*

- **Ability Scores:** Strength, Dexterity, Intelligence
- **Feat:** Crafter
- **Skill Proficiencies:** Investigation, Persuasion
- **Tool Proficiency:** Choose one kind of Artisan's Tools
- **Equipment:** Choose A or B: (A) Artisan's Tools (same as above), 2 Pouches, Traveler's Clothes, 32 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Strength, Dexterity, Intelligence
      - **Feat:** Crafter
      - **Skill Proficiencies:** Investigation, Persuasion
      - **Tool Proficiency:** Choose one kind of Artisan's Tools
      - **Equipment:** Choose A or B: (A) Artisan's Tools (same as above), 2 Pouches, Traveler's Clothes, 32 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - str
          - dex
          - int
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - str
          - dex
          - int
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - investigation: true
    persuasion: true
tool_proficiencies:
  - anyArtisansTool: 1
starting_equipment:
  - A:
      - equipmentType: toolArtisan
      - item: pouch|xphb
        quantity: 2
      - item: traveler's clothes|xphb
      - value: 3200
    B:
      - value: 5000
```
