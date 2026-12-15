---
title: Diviner
class: Wizard
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Wizard Subclass
tags:
  - subclass
  - subclass/wizard
  - 5-5e
  - xphb
aliases:
  - Diviner
  - "Wizard: Diviner"
  - Diviner (Wizard)
  - Diviner (2024)
  - Diviner 5.5e
export_hash: sha256-945b35ca2840
---

# Diviner
*Subclass for [[wizard|Wizard]] (Wizard Subclass) | Source: XPHB (5.5e)*

### 📜 Subclass Spells Known

| Character Level | Spells |
| :---: | :--- |
| **3rd** | Choice (level=0;1;2|class=Wizard|school=D), Choice (level=0;1;2|class=Wizard|school=D) |
| **5th** | Choice (level=0;1;2;3|class=Wizard|school=D) |
| **7th** | Choice (level=0;1;2;3;4|class=Wizard|school=D) |
| **9th** | Choice (level=0;1;2;3;4;5|class=Wizard|school=D) |
| **11th** | Choice (level=0;1;2;3;4;5;6|class=Wizard|school=D) |
| **13th** | Choice (level=0;1;2;3;4;5;6;7|class=Wizard|school=D) |
| **15th** | Choice (level=0;1;2;3;4;5;6;7;8|class=Wizard|school=D) |
| **17th** | Choice (level=0;1;2;3;4;5;6;7;8;9|class=Wizard|school=D) |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Diviner, Divination Savant, Portent |
| **6th** | Expert Divination |
| **10th** | The Third Eye |
| **14th** | Greater Portent |

## Subclass Features

### Level 3: Diviner

*Learn the Secrets of the Multiverse*

The counsel of a Diviner is sought by those who want a clearer understanding of the past, present, and future. As a Diviner, you strive to part the veils of space, time, and consciousness. You work to master spells of discernment, remote viewing, supernatural knowledge, and foresight.

*See Subclass Feature: **Divination Savant***

*See Subclass Feature: **Portent***

### Level 3: Divination Savant

Choose two Wizard spells from the Divination school, each of which must be no higher than level 2, and add them to your spellbook for free.

In addition, whenever you gain access to a new level of spell slots in this class, you can add one Wizard spell from the Divination school to your spellbook for free. The chosen spell must be of a level for which you have spell slots.

### Level 3: Portent

Glimpses of the future begin to press on your awareness. Whenever you finish a Long Rest, roll two d20s and record the numbers rolled. You can replace any D20 Test made by you or a creature that you can see with one of these foretelling rolls. You must choose to do so before the roll, and you can replace a roll in this way only once per turn.

Each foretelling roll can be used only once. When you finish a Long Rest, you lose any unused foretelling rolls.

### Level 6: Expert Divination

Casting Divination spells comes so easily to you that it expends only a fraction of your spellcasting efforts. When you cast a Divination spell using a level 2+ spell slot, you regain one expended spell slot. The slot you regain must be of a level lower than the slot you expended and can't be higher than level 5.

### Level 10: The Third Eye

You can increase your powers of perception. As a Bonus Action, choose one of the following benefits, which lasts until you start a Short or Long Rest. You can't use this feature again until you finish a Short or Long Rest.

#### Darkvision

You gain Darkvision with a range of 120 feet.

#### Greater Comprehension

You can read any language.

#### See Invisibility

You can cast See Invisibility without expending a spell slot.

### Level 14: Greater Portent

The visions in your dreams intensify and paint a more accurate picture in your mind of what is to come. Roll three d20s for your Portent feature rather than two.

```vault-subclass
name: Diviner
short_name: Diviner
class_name: Wizard
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - innate:
        "10":
          - see invisibility|xphb
      known:
        "3":
          - choose: level=0;1;2|class=Wizard|school=D
          - choose: level=0;1;2|class=Wizard|school=D
        "5":
          - choose: level=0;1;2;3|class=Wizard|school=D
        "7":
          - choose: level=0;1;2;3;4|class=Wizard|school=D
        "9":
          - choose: level=0;1;2;3;4;5|class=Wizard|school=D
        "11":
          - choose: level=0;1;2;3;4;5;6|class=Wizard|school=D
        "13":
          - choose: level=0;1;2;3;4;5;6;7|class=Wizard|school=D
        "15":
          - choose: level=0;1;2;3;4;5;6;7;8|class=Wizard|school=D
        "17":
          - choose: level=0;1;2;3;4;5;6;7;8;9|class=Wizard|school=D
  subclassFeatures:
    - Diviner|Wizard|XPHB|Diviner|XPHB|3
    - Expert Divination|Wizard|XPHB|Diviner|XPHB|6
    - The Third Eye|Wizard|XPHB|Diviner|XPHB|10
    - Greater Portent|Wizard|XPHB|Diviner|XPHB|14
features:
  - name: Diviner
    level: 3
    description: |-
      *Learn the Secrets of the Multiverse*

      The counsel of a Diviner is sought by those who want a clearer understanding of the past, present, and future. As a Diviner, you strive to part the veils of space, time, and consciousness. You work to master spells of discernment, remote viewing, supernatural knowledge, and foresight.

      *See Subclass Feature: **Divination Savant***

      *See Subclass Feature: **Portent***
  - name: Divination Savant
    level: 3
    description: |-
      Choose two Wizard spells from the Divination school, each of which must be no higher than level 2, and add them to your spellbook for free.

      In addition, whenever you gain access to a new level of spell slots in this class, you can add one Wizard spell from the Divination school to your spellbook for free. The chosen spell must be of a level for which you have spell slots.
  - name: Portent
    level: 3
    description: |-
      Glimpses of the future begin to press on your awareness. Whenever you finish a Long Rest, roll two d20s and record the numbers rolled. You can replace any D20 Test made by you or a creature that you can see with one of these foretelling rolls. You must choose to do so before the roll, and you can replace a roll in this way only once per turn.

      Each foretelling roll can be used only once. When you finish a Long Rest, you lose any unused foretelling rolls.
  - name: Expert Divination
    level: 6
    description: Casting Divination spells comes so easily to you that it expends only a fraction of your spellcasting efforts. When you cast a Divination spell using a level 2+ spell slot, you regain one expended spell slot. The slot you regain must be of a level lower than the slot you expended and can't be higher than level 5.
  - name: The Third Eye
    level: 10
    description: |-
      You can increase your powers of perception. As a Bonus Action, choose one of the following benefits, which lasts until you start a Short or Long Rest. You can't use this feature again until you finish a Short or Long Rest.

      #### Darkvision

      You gain Darkvision with a range of 120 feet.

      #### Greater Comprehension

      You can read any language.

      #### See Invisibility

      You can cast See Invisibility without expending a spell slot.
  - name: Greater Portent
    level: 14
    description: The visions in your dreams intensify and paint a more accurate picture in your mind of what is to come. Roll three d20s for your Portent feature rather than two.
```
