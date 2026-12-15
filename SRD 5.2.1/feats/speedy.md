---
title: Speedy
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Dexterity 13+, Constitution 13+
abilities:
  - con
  - dex
benefit_count: 4
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Speedy
  - Speedy (2024)
  - Speedy 5.5e
export_hash: sha256-c3fe6190528e
---

# Speedy

*general · Level 4+, Dexterity 13+, Constitution 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Speed Increase.** Your Speed increases by 10 feet.

**Dash over Difficult Terrain.** When you take the Dash action on your turn, Difficult Terrain doesn't cost you extra movement for the rest of that turn.

**Agile Movement.** Opportunity Attacks have Disadvantage against you.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Dexterity or Constitution score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - dex
          - con
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: speed_increase
    name: Speed Increase
    text: Your Speed increases by 10 feet.
  - key: dash_over_difficult_terrain
    name: Dash over Difficult Terrain
    text: When you take the Dash action on your turn, Difficult Terrain doesn't cost you extra movement for the rest of that turn.
  - key: agile_movement
    name: Agile Movement
    text: Opportunity Attacks have Disadvantage against you.
```
