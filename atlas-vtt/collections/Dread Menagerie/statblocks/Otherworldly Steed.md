---
statblock: true
atlas-template: dread-menagerie-139fba
name: Otherworldly Steed
image: atlas-vtt/collections/Dread Menagerie/tokens/otherworldly-steed.webp
classification: Large Celestial, Fey, or Fiend (Your Choice), Neutral
size: Large
type: Celestial
source: SRD 5.2.1, PDF page 131
source_sha256: ccf3e79037b4fe907ec0514f3353a3f412edb7591721a82a155b8f484fde4229
stats:
- 18
- 12
- 14
- 6
- 12
- 8
modifiers:
  strength: 4
  dexterity: 1
  constitution: 2
  intelligence: -2
  wisdom: 1
  charisma: -1
saves:
  strength: 4
  dexterity: 1
  constitution: 2
  intelligence: -2
  wisdom: 1
  charisma: -1
speed: 60 ft., Fly 60 ft. (requires level 4+ spell)
senses: Passive Perception 11
languages: Telepathy 1 mile (works only with you)
challenge: None (XP 0; PB equals your Proficiency Bonus)
ac_rule: 10 + 1 per spell level
hp_rule: 5 + 10 per spell level (the steed has a number of Hit Dice [d10s] equal to the spell’s level)
cr: None
traits:
- name: Life Bond
  desc: When you regain Hit Points from a level 1+ spell, the steed regains the same number of Hit Points if you’re
    within 5 feet of it.
actions:
- name: Otherworldly Slam
  desc: 'Melee Attack Roll: Bonus equals your spell attack modifier, reach 5 ft. Hit: 1d8 plus the spell’s level
    of Radiant (Celestial), Psychic (Fey), or Necrotic (Fiend) damage.'
bonus_actions:
- name: Fell Glare (Fiend Only; Recharges after a Long Rest)
  desc: 'Wisdom Saving Throw: DC equals your spell save DC, one creature within 60 feet the steed can see. Failure:
    The target has the Frightened condition until the end of your next turn.'
- name: Fey Step (Fey Only; Recharges after a Long Rest)
  desc: The steed teleports, along with its rider, to an unoccupied space of your choice up to 60 feet away from
    itself.
- name: Healing Touch (Celestial Only; Recharges after a Long Rest)
  desc: One creature within 5 feet of the steed regains a number of Hit Points equal to 2d8 plus the spell’s level.
---

```atlas-statblock
```
