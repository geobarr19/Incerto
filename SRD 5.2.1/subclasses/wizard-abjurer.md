---
title: Abjurer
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
  - Abjurer
  - "Wizard: Abjurer"
  - Abjurer (Wizard)
  - Abjurer (2024)
  - Abjurer 5.5e
export_hash: sha256-70b0736fed18
---

# Abjurer
*Subclass for [[wizard|Wizard]] (Wizard Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **10th** | counterspell, dispel magic |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Abjurer, Abjuration Savant, Arcane Ward |
| **6th** | Projected Ward |
| **10th** | Spell Breaker |
| **14th** | Spell Resistance |

## Subclass Features

### Level 3: Abjurer

*Shield Companions and Banish Foes*

Your study of magic is focused on spells that block, banish, or protect—ending harmful effects, banishing evil influences, and protecting the weak. Abjurers are sought when baleful spirits require exorcism, when locations must be guarded against magical spying, and when portals to other planes of existence must be closed. Adventuring parties value Abjurers for the protection they provide against a variety of hostile magic and other attacks.

*See Subclass Feature: **Abjuration Savant***

*See Subclass Feature: **Arcane Ward***

### Level 3: Abjuration Savant

Choose two Wizard spells from the Abjuration school, each of which must be no higher than level 2, and add them to your spellbook for free.

In addition, whenever you gain access to a new level of spell slots in this class, you can add one Wizard spell from the Abjuration school to your spellbook for free. The chosen spell must be of a level for which you have spell slots.

### Level 3: Arcane Ward

You can weave magic around yourself for protection. When you cast an Abjuration spell with a spell slot, you can simultaneously use a strand of the spell's magic to create a magical ward on yourself that lasts until you finish a Long Rest. The ward has a Hit Point maximum equal to twice your Wizard level plus your Intelligence modifier. Whenever you take damage, the ward takes the damage instead, and if you have any Resistances or Vulnerabilities, apply them before reducing the ward's Hit Points. If the damage reduces the ward to 0 Hit Points, you take any remaining damage. While the ward has 0 Hit Points, it can't absorb damage, but its magic remains.

Whenever you cast an Abjuration spell with a spell slot, the ward regains a number of Hit Points equal to twice the level of the spell slot. Alternatively, as a Bonus Action, you can expend a spell slot, and the ward regains a number of Hit Points equal to twice the level of the spell slot expended.

Once you create the ward, you can't create it again until you finish a Long Rest.

### Level 6: Projected Ward

When a creature that you can see within 30 feet of yourself takes damage, you can take a Reaction to cause your Arcane Ward to absorb that damage. If this damage reduces the ward to 0 Hit Points, the warded creature takes any remaining damage. If that creature has any Resistances or Vulnerabilities, apply them before reducing the ward's Hit Points.

### Level 10: Spell Breaker

You always have the Counterspell and Dispel Magic spells prepared. In addition, you can cast Dispel Magic as a Bonus Action, and you can add your Proficiency Bonus to its ability check.

When you cast either spell with a spell slot, that slot isn't expended if the spell fails to stop a spell.

### Level 14: Spell Resistance

You have Advantage on saving throws against spells, and you have Resistance to the damage of spells.

```vault-subclass
name: Abjurer
short_name: Abjurer
class_name: Wizard
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "10":
          - counterspell|xphb
          - dispel magic|xphb
      known:
        "3":
          - choose: level=0;1;2|class=Wizard|school=A
          - choose: level=0;1;2|class=Wizard|school=A
        "5":
          - choose: level=0;1;2;3|class=Wizard|school=A
        "7":
          - choose: level=0;1;2;3;4|class=Wizard|school=A
        "9":
          - choose: level=0;1;2;3;4;5|class=Wizard|school=A
        "11":
          - choose: level=0;1;2;3;4;5;6|class=Wizard|school=A
        "13":
          - choose: level=0;1;2;3;4;5;6;7|class=Wizard|school=A
        "15":
          - choose: level=0;1;2;3;4;5;6;7;8|class=Wizard|school=A
        "17":
          - choose: level=0;1;2;3;4;5;6;7;8;9|class=Wizard|school=A
  subclassFeatures:
    - Abjurer|Wizard|XPHB|Abjurer|XPHB|3
    - Projected Ward|Wizard|XPHB|Abjurer|XPHB|6
    - Spell Breaker|Wizard|XPHB|Abjurer|XPHB|10
    - Spell Resistance|Wizard|XPHB|Abjurer|XPHB|14
features:
  - name: Abjurer
    level: 3
    description: |-
      *Shield Companions and Banish Foes*

      Your study of magic is focused on spells that block, banish, or protect—ending harmful effects, banishing evil influences, and protecting the weak. Abjurers are sought when baleful spirits require exorcism, when locations must be guarded against magical spying, and when portals to other planes of existence must be closed. Adventuring parties value Abjurers for the protection they provide against a variety of hostile magic and other attacks.

      *See Subclass Feature: **Abjuration Savant***

      *See Subclass Feature: **Arcane Ward***
  - name: Abjuration Savant
    level: 3
    description: |-
      Choose two Wizard spells from the Abjuration school, each of which must be no higher than level 2, and add them to your spellbook for free.

      In addition, whenever you gain access to a new level of spell slots in this class, you can add one Wizard spell from the Abjuration school to your spellbook for free. The chosen spell must be of a level for which you have spell slots.
  - name: Arcane Ward
    level: 3
    description: |-
      You can weave magic around yourself for protection. When you cast an Abjuration spell with a spell slot, you can simultaneously use a strand of the spell's magic to create a magical ward on yourself that lasts until you finish a Long Rest. The ward has a Hit Point maximum equal to twice your Wizard level plus your Intelligence modifier. Whenever you take damage, the ward takes the damage instead, and if you have any Resistances or Vulnerabilities, apply them before reducing the ward's Hit Points. If the damage reduces the ward to 0 Hit Points, you take any remaining damage. While the ward has 0 Hit Points, it can't absorb damage, but its magic remains.

      Whenever you cast an Abjuration spell with a spell slot, the ward regains a number of Hit Points equal to twice the level of the spell slot. Alternatively, as a Bonus Action, you can expend a spell slot, and the ward regains a number of Hit Points equal to twice the level of the spell slot expended.

      Once you create the ward, you can't create it again until you finish a Long Rest.
  - name: Projected Ward
    level: 6
    description: When a creature that you can see within 30 feet of yourself takes damage, you can take a Reaction to cause your Arcane Ward to absorb that damage. If this damage reduces the ward to 0 Hit Points, the warded creature takes any remaining damage. If that creature has any Resistances or Vulnerabilities, apply them before reducing the ward's Hit Points.
  - name: Spell Breaker
    level: 10
    description: |-
      You always have the Counterspell and Dispel Magic spells prepared. In addition, you can cast Dispel Magic as a Bonus Action, and you can add your Proficiency Bonus to its ability check.

      When you cast either spell with a spell slot, that slot isn't expended if the spell fails to stop a spell.
  - name: Spell Resistance
    level: 14
    description: You have Advantage on saving throws against spells, and you have Resistance to the damage of spells.
```
