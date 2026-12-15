---
statblock: true
atlas-template: dread-menagerie-139fba
name: Wereboar
image: atlas-vtt/collections/Dread Menagerie/tokens/wereboar.webp
classification: Medium or Small Monstrosity (Lycanthrope), Neutral Evil
size: Medium
type: Monstrosity
source: SRD 5.2.1, PDF page 338
source_sha256: cb3f902d17959aa0fae580197283ef722930f7254632ff40125cfaeba11c372c
stats:
- 17
- 10
- 15
- 10
- 11
- 8
modifiers:
  strength: 3
  dexterity: 0
  constitution: 2
  intelligence: 0
  wisdom: 0
  charisma: -1
saves:
  strength: 3
  dexterity: 0
  constitution: 2
  intelligence: 0
  wisdom: 0
  charisma: -1
speed: 30 ft., 40 ft. (boar form only)
skills: Perception +2
gear: Javelins (6)
senses: Passive Perception 12
languages: Common (can’t speak in boar form)
challenge: 4 (XP 1,100; PB +2)
ac: 15
hp: 97
hit_dice: 15d8 + 30
initiative: 2
initiative_score: 12
cr: '4'
actions:
- name: Multiattack
  desc: The wereboar makes two attacks, using Javelin or Tusk in any combination. It can replace one attack with
    a Gore attack.
- name: Gore (Boar or Hybrid Form Only)
  desc: 'Melee Attack Roll: +5, reach 5 ft. Hit: 12 (2d8 + 3) Piercing damage. If the target is a Humanoid, it is
    subjected to the following effect. Constitution Saving Throw: DC 12. Failure: The target is cursed. If the cursed
    target drops to 0 Hit Points, it instead becomes a Wereboar under the GM’s control and has 10 Hit Points. Success:
    The target is immune to this wereboar’s curse for 24 hours.'
- name: Javelin (Humanoid or Hybrid Form Only)
  desc: 'Melee or Ranged Attack Roll: +5, reach 5 ft. or range 30/120 ft. Hit: 13 (3d6 + 3) Piercing damage.'
- name: Tusk (Boar or Hybrid Form Only)
  desc: 'Melee Attack Roll: +5, reach 5 ft. Hit: 10 (2d6 + 3) Piercing damage. If the target is a Medium or smaller
    creature and the wereboar moved 20+ feet straight toward it immediately before the hit, the target takes an
    extra 7 (2d6) Piercing damage and has the Prone condition.'
bonus_actions:
- name: Shape-Shift
  desc: The wereboar shape-shifts into a Medium boar-humanoid hybrid or a Small boar, or it returns to its true
    humanoid form. Its game statistics, other than its size, are the same in each form. Any equipment it is wearing
    or carrying isn’t transformed.
---

```atlas-statblock
```
