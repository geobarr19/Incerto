---
title: Path of the Wild Heart
class: Barbarian
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Barbarian Subclass
tags:
  - subclass
  - subclass/barbarian
  - 5-5e
  - xphb
aliases:
  - Path of the Wild Heart
  - "Barbarian: Path of the Wild Heart"
  - Path of the Wild Heart (Barbarian)
  - Path of the Wild Heart (2024)
  - Path of the Wild Heart 5.5e
export_hash: sha256-3fb342e1b58a
---

# Path of the Wild Heart
*Subclass for [[barbarian|Barbarian]] (Barbarian Subclass) | Source: XPHB (5.5e)*

### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Path of the Wild Heart, Animal Speaker, Rage of the Wilds |
| **6th** | Aspect of the Wilds |
| **10th** | Nature Speaker |
| **14th** | Power of the Wilds |

## Subclass Features

### Level 3: Path of the Wild Heart

*Walk in Community with the Animal World*

Barbarians who follow the Path of the Wild Heart view themselves as kin to animals. These Barbarians learn magical means to communicate with animals, and their Rage heightens their connection to animals as it fills them with supernatural might.

*See Subclass Feature: **Animal Speaker***

*See Subclass Feature: **Rage of the Wilds***

### Level 3: Animal Speaker

You can cast the Beast Sense and Speak with Animals spells but only as Rituals. Wisdom is your spellcasting ability for them.

### Level 3: Rage of the Wilds

Your Rage taps into the primal power of animals. Whenever you activate your Rage, you gain one of the following options of your choice.

**Bear.** While your Rage is active, you have Resistance to every damage type except Force, Necrotic, Psychic, and Radiant.

**Eagle.** When you activate your Rage, you can take the Disengage and Dash actions as part of that Bonus Action. While your Rage is active, you can take a Bonus Action to take both of those actions.

**Wolf.** While your Rage is active, your allies have Advantage on attack rolls against any enemy of yours within 5 feet of you.

### Level 6: Aspect of the Wilds

You gain one of the following options of your choice. Whenever you finish a Long Rest, you can change your choice.

**Owl.** You have Darkvision with a range of 60 feet. If you already have Darkvision, its range increases by 60 feet.

**Panther.** You have a Climb Speed equal to your Speed.

**Salmon.** You have a Swim Speed equal to your Speed.

### Level 10: Nature Speaker

You can cast the Commune with Nature spell but only as a Ritual. Wisdom is your spellcasting ability for it.

### Level 14: Power of the Wilds

Whenever you activate your Rage, you gain one of the following options of your choice.

**Falcon.** While your Rage is active, you have a Fly Speed equal to your Speed if you aren't wearing any armor.

**Lion.** While your Rage is active, any of your enemies within 5 feet of you have Disadvantage on attack rolls against targets other than you or another Barbarian who has this option active.

**Ram.** While your Rage is active, you can cause a Large or smaller creature to have the [[Prone]] condition when you hit it with a melee attack.

```vault-subclass
name: Path of the Wild Heart
short_name: Wild Heart
class_name: Barbarian
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - innate:
        "3":
          ritual:
            - beast sense|xphb
            - speak with animals|xphb
        "10":
          ritual:
            - commune with nature|xphb
  subclassFeatures:
    - Path of the Wild Heart|Barbarian|XPHB|Wild Heart|XPHB|3
    - Aspect of the Wilds|Barbarian|XPHB|Wild Heart|XPHB|6
    - Nature Speaker|Barbarian|XPHB|Wild Heart|XPHB|10
    - Power of the Wilds|Barbarian|XPHB|Wild Heart|XPHB|14
features:
  - name: Path of the Wild Heart
    level: 3
    description: |-
      *Walk in Community with the Animal World*

      Barbarians who follow the Path of the Wild Heart view themselves as kin to animals. These Barbarians learn magical means to communicate with animals, and their Rage heightens their connection to animals as it fills them with supernatural might.

      *See Subclass Feature: **Animal Speaker***

      *See Subclass Feature: **Rage of the Wilds***
  - name: Animal Speaker
    level: 3
    description: You can cast the Beast Sense and Speak with Animals spells but only as Rituals. Wisdom is your spellcasting ability for them.
  - name: Rage of the Wilds
    level: 3
    description: |-
      Your Rage taps into the primal power of animals. Whenever you activate your Rage, you gain one of the following options of your choice.

      **Bear.** While your Rage is active, you have Resistance to every damage type except Force, Necrotic, Psychic, and Radiant.

      **Eagle.** When you activate your Rage, you can take the Disengage and Dash actions as part of that Bonus Action. While your Rage is active, you can take a Bonus Action to take both of those actions.

      **Wolf.** While your Rage is active, your allies have Advantage on attack rolls against any enemy of yours within 5 feet of you.
  - name: Aspect of the Wilds
    level: 6
    description: |-
      You gain one of the following options of your choice. Whenever you finish a Long Rest, you can change your choice.

      **Owl.** You have Darkvision with a range of 60 feet. If you already have Darkvision, its range increases by 60 feet.

      **Panther.** You have a Climb Speed equal to your Speed.

      **Salmon.** You have a Swim Speed equal to your Speed.
    choices:
      type: feature_option
  - name: Owl
    level: 6
    description: You have Darkvision with a range of 60 feet. If you already have Darkvision, its range increases by 60 feet.
    data:
      optionOf: Aspect of the Wilds
  - name: Panther
    level: 6
    description: You have a Climb Speed equal to your Speed.
    data:
      optionOf: Aspect of the Wilds
  - name: Salmon
    level: 6
    description: You have a Swim Speed equal to your Speed.
    data:
      optionOf: Aspect of the Wilds
  - name: Nature Speaker
    level: 10
    description: You can cast the Commune with Nature spell but only as a Ritual. Wisdom is your spellcasting ability for it.
  - name: Power of the Wilds
    level: 14
    description: |-
      Whenever you activate your Rage, you gain one of the following options of your choice.

      **Falcon.** While your Rage is active, you have a Fly Speed equal to your Speed if you aren't wearing any armor.

      **Lion.** While your Rage is active, any of your enemies within 5 feet of you have Disadvantage on attack rolls against targets other than you or another Barbarian who has this option active.

      **Ram.** While your Rage is active, you can cause a Large or smaller creature to have the Prone condition when you hit it with a melee attack.
```
