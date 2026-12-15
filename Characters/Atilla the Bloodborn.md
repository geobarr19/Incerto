---
name: Atilla the Bloodborn
vc_ddb_id: local:5c40eba0-03ef-4579-8f90-2d35d5758875
vc_synced: 2026-12-05T12:07:50.882Z
vc_sheet_version: 1
statblock: true
ac: 18
hp: 28
vc_ddb_source: "161253642"
image: atlas-vtt/assets/Paladin_1793904621314_wsfi3q-2.webp
background: Noble
size: Medium
class_features:
  - name: Spellcasting
    desc: Spellcasting ability is CHA (spell save DC 11, spell attack +3).
  - name: Lay on Hands
    desc: "Bonus Action: heal by touch; 5 HP removes the Poisoned condition."
  - name: Channel Divinity (Paladin)
    desc: Divine Sense. Regain 1 use on a Short Rest.
  - name: Paladin's Smite
    desc: Cast Divine Smite without expending a spell slot.
  - name: Fighting Style
    desc: You gain a Fighting Style feat of your choice (see "Feats" for feats). Instead of choosing one of those feats, you can choose the option below. Blessed Warrior.
  - name: Weapon Mastery
    desc: Your training with weapons allows you to use the mastery properties of two kinds of weapons of your choice with which you have proficiency, such as Longswords and Javelins.
species_traits:
  - name: Skilled
    desc: "Proficiency: History; Proficiency: Persuasion; Proficiency: Dice Set."
  - name: Giant Ancestry (Stone Giant Ancestry)
    desc: "Stone's Endurance: When you take damage, you can take a Reaction to roll 1d12. Add your Constitution modifier to the number rolled and reduce the damage by that total (2 / Long Rest)"
  - name: Blessed Warrior
    desc: "Spells: Guidance (cantrip), Sacred Flame (cantrip)"
  - name: Large Form
    desc: Starting at character level 5, you can change your size to Large as a Bonus Action if you're in a big enough space. This transformation lasts for 10 minutes or until you end it (no action required).
  - name: Powerful Build
    desc: You have Advantage on any ability check you make to end the Grappled condition. You also count as one size larger when determining your carrying capacity.
feats:
  - name: Skilled
    desc: You gain proficiency in any combination of three skills or tools of your choice. Repeatable. You can take this feat more than once. You gain proficiency in any combination of three skills or tools of your choice.
  - name: Dark Bargain
  - name: Blessed Warrior
    desc: You learn two Cleric cantrips of your choice. Guidance and Sacred Flame are recommended. The chosen cantrips count as Paladin spells for you, and Charisma is your spellcasting ability for them.
spellcasting:
  - name: Guidance
    cost: 1 Action
    range: Touch
    duration: Concentration, 1 minute
    effect: You touch a willing creature and choose a skill. Until the spell ends, the creature adds 1d4 to any ability check using the chosen skill.
    source: Blessed Warrior
  - name: Sacred Flame
    cost: 1 Action
    range: 60 feet
    duration: instantaneous
    effect: Flame-like radiance descends on a creature that you can see within range. The target must succeed on a Dexterity saving throw or take 1d8 Radiant damage. The target gains no benefit from Half Cover or Three-Quarters Cover for this save.
    upcast: The damage increases by 1d8 when you reach levels 5 (2d8), 11 (3d8), and 17 (4d8).
    damage: 1d8
    type: Radiant
    source: Blessed Warrior
