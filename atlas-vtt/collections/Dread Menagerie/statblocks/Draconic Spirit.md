---
statblock: true
atlas-template: dread-menagerie-139fba
name: Draconic Spirit
image: atlas-vtt/collections/Dread Menagerie/tokens/draconic-spirit.webp
classification: Large Dragon, Neutral
size: Large
type: Dragon
source: SRD 5.2.1, PDF page 166
source_sha256: 102e4b970b776986afe42e081f3e5b38edaa1cb3101ea6cff48320c6f1af9dfa
stats:
- 19
- 14
- 17
- 10
- 14
- 14
modifiers:
  strength: 4
  dexterity: 2
  constitution: 3
  intelligence: 0
  wisdom: 2
  charisma: 2
saves:
  strength: 4
  dexterity: 2
  constitution: 3
  intelligence: 0
  wisdom: 2
  charisma: 2
speed: 30 ft., Fly 60 ft., Swim 30 ft.
resistances: Acid, Cold, Fire, Lightning, Poison
immunities: Charmed, Frightened, Poisoned
senses: Blindsight 30 ft., Darkvision 60 ft.; Passive Perception 12
languages: Draconic, understands the languages you know
challenge: None (XP 0; PB equals your Proficiency Bonus)
ac_rule: 14 + the spell’s level
hp_rule: 50 + 10 for each spell level above 5
cr: None
traits:
- name: Shared Resistances
  desc: When you summon the spirit, choose one of its Resistances. You have Resistance to the chosen damage type
    until the spell ends.
actions:
- name: Multiattack
  desc: The spirit makes a number of Rend attacks equal to half the spell’s level (round down), and it uses Breath
    Weapon.
- name: Rend
  desc: 'Melee Attack Roll: Bonus equals your spell attack modifier, reach 10 feet. Hit: 1d6 + 4 + the spell’s level
    Piercing damage.'
- name: Breath Weapon
  desc: 'Dexterity Saving Throw: DC equals your spell save DC, each creature in a 30-foot Cone. Failure: 2d6 damage
    of a type this spirit has Resistance to (your choice when you cast the spell). Success: Half damage.'
---

```atlas-statblock
```
