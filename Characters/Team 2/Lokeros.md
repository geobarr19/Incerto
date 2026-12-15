---
name: Lokeros
image: atlas-vtt/assets/Lokeros_1792245823175_xwl43j.webp
species: Tiefling (Chthonic)
background: Entertainer
class: Paladin
subclass: ""
level: 2
xp: 300
size: Medium
alignment: Lawful Good
heroic_inspiration:
  - name: Heroic Inspiration
    max: 1
    used: 1
ac: 18
initiative: 0
speed: 30
pb: 2
hp: 20
hit_dice: 2d10
hit_dice_spent: 0
stats:
  - 17
  - 10
  - 14
  - 8
  - 8
  - 16
saves:
  Wis: 1
  Cha: 5
acrobatics_prof: ◆
athletics_prof: ◆
insight_prof: ◆
performance_prof: ◆
passive_perception: 9
passive_investigation: 9
passive_insight: 11
senses: Darkvision 60 ft.
languages: Common, Giant, Halfling
damage_resistances: Necrotic
armor_training: Light Armor, Medium Armor, Heavy Armor, Shields
weapon_proficiencies: Simple Weapons, Martial Weapons
tool_proficiencies: Three musical instruments (Musician)
weapon_mastery:
  - name: Longsword
    desc: Sap
  - name: Javelin
    desc: Slow
actions:
  - name: Longsword
    range: 5 ft.
    attack: "+5"
    damage: 1d8+3
    type: Slashing
    text: "*Melee Weapon Attack:* +5 to hit. *Hit:* 1d8+3 Slashing damage (1d10+3 two-handed). *Sap:* target has Disadvantage on its next attack roll before the start of your next turn."
    desc: "Versatile (1d10), Mastery: Sap"
  - name: Javelin
    range: 30/120 ft.
    attack: "+5"
    damage: 1d6+3
    type: Piercing
    text: "*Melee or Ranged Weapon Attack:* +5 to hit, range 30/120 ft. *Hit:* 1d6+3 Piercing damage. *Slow:* target's Speed is reduced by 10 ft. until the start of your next turn."
    desc: "Thrown, Mastery: Slow"
  - name: Chill Touch
    range: 120 ft.
    attack: "+5"
    damage: 1d10
    type: Necrotic
    text: "*Ranged Spell Attack:* +5 to hit. *Hit:* 1d10 Necrotic damage, and the target can't regain HP until the start of your next turn."
    desc: Tiefling cantrip, Charisma spellcasting.
tab_2_2:
  - name: Lay on Hands
    cost: 1 Bonus Action
    range: Touch
    uses: 10 HP pool / Long Rest
    text: Touch a creature and draw HP from the pool to restore that many HP. Alternatively, spend 5 HP from the pool to remove the Poisoned condition (no HP restored).
    desc: Healing pool equal to 5 × Paladin level.
  - name: Divine Smite
    cost: 1 Bonus Action
    range: Self
    damage: 2d8
    type: Radiant
    uses: 1 / Long Rest (free), then a spell slot
    text: Cast immediately after hitting a target with a Melee weapon or an Unarmed Strike. The target takes an extra 2d8 Radiant damage (+1d8 per slot level above 1st, max 5d8), and an extra 1d8 if it's a Fiend or Undead.
    desc: Paladin's Smite, always prepared.
  - name: Divine Favor
    cost: 1 Bonus Action
    range: Self
    damage: 1d4
    type: Radiant
    text: Concentration, 1 minute. Your weapon attacks deal an extra 1d4 Radiant damage on a hit.
    desc: Spell, always prepared as one of your picks.
class_resources:
  - name: Lay on Hands (HP pool)
    max: 10
    used: 10
    reset: long-rest
  - name: Paladin's Devine Smite
    max: 1
    used: 1
    reset: long-rest
class_features:
  - name: Lay on Hands
    desc: You have a pool of healing power equal to 5 × your Paladin level (10 HP). As a Bonus Action, touch a creature and spend HP from the pool to restore that many HP, or spend 5 HP to end the Poisoned condition on it. You regain all HP in the pool on a Long Rest.
  - name: Spellcasting
    desc: Spellcasting ability is Charisma (spell save DC 13, spell attack +5). You prepare 3 level 1 spells from the Paladin list and have 2 level 1 slots. You can use a Holy Symbol as a spellcasting focus.
  - name: Weapon Mastery
    desc: You can use the mastery properties of two kinds of Simple or Martial weapons (currently Longsword and Javelin). You can change one choice after a Long Rest.
  - name: Paladin's Smite
    desc: Divine Smite is always prepared. You can cast it once per Long Rest without expending a spell slot.
