---
name: Marcus Aurelius Maximus
vc_ddb_id: local:32e36df5-dca5-477a-8565-ab4520c73118
vc_synced: 2026-12-05T12:36:35.975Z
vc_sheet_version: 1
statblock: true
ac: 12
hp: 18
vc_ddb_source: "161294303"
image: atlas-vtt/assets/Knight_1793904621313_y9157p-2.webp
background: Criminal
size: Medium
class_features:
  - name: Spellcasting
    desc: Spellcasting ability is WIS (spell save DC 12, spell attack +4).
  - name: Divine Order
    desc: You have dedicated yourself to one of the following sacred roles of your choice. Protector. Trained for battle, you gain proficiency with Martial weapons and training with Heavy armor. Thaumaturge.
  - name: Cunning Action
    desc: "Your quick thinking and agility allow you to move and act quickly. On your turn, you can take one of the following actions as a Bonus Action: Dash, Disengage, or Hide."
  - name: Expertise
    desc: Expertise is a feature that enhances your use of a skill proficiency.
  - name: Sneak Attack
    desc: You know how to strike subtly and exploit a foe's distraction. Once per turn, you can deal an extra 1d6 damage to one creature you hit with an attack roll if you have Advantage on the roll and the attack uses a Finesse or a Ranged weapon.
  - name: Thieves' Cant
    desc: You picked up various languages in the communities where you plied your roguish talents. You know Thieves' Cant and one other language of your choice, which you choose from the language tables in "Character Creation."
  - name: Weapon Mastery
    desc: Your training with weapons allows you to use the mastery properties of two kinds of weapons of your choice with which you have proficiency, such as Daggers and Shortbows.
species_traits:
  - name: Giant Ancestry (Stone Giant Ancestry)
    desc: "Stone's Endurance: When you take damage, you can take a Reaction to roll 1d12. Add your Constitution modifier to the number rolled and reduce the damage by that total (2 / Long Rest)"
  - name: Large Form
    desc: Starting at character level 5, you can change your size to Large as a Bonus Action if you're in a big enough space. This transformation lasts for 10 minutes or until you end it (no action required).
  - name: Powerful Build
    desc: You have Advantage on any ability check you make to end the Grappled condition. You also count as one size larger when determining your carrying capacity.
feats:
  - name: Alert
    desc: Initiative Proficiency. When you roll Initiative, you can add your Proficiency Bonus to the roll. Initiative Swap. Immediately after you roll Initiative, you can swap your Initiative with the Initiative of one willing ally in the same combat.
  - name: Dark Bargain
spellcasting:
  - name: Guidance
    cost: 1 Action
    range: Touch
    duration: Concentration, 1 minute
    effect: You touch a willing creature and choose a skill. Until the spell ends, the creature adds 1d4 to any ability check using the chosen skill.
  - name: Sacred Flame
    cost: 1 Action
    range: 60 feet
    duration: instantaneous
    effect: Flame-like radiance descends on a creature that you can see within range. The target must succeed on a Dexterity saving throw or take 1d8 Radiant damage. The target gains no benefit from Half Cover or Three-Quarters Cover for this save.
    upcast: The damage increases by 1d8 when you reach levels 5 (2d8), 11 (3d8), and 17 (4d8).
    damage: 1d8
    type: Radiant
  - name: Spare the Dying
    cost: 1 Action
    range: 15 feet
    duration: instantaneous
    effect: Choose a creature within range that has 0 Hit Points and isn't dead. The creature becomes Stable.
    upcast: The range doubles when you reach levels 5 (30 feet), 11 (60 feet), and 17 (120 feet).
tab_2:
  - name: Cure Wounds
    cost: 1 Action
    range: Touch
    duration: instantaneous
    effect: A creature you touch regains a number of Hit Points equal to 2d8 plus your spellcasting ability modifier.
    upcast: The healing increases by 2d8 for each spell slot level above 1.
    damage: 2d8+2
    type: Healing
  - name: Detect Magic
    cost: 1 Action
    range: Self
    duration: Concentration, 10 minutes
    effect: For the duration, you sense the presence of magical effects within 30 feet of yourself.
  - name: Guiding Bolt
    cost: 1 Action
    range: 120 feet
    duration: 1 round
    effect: You hurl a bolt of light toward a creature within range. Make a ranged spell attack against the target. On a hit, it takes 4d6 Radiant damage, and the next attack roll made against it before the end of your next turn has Advantage.
    upcast: The damage increases by 1d6 for each spell slot level above 1.
    damage: 4d6
    type: Radiant
  - name: Healing Word
    cost: 1 Bonus Action
    range: 60 feet
    duration: instantaneous
    effect: A creature of your choice that you can see within range regains Hit Points equal to 2d4 plus your spellcasting ability modifier.
    upcast: The healing increases by 2d4 for each spell slot level above 1.
    damage: 2d4+2
    type: Healing
