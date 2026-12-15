---
statblock: true
atlas-template: "builtin:5e-2024-monster"
name: "Sphinx of Valor"
size: "Large"
type: "Celestial"
alignment: "Lawful Neutral"
ac: 17
initiative: 12
hp: 199
hit_dice: "19d10 + 95"
speed: "40 ft., Fly 60 ft."
stats: [22, 10, 20, 16, 23, 18]
saves:
  "strength": 6
  "dexterity": 6
  "constitution": 11
  "intelligence": 9
  "wisdom": 12
  "charisma": 4
skillsaves:
  "Arcana": 9
  "Perception": 12
  "Religion": 15
damage_resistances: "Necrotic, Radiant"
damage_immunities: "Psychic"
condition_immunities: "Charmed, Frightened"
senses: "Truesight 120 ft.; Passive Perception 22"
languages: "Celestial, Common"
cr: "17"
traits:
  - name: "Inscrutable"
    desc: "No magic can observe the sphinx remotely or detect its thoughts without its permission. Wisdom (Insight) checks made to ascertain its intentions or sincerity are made with Disadvantage."
  - name: "Legendary Resistance (3/Day, or 4/Day in Lair)"
    desc: "If the sphinx fails a saving throw, it can choose to succeed instead."
actions:
  - name: "Multiattack"
    desc: "The sphinx makes two Claw attacks and uses Roar."
  - name: "Claw"
    desc: "Melee Attack Roll: +12, reach 5 ft. Hit: 20 (4d6 + 6) Slashing damage."
  - name: "Roar (3/Day)"
    desc: "The sphinx emits a magical roar. Whenever it roars, the roar has a different effect, as detailed below (the sequence resets when it takes a Long Rest): First Roar. Wisdom Saving Throw: DC 20, each enemy in a 500-foot Emanation originating from the sphinx. Failure: The target has the Frightened condition for 1 minute. Second Roar. Wisdom Saving Throw: DC 20, each enemy in a 500-foot Emanation originating from the sphinx. Failure: The target has the Paralyzed condition, and it repeats the save at the end of each of its turns, ending the effect on itself on a success. After 1 minute, it succeeds automatically. Third Roar. Constitution Saving Throw: DC 20, each enemy in a 500-foot Emanation originating from the sphinx. Failure: 44 (8d10) Thunder damage, and the target has the Prone condition. Success: Half damage only."
  - name: "Spellcasting"
    desc: "The sphinx casts one of the following spells, requiring no Material components and using Wisdom as the spellcasting ability (spell save DC 20): At Will: Detect Evil and Good, Thaumaturgy 1/Day Each: Detect Magic, Dispel Magic, Greater Restoration, Heroes’ Feast, Zone of Truth"
legendary_description: "Legendary Action Uses: 3 (4 in Lair). Immediately after another creature’s turn, the sphinx can expend a use to take one of the following actions. The sphinx regains all expended uses at the start of each of its turns."
legendary_actions:
  - name: "Arcane Prowl"
    desc: "The sphinx can teleport up to 30 feet to an unoccupied space it can see, and it makes one Claw attack."
  - name: "Weight of Years"
    desc: "Constitution Saving Throw: DC 16, one creature the sphinx can see within 120 feet. Failure: The target gains 1 Exhaustion level. While the target has any Exhaustion levels, it appears 3d10 years older. Failure or Success: The sphinx can’t take this action again until the start of its next turn."
image: "atlas-vtt/assets/Sphinx_1793904621941_t5l7y3.webp"
---

```atlas-statblock
```

This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode. Atlas VTT set the Sphinx of Valor into its 5E statblock fields.
