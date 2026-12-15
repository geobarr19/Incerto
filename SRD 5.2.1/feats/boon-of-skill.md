---
title: Boon of Skill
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
  - Boon of Skill
  - Boon of Skill (2024)
  - Boon of Skill 5.5e
export_hash: sha256-a6b0345384c2
---

# Boon of Skill

*epic boon · Level 19+ | Source: XPHB (5.5e)*

You gain the following benefits.

**All-Around Adept.** You gain proficiency in all skills.

**Expertise.** Choose one skill in which you lack Expertise. You gain Expertise in that skill.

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
  - key: all_around_adept
    name: All-Around Adept
    text: You gain proficiency in all skills.
  - key: expertise
    name: Expertise
    text: Choose one skill in which you lack Expertise. You gain Expertise in that skill.
```
