---
statblock: true
atlas-template: "builtin:5e-2024-monster"
name: "Shambling Mound"
size: "Large"
type: "Plant"
alignment: "Unaligned"
ac: 15
initiative: -1
hp: 110
hit_dice: "13d10 + 39"
speed: "30 ft., Swim 20 ft."
stats: [18, 8, 16, 5, 10, 5]
saves:
  "strength": 4
  "dexterity": -1
  "constitution": 3
  "intelligence": -3
  "wisdom": 0
  "charisma": -3
skillsaves:
  "Stealth": 3
damage_resistances: "Cold, Fire"
damage_immunities: "Lightning"
condition_immunities: "Deafened, Exhaustion"
senses: "Blindsight 60 ft.; Passive Perception 10"
languages: "None"
cr: "5"
traits:
  - name: "Lightning Absorption"
    desc: "Whenever the shambling mound is subjected to Lightning damage, it regains a number of Hit Points equal to the Lightning damage dealt."
actions:
  - name: "Multiattack"
    desc: "The shambling mound makes three Charged Tendril attacks. It can replace one attack with a use of Engulf."
  - name: "Charged Tendril"
    desc: "Melee Attack Roll: +7, reach 10 ft. Hit: 7 (1d6 + 4) Bludgeoning damage plus 5 (2d4) Lightning damage. If the target is a Medium or smaller creature, the shambling mound pulls the target 5 feet straight toward itself."
  - name: "Engulf"
    desc: "Strength Saving Throw: DC 15, one Medium or smaller creature within 5 feet. Failure: The target is pulled into the shambling mound’s space and has the Grappled condition (escape DC 14). Until the grapple ends, the target has the Blinded and Restrained conditions, and it takes 10 (3d6) Lightning damage at the start of each of its turns. When the shambling mound moves, the Grappled target moves with it, costing it no extra movement. The shambling mound can have only one creature Grappled by this action at a time."
image: "atlas-vtt/assets/Shambling_Mound_1793904621847_vjm34o.webp"
---

```atlas-statblock
```

This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode. Atlas VTT set the Shambling Mound into its 5E statblock fields.
