---
title: Oath of Vengeance
class: Paladin
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Paladin Subclass
tags:
  - subclass
  - subclass/paladin
  - 5-5e
  - xphb
aliases:
  - Oath of Vengeance
  - "Paladin: Oath of Vengeance"
  - Oath of Vengeance (Paladin)
  - Oath of Vengeance (2024)
  - Oath of Vengeance 5.5e
export_hash: sha256-e29227e1e3cd
---

# Oath of Vengeance
*Subclass for [[paladin|Paladin]] (Paladin Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | bane, hunter's mark |
| **5th** | hold person, misty step |
| **9th** | haste, protection from energy |
| **13th** | banishment, dimension door |
| **17th** | hold monster, scrying |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Oath of Vengeance, Oath of Vengeance Spells, Vow of Enmity |
| **7th** | Relentless Avenger |
| **15th** | Soul of Vengeance |
| **20th** | Avenging Angel |

## Subclass Features

### Level 3: Oath of Vengeance

*Punish Evildoers at Any Cost*

The Oath of Vengeance is a solemn commitment to punish those who have committed grievously evil acts. When evil armies slaughter helpless villagers, when a tyrant defies the will of the gods, when a thieves' guild grows too violent, when a dragon rampages through the countryside—at times like these, paladins arise and swear an Oath of Vengeance to set right what has gone wrong.

These paladins share the following tenets:

- Show the wicked no mercy.
- Fight injustice and its causes.
- Aid those harmed by injustice.

*See Subclass Feature: **Oath of Vengeance Spells***

*See Subclass Feature: **Vow of Enmity***

### Level 3: Oath of Vengeance Spells

The magic of your oath ensures you always have certain spells ready; when you reach a Paladin level specified in the Oath of Vengeance Spells table, you thereafter always have the listed spells prepared.

**Oath of Vengeance Spells**

| Paladin Level | Spells |
| --- | --- |
| 3 | Bane, Hunter's Mark |
| 5 | Hold Person, Misty Step |
| 9 | Haste, Protection from Energy |
| 13 | Banishment, Dimension Door |
| 17 | Hold Monster, Scrying |

### Level 3: Vow of Enmity

When you take the Attack action, you can expend one use of your Channel Divinity to utter a vow of enmity against a creature you can see within 30 feet of yourself. You have Advantage on attack rolls against the creature for 1 minute or until you use this feature again.

If the creature drops to 0 Hit Points before the vow ends, you can transfer the vow to a different creature within 30 feet of yourself (no action required).

### Level 7: Relentless Avenger

Your supernatural focus helps you close off a foe's retreat. When you hit a creature with an Opportunity Attack, you can reduce the creature's Speed to 0 until the end of the current turn. You can then move up to half your Speed as part of the same Reaction. This movement doesn't provoke Opportunity Attacks.

### Level 15: Soul of Vengeance

Immediately after a creature under the effect of your Vow of Enmity hits or misses with an attack roll, you can take a Reaction to make a melee attack against that creature if it's within range.

### Level 20: Avenging Angel

As a Bonus Action, you gain the benefits below for 10 minutes or until you end them (no action required). Once you use this feature, you can't use it again until you finish a Long Rest. You can also restore your use of it by expending a level 5 spell slot (no action required).

**Flight.** You sprout spectral wings on your back, have a Fly Speed of 60 feet, and can hover.

**Frightful Aura.** Whenever an enemy starts its turn in your Aura of Protection, that creature must succeed on a Wisdom saving throw or have the [[Frightened]] condition for 1 minute or until it takes any damage. Attack rolls against the [[Frightened]] creature have Advantage.

```vault-subclass
name: Oath of Vengeance
short_name: Vengeance
class_name: Paladin
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - bane|xphb
          - hunter's mark|xphb
        "5":
          - hold person|xphb
          - misty step|xphb
        "9":
          - haste|xphb
          - protection from energy|xphb
        "13":
          - banishment|xphb
          - dimension door|xphb
        "17":
          - hold monster|xphb
          - scrying|xphb
  subclassFeatures:
    - Oath of Vengeance|Paladin|XPHB|Vengeance|XPHB|3
    - Relentless Avenger|Paladin|XPHB|Vengeance|XPHB|7
    - Soul of Vengeance|Paladin|XPHB|Vengeance|XPHB|15
    - Avenging Angel|Paladin|XPHB|Vengeance|XPHB|20
features:
  - name: Oath of Vengeance
    level: 3
    description: |-
      *Punish Evildoers at Any Cost*

      The Oath of Vengeance is a solemn commitment to punish those who have committed grievously evil acts. When evil armies slaughter helpless villagers, when a tyrant defies the will of the gods, when a thieves' guild grows too violent, when a dragon rampages through the countryside—at times like these, paladins arise and swear an Oath of Vengeance to set right what has gone wrong.

      These paladins share the following tenets:

      - Show the wicked no mercy.
      - Fight injustice and its causes.
      - Aid those harmed by injustice.

      *See Subclass Feature: **Oath of Vengeance Spells***

      *See Subclass Feature: **Vow of Enmity***
  - name: Oath of Vengeance Spells
    level: 3
    description: |-
      The magic of your oath ensures you always have certain spells ready; when you reach a Paladin level specified in the Oath of Vengeance Spells table, you thereafter always have the listed spells prepared.

      **Oath of Vengeance Spells**

      | Paladin Level | Spells |
      | --- | --- |
      | 3 | Bane, Hunter's Mark |
      | 5 | Hold Person, Misty Step |
      | 9 | Haste, Protection from Energy |
      | 13 | Banishment, Dimension Door |
      | 17 | Hold Monster, Scrying |
  - name: Vow of Enmity
    level: 3
    description: |-
      When you take the Attack action, you can expend one use of your Channel Divinity to utter a vow of enmity against a creature you can see within 30 feet of yourself. You have Advantage on attack rolls against the creature for 1 minute or until you use this feature again.

      If the creature drops to 0 Hit Points before the vow ends, you can transfer the vow to a different creature within 30 feet of yourself (no action required).
  - name: Relentless Avenger
    level: 7
    description: Your supernatural focus helps you close off a foe's retreat. When you hit a creature with an Opportunity Attack, you can reduce the creature's Speed to 0 until the end of the current turn. You can then move up to half your Speed as part of the same Reaction. This movement doesn't provoke Opportunity Attacks.
  - name: Soul of Vengeance
    level: 15
    description: Immediately after a creature under the effect of your Vow of Enmity hits or misses with an attack roll, you can take a Reaction to make a melee attack against that creature if it's within range.
  - name: Avenging Angel
    level: 20
    description: |-
      As a Bonus Action, you gain the benefits below for 10 minutes or until you end them (no action required). Once you use this feature, you can't use it again until you finish a Long Rest. You can also restore your use of it by expending a level 5 spell slot (no action required).

      **Flight.** You sprout spectral wings on your back, have a Fly Speed of 60 feet, and can hover.

      **Frightful Aura.** Whenever an enemy starts its turn in your Aura of Protection, that creature must succeed on a Wisdom saving throw or have the Frightened condition for 1 minute or until it takes any damage. Attack rolls against the Frightened creature have Advantage.
```
