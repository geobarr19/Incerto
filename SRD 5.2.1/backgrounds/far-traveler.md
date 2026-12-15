---
title: Far Traveler
source: Sword Coast Adventurer's Guide
edition: 2024 conversion
origin_feat: Musician
abilities:
  - con
  - wis
  - cha
skill_proficiencies:
  - insight
  - perception
tags:
  - background
  - ability/con
  - ability/wis
  - ability/cha
  - feat/musician
  - homebrew-conversion
aliases:
  - Far Traveler
---

# Far Traveler

Constitution/Wisdom/Charisma · Musician | Source: Sword Coast Adventurer's Guide (2024 conversion)

* Ability Scores: Constitution, Wisdom, Charisma
* Feat: Musician
* Skill Proficiencies: Insight, Perception
* Tool Proficiency: Choose one Musical Instrument or Gaming Set
* Equipment: Choose A or B: (A) Traveler's Clothes, Musical Instrument or Gaming Set (same as above), Maps (poorly wrought, from your homeland), Jewelry (10 GP, in your homeland's style), Pouch, 5 GP; or (B) 50 GP

```vault-background
traits:
  - key: overview
    text: |-
      - **Ability Scores:** Constitution, Wisdom, Charisma
      - **Feat:** Musician
      - **Skill Proficiencies:** Insight, Perception
      - **Tool Proficiency:** Choose one Musical Instrument or Gaming Set
      - **Equipment:** Choose A or B: (A) Traveler's Clothes, Musical Instrument or Gaming Set (same as above), Maps (poorly wrought, from your homeland), Jewelry (10 GP, in your homeland's style), Pouch, 5 GP; or (B) 50 GP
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
  - insight: true
    perception: true
tool_proficiencies:
  - anyMusicalInstrument: 1
starting_equipment:
  - A:
      - item: clothes, traveler's|srd
        displayName: Traveler's Clothes
      - item: musical instrument|srd
        displayName: Musical Instrument (or Gaming Set)
      - item: map|srd
        displayName: Maps (poorly wrought, from your homeland)
      - item: jewelry|srd
        displayName: Jewelry (homeland style, 10 GP)
      - item: pouch|srd
      - value: 500
    B:
      - value: 5000
```