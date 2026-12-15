---
statblock: true
atlas-template: dread-menagerie-139fba
name: Clay Golem
image: atlas-vtt/collections/Dread Menagerie/tokens/clay-golem.webp
classification: Large Construct, Unaligned
size: Large
type: Construct
source: SRD 5.2.1, PDF page 274
source_sha256: f70ae7ef5e9a41820a68cc114bd4691e86130e2bcbc3a3e988a6e5fef273a9e1
stats:
- 20
- 9
- 18
- 3
- 8
- 1
modifiers:
  strength: 5
  dexterity: -1
  constitution: 4
  intelligence: -4
  wisdom: -1
  charisma: -5
saves:
  strength: 5
  dexterity: -1
  constitution: 4
  intelligence: -4
  wisdom: -1
  charisma: -5
speed: 30 ft.
resistances: Bludgeoning, Piercing, Slashing
immunities: Acid, Poison, Psychic; Charmed, Exhaustion, Frightened, Paralyzed, Petrified, Poisoned
senses: Darkvision 60 ft.; Passive Perception 9
languages: Common plus one other language
challenge: 9 (XP 5,000; PB +4)
ac: 14
hp: 123
hit_dice: 13d10 + 52
initiative: 3
initiative_score: 13
cr: '9'
traits:
- name: Acid Absorption
  desc: Whenever the golem is subjected to Acid damage, it takes no damage and instead regains a number of Hit Points
    equal to the Acid damage dealt.
- name: Berserk
  desc: Whenever the golem starts its turn Bloodied, roll 1d6. On a 6, the golem goes berserk. On each of its turns
    while berserk, the golem attacks the nearest creature it can see. If no creature is near enough to move to and
    attack, the golem attacks an object. Once the golem goes berserk, it continues to be berserk until it is destroyed
    or it is no longer Bloodied.
- name: Immutable Form
  desc: The golem can’t shape-shift.
- name: Magic Resistance
  desc: The golem has Advantage on saving throws against spells and other magical effects.
actions:
- name: Multiattack
  desc: The golem makes two Slam attacks, or it makes three Slam attacks if it used Hasten this turn.
- name: Slam
  desc: 'Melee Attack Roll: +9, reach 5 ft. Hit: 10 (1d10 + 5) Bludgeoning damage plus 6 (1d12) Acid damage, and
    the target’s Hit Point maximum decreases by an amount equal to the Acid damage taken.'
bonus_actions:
- name: Hasten (Recharge 5–6)
  desc: The golem takes the Dash and Disengage actions.
---

```atlas-statblock
```
