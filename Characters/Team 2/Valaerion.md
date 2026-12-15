---
name: Valaerion Windsense
image: atlas-vtt/assets/Ranger_1793904621315_xwhfjg-2.webp
species: High Elf
background: ""
class: Ranger
subclass: ""
level: 2
xp: 300
size: Medium
alignment: Lawful Neutral
heroic_inspiration:
  - name: Heroic Inspiration
    max: 1
    used: 1
ac: 15
initiative: 3
speed: 30
pb: 2
hp: 20
hit_dice: 2d10
hit_dice_spent: 0
stats:
  - 12
  - 16
  - 14
  - 12
  - 18
  - 10
saves:
  Str: 3
  Dex: 5
insight_prof: ◆
investigation_prof: ◆
medicine_prof: ◆
perception_prof: ◆
religion_prof: ◆
survival_prof: ◆
passive_perception: 16
passive_investigation: 13
passive_insight: 16
condition_immunities: Magical Sleep
senses: Darkvision 60 ft.
languages: Celestial, Common, Common Sign Language, Dwarvish, Elvish
armor_training: Light Armor, Medium Armor, Shields
weapon_proficiencies: Simple Weapons, Martial Weapons
weapon_mastery:
  - name: Light Crossbow
    desc: Slow
  - name: Battleaxe
    desc: Topple
actions:
  - name: Light Crossbow
    range: 80/320 ft.
    attack: "+5"
    damage: 1d8+3
    type: Piercing
    text: "*Ranged Weapon Attack:* +5 to hit, range 80/320 ft. *Hit:* 1d8+3 Piercing damage. *Slow:* target's Speed is reduced by 10 ft. until the start of your next turn."
    desc: "Ammunition, Loading, Two-Handed, Mastery: Slow"
  - name: Battleaxe
    range: 5 ft.
    attack: "+3"
    damage: 1d8+1
    type: Slashing
    text: "*Melee Weapon Attack:* +3 to hit. *Hit:* 1d8+1 Slashing damage (1d10+1 two-handed). *Topple:* target makes a CON save (DC 11) or has the Prone condition."
    desc: "Versatile (1d10), Mastery: Topple"
tab_2_2:
  - name: Hunter's Mark
    cost: 1 Bonus Action
    range: 90 ft.
    damage: 1d6
    type: Force
    uses: 2 / Long Rest (free) or 1st-level slot
    text: Cast as a Bonus Action. Concentration, up to 1 hour. Once per turn, when you hit the marked creature with a weapon attack, it takes an extra 1d6 Force damage. If it drops to 0 HP, you can move the mark to a new creature as a Bonus Action. You have Advantage on Wisdom (Perception or Survival) checks to find it.
    desc: Mark a creature within 90 ft. for extra damage and tracking.
class_resources:
  - name: Favored Enemy (free Hunter's Mark)
    max: 2
    used: 1
    reset: long-rest
class_features:
  - name: Spellcasting
    desc: Spellcasting ability is Wisdom (spell save DC 14, spell attack +6). You prepare 3 level 1 spells from the Ranger list and have 2 level 1 slots; you regain all slots on a Long Rest. You can change one prepared spell after a Long Rest. You can use a Druidic Focus as a spellcasting focus.
  - name: Favored Enemy
    desc: You always have Hunter's Mark prepared. You can cast it twice without expending a spell slot, and you regain all expended uses on a Long Rest.
  - name: Weapon Mastery
    desc: You can use the mastery properties of two kinds of Simple or Martial weapons (currently Light Crossbow and Battleaxe). You can change one choice after a Long Rest.
  - name: Deft Explorer
    desc: "*Expertise:* choose one skill you're proficient in; your Proficiency Bonus is doubled for it (mark it ❖). *Languages:* you know two additional languages (already listed)."
species_traits:
  - name: Darkvision
    desc: Range 60 ft.
  - name: Elven Lineage (High Elf)
    desc: You know the Prestidigitation cantrip (swap after a Long Rest for another Wizard cantrip). At level 3 you always have Detect Magic prepared, and at level 5 Misty Step. Each can be cast once per Long Rest without a slot, and your spellcasting ability for them is Wisdom.
  - name: Fey Ancestry
    desc: Advantage on saving throws made to avoid or end the Charmed condition.
  - name: Keen Senses
    desc: Proficiency in Insight, Perception, or Survival.
  - name: Trance
    desc: You don't need to sleep, and magic can't put you to sleep. You finish a Long Rest in 4 hours of meditation.
feats:
  - name: Fighting Style
    desc: "Ranger level 2. (Choose your Fighting Style feat, e.g. Archery: +2 to attack rolls with ranged weapons.)"
  - name: Magic Initiate
    desc: Origin feat (the likely source of Guidance and Resistance). You know two cantrips and one level 1 spell from the chosen list. You can cast the level 1 spell once per Long Rest without a slot.
spellcasting_ability: Wis
spell_save_dc: 14
spell_attack_bonus: 6
spellcasting:
  - name: Guidance
    cost: 1 Action
    range: Touch
    duration: Concentration, 1 minute
    effect: A willing creature adds 1d4 to one ability check of its choice within the duration.
  - name: Resistance
    cost: 1 Action
    range: Touch
    duration: Concentration, 1 minute
    effect: Choose a damage type; the target can roll 1d4 and add it to one saving throw it makes, and the spell ends after that roll.
  - name: Mending
    cost: 1 Minute
    range: Touch
    duration: Instantaneous
    effect: Repair a single break or tear in an object, up to 1 foot in any dimension.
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
  - name: Cure Wounds
    cost: 1 Action
    range: Touch
    damage: 2d8+4
    type: Healing
    duration: Instantaneous
    effect: A creature you touch regains HP equal to 2d8 + your spellcasting modifier.
    upcast: +2d8 per slot level above 1st.
  - name: Hunter's Mark
    cost: 1 Bonus Action
    range: 90 ft.
    damage: 1d6
    type: Force
    duration: Concentration, 1 hour
    effect: Mark a creature you can see; your weapon hits deal extra Force damage to it, and you have Advantage on checks to find it.
    upcast: Duration 8 hours with a 3rd/4th-level slot, 24 hours with a 5th-level slot or higher.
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
  - class-ranger
  - race-high-elf
  - tier-1
currency:
  - 
  - 
  - 
  - 15
bonus_dice: []
---
![[Ranger_1791055072094_jrh6px.webp|medallion]]
> [!lore] Background
> Grew up in a family of clerics, close to nature they know how to survive deeply philosophical and religious with deep honor code, was brought up worshiping and evoking his family's deity in times of need. Made decisions based on Ideals and bonds that led him to the path of adventure. He was out to get some paperwork for religion stuff.

> [!trait] Trait
> I see omens in every event and action. The gods try to speak to us, we just need to listen.

> [!ideal] Ideal
> Faith. I trust that my deity will guide my actions. I have faith that if I work hard, things will go well.

> [!bond] Bond
> I seek to preserve a sacred text that my enemies consider heretical and seek to destroy.

> [!flaw] Flaw
> I judge others harshly, and myself even more severely.

> [!goal] Goal
> - [ ] Connect with the realigious beliefs of Viktal folk (observe the little things)

> [!npc] Allies
> Entities that adhere to structure, traditions with wisdom not fanaticism

> [!danger] Enemies
> Entities that refuse to see that not all is relative and that there is a seacret truth out there.

---

> [!journal]- Session journal
> ...

