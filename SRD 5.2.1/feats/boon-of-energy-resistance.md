---
title: Boon of Energy Resistance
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
  - Boon of Energy Resistance
  - Boon of Energy Resistance (2024)
  - Boon of Energy Resistance 5.5e
export_hash: sha256-7dd1515afc1f
---

# Boon of Energy Resistance

*epic boon · Level 19+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Energy Resistances.** You gain Resistance to two of the following damage types of your choice: Acid, Cold, Fire, Lightning, Necrotic, Poison, Psychic, Radiant, or Thunder. Whenever you finish a Long Rest, you can change your choices.

**Energy Redirection.** When you take damage of one of the types chosen for the Energy Resistances benefit, you can take a Reaction to direct damage of the same type toward another creature you can see within 60 feet of yourself that isn't behind Total Cover. If you do so, that creature must succeed on a Dexterity saving throw (DC 8 plus your Constitution modifier and Proficiency Bonus) or take damage equal to 2d12 plus your Constitution modifier.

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
  - key: energy_resistances
    name: Energy Resistances
    text: "You gain Resistance to two of the following damage types of your choice: Acid, Cold, Fire, Lightning, Necrotic, Poison, Psychic, Radiant, or Thunder. Whenever you finish a Long Rest, you can change your choices."
  - key: energy_redirection
    name: Energy Redirection
    text: When you take damage of one of the types chosen for the Energy Resistances benefit, you can take a Reaction to direct damage of the same type toward another creature you can see within 60 feet of yourself that isn't behind Total Cover. If you do so, that creature must succeed on a Dexterity saving throw (DC 8 plus your Constitution modifier and Proficiency Bonus) or take damage equal to 2d12 plus your Constitution modifier.
```
