---
title: Guard
source: XPHB
edition: 5.5e
origin_feat: Alert
abilities:
  - int
  - str
  - wis
skill_proficiencies:
  - athletics
  - perception
tags:
  - background
  - ability/int
  - ability/str
  - ability/wis
  - feat/alert
  - 5-5e
  - xphb
aliases:
  - Guard
  - Guard (2024)
  - Guard 5.5e
export_hash: sha256-28337f60d4f7
---

# Guard

*Intelligence/Strength/Wisdom · Alert | Source: XPHB (5.5e)*

- **Ability Scores:** Strength, Intelligence, Wisdom
- **Feat:** Alert
- **Skill Proficiencies:** Athletics, Perception
- **Tool Proficiency:** Choose one kind of Gaming Set
- **Equipment:** Choose A or B: (A) Spear, Light Crossbow, 20 Bolts, Gaming Set (same as above), Hooded Lantern, Manacles, Quiver, Traveler's Clothes, 12 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Strength, Intelligence, Wisdom
      - **Feat:** Alert
      - **Skill Proficiencies:** Athletics, Perception
      - **Tool Proficiency:** Choose one kind of Gaming Set
      - **Equipment:** Choose A or B: (A) Spear, Light Crossbow, 20 Bolts, Gaming Set (same as above), Hooded Lantern, Manacles, Quiver, Traveler's Clothes, 12 GP; or (B) 50 GP
ability_options:
  - choose:
      weighted:
        from:
          - str
          - int
          - wis
        weights:
          - 2
          - 1
  - choose:
      weighted:
        from:
          - str
          - int
          - wis
        weights:
          - 1
          - 1
          - 1
skill_proficiencies:
  - athletics: true
    perception: true
tool_proficiencies:
  - anyGamingSet: 1
starting_equipment:
  - A:
      - item: spear|xphb
      - item: light crossbow|xphb
      - item: bolts (20)|xphb
      - equipmentType: setGaming
      - item: hooded lantern|xphb
      - item: manacles|xphb
      - item: quiver|xphb
      - item: traveler's clothes|xphb
      - value: 1200
    B:
      - value: 5000
```
