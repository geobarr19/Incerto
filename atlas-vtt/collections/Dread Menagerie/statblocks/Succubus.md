---
statblock: true
atlas-template: dread-menagerie-139fba
name: Succubus
image: atlas-vtt/collections/Dread Menagerie/tokens/succubus.webp
classification: Medium Fiend, Neutral Evil
size: Medium
type: Fiend
source: SRD 5.2.1, PDF page 331
source_sha256: 534b5b2f6b13a140d82a7c72dc33d2e086a2ef82efb713821ba910710855f233
stats:
- 8
- 17
- 13
- 15
- 12
- 20
modifiers:
  strength: -1
  dexterity: 3
  constitution: 1
  intelligence: 2
  wisdom: 1
  charisma: 5
saves:
  strength: -1
  dexterity: 3
  constitution: 1
  intelligence: 2
  wisdom: 1
  charisma: 5
speed: 30 ft., Fly 60 ft.
skills: Deception +9, Insight +5, Perception +5, Persuasion +9, Stealth +7
resistances: Cold, Fire, Poison, Psychic
senses: Darkvision 60 ft.; Passive Perception 15
languages: Abyssal, Common, Infernal; telepathy 60 ft.
challenge: 4 (XP 1,100; PB +2)
ac: 15
hp: 71
hit_dice: 13d8 + 13
initiative: 3
initiative_score: 13
cr: '4'
traits:
- name: Incubus Form
  desc: When the succubus finishes a Long Rest, it can shape-shift into an Incubus, using that stat block instead
    of this one.
actions:
- name: Multiattack
  desc: The succubus makes one Fiendish Touch attack and uses Charm or Draining Kiss.
- name: Fiendish Touch
  desc: 'Melee Attack Roll: +7, reach 5 ft. Hit: 16 (2d10 + 5) Psychic damage.'
- name: Charm
  desc: The succubus casts Dominate Person (level 8 version), requiring no spell components and using Charisma as
    the spellcasting ability (spell save DC 15).
- name: Draining Kiss
  desc: 'Constitution Saving Throw: DC 15, one creature Charmed by the succubus within 5 feet. Failure: 13 (3d8)
    Psychic damage. Success: Half damage. Failure or Success: The target’s Hit Point maximum decreases by an amount
    equal to the damage taken.'
bonus_actions:
- name: Shape-Shift
  desc: The succubus shape-shifts into a Medium or Small Humanoid, or it returns to its true form. Its game statistics
    are the same in each form, except its Fly Speed is available only in its true form. Any equipment it is wearing
    or carrying isn’t transformed.
---

```atlas-statblock
```
