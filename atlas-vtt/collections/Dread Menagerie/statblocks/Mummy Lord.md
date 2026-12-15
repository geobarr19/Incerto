---
statblock: true
atlas-template: dread-menagerie-139fba
name: Mummy Lord
image: atlas-vtt/collections/Dread Menagerie/tokens/mummy-lord.webp
classification: Medium or Small Undead (Cleric), Lawful Evil
size: Medium
type: Undead
source: SRD 5.2.1, PDF page 309
source_sha256: 69c8342dc0f3fb8e2e200037adf5267ca6f27da81658d5ac4031e4af56779209
stats:
- 18
- 10
- 17
- 11
- 19
- 16
modifiers:
  strength: 4
  dexterity: 0
  constitution: 3
  intelligence: 0
  wisdom: 4
  charisma: 3
saves:
  strength: 4
  dexterity: 0
  constitution: 3
  intelligence: 5
  wisdom: 9
  charisma: 3
speed: 30 ft.
skills: History +5, Perception +9, Religion +5
vulnerabilities: Fire
immunities: Necrotic, Poison; Charmed, Exhaustion, Frightened, Paralyzed, Poisoned
senses: Truesight 60 ft.; Passive Perception 19
languages: Common plus three other languages
challenge: 15 (XP 13,000, or 15,000 in lair; PB +5)
ac: 17
hp: 187
hit_dice: 25d8 + 75
initiative: 10
initiative_score: 20
cr: '15'
traits:
- name: Legendary Resistance (3/Day, or 4/Day in Lair)
  desc: If the mummy fails a saving throw, it can choose to succeed instead.
- name: Magic Resistance
  desc: The mummy has Advantage on saving throws against spells and other magical effects.
- name: Undead Restoration
  desc: If destroyed, the mummy gains a new body in 24 hours if its heart is intact, reviving with all its Hit Points.
    The new body appears in an unoccupied space within the mummy’s lair. The heart is a Tiny object that has AC
    17, HP 10, and Immunity to all damage except Fire.
actions:
- name: Multiattack
  desc: The mummy makes one Rotting Fist or Channel Negative Energy attack, and it uses Dreadful Glare.
- name: Rotting Fist
  desc: 'Melee Attack Roll: +9, reach 5 ft. Hit: 15 (2d10 + 4) Bludgeoning damage plus 10 (3d6) Necrotic damage.
    If the target is a creature, it is cursed. While cursed, the target can’t regain Hit Points, it gains no benefit
    from finishing a Long Rest, and its Hit Point maximum decreases by 10 (3d6) every 24 hours that elapse. A creature
    dies and turns to dust if reduced to 0 Hit Points by this attack.'
- name: Channel Negative Energy
  desc: 'Ranged Attack Roll: +9, range 60 ft. Hit: 25 (6d6 + 4) Necrotic damage.'
- name: Dreadful Glare
  desc: 'Wisdom Saving Throw: DC 17, one creature the mummy can see within 60 feet. Failure: 25 (6d6 + 4) Psychic
    damage, and the target has the Paralyzed condition until the end of the mummy’s next turn.'
- name: Spellcasting
  desc: 'The mummy casts one of the following spells, requiring no Material components and using Wisdom as the spellcasting
    ability (spell save DC 17, +9 to hit with spell attacks): At Will: Dispel Magic, Thaumaturgy 1/Day Each: Animate
    Dead, Harm, Insect Plague (level 7 version)'
reactions:
- name: Whirlwind of Sand
  desc: 'Trigger: The mummy is hit by an attack roll. Response: The mummy adds 2 to its AC against the attack, possibly
    causing the attack to miss, and the mummy teleports up to 60 feet to an unoccupied space it can see. Each creature
    of its choice that it can see within 5 feet of its destination space has the Blinded condition until the end
    of the mummy’s next turn.'
legendary_actions:
- name: Dread Command
  desc: The mummy casts Command (level 2 version), using the same spellcasting ability as Spellcasting. The mummy
    can’t take this action again until the start of its next turn.
- name: Glare
  desc: The mummy uses Dreadful Glare. The mummy can’t take this action again until the start of its next turn.
- name: Necrotic Strike
  desc: The mummy makes one Rotting Fist or Channel Negative Energy attack.
legendary_actions_intro: 'Legendary Action Uses: 3 (4 in Lair). Immediately after another creature’s turn, the mummy
  can expend a use to take one of the following actions. The mummy regains all expended uses at the start of each
  of its turns.'
---

```atlas-statblock
```
