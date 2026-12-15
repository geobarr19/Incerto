---
title: Oath of Conquest
class: Paladin
source: XGE
edition: "2014"
type: subclass
subclass_title: Sacred Oath
tags:
  - subclass
  - subclass/paladin
  - xge
aliases:
  - Oath of Conquest
  - "Paladin: Oath of Conquest"
  - Oath of Conquest (Paladin)
---

# Oath of Conquest
*Subclass for [[paladin|Paladin]] (Sacred Oath) | Source: Xanathar's Guide to Everything*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | armor of agathys, command |
| **5th** | hold person, spiritual weapon |
| **9th** | bestow curse, fear |
| **13th** | dominate beast, stoneskin |
| **17th** | cloudkill, dominate person |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Oath of Conquest, Oath of Conquest Spells, Channel Divinity: Conquering Presence, Channel Divinity: Guided Strike |
| **7th** | Aura of Conquest |
| **15th** | Scornful Rebuke |
| **20th** | Invincible Conqueror |

## Subclass Features

### Level 3: Oath of Conquest

*Crush the Forces of Chaos*

The Oath of Conquest calls to paladins who seek glory in battle and the subjugation of their enemies. It isn't enough for these paladins to establish order. They must crush the forces of chaos. Sometimes called knight tyrants or iron mongers, those who swear this oath gather into grim orders that serve gods or philosophies of war and well-ordered might.

Some of these paladins go so far as to consort with the powers of the Nine Hells, valuing the rule of law over the balm of mercy. The archdevil Bel, warlord of Avernus, counts many of these paladins - called hell knights - as his most ardent supporters. Hell knights cover their armor with trophies taken from fallen enemies, a grim warning to any who dare oppose them and the decrees of their lords. These knights are often most fiercely resisted by other paladins of this oath, who believe that the hell knights have wandered too far into darkness.

A paladin who takes this oath has the tenets of conquest seared on the upper arm.

- **Douse the Flame of Hope.** It is not enough to merely defeat an enemy in battle. Your victory must be so overwhelming that your enemies' will to fight is shattered forever. A blade can end a life. Fear can end an empire.
- **Rule with an Iron Fist.** Once you have conquered, tolerate no dissent. Your word is law. Those who obey it shall be favored. Those who defy it shall be punished as an example to all who might follow.
- **Strength Above All.** You shall rule until a stronger one arises. Then you must grow mightier and meet the challenge, or fall to your own ruin.

*See Subclass Feature: **Oath of Conquest Spells***

*See Subclass Feature: **Channel Divinity: Conquering Presence***

*See Subclass Feature: **Channel Divinity: Guided Strike***

### Level 3: Oath of Conquest Spells

The magic of your oath ensures you always have certain spells ready; when you reach a Paladin level specified in the Oath of Conquest Spells table, you thereafter always have the listed spells prepared.

**Oath of Conquest Spells**

| Paladin Level | Spells |
| --- | --- |
| 3 | Armor of Agathys, Command |
| 5 | Hold Person, Spiritual Weapon |
| 9 | Bestow Curse, Fear |
| 13 | Dominate Beast, Stoneskin |
| 17 | Cloudkill, Dominate Person |

### Level 3: Channel Divinity: Conquering Presence

You can use your Channel Divinity to exude a terrifying presence. As an action, you force each creature of your choice that you can see within 30 feet of you to make a Wisdom saving throw. On a failed save, a creature becomes [[Frightened]] of you for 1 minute. The [[Frightened]] creature can repeat this saving throw at the end of each of its turns, ending the effect on itself on a success.

### Level 3: Channel Divinity: Guided Strike

You can use your Channel Divinity to strike with supernatural accuracy. When you make an attack roll, you can use your Channel Divinity to gain a +10 bonus to the roll. You make this choice after you see the roll, but before the DM says whether the attack hits or misses.

### Level 7: Aura of Conquest

You constantly emanate a menacing aura while you're not incapacitated. The aura extends 10 feet from you in every direction, but not through total cover.

If a creature is [[Frightened]] of you, its speed is reduced to 0 while in the aura, and that creature takes psychic damage equal to half your paladin level if it starts its turn there.

At 18th level, the range of this aura increases to 30 feet.

### Level 15: Scornful Rebuke

Those who dare to strike you are psychically punished for their audacity. Whenever a creature hits you with an attack, that creature takes psychic damage equal to your Charisma modifier (minimum of 1) if you're not incapacitated.

### Level 20: Invincible Conqueror

You gain the ability to harness extraordinary martial prowess. As an action, you can magically become an avatar of conquest, gaining the following benefits for 1 minute:

- You have resistance to all damage.
- When you take the Attack action on your turn, you can make one additional attack as part of that action.
- Your melee weapon attacks score a critical hit on a roll of 19 or 20 on the d20.

Once you use this feature, you can't use it again until you finish a long rest.

