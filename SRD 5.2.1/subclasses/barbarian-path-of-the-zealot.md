---
title: Path of the Zealot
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
  - Path of the Zealot
  - "Barbarian: Path of the Zealot"
  - Path of the Zealot (Barbarian)
  - Path of the Zealot (2024)
  - Path of the Zealot 5.5e
export_hash: sha256-ca979c742307
---

# Path of the Zealot
*Subclass for [[barbarian|Barbarian]] (Barbarian Subclass) | Source: XPHB (5.5e)*

### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Path of the Zealot, Divine Fury, Warrior of the Gods |
| **6th** | Fanatical Focus |
| **10th** | Zealous Presence |
| **14th** | Rage of the Gods |

## Subclass Features

### Level 3: Path of the Zealot

*Rage in Ecstatic Union with a God*

Barbarians who walk the Path of the Zealot receive boons from a god or pantheon. These Barbarians experience their Rage as an ecstatic episode of divine union that infuses them with power. They are often allies to the priests and other followers of their god or pantheon.

*See Subclass Feature: **Divine Fury***

*See Subclass Feature: **Warrior of the Gods***

### Level 3: Divine Fury

You can channel divine power into your strikes. On each of your turns while your Rage is active, the first creature you hit with a weapon or an Unarmed Strike takes extra damage equal to 1d6 plus half your Barbarian level (round down). The extra damage is Necrotic or Radiant; you choose the type each time you deal the damage.

### Level 3: Warrior of the Gods

A divine entity helps ensure you can continue the fight. You have a pool of four d12s that you can spend to heal yourself. As a Bonus Action, you can expend dice from the pool, roll them, and regain a number of Hit Points equal to the roll's total.

Your pool regains all expended dice when you finish a Long Rest.

The pool's maximum number of dice increases by one when you reach Barbarian levels 6 (5 dice), 12 (6 dice), and 17 (7 dice).

### Level 6: Fanatical Focus

Once per active Rage, if you fail a saving throw, you can reroll it with a bonus equal to your Rage Damage bonus, and you must use the new roll.

### Level 10: Zealous Presence

As a Bonus Action, you unleash a battle cry infused with divine energy. Up to ten other creatures of your choice within 60 feet of you gain Advantage on attack rolls and saving throws until the start of your next turn.

Once you use this feature, you can't use it again until you finish a Long Rest unless you expend a use of your Rage (no action required) to restore your use of it.

### Level 14: Rage of the Gods

When you activate your Rage, you can assume the form of a divine warrior. This form lasts for 1 minute or until you drop to 0 Hit Points. Once you use this feature, you can't do so again until you finish a Long Rest.

While in this form, you gain the benefits below.

**Flight.** You have a Fly Speed equal to your Speed and can hover.

**Resistance.** You have Resistance to Necrotic, Psychic, and Radiant damage.

**Revivification.** When a creature within 30 feet of you would drop to 0 Hit Points, you can take a Reaction to expend a use of your Rage to instead change the target's Hit Points to a number equal to your Barbarian level.

```vault-subclass
name: Path of the Zealot
short_name: Zealot
class_name: Barbarian
class_source: XPHB
source: XPHB
data:
  subclassFeatures:
    - Path of the Zealot|Barbarian|XPHB|Zealot|XPHB|3
    - Fanatical Focus|Barbarian|XPHB|Zealot|XPHB|6
    - Zealous Presence|Barbarian|XPHB|Zealot|XPHB|10
    - Rage of the Gods|Barbarian|XPHB|Zealot|XPHB|14
features:
  - name: Path of the Zealot
    level: 3
    description: |-
      *Rage in Ecstatic Union with a God*

      Barbarians who walk the Path of the Zealot receive boons from a god or pantheon. These Barbarians experience their Rage as an ecstatic episode of divine union that infuses them with power. They are often allies to the priests and other followers of their god or pantheon.

      *See Subclass Feature: **Divine Fury***

      *See Subclass Feature: **Warrior of the Gods***
  - name: Divine Fury
    level: 3
    description: You can channel divine power into your strikes. On each of your turns while your Rage is active, the first creature you hit with a weapon or an Unarmed Strike takes extra damage equal to 1d6 plus half your Barbarian level (round down). The extra damage is Necrotic or Radiant; you choose the type each time you deal the damage.
  - name: Warrior of the Gods
    level: 3
    description: |-
      A divine entity helps ensure you can continue the fight. You have a pool of four d12s that you can spend to heal yourself. As a Bonus Action, you can expend dice from the pool, roll them, and regain a number of Hit Points equal to the roll's total.

      Your pool regains all expended dice when you finish a Long Rest.

      The pool's maximum number of dice increases by one when you reach Barbarian levels 6 (5 dice), 12 (6 dice), and 17 (7 dice).
  - name: Fanatical Focus
    level: 6
    description: Once per active Rage, if you fail a saving throw, you can reroll it with a bonus equal to your Rage Damage bonus, and you must use the new roll.
  - name: Zealous Presence
    level: 10
    description: |-
      As a Bonus Action, you unleash a battle cry infused with divine energy. Up to ten other creatures of your choice within 60 feet of you gain Advantage on attack rolls and saving throws until the start of your next turn.

      Once you use this feature, you can't use it again until you finish a Long Rest unless you expend a use of your Rage (no action required) to restore your use of it.
  - name: Rage of the Gods
    level: 14
    description: |-
      When you activate your Rage, you can assume the form of a divine warrior. This form lasts for 1 minute or until you drop to 0 Hit Points. Once you use this feature, you can't do so again until you finish a Long Rest.

      While in this form, you gain the benefits below.

      **Flight.** You have a Fly Speed equal to your Speed and can hover.

      **Resistance.** You have Resistance to Necrotic, Psychic, and Radiant damage.

      **Revivification.** When a creature within 30 feet of you would drop to 0 Hit Points, you can take a Reaction to expend a use of your Rage to instead change the target's Hit Points to a number equal to your Barbarian level.
```
