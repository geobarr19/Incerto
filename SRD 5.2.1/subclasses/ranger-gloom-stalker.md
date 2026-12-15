---
title: Gloom Stalker
class: Ranger
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Ranger Subclass
tags:
  - subclass
  - subclass/ranger
  - 5-5e
  - xphb
aliases:
  - Gloom Stalker
  - "Ranger: Gloom Stalker"
  - Gloom Stalker (Ranger)
  - Gloom Stalker (2024)
  - Gloom Stalker 5.5e
export_hash: sha256-b755475d8f1e
---

# Gloom Stalker
*Subclass for [[ranger|Ranger]] (Ranger Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | disguise self |
| **5th** | rope trick |
| **9th** | fear |
| **13th** | greater invisibility |
| **17th** | seeming |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Dread Ambusher, Gloom Stalker, Gloom Stalker Spells, Umbral Sight |
| **7th** | Iron Mind |
| **11th** | Stalker's Flurry |
| **15th** | Shadowy Dodge |

## Subclass Features

### Level 3: Dread Ambusher

You have mastered the art of creating fearsome ambushes, granting you the following benefits.

**Ambusher's Leap.** At the start of your first turn of each combat, your Speed increases by 10 feet until the end of that turn.

**Dreadful Strike.** When you attack a creature and hit it with a weapon, you can deal an extra 2d6 Psychic damage. You can use this benefit only once per turn, you can use it a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.

**Initiative Bonus.** When you roll Initiative, you can add your Wisdom modifier to the roll.

### Level 3: Gloom Stalker

*Draw on Shadow Magic to Fight Your Foes*

Gloom Stalkers are at home in the darkest places, wielding magic drawn from the Shadowfell to combat enemies that lurk in darkness.

*See Subclass Feature: **Dread Ambusher***

*See Subclass Feature: **Gloom Stalker Spells***

*See Subclass Feature: **Umbral Sight***

### Level 3: Gloom Stalker Spells

When you reach a Ranger level specified in the Gloom Stalker Spells table, you thereafter always have the listed spells prepared.

**Gloom Stalker Spells**

| Ranger Level | Spells |
| --- | --- |
| 3 | Disguise Self |
| 5 | Rope Trick |
| 9 | Fear |
| 13 | Greater Invisibility |
| 17 | Seeming |

### Level 3: Umbral Sight

You gain Darkvision with a range of 60 feet. If you already have Darkvision when you gain this feature, its range increases by 60 feet.

You are also adept at evading creatures that rely on Darkvision. While entirely in Darkness, you have the [[Invisible]] condition to any creature that relies on Darkvision to see you in that Darkness.

### Level 7: Iron Mind

You have honed your ability to resist mind-altering powers. You gain proficiency in Wisdom saving throws. If you already have this proficiency, you instead gain proficiency in Intelligence or Charisma saving throws (your choice).

### Level 11: Stalker's Flurry

The Psychic damage of your Dreadful Strike becomes 2d8. In addition, when you use the Dreadful Strike effect of your Dread Ambusher feature, you can cause one of the following additional effects.

**Sudden Strike.** You can make another attack with the same weapon against a different creature that is within 5 feet of the original target and that is within the weapon's range.

**Mass Fear.** The target and each creature within 10 feet of it must make a Wisdom saving throw against your spell save DC. On a failed save, a creature has the [[Frightened]] condition until the start of your next turn.

### Level 15: Shadowy Dodge

When a creature makes an attack roll against you, you can take a Reaction to impose Disadvantage on that roll. Whether the attack hits or misses, you can then teleport up to 30 feet to an unoccupied space you can see.

```vault-subclass
name: Gloom Stalker
short_name: Gloom Stalker
class_name: Ranger
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - disguise self|xphb
        "5":
          - rope trick|xphb
        "9":
          - fear|xphb
        "13":
          - greater invisibility|xphb
        "17":
          - seeming|xphb
  subclassFeatures:
    - Gloom Stalker|Ranger|XPHB|Gloom Stalker|XPHB|3
    - Iron Mind|Ranger|XPHB|Gloom Stalker|XPHB|7
    - Stalker's Flurry|Ranger|XPHB|Gloom Stalker|XPHB|11
    - Shadowy Dodge|Ranger|XPHB|Gloom Stalker|XPHB|15
features:
  - name: Dread Ambusher
    level: 3
    description: |-
      You have mastered the art of creating fearsome ambushes, granting you the following benefits.

      **Ambusher's Leap.** At the start of your first turn of each combat, your Speed increases by 10 feet until the end of that turn.

      **Dreadful Strike.** When you attack a creature and hit it with a weapon, you can deal an extra 2d6 Psychic damage. You can use this benefit only once per turn, you can use it a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.

      **Initiative Bonus.** When you roll Initiative, you can add your Wisdom modifier to the roll.
  - name: Gloom Stalker
    level: 3
    description: |-
      *Draw on Shadow Magic to Fight Your Foes*

      Gloom Stalkers are at home in the darkest places, wielding magic drawn from the Shadowfell to combat enemies that lurk in darkness.

      *See Subclass Feature: **Dread Ambusher***

      *See Subclass Feature: **Gloom Stalker Spells***

      *See Subclass Feature: **Umbral Sight***
  - name: Gloom Stalker Spells
    level: 3
    description: |-
      When you reach a Ranger level specified in the Gloom Stalker Spells table, you thereafter always have the listed spells prepared.

      **Gloom Stalker Spells**

      | Ranger Level | Spells |
      | --- | --- |
      | 3 | Disguise Self |
      | 5 | Rope Trick |
      | 9 | Fear |
      | 13 | Greater Invisibility |
      | 17 | Seeming |
  - name: Umbral Sight
    level: 3
    description: |-
      You gain Darkvision with a range of 60 feet. If you already have Darkvision when you gain this feature, its range increases by 60 feet.

      You are also adept at evading creatures that rely on Darkvision. While entirely in Darkness, you have the Invisible condition to any creature that relies on Darkvision to see you in that Darkness.
  - name: Iron Mind
    level: 7
    description: You have honed your ability to resist mind-altering powers. You gain proficiency in Wisdom saving throws. If you already have this proficiency, you instead gain proficiency in Intelligence or Charisma saving throws (your choice).
  - name: Stalker's Flurry
    level: 11
    description: |-
      The Psychic damage of your Dreadful Strike becomes 2d8. In addition, when you use the Dreadful Strike effect of your Dread Ambusher feature, you can cause one of the following additional effects.

      **Sudden Strike.** You can make another attack with the same weapon against a different creature that is within 5 feet of the original target and that is within the weapon's range.

      **Mass Fear.** The target and each creature within 10 feet of it must make a Wisdom saving throw against your spell save DC. On a failed save, a creature has the Frightened condition until the start of your next turn.
  - name: Shadowy Dodge
    level: 15
    description: When a creature makes an attack roll against you, you can take a Reaction to impose Disadvantage on that roll. Whether the attack hits or misses, you can then teleport up to 30 feet to an unoccupied space you can see.
```