```vault-subclass
name: Oath of Conquest
short_name: Conquest
class_name: Paladin
class_source: PHB
source: XGE
data:
  additionalSpells:
    - prepared:
        "3":
          - armor of agathys|phb
          - command|phb
        "5":
          - hold person|phb
          - spiritual weapon|phb
        "9":
          - bestow curse|phb
          - fear|phb
        "13":
          - dominate beast|phb
          - stoneskin|phb
        "17":
          - cloudkill|phb
          - dominate person|phb
  subclassFeatures:
    - Oath of Conquest|Paladin|PHB|Conquest|XGE|3
    - Aura of Conquest|Paladin|PHB|Conquest|XGE|7
    - Scornful Rebuke|Paladin|PHB|Conquest|XGE|15
    - Invincible Conqueror|Paladin|PHB|Conquest|XGE|20
features:
  - name: Oath of Conquest
    level: 3
    description: |-
      *Crush the Forces of Chaos*

      The Oath of Conquest calls to paladins who seek glory in battle and the subjugation of their enemies. It isn't enough for these paladins to establish order. They must crush the forces of chaos. Sometimes called knight tyrants or iron mongers, those who swear this oath gather into grim orders that serve gods or philosophies of war and well-ordered might.

      Some of these paladins go so far as to consort with the powers of the Nine Hells, valuing the rule of law over the balm of mercy. The archdevil Bel, warlord of Avernus, counts many of these paladins - called hell knights - as his most ardent supporters. Hell knights cover their armor with trophies taken from fallen enemies, a grim warning to any who dare oppose them and the decrees of their lords. These knights are often most fiercely resisted by other paladins of this oath, who believe that the hell knights have wandered too far into darkness.

      A paladin who takes this oath has the tenets of conquest seared on the upper arm.

      - **Douse the Flame of Hope.** It is not enough to merely defeat an enemy in battle. Your victory must be so overwhelming that your enemies' will to fight is shattered forever. A blade can end a life. Fear can end an empire.
      - **Rule with an Iron Fist.** Once you have conquered, tolerate no dissent. Your word is law. Those who obey it shall be favored. Those who defy it shall be punished as an example to all who might follow.
      - **Strength Above All.** You shall rule until a stronger one arises. Then you must grow mightier and meet the challenge, or fall to your own ruin.

      *See Subclass Feature: **Oath of Conquest Spells***

      *See Subclass Feature: **Channel Divinity: Conquering Presence***

      *See Subclass Feature: **Channel Divinity: Guided Strike***
  - name: Oath of Conquest Spells
    level: 3
    description: |-
      The magic of your oath ensures you always have certain spells ready; when you reach a Paladin level specified in the Oath of Conquest Spells table, you thereafter always have the listed spells prepared.

      **Oath of Conquest Spells**

      | Paladin Level | Spells |
      | --- | --- |
      | 3 | Armor of Agathys, Command |
      | 5 | Hold Person, Spiritual Weapon |
      | 9 | Bestow Curse, Fear |
      | 13 | Dominate Beast, Stoneskin |
      | 17 | Cloudkill, Dominate Person |
  - name: "Channel Divinity: Conquering Presence"
    level: 3
    description: You can use your Channel Divinity to exude a terrifying presence. As an action, you force each creature of your choice that you can see within 30 feet of you to make a Wisdom saving throw. On a failed save, a creature becomes Frightened of you for 1 minute. The Frightened creature can repeat this saving throw at the end of each of its turns, ending the effect on itself on a success.
  - name: "Channel Divinity: Guided Strike"
    level: 3
    description: You can use your Channel Divinity to strike with supernatural accuracy. When you make an attack roll, you can use your Channel Divinity to gain a +10 bonus to the roll. You make this choice after you see the roll, but before the DM says whether the attack hits or misses.
  - name: Aura of Conquest
    level: 7
    description: |-
      You constantly emanate a menacing aura while you're not incapacitated. The aura extends 10 feet from you in every direction, but not through total cover.

      If a creature is Frightened of you, its speed is reduced to 0 while in the aura, and that creature takes psychic damage equal to half your paladin level if it starts its turn there.

      At 18th level, the range of this aura increases to 30 feet.
  - name: Scornful Rebuke
    level: 15
    description: Those who dare to strike you are psychically punished for their audacity. Whenever a creature hits you with an attack, that creature takes psychic damage equal to your Charisma modifier (minimum of 1) if you're not incapacitated.
  - name: Invincible Conqueror
    level: 20
    description: |-
      You gain the ability to harness extraordinary martial prowess. As an action, you can magically become an avatar of conquest, gaining the following benefits for 1 minute:

      - You have resistance to all damage.
      - When you take the Attack action on your turn, you can make one additional attack as part of that action.
      - Your melee weapon attacks score a critical hit on a roll of 19 or 20 on the d20.

      Once you use this feature, you can't use it again until you finish a long rest.
```