notes_2: |-
  <!-- fv-sync:begin -->
  ### Armor Class
  - AC 16: Breastplate 14, Dex +2.
  - Fifth Vault listed AC 14; the sheet uses the calculated 16.
  - Carried, not wielded: Shield (+2 AC if wielded).

  ### Quick reference (not shown on the sheet face)
  - **Tool proficiencies:** Smith's tools, Thieves' tools
  - **Spells on the sheet:** Guidance, Sacred Flame, Spare the Dying, Cure Wounds, Detect Magic, Guiding Bolt, Healing Word
  - **Weapon Mastery:** Shortsword (Vex), Scimitar (Nick)

  ### Bonuses the sheet can't apply for you
  - Alert: Initiative Bonus ({"kind":"proficiency_bonus"})

  ### Left as Fifth Vault has them
  - `ac` is already used by Fifth Vault on this note, so the sync did not overwrite it.
  <!-- fv-sync:end -->
tags:
  - character
cssclasses:
  - dnd
  - character
  - class-cleric
  - class-rogue
  - species-goliath
  - tier-1
  - char-marcus
  - race-goliath
atlas_sync_hash: 2dbz7npwuq3
atlas_sync_keys:
  - actions
  - arcana_prof
  - armor_training
  - background
  - bonus_actions
  - class_features
  - class_resources
  - currency
  - deception_prof
  - equipment
  - feats
  - heroic_inspiration
  - hit_dice
  - hit_dice_pool
  - hit_dice_spent
  - initiative
  - insight_prof
  - languages
  - level
  - notes_2
  - passive_insight
  - passive_investigation
  - passive_perception
  - pb
  - reactions
  - religion_prof
  - saves
  - senses
  - size
  - sleight_of_hand_prof
  - slots
  - species
  - species_traits
  - speed
  - spell_attack_bonus
  - spell_save_dc
  - spellcasting
  - spellcasting_ability
  - stats
  - stealth_prof
  - subclass
  - tab_2
  - tool_proficiencies
  - weapon_mastery
  - weapon_proficiencies
  - xp
atlas_brief_v: "1"
atlas-template: character-sheet-dnd-focwhj
vc_atlas_mirror: true
class: Cleric 1 / Rogue 2
species: Goliath
level: 3
xp: 2000
initiative: 6
speed: 35
pb: 2
hit_dice: 1d8 + 2d8
hit_dice_pool:
  - name: Hit Dice (d8)
    max: 1
    used: 0
    reset: long-rest
  - name: Hit Dice (d8)
    max: 2
    used: 0
    reset: long-rest
stats:
  - 9
  - 18
  - 11
  - 14
  - 15
  - 6
saves:
  Wis: 4
  Cha: 0
arcana_prof: ◆
deception_prof: ◆
insight_prof: ❖
religion_prof: ◆
sleight_of_hand_prof: ◆
stealth_prof: ❖
passive_perception: 12
passive_investigation: 12
passive_insight: 16
languages: Common, Dwarvish, Goblin
armor_training: Light Armor, Medium Armor, Shields, Heavy Armor
weapon_proficiencies: Simple Weapons, Martial Weapons
tool_proficiencies: Smith's tools, Thieves' tools
class_resources:
  - name: Stone's Endurance
    max: 2
    used: 1
    reset: long-rest
spellcasting_ability: Wis
spell_save_dc: 12
spell_attack_bonus: 4
slots:
  - name: Level 1
    max: 2
    used: 0
