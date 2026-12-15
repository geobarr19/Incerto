---
statblock: true
atlas-template: dread-menagerie-139fba
name: Rust Monster
image: atlas-vtt/collections/Dread Menagerie/tokens/rust-monster.webp
classification: Medium Monstrosity, Unaligned
size: Medium
type: Monstrosity
source: SRD 5.2.1, PDF page 320
source_sha256: 2bf8836ef60d2aaf198fb9d6c736c88ef6f983614cd694fe9ba3c40b63370701
stats:
- 13
- 12
- 13
- 2
- 13
- 6
modifiers:
  strength: 1
  dexterity: 1
  constitution: 1
  intelligence: -4
  wisdom: 1
  charisma: -2
saves:
  strength: 1
  dexterity: 1
  constitution: 1
  intelligence: -4
  wisdom: 1
  charisma: -2
speed: 40 ft.
senses: Darkvision 60 ft.; Passive Perception 11
languages: None
challenge: 1/2 (XP 100; PB +2)
ac: 14
hp: 33
hit_dice: 6d8 + 6
initiative: 1
initiative_score: 11
cr: 1/2
traits:
- name: Iron Scent
  desc: The rust monster can pinpoint the location of ferrous metal within 30 feet of itself.
actions:
- name: Multiattack
  desc: The rust monster makes one Bite attack and uses Antennae twice.
- name: Bite
  desc: 'Melee Attack Roll: +3, reach 5 ft. Hit: 5 (1d8 + 1) Piercing damage.'
- name: Antennae
  desc: 'The rust monster targets one nonmagical metal object—armor or a weapon—worn or carried by a creature within
    5 feet of itself. Dexterity Saving Throw: DC 11, the creature with the object. Failure: The object takes a −1
    penalty to the AC it offers (armor) or to its attack rolls (weapon). Armor is destroyed if the penalty reduces
    its AC to 10, and a weapon is destroyed if its penalty reaches −5. The penalty can be removed by casting the
    Mending spell on the armor or weapon.'
- name: Destroy Metal
  desc: The rust monster touches a nonmagical metal object within 5 feet of itself that isn’t being worn or carried.
    The touch destroys a 1-foot Cube of the object.
reactions:
- name: Reflexive Antennae
  desc: 'Trigger: An attack roll hits the rust monster. Response: The rust monster uses Antennae.'
---

```atlas-statblock
```
