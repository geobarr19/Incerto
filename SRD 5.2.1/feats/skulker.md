---
title: Skulker
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Dexterity 13+
abilities:
  - dex
benefit_count: 4
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Skulker
  - Skulker (2024)
  - Skulker 5.5e
export_hash: sha256-8038d5fd228b
---

# Skulker

*general · Level 4+, Dexterity 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Blindsight.** You have Blindsight with a range of 10 feet.

**Fog of War.** You exploit the distractions of battle, gaining Advantage on any Dexterity (Stealth) check you make as part of the Hide action during combat.

**Sniper.** If you make an attack roll while hidden and the roll misses, making the attack roll doesn't reveal your location.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Dexterity score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - dex
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: blindsight
    name: Blindsight
    text: You have Blindsight with a range of 10 feet.
  - key: fog_of_war
    name: Fog of War
    text: You exploit the distractions of battle, gaining Advantage on any Dexterity (Stealth) check you make as part of the Hide action during combat.
  - key: sniper
    name: Sniper
    text: If you make an attack roll while hidden and the roll misses, making the attack roll doesn't reveal your location.
```
