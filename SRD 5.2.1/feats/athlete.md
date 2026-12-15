---
title: Athlete
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Strength 13+, Dexterity 13+
abilities:
  - dex
  - str
benefit_count: 4
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Athlete
  - Athlete (2024)
  - Athlete 5.5e
export_hash: sha256-f2ff2a87454f
---

# Athlete

*general · Level 4+, Strength 13+, Dexterity 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Climb Speed.** You gain a Climb Speed equal to your Speed.

**Hop Up.** When you have the [[Prone]] condition, you can right yourself with only 5 feet of movement.

**Jumping.** You can make a running Long or High Jump after moving only 5 feet.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Strength or Dexterity score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - str
          - dex
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: climb_speed
    name: Climb Speed
    text: You gain a Climb Speed equal to your Speed.
  - key: hop_up
    name: Hop Up
    text: When you have the Prone condition, you can right yourself with only 5 feet of movement.
  - key: jumping
    name: Jumping
    text: You can make a running Long or High Jump after moving only 5 feet.
```
