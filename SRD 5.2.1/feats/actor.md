---
title: Actor
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+, Charisma 13+
abilities:
  - cha
benefit_count: 3
modelled_count: 2
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Actor
  - Actor (2024)
  - Actor 5.5e
export_hash: sha256-a450a2af45a4
---

# Actor

*general · Level 4+, Charisma 13+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Impersonation.** While you're disguised as a real or fictional person, you have Advantage on Charisma (Deception or Performance) checks to convince others that you are that person.

**Mimicry.** You can mimic the sounds of other creatures, including speech. A creature that hears the mimicry must succeed on a Wisdom (Insight) check to determine the effect is faked (DC 8 plus your Charisma modifier and Proficiency Bonus).

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Charisma score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - cha
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: impersonation
    name: Impersonation
    text: While you're disguised as a real or fictional person, you have Advantage on Charisma (Deception or Performance) checks to convince others that you are that person.
    effects:
      - type: ability_check_advantage
        ability: cha
        trigger: to convince others you are that person
        activation: activated
  - key: mimicry
    name: Mimicry
    text: You can mimic the sounds of other creatures, including speech. A creature that hears the mimicry must succeed on a Wisdom (Insight) check to determine the effect is faked (DC 8 plus your Charisma modifier and Proficiency Bonus).
```
