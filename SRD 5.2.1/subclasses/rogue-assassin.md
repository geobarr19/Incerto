---
title: Assassin
class: Rogue
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Rogue Subclass
tags:
  - subclass
  - subclass/rogue
  - 5-5e
  - xphb
aliases:
  - Assassin
  - "Rogue: Assassin"
  - Assassin (Rogue)
  - Assassin (2024)
  - Assassin 5.5e
export_hash: sha256-c264aefbb71d
---

# Assassin
*Subclass for [[rogue|Rogue]] (Rogue Subclass) | Source: XPHB (5.5e)*

### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Assassin, Assassin's Tools, Assassinate |
| **9th** | Infiltration Expertise |
| **13th** | Envenom Weapons |
| **17th** | Death Strike |

## Subclass Features

### Level 3: Assassin

*Practice the Grim Art of Death*

An Assassin's training focuses on using stealth, poison, and disguise to eliminate foes with deadly efficiency. While some Rogues who follow this path are hired killers, spies, or bounty hunters, the capabilities of this subclass are equally useful for adventurers facing a variety of monstrous enemies.

*See Subclass Feature: **Assassinate***

*See Subclass Feature: **Assassin's Tools***

### Level 3: Assassin's Tools

You gain a Disguise Kit and a Poisoner's Kit, and you have proficiency with them.

### Level 3: Assassinate

You're adept at ambushing a target, granting you the following benefits.

#### Initiative

You have Advantage on Initiative rolls.

#### Surprising Strikes

During the first round of each combat, you have Advantage on attack rolls against any creature that hasn't taken a turn. If your Sneak Attack hits any target during that round, the target takes extra damage of the weapon's type equal to your Rogue level.

### Level 9: Infiltration Expertise

You are expert at the following techniques that aid your infiltrations.

#### Masterful Mimicry

You can unerringly mimic another person's speech, handwriting, or both if you have spent at least 1 hour studying them.

#### Roving Aim

Your Speed isn't reduced to 0 by using Steady Aim.

### Level 13: Envenom Weapons

When you use the Poison option of your Cunning Strike, the target also takes 2d6 Poison damage whenever it fails the saving throw. This damage ignores Resistance to Poison damage.

### Level 17: Death Strike

When you hit with your Sneak Attack on the first round of a combat, the target must succeed on a Constitution saving throw (DC 8 plus your Dexterity modifier and Proficiency Bonus), or the attack's damage is doubled against the target.

```vault-subclass
name: Assassin
short_name: Assassin
class_name: Rogue
class_source: XPHB
source: XPHB
data:
  subclassFeatures:
    - Assassin|Rogue|XPHB|Assassin|XPHB|3
    - Infiltration Expertise|Rogue|XPHB|Assassin|XPHB|9
    - Envenom Weapons|Rogue|XPHB|Assassin|XPHB|13
    - Death Strike|Rogue|XPHB|Assassin|XPHB|17
features:
  - name: Assassin
    level: 3
    description: |-
      *Practice the Grim Art of Death*

      An Assassin's training focuses on using stealth, poison, and disguise to eliminate foes with deadly efficiency. While some Rogues who follow this path are hired killers, spies, or bounty hunters, the capabilities of this subclass are equally useful for adventurers facing a variety of monstrous enemies.

      *See Subclass Feature: **Assassinate***

      *See Subclass Feature: **Assassin's Tools***
  - name: Assassin's Tools
    level: 3
    description: You gain a Disguise Kit and a Poisoner's Kit, and you have proficiency with them.
  - name: Assassinate
    level: 3
    description: |-
      You're adept at ambushing a target, granting you the following benefits.

      #### Initiative

      You have Advantage on Initiative rolls.

      #### Surprising Strikes

      During the first round of each combat, you have Advantage on attack rolls against any creature that hasn't taken a turn. If your Sneak Attack hits any target during that round, the target takes extra damage of the weapon's type equal to your Rogue level.
  - name: Infiltration Expertise
    level: 9
    description: |-
      You are expert at the following techniques that aid your infiltrations.

      #### Masterful Mimicry

      You can unerringly mimic another person's speech, handwriting, or both if you have spent at least 1 hour studying them.

      #### Roving Aim

      Your Speed isn't reduced to 0 by using Steady Aim.
  - name: Envenom Weapons
    level: 13
    description: When you use the Poison option of your Cunning Strike, the target also takes 2d6 Poison damage whenever it fails the saving throw. This damage ignores Resistance to Poison damage.
  - name: Death Strike
    level: 17
    description: When you hit with your Sneak Attack on the first round of a combat, the target must succeed on a Constitution saving throw (DC 8 plus your Dexterity modifier and Proficiency Bonus), or the attack's damage is doubled against the target.
```
