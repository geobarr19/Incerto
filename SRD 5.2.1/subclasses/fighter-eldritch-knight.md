---
title: Eldritch Knight
class: Fighter
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Fighter Subclass
tags:
  - subclass
  - subclass/fighter
  - 5-5e
  - xphb
aliases:
  - Eldritch Knight
  - "Fighter: Eldritch Knight"
  - Eldritch Knight (Fighter)
  - Eldritch Knight (2024)
  - Eldritch Knight 5.5e
export_hash: sha256-6d3b8488e083
---

# Eldritch Knight
*Subclass for [[fighter|Fighter]] (Fighter Subclass) | Source: XPHB (5.5e)*

### 📜 Expanded Spell List (Eligible to Learn)

| Spell Level | Spells |
| :---: | :--- |
| **3rd Level** | [object Object], [object Object] |
| **7th Level** | [object Object] |
| **13th Level** | [object Object] |
| **19th Level** | [object Object] |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Eldritch Knight, Spellcasting, War Bond |
| **7th** | War Magic |
| **10th** | Eldritch Strike |
| **15th** | Arcane Charge |
| **18th** | Improved War Magic |

## Subclass Features

### Level 3: Eldritch Knight

*Support Combat Skills with Arcane Magic*

Eldritch Knights combine the martial mastery common to all Fighters with a careful study of magic. Their spells both complement and extend their combat skills, providing additional protection to shore up their armor and also allowing them to engage many foes at once with explosive magic.

*See Subclass Feature: **Spellcasting***

*See Subclass Feature: **War Bond***

### Level 3: Spellcasting

You have learned to cast spells. See chapter 7 for the rules on spellcasting. The information below details how you use those rules as an Eldritch Knight.