tab_2:
  - name: Bless
    cost: 1 Action
    range: 30 feet
    duration: Concentration, 1 minute
    effect: You bless up to three creatures within range. Whenever a target makes an attack roll or a saving throw before the spell ends, the target adds 1d4 to the attack roll or save.
    upcast: You can target one additional creature for each spell slot level above 1.
  - name: Divine Smite
    source: Paladin's Smite
    uses: 1 / Long Rest (free)
    cost: 1 Bonus Action
    range: Self
    duration: instantaneous
    effect: The target takes an extra 2d8 Radiant damage from the attack. The damage increases by 1d8 if the target is a Fiend or an Undead.
    upcast: The damage increases by 1d8 for each spell slot level above 1.
    damage: 2d8
    type: Radiant
  - name: Searing Smite
    cost: 1 Bonus Action
    range: Self
    duration: 1 minute
    effect: As you hit the target, it takes an extra 1d6 Fire damage from the attack. At the start of each of its turns until the spell ends, the target takes 1d6 Fire damage and then makes a Constitution saving throw. On a failed save, the spell continues.
    upcast: All the damage increases by 1d6 for each spell slot level above 1.
    damage: 1d6
    type: Fire
  - name: Cure Wounds
    cost: 1 Action
    range: Touch
    duration: instantaneous
    effect: A creature you touch regains a number of Hit Points equal to 2d8 plus your spellcasting ability modifier.
    upcast: The healing increases by 2d8 for each spell slot level above 1.
    damage: 2d8+1
    type: Healing
  - name: Armor of Agathys
    source: Oath of Conquest
    cost: 1 Action
    range: Self
    duration: 1 hour
    effect: You gain 5 Temporary Hit Points. While you have them, any creature that hits you with a melee attack takes 5 Cold damage.
    upcast: Temporary Hit Points and Cold damage each increase by 5 for each spell slot level above 1.
  - name: Command
    source: Oath of Conquest
    cost: 1 Action
    range: 60 feet
    duration: instantaneous
    effect: "You speak a one-word command to a creature you can see within range. The target must succeed on a Wisdom saving throw or follow the command on its next turn. Choose the command from these options: Drop."
    upcast: You can affect one additional creature for each spell slot level above 1.
notes_2: |-
  <!-- fv-sync:begin -->
  ### Armor Class
  - AC 18: Chain Mail 16, Shield +2.
  - Fifth Vault listed AC 11; the sheet uses the calculated 18.

  ### Rules to remember
  - Chain Mail: Disadvantage on Dexterity (Stealth) checks.

  ### Quick reference (not shown on the sheet face)
  - **Tool proficiencies:** Dice set
  - **Spells on the sheet:** Guidance, Sacred Flame, Bless, Divine Smite, Searing Smite, Cure Wounds, Armor of Agathys, Command
  - **Weapon Mastery:** Longsword (Sap), Shortsword (Vex)

  ### Left as Fifth Vault has them
  - `class` is already used by Fifth Vault on this note, so the sync did not overwrite it.
  <!-- fv-sync:end -->
tags:
  - character
cssclasses:
  - dnd
  - character
  - class-paladin
  - species-goliath
  - tier-1
  - char-atilla
  - race-goliath
atlas_sync_hash: 16eicdaiw59
atlas_sync_keys:
  - actions
  - armor_training
  - background
  - bonus_actions
  - class_features
  - class_resources
  - currency
  - equipment
  - feats
  - heroic_inspiration
  - history_prof
  - hit_dice
  - hit_dice_pool
  - hit_dice_spent
  - initiative
  - insight_prof
  - intimidation_prof
  - languages
  - level
  - notes_2
  - passive_insight
  - passive_investigation
  - passive_perception
  - pb
  - persuasion_prof
  - reactions
  - saves
  - senses
  - size
  - slots
  - species
  - species_traits
  - speed
  - spell_attack_bonus
  - spell_save_dc
  - spellcasting
  - spellcasting_ability
  - stats
  - subclass
  - tab_2
  - tool_proficiencies
  - weapon_mastery
  - weapon_proficiencies
  - xp
atlas_brief_v: "1"
alignment: Lawful Neutral
atlas-template: character-sheet-dnd-focwhj
vc_atlas_mirror: true
class: Paladin (Oath of Conquest)
species: Goliath
subclass: Oath of Conquest
level: 3
xp: 1100
initiative: 1
speed: 35
pb: 2
hit_dice: 3d10
hit_dice_pool:
  - name: Hit Dice (d10)
    max: 3
    used: 0
    reset: long-rest
