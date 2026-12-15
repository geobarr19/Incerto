---
statblock: true
atlas-template: dread-menagerie-139fba
name: Mummy
image: atlas-vtt/collections/Dread Menagerie/tokens/mummy.webp
classification: Medium or Small Undead, Lawful Evil
size: Medium
type: Undead
source: SRD 5.2.1, PDF page 309
source_sha256: efb5e5d60d8ec8730d9443647f1eaa7229d9c6709e17bfb6339bc913a99f3cb5
stats:
- 16
- 8
- 15
- 6
- 12
- 12
modifiers:
  strength: 3
  dexterity: -1
  constitution: 2
  intelligence: -2
  wisdom: 1
  charisma: 1
saves:
  strength: 3
  dexterity: -1
  constitution: 2
  intelligence: -2
  wisdom: 3
  charisma: 1
speed: 20 ft.
vulnerabilities: Fire
immunities: Necrotic, Poison; Charmed, Exhaustion, Frightened, Paralyzed, Poisoned
senses: Darkvision 60 ft.; Passive Perception 11
languages: Common plus two other languages
challenge: 3 (XP 700; PB +2)
ac: 11
hp: 58
hit_dice: 9d8 + 18
initiative: -1
initiative_score: 9
cr: '3'
actions:
- name: Multiattack
  desc: The mummy makes two Rotting Fist attacks and uses Dreadful Glare.
- name: Rotting Fist
  desc: 'Melee Attack Roll: +5, reach 5 ft. Hit: 8 (1d10 + 3) Bludgeoning damage plus 10 (3d6) Necrotic damage.
    If the target is a creature, it is cursed. While cursed, the target can’t regain Hit Points, its Hit Point maximum
    doesn’t return to normal when finishing a Long Rest, and its Hit Point maximum decreases by 10 (3d6) every 24
    hours that elapse. A creature dies and turns to dust if reduced to 0 Hit Points by this attack.'
- name: Dreadful Glare
  desc: 'Wisdom Saving Throw: DC 11, one creature the mummy can see within 60 feet. Failure: The target has the
    Frightened condition until the end of the mummy’s next turn. Success: The target is immune to this mummy’s Dreadful
    Glare for 24 hours.'
---

```atlas-statblock
```
