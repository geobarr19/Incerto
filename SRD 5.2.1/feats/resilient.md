---
title: Resilient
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
benefit_count: 2
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Resilient
  - Resilient (2024)
  - Resilient 5.5e
export_hash: sha256-50b6e1726b4f
---

# Resilient

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Saving Throw Proficiency.** You gain saving throw proficiency with the chosen ability.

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
  - key: saving_throw_proficiency
    name: Saving Throw Proficiency
    text: You gain saving throw proficiency with the chosen ability.
```