actions:
  - name: Scimitar
    range: 5 ft.
    attack: "+1"
    damage: 1d6+4
    type: Slashing
    text: "*Melee Weapon Attack:* +1 to hit. *Hit:* 1d6+4 Slashing damage. *Nick:* make the extra Light-weapon attack as part of the Attack action instead of as a Bonus Action (once per turn)."
    desc: "Finesse, Light, Mastery: Nick"
  - name: Shortsword
    range: 5 ft.
    attack: "+1"
    damage: 1d6+4
    type: Piercing
    text: "*Melee Weapon Attack:* +1 to hit. *Hit:* 1d6+4 Piercing damage. *Vex:* you have Advantage on your next attack roll against the target before the end of your next turn."
    desc: "Finesse, Light, Mastery: Vex"
  - name: Unarmed Strike
    range: 5 ft.
    attack: "+1"
    damage: "0"
    type: Bludgeoning
    text: "*Melee Weapon Attack:* +1 to hit. *Hit:* 0 Bludgeoning damage."
  - name: Sacred Flame
    range: 60 feet
    attack: DEX Saving Throw
    damage: 1d8
    type: Radiant
    text: "*Dexterity Saving Throw:* DC 12. *Failure:* 1d8 Radiant damage."
    desc: Cantrip, WIS spellcasting.
bonus_actions:
  - name: Healing Word
    cost: 1 Bonus Action
    range: 60 feet
    damage: 2d4+2
    type: Healing
    upcast: The healing increases by 2d4 for each spell slot level above 1.
    desc: A creature of your choice that you can see within range regains Hit Points equal to 2d4 plus your spellcasting ability modifier.
  - name: Cunning Action
    cost: 1 Bonus Action
    desc: "Your quick thinking and agility allow you to move and act quickly. On your turn, you can take one of the following actions as a Bonus Action: Dash, Disengage, or Hide."
reactions:
  - name: Stone's Endurance
    cost: Reaction
    uses: 2 / Long Rest
    desc: "Stone's Endurance: When you take damage, you can take a Reaction to roll 1d12. Add your Constitution modifier to the number rolled and reduce the damage by that total."
weapon_mastery:
  - name: Shortsword
    desc: Vex
  - name: Scimitar
    desc: Nick
equipment:
  - name: Potion of Healing
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 0.5 lb.
      Cost: 50 GP

      This potion is a magic item. As a Bonus Action, you can drink it or administer it to another creature within 5 feet of yourself.
  - name: Spell Scroll
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Cost: 30 GP

      A Spell Scroll (Cantrip) or Spell Scroll (Level 1) is a magic item that bears the words of a cantrip or level 1 spell, respectively, determined by the scroll's…
  - name: Shield
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 6 lb.
      Cost: 10 GP

      Shield. +2 AC while wielded.
  - name: Breastplate
    quantity: 1
    equipped: true
    attuned: false
    desc: |-
      Weight: 20 lb.
      Cost: 400 GP

      Medium Armor. AC 14 + Dex modifier (max 2).
  - name: Papper
    quantity: 8
    equipped: false
    attuned: false
  - name: Scimitar
    quantity: 1
    equipped: true
    attuned: false
    desc: |-
      Weight: 3 lb.
      Cost: 25 GP

      Martial Melee Weapon
      1d6 Slashing damage
      Properties: Finesse, Light
      Mastery: Nick
  - name: Shortsword
    quantity: 1
    equipped: true
    attuned: false
    desc: |-
      Weight: 2 lb.
      Cost: 10 GP

      Martial Melee Weapon
      1d6 Piercing damage
      Properties: Finesse, Light
      Mastery: Vex
  - name: Backpack
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 5 lb.
      Cost: 2 GP

      A Backpack holds up to 30 pounds within 1 cubic foot. It can also serve as a saddlebag.
  - name: Potion of Climbing
    quantity: 2
    equipped: false
    attuned: false
  - name: Spider Fang Nemesis
    quantity: 2
    equipped: false
    attuned: false
  - name: ενα κεφαλι απο το βομο γυναικας
    quantity: 1
    equipped: false
    attuned: false
  - name: Blanket
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 3 lb.
      Cost: 5 SP

      While wrapped in a blanket, you have Advantage on saving throws against extreme cold (see "Gameplay Toolbox").
  - name: Waterskin
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 5 lb.
      Cost: 2 SP

      A Waterskin holds up to 4 pints. If you don't drink sufficient water, you risk dehydration (see "Rules Glossary").
  - name: Rations
    quantity: 6
    equipped: false
    attuned: false
    desc: |-
      Weight: 2 lb.
      Cost: 5 SP

      Rations consist of travel-ready food, including jerky, dried fruit, hardtack, and nuts. See "Malnutrition" in "Rules Glossary" for the risks of not eating.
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
currency:
  - 0
  - 3
  - 0
  - 433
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
name: "Marcus Aurelius Maximus"
ddb_id: "local:32e36df5-dca5-477a-8565-ab4520c73118"
race: "Goliath"
background: "Criminal"
classes: "Cleric 1 / Rogue 2"
level: 3
proficiency_bonus: 2
ac: 14
hp:
  current: 18
  max: 18
  temp: 0
