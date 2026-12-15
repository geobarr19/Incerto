---
statblock: true
atlas-template: "builtin:5e-2024-monster"
name: "Iron Golem"
size: "Large"
type: "Construct"
alignment: "Unaligned"
ac: 20
initiative: 9
hp: 252
hit_dice: "24d10 + 120"
speed: "30 ft."
stats: [24, 9, 20, 3, 11, 1]
saves:
  "strength": 7
  "dexterity": -1
  "constitution": 5
  "intelligence": -4
  "wisdom": 0
  "charisma": -5
damage_immunities: "Fire, Poison, Psychic"
condition_immunities: "Charmed, Exhaustion, Frightened, Paralyzed, Petrified, Poisoned"
senses: "Darkvision 120 ft.; Passive Perception 10"
languages: "Understands Common plus two other languages but can’t speak"
cr: "16"
traits:
  - name: "Fire Absorption"
    desc: "Whenever the golem is subjected to Fire damage, it regains a number of Hit Points equal to the Fire damage dealt."
  - name: "Immutable Form"
    desc: "The golem can’t shape-shift."
  - name: "Magic Resistance"
    desc: "The golem has Advantage on saving throws against spells and other magical effects."
actions:
  - name: "Multiattack"
    desc: "The golem makes two attacks, using Bladed Arm or Fiery Bolt in any combination."
  - name: "Bladed Arm"
    desc: "Melee Attack Roll: +12, reach 10 ft. Hit: 20 (3d8 + 7) Slashing damage plus 10 (3d6) Fire damage."
  - name: "Fiery Bolt"
    desc: "Ranged Attack Roll: +10, range 120 ft. Hit: 36 (8d8) Fire damage."
  - name: "Poison Breath (Recharge 6)"
    desc: "Constitution Saving Throw: DC 18, each creature in a 60-foot Cone. Failure: 55 (10d10) Poison damage. Success: Half damage."
image: "atlas-vtt/assets/Iron_Construct_1793904621684_674kk0.webp"
---

```atlas-statblock
```

This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode. Atlas VTT set the Iron Golem into its 5E statblock fields.
