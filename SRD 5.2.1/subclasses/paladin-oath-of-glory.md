---
title: Oath of Glory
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
  - Oath of Glory
  - "Paladin: Oath of Glory"
  - Oath of Glory (Paladin)
  - Oath of Glory (2024)
  - Oath of Glory 5.5e
export_hash: sha256-f202cae7e59a
---

# Oath of Glory
*Subclass for [[paladin|Paladin]] (Paladin Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | guiding bolt, heroism |
| **5th** | enhance ability, magic weapon |
| **9th** | haste, protection from energy |
| **13th** | compulsion, freedom of movement |
| **17th** | legend lore, yolande's regal presence |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Inspiring Smite, Oath of Glory, Oath of Glory Spells, Peerless Athlete |
| **7th** | Aura of Alacrity |
| **15th** | Glorious Defense |
| **20th** | Living Legend |

## Subclass Features

### Level 3: Inspiring Smite

Immediately after you cast Divine Smite, you can expend one use of your Channel Divinity and distribute Temporary Hit Points to creatures of your choice within 30 feet of yourself, which can include you. The total number of Temporary Hit Points equals 2d8 plus your Paladin level, divided among the chosen creatures however you like.

### Level 3: Oath of Glory

*Strive for the Heights of Heroism*

Paladins who take the Oath of Glory believe they and their companions are destined to achieve glory through deeds of heroism. They train diligently and encourage their companions, so they're all ready when destiny calls.

These paladins share the following tenets:

- Endeavor to be known by your deeds.
- Face hardships with courage.
- Inspire others to strive for glory.

*See Subclass Feature: **Oath of Glory Spells***

*See Subclass Feature: **Inspiring Smite***

*See Subclass Feature: **Peerless Athlete***

### Level 3: Oath of Glory Spells

The magic of your oath ensures you always have certain spells ready; when you reach a Paladin level specified in the Oath of Glory Spells table, you thereafter always have the listed spells prepared.

**Oath of Glory Spells**

| Paladin Level | Spells |
| --- | --- |
| 3 | Guiding Bolt, Heroism |
| 5 | Enhance Ability, Magic Weapon |
| 9 | Haste, Protection from Energy |
| 13 | Compulsion, Freedom of Movement |
| 17 | Legend Lore, Yolande's Regal Presence |

### Level 3: Peerless Athlete

As a Bonus Action, you can expend one use of your Channel Divinity to augment your athleticism. For 1 hour, you have Advantage on Strength (Athletics) and Dexterity (Acrobatics) checks, and the distance of your Long and High Jumps increases by 10 feet (this extra distance costs movement as normal).

### Level 7: Aura of Alacrity

Your Speed increases by 10 feet.

In addition, whenever an ally enters your Aura of Protection for the first time on a turn or starts their turn there, the ally's Speed increases by 10 feet until the end of their next turn.

### Level 15: Glorious Defense

You can turn defense into a sudden strike. When you or another creature you can see within 10 feet of you is hit by an attack roll, you can take a Reaction to grant a bonus to the target's AC against that attack, potentially causing it to miss. The bonus equals your Charisma modifier (minimum of +1). If the attack misses, you can make one attack with a weapon against the attacker as part of this Reaction if the attacker is within your weapon's range.

You can use this feature a number of times equal to your Charisma modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.

### Level 20: Living Legend

You can empower yourself with the legends—whether true or exaggerated—of your great deeds. As a Bonus Action, you gain the benefits below for 10 minutes. Once you use this feature, you can't use it again until you finish a Long Rest. You can also restore your use of it by expending a level 5 spell slot (no action required).

**Charismatic.** You are blessed with an otherworldly presence and have Advantage on all Charisma checks.

**Saving Throw Reroll.** If you fail a saving throw, you can take a Reaction to reroll it. You must use this new roll.

**Unerring Strike.** Once on each of your turns when you make an attack roll with a weapon and miss, you can cause that attack to hit instead.

```vault-subclass
name: Oath of Glory
short_name: Glory
class_name: Paladin
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - guiding bolt|xphb
          - heroism|xphb
        "5":
          - enhance ability|xphb
          - magic weapon|xphb
        "9":
          - haste|xphb
          - protection from energy|xphb
        "13":
          - compulsion|xphb
          - freedom of movement|xphb
        "17":
          - legend lore|xphb
          - yolande's regal presence|xphb
  subclassFeatures:
    - Oath of Glory|Paladin|XPHB|Glory|XPHB|3
    - Aura of Alacrity|Paladin|XPHB|Glory|XPHB|7
    - Glorious Defense|Paladin|XPHB|Glory|XPHB|15
    - Living Legend|Paladin|XPHB|Glory|XPHB|20
features:
  - name: Inspiring Smite
    level: 3
    description: Immediately after you cast Divine Smite, you can expend one use of your Channel Divinity and distribute Temporary Hit Points to creatures of your choice within 30 feet of yourself, which can include you. The total number of Temporary Hit Points equals 2d8 plus your Paladin level, divided among the chosen creatures however you like.
  - name: Oath of Glory
    level: 3
    description: |-
      *Strive for the Heights of Heroism*

      Paladins who take the Oath of Glory believe they and their companions are destined to achieve glory through deeds of heroism. They train diligently and encourage their companions, so they're all ready when destiny calls.

      These paladins share the following tenets:

      - Endeavor to be known by your deeds.
      - Face hardships with courage.
      - Inspire others to strive for glory.

      *See Subclass Feature: **Oath of Glory Spells***

      *See Subclass Feature: **Inspiring Smite***

      *See Subclass Feature: **Peerless Athlete***
  - name: Oath of Glory Spells
    level: 3
    description: |-
      The magic of your oath ensures you always have certain spells ready; when you reach a Paladin level specified in the Oath of Glory Spells table, you thereafter always have the listed spells prepared.

      **Oath of Glory Spells**

      | Paladin Level | Spells |
      | --- | --- |
      | 3 | Guiding Bolt, Heroism |
      | 5 | Enhance Ability, Magic Weapon |
      | 9 | Haste, Protection from Energy |
      | 13 | Compulsion, Freedom of Movement |
      | 17 | Legend Lore, Yolande's Regal Presence |
  - name: Peerless Athlete
    level: 3
    description: As a Bonus Action, you can expend one use of your Channel Divinity to augment your athleticism. For 1 hour, you have Advantage on Strength (Athletics) and Dexterity (Acrobatics) checks, and the distance of your Long and High Jumps increases by 10 feet (this extra distance costs movement as normal).
  - name: Aura of Alacrity
    level: 7
    description: |-
      Your Speed increases by 10 feet.

      In addition, whenever an ally enters your Aura of Protection for the first time on a turn or starts their turn there, the ally's Speed increases by 10 feet until the end of their next turn.
  - name: Glorious Defense
    level: 15
    description: |-
      You can turn defense into a sudden strike. When you or another creature you can see within 10 feet of you is hit by an attack roll, you can take a Reaction to grant a bonus to the target's AC against that attack, potentially causing it to miss. The bonus equals your Charisma modifier (minimum of +1). If the attack misses, you can make one attack with a weapon against the attacker as part of this Reaction if the attacker is within your weapon's range.

      You can use this feature a number of times equal to your Charisma modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.
  - name: Living Legend
    level: 20
    description: |-
      You can empower yourself with the legends—whether true or exaggerated—of your great deeds. As a Bonus Action, you gain the benefits below for 10 minutes. Once you use this feature, you can't use it again until you finish a Long Rest. You can also restore your use of it by expending a level 5 spell slot (no action required).

      **Charismatic.** You are blessed with an otherworldly presence and have Advantage on all Charisma checks.

      **Saving Throw Reroll.** If you fail a saving throw, you can take a Reaction to reroll it. You must use this new roll.

      **Unerring Strike.** Once on each of your turns when you make an attack roll with a weapon and miss, you can cause that attack to hit instead.
```
