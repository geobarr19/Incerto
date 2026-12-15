---
statblock: true
atlas-template: dnd-5e-2024-rules-7sfgtp
name: Darkling Elder
image:
  - - Darkling.jpg
size: Medium
type: Humanoid
alignment: Chaotic Neutral
ac: 15
hp: 32
hit_dice: 5d8+5
speed: 30 ft.
stats:
  - 13
  - 17
  - 12
  - 10
  - 14
  - 13
savedice:
  - 1
  - 3
  - 1
  - 0
  - 2
  - 1
skills:
  acrobatics: 5
  deception: 3
  perception: 6
  stealth: 7
senses: Blindsight 30 ft., Darkvision 120 ft., Passive Perception 16
languages: Elvish, Sylvan
cr: 2
traits:
  - name: Death Burn
    desc: When the darkling elder dies, magical light flashes out from it in a 10-foot radius as its body and possessions, other than metal or magic objects, burn to ash. Any creature in that area must make a DC 11 Constitution saving throw. On a failure, the creature takes 7 (2d6) radiant damage and, if the creature can see the light, is blinded until the end of its next turn. If the saving throw is successful, the creature takes half the damage and isn't blinded.
  - name: Heart limbs
    desc: When the darkling elder gets knocked down, 3 limbs 6HP each, that wander around trying to not get hit. While the heart limbs are alive, any damage the darkling elder gets is reduced to 0. If any of them is alive by the time the darkling elder wakes up, he can spend an action to summon them back to him, restoring as many hp as the limbs have left.
actions:
  - name: Multiattack
    desc: The darkling elder makes two melee attacks.
  - name: Claw attack
    desc: "Melee Weapon Attack: +5 to hit, reach 5 ft., one target. Hit: 6 (1d6 + 3) piercing damage. If the darkling elder had advantage on the attack roll, the attack deals as: extra 10 (3d6) piercing damage."
  - name: Darkness (Recharges after a Short or Long Rest)
    desc: The darkling elder casts darkness without any components. Wisdom is its spellcasting ability. Fills the entire arena.
bonus_actions:
  - name: Hide
    desc: "The darkling elder can take hide as a bonus action if in Complete Darkness or obscured. It has a +7 for Stealth in hiding. When it attacks hidden, the hit creature must make a Constitution 11 Saving Throw or suffer one of the following (determined by rolling 11 or higher on a d20 roll): 1. Falls prone, 2. Runs to a random direction, 3. Is unable to speak for its turn, 4. Skips its next turn taking only the Dodge action."
legendary_actions:
  - name: Teleport
    desc: The darkling elder moves to a point 10ft. from its starting position without provoking opportunity attacks if it is hidden.
subtype: Fey
tags:
  - monster
threat: standard
mood:
location:
known: false
summary:
cssclasses:
  - dnd
  - monster
  - threat-standard
---
