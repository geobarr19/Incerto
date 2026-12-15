---
statblock: true
atlas-template: dread-menagerie-139fba
name: Giant Insect
image: atlas-vtt/collections/Dread Menagerie/tokens/giant-insect.webp
classification: Large Beast, Unaligned
size: Large
type: Beast
source: SRD 5.2.1, PDF page 136
source_sha256: f11d51a7d2293f1bd56f884cbd45a96f60b856ec42d018f2ed3600e41288fc31
stats:
- 17
- 13
- 15
- 4
- 14
- 3
modifiers:
  strength: 3
  dexterity: 1
  constitution: 2
  intelligence: -3
  wisdom: 2
  charisma: -4
saves:
  strength: 3
  dexterity: 1
  constitution: 2
  intelligence: -3
  wisdom: 2
  charisma: -4
speed: 40 ft., Climb 40 ft., Fly 40 ft. (Wasp only)
senses: Darkvision 60 ft.; Passive Perception 12
languages: Understands the languages you know
challenge: None (XP 0; PB equals your Proficiency Bonus)
ac_rule: 11 + the spell’s level
hp_rule: 30 + 10 for each spell level above 4
cr: None
traits:
- name: Spider Climb
  desc: The insect can climb difficult surfaces, including along ceilings, without needing to make an ability check.
actions:
- name: Multiattack
  desc: The insect makes a number of attacks equal to half this spell’s level (round down).
- name: Poison Jab
  desc: 'Melee Attack Roll: Bonus equals your spell attack modifier, reach 10 ft. Hit: 1d6 + 3 plus the spell’s
    level Piercing damage plus 1d4 Poison damage.'
- name: Web Bolt (Spider Only)
  desc: 'Ranged Attack Roll: Bonus equals your spell attack modifier, range 60 ft. Hit: 1d10 + 3 plus the spell’s
    level Bludgeoning damage, and the target’s Speed is reduced to 0 until the start of the insect’s next turn.'
bonus_actions:
- name: Venomous Spew (Centipede Only)
  desc: 'Constitution Saving Throw: Your spell save DC, one creature the insect can see within 10 feet. Failure:
    The target has the Poisoned condition until the start of the insect’s next turn.'
---

```atlas-statblock
```
