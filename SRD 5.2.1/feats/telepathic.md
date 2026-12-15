---
title: Telepathic
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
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
  - Telepathic
  - Telepathic (2024)
  - Telepathic 5.5e
export_hash: sha256-dbb35cb0cf0a
---

# Telepathic

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Telepathic Utterance.** You can speak telepathically to any creature you can see within 60 feet of yourself. Your telepathic utterances are in a language you know, and the creature understands you only if it knows that language. Your communication doesn't give the creature the ability to respond to you telepathically.

**Detect Thoughts.** You always have the Detect Thoughts spell prepared. You can cast it without a spell slot or spell components, and you must finish a Long Rest before you can cast it in this way again. You can also cast it using spell slots you have of the appropriate level. Your spellcasting ability for the spell is the ability increased by this feat.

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
  - key: telepathic_utterance
    name: Telepathic Utterance
    text: You can speak telepathically to any creature you can see within 60 feet of yourself. Your telepathic utterances are in a language you know, and the creature understands you only if it knows that language. Your communication doesn't give the creature the ability to respond to you telepathically.
  - key: detect_thoughts
    name: Detect Thoughts
    text: You always have the Detect Thoughts spell prepared. You can cast it without a spell slot or spell components, and you must finish a Long Rest before you can cast it in this way again. You can also cast it using spell slots you have of the appropriate level. Your spellcasting ability for the spell is the ability increased by this feat.
```
