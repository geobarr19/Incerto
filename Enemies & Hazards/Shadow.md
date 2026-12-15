---
statblock: true
atlas-template: monster-sheet-5e-2024-rules-ujdiwr
name: Shadow
cr: 1/2
hp: 27
hit_dice: 5d8+5
size: Medium
creature_type: Undead
alignment: Chaotic Evil
speed: 40 ft.
ac: 12
initiative: 2
stats:
  - 6
  - 14
  - 13
  - 6
  - 10
  - 8
skills:
  - Stealth: 6
damage_vulnerabilities: Radiant
damage_resistances: Acid, Cold, Fire, Lightning, Thunder
damage_immunities: Necrotic, Poison
condition_immunities: Exhaustion, Frightened, Grappled, Paralyzed, Petrified, Poisoned, Prone, Restrained, Unconscious
traits:
  - name: Amorphous
    desc: The shadow can move through a space as narrow as 1 inch without expending extra movement to do so.
  - desc: While in sunlight, the shadow has Disadvantage on D20 Tests.
    name: Sunlight Weakness
actions:
  - name: Draining Swipe
    range: 5 ft.
    attack: "+4"
    damage: 1d6 + 2
    type: Necrotic
    desc: The target's Strength score decreases by [[1d4]] (1d4). The target dies if this reduces that score to 0. If a Humanoid is slain by this attack, a **Shadow** rises from the corpse [[1d4]] (1d4) hours later.
bonus_actions:
  - name: Shadow Stealth
    desc: While in Dim Light or Darkness, the shadow takes the Hide action.
tags:
  - monster
threat: standard
mood:
location:
known: false
summary:
image: images/shadow.png
cssclasses:
  - dnd
  - monster
  - threat-standard
senses: Darkvision 60 ft.
passive_perception: 10
---
![[shadow.png|banner]]Shadows are incorporeal Undead that feed on life. They resent the living for possessing the potential and vitality lost to them.

Shadows lurk in dark, lonely places, typically sites that were meaningful to them in life or cursed places with ties to death, sinister magic, or the Shadowfell. Their victims rise as new shadows and prey on the living.

Shadows might resemble the silhouettes of who they were in life or take on more menacing forms. Roll on or choose a result from the Shadow Shapes table to inspire a shadow’s form and haunting.

---
### **Shadow Shapes**

|1d6|The Shadow Appears As ...|
|---|---|
|1|A distorted stalker that lurks in the woods.|
|2|A fiend that dwells near a wicked ritual site.|
|3|Grasping hands that haunt a miser’s home.|
|4|A grim storybook character that follows those who speak its name.|
|5|Its target, acting in eerie pantomime.|
|6|An ominous priest that haunts a defiled site.|