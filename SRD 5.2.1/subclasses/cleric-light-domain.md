---
title: Light Domain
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
  - Light Domain
  - "Cleric: Light Domain"
  - Light Domain (Cleric)
  - Light Domain (2024)
  - Light Domain 5.5e
export_hash: sha256-44ed0cab4f72
---

# Light Domain
*Subclass for [[cleric|Cleric]] (Cleric Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | burning hands, faerie fire, scorching ray, see invisibility |
| **5th** | daylight, fireball |
| **7th** | arcane eye, wall of fire |
| **9th** | flame strike, scrying |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Light Domain, Light Domain Spells, Radiance of the Dawn, Warding Flare |
| **6th** | Improved Warding Flare |
| **17th** | Corona of Light |

## Subclass Features

### Level 3: Light Domain

*Bring Light to Banish Darkness*

The Light Domain emphasizes the divine power to bring about blazing fire and revelation. Clerics who wield this power are enlightened souls infused with radiance and the power of their deities' discerning vision, charged with chasing away lies and burning away darkness.

The Light Domain is associated with gods of truth, vigilance, beauty, insight, and renewal. Some of these gods are identified with the sun or as charioteers who guide the sun across the sky. Others are sentinels who pierce deception. Some are deities of beauty and artistry who teach that art is a vehicle for the soul's improvement.

*See Subclass Feature: **Light Domain Spells***

*See Subclass Feature: **Radiance of the Dawn***

*See Subclass Feature: **Warding Flare***

### Level 3: Light Domain Spells

Your connection to this divine domain ensures you always have certain spells ready. When you reach a Cleric level specified in the Light Domain Spells table, you thereafter always have the listed spells prepared.

**Light Domain Spells**

| Cleric Level | Prepared Spells |
| --- | --- |
| 3 | Burning Hands, Faerie Fire, Scorching Ray, See Invisibility |
| 5 | Daylight, Fireball |
| 7 | Arcane Eye, Wall of Fire |
| 9 | Flame Strike, Scrying |

### Level 3: Radiance of the Dawn

As a Magic action, you present your Holy Symbol and expend a use of your Channel Divinity to emit a flash of light in a 30-foot Emanation originating from yourself. Any magical Darkness—such as that created by the Darkness spell—in that area is dispelled. Additionally, each creature of your choice in that area must make a Constitution saving throw, taking Radiant damage equal to 2d10 plus your Cleric level on a failed save or half as much damage on a successful one.

### Level 3: Warding Flare

When a creature that you can see within 30 feet of yourself makes an attack roll, you can take a Reaction to impose Disadvantage on the attack roll, causing light to flare before it hits or misses.

You can use this feature a number of times equal to your Wisdom modifier (minimum of once). You regain all expended uses when you finish a Long Rest.

### Level 6: Improved Warding Flare

You regain all expended uses of your Warding Flare when you finish a Short or Long Rest.

In addition, whenever you use Warding Flare, you can give the target of the triggering attack a number of Temporary Hit Points equal to 2d6 plus your Wisdom modifier.

### Level 17: Corona of Light

As a Magic action, you cause yourself to emit an aura of sunlight that lasts for 1 minute or until you dismiss it (no action required). You emit Bright Light in a 60-foot radius and Dim Light for an additional 30 feet. Your enemies in the Bright Light have Disadvantage on saving throws against your Radiance of the Dawn and any spell that deals Fire or Radiant damage.

You can use this feature a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.

```vault-subclass
name: Light Domain
short_name: Light
class_name: Cleric
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - burning hands|xphb
          - faerie fire|xphb
          - scorching ray|xphb
          - see invisibility|xphb
        "5":
          - daylight|xphb
          - fireball|xphb
        "7":
          - arcane eye|xphb
          - wall of fire|xphb
        "9":
          - flame strike|xphb
          - scrying|xphb
  subclassFeatures:
    - Light Domain|Cleric|XPHB|Light|XPHB|3
    - Improved Warding Flare|Cleric|XPHB|Light|XPHB|6
    - Corona of Light|Cleric|XPHB|Light|XPHB|17
features:
  - name: Light Domain
    level: 3
    description: |-
      *Bring Light to Banish Darkness*

      The Light Domain emphasizes the divine power to bring about blazing fire and revelation. Clerics who wield this power are enlightened souls infused with radiance and the power of their deities' discerning vision, charged with chasing away lies and burning away darkness.

      The Light Domain is associated with gods of truth, vigilance, beauty, insight, and renewal. Some of these gods are identified with the sun or as charioteers who guide the sun across the sky. Others are sentinels who pierce deception. Some are deities of beauty and artistry who teach that art is a vehicle for the soul's improvement.

      *See Subclass Feature: **Light Domain Spells***

      *See Subclass Feature: **Radiance of the Dawn***

      *See Subclass Feature: **Warding Flare***
  - name: Light Domain Spells
    level: 3
    description: |-
      Your connection to this divine domain ensures you always have certain spells ready. When you reach a Cleric level specified in the Light Domain Spells table, you thereafter always have the listed spells prepared.

      **Light Domain Spells**

      | Cleric Level | Prepared Spells |
      | --- | --- |
      | 3 | Burning Hands, Faerie Fire, Scorching Ray, See Invisibility |
      | 5 | Daylight, Fireball |
      | 7 | Arcane Eye, Wall of Fire |
      | 9 | Flame Strike, Scrying |
  - name: Radiance of the Dawn
    level: 3
    description: As a Magic action, you present your Holy Symbol and expend a use of your Channel Divinity to emit a flash of light in a 30-foot Emanation originating from yourself. Any magical Darkness—such as that created by the Darkness spell—in that area is dispelled. Additionally, each creature of your choice in that area must make a Constitution saving throw, taking Radiant damage equal to 2d10 plus your Cleric level on a failed save or half as much damage on a successful one.
  - name: Warding Flare
    level: 3
    description: |-
      When a creature that you can see within 30 feet of yourself makes an attack roll, you can take a Reaction to impose Disadvantage on the attack roll, causing light to flare before it hits or misses.

      You can use this feature a number of times equal to your Wisdom modifier (minimum of once). You regain all expended uses when you finish a Long Rest.
  - name: Improved Warding Flare
    level: 6
    description: |-
      You regain all expended uses of your Warding Flare when you finish a Short or Long Rest.

      In addition, whenever you use Warding Flare, you can give the target of the triggering attack a number of Temporary Hit Points equal to 2d6 plus your Wisdom modifier.
  - name: Corona of Light
    level: 17
    description: |-
      As a Magic action, you cause yourself to emit an aura of sunlight that lasts for 1 minute or until you dismiss it (no action required). You emit Bright Light in a 60-foot radius and Dim Light for an additional 30 feet. Your enemies in the Bright Light have Disadvantage on saving throws against your Radiance of the Dawn and any spell that deals Fire or Radiant damage.

      You can use this feature a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.
```
