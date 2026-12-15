---
title: College of Glamour
class: Bard
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Bard Subclass
tags:
  - subclass
  - subclass/bard
  - 5-5e
  - xphb
aliases:
  - College of Glamour
  - "Bard: College of Glamour"
  - College of Glamour (Bard)
  - College of Glamour (2024)
  - College of Glamour 5.5e
export_hash: sha256-efa24cfcdbd5
---

# College of Glamour
*Subclass for [[bard|Bard]] (Bard Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | charm person, mirror image |
| **6th** | command |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | College of Glamour, Beguiling Magic, Mantle of Inspiration |
| **6th** | Mantle of Majesty |
| **14th** | Unbreakable Majesty |

## Subclass Features

### Level 3: College of Glamour

*Weave Beguiling Fey Magic*

The College of Glamour traces its origins to the beguiling magic of the Feywild. Bards who study this magic weave threads of beauty and terror into their songs and stories, and the mightiest among them can cloak themselves in otherworldly majesty. Their performances stir up wistful longing for forgotten innocence, evoke unconscious memories of long-held fears, and tug at the emotions of even the most hard-hearted listeners.

*See Subclass Feature: **Beguiling Magic***

*See Subclass Feature: **Mantle of Inspiration***

### Level 3: Beguiling Magic

You always have the Charm Person and Mirror Image spells prepared.

In addition, immediately after you cast an Enchantment or Illusion spell using a spell slot, you can cause a creature you can see within 60 feet of yourself to make a Wisdom saving throw against your spell save DC. On a failed save, the target has the [[Charmed]] or [[Frightened]] condition (your choice) for 1 minute. The target repeats the save at the end of each of its turns, ending the effect on itself on a success.

Once you use this benefit, you can't use it again until you finish a Long Rest. You can also restore your use of it by expending one use of your Bardic Inspiration (no action required).

### Level 3: Mantle of Inspiration

You can weave fey magic into a song or dance to fill others with vigor. As a Bonus Action, you can expend a use of Bardic Inspiration, rolling a Bardic Inspiration die. When you do so, choose a number of other creatures within 60 feet of yourself, up to a number equal to your Charisma modifier (minimum of one creature). Each of those creatures gains a number of Temporary Hit Points equal to two times the number rolled on the Bardic Inspiration die, and then each can use its Reaction to move up to its Speed without provoking Opportunity Attacks.

### Level 6: Mantle of Majesty

You always have the Command spell prepared.

As a Bonus Action, you cast Command without expending a spell slot, and you take on an unearthly appearance for 1 minute or until your Concentration ends. During this time, you can cast Command as a Bonus Action without expending a spell slot.

Any creature [[Charmed]] by you automatically fails its saving throw against the Command you cast with this feature.

Once you use this feature, you can't use it again until you finish a Long Rest. You can also restore your use of it by expending a level 3+ spell slot (no action required).

### Level 14: Unbreakable Majesty

As a Bonus Action, you can assume a magically majestic presence for 1 minute or until you have the [[Incapacitated]] condition. For the duration, whenever any creature hits you with an attack roll for the first time on a turn, the attacker must succeed on a Charisma saving throw against your spell save DC, or the attack misses instead, as the creature recoils from your majesty.

Once you assume this majestic presence, you can't do so again until you finish a Short or Long Rest.

```vault-subclass
name: College of Glamour
short_name: Glamour
class_name: Bard
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - charm person|xphb
          - mirror image|xphb
        "6":
          - command|xphb
      innate:
        "6":
          - command|xphb
  subclassFeatures:
    - College of Glamour|Bard|XPHB|Glamour|XPHB|3
    - Mantle of Majesty|Bard|XPHB|Glamour|XPHB|6
    - Unbreakable Majesty|Bard|XPHB|Glamour|XPHB|14
features:
  - name: College of Glamour
    level: 3
    description: |-
      *Weave Beguiling Fey Magic*

      The College of Glamour traces its origins to the beguiling magic of the Feywild. Bards who study this magic weave threads of beauty and terror into their songs and stories, and the mightiest among them can cloak themselves in otherworldly majesty. Their performances stir up wistful longing for forgotten innocence, evoke unconscious memories of long-held fears, and tug at the emotions of even the most hard-hearted listeners.

      *See Subclass Feature: **Beguiling Magic***

      *See Subclass Feature: **Mantle of Inspiration***
  - name: Beguiling Magic
    level: 3
    description: |-
      You always have the Charm Person and Mirror Image spells prepared.

      In addition, immediately after you cast an Enchantment or Illusion spell using a spell slot, you can cause a creature you can see within 60 feet of yourself to make a Wisdom saving throw against your spell save DC. On a failed save, the target has the Charmed or Frightened condition (your choice) for 1 minute. The target repeats the save at the end of each of its turns, ending the effect on itself on a success.

      Once you use this benefit, you can't use it again until you finish a Long Rest. You can also restore your use of it by expending one use of your Bardic Inspiration (no action required).
  - name: Mantle of Inspiration
    level: 3
    description: You can weave fey magic into a song or dance to fill others with vigor. As a Bonus Action, you can expend a use of Bardic Inspiration, rolling a Bardic Inspiration die. When you do so, choose a number of other creatures within 60 feet of yourself, up to a number equal to your Charisma modifier (minimum of one creature). Each of those creatures gains a number of Temporary Hit Points equal to two times the number rolled on the Bardic Inspiration die, and then each can use its Reaction to move up to its Speed without provoking Opportunity Attacks.
  - name: Mantle of Majesty
    level: 6
    description: |-
      You always have the Command spell prepared.

      As a Bonus Action, you cast Command without expending a spell slot, and you take on an unearthly appearance for 1 minute or until your Concentration ends. During this time, you can cast Command as a Bonus Action without expending a spell slot.

      Any creature Charmed by you automatically fails its saving throw against the Command you cast with this feature.

      Once you use this feature, you can't use it again until you finish a Long Rest. You can also restore your use of it by expending a level 3+ spell slot (no action required).
  - name: Unbreakable Majesty
    level: 14
    description: |-
      As a Bonus Action, you can assume a magically majestic presence for 1 minute or until you have the Incapacitated condition. For the duration, whenever any creature hits you with an attack roll for the first time on a turn, the attacker must succeed on a Charisma saving throw against your spell save DC, or the attack misses instead, as the creature recoils from your majesty.

      Once you assume this majestic presence, you can't do so again until you finish a Short or Long Rest.
```
