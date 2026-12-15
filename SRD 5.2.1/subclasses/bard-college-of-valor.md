---
title: College of Valor
class: Bard
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Bard Subclass
tags:
  - subclass
  - subclass/bard
  - 5-5e
  - xphb
aliases:
  - College of Valor
  - "Bard: College of Valor"
  - College of Valor (Bard)
  - College of Valor (2024)
  - College of Valor 5.5e
export_hash: sha256-4933b3f41b6e
---

# College of Valor
*Subclass for [[bard|Bard]] (Bard Subclass) | Source: XPHB (5.5e)*

### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | College of Valor, Combat Inspiration, Martial Training |
| **6th** | Extra Attack |
| **14th** | Battle Magic |

## Subclass Features

### Level 3: College of Valor

*Sing the Deeds of Ancient Heroes*

Bards of the College of Valor are daring storytellers whose tales preserve the memory of the great heroes of the past. These Bards sing the deeds of the mighty in vaulted halls or to crowds gathered around great bonfires. They travel to witness great events firsthand and to ensure that the memory of these events doesn't pass away. With their songs, they inspire new generations to reach the same heights of accomplishment as the heroes of old.

*See Subclass Feature: **Combat Inspiration***

*See Subclass Feature: **Martial Training***

### Level 3: Combat Inspiration

You can use your wit to turn the tide of battle. A creature that has a Bardic Inspiration die from you can use it for one of the following effects.

**Defense.** When the creature is hit by an attack roll, that creature can use its Reaction to roll the Bardic Inspiration die and add the number rolled to its AC against that attack, potentially causing the attack to miss.

**Offense.** Immediately after the creature hits a target with an attack roll, the creature can roll the Bardic Inspiration die and add the number rolled to the attack's damage against the target.

### Level 3: Martial Training

You gain proficiency with Martial weapons and training with Medium armor and Shields.

In addition, you can use a Simple or Martial weapon as a Spellcasting Focus to cast spells from your Bard spell list.

### Level 6: Extra Attack

You can attack twice instead of once whenever you take the Attack action on your turn.

In addition, you can cast one of your cantrips that has a casting time of an action in place of one of those attacks.

### Level 14: Battle Magic

After you cast a spell that has a casting time of an action, you can make one attack with a weapon as a Bonus Action.

```vault-subclass
name: College of Valor
short_name: Valor
class_name: Bard
class_source: XPHB
source: XPHB
data:
  subclassFeatures:
    - College of Valor|Bard|XPHB|Valor|XPHB|3
    - Extra Attack|Bard|XPHB|Valor|XPHB|6
    - Battle Magic|Bard|XPHB|Valor|XPHB|14
features:
  - name: College of Valor
    level: 3
    description: |-
      *Sing the Deeds of Ancient Heroes*

      Bards of the College of Valor are daring storytellers whose tales preserve the memory of the great heroes of the past. These Bards sing the deeds of the mighty in vaulted halls or to crowds gathered around great bonfires. They travel to witness great events firsthand and to ensure that the memory of these events doesn't pass away. With their songs, they inspire new generations to reach the same heights of accomplishment as the heroes of old.

      *See Subclass Feature: **Combat Inspiration***

      *See Subclass Feature: **Martial Training***
  - name: Combat Inspiration
    level: 3
    description: |-
      You can use your wit to turn the tide of battle. A creature that has a Bardic Inspiration die from you can use it for one of the following effects.

      **Defense.** When the creature is hit by an attack roll, that creature can use its Reaction to roll the Bardic Inspiration die and add the number rolled to its AC against that attack, potentially causing the attack to miss.

      **Offense.** Immediately after the creature hits a target with an attack roll, the creature can roll the Bardic Inspiration die and add the number rolled to the attack's damage against the target.
  - name: Martial Training
    level: 3
    description: |-
      You gain proficiency with Martial weapons and training with Medium armor and Shields.

      In addition, you can use a Simple or Martial weapon as a Spellcasting Focus to cast spells from your Bard spell list.
    data:
      effects:
        - type: weapon_proficiency
          category: martial
        - type: armor_training
          category: medium
        - type: armor_training
          category: shield
  - name: Extra Attack
    level: 6
    description: |-
      You can attack twice instead of once whenever you take the Attack action on your turn.

      In addition, you can cast one of your cantrips that has a casting time of an action in place of one of those attacks.
  - name: Battle Magic
    level: 14
    description: After you cast a spell that has a casting time of an action, you can make one attack with a weapon as a Bonus Action.
```
