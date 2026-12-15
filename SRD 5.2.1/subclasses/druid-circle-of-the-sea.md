---
title: Circle of the Sea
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
  - Circle of the Sea
  - "Druid: Circle of the Sea"
  - Circle of the Sea (Druid)
  - Circle of the Sea (2024)
  - Circle of the Sea 5.5e
export_hash: sha256-3e04fae6bf5b
---

# Circle of the Sea
*Subclass for [[druid|Druid]] (Druid Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | fog cloud, gust of wind, ray of frost, shatter, thunderwave |
| **5th** | lightning bolt, water breathing |
| **7th** | control water, ice storm |
| **9th** | conjure elemental, hold monster |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Circle of the Sea, Circle of the Sea Spells, Wrath of the Sea |
| **6th** | Aquatic Affinity |
| **10th** | Stormborn |
| **14th** | Oceanic Gift |

## Subclass Features

### Level 3: Circle of the Sea

*Become One with Tides and Storms*

Druids of the Circle of the Sea draw on the tempestuous forces of oceans and storms. Some view themselves as embodiments of nature's wrath, seeking vengeance against those who despoil nature. Others seek mystical unity with nature by attuning themselves to the ebb and flow of the tides, following the rush of currents and waves and listening to the inscrutable whispers and roars of the winds.

*See Subclass Feature: **Circle of the Sea Spells***

*See Subclass Feature: **Wrath of the Sea***

### Level 3: Circle of the Sea Spells

When you reach a Druid level specified in the Circle of the Sea Spells table, you thereafter always have the listed spells prepared.

**Circle of the Sea Spells**

| Druid Level | Prepared Spells |
| --- | --- |
| 3 | Fog Cloud, Gust of Wind, Ray of Frost, Shatter, Thunderwave |
| 5 | Lightning Bolt, Water Breathing |
| 7 | Control Water, Ice Storm |
| 9 | Conjure Elemental, Hold Monster |

### Level 3: Wrath of the Sea

As a Bonus Action, you can expend a use of your Wild Shape to manifest a 5-foot Emanation that takes the form of ocean spray that surrounds you for 10 minutes. It ends early if you dismiss it (no action required), manifest it again, or have the [[Incapacitated]] condition.

When you manifest the Emanation and as a Bonus Action on your subsequent turns, you can choose another creature you can see in the Emanation. The target must succeed on a Constitution saving throw against your spell save DC or take Cold damage and, if the creature is Large or smaller, be pushed up to 15 feet away from you. To determine this damage, roll a number of d6s equal to your Wisdom modifier (minimum of one die).

### Level 6: Aquatic Affinity

The size of the Emanation created by your Wrath of the Sea increases to 10 feet.

In addition, you gain a Swim Speed equal to your Speed.

### Level 10: Stormborn

Your Wrath of the Sea confers two more benefits while active, as detailed below.

**Flight.** You gain a Fly Speed equal to your Speed.

**Resistance.** You have Resistance to Cold, Lightning, and Thunder damage.

### Level 14: Oceanic Gift

Instead of manifesting the Emanation of Wrath of the Sea around yourself, you can manifest it around one willing creature within 60 feet of yourself. That creature gains all the benefits of the Emanation and uses your spell save DC and Wisdom modifier for it.

In addition, you can manifest the Emanation around both the other creature and yourself if you expend two uses of your Wild Shape instead of one when manifesting it.

```vault-subclass
name: Circle of the Sea
short_name: Sea
class_name: Druid
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - fog cloud|xphb
          - gust of wind|xphb
          - ray of frost|xphb
          - shatter|xphb
          - thunderwave|xphb
        "5":
          - lightning bolt|xphb
          - water breathing|xphb
        "7":
          - control water|xphb
          - ice storm|xphb
        "9":
          - conjure elemental|xphb
          - hold monster|xphb
  subclassFeatures:
    - Circle of the Sea|Druid|XPHB|Sea|XPHB|3
    - Aquatic Affinity|Druid|XPHB|Sea|XPHB|6
    - Stormborn|Druid|XPHB|Sea|XPHB|10
    - Oceanic Gift|Druid|XPHB|Sea|XPHB|14
features:
  - name: Circle of the Sea
    level: 3
    description: |-
      *Become One with Tides and Storms*

      Druids of the Circle of the Sea draw on the tempestuous forces of oceans and storms. Some view themselves as embodiments of nature's wrath, seeking vengeance against those who despoil nature. Others seek mystical unity with nature by attuning themselves to the ebb and flow of the tides, following the rush of currents and waves and listening to the inscrutable whispers and roars of the winds.

      *See Subclass Feature: **Circle of the Sea Spells***

      *See Subclass Feature: **Wrath of the Sea***
  - name: Circle of the Sea Spells
    level: 3
    description: |-
      When you reach a Druid level specified in the Circle of the Sea Spells table, you thereafter always have the listed spells prepared.

      **Circle of the Sea Spells**

      | Druid Level | Prepared Spells |
      | --- | --- |
      | 3 | Fog Cloud, Gust of Wind, Ray of Frost, Shatter, Thunderwave |
      | 5 | Lightning Bolt, Water Breathing |
      | 7 | Control Water, Ice Storm |
      | 9 | Conjure Elemental, Hold Monster |
  - name: Wrath of the Sea
    level: 3
    description: |-
      As a Bonus Action, you can expend a use of your Wild Shape to manifest a 5-foot Emanation that takes the form of ocean spray that surrounds you for 10 minutes. It ends early if you dismiss it (no action required), manifest it again, or have the Incapacitated condition.

      When you manifest the Emanation and as a Bonus Action on your subsequent turns, you can choose another creature you can see in the Emanation. The target must succeed on a Constitution saving throw against your spell save DC or take Cold damage and, if the creature is Large or smaller, be pushed up to 15 feet away from you. To determine this damage, roll a number of d6s equal to your Wisdom modifier (minimum of one die).
  - name: Aquatic Affinity
    level: 6
    description: |-
      The size of the Emanation created by your Wrath of the Sea increases to 10 feet.

      In addition, you gain a Swim Speed equal to your Speed.
  - name: Stormborn
    level: 10
    description: |-
      Your Wrath of the Sea confers two more benefits while active, as detailed below.

      **Flight.** You gain a Fly Speed equal to your Speed.

      **Resistance.** You have Resistance to Cold, Lightning, and Thunder damage.
  - name: Oceanic Gift
    level: 14
    description: |-
      Instead of manifesting the Emanation of Wrath of the Sea around yourself, you can manifest it around one willing creature within 60 feet of yourself. That creature gains all the benefits of the Emanation and uses your spell save DC and Wisdom modifier for it.

      In addition, you can manifest the Emanation around both the other creature and yourself if you expend two uses of your Wild Shape instead of one when manifesting it.
```
