---
title: Warrior of Shadow
class: Monk
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Monk Subclass
tags:
  - subclass
  - subclass/monk
  - 5-5e
  - xphb
aliases:
  - Warrior of Shadow
  - "Monk: Warrior of Shadow"
  - Warrior of Shadow (Monk)
  - Warrior of Shadow (2024)
  - Warrior of Shadow 5.5e
export_hash: sha256-1c60fdb0ce7f
---

# Warrior of Shadow
*Subclass for [[monk|Monk]] (Monk Subclass) | Source: XPHB (5.5e)*

### 📜 Subclass Spells Known *(Spellcasting Ability: WIS)*

| Character Level | Spells |
| :---: | :--- |
| **3rd** | minor illusion |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Shadow Arts, Warrior of Shadow, Darkness, Darkvision, Shadowy Figments |
| **6th** | Shadow Step |
| **11th** | Improved Shadow Step |
| **17th** | Cloak of Shadows |

## Subclass Features

### Level 3: Shadow Arts

You have learned to draw on the power of the Shadowfell, gaining the following benefits.

*See Subclass Feature: **Darkness***

*See Subclass Feature: **Darkvision***

*See Subclass Feature: **Shadowy Figments***

### Level 3: Warrior of Shadow

*Harness Shadow Power for Stealth and Subterfuge*

Warriors of Shadow practice stealth and subterfuge, harnessing the power of the Shadowfell. They are at home in darkness, able to draw gloom around themselves to hide, leap from shadow to shadow, and take on a wraithlike form.

*See Subclass Feature: **Shadow Arts***

### Level 3: Darkness

You can expend 1 Focus Point to cast the Darkness spell without spell components. You can see within the spell's area when you cast it with this feature. While the spell persists, you can move its area of Darkness to a space within 60 feet of yourself at the start of each of your turns.

### Level 3: Darkvision

You gain Darkvision with a range of 60 feet. If you already have Darkvision, its range increases by 60 feet.

### Level 3: Shadowy Figments

You know the Minor Illusion spell. Wisdom is your spellcasting ability for it.

### Level 6: Shadow Step

While entirely within Dim Light or Darkness, you can use a Bonus Action to teleport up to 60 feet to an unoccupied space you can see that is also in Dim Light or Darkness. You then have Advantage on the next melee attack you make before the end of the current turn.

### Level 11: Improved Shadow Step

You can draw on your Shadowfell connection to empower your teleportation. When you use your Shadow Step, you can expend 1 Focus Point to remove the requirement that you must start and end in Dim Light or Darkness for that use of the feature. As part of this Bonus Action, you can make an Unarmed Strike immediately after you teleport.

### Level 17: Cloak of Shadows

As a Magic action while entirely within Dim Light or Darkness, you can expend 3 Focus Points to shroud yourself with shadows for 1 minute, until you have the [[Incapacitated]] condition, or until you end your turn in Bright Light. While shrouded by these shadows, you gain the following benefits.

**Invisibility.** You have the [[Invisible]] condition.

**Partially Incorporeal.** You can move through occupied spaces as if they were Difficult Terrain. If you end your turn in such a space, you are shunted to the last unoccupied space you were in.

**Shadow Flurry.** You can use your Flurry of Blows without expending any Focus Points.

```vault-subclass
name: Warrior of Shadow
short_name: Shadow
class_name: Monk
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - known:
        "3":
          - minor illusion|xphb#c
      innate:
        "3":
          resource:
            "1":
              - darkness|xphb
      resourceName: Focus Point
      ability: wis
  subclassFeatures:
    - Warrior of Shadow|Monk|XPHB|Shadow|XPHB|3
    - Shadow Step|Monk|XPHB|Shadow|XPHB|6
    - Improved Shadow Step|Monk|XPHB|Shadow|XPHB|11
    - Cloak of Shadows|Monk|XPHB|Shadow|XPHB|17
features:
  - name: Shadow Arts
    level: 3
    description: |-
      You have learned to draw on the power of the Shadowfell, gaining the following benefits.

      *See Subclass Feature: **Darkness***

      *See Subclass Feature: **Darkvision***

      *See Subclass Feature: **Shadowy Figments***
  - name: Warrior of Shadow
    level: 3
    description: |-
      *Harness Shadow Power for Stealth and Subterfuge*

      Warriors of Shadow practice stealth and subterfuge, harnessing the power of the Shadowfell. They are at home in darkness, able to draw gloom around themselves to hide, leap from shadow to shadow, and take on a wraithlike form.

      *See Subclass Feature: **Shadow Arts***
  - name: Darkness
    level: 3
    description: You can expend 1 Focus Point to cast the Darkness spell without spell components. You can see within the spell's area when you cast it with this feature. While the spell persists, you can move its area of Darkness to a space within 60 feet of yourself at the start of each of your turns.
  - name: Darkvision
    level: 3
    description: You gain Darkvision with a range of 60 feet. If you already have Darkvision, its range increases by 60 feet.
  - name: Shadowy Figments
    level: 3
    description: You know the Minor Illusion spell. Wisdom is your spellcasting ability for it.
  - name: Shadow Step
    level: 6
    description: While entirely within Dim Light or Darkness, you can use a Bonus Action to teleport up to 60 feet to an unoccupied space you can see that is also in Dim Light or Darkness. You then have Advantage on the next melee attack you make before the end of the current turn.
  - name: Improved Shadow Step
    level: 11
    description: You can draw on your Shadowfell connection to empower your teleportation. When you use your Shadow Step, you can expend 1 Focus Point to remove the requirement that you must start and end in Dim Light or Darkness for that use of the feature. As part of this Bonus Action, you can make an Unarmed Strike immediately after you teleport.
  - name: Cloak of Shadows
    level: 17
    description: |-
      As a Magic action while entirely within Dim Light or Darkness, you can expend 3 Focus Points to shroud yourself with shadows for 1 minute, until you have the Incapacitated condition, or until you end your turn in Bright Light. While shrouded by these shadows, you gain the following benefits.

      **Invisibility.** You have the Invisible condition.

      **Partially Incorporeal.** You can move through occupied spaces as if they were Difficult Terrain. If you end your turn in such a space, you are shunted to the last unoccupied space you were in.

      **Shadow Flurry.** You can use your Flurry of Blows without expending any Focus Points.
```
