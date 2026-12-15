---
statblock: true
atlas-template: dread-menagerie-139fba
name: Incubus
image: atlas-vtt/collections/Dread Menagerie/tokens/incubus.webp
classification: Medium Fiend, Neutral Evil
size: Medium
type: Fiend
source: SRD 5.2.1, PDF page 301
source_sha256: a208d0a551661fafd4d8932354af2243ccc87e4371d8f6e6d1c7795a4b91081c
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
hp: 66
hit_dice: 12d8 + 12
initiative: 3
initiative_score: 13
cr: '4'
traits:
- name: Succubus Form
  desc: When the incubus finishes a Long Rest, it can shape-shift into a Succubus, using that stat block instead
    of this one. Any equipment it is wearing or carrying isn’t transformed.
actions:
- name: Multiattack
  desc: The incubus makes two Restless Touch attacks.
- name: Restless Touch
  desc: 'Melee Attack Roll: +7, reach 5 ft. Hit: 15 (3d6 + 5) Psychic damage, and the target is cursed for 24 hours
    or until the incubus dies. Until the curse ends, the target gains no benefit from finishing Short Rests.'
- name: Spellcasting
  desc: 'The incubus casts one of the following spells, requiring no Material components and using Charisma as the
    spellcasting ability (spell save DC 15): At Will: Disguise Self, Etherealness 1/Day Each: Dream, Hypnotic Pattern'
bonus_actions:
- name: Nightmare (Recharge 6)
  desc: 'Wisdom Saving Throw: DC 15, one creature the incubus can see within 60 feet. Failure: If the target has
    20 Hit Points or fewer, it has the Unconscious condition for 1 hour, until it takes damage, or until a creature
    within 5 feet of it takes an action to wake it. Otherwise, the target takes 18 (4d8) Psychic damage.'
---

```atlas-statblock
```