stats:
  - 15
  - 12
  - 14
  - 10
  - 12
  - 13
saves:
  Wis: 3
  Cha: 3
history_prof: ◆
insight_prof: ◆
intimidation_prof: ◆
persuasion_prof: ◆
passive_perception: 11
passive_investigation: 10
passive_insight: 13
languages: Common, Common Sign Language, Giant
armor_training: Light Armor, Medium Armor, Heavy Armor, Shields
weapon_proficiencies: Simple Weapons, Martial Weapons
tool_proficiencies: Dice set
class_resources:
  - name: Lay on Hands
    max: 15
    used: 0
    reset: long-rest
  - name: Channel Divinity (Paladin)
    max: 2
    used: 0
    reset: long-rest
  - name: Paladin's Smite
    max: 1
    used: 0
    reset: long-rest
  - name: Stone's Endurance
    max: 2
    used: 0
    reset: long-rest
spellcasting_ability: Cha
spell_save_dc: 11
spell_attack_bonus: 3
slots:
  - name: Level 1
    max: 3
    used: 0
actions:
  - name: Longsword
    range: 5 ft.
    attack: "+4"
    damage: 1d8+2
    type: Slashing
    text: "*Melee Weapon Attack:* +4 to hit. *Hit:* 1d8+2 Slashing damage (1d10+2 two-handed). *Sap:* target has Disadvantage on its next attack roll before the start of your next turn."
    desc: "Versatile (1d10), Mastery: Sap"
  - name: Javelin
    range: 30/120 ft.
    attack: "+4"
    damage: 1d6+2
    type: Piercing
    text: "*Melee or Ranged Weapon Attack:* +4 to hit, range 30/120 ft. *Hit:* 1d6+2 Piercing damage."
    desc: Thrown (30/120)
  - name: Warhammer
    range: 5 ft.
    attack: "+4"
    damage: 1d8+2
    type: Bludgeoning
    text: "*Melee Weapon Attack:* +4 to hit. *Hit:* 1d8+2 Bludgeoning damage (1d10+2 two-handed)."
    desc: Versatile (1d10)
  - name: Unarmed Strike
    range: 5 ft.
    attack: "+4"
    damage: "3"
    type: Bludgeoning
    text: "*Melee Weapon Attack:* +4 to hit. *Hit:* 3 Bludgeoning damage."
  - name: Sacred Flame
    range: 60 feet
    attack: DEX Saving Throw
    damage: 1d8
    type: Radiant
    text: "*Dexterity Saving Throw:* DC 11. *Failure:* 1d8 Radiant damage."
    desc: Cantrip, CHA spellcasting.
bonus_actions:
  - name: Lay on Hands
    cost: 1 Bonus Action
    uses: 15 / Long Rest
    desc: "Bonus Action: heal by touch; 5 HP removes the Poisoned condition"
  - name: Divine Smite
    cost: 1 Bonus Action
    range: Self
    damage: 2d8
    type: Radiant
    uses: 1 / Long Rest (free)
    upcast: The damage increases by 1d8 for each spell slot level above 1.
    desc: The target takes an extra 2d8 Radiant damage from the attack. The damage increases by 1d8 if the target is a Fiend or an Undead.
  - name: Searing Smite
    cost: 1 Bonus Action
    range: Self
    damage: 1d6
    type: Fire
    upcast: All the damage increases by 1d6 for each spell slot level above 1.
    desc: As you hit the target, it takes an extra 1d6 Fire damage from the attack. At the start of each of its turns until the spell ends, the target takes 1d6 Fire damage and then makes a Constitution saving throw. On a failed save, the spell continues.
reactions:
  - name: Stone's Endurance
    cost: Reaction
    uses: 2 / Long Rest
    desc: "Stone's Endurance: When you take damage, you can take a Reaction to roll 1d12. Add your Constitution modifier to the number rolled and reduce the damage by that total."
weapon_mastery:
  - name: Longsword
    desc: Sap
  - name: Shortsword
    desc: Vex
