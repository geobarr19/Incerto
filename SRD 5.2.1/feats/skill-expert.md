---
title: Skill Expert
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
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
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Skill Expert
  - Skill Expert (2024)
  - Skill Expert 5.5e
export_hash: sha256-a26d73e0f42a
---

# Skill Expert

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Skill Proficiency.** You gain proficiency in one skill of your choice.

**Expertise.** Choose one skill in which you have proficiency but lack Expertise. You gain Expertise with that skill.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase one ability score of your choice by 1, to a maximum of 20.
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
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: skill_proficiency
    name: Skill Proficiency
    text: You gain proficiency in one skill of your choice.
  - key: expertise
    name: Expertise
    text: Choose one skill in which you have proficiency but lack Expertise. You gain Expertise with that skill.
```
