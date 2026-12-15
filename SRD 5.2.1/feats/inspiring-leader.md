---
title: Inspiring Leader
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Wisdom 13+, Charisma 13+
abilities:
  - cha
  - wis
benefit_count: 2
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Inspiring Leader
  - Inspiring Leader (2024)
  - Inspiring Leader 5.5e
export_hash: sha256-af15ff1f88d3
---

# Inspiring Leader

*general · Level 4+, Wisdom 13+, Charisma 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Bolstering Performance.** When you finish a Short or Long Rest, you can give an inspiring performance: a speech, song, or dance. When you do so, choose up to six allies (which can include yourself) within 30 feet of yourself who witness the performance. The chosen creatures each gain Temporary Hit Points equal to your character level plus the modifier of the ability you increased with this feat.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Wisdom or Charisma score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - wis
          - cha
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: bolstering_performance
    name: Bolstering Performance
    text: "When you finish a Short or Long Rest, you can give an inspiring performance: a speech, song, or dance. When you do so, choose up to six allies (which can include yourself) within 30 feet of yourself who witness the performance. The chosen creatures each gain Temporary Hit Points equal to your character level plus the modifier of the ability you increased with this feat."
```
