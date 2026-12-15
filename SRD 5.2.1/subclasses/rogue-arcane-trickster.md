---
title: Arcane Trickster
class: Rogue
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Rogue Subclass
tags:
  - subclass
  - subclass/rogue
  - 5-5e
  - xphb
aliases:
  - Arcane Trickster
  - "Rogue: Arcane Trickster"
  - Arcane Trickster (Rogue)
  - Arcane Trickster (2024)
  - Arcane Trickster 5.5e
export_hash: sha256-8dae704f7f7f
---

# Arcane Trickster
*Subclass for [[rogue|Rogue]] (Rogue Subclass) | Source: XPHB (5.5e)*

### 📜 Subclass Spells Known

| Character Level | Spells |
| :---: | :--- |
| **3rd** | mage hand |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Arcane Trickster, Mage Hand Legerdemain, Spellcasting |
| **9th** | Magical Ambush |
| **13th** | Versatile Trickster |
| **17th** | Spell Thief |

## Subclass Features

### Level 3: Arcane Trickster

*Enhance Stealth with Arcane Spells*

Some Rogues enhance their fine-honed skills of stealth and agility with spells, learning magical tricks to aid them in their trade. Some Arcane Tricksters use their talents as pickpockets and burglars, while others are pranksters.

*See Subclass Feature: **Spellcasting***

*See Subclass Feature: **Mage Hand Legerdemain***

### Level 3: Mage Hand Legerdemain

When you cast Mage Hand, you can cast it as a Bonus Action, and you can make the spectral hand [[Invisible]]. You can control the hand as a Bonus Action, and through it, you can make Dexterity (Sleight of Hand) checks.

### Level 3: Spellcasting

You have learned to cast spells. See chapter 7 for the rules on spellcasting. The information below details how you use those rules as an Arcane Trickster.

**Cantrips.** You know three cantrips: Mage Hand and two other cantrips of your choice from the Wizard spell list (see that class's section for its list). Mind Sliver and Minor Illusion are recommended.

Whenever you gain a Rogue level, you can replace one of your cantrips, except Mage Hand, with another Wizard cantrip of your choice.

When you reach Rogue level 10, you learn another Wizard cantrip of your choice.

**Spell Slots.** The Arcane Trickster Spellcasting table shows how many spell slots you have to cast your level 1+ spells. You regain all expended spell slots when you finish a Long Rest.

**Prepared Spells of 1st+ Level.** You prepare the list of level 1+ spells that are available for you to cast with this feature. To start, choose three level 1 Wizard spells. Charm Person, Disguise Self, and Fog Cloud are recommended.

The number of spells on your list increases as you gain Rogue levels, as shown in the Prepared Spells column of the Arcane Trickster Spellcasting table. Whenever that number increases, choose additional Wizard spells until the number of spells on your list matches the number in the Arcane Trickster Spellcasting table. The chosen spells must be of a level for which you have spell slots. For example, if you're a level 7 Rogue, your list of prepared spells can include five Wizard spells of level 1 or 2 in any combination.

**Changing Your Prepared Spells.** Whenever you gain a Rogue level, you can replace one spell on your list with another Wizard spell for which you have spell slots.

**Spellcasting Ability.** Intelligence is your spellcasting ability for your Wizard spells.

**Spellcasting Focus.** You can use an Arcane Focus as a Spellcasting Focus for your Wizard spells.

### Level 9: Magical Ambush

If you have the [[Invisible]] condition when you cast a spell on a creature, it has Disadvantage on any saving throw it makes against the spell on the same turn.

### Level 13: Versatile Trickster

You gain the ability to distract targets with your Mage Hand. When you use the Trip option of your Cunning Strike on a creature, you can also use that option on another creature within 5 feet of the spectral hand.

### Level 17: Spell Thief

You gain the ability to magically steal the knowledge of how to cast a spell from another spellcaster.

Immediately after a creature casts a spell that targets you or includes you in its area of effect, you can take a Reaction to force the creature to make an Intelligence saving throw. The DC equals your spell save DC. On a failed save, you negate the spell's effect against you, and you steal the knowledge of the spell if it is at least level 1 and of a level you can cast (it doesn't need to be a Wizard spell). For the next 8 hours, you have the spell prepared. The creature can't cast it until the 8 hours have passed.

Once you steal a spell with this feature, you can't use this feature again until you finish a Long Rest.

