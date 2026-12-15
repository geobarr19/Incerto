---
statblock: true
atlas-template: dread-menagerie-139fba
name: Cloaker
image: atlas-vtt/collections/Dread Menagerie/tokens/cloaker.webp
classification: Large Aberration, Chaotic Neutral
size: Large
type: Aberration
source: SRD 5.2.1, PDF page 274
source_sha256: 8d4c7ffe2611d30d9324edf2a7b824fd2efcead1752901262d1d37bd790b0c26
stats:
- 17
- 15
- 12
- 13
- 14
- 7
modifiers:
  strength: 3
  dexterity: 2
  constitution: 1
  intelligence: 1
  wisdom: 2
  charisma: -2
saves:
  strength: 3
  dexterity: 2
  constitution: 1
  intelligence: 1
  wisdom: 2
  charisma: -2
speed: 10 ft., Fly 40 ft.
skills: Stealth +5
immunities: Frightened
senses: Darkvision 120 ft.; Passive Perception 12
languages: Deep Speech, Undercommon
challenge: 8 (XP 3,900; PB +3)
ac: 14
hp: 91
hit_dice: 14d10 + 14
initiative: 5
initiative_score: 15
cr: '8'
traits:
- name: Light Sensitivity
  desc: While in Bright Light, the cloaker has Disadvantage on attack rolls.
actions:
- name: Multiattack
  desc: The cloaker makes one Attach attack and two Tail attacks.
- name: Attach
  desc: 'Melee Attack Roll: +6, reach 5 ft. Hit: 13 (3d6 + 3) Piercing damage. If the target is a Large or smaller
    creature, the cloaker attaches to it. While the cloaker is attached, the target has the Blinded condition, and
    the cloaker can’t make Attach attacks against other targets. In addition, the cloaker halves the damage it takes
    (round down), and the target takes the same amount of damage. The cloaker can detach itself by spending 5 feet
    of movement. The target or a creature within 5 feet of it can take an action to try to detach the cloaker, doing
    so by succeeding on a DC 14 Strength (Athletics) check.'
- name: Tail
  desc: 'Melee Attack Roll: +6, reach 10 ft. Hit: 8 (1d10 + 3) Slashing damage.'
bonus_actions:
- name: Moan
  desc: 'Wisdom Saving Throw: DC 13, each creature in a 60-foot Emanation originating from the cloaker. Failure:
    The target has the Frightened condition until the end of the cloaker’s next turn. Success: The target is immune
    to this cloaker’s Moan for the next 24 hours.'
- name: Phantasms (Recharge after a Short or Long Rest)
  desc: The cloaker casts the Mirror Image spell, requiring no spell components and using Wisdom as the spellcasting
    ability. The spell ends early if the cloaker starts or ends its turn in Bright Light.
---

```atlas-statblock
```
