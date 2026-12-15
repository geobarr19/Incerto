---
title: Keen Mind
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Intelligence 13+
abilities:
  - int
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Keen Mind
  - Keen Mind (2024)
  - Keen Mind 5.5e
export_hash: sha256-f76e886cd6e8
---

# Keen Mind

*general · Level 4+, Intelligence 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Lore Knowledge.** Choose one of the following skills: Arcana, History, Investigation, Nature, or Religion. If you lack proficiency in the chosen skill, you gain proficiency in it, and if you already have proficiency in it, you gain Expertise in it.

**Quick Study.** You can take the Study action as a Bonus Action.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Intelligence score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - int
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: lore_knowledge
    name: Lore Knowledge
    text: "Choose one of the following skills: Arcana, History, Investigation, Nature, or Religion. If you lack proficiency in the chosen skill, you gain proficiency in it, and if you already have proficiency in it, you gain Expertise in it."
  - key: quick_study
    name: Quick Study
    text: You can take the Study action as a Bonus Action.
```
