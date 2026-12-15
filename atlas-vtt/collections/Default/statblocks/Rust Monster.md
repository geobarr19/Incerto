---
statblock: true
atlas-template: "builtin:5e-2024-monster"
name: "Rust Monster"
size: "Medium"
type: "Monstrosity"
alignment: "Unaligned"
ac: 14
initiative: 1
hp: 33
hit_dice: "6d8 + 6"
speed: "40 ft."
stats: [13, 12, 13, 2, 13, 6]
saves:
  "strength": 1
  "dexterity": 1
  "constitution": 1
  "intelligence": -4
  "wisdom": 1
  "charisma": -2
senses: "Darkvision 60 ft.; Passive Perception 11"
languages: "None"
cr: "1/2"
traits:
  - name: "Iron Scent"
    desc: "The rust monster can pinpoint the location of ferrous metal within 30 feet of itself."
actions:
  - name: "Multiattack"
    desc: "The rust monster makes one Bite attack and uses Antennae twice."
  - name: "Bite"
    desc: "Melee Attack Roll: +3, reach 5 ft. Hit: 5 (1d8 + 1) Piercing damage."
  - name: "Antennae"
    desc: "The rust monster targets one nonmagical metal object—armor or a weapon—worn or carried by a creature within 5 feet of itself. Dexterity Saving Throw: DC 11, the creature with the object. Failure: The object takes a −1 penalty to the AC it offers (armor) or to its attack rolls (weapon). Armor is destroyed if the penalty reduces its AC to 10, and a weapon is destroyed if its penalty reaches −5. The penalty can be removed by casting the Mending spell on the armor or weapon."
  - name: "Destroy Metal"
    desc: "The rust monster touches a nonmagical metal object within 5 feet of itself that isn’t being worn or carried. The touch destroys a 1-foot Cube of the object."
reactions:
  - name: "Reflexive Antennae"
    desc: "Trigger: An attack roll hits the rust monster. Response: The rust monster uses Antennae."
image: "atlas-vtt/assets/Rust_Monster_1793904621823_joar6w.webp"
---

```atlas-statblock
```

This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode. Atlas VTT set the Rust Monster into its 5E statblock fields.