species_traits:
  - name: Darkvision
    desc: Range 60 ft.
  - name: Fiendish Legacy (Chthonic)
    desc: You have Resistance to Necrotic damage. You know the Chill Touch cantrip. At level 3 you always have False Life prepared, and at level 5 Ray of Sickness. Each can be cast once per Long Rest without a slot. Your spellcasting ability for them is Charisma.
  - name: Otherworldly Presence
    desc: You know the Thaumaturgy cantrip. When you cast it, you can choose to use your Fiendish Legacy spellcasting ability.
feats:
  - name: Musician
    desc: Origin feat. You gain proficiency with three musical instruments. As you finish a Short or Long Rest, you can play a song that gives Heroic Inspiration to allies who hear it. The number of allies you can affect equals your Proficiency Bonus.
  - name: Fighting Style
    desc: "Paladin level 2. (Choose your Fighting Style feat, e.g. Defense: +1 AC while wearing armor.)"
spellcasting_ability: Cha
spell_save_dc: 13
spell_attack_bonus: 5
spellcasting:
  - name: Thaumaturgy
    cost: 1 Action
    range: 30 ft.
    duration: 1 minute
    effect: Manifest a minor wonder, a sign of supernatural power, within range.
  - name: Chill Touch
    cost: 1 Action
    range: 120 ft.
    damage: 1d10
    type: Necrotic
    duration: Instantaneous
    effect: Ranged spell attack. On a hit the target can't regain hit points until the start of your next turn.
slots_l1:
  - name: Slots
    max: 2
    used: 0
slots_l2:
  - name: Slots
    max: 0
    used: 0
slots_l3:
  - name: Slots
    max: 0
    used: 0
slots_l4:
  - name: Slots
    max: 0
    used: 0
slots_l5:
  - name: Slots
    max: 0
    used: 0
slots_l6:
  - name: Slots
    max: 0
    used: 0
slots_l7:
  - name: Slots
    max: 0
    used: 0
slots_l8:
  - name: Slots
    max: 0
    used: 0
slots_l9:
  - name: Slots
    max: 0
    used: 0
tab_2:
  - name: Bless
    cost: 1 Action
    range: 30 ft.
    duration: Concentration, 1 minute
    effect: Up to three creatures add 1d4 to attack rolls and saving throws.
    upcast: One additional creature per slot level above 1st.
  - name: Divine Favor
    cost: 1 Bonus Action
    range: Self
    damage: 1d4
    type: Radiant
    duration: Concentration, 1 minute
    effect: Your weapon attacks deal an extra 1d4 Radiant damage on a hit.
  - name: Divine Smite
    cost: 1 Bonus Action
    range: Self
    damage: 2d8
    type: Radiant
    duration: Instantaneous
    effect: Cast right after hitting with a melee weapon or Unarmed Strike. Extra 2d8 Radiant damage, +1d8 against a Fiend or Undead.
    upcast: +1d8 per slot level above 1st (max 5d8).
hit_dice_pool:
  - name: Hit Dice (d10)
    max: 2
    used: 0
    reset: long-rest
statblock: true
atlas-template: character-sheet-dnd-focwhj
tags:
  - character
cssclasses:
  - dnd
  - character
  - class-paladin
  - race-tiefling-chthonic
  - tier-1
---
![[Paladin_1791055072093_d4pown-ba32c28e.webp|medallion]]
> [!lore] Background
> Lokeros was taken in by a travelling circus troupe, filled with halflings and gnomes. To them, he looked like the odd one out, but they took him as one of their own regardless. He has always had fond memories of his time there, and were it not for the paladin who wandered in their mist, he never would have left in pursuit of a higher calling...

> [!trait] Trait
> ...

> [!ideal] Ideal
> ...

> [!bond] Bond
> ...

> [!flaw] Flaw
> ...

> [!goal] Goal
> - [ ] Imerse with the every day of Viktal common folk and just have fun

---

> [!journal]- Session journal
> ...