```vault-subclass
name: Arcane Trickster
short_name: Arcane Trickster
class_name: Rogue
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - known:
        "3":
          - mage hand|xphb#c
      expanded:
        "3":
          - all: level=0|class=Wizard
          - all: level=1|class=Wizard
        "7":
          - all: level=2|class=Wizard
        "13":
          - all: level=3|class=Wizard
        "19":
          - all: level=4|class=Wizard
  subclassFeatures:
    - Arcane Trickster|Rogue|XPHB|Arcane Trickster|XPHB|3
    - Magical Ambush|Rogue|XPHB|Arcane Trickster|XPHB|9
    - Versatile Trickster|Rogue|XPHB|Arcane Trickster|XPHB|13
    - Spell Thief|Rogue|XPHB|Arcane Trickster|XPHB|17
  subclassTableGroups:
    - subclasses:
        - name: Arcane Trickster
          source: XPHB
      colLabels:
        - "{@filter Prepared Spells|spells|subclass=Rogue: Arcane Trickster}"
      rows:
        - - 0
        - - 0
        - - 3
        - - 4
        - - 4
        - - 4
        - - 5
        - - 6
        - - 6
        - - 7
        - - 8
        - - 8
        - - 9
        - - 10
        - - 10
        - - 11
        - - 11
        - - 11
        - - 12
        - - 13
    - title: Spell Slots per Spell Level
      subclasses:
        - name: Arcane Trickster
          source: XPHB
      colLabels:
        - "{@filter 1|spells|level=1|subclass=Rogue: Arcane Trickster}"
        - "{@filter 2|spells|level=2|subclass=Rogue: Arcane Trickster}"
        - "{@filter 3|spells|level=3|subclass=Rogue: Arcane Trickster}"
        - "{@filter 4|spells|level=4|subclass=Rogue: Arcane Trickster}"
      rowsSpellProgression:
        - - 0
          - 0
          - 0
          - 0
        - - 0
          - 0
          - 0
          - 0
        - - 2
          - 0
          - 0
          - 0
        - - 3
          - 0
          - 0
          - 0
        - - 3
          - 0
          - 0
          - 0
        - - 3
          - 0
          - 0
          - 0
        - - 4
          - 2
          - 0
          - 0
        - - 4
          - 2
          - 0
          - 0
        - - 4
          - 2
          - 0
          - 0
        - - 4
          - 3
          - 0
          - 0
        - - 4
          - 3
          - 0
          - 0
        - - 4
          - 3
          - 0
          - 0
        - - 4
          - 3
          - 2
          - 0
        - - 4
          - 3
          - 2
          - 0
        - - 4
          - 3
          - 2
          - 0
        - - 4
          - 3
          - 3
          - 0
        - - 4
          - 3
          - 3
          - 0
        - - 4
          - 3
          - 3
          - 0
        - - 4
          - 3
          - 3
          - 1
        - - 4
          - 3
          - 3
          - 1
  casterProgression: 1/3
  spellcastingAbility: int
  spellList: Wizard
  cantripProgression:
    - 0
    - 0
    - 2
    - 2
    - 2
    - 2
    - 2
    - 2
    - 2
    - 3
    - 3
    - 3
    - 3
    - 3
    - 3
    - 3
    - 3
    - 3
    - 3
    - 3
  preparedSpellsProgression:
    - 0
    - 0
    - 3
    - 4
    - 4
    - 4
    - 5
    - 6
    - 6
    - 7
    - 8
    - 8
    - 9
    - 10
    - 10
    - 11
    - 11
    - 11
    - 12
    - 13
  preparedSpellsChange: level
features:
  - name: Arcane Trickster
    level: 3
    description: |-
      *Enhance Stealth with Arcane Spells*

      Some Rogues enhance their fine-honed skills of stealth and agility with spells, learning magical tricks to aid them in their trade. Some Arcane Tricksters use their talents as pickpockets and burglars, while others are pranksters.

      *See Subclass Feature: **Spellcasting***

      *See Subclass Feature: **Mage Hand Legerdemain***
  - name: Mage Hand Legerdemain
    level: 3
    description: When you cast Mage Hand, you can cast it as a Bonus Action, and you can make the spectral hand Invisible. You can control the hand as a Bonus Action, and through it, you can make Dexterity (Sleight of Hand) checks.
  - name: Spellcasting
    level: 3
    description: |-
      You have learned to cast spells. See chapter 7 for the rules on spellcasting. The information below details how you use those rules as an Arcane Trickster.

      **Cantrips.** You know three cantrips: Mage Hand and two other cantrips of your choice from the Wizard spell list (see that class's section for its list). Mind Sliver and Minor Illusion are recommended.

      Whenever you gain a Rogue level, you can replace one of your cantrips, except Mage Hand, with another Wizard cantrip of your choice.

      When you reach Rogue level 10, you learn another Wizard cantrip of your choice.

      **Spell Slots.** The Arcane Trickster Spellcasting table shows how many spell slots you have to cast your level 1+ spells. You regain all expended spell slots when you finish a Long Rest.

      **Prepared Spells of 1st+ Level.** You prepare the list of level 1+ spells that are available for you to cast with this feature. To start, choose three level 1 Wizard spells. Charm Person, Disguise Self, and Fog Cloud are recommended.

      The number of spells on your list increases as you gain Rogue levels, as shown in the Prepared Spells column of the Arcane Trickster Spellcasting table. Whenever that number increases, choose additional Wizard spells until the number of spells on your list matches the number in the Arcane Trickster Spellcasting table. The chosen spells must be of a level for which you have spell slots. For example, if you're a level 7 Rogue, your list of prepared spells can include five Wizard spells of level 1 or 2 in any combination.

      **Changing Your Prepared Spells.** Whenever you gain a Rogue level, you can replace one spell on your list with another Wizard spell for which you have spell slots.

      **Spellcasting Ability.** Intelligence is your spellcasting ability for your Wizard spells.

      **Spellcasting Focus.** You can use an Arcane Focus as a Spellcasting Focus for your Wizard spells.
  - name: Magical Ambush
    level: 9
    description: If you have the Invisible condition when you cast a spell on a creature, it has Disadvantage on any saving throw it makes against the spell on the same turn.
  - name: Versatile Trickster
    level: 13
    description: You gain the ability to distract targets with your Mage Hand. When you use the Trip option of your Cunning Strike on a creature, you can also use that option on another creature within 5 feet of the spectral hand.
  - name: Spell Thief
    level: 17
    description: |-
      You gain the ability to magically steal the knowledge of how to cast a spell from another spellcaster.

      Immediately after a creature casts a spell that targets you or includes you in its area of effect, you can take a Reaction to force the creature to make an Intelligence saving throw. The DC equals your spell save DC. On a failed save, you negate the spell's effect against you, and you steal the knowledge of the spell if it is at least level 1 and of a level you can cast (it doesn't need to be a Wizard spell). For the next 8 hours, you have the spell prepared. The creature can't cast it until the 8 hours have passed.

      Once you steal a spell with this feature, you can't use this feature again until you finish a Long Rest.
```
