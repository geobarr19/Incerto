---
title: War Caster
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Spellcasting or Pact Magic feature
abilities:
  - cha
  - int
  - wis
benefit_count: 4
modelled_count: 2
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - War Caster
  - War Caster (2024)
  - War Caster 5.5e
export_hash: sha256-dfe31c55b3b6
---

# War Caster

*general · Level 4+, Spellcasting or Pact Magic feature | Source: XPHB (5.5e)*

You gain the following benefits.

**Concentration.** You have Advantage on Constitution saving throws that you make to maintain Concentration.

**Reactive Spell.** When a creature provokes an Opportunity Attack from you by leaving your reach, you can take a Reaction to cast a spell at the creature rather than making an Opportunity Attack. The spell must have a casting time of one action and must target only that creature.

**Somatic Components.** You can perform the Somatic components of spells even when you have weapons or a Shield in one or both hands.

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
  - key: concentration
    name: Concentration
    text: You have Advantage on Constitution saving throws that you make to maintain Concentration.
    effects:
      - type: saving_throw_advantage
        ability: con
        trigger: to maintain Concentration
  - key: reactive_spell
    name: Reactive Spell
    text: When a creature provokes an Opportunity Attack from you by leaving your reach, you can take a Reaction to cast a spell at the creature rather than making an Opportunity Attack. The spell must have a casting time of one action and must target only that creature.
  - key: somatic_components
    name: Somatic Components
    text: You can perform the Somatic components of spells even when you have weapons or a Shield in one or both hands.
```
