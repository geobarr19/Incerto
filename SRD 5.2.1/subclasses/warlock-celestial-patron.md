---
title: Celestial Patron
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
  - Celestial Patron
  - "Warlock: Celestial Patron"
  - Celestial Patron (Warlock)
  - Celestial Patron (2024)
  - Celestial Patron 5.5e
export_hash: sha256-977b0a71b8b3
---

# Celestial Patron
*Subclass for [[warlock|Warlock]] (Warlock Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | aid, cure wounds, guiding bolt, lesser restoration |
| **5th** | daylight, revivify |
| **7th** | guardian of faith, wall of fire |
| **9th** | greater restoration, summon celestial |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Celestial Patron, Celestial Spells, Healing Light |
| **6th** | Radiant Soul |
| **10th** | Celestial Resilience |
| **14th** | Searing Vengeance |

## Subclass Features

### Level 3: Celestial Patron

*Call on the Power of the Heavens*

Your pact draws on the Upper Planes, the realms of everlasting bliss. You might enter an agreement with an empyrean, a couatl, a sphinx, a unicorn, or another heavenly entity. Or you might call on numerous such beings as you pursue goals aligned with theirs. Your pact allows you to experience a hint of the holy light that illuminates the multiverse.

*See Subclass Feature: **Celestial Spells***

*See Subclass Feature: **Healing Light***

### Level 3: Celestial Spells

The magic of your patron ensures you always have certain spells ready; when you reach a Warlock level specified in the Celestial Spells table, you thereafter always have the listed spells prepared.

**Celestial Spells**

| Warlock Level | Spells |
| --- | --- |
| 3 | Aid, Cure Wounds, Guiding Bolt, Lesser Restoration, Light, Sacred Flame |
| 5 | Daylight, Revivify |
| 7 | Guardian of Faith, Wall of Fire |
| 9 | Greater Restoration, Summon Celestial |

### Level 3: Healing Light

You gain the ability to channel celestial energy to heal wounds. You have a pool of d6s to fuel this healing. The number of dice in the pool equals 1 plus your Warlock level.

As a Bonus Action, you can heal yourself or one creature you can see within 60 feet of yourself, expending dice from the pool. The maximum number of dice you can expend at once equals your Charisma modifier (minimum of one die). Roll the dice you expend, and restore a number of Hit Points equal to the roll's total. Your pool regains all expended dice when you finish a Long Rest.

### Level 6: Radiant Soul

Your link to your patron allows you to serve as a conduit for radiant energy. You have Resistance to Radiant damage. Once per turn, when a spell you cast deals Radiant or Fire damage, you can add your Charisma modifier to that spell's damage against one of the spell's targets.

### Level 10: Celestial Resilience

You gain Temporary Hit Points whenever you use your Magical Cunning feature or finish a Short or Long Rest. These Temporary Hit Points equal your Warlock level plus your Charisma modifier. Additionally, choose up to five creatures you can see when you gain the points. Those creatures each gain Temporary Hit Points equal to half your Warlock level plus your Charisma modifier.

### Level 14: Searing Vengeance

When you or an ally within 60 feet of you is about to make a Death Saving Throw, you can unleash radiant energy to save the creature. The creature regains Hit Points equal to half its Hit Point maximum and can end the [[Prone]] condition on itself. Each creature of your choice that is within 30 feet of the creature takes Radiant damage equal to 2d8 plus your Charisma modifier, and each has the [[Blinded]] condition until the end of the current turn.

Once you use this feature, you can't use it again until you finish a Long Rest.

```vault-subclass
name: Celestial Patron
short_name: Celestial
class_name: Warlock
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - known:
        "1":
          - sacred flame|xphb#c
          - light|xphb#c
      prepared:
        "3":
          - aid|xphb
          - cure wounds|xphb
          - guiding bolt|xphb
          - lesser restoration|xphb
        "5":
          - daylight|xphb
          - revivify|xphb
        "7":
          - guardian of faith|xphb
          - wall of fire|xphb
        "9":
          - greater restoration|xphb
          - summon celestial|xphb
  subclassFeatures:
    - Celestial Patron|Warlock|XPHB|Celestial|XPHB|3
    - Radiant Soul|Warlock|XPHB|Celestial|XPHB|6
    - Celestial Resilience|Warlock|XPHB|Celestial|XPHB|10
    - Searing Vengeance|Warlock|XPHB|Celestial|XPHB|14
features:
  - name: Celestial Patron
    level: 3
    description: |-
      *Call on the Power of the Heavens*

      Your pact draws on the Upper Planes, the realms of everlasting bliss. You might enter an agreement with an empyrean, a couatl, a sphinx, a unicorn, or another heavenly entity. Or you might call on numerous such beings as you pursue goals aligned with theirs. Your pact allows you to experience a hint of the holy light that illuminates the multiverse.

      *See Subclass Feature: **Celestial Spells***

      *See Subclass Feature: **Healing Light***
  - name: Celestial Spells
    level: 3
    description: |-
      The magic of your patron ensures you always have certain spells ready; when you reach a Warlock level specified in the Celestial Spells table, you thereafter always have the listed spells prepared.

      **Celestial Spells**

      | Warlock Level | Spells |
      | --- | --- |
      | 3 | Aid, Cure Wounds, Guiding Bolt, Lesser Restoration, Light, Sacred Flame |
      | 5 | Daylight, Revivify |
      | 7 | Guardian of Faith, Wall of Fire |
      | 9 | Greater Restoration, Summon Celestial |
  - name: Healing Light
    level: 3
    description: |-
      You gain the ability to channel celestial energy to heal wounds. You have a pool of d6s to fuel this healing. The number of dice in the pool equals 1 plus your Warlock level.

      As a Bonus Action, you can heal yourself or one creature you can see within 60 feet of yourself, expending dice from the pool. The maximum number of dice you can expend at once equals your Charisma modifier (minimum of one die). Roll the dice you expend, and restore a number of Hit Points equal to the roll's total. Your pool regains all expended dice when you finish a Long Rest.
  - name: Radiant Soul
    level: 6
    description: Your link to your patron allows you to serve as a conduit for radiant energy. You have Resistance to Radiant damage. Once per turn, when a spell you cast deals Radiant or Fire damage, you can add your Charisma modifier to that spell's damage against one of the spell's targets.
  - name: Celestial Resilience
    level: 10
    description: You gain Temporary Hit Points whenever you use your Magical Cunning feature or finish a Short or Long Rest. These Temporary Hit Points equal your Warlock level plus your Charisma modifier. Additionally, choose up to five creatures you can see when you gain the points. Those creatures each gain Temporary Hit Points equal to half your Warlock level plus your Charisma modifier.
  - name: Searing Vengeance
    level: 14
    description: |-
      When you or an ally within 60 feet of you is about to make a Death Saving Throw, you can unleash radiant energy to save the creature. The creature regains Hit Points equal to half its Hit Point maximum and can end the Prone condition on itself. Each creature of your choice that is within 30 feet of the creature takes Radiant damage equal to 2d8 plus your Charisma modifier, and each has the Blinded condition until the end of the current turn.

      Once you use this feature, you can't use it again until you finish a Long Rest.
```
