---
title: Boon of Fortitude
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
benefit_count: 2
modelled_count: 1
tags:
  - feat
  - feat/epic-boon
  - 5-5e
  - xphb
aliases:
  - Boon of Fortitude
  - Boon of Fortitude (2024)
  - Boon of Fortitude 5.5e
export_hash: sha256-489717a8f453
---

# Boon of Fortitude

*epic boon · Level 19+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Fortified Health.** Your Hit Point maximum increases by 40. In addition, whenever you regain Hit Points, you can regain additional Hit Points equal to your Constitution modifier. Once you've regained these additional Hit Points, you can't do so again until the start of your next turn.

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
  - key: fortified_health
    name: Fortified Health
    text: Your Hit Point maximum increases by 40. In addition, whenever you regain Hit Points, you can regain additional Hit Points equal to your Constitution modifier. Once you've regained these additional Hit Points, you can't do so again until the start of your next turn.
```