equipment:
  - name: Shield
    quantity: 1
    equipped: true
    attuned: false
    desc: |-
      Weight: 6 lb.
      Cost: 10 GP

      Shield. +2 AC while wielded.
  - name: Crawler Mucus
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Cost: 200 GP

      This poison must be harvested from a dead or incapacitated crawler.
  - name: Magnifying Glass
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Cost: 100 GP

      A Magnifying Glass grants Advantage on any ability check made to appraise or inspect a highly detailed item.
  - name: Vial
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Cost: 1 GP

      A Vial holds up to 4 ounces.
  - name: Longsword
    quantity: 1
    equipped: true
    attuned: false
    desc: |-
      Weight: 3 lb.
      Cost: 15 GP

      Martial Melee Weapon
      1d8 Slashing damage
      Properties: Versatile (1d10)
      Mastery: Sap
  - name: Javelin
    quantity: 6
    equipped: true
    attuned: false
    desc: |-
      Weight: 2 lb.
      Cost: 5 SP

      Simple Melee Weapon
      1d6 Piercing damage
      Properties: Thrown (30/120)
      Mastery: Slow
  - name: Warhammer
    quantity: 1
    equipped: true
    attuned: false
    desc: |-
      Weight: 5 lb.
      Cost: 15 GP

      Martial Melee Weapon
      1d8 Bludgeoning damage
      Properties: Versatile (1d10)
      Mastery: Push
  - name: Backpack
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 5 lb.
      Cost: 2 GP

      A Backpack holds up to 30 pounds within 1 cubic foot. It can also serve as a saddlebag.
  - name: Holy Symbol
    quantity: 1
    equipped: false
    attuned: false
  - name: Rations
    quantity: 7
    equipped: false
    attuned: false
    desc: |-
      Weight: 2 lb.
      Cost: 5 SP

      Rations consist of travel-ready food, including jerky, dried fruit, hardtack, and nuts. See "Malnutrition" in "Rules Glossary" for the risks of not eating.
  - name: Robe
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 4 lb.
      Cost: 1 GP

      A Robe has vocational or ceremonial significance. Some events and locations admit only people wearing a Robe bearing certain colors or symbols.
  - name: Blanket
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 3 lb.
      Cost: 5 SP

      While wrapped in a blanket, you have Advantage on saving throws against extreme cold (see "Gameplay Toolbox").
  - name: Tinderbox
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 1 lb.
      Cost: 5 SP

      A Tinderbox is a small container holding flint, fire steel, and tinder (usually dry cloth soaked in light oil) used to kindle a fire.
  - name: Lamp
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 1 lb.
      Cost: 5 SP

      A Lamp burns Oil as fuel to cast Bright Light in a 15 foot radius and Dim Light for an additional 30 feet.
  - name: Holy Water
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 1 lb.
      Cost: 25 GP

      When you take the Attack action, you can replace one of your attacks with throwing a flask of Holy Water.
  - name: Chain Mail
    quantity: 1
    equipped: true
    attuned: false
    desc: |-
      Weight: 55 lb.
      Cost: 75 GP

      Heavy Armor. AC 16.
      Stealth: Disadvantage.
      Requires Strength 13.
currency:
  - 0
  - 0
  - 0
  - 34
  - 0
heroic_inspiration:
  - name: Heroic Inspiration
    max: 1
    used: 0
hit_dice_spent: 0
---

