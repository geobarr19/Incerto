---
statblock: true
atlas-template: "builtin:5e-2024-monster"
name: "Wereboar"
size: "Medium"
type: "Monstrosity"
subtype: "Lycanthrope"
alignment: "Neutral Evil"
ac: 15
initiative: 2
hp: 97
hit_dice: "15d8 + 30"
speed: "30 ft., 40 ft. (boar form only)"
stats: [17, 10, 15, 10, 11, 8]
saves:
  "strength": 3
  "dexterity": 0
  "constitution": 2
  "intelligence": 0
  "wisdom": 0
  "charisma": -1
skillsaves:
  "Perception": 2
gear: "Javelins (6)"
senses: "Passive Perception 12"
languages: "Common (can’t speak in boar form)"
cr: "4"
actions:
  - name: "Multiattack"
    desc: "The wereboar makes two attacks, using Javelin or Tusk in any combination. It can replace one attack with a Gore attack."
  - name: "Gore (Boar or Hybrid Form Only)"
    desc: "Melee Attack Roll: +5, reach 5 ft. Hit: 12 (2d8 + 3) Piercing damage. If the target is a Humanoid, it is subjected to the following effect. Constitution Saving Throw: DC 12. Failure: The target is cursed. If the cursed target drops to 0 Hit Points, it instead becomes a Wereboar under the GM’s control and has 10 Hit Points. Success: The target is immune to this wereboar’s curse for 24 hours."
  - name: "Javelin (Humanoid or Hybrid Form Only)"
    desc: "Melee or Ranged Attack Roll: +5, reach 5 ft. or range 30/120 ft. Hit: 13 (3d6 + 3) Piercing damage."
  - name: "Tusk (Boar or Hybrid Form Only)"
    desc: "Melee Attack Roll: +5, reach 5 ft. Hit: 10 (2d6 + 3) Piercing damage. If the target is a Medium or smaller creature and the wereboar moved 20+ feet straight toward it immediately before the hit, the target takes an extra 7 (2d6) Piercing damage and has the Prone condition."
bonus_actions:
  - name: "Shape-Shift"
    desc: "The wereboar shape-shifts into a Medium boar-humanoid hybrid or a Small boar, or it returns to its true humanoid form. Its game statistics, other than its size, are the same in each form. Any equipment it is wearing or carrying isn’t transformed."
image: "atlas-vtt/assets/Swine_Thing_1793904621956_nlkvr0.webp"
---

```atlas-statblock
```

This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode. Atlas VTT set the Wereboar into its 5E statblock fields.