**Cantrips.** You know two cantrips of your choice from the Wizard spell list (see that class's section for its list). Ray of Frost and Shocking Grasp are recommended. Whenever you gain a Fighter level, you can replace one of these cantrips with another cantrip of your choice from the Wizard spell list.

When you reach Fighter level 10, you learn another Wizard cantrip of your choice.

#### Spell Slots

The Eldritch Knight Spellcasting table shows how many spell slots you have to cast your level 1+ spells. You regain all expended slots when you finish a Long Rest.

#### Prepared Spells of Level 1+

You prepare the list of level 1+ spells that are available for you to cast with this feature. To start, choose three level 1 spells from the Wizard spell list. Burning Hands, Jump, and Shield are recommended.

The number of spells on your list increases as you gain Fighter levels, as shown in the Prepared Spells column of the Eldritch Knight Spellcasting table. Whenever that number increases, choose additional spells from the Wizard spell list until the number of spells on your list matches the number on the table. The chosen spells must be of a level for which you have spell slots. For example, if you're a level 7 Fighter, your list of prepared spells can include five Wizard spells of levels 1 and 2 in any combination.

#### Changing your Prepared Spells

Whenever you gain a Fighter level, you can replace one spell on your list with another Wizard spell for which you have spell slots.

#### Spellcasting Ability

Intelligence is your spellcasting ability for your Wizard spells.

#### Spellcasting Focus

You can use an Arcane Focus as a Spellcasting Focus for your Wizard spells.

### Level 3: War Bond

You learn a ritual that creates a magical bond between yourself and one weapon. You perform the ritual over the course of 1 hour, which can be done during a Short Rest. The weapon must be within your reach throughout the ritual, at the conclusion of which you touch the weapon and forge the bond. The bond fails if another Fighter is bonded to the weapon or if the weapon is a magic item to which someone else is attuned.

Once you have bonded a weapon to yourself, you can't be disarmed of that weapon unless you have the [[Incapacitated]] condition. If it is on the same plane of existence, you can summon that weapon as a Bonus Action, causing it to teleport instantly to your hand.

You can have up to two bonded weapons, but you can summon only one at a time with a Bonus Action. If you attempt to bond with a third weapon, you must break the bond with one of the other two.

### Level 7: War Magic

When you take the Attack action on your turn, you can replace one of the attacks with a casting of one of your Wizard cantrips that has a casting time of an action.

### Level 10: Eldritch Strike

You learn how to make your weapon strikes undercut a creature's ability to withstand your spells. When you hit a creature with an attack using a weapon, that creature has Disadvantage on the next saving throw it makes against a spell you cast before the end of your next turn.

### Level 15: Arcane Charge

When you use your Action Surge, you can teleport up to 30 feet to an unoccupied space you can see. You can teleport before or after the additional action.

### Level 18: Improved War Magic

When you take the Attack action on your turn, you can replace two of the attacks with a casting of one of your level 1 or level 2 Wizard spells that has a casting time of an action.

```vault-subclass
name: Eldritch Knight
short_name: Eldritch Knight
class_name: Fighter
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - expanded:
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
    - Eldritch Knight|Fighter|XPHB|Eldritch Knight|XPHB|3
    - War Magic|Fighter|XPHB|Eldritch Knight|XPHB|7
    - Eldritch Strike|Fighter|XPHB|Eldritch Knight|XPHB|10
    - Arcane Charge|Fighter|XPHB|Eldritch Knight|XPHB|15
    - Improved War Magic|Fighter|XPHB|Eldritch Knight|XPHB|18
  subclassTableGroups:
    - subclasses:
        - name: Eldritch Knight
          source: XPHB
      colLabels:
        - "{@filter Spells Prepared|spells|subclass=Fighter: Eldritch Knight}"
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
        - name: Eldritch Knight
          source: XPHB
      colLabels:
        - "{@filter 1|spells|level=1|subclass=Fighter: Eldritch Knight}"
        - "{@filter 2|spells|level=2|subclass=Fighter: Eldritch Knight}"
        - "{@filter 3|spells|level=3|subclass=Fighter: Eldritch Knight}"
        - "{@filter 4|spells|level=4|subclass=Fighter: Eldritch Knight}"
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
  - name: Eldritch Knight
    level: 3
    description: |-
      *Support Combat Skills with Arcane Magic*

      Eldritch Knights combine the martial mastery common to all Fighters with a careful study of magic. Their spells both complement and extend their combat skills, providing additional protection to shore up their armor and also allowing them to engage many foes at once with explosive magic.

      *See Subclass Feature: **Spellcasting***

      *See Subclass Feature: **War Bond***
  - name: Spellcasting
    level: 3
    description: |-
      You have learned to cast spells. See chapter 7 for the rules on spellcasting. The information below details how you use those rules as an Eldritch Knight.

      **Cantrips.** You know two cantrips of your choice from the Wizard spell list (see that class's section for its list). Ray of Frost and Shocking Grasp are recommended. Whenever you gain a Fighter level, you can replace one of these cantrips with another cantrip of your choice from the Wizard spell list.

      When you reach Fighter level 10, you learn another Wizard cantrip of your choice.

      #### Spell Slots

      The Eldritch Knight Spellcasting table shows how many spell slots you have to cast your level 1+ spells. You regain all expended slots when you finish a Long Rest.

      #### Prepared Spells of Level 1+

      You prepare the list of level 1+ spells that are available for you to cast with this feature. To start, choose three level 1 spells from the Wizard spell list. Burning Hands, Jump, and Shield are recommended.

      The number of spells on your list increases as you gain Fighter levels, as shown in the Prepared Spells column of the Eldritch Knight Spellcasting table. Whenever that number increases, choose additional spells from the Wizard spell list until the number of spells on your list matches the number on the table. The chosen spells must be of a level for which you have spell slots. For example, if you're a level 7 Fighter, your list of prepared spells can include five Wizard spells of levels 1 and 2 in any combination.

      #### Changing your Prepared Spells

      Whenever you gain a Fighter level, you can replace one spell on your list with another Wizard spell for which you have spell slots.

      #### Spellcasting Ability

      Intelligence is your spellcasting ability for your Wizard spells.

      #### Spellcasting Focus

      You can use an Arcane Focus as a Spellcasting Focus for your Wizard spells.
  - name: War Bond
    level: 3
    description: |-
      You learn a ritual that creates a magical bond between yourself and one weapon. You perform the ritual over the course of 1 hour, which can be done during a Short Rest. The weapon must be within your reach throughout the ritual, at the conclusion of which you touch the weapon and forge the bond. The bond fails if another Fighter is bonded to the weapon or if the weapon is a magic item to which someone else is attuned.

      Once you have bonded a weapon to yourself, you can't be disarmed of that weapon unless you have the Incapacitated condition. If it is on the same plane of existence, you can summon that weapon as a Bonus Action, causing it to teleport instantly to your hand.

      You can have up to two bonded weapons, but you can summon only one at a time with a Bonus Action. If you attempt to bond with a third weapon, you must break the bond with one of the other two.
  - name: War Magic
    level: 7
    description: When you take the Attack action on your turn, you can replace one of the attacks with a casting of one of your Wizard cantrips that has a casting time of an action.
  - name: Eldritch Strike
    level: 10
    description: You learn how to make your weapon strikes undercut a creature's ability to withstand your spells. When you hit a creature with an attack using a weapon, that creature has Disadvantage on the next saving throw it makes against a spell you cast before the end of your next turn.
  - name: Arcane Charge
    level: 15
    description: When you use your Action Surge, you can teleport up to 30 feet to an unoccupied space you can see. You can teleport before or after the additional action.
  - name: Improved War Magic
    level: 18
    description: When you take the Attack action on your turn, you can replace two of the attacks with a casting of one of your level 1 or level 2 Wizard spells that has a casting time of an action.
```
