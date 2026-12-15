---
statblock: true
atlas-template: dread-menagerie-139fba
name: Goblin Boss
image: atlas-vtt/collections/Dread Menagerie/tokens/goblin-boss.webp
classification: Small Fey (Goblinoid), Chaotic Neutral
size: Small
type: Fey
source: SRD 5.2.1, PDF page 290
source_sha256: d9494b86230022a843cfe9c3a8b0a50312ac58021afe64c6db7716429ee93f32
stats:
- 10
- 15
- 10
- 10
- 8
- 10
modifiers:
  strength: 0
  dexterity: 2
  constitution: 0
  intelligence: 0
  wisdom: -1
  charisma: 0
saves:
  strength: 0
  dexterity: 2
  constitution: 0
  intelligence: 0
  wisdom: -1
  charisma: 0
speed: 30 ft.
skills: Stealth +6
gear: Chain Shirt, Scimitar, Shield, Shortbow
senses: Darkvision 60 ft.; Passive Perception 9
languages: Common, Goblin
challenge: 1 (XP 200; PB +2)
ac: 17
hp: 21
hit_dice: 6d6
initiative: 2
initiative_score: 12
cr: '1'
actions:
- name: Multiattack
  desc: The goblin makes two attacks, using Scimitar or Shortbow in any combination.
- name: Scimitar
  desc: 'Melee Attack Roll: +4, reach 5 ft. Hit: 5 (1d6 + 2) Slashing damage, plus 2 (1d4) Slashing damage if the
    attack roll had Advantage.'
- name: Shortbow
  desc: 'Ranged Attack Roll: +4, range 80/320 ft. Hit: 5 (1d6 + 2) Piercing damage, plus 2 (1d4) Piercing damage
    if the attack roll had Advantage.'
bonus_actions:
- name: Nimble Escape
  desc: The goblin takes the Disengage or Hide action.
reactions:
- name: Redirect Attack
  desc: 'Trigger: A creature the goblin can see makes an attack roll against it. Response: The goblin chooses a
    Small or Medium ally within 5 feet of itself. The goblin and that ally swap places, and the ally becomes the
    target of the attack instead.'
---

```atlas-statblock
```
