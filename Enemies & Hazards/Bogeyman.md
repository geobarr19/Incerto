---
statblock: true
name: Bogeyman
size: Medium
type: fey
alignment: chaotic evil
ac: 15
ac_class: natural armor
hp: 169
image:
  - [[Boogeyman.png]]
hit_dice: 22d8 + 44
speed: 35 ft., Climb 30ft.
stats:
  - 15
  - 18
  - 16
  - 7
  - 13
  - 17
saves:
  - Dex: 7
  - Wis: 4
  - Cha: 6
skills:
  - Stealth: 10
  - Perception: 4
damage_resistances: Phychic
senses: Darkvision 120ft.
languages: understands Common and Sylvan but rarely speaks
cr: "6"
traits:
  - name: Legendary Resistance
    desc: |-
      If the Bogeyman fails a saving throw, it can choose to succeed instead.
    uses: 1 / Day
  - name: Creature in the Dark
    desc: |-
     The first time on each of the Boogeyman's turns that it hits a creature in Darkness, the attack deals an extra 7 (2d6) Psychic damage. While in Darkness, the Boogeyman has Advantage on Dexterity (Stealth) checks.
  - name: Afraid of the Light
    desc: While in Bright Light, the Boogeyman can't use Shadow Step, and Creature in the Dark can't deal its extra damage.
actions:
  - name: Multiattack
    desc: "The Boogeyman makes two Long Claw attacks."
  - name: Long Claw
    range: 10 ft.
    attack: "+7"
    damage: 1d10 + 4
    type: Slashing
  - name: Grab From The Dark
    desc: "One creature the Boogeyman can see within 30ft. must make a DC 14 Strength saving throw. On a failed save, the creature takes 7 (2d6) Psychic damage and is pulled up to 15 ft. toward an area of Darkness chosen by the Boogeyman. On a successful save, the creature isn't affected."
    range: 30 ft.
    damage: 2d6
    type: Psychic
    save: DC 14 STR
bonus_actions:
  - name: Shadow Step
    desc: While in Darkness, the Boogeyman teleports up to 40 ft. to an unoccupied space it can see in Darkness.
reactions:
  - name: Alone in the Dark
    desc: When a creature the Boogeyman can see ends its turn in Darkness with no ally within 15ft. of it, the Boogeyman teleports to an unoccupied space within 5ft. of the creature. The destination must also be in Darkness.
legendary_actions:
  - name: Creep
    desc: The Boogeyman moves up to half its Speed without provoking Opportunity Attacks
  - name: Long Claw
    desc: The Boogeyman makes one Long Claw attack
  - name: Reach From The Dark
    cost: 2 Actions
    desc: The Boogeyman uses Grab From The Dark
atlas-template: monster-sheet-5e-2024-rules-ujdiwr
cssclasses:
  - dnd
  - monster
  - threat-boss
  - fey
creature_type: Fey
initiative: 4
condition_immunities: Frigntened
legendary_resistance:
  - name: Legendary resistance
    max: 1
    used: 0
  - name: Legendary actions
    max: 2
    used: 0
---