## Goals
- [ ] 
## Session Notes
- [ ] 
---
<!-- vault-characters:begin — managed, replaced on re-sync -->
```charsheet
version: 1
name: "Atilla the Bloodborn"
ddb_id: "local:5c40eba0-03ef-4579-8f90-2d35d5758875"
race: "Goliath"
background: "Noble"
classes: "Paladin (Oath of Conquest) 3"
level: 3
proficiency_bonus: 2
ac: 11
hp:
  current: 28
  max: 28
  temp: 0
speed: 35
initiative: 1
hit_dice:
  - label: "Paladin"
    formula: "3d10"
abilities:
  - label: "STR"
    score: 15
    mod: 2
  - label: "DEX"
    score: 12
    mod: 1
  - label: "CON"
    score: 14
    mod: 2
  - label: "INT"
    score: 10
    mod: 0
  - label: "WIS"
    score: 12
    mod: 1
  - label: "CHA"
    score: 13
    mod: 1
saves:
  - label: "STR"
    proficient: false
    total: 2
  - label: "DEX"
    proficient: false
    total: 1
  - label: "CON"
    proficient: false
    total: 2
  - label: "INT"
    proficient: false
    total: 0
  - label: "WIS"
    proficient: true
    total: 3
  - label: "CHA"
    proficient: true
    total: 3
skills:
  - name: "Acrobatics"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 1
  - name: "Animal Handling"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 1
  - name: "Arcana"
    ability: "INT"
    proficient: false
    expertise: false
    total: 0
  - name: "Athletics"
    ability: "STR"
    proficient: false
    expertise: false
    total: 2
  - name: "Deception"
    ability: "CHA"
    proficient: false
    expertise: false
    total: 1
  - name: "History"
    ability: "INT"
    proficient: true
    expertise: false
    total: 2
  - name: "Insight"
    ability: "WIS"
    proficient: true
    expertise: false
    total: 3
  - name: "Intimidation"
    ability: "CHA"
    proficient: true
    expertise: false
    total: 3
  - name: "Investigation"
    ability: "INT"
    proficient: false
    expertise: false
    total: 0
  - name: "Medicine"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 1
  - name: "Nature"
    ability: "INT"
    proficient: false
    expertise: false
    total: 0
  - name: "Perception"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 1
  - name: "Performance"
    ability: "CHA"
    proficient: false
    expertise: false
    total: 1
  - name: "Persuasion"
    ability: "CHA"
    proficient: true
    expertise: false
    total: 3
  - name: "Religion"
    ability: "INT"
    proficient: false
    expertise: false
    total: 0
  - name: "Sleight of Hand"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 1
  - name: "Stealth"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 1
  - name: "Survival"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 1
passives:
  perception: 11
  insight: 13
  investigation: 10
spellcasting:
  ability: "CHA"
  mod: 1
  attack: 3
  dc: 11
attacks:
  - name: "Longsword"
    source: "item"
    equipped: true
    range: "melee"
    activation: "action"
    attack: 4
    damage: null
    damageType: null
    properties: []
    swing:
      weapon:
        name: "Longsword"
        itemType: "Melee Weapon"
        category: "martial"
        data:
          properties: []
      twoHanded: false
      sole: false
      ability: "str"
  - name: "Javelin"
    source: "item"
    equipped: true
    range: "melee"
    activation: "action"
    attack: 4
    damage: null
    damageType: null
    properties: []
    swing:
      weapon:
        name: "Javelin"
        itemType: "Melee Weapon"
        category: "simple"
        data:
          properties: []
      twoHanded: false
      sole: false
      ability: "str"
  - name: "Warhammer"
    source: "item"
    equipped: true
    range: "melee"
    activation: "action"
    attack: 4
    damage: null
    damageType: null
    properties: []
    swing:
      weapon:
        name: "Warhammer"
        itemType: "Melee Weapon"
        category: "martial"
        data:
          properties: []
      twoHanded: false
      sole: false
      ability: "str"
  - name: "Unarmed Strike"
    source: "feature"
    equipped: true
    range: "melee"
    activation: "action"
    attack: 4
    damage: "3"
    damageType: "bludgeoning"
    properties: []
feature_dice: []
spells:
  - level: 0
    spells:
      - "Guidance"
      - "Sacred Flame"
  - level: 1
    spells:
      - "Bless"
      - "Divine Smite"
      - "Searing Smite"
      - "Cure Wounds"
avatar: null
subclasses:
  - "Oath of Conquest"
feats:
  - "Skilled"
  - "Dark Bargain"
  - "Blessed Warrior"
spell_slots:
  "1": 3
short_rest_slot_ranks: []
granted_spells:
  - name: "Armor of Agathys"
    id: null
    mode: "prepared"
    source: "Oath of Conquest"
  - name: "Command"
    id: null
    mode: "prepared"
    source: "Oath of Conquest"
  - name: "Divine Smite"
    id: null
    mode: "prepared"
    source: "Paladin's Smite"
  - name: "Guidance"
    id: "guidance"
    mode: "cantrip"
    source: "Blessed Warrior"
    ability: "cha"
  - name: "Sacred Flame"
    id: "sacred-flame"
    mode: "cantrip"
    source: "Blessed Warrior"
    ability: "cha"
class_resources:
  - key: "lay_on_hands"
    name: "Lay on Hands"
    uses: 15
    resets: "long_rest"
    roll: null
    points: true
    unit: "HP"
    detail: "Bonus Action: heal by touch; 5 HP removes the Poisoned condition"
  - key: "paladin_channel_divinity"
    name: "Channel Divinity (Paladin)"
    uses: 2
    resets: "long_rest"
    roll: null
    short_rest_regain: 1
    detail: "Divine Sense"
  - key: "paladins_smite"
    name: "Paladin's Smite"
    uses: 1
    resets: "long_rest"
    roll: null
    detail: "Cast Divine Smite without expending a spell slot"
  - key: "species_goliath_stone_s_endurance"
    name: "Stone's Endurance"
    uses: 2
    resets: "long_rest"
    roll: null
    detail: "Stone's Endurance: When you take damage, you can take a Reaction to roll 1d12. Add your Constitution modifier to the number rolled and reduce the damage by that total."
feature_effects: []
vault_bake:
  effects:
    - type: "weapon_proficiency"
      category: "simple"
      source: "Paladin"
      sourceFeatureId: "paladin"
    - type: "weapon_proficiency"
      category: "martial"
      source: "Paladin"
      sourceFeatureId: "paladin"
    - type: "armor_training"
      category: "light"
      source: "Paladin"
      sourceFeatureId: "paladin"
    - type: "armor_training"
      category: "medium"
      source: "Paladin"
      sourceFeatureId: "paladin"
    - type: "armor_training"
      category: "heavy"
      source: "Paladin"
      sourceFeatureId: "paladin"
    - type: "armor_training"
      category: "shield"
      source: "Paladin"
      sourceFeatureId: "paladin"
    - type: "skill_proficiency"
      skill: "history"
      benefitKey: "overview"
      source: "Skilled"
      sourceFeatureId: "skilled"
      sourceKind: "feat"
    - type: "skill_proficiency"
      skill: "persuasion"
      benefitKey: "overview"
      source: "Skilled"
      sourceFeatureId: "skilled"
      sourceKind: "feat"
    - type: "tool_proficiency"
      tool: "dice-set"
      benefitKey: "overview"
      source: "Skilled"
      sourceFeatureId: "skilled"
      sourceKind: "feat"
    - type: "feature_resource"
      name: "Stone's Endurance"
      uses:
        kind: "proficiency_bonus"
      resets: "long_rest"
      detail: "Stone's Endurance: When you take damage, you can take a Reaction to roll 1d12. Add your Constitution modifier to the number rolled and reduce the damage by that total."
      key: "species_goliath_stone_s_endurance"
      source: "Giant Ancestry (Stone Giant Ancestry)"
      sourceFeatureId: "goliath"
    - mode: "prepared"
      type: "spell_grant"
      spell: "Divine Smite"
      source: "Paladin's Smite"
      sourceFeatureId: "paladin:2:paladin-s-smite"
    - type: "spell_grant"
      mode: "prepared"
      spell: "Divine Smite"
      spellId: null
      source: "Paladin"
      sourceFeatureId: "paladin:additional-spells"
    - type: "spell_grant"
      mode: "prepared"
      spell: "Armor of Agathys"
      spellId: null
      source: "Oath of Conquest"
      sourceFeatureId: "paladin-oath-of-conquest:additional-spells"
    - type: "spell_grant"
      mode: "prepared"
      spell: "Command"
      spellId: null
      source: "Oath of Conquest"
      sourceFeatureId: "paladin-oath-of-conquest:additional-spells"
    - type: "spell_grant"
      mode: "cantrip"
      spell: "Guidance"
      spellId: "guidance"
      ability: "cha"
      benefitKey: "overview"
      source: "Blessed Warrior"
      sourceFeatureId: "blessed-warrior"
      sourceKind: "feat"
    - type: "spell_grant"
      mode: "cantrip"
      spell: "Sacred Flame"
      spellId: "sacred-flame"
      ability: "cha"
      benefitKey: "overview"
      source: "Blessed Warrior"
      sourceFeatureId: "blessed-warrior"
      sourceKind: "feat"
  proficiency_baseline:
    authored: true
    unresolved:
      weapons: []
      armor: []
senses: []
speeds:
  walk: 35
proficiencies:
  armor:
    - "Light Armor"
    - "Medium Armor"
    - "Heavy Armor"
    - "Shields"
  weapons:
    - "Simple"
    - "Martial"
  tools:
    - "Dice set"
  languages:
    - "Common"
    - "Common Sign Language"
    - "Giant"
```
<!-- vault-characters:end -->

