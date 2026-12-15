---
title: Boon of Speed
source: XPHB
edition: 5.5e
kind: epic_boon
prerequisite: Level 19+
abilities:
  - cha
  - con
  - dex
  - int
  - str
  - wis
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/epic-boon
  - 5-5e
  - xphb
aliases:
  - Boon of Speed
  - Boon of Speed (2024)
  - Boon of Speed 5.5e
export_hash: sha256-5a0904cc9d57
---

# Boon of Speed

*epic boon · Level 19+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Escape Artist.** As a Bonus Action, you can take the Disengage action, which also ends the [[Grappled]] condition on you.

**Quickness.** Your Speed increases by 30 feet.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase one ability score of your choice by 1, to a maximum of 30.
    effects:
      - type: ability_score_choice
        options:
          - str
          - dex
          - con
          - int
          - wis
          - cha
        amount: 1
        max: 30
  - key: overview
    text: You gain the following benefits.
  - key: escape_artist
    name: Escape Artist
    text: As a Bonus Action, you can take the Disengage action, which also ends the Grappled condition on you.
  - key: quickness
    name: Quickness
    text: Your Speed increases by 30 feet.
```
