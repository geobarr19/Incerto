---
title: Illusionist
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
  - Illusionist
  - "Wizard: Illusionist"
  - Illusionist (Wizard)
  - Illusionist (2024)
  - Illusionist 5.5e
export_hash: sha256-c4fb82b1a51d
---

# Illusionist
*Subclass for [[wizard|Wizard]] (Wizard Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **6th** | summon beast, summon fey |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Illusionist, Illusion Savant, Improved Illusions |
| **6th** | Phantasmal Creatures |
| **10th** | Illusory Self |
| **14th** | Illusory Reality |

## Subclass Features

### Level 3: Illusionist

*Weave Subtle Spells of Deception*

You specialize in magic that dazzles the senses and tricks the mind, and the illusions you craft make the impossible seem real.

*See Subclass Feature: **Illusion Savant***

*See Subclass Feature: **Improved Illusions***

### Level 3: Illusion Savant

Choose two Wizard spells from the Illusion school, each of which must be no higher than level 2, and add them to your spellbook for free.

In addition, whenever you gain access to a new level of spell slots in this class, you can add one Wizard spell from the Illusion school to your spellbook for free. The chosen spell must be of a level for which you have spell slots.

### Level 3: Improved Illusions

You can cast Illusion spells without providing Verbal components, and if an Illusion spell you cast has a range of 10+ feet, the range increases by 60 feet.

You also know the Minor Illusion cantrip. If you already know it, you learn a different Wizard cantrip of your choice. The cantrip doesn't count against your number of cantrips known. You can create both a sound and an image with a single casting of Minor Illusion, and you can cast it as a Bonus Action.

### Level 6: Phantasmal Creatures

You always have the Summon Beast and Summon Fey spells prepared. Whenever you cast either spell, you can change its school to Illusion, which causes the summoned creature to appear spectral. You can cast the Illusion version of each spell without expending a spell slot, but casting it without a slot halves the creature's Hit Points. Once you cast either spell without a spell slot, you must finish a Long Rest before you can cast the spell in that way again.

### Level 10: Illusory Self

When a creature hits you with an attack roll, you can take a Reaction to interpose an illusory duplicate of yourself between the attacker and yourself. The attack automatically misses you, then the illusion dissipates.

Once you use this feature, you can't use it again until you finish a Short or Long Rest. You can also restore your use of it by expending a level 2+ spell slot (no action required).

### Level 14: Illusory Reality

You have learned to weave shadow magic into your illusions to give them a semi-reality. When you cast an Illusion spell with a spell slot, you can choose one inanimate, nonmagical object that is part of the illusion and make that object real. You can do this on your turn as a Bonus Action while the spell is ongoing. The object remains real for 1 minute, during which it can't deal damage or give any conditions. For example, you can create an illusion of a bridge over a chasm and then make it real and cross it.

```vault-subclass
name: Illusionist
short_name: Illusionist
class_name: Wizard
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - known:
        "3":
          - minor illusion|xphb#c
          - choose: level=0;1;2|class=Wizard|school=I
          - choose: level=0;1;2|class=Wizard|school=I
        "5":
          - choose: level=0;1;2;3|class=Wizard|school=I
        "7":
          - choose: level=0;1;2;3;4|class=Wizard|school=I
        "9":
          - choose: level=0;1;2;3;4;5|class=Wizard|school=I
        "11":
          - choose: level=0;1;2;3;4;5;6|class=Wizard|school=I
        "13":
          - choose: level=0;1;2;3;4;5;6;7|class=Wizard|school=I
        "15":
          - choose: level=0;1;2;3;4;5;6;7;8|class=Wizard|school=I
        "17":
          - choose: level=0;1;2;3;4;5;6;7;8;9|class=Wizard|school=I
      prepared:
        "6":
          - summon beast|xphb
          - summon fey|xphb
  subclassFeatures:
    - Illusionist|Wizard|XPHB|Illusionist|XPHB|3
    - Phantasmal Creatures|Wizard|XPHB|Illusionist|XPHB|6
    - Illusory Self|Wizard|XPHB|Illusionist|XPHB|10
    - Illusory Reality|Wizard|XPHB|Illusionist|XPHB|14
features:
  - name: Illusionist
    level: 3
    description: |-
      *Weave Subtle Spells of Deception*

      You specialize in magic that dazzles the senses and tricks the mind, and the illusions you craft make the impossible seem real.

      *See Subclass Feature: **Illusion Savant***

      *See Subclass Feature: **Improved Illusions***
  - name: Illusion Savant
    level: 3
    description: |-
      Choose two Wizard spells from the Illusion school, each of which must be no higher than level 2, and add them to your spellbook for free.

      In addition, whenever you gain access to a new level of spell slots in this class, you can add one Wizard spell from the Illusion school to your spellbook for free. The chosen spell must be of a level for which you have spell slots.
  - name: Improved Illusions
    level: 3
    description: |-
      You can cast Illusion spells without providing Verbal components, and if an Illusion spell you cast has a range of 10+ feet, the range increases by 60 feet.

      You also know the Minor Illusion cantrip. If you already know it, you learn a different Wizard cantrip of your choice. The cantrip doesn't count against your number of cantrips known. You can create both a sound and an image with a single casting of Minor Illusion, and you can cast it as a Bonus Action.
  - name: Phantasmal Creatures
    level: 6
    description: You always have the Summon Beast and Summon Fey spells prepared. Whenever you cast either spell, you can change its school to Illusion, which causes the summoned creature to appear spectral. You can cast the Illusion version of each spell without expending a spell slot, but casting it without a slot halves the creature's Hit Points. Once you cast either spell without a spell slot, you must finish a Long Rest before you can cast the spell in that way again.
  - name: Illusory Self
    level: 10
    description: |-
      When a creature hits you with an attack roll, you can take a Reaction to interpose an illusory duplicate of yourself between the attacker and yourself. The attack automatically misses you, then the illusion dissipates.

      Once you use this feature, you can't use it again until you finish a Short or Long Rest. You can also restore your use of it by expending a level 2+ spell slot (no action required).
  - name: Illusory Reality
    level: 14
    description: You have learned to weave shadow magic into your illusions to give them a semi-reality. When you cast an Illusion spell with a spell slot, you can choose one inanimate, nonmagical object that is part of the illusion and make that object real. You can do this on your turn as a Bonus Action while the spell is ongoing. The object remains real for 1 minute, during which it can't deal damage or give any conditions. For example, you can create an illusion of a bridge over a chasm and then make it real and cross it.
```