speed: 35
initiative: 6
hit_dice:
  - label: "Cleric"
    formula: "1d8"
  - label: "Rogue"
    formula: "2d8"
abilities:
  - label: "STR"
    score: 9
    mod: -1
  - label: "DEX"
    score: 18
    mod: 4
  - label: "CON"
    score: 11
    mod: 0
  - label: "INT"
    score: 14
    mod: 2
  - label: "WIS"
    score: 15
    mod: 2
  - label: "CHA"
    score: 6
    mod: -2
saves:
  - label: "STR"
    proficient: false
    total: -1
  - label: "DEX"
    proficient: false
    total: 4
  - label: "CON"
    proficient: false
    total: 0
  - label: "INT"
    proficient: false
    total: 2
  - label: "WIS"
    proficient: true
    total: 4
  - label: "CHA"
    proficient: true
    total: 0
skills:
  - name: "Acrobatics"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 4
  - name: "Animal Handling"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 2
  - name: "Arcana"
    ability: "INT"
    proficient: true
    expertise: false
    total: 4
  - name: "Athletics"
    ability: "STR"
    proficient: false
    expertise: false
    total: -1
  - name: "Deception"
    ability: "CHA"
    proficient: true
    expertise: false
    total: 0
  - name: "History"
    ability: "INT"
    proficient: false
    expertise: false
    total: 2
  - name: "Insight"
    ability: "WIS"
    proficient: true
    expertise: true
    total: 6
  - name: "Intimidation"
    ability: "CHA"
    proficient: false
    expertise: false
    total: -2
  - name: "Investigation"
    ability: "INT"
    proficient: false
    expertise: false
    total: 2
  - name: "Medicine"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 2
  - name: "Nature"
    ability: "INT"
    proficient: false
    expertise: false
    total: 2
  - name: "Perception"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 2
  - name: "Performance"
    ability: "CHA"
    proficient: false
    expertise: false
    total: -2
  - name: "Persuasion"
    ability: "CHA"
    proficient: false
    expertise: false
    total: -2
  - name: "Religion"
    ability: "INT"
    proficient: true
    expertise: false
    total: 4
  - name: "Sleight of Hand"
    ability: "DEX"
    proficient: true
    expertise: false
    total: 6
  - name: "Stealth"
    ability: "DEX"
    proficient: true
    expertise: true
    total: 8
  - name: "Survival"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 2
passives:
  perception: 12
  insight: 16
  investigation: 12
spellcasting:
  ability: "WIS"
  mod: 2
  attack: 4
  dc: 12
attacks:
  - name: "Scimitar"
    source: "item"
    equipped: true
    range: "melee"
    activation: "action"
    attack: 1
    damage: null
    damageType: null
    properties: []
    swing:
      weapon:
        name: "Scimitar"
        itemType: "Melee Weapon"
        category: "martial"
        data:
          properties: []
      twoHanded: false
      sole: false
      ability: "str"
  - name: "Shortsword"
    source: "item"
    equipped: true
    range: "melee"
    activation: "action"
    attack: 1
    damage: null
    damageType: null
    properties: []
    swing:
      weapon:
        name: "Shortsword"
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
    attack: 1
    damage: "0"
    damageType: "bludgeoning"
    properties: []
feature_dice:
  - name: "Sneak Attack"
    formula: "1d6"
    activation: null
spells:
  - level: 0
    spells:
      - "Guidance"
      - "Sacred Flame"
      - "Spare the Dying"
  - level: 1
    spells:
      - "Cure Wounds"
      - "Detect Magic"
      - "Guiding Bolt"
      - "Healing Word"
avatar: null
subclasses: []
feats:
  - "Alert"
  - "Alert"
  - "Dark Bargain"
spell_slots:
  "1": 2
