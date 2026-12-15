---
statblock: true
atlas-template: dread-menagerie-139fba
name: Flesh Golem
image: atlas-vtt/collections/Dread Menagerie/tokens/flesh-golem.webp
classification: Medium Construct, Neutral
size: Medium
type: Construct
source: SRD 5.2.1, PDF page 285
source_sha256: 5eaa49f2fe30852393d646ce716a41ad210c190121ee1d04129bdd69fd891437
stats:
- 19
- 9
- 18
- 6
- 10
- 5
modifiers:
  strength: 4
  dexterity: -1
  constitution: 4
  intelligence: -2
  wisdom: 0
  charisma: -3
saves:
  strength: 4
  dexterity: -1
  constitution: 4
  intelligence: -2
  wisdom: 0
  charisma: -3
speed: 30 ft.
immunities: Lightning, Poison; Charmed, Exhaustion, Frightened, Paralyzed, Petrified, Poisoned
senses: Darkvision 60 ft.; Passive Perception 10
languages: Understands Common plus one other language but can’t speak
challenge: 5 (XP 1,800; PB +3)
ac: 9
hp: 127
hit_dice: 15d8 + 60
initiative: -1
initiative_score: 9
cr: '5'
traits:
- name: Aversion to Fire
  desc: If the golem takes Fire damage, it has Disadvantage on attack rolls and ability checks until the end of
    its next turn.
- name: Berserk
  desc: Whenever the golem starts its turn Bloodied, roll 1d6. On a 6, the golem goes berserk. On each of its turns
    while berserk, the golem attacks the nearest creature it can see. If no creature is near enough to move to and
    attack, the golem attacks an object. Once the golem goes berserk, it remains so until it is destroyed or it
    is no longer Bloodied. The golem’s creator, if within 60 feet of the berserk golem, can try to calm it by taking
    an action to make a DC 15 Charisma (Persuasion) check; the golem must be able to hear its creator. If this check
    succeeds, the golem ceases being berserk until the start of its next turn, at which point it resumes rolling
    for the Berserk trait again if it is still Bloodied.
- name: Immutable Form
  desc: The golem can’t shape-shift.
- name: Lightning Absorption
  desc: Whenever the golem is subjected to Lightning damage, it regains a number of Hit Points equal to the Lightning
    damage dealt.
- name: Magic Resistance
  desc: The golem has Advantage on saving throws against spells and other magical effects.
actions:
- name: Multiattack
  desc: The golem makes two Slam attacks.
- name: Slam
  desc: 'Melee Attack Roll: +7, reach 5 ft. Hit: 13 (2d8 + 4) Bludgeoning damage plus 4 (1d8) Lightning damage.'
---

```atlas-statblock
```
