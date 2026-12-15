---
title: Great Old One Patron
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
  - Great Old One Patron
  - "Warlock: Great Old One Patron"
  - Great Old One Patron (Warlock)
  - Great Old One Patron (2024)
  - Great Old One Patron 5.5e
export_hash: sha256-62a8cd8cd170
---

# Great Old One Patron
*Subclass for [[warlock|Warlock]] (Warlock Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | detect thoughts, dissonant whispers, phantasmal force, tasha's hideous laughter |
| **5th** | clairvoyance, hunger of hadar |
| **7th** | confusion, summon aberration |
| **9th** | modify memory, telekinesis |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Great Old One Patron, Awakened Mind, Great Old One Spells, Psychic Spells |
| **6th** | Clairvoyant Combatant |
| **10th** | Eldritch Hex, Thought Shield |
| **14th** | Create Thrall |

## Subclass Features

### Level 3: Great Old One Patron

*Unearth Forbidden Lore of Ineffable Beings*

When you choose this subclass, you might bind yourself to an unspeakable being from the Far Realm or an elder god—a being such as Tharizdun, the Chained God; Zargon, the Returner; Hadar, the Dark Hunger; or Great Cthulhu. Or you might invoke several entities without yoking yourself to one. The motives of these beings are incomprehensible, and the Great Old One might be indifferent to your existence. But the secrets you've learned nevertheless allow you to draw strange magic from it.

*See Subclass Feature: **Great Old One Spells***

*See Subclass Feature: **Awakened Mind***

*See Subclass Feature: **Psychic Spells***

### Level 3: Awakened Mind

You can form a telepathic connection between your mind and the mind of another. As a Bonus Action, choose one creature you can see within 30 feet of yourself. You and the chosen creature can communicate telepathically with each other while the two of you are within a number of miles of each other equal to your Charisma modifier (minimum of 1 mile). To understand each other, you each must mentally use a language the other knows.

The telepathic connection lasts for a number of minutes equal to your Warlock level. It ends early if you use this feature to connect with a different creature.

### Level 3: Great Old One Spells

The magic of your patron ensures you always have certain spells ready; when you reach a Warlock level specified in the Great Old One Spells table, you thereafter always have the listed spells prepared.

**Great Old One Spells**

| Warlock Level | Spells |
| --- | --- |
| 3 | Detect Thoughts, Dissonant Whispers, Phantasmal Force, Tasha's Hideous Laughter |
| 5 | Clairvoyance, Hunger of Hadar |
| 7 | Confusion, Summon Aberration |
| 9 | Modify Memory, Telekinesis |

### Level 3: Psychic Spells

When you cast a Warlock spell that deals damage, you can change its damage type to Psychic. In addition, when you cast a Warlock spell that is an Enchantment or Illusion, you can do so without Verbal or Somatic components.

### Level 6: Clairvoyant Combatant

When you form a telepathic bond with a creature using your Awakened Mind, you can force that creature to make a Wisdom saving throw against your spell save DC. On a failed save, the creature has Disadvantage on attack rolls against you, and you have Advantage on attack rolls against that creature for the duration of the bond.

Once you use this feature, you can't use it again until you finish a Short or Long Rest unless you expend a Pact Magic spell slot (no action required) to restore your use of it.

### Level 10: Eldritch Hex

Your alien patron grants you a powerful curse. You always have the Hex spell prepared. When you cast Hex and choose an ability, the target also has Disadvantage on saving throws of the chosen ability for the duration of the spell.

### Level 10: Thought Shield

Your thoughts can't be read by telepathy or other means unless you allow it. You also have Resistance to Psychic damage, and whenever a creature deals Psychic damage to you, that creature takes the same amount of damage that you take.

### Level 14: Create Thrall

When you cast Summon Aberration, you can modify it so that it doesn't require Concentration. If you do so, the spell's duration becomes 1 minute for that casting, and when summoned, the Aberration has a number of Temporary Hit Points equal to your Warlock level plus your Charisma modifier.

In addition, the first time each turn the Aberration hits a creature under the effect of your Hex, the Aberration deals extra Psychic damage to the target equal to the bonus damage of that spell.

```vault-subclass
name: Great Old One Patron
short_name: Great Old One
class_name: Warlock
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - detect thoughts|xphb
          - dissonant whispers|xphb
          - phantasmal force|xphb
          - tasha's hideous laughter|xphb
        "5":
          - clairvoyance|xphb
          - hunger of hadar|xphb
        "7":
          - confusion|xphb
          - summon aberration|xphb
        "9":
          - modify memory|xphb
          - telekinesis|xphb
      innate:
        "10":
          - hex|xphb
  subclassFeatures:
    - Great Old One Patron|Warlock|XPHB|Great Old One|XPHB|3
    - Clairvoyant Combatant|Warlock|XPHB|Great Old One|XPHB|6
    - Eldritch Hex|Warlock|XPHB|Great Old One|XPHB|10
    - Thought Shield|Warlock|XPHB|Great Old One|XPHB|10
    - Create Thrall|Warlock|XPHB|Great Old One|XPHB|14
features:
  - name: Great Old One Patron
    level: 3
    description: |-
      *Unearth Forbidden Lore of Ineffable Beings*

      When you choose this subclass, you might bind yourself to an unspeakable being from the Far Realm or an elder god—a being such as Tharizdun, the Chained God; Zargon, the Returner; Hadar, the Dark Hunger; or Great Cthulhu. Or you might invoke several entities without yoking yourself to one. The motives of these beings are incomprehensible, and the Great Old One might be indifferent to your existence. But the secrets you've learned nevertheless allow you to draw strange magic from it.

      *See Subclass Feature: **Great Old One Spells***

      *See Subclass Feature: **Awakened Mind***

      *See Subclass Feature: **Psychic Spells***
  - name: Awakened Mind
    level: 3
    description: |-
      You can form a telepathic connection between your mind and the mind of another. As a Bonus Action, choose one creature you can see within 30 feet of yourself. You and the chosen creature can communicate telepathically with each other while the two of you are within a number of miles of each other equal to your Charisma modifier (minimum of 1 mile). To understand each other, you each must mentally use a language the other knows.

      The telepathic connection lasts for a number of minutes equal to your Warlock level. It ends early if you use this feature to connect with a different creature.
  - name: Great Old One Spells
    level: 3
    description: |-
      The magic of your patron ensures you always have certain spells ready; when you reach a Warlock level specified in the Great Old One Spells table, you thereafter always have the listed spells prepared.

      **Great Old One Spells**

      | Warlock Level | Spells |
      | --- | --- |
      | 3 | Detect Thoughts, Dissonant Whispers, Phantasmal Force, Tasha's Hideous Laughter |
      | 5 | Clairvoyance, Hunger of Hadar |
      | 7 | Confusion, Summon Aberration |
      | 9 | Modify Memory, Telekinesis |
  - name: Psychic Spells
    level: 3
    description: When you cast a Warlock spell that deals damage, you can change its damage type to Psychic. In addition, when you cast a Warlock spell that is an Enchantment or Illusion, you can do so without Verbal or Somatic components.
  - name: Clairvoyant Combatant
    level: 6
    description: |-
      When you form a telepathic bond with a creature using your Awakened Mind, you can force that creature to make a Wisdom saving throw against your spell save DC. On a failed save, the creature has Disadvantage on attack rolls against you, and you have Advantage on attack rolls against that creature for the duration of the bond.

      Once you use this feature, you can't use it again until you finish a Short or Long Rest unless you expend a Pact Magic spell slot (no action required) to restore your use of it.
  - name: Eldritch Hex
    level: 10
    description: Your alien patron grants you a powerful curse. You always have the Hex spell prepared. When you cast Hex and choose an ability, the target also has Disadvantage on saving throws of the chosen ability for the duration of the spell.
  - name: Thought Shield
    level: 10
    description: Your thoughts can't be read by telepathy or other means unless you allow it. You also have Resistance to Psychic damage, and whenever a creature deals Psychic damage to you, that creature takes the same amount of damage that you take.
  - name: Create Thrall
    level: 14
    description: |-
      When you cast Summon Aberration, you can modify it so that it doesn't require Concentration. If you do so, the spell's duration becomes 1 minute for that casting, and when summoned, the Aberration has a number of Temporary Hit Points equal to your Warlock level plus your Charisma modifier.

      In addition, the first time each turn the Aberration hits a creature under the effect of your Hex, the Aberration deals extra Psychic damage to the target equal to the bonus damage of that spell.
```