short_rest_slot_ranks: []
class_resources:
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
      source: "Cleric"
      sourceFeatureId: "cleric"
    - type: "armor_training"
      category: "light"
      source: "Cleric"
      sourceFeatureId: "cleric"
    - type: "armor_training"
      category: "medium"
      source: "Cleric"
      sourceFeatureId: "cleric"
    - type: "armor_training"
      category: "shield"
      source: "Cleric"
      sourceFeatureId: "cleric"
    - type: "armor_training"
      category: "light"
      source: "Rogue"
      sourceFeatureId: "rogue"
    - type: "tool_proficiency"
      tool: "thieves-tools"
      source: "Rogue"
      sourceFeatureId: "rogue"
    - type: "initiative_bonus"
      amount:
        kind: "proficiency_bonus"
      source: "Alert"
      sourceFeatureId: "alert"
      sourceKind: "feat"
      benefitKey: "initiative_proficiency"
    - type: "feature_resource"
      name: "Stone's Endurance"
      uses:
        kind: "proficiency_bonus"
      resets: "long_rest"
      detail: "Stone's Endurance: When you take damage, you can take a Reaction to roll 1d12. Add your Constitution modifier to the number rolled and reduce the damage by that total."
      key: "species_goliath_stone_s_endurance"
      source: "Giant Ancestry (Stone Giant Ancestry)"
      sourceFeatureId: "goliath"
    - type: "armor_training"
      category: "heavy"
      source: "Protector"
      sourceFeatureId: "cleric:1:protector"
    - type: "weapon_proficiency"
      category: "martial"
      source: "Protector"
      sourceFeatureId: "cleric:1:protector"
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
    - "Shields"
    - "Heavy Armor"
  weapons:
    - "Simple"
    - "Martial"
  tools:
    - "Smith's tools"
    - "Thieves' tools"
  languages:
    - "Common"
    - "Dwarvish"
    - "Goblin"
```
<!-- vault-characters:end -->

## Notes

```vault-character
name: "Marcus Aurelius Maximus"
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
  - id: "cleric"
    name: "Cleric"
    source: "SRD 5.2.1"
    level: 1
    subclass: null
    spellcastingAbility: "wis"
    hit_die: 8
  - id: "rogue"
    name: "Rogue"
    source: "SRD 5.2.1"
    level: 2
    subclass: null
    spellcastingAbility: null
    hit_die: 8
background:
  id: "criminal"
  name: "Criminal"
  source: "SRD 5.2.1"
originFeat:
  id: "alert"
  name: "Alert"
  source: "SRD 5.2.1"
  choices: null
backgroundBonuses:
  mode: "three_ones"
  primary: null
  secondary: null
  first: "con"
  second: "dex"
  third: "int"
abilityMethod: "manual"
abilityScores:
  str: 9
  dex: 17
  con: 10
  int: 13
  wis: 15
  cha: 6
saveProficiencies:
  - "wis"
  - "cha"
skillProficiencies:
  - "insight"
  - "religion"
  - "arcana"
  - "sleight_of_hand"
  - "stealth"
  - "deception"
skillExpertise:
  - "insight"
  - "stealth"
feats:
  - id: "alert"
    name: "Alert"
    source: "SRD 5.2.1"
  - id: "dark-bargain"
    name: "Dark Bargain"
    source: "Homebrew"
featureChoices:
  feat_alert:
    type: "feat"
    featId: "alert"
    featName: "Alert"
    featSource: "SRD 5.2.1"
  feat_dark-bargain:
    type: "feat"
    featId: "dark-bargain"
    featName: "Dark Bargain"
    featSource: "Homebrew"
  ddb:expertise:
    type: "expertise"
    skills:
      - "insight"
      - "stealth"
  ddb:skills:
    - "arcana"
    - "sleight_of_hand"
    - "stealth"
  cleric:1:divine-order:
    type: "feature_option"
    label: "Divine Order"
    optionId: "cleric:1:protector"
    optionName: "Protector"
    optionDescription: "Trained for battle, you gain proficiency with Martial weapons and training with Heavy armor."
  rogue:multiclass:skills:
    - "deception"
