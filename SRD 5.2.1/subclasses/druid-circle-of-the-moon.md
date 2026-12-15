---
title: Circle of the Moon
class: Druid
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Druid Subclass
tags:
  - subclass
  - subclass/druid
  - 5-5e
  - xphb
aliases:
  - Circle of the Moon
  - "Druid: Circle of the Moon"
  - Circle of the Moon (Druid)
  - Circle of the Moon (2024)
  - Circle of the Moon 5.5e
export_hash: sha256-00425b8c4c74
---

# Circle of the Moon
*Subclass for [[druid|Druid]] (Druid Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | cure wounds, moonbeam, starry wisp |
| **5th** | conjure animals |
| **7th** | fount of moonlight |
| **9th** | mass cure wounds |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Circle Forms, Circle of the Moon, Circle of the Moon Spells |
| **6th** | Improved Circle Forms |
| **10th** | Moonlight Step |
| **14th** | Lunar Form |

## Subclass Features

### Level 3: Circle Forms

You can channel lunar magic when you assume a Wild Shape form, granting you the benefits below.

#### Challenge Rating

The maximum Challenge Rating for the form equals your Druid level divided by 3 (round down).

#### Armor Class

Until you leave the form, your AC equals 13 plus your Wisdom modifier if that total is higher than the Beast's AC.

#### Temporary Hit Points

You gain a number of Temporary Hit Points equal to three times your Druid level.

### Level 3: Circle of the Moon

*Adopt Animal Forms to Guard the Wilds*

Druids of the Circle of the Moon draw on lunar magic to transform themselves. Their order gathers under the moon to share news and perform rituals.

Changeable as the moon, a Druid of this circle might prowl as a great cat one night, soar over the treetops as an eagle the next day, and then crash through undergrowth as a bear to drive off a trespassing monster. The wild is in the Druid's blood.

*See Subclass Feature: **Circle of the Moon Spells***

*See Subclass Feature: **Circle Forms***

### Level 3: Circle of the Moon Spells

When you reach a Druid level specified in the Circle of the Moon Spells table, you thereafter always have the listed spells prepared.

In addition, you can cast the spells from this feature while you're in a Wild Shape form.

**Circle of the Moon Spells**

| Druid Level | Prepared Spells |
| --- | --- |
| 3 | Cure Wounds, Moonbeam, Starry Wisp |
| 5 | Conjure Animals |
| 7 | Fount of Moonlight |
| 9 | Mass Cure Wounds |

### Level 6: Improved Circle Forms

While in a Wild Shape form, you gain the following benefits.

#### Lunar Radiance

Each of your attacks in a Wild Shape form can deal its normal damage type or Radiant damage. You make this choice each time you hit with those attacks.

#### Increased Toughness

You can add your Wisdom modifier to your Constitution saving throws.

### Level 10: Moonlight Step

You magically transport yourself, reappearing amid a burst of moonlight. As a Bonus Action, you teleport up to 30 feet to an unoccupied space you can see, and you have Advantage on the next attack roll you make before the end of this turn.

You can use this feature a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest. You can also regain uses by expending a level 2+ spell slot for each use you want to restore (no action required).

### Level 14: Lunar Form

The power of the moon suffuses you, granting you the following benefits.

#### Improved Lunar Radiance

Once per turn, you can deal an extra 2d10 Radiant damage to a target you hit with a Wild Shape form's attack.

#### Shared Moonlight

Whenever you use Moonlight Step, you can also teleport one willing creature. That creature must be within 10 feet of you, and you teleport it to an unoccupied space you can see within 10 feet of your destination space.

```vault-subclass
name: Circle of the Moon
short_name: Moon
class_name: Druid
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - cure wounds|xphb
          - moonbeam|xphb
          - starry wisp|xphb
        "5":
          - conjure animals|xphb
        "7":
          - fount of moonlight|xphb
        "9":
          - mass cure wounds|xphb
  subclassFeatures:
    - Circle of the Moon|Druid|XPHB|Moon|XPHB|3
    - Improved Circle Forms|Druid|XPHB|Moon|XPHB|6
    - Moonlight Step|Druid|XPHB|Moon|XPHB|10
    - Lunar Form|Druid|XPHB|Moon|XPHB|14
features:
  - name: Circle Forms
    level: 3
    description: |-
      You can channel lunar magic when you assume a Wild Shape form, granting you the benefits below.

      #### Challenge Rating

      The maximum Challenge Rating for the form equals your Druid level divided by 3 (round down).

      #### Armor Class

      Until you leave the form, your AC equals 13 plus your Wisdom modifier if that total is higher than the Beast's AC.

      #### Temporary Hit Points

      You gain a number of Temporary Hit Points equal to three times your Druid level.
  - name: Circle of the Moon
    level: 3
    description: |-
      *Adopt Animal Forms to Guard the Wilds*

      Druids of the Circle of the Moon draw on lunar magic to transform themselves. Their order gathers under the moon to share news and perform rituals.

      Changeable as the moon, a Druid of this circle might prowl as a great cat one night, soar over the treetops as an eagle the next day, and then crash through undergrowth as a bear to drive off a trespassing monster. The wild is in the Druid's blood.

      *See Subclass Feature: **Circle of the Moon Spells***

      *See Subclass Feature: **Circle Forms***
  - name: Circle of the Moon Spells
    level: 3
    description: |-
      When you reach a Druid level specified in the Circle of the Moon Spells table, you thereafter always have the listed spells prepared.

      In addition, you can cast the spells from this feature while you're in a Wild Shape form.

      **Circle of the Moon Spells**

      | Druid Level | Prepared Spells |
      | --- | --- |
      | 3 | Cure Wounds, Moonbeam, Starry Wisp |
      | 5 | Conjure Animals |
      | 7 | Fount of Moonlight |
      | 9 | Mass Cure Wounds |
  - name: Improved Circle Forms
    level: 6
    description: |-
      While in a Wild Shape form, you gain the following benefits.

      #### Lunar Radiance

      Each of your attacks in a Wild Shape form can deal its normal damage type or Radiant damage. You make this choice each time you hit with those attacks.

      #### Increased Toughness

      You can add your Wisdom modifier to your Constitution saving throws.
  - name: Moonlight Step
    level: 10
    description: |-
      You magically transport yourself, reappearing amid a burst of moonlight. As a Bonus Action, you teleport up to 30 feet to an unoccupied space you can see, and you have Advantage on the next attack roll you make before the end of this turn.

      You can use this feature a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest. You can also regain uses by expending a level 2+ spell slot for each use you want to restore (no action required).
  - name: Lunar Form
    level: 14
    description: |-
      The power of the moon suffuses you, granting you the following benefits.

      #### Improved Lunar Radiance

      Once per turn, you can deal an extra 2d10 Radiant damage to a target you hit with a Wild Shape form's attack.

      #### Shared Moonlight

      Whenever you use Moonlight Step, you can also teleport one willing creature. That creature must be within 10 feet of you, and you teleport it to an unoccupied space you can see within 10 feet of your destination space.
```
