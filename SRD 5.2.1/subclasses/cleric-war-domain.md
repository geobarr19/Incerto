---
title: War Domain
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
  - War Domain
  - "Cleric: War Domain"
  - War Domain (Cleric)
  - War Domain (2024)
  - War Domain 5.5e
export_hash: sha256-bbbcbf6699bc
---

# War Domain
*Subclass for [[cleric|Cleric]] (Cleric Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | guiding bolt, magic weapon, shield of faith, spiritual weapon |
| **5th** | crusader's mantle, spirit guardians |
| **7th** | fire shield, freedom of movement |
| **9th** | hold monster, steel wind strike |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | War Domain, Guided Strike, War Domain Spells, War Priest |
| **6th** | War God's Blessing |
| **17th** | Avatar of Battle |

## Subclass Features

### Level 3: War Domain

*Inspire Valor and Smite Foes*

War has many manifestations. It can make heroes of ordinary people. It can be desperate and horrific, with acts of cruelty and cowardice eclipsing instances of excellence and courage. Clerics who tap into the magic of the War Domain excel in battle, inspiring others to fight the good fight or offering acts of violence as prayers.

Gods of the War Domain watch over warriors and reward them for their great deeds. They include champions of honor and chivalry as well as gods of destruction and pillage. Other war gods take a more neutral stance, promoting war in all its manifestations and supporting warriors in any circumstance.

*See Subclass Feature: **War Domain Spells***

*See Subclass Feature: **War Priest***

*See Subclass Feature: **Guided Strike***

### Level 3: Guided Strike

When you or a creature within 30 feet of you misses with an attack roll, you can expend one use of your Channel Divinity and give that roll a +10 bonus, potentially causing it to hit. When you use this feature to benefit another creature's attack roll, you must take a Reaction to do so.

### Level 3: War Domain Spells

Your connection to this divine domain ensures you always have certain spells ready. When you reach a Cleric level specified in the War Domain Spells table, you thereafter always have the listed spells prepared.

**War Domain Spells**

| Cleric Level | Prepared Spells |
| --- | --- |
| 3 | Guiding Bolt, Magic Weapon, Shield of Faith, Spiritual Weapon |
| 5 | Crusader's Mantle, Spirit Guardians |
| 7 | Fire Shield, Freedom of Movement |
| 9 | Hold Monster, Steel Wind Strike |

### Level 3: War Priest

As a Bonus Action, you can make one attack with a weapon or an Unarmed Strike. You can use this Bonus Action a number of times equal to your Wisdom modifier (minimum of once). You regain all expended uses when you finish a Short or Long Rest.

### Level 6: War God's Blessing

You can expend a use of your Channel Divinity to cast Shield of Faith or Spiritual Weapon rather than expending a spell slot. When you cast either spell in this way, the spell doesn't require Concentration. Instead the spell lasts for 1 minute, but it ends early if you cast that spell again, have the [[Incapacitated]] condition, or die.

### Level 17: Avatar of Battle

You gain Resistance to Bludgeoning, Piercing, and Slashing damage.

```vault-subclass
name: War Domain
short_name: War
class_name: Cleric
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - guiding bolt|xphb
          - magic weapon|xphb
          - shield of faith|xphb
          - spiritual weapon|xphb
        "5":
          - crusader's mantle|xphb
          - spirit guardians|xphb
        "7":
          - fire shield|xphb
          - freedom of movement|xphb
        "9":
          - hold monster|xphb
          - steel wind strike|xphb
  subclassFeatures:
    - War Domain|Cleric|XPHB|War|XPHB|3
    - War God's Blessing|Cleric|XPHB|War|XPHB|6
    - Avatar of Battle|Cleric|XPHB|War|XPHB|17
features:
  - name: War Domain
    level: 3
    description: |-
      *Inspire Valor and Smite Foes*

      War has many manifestations. It can make heroes of ordinary people. It can be desperate and horrific, with acts of cruelty and cowardice eclipsing instances of excellence and courage. Clerics who tap into the magic of the War Domain excel in battle, inspiring others to fight the good fight or offering acts of violence as prayers.

      Gods of the War Domain watch over warriors and reward them for their great deeds. They include champions of honor and chivalry as well as gods of destruction and pillage. Other war gods take a more neutral stance, promoting war in all its manifestations and supporting warriors in any circumstance.

      *See Subclass Feature: **War Domain Spells***

      *See Subclass Feature: **War Priest***

      *See Subclass Feature: **Guided Strike***
  - name: Guided Strike
    level: 3
    description: When you or a creature within 30 feet of you misses with an attack roll, you can expend one use of your Channel Divinity and give that roll a +10 bonus, potentially causing it to hit. When you use this feature to benefit another creature's attack roll, you must take a Reaction to do so.
  - name: War Domain Spells
    level: 3
    description: |-
      Your connection to this divine domain ensures you always have certain spells ready. When you reach a Cleric level specified in the War Domain Spells table, you thereafter always have the listed spells prepared.

      **War Domain Spells**

      | Cleric Level | Prepared Spells |
      | --- | --- |
      | 3 | Guiding Bolt, Magic Weapon, Shield of Faith, Spiritual Weapon |
      | 5 | Crusader's Mantle, Spirit Guardians |
      | 7 | Fire Shield, Freedom of Movement |
      | 9 | Hold Monster, Steel Wind Strike |
  - name: War Priest
    level: 3
    description: As a Bonus Action, you can make one attack with a weapon or an Unarmed Strike. You can use this Bonus Action a number of times equal to your Wisdom modifier (minimum of once). You regain all expended uses when you finish a Short or Long Rest.
  - name: War God's Blessing
    level: 6
    description: You can expend a use of your Channel Divinity to cast Shield of Faith or Spiritual Weapon rather than expending a spell slot. When you cast either spell in this way, the spell doesn't require Concentration. Instead the spell lasts for 1 minute, but it ends early if you cast that spell again, have the Incapacitated condition, or die.
  - name: Avatar of Battle
    level: 17
    description: You gain Resistance to Bludgeoning, Piercing, and Slashing damage.
```
