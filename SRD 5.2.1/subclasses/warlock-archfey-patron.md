---
title: Archfey Patron
class: Warlock
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Warlock Subclass
tags:
  - subclass
  - subclass/warlock
  - 5-5e
  - xphb
aliases:
  - Archfey Patron
  - "Warlock: Archfey Patron"
  - Archfey Patron (Warlock)
  - Archfey Patron (2024)
  - Archfey Patron 5.5e
export_hash: sha256-254bdcc12b06
---

# Archfey Patron
*Subclass for [[warlock|Warlock]] (Warlock Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | calm emotions, faerie fire, misty step, phantasmal force, sleep |
| **5th** | blink, plant growth |
| **7th** | dominate beast, greater invisibility |
| **9th** | dominate person, seeming |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Archfey Patron, Archfey Spells, Steps of the Fey |
| **6th** | Misty Escape |
| **10th** | Beguiling Defenses |
| **14th** | Bewitching Magic |

## Subclass Features

### Level 3: Archfey Patron

*Bargain with Whimsical Fey*

Your pact draws on the power of the Feywild. When you choose this subclass, you might make a deal with an archfey, such as the Prince of Frost; the Queen of Air and Darkness, ruler of the Gloaming Court; Titania of the Summer Court; or an ancient hag. Or you might call on a spectrum of Fey, weaving a web of favors and debts. Whoever they are, your patron is often inscrutable and whimsical.

*See Subclass Feature: **Archfey Spells***

*See Subclass Feature: **Steps of the Fey***

### Level 3: Archfey Spells

The magic of your patron ensures you always have certain spells ready; when you reach a Warlock level specified in the Archfey Spells table, you thereafter always have the listed spells prepared.

**Archfey Spells**

| Warlock Level | Spells |
| --- | --- |
| 3 | Calm Emotions, Faerie Fire, Misty Step, Phantasmal Force, Sleep |
| 5 | Blink, Plant Growth |
| 7 | Dominate Beast, Greater Invisibility |
| 9 | Dominate Person, Seeming |

### Level 3: Steps of the Fey

Your patron grants you the ability to move between the boundaries of the planes. You can cast Misty Step without expending a spell slot a number of times equal to your Charisma modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.

In addition, whenever you cast that spell, you can choose one of the following additional effects.

#### Refreshing Step

Immediately after you teleport, you or one creature you can see within 10 feet of yourself gains 1d10 Temporary Hit Points.

#### Taunting Step

Creatures within 5 feet of the space you left must succeed on a Wisdom saving throw against your spell save DC or have Disadvantage on attack rolls against creatures other than you until the start of your next turn.

### Level 6: Misty Escape

You can cast Misty Step as a Reaction in response to taking damage.

In addition, the following effects are now among your Steps of the Fey options.

#### Disappearing Step

You have the [[Invisible]] condition until the start of your next turn or until immediately after you make an attack roll, deal damage, or cast a spell.

#### Dreadful Step

Creatures within 5 feet of the space you left or the space you appear in (your choice) must succeed on a Wisdom saving throw against your spell save DC or take 2d10 Psychic damage.

### Level 10: Beguiling Defenses

Your patron teaches you how to guard your mind and body. You are immune to the [[Charmed]] condition.

In addition, immediately after a creature you can see hits you with an attack roll, you can take a Reaction to reduce the damage you take by half (round down), and you can force the attacker to make a Wisdom saving throw against your spell save DC. On a failed save, the attacker takes Psychic damage equal to the damage you take. Once you use this Reaction, you can't use it again until you finish a Long Rest unless you expend a Pact Magic spell slot (no action required) to restore your use of it.

### Level 14: Bewitching Magic

Your patron grants you the ability to weave your magic with teleportation. Immediately after you cast an Enchantment or Illusion spell using an action and a spell slot, you can cast Misty Step as part of the same action and without expending a spell slot.

```vault-subclass
name: Archfey Patron
short_name: Archfey
class_name: Warlock
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - calm emotions|xphb
          - faerie fire|xphb
          - misty step|xphb
          - phantasmal force|xphb
          - sleep|xphb
        "5":
          - blink|xphb
          - plant growth|xphb
        "7":
          - dominate beast|xphb
          - greater invisibility|xphb
        "9":
          - dominate person|xphb
          - seeming|xphb
      innate:
        _:
          daily:
            cha:
              - misty step|xphb
  subclassFeatures:
    - Archfey Patron|Warlock|XPHB|Archfey|XPHB|3
    - Misty Escape|Warlock|XPHB|Archfey|XPHB|6
    - Beguiling Defenses|Warlock|XPHB|Archfey|XPHB|10
    - Bewitching Magic|Warlock|XPHB|Archfey|XPHB|14
features:
  - name: Archfey Patron
    level: 3
    description: |-
      *Bargain with Whimsical Fey*

      Your pact draws on the power of the Feywild. When you choose this subclass, you might make a deal with an archfey, such as the Prince of Frost; the Queen of Air and Darkness, ruler of the Gloaming Court; Titania of the Summer Court; or an ancient hag. Or you might call on a spectrum of Fey, weaving a web of favors and debts. Whoever they are, your patron is often inscrutable and whimsical.

      *See Subclass Feature: **Archfey Spells***

      *See Subclass Feature: **Steps of the Fey***
  - name: Archfey Spells
    level: 3
    description: |-
      The magic of your patron ensures you always have certain spells ready; when you reach a Warlock level specified in the Archfey Spells table, you thereafter always have the listed spells prepared.

      **Archfey Spells**

      | Warlock Level | Spells |
      | --- | --- |
      | 3 | Calm Emotions, Faerie Fire, Misty Step, Phantasmal Force, Sleep |
      | 5 | Blink, Plant Growth |
      | 7 | Dominate Beast, Greater Invisibility |
      | 9 | Dominate Person, Seeming |
  - name: Steps of the Fey
    level: 3
    description: |-
      Your patron grants you the ability to move between the boundaries of the planes. You can cast Misty Step without expending a spell slot a number of times equal to your Charisma modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.

      In addition, whenever you cast that spell, you can choose one of the following additional effects.

      #### Refreshing Step

      Immediately after you teleport, you or one creature you can see within 10 feet of yourself gains 1d10 Temporary Hit Points.

      #### Taunting Step

      Creatures within 5 feet of the space you left must succeed on a Wisdom saving throw against your spell save DC or have Disadvantage on attack rolls against creatures other than you until the start of your next turn.
  - name: Misty Escape
    level: 6
    description: |-
      You can cast Misty Step as a Reaction in response to taking damage.

      In addition, the following effects are now among your Steps of the Fey options.

      #### Disappearing Step

      You have the Invisible condition until the start of your next turn or until immediately after you make an attack roll, deal damage, or cast a spell.

      #### Dreadful Step

      Creatures within 5 feet of the space you left or the space you appear in (your choice) must succeed on a Wisdom saving throw against your spell save DC or take 2d10 Psychic damage.
  - name: Beguiling Defenses
    level: 10
    description: |-
      Your patron teaches you how to guard your mind and body. You are immune to the Charmed condition.

      In addition, immediately after a creature you can see hits you with an attack roll, you can take a Reaction to reduce the damage you take by half (round down), and you can force the attacker to make a Wisdom saving throw against your spell save DC. On a failed save, the attacker takes Psychic damage equal to the damage you take. Once you use this Reaction, you can't use it again until you finish a Long Rest unless you expend a Pact Magic spell slot (no action required) to restore your use of it.
  - name: Bewitching Magic
    level: 14
    description: Your patron grants you the ability to weave your magic with teleportation. Immediately after you cast an Enchantment or Illusion spell using an action and a spell slot, you can cast Misty Step as part of the same action and without expending a spell slot.
```