familiars: []
spells:
  cantrips:
    - id: "guidance"
      name: "Guidance"
      source: "SRD 5.2.1"
      level: 0
    - id: "sacred-flame"
      name: "Sacred Flame"
      source: "SRD 5.2.1"
      level: 0
    - id: "spare-the-dying"
      name: "Spare the Dying"
      source: "SRD 5.2.1"
      level: 0
  known:
    - id: "cure-wounds"
      name: "Cure Wounds"
      source: "SRD 5.2.1"
      level: 1
    - id: "detect-magic"
      name: "Detect Magic"
      source: "SRD 5.2.1"
      level: 1
    - id: "guiding-bolt"
      name: "Guiding Bolt"
      source: "SRD 5.2.1"
      level: 1
    - id: "healing-word"
      name: "Healing Word"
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
  - id: "shortsword"
    name: "Shortsword"
  - id: "scimitar"
    name: "Scimitar"
languages:
  - "Dwarvish"
  - "Goblin"
backgroundTools:
  - "thieves-tools"
  - "smiths-tools"
toolReplacements:
  - "smiths-tools"
ddbImport:
  ddbId: "161294303"
  convertedAt: "2026-11-28T15:38:54.673Z"
  ddbHp:
    current: 21
    max: 21
  ddbBonusHp: 0
  unmatched: []
  ignoredFeats:
    - "Criminal Ability Score Improvements"
    - "Weapon Mastery"
  finalizedBonusSources: []
```

```vault-vitals
hp:
  damage: 0
  temp: 0
xp: 2000
updated_at: "2026-11-28T16:56:37.287Z"
```

```vault-inventory
currency:
  pp: 0
  gp: 433
  sp: 3
  cp: 0
items:
  - id: "inv-25ef665f-b19b-4ef0-b6ca-cb0c4962d089"
    quantity: 1
    name: null
    content_item_id: null
    magic_item_id: "potion-of-healing"
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-7dd393c2-477b-4368-b4d4-9799deae9ada"
    quantity: 1
    name: null
    content_item_id: null
    magic_item_id: "spell-scroll"
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-8edd082f-a4a4-486f-ab8d-847cdf4fcc67"
    quantity: 1
    name: null
    content_item_id: "shield"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
    updated_at: "2026-11-28T19:48:00.565Z"
  - id: "inv-85c382c5-1ce7-4f8c-a8d6-c1360d1e1ce4"
    quantity: 1
    name: null
    content_item_id: "breastplate"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: true
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
    updated_at: "2026-11-28T19:48:08.929Z"
  - id: "inv-0fe80b59-d4a2-4470-baba-548198d0f127"
    quantity: 8
    name: null
    content_item_id: "papper"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-f121f3ca-71c4-42be-a7b5-df581fa6a2e7"
    quantity: 1
    name: null
    content_item_id: "scimitar"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: true
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
    updated_at: "2026-11-28T19:48:15.613Z"
  - id: "inv-e33e44b5-840d-4362-8206-a8baf914cda1"
    quantity: 1
    name: null
    content_item_id: "shortsword"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: true
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
    updated_at: "2026-11-28T19:48:16.699Z"
  - id: "inv-66551bfd-da48-4f29-8f2c-9f8c712167b1"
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
  - id: "inv-bbad13be-ae88-4973-8444-698645a4e270"
    quantity: 2
    name: null
    content_item_id: null
    magic_item_id: "potion-of-climbing"
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-99926c42-9c12-473c-b968-07a6b9c02941"
    quantity: 2
    name: null
    content_item_id: "spider-fang-nemesis"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-9ce5a903-88f9-4917-8c37-51e39b9a193b"
    quantity: 1
    name: "ενα κεφαλι απο το βομο γυναικας"
    content_item_id: null
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-5b57d8b1-2513-42b0-9f98-d0ef93ab7591"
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
  - id: "inv-8339b0d5-d762-4c08-9ede-dbfa4c2a7c5a"
    quantity: 1
    name: null
    content_item_id: "waterskin"
    magic_item_id: null
    component_id: null
    essence_id: null
    base_content_item_id: null
    equipped: false
    attuned: false
    loadout_slot: null
    switch_mode: null
    custom_name: null
  - id: "inv-ff18ba54-865d-4818-b256-05d716fd815e"
    quantity: 6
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
  - id: "inv-c09dbc46-9c56-40d4-8bb0-2bab24d64fa0"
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
  - id: "inv-18191afc-b68d-4708-89ac-9098671f86b9"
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
  - id: "inv-999a3ca8-f192-4e55-851d-470010672493"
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
```
