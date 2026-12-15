---
title: Trickery Domain
class: Cleric
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Cleric Subclass
tags:
  - subclass
  - subclass/cleric
  - 5-5e
  - xphb
aliases:
  - Trickery Domain
  - "Cleric: Trickery Domain"
  - Trickery Domain (Cleric)
  - Trickery Domain (2024)
  - Trickery Domain 5.5e
export_hash: sha256-c3f7f3358c83
---

# Trickery Domain
*Subclass for [[cleric|Cleric]] (Cleric Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | charm person, disguise self, invisibility, pass without trace |
| **5th** | hypnotic pattern, nondetection |
| **7th** | confusion, dimension door |
| **9th** | dominate person, modify memory |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Trickery Domain, Blessing of the Trickster, Invoke Duplicity, Trickery Domain Spells |
| **6th** | Trickster's Transposition |
| **17th** | Improved Duplicity |

## Subclass Features

### Level 3: Trickery Domain

*Make Mischief and Challenge Authority*

The Trickery Domain offers magic of deception, illusion, and stealth. Clerics who wield this magic are a disruptive force in the world, puncturing pride, mocking tyrants, freeing captives, and flouting hollow traditions. They prefer subterfuge and pranks to direct confrontation.

Gods of trickery are mischief-makers and instigators who stand as a constant challenge to the accepted order among both gods and mortals. They embody the forces of change and social upheaval, and they're patrons of thieves, scoundrels, gamblers, rebels, and liberators. Religious orders that operate in secret, especially those that seek to undermine oppressive governments or hierarchies, also draw on the power of the Trickery Domain.

*See Subclass Feature: **Trickery Domain Spells***

*See Subclass Feature: **Blessing of the Trickster***

*See Subclass Feature: **Invoke Duplicity***

### Level 3: Blessing of the Trickster

As a Magic action, you can choose yourself or a willing creature within 30 feet of yourself to have Advantage on Dexterity (Stealth) checks. This blessing lasts until you finish a Long Rest or you use this feature again.

### Level 3: Invoke Duplicity

As a Bonus Action, you can expend one use of your Channel Divinity to create a perfect visual illusion of yourself in an unoccupied space you can see within 30 feet of yourself. The illusion is intangible and doesn't occupy its space. It lasts for 1 minute, but it ends early if you dismiss it (no action required) or have the [[Incapacitated]] condition. The illusion is animated and mimics your expressions and gestures. While it persists, you gain the following benefits.

**Cast Spells.** You can cast spells as though you were in the illusion's space, but you must use your own senses.

**Distract.** When both you and your illusion are within 5 feet of a creature that can see the illusion, you have Advantage on attack rolls against that creature, given how distracting the illusion is to the target.

**Move.** As a Bonus Action, you can move the illusion up to 30 feet to an unoccupied space you can see that is within 120 feet of yourself.

### Level 3: Trickery Domain Spells

Your connection to this divine domain ensures you always have certain spells ready. When you reach a Cleric level specified in the Trickery Domain Spells table, you thereafter always have the listed spells prepared.

**Trickery Domain Spells**

| Cleric Level | Prepared Spells |
| --- | --- |
| 3 | Charm Person, Disguise Self, Invisibility, Pass without Trace |
| 5 | Hypnotic Pattern, Nondetection |
| 7 | Confusion, Dimension Door |
| 9 | Dominate Person, Modify Memory |

### Level 6: Trickster's Transposition

Whenever you take the Bonus Action to create or move the illusion of your Invoke Duplicity, you can teleport, swapping places with the illusion.

### Level 17: Improved Duplicity

The illusion of your Invoke Duplicity has grown more powerful in the following ways.

#### Shared Distraction

When you and your allies make attack rolls against a creature within 5 feet of the illusion, the attack rolls have Advantage.

#### Healing Illusion

When the illusion ends, you or a creature of your choice within 5 feet of it regains a number of Hit Points equal to your Cleric level.

```vault-subclass
name: Trickery Domain
short_name: Trickery
class_name: Cleric
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - charm person|xphb
          - disguise self|xphb
          - invisibility|xphb
          - pass without trace|xphb
        "5":
          - hypnotic pattern|xphb
          - nondetection|xphb
        "7":
          - confusion|xphb
          - dimension door|xphb
        "9":
          - dominate person|xphb
          - modify memory|xphb
  subclassFeatures:
    - Trickery Domain|Cleric|XPHB|Trickery|XPHB|3
    - Trickster's Transposition|Cleric|XPHB|Trickery|XPHB|6
    - Improved Duplicity|Cleric|XPHB|Trickery|XPHB|17
features:
  - name: Trickery Domain
    level: 3
    description: |-
      *Make Mischief and Challenge Authority*

      The Trickery Domain offers magic of deception, illusion, and stealth. Clerics who wield this magic are a disruptive force in the world, puncturing pride, mocking tyrants, freeing captives, and flouting hollow traditions. They prefer subterfuge and pranks to direct confrontation.

      Gods of trickery are mischief-makers and instigators who stand as a constant challenge to the accepted order among both gods and mortals. They embody the forces of change and social upheaval, and they're patrons of thieves, scoundrels, gamblers, rebels, and liberators. Religious orders that operate in secret, especially those that seek to undermine oppressive governments or hierarchies, also draw on the power of the Trickery Domain.

      *See Subclass Feature: **Trickery Domain Spells***

      *See Subclass Feature: **Blessing of the Trickster***

      *See Subclass Feature: **Invoke Duplicity***
  - name: Blessing of the Trickster
    level: 3
    description: As a Magic action, you can choose yourself or a willing creature within 30 feet of yourself to have Advantage on Dexterity (Stealth) checks. This blessing lasts until you finish a Long Rest or you use this feature again.
  - name: Invoke Duplicity
    level: 3
    description: |-
      As a Bonus Action, you can expend one use of your Channel Divinity to create a perfect visual illusion of yourself in an unoccupied space you can see within 30 feet of yourself. The illusion is intangible and doesn't occupy its space. It lasts for 1 minute, but it ends early if you dismiss it (no action required) or have the Incapacitated condition. The illusion is animated and mimics your expressions and gestures. While it persists, you gain the following benefits.

      **Cast Spells.** You can cast spells as though you were in the illusion's space, but you must use your own senses.

      **Distract.** When both you and your illusion are within 5 feet of a creature that can see the illusion, you have Advantage on attack rolls against that creature, given how distracting the illusion is to the target.

      **Move.** As a Bonus Action, you can move the illusion up to 30 feet to an unoccupied space you can see that is within 120 feet of yourself.
  - name: Trickery Domain Spells
    level: 3
    description: |-
      Your connection to this divine domain ensures you always have certain spells ready. When you reach a Cleric level specified in the Trickery Domain Spells table, you thereafter always have the listed spells prepared.

      **Trickery Domain Spells**

      | Cleric Level | Prepared Spells |
      | --- | --- |
      | 3 | Charm Person, Disguise Self, Invisibility, Pass without Trace |
      | 5 | Hypnotic Pattern, Nondetection |
      | 7 | Confusion, Dimension Door |
      | 9 | Dominate Person, Modify Memory |
  - name: Trickster's Transposition
    level: 6
    description: Whenever you take the Bonus Action to create or move the illusion of your Invoke Duplicity, you can teleport, swapping places with the illusion.
  - name: Improved Duplicity
    level: 17
    description: |-
      The illusion of your Invoke Duplicity has grown more powerful in the following ways.

      #### Shared Distraction

      When you and your allies make attack rolls against a creature within 5 feet of the illusion, the attack rolls have Advantage.

      #### Healing Illusion

      When the illusion ends, you or a creature of your choice within 5 feet of it regains a number of Hit Points equal to your Cleric level.
```
