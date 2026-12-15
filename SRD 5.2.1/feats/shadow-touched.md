---
title: Shadow-Touched
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - cha
  - int
  - wis
benefit_count: 2
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Shadow-Touched
  - Shadow-Touched (2024)
  - Shadow-Touched 5.5e
export_hash: sha256-9e854c96f44c
---

# Shadow-Touched

*general · Level 4+ | Source: XPHB (5.5e)*

Your exposure to the Shadowfell's magic grants you the following benefits.

**Shadow Magic.** Choose one level 1 spell from the Illusion or Necromancy school of magic. You always have that spell and the Invisibility spell prepared. You can cast each of these spells without expending a spell slot. Once you cast either spell in this way, you can't cast that spell in this way again until you finish a Long Rest. You can also cast these spells using spell slots you have of the appropriate level. The spells' spellcasting ability is the ability increased by this feat.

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
    text: Your exposure to the Shadowfell's magic grants you the following benefits.
  - key: shadow_magic
    name: Shadow Magic
    text: Choose one level 1 spell from the Illusion or Necromancy school of magic. You always have that spell and the Invisibility spell prepared. You can cast each of these spells without expending a spell slot. Once you cast either spell in this way, you can't cast that spell in this way again until you finish a Long Rest. You can also cast these spells using spell slots you have of the appropriate level. The spells' spellcasting ability is the ability increased by this feat.
```