## Notes

```vault-character
name: "Atilla the Bloodborn"
avatarUrl: null
race:
  id: "goliath"
  name: "Goliath"
  source: "SRD 5.2.1"
  subrace: null
  size: null
  spellcastingAbility: null
  cantrip: null
  version: "Stone Giant Ancestry"
classes:
  - id: "paladin"
    name: "Paladin"
    source: "SRD 5.2.1"
    level: 3
    subclass:
      id: "paladin-oath-of-conquest"
      name: "Oath of Conquest"
    spellcastingAbility: "cha"
    hit_die: 10
background:
  id: "noble"
  name: "Noble"
  source: "XPHB"
originFeat:
  id: "skilled"
  name: "Skilled"
  source: "SRD 5.2.1"
  choices:
    picks:
      - kind: "skill"
        slug: "history"
      - kind: "skill"
        slug: "persuasion"
      - kind: "tool"
        slug: "dice-set"
backgroundBonuses:
  primary: null
  secondary: null
  mode: "three_ones"
  first: "cha"
  second: "int"
  third: "str"
abilityMethod: "manual"
abilityScores:
  str: 14
  dex: 12
  con: 14
  int: 9
  wis: 12
  cha: 12
saveProficiencies:
  - "wis"
  - "cha"
skillProficiencies:
  - "insight"
  - "intimidation"
  - "history"
  - "persuasion"
skillExpertise: []
feats:
  - id: "dark-bargain"
    name: "Dark Bargain"
    source: "Homebrew"
  - id: "blessed-warrior"
    name: "Blessed Warrior"
    source: "XPHB"
featureChoices:
  feat_dark-bargain:
    type: "feat"
    featId: "dark-bargain"
    featName: "Dark Bargain"
    featSource: "Homebrew"
  ddb:skills:
    - "history"
    - "persuasion"
  paladin:2:fighting-style:
    type: "feat"
    featId: "blessed-warrior"
    featName: "Blessed Warrior"
    featSource: "XPHB"
    choices:
      spellList: "Cleric"
      ability: "cha"
      cantrips:
        - spellId: "guidance"
          spellName: "Guidance"
        - spellId: "sacred-flame"
          spellName: "Sacred Flame"
      spells: []
familiars: []
spells:
  cantrips:
    - id: "guidance"
      name: "Guidance"
      source: "XPHB"
      level: 0
    - id: "sacred-flame"
      name: "Sacred Flame"
      source: "XPHB"
      level: 0
  known:
    - id: "bless"
      name: "Bless"
      source: "XPHB"
      level: 1
    - id: "divine-smite"
      name: "Divine Smite"
      source: "XPHB"
      level: 1
    - id: "searing-smite"
      name: "Searing Smite"
      source: "XPHB"
      level: 1
    - id: "cure-wounds"
      name: "Cure Wounds"
      source: "SRD 5.2.1"
      level: 1
equipment:
  option: null
  choices: {}
  granted: true
hp:
  max: null
  current: null
speed: 35
size: "M"
masteredWeapons:
  - id: "longsword"
    name: "Longsword"
  - id: "shortsword"
    name: "Shortsword"
languages:
  - "Common Sign Language"
  - "Giant"
backgroundTools:
  - "dice-set"
toolReplacements: []
ddbImport:
  ddbId: "161253642"
  convertedAt: "2026-11-28T16:56:17.316Z"
  ddbHp:
    current: 28
    max: 28
  ddbBonusHp: 0
  unmatched: []
  ignoredFeats:
    - "Weapon Mastery"
  finalizedBonusSources: []
```

