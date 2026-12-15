---
statblock: true
atlas-template: monster-sheet-5e-2024-rules-ujdiwr
name: Alchemist
cr: "6"
hp: 91
hit_dice: 14d8 + 28
size: Medium
creature_type: Human
alignment: Lawful neutral
ac: 13
stats:
  - 10
  - 14
  - 15
  - 17
  - 17
  - 11
initiative: 2
speed: 30ft.
saves:
  - con: 5
  - int: 6
skills:
  - Arcana: 6
  - Medicine: 6
  - Nature: 6
  - Insight: 6
passive_perception: 13
gear: Leather armor
languages: Common, Sylvan, Druidic
traits:
  - name: Adaptive Eye
    desc: If a creature moves 10 feet or less on its turn, the alchemist has advantage on ranged weapon attacks against it.
  - desc: When the alchemist takes damage from a critical hit, one of its vials shatters, causing the alchemist to make one acid vial attack against itself.
    name: Brace of Vials
actions:
  - name: Multiattack
    desc: The alchemist can use Healing Potion if it is available. It then uses Acid Vial twice
  - name: Acid Vial
    range: 20/60ft.
    attack: "+5"
    damage: 3d6
    type: acid
    desc: |-
      Ranged Weapon Attack. 
      Hit or Miss: Each creature within 5 feet of the target, except for the initial target, must make a DC 14 Dexterity saving throw or take 10 (3d6) acid damage.
  - name: Dagger
    range: 5ft. or 20/60ft.
    attack: "+5"
    damage: 1d4 + 3
    type: piercing
    desc: Melee or Ranged Weapon Attack.
bonus_actions:
  - name: Potion (Recharge 5 or 6)
    desc: The alchemist uses one of the below magical potions, administering it to itself or to one willing creature within 5 feet of it that isn't a construct or undead. Once a potion is used, the alchemist can't use it again until it finishes a long rest.
  - name: Giant Growth
    desc: The creature gains 30 temporary hit points. While it has these hit points, its size increases by one category (Medium to Large, for example), and it has a +3 to all Strength-based attack rolls, ability checks, saving throws, and damage rolls. If a creature lacks the room to increase in size, it instead attains the maximum possible size for the area. Any unexpended temporary hit points are lost after 1 minute.
  - name: Panacea
    desc: The creature regains 30 hit points and is freed of any conditions causing it to be blinded, deafened, paralyzed, or poisoned.
  - name: Haste
    desc: The creature speeds up for 1 minute, gaining a +2 to AC, advantage on Dexterity saving throws, and the ability to take the Attack action as a bonus action (one weapon attack only). When the minute ends, the creature can't take actions on its next turn, as a wave of lethargy sweeps over it.
tags:
  - npc
role:
race: Human
attitude: friendly
mood: ally
location:
faction:
status: alive
known: false
summary:
image: images/Huva.png
cssclasses:
  - dnd
  - npc
  - accent-ally
  - attitude-friendly
---
![[Huva.png|portrait]]
An herbalist. An apothecary. A poisoner. An **alchemist** is all these and more, a dilettante of all things chemical. Skilled alchemists can create a variety of concoctions, ranging from helpful cures to deadly poisons. And though open combat might not be their forte, their vast array of resources makes them well-suited to the job. Stories are told of them melting entire undead hordes or saving doomed soldiers with well-timed healing potions.  
Alchemists tend to run businesses or manage laboratories. Potion sellers are common, using the funds from potions of healing to buy alchemical reagents; just as numerous are the underground, unscrupulous poison dealers. Some alchemists take on a more adventurous life, as the best ingredients are often hidden in mystical dungeons. But there also exist dark alchemists, scientists who test experimental mixtures on unwilling captives.

## In play
- **Voice:** brisk, dry, curious about everything that can be bottled. She sniffs people.
- **Hook:** she gives the party the Holy Elixir quest ([[Side Quests#The Holy Elixir]]) and teaches Hearth, Fey-touched and Aquatic herbs ([[Herb Atlas]]).
- **Secret:** she owes the Goddess for her shop ([[Mother of Viktal]]). She cannot brew the elixir openly. Each herb she teaches costs her.
- **Horror:** at Wanted +5 ([[Wanted mechanics]]) she vanishes without a word. At Tithe III the Goddess may call in her debt.
- **Chain:** Act I ([[Act I - The Welcome]]) to III ([[Act III - The Eyes]]).
