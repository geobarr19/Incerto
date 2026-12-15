---
title: Ritual Caster
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Intelligence 13+, Wisdom 13+, Charisma 13+
abilities:
  - cha
  - int
  - wis
benefit_count: 3
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Ritual Caster
  - Ritual Caster (2024)
  - Ritual Caster 5.5e
export_hash: sha256-f6b46d7f8e13
---

# Ritual Caster

*general · Level 4+, Intelligence 13+, Wisdom 13+, Charisma 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Ritual Spells.** Choose a number of level 1 spells equal to your Proficiency Bonus that have the Ritual tag. You always have those spells prepared, and you can cast them with any spell slots you have. The spells' spellcasting ability is the ability increased by this feat. Whenever your Proficiency Bonus increases thereafter, you can add an additional level 1 spell with the Ritual tag to the spells always prepared with this feature.

**Quick Ritual.** With this benefit, you can cast a Ritual spell that you have prepared using its regular casting time rather than the extended time for a Ritual. Doing so doesn't require a spell slot. Once you cast the spell in this way, you can't use this benefit again until you finish a Long Rest.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Intelligence, Wisdom, or Charisma score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - int
          - wis
          - cha
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: ritual_spells
    name: Ritual Spells
    text: Choose a number of level 1 spells equal to your Proficiency Bonus that have the Ritual tag. You always have those spells prepared, and you can cast them with any spell slots you have. The spells' spellcasting ability is the ability increased by this feat. Whenever your Proficiency Bonus increases thereafter, you can add an additional level 1 spell with the Ritual tag to the spells always prepared with this feature.
  - key: quick_ritual
    name: Quick Ritual
    text: With this benefit, you can cast a Ritual spell that you have prepared using its regular casting time rather than the extended time for a Ritual. Doing so doesn't require a spell slot. Once you cast the spell in this way, you can't use this benefit again until you finish a Long Rest.
```