```vault-vitals
hp:
  damage: 0
  temp: 0
xp: 1100
updated_at: "2026-11-28T16:56:37.264Z"
```

```vault-inventory
currency:
  pp: 0
  gp: 34
  sp: 0
  cp: 0
items:
  - id: "inv-478e57ef-e56a-4769-877b-3ca67a849730"
    quantity: 1
    name: null
    content_item_id: "shield"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: true
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
    updated_at: "2026-11-28T18:08:49.596Z"
  - id: "inv-bc1ca928-7805-46cf-84fe-208513eb9798"
    quantity: 1
    name: null
    content_item_id: "crawler-mucus"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-4f15dcc9-3eb8-4c0c-a7e3-c20e9340547b"
    quantity: 1
    name: null
    content_item_id: "magnifying-glass"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-17bee943-7953-4fa3-b062-09849ece0ed6"
    quantity: 1
    name: null
    content_item_id: "vial"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-f6e6e8f1-7c7a-4fe0-96d6-61dc11fef3b2"
    quantity: 1
    name: null
    content_item_id: "longsword"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: true
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
    updated_at: "2026-11-28T18:09:28.793Z"
  - id: "inv-9f779c3d-baeb-4dd3-8197-a54fdccb41db"
    quantity: 6
    name: null
    content_item_id: "javelin"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: true
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
    updated_at: "2026-11-28T18:09:45.843Z"
  - id: "inv-064a4b0f-29b6-4528-88cc-171917dd9634"
    quantity: 1
    name: null
    content_item_id: "warhammer"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: true
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
    updated_at: "2026-11-28T18:09:47.277Z"
  - id: "inv-d1a2f538-f8a4-45b5-886b-d60d13cb2c93"
    quantity: 1
    name: null
    content_item_id: "backpack"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-aa18621e-36ee-4eba-8508-632c71acb41c"
    quantity: 1
    name: null
    content_item_id: "holy-symbol"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-3602be11-53ca-4afc-8a24-f9488af663b9"
    quantity: 7
    name: null
    content_item_id: "rations"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-35cd1c92-69cb-4c38-86f9-8532ca9e7e16"
    quantity: 1
    name: null
    content_item_id: "robe"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-adc2f51b-bf6b-4aca-9f12-4007110a5001"
    quantity: 1
    name: null
    content_item_id: "blanket"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-ea240f9c-9d16-4b72-b6c8-66a6c9a4d38b"
    quantity: 1
    name: null
    content_item_id: "tinderbox"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-7a416dbb-a466-4504-9a1f-3d755cb83812"
    quantity: 1
    name: null
    content_item_id: "lamp"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-d5c4c3b1-9af0-4167-8e20-9864308fa4e6"
    quantity: 1
    name: null
    content_item_id: "holy-water"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-5cc7de97-d946-4c9d-bfcc-4ffadba35ecf"
    quantity: 1
    name: "Chain Mail"
    content_item_id: "chain-mail"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: true
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
    updated_at: "2026-11-28T18:10:06.710Z"
```
