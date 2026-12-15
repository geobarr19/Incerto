---
statblock: true
atlas-template: dread-menagerie-139fba
name: Wererat
image: atlas-vtt/collections/Dread Menagerie/tokens/wererat.webp
classification: Medium or Small Monstrosity (Lycanthrope), Lawful Evil
size: Medium
type: Monstrosity
source: SRD 5.2.1, PDF page 338
source_sha256: 92558c3da3d8d458ea79949cc78e4362a6d198d5e5b7900eafb919e862cf8aef
stats:
- 10
- 16
- 12
- 11
- 10
- 8
modifiers:
  strength: 0
  dexterity: 3
  constitution: 1
  intelligence: 0
  wisdom: 0
  charisma: -1
saves:
  strength: 0
  dexterity: 3
  constitution: 1
  intelligence: 0
  wisdom: 0
  charisma: -1
speed: 30 ft., Climb 30 ft.
skills: Perception +4, Stealth +5
gear: Hand Crossbow
senses: Darkvision 60 ft.; Passive Perception 14
languages: Common (can’t speak in rat form)
challenge: 2 (XP 450; PB +2)
ac: 13
hp: 60
hit_dice: 11d8 + 11
initiative: 3
initiative_score: 13
cr: '2'
actions:
- name: Multiattack
  desc: The wererat makes two attacks, using Scratch or Hand Crossbow in any combination. It can replace one attack
    with a Bite attack.
- name: Bite (Rat or Hybrid Form Only)
  desc: 'Melee Attack Roll: +5, reach 5 ft. Hit: 8 (2d4 + 3) Piercing damage. If the target is a Humanoid, it is
    subjected to the following effect. Constitution Saving Throw: DC 11. Failure: The target is cursed. If the cursed
    target drops to 0 Hit Points, it instead becomes a Wererat under the GM’s control and has 10 Hit Points. Success:
    The target is immune to this wererat’s curse for 24 hours.'
- name: Scratch
  desc: 'Melee Attack Roll: +5, reach 5 ft. Hit: 6 (1d6 + 3) Slashing damage.'
- name: Hand Crossbow (Humanoid or Hybrid Form Only)
  desc: 'Ranged Attack Roll: +5, range 30/120 ft. Hit: 6 (1d6 + 3) Piercing damage.'
bonus_actions:
- name: Shape-Shift
  desc: The wererat shape-shifts into a Medium rat-humanoid hybrid or a Small rat, or it returns to its true humanoid
    form. Its game statistics, other than its size, are the same in each form. Any equipment it is wearing or carrying
    isn’t transformed.
---

```atlas-statblock
```
