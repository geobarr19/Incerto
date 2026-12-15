---
statblock: true
tags:
  - npc
role:
race:
attitude: neutral
mood:
location:
faction:
status: alive
known: false
summary:
image: images/mosscat.png
cssclasses:
  - dnd
  - npc
  - attitude-neutral
atlas-template: monster-sheet-5e-2024-rules-ujdiwr
name: Moss kitten
creature_type: Fey (Plant)
hp: 10
hit_dice: 3d4 + 3
size: Tiny
type_tag: Plant
speed: 30
stats:
  - 2
  - 15
  - 12
  - 8
  - 14
  - 13
initiative: 2
ac: 13
armor_desc: Natural Armor
other_speeds: Climb 30ft.
cr: 1
skills: Stealth 5, Survival 4
damage_vulnerabilities: fire
damage_resistances: bludgeoning, piercing and slashing from non magical attacks that aren't silvered
senses: Darkvision 60ft.
passive_perception: 12
passive_stealth: 15
passive_insight: 12
traits:
  - name: Camouflage
    desc: The Moss Kitten has advantage on Stealth checks made to hide in terrain made of plants.
actions:
  - name: Ensnaring Claws
    range: 5ft.
    attack: "+5"
    damage: 1d4+3
    type: slashing
    desc: |-
      If the target is a creature the Moss Kitten can cause vines to grow from the wound, reducing the creatures speed by 10ft. for a minute or until it receives magical healing.
  - name: Verdant Blessing
    desc: |-
      As an action, the Moss Kitten can touch another creature and give it a minor boon of its choice from the list below until it finishes a long rest or the Moss Kitten is reduced to 0 hit points.

      Feywild Feet: the creature's speed is increased by 5ft.
      Forest Shroud: the creature's AC is increased by 1
      Wild Strength: the creature gains 1d4 temp HP and his Strength is increased by 1d4
trait_counters:
  - name: Verdant Blessing
    max: 1
    used: 0
spellcasting_ability: Wisdom
spell_save_dc: 12
spell_attack_bonus: 4
spells_cantrip:
  - name: Druidcraft
spells_l1:
  - name: Detect Poison & Desease
  - name: Entangle
slots:
  - name: 1st level
    max: 1
    used: 0
---
![[mosscat.png|portrait]]

## In play
A tiny fey cat that follows a PC who is kind to the woods. Its Verdant Blessing can help in the [[Cave of Seven]] fight. It may find herbs ([[Herb Atlas]]). Track Affinity in [[Campaign State]]. It flees fire.
