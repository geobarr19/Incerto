---
statblock: true
atlas-template: dread-menagerie-139fba
name: Troll
image: atlas-vtt/collections/Dread Menagerie/tokens/troll.webp
classification: Large Giant, Chaotic Evil
size: Large
type: Giant
source: SRD 5.2.1, PDF page 333
source_sha256: 0a8295962a8298f370f774040aecb04a12e3fe5967420c2128a959de77be2f86
stats:
- 18
- 13
- 20
- 7
- 9
- 7
modifiers:
  strength: 4
  dexterity: 1
  constitution: 5
  intelligence: -2
  wisdom: -1
  charisma: -2
saves:
  strength: 4
  dexterity: 1
  constitution: 5
  intelligence: -2
  wisdom: -1
  charisma: -2
speed: 30 ft.
skills: Perception +5
senses: Darkvision 60 ft.; Passive Perception 15
languages: Giant
challenge: 5 (XP 1,800; PB +3)
ac: 15
hp: 94
hit_dice: 9d10 + 45
initiative: 1
initiative_score: 11
cr: '5'
traits:
- name: Loathsome Limbs (4/Day)
  desc: If the troll ends any turn Bloodied and took 15+ Slashing damage during that turn, one of the troll’s limbs
    is severed, falls into the troll’s space, and becomes a Troll Limb. The limb acts immediately after the troll’s
    turn. The troll has 1 Exhaustion level for each missing limb, and it grows replacement limbs the next time it
    regains Hit Points.
- name: Regeneration
  desc: The troll regains 15 Hit Points at the start of each of its turns. If the troll takes Acid or Fire damage,
    this trait doesn’t function on the troll’s next turn. The troll dies only if it starts its turn with 0 Hit Points
    and doesn’t regenerate.
actions:
- name: Multiattack
  desc: The troll makes three Rend attacks.
- name: Rend
  desc: 'Melee Attack Roll: +7, reach 10 ft. Hit: 11 (2d6 + 4) Slashing damage.'
bonus_actions:
- name: Charge
  desc: The troll moves up to half its Speed straight toward an enemy it can see.
---

```atlas-statblock
```
