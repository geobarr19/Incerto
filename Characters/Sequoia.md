---
name: Sequoia
vc_ddb_id: local:b9ad8fc2-a04f-46bc-8518-e906d4cebcd7
vc_synced: 2026-11-28T18:00:42.291Z
vc_sheet_version: 1
statblock: true
ac: 12
hp: 20
vc_ddb_source: "161254295"
image: atlas-vtt/assets/Sequoia_1791394162755_13gkb5.webp
atlas-template: character-sheet-dnd-focwhj
vc_atlas_mirror: true
class: Wizard
species: Human
background: Sage
subclass: Evoker
level: 3
xp: 1400
size: Medium
initiative: 2
speed: 30
pb: 2
hit_dice: 3d6
hit_dice_pool:
  - name: Hit Dice (d6)
    max: 3
    used: 0
    reset: long-rest
stats:
  - 9
  - 14
  - 15
  - 16
  - 11
  - 13
saves:
  Int: 5
  Wis: 2
arcana_prof: ◆
history_prof: ◆
insight_prof: ◆
investigation_prof: ◆
passive_perception: 10
passive_investigation: 15
passive_insight: 12
languages: Common
weapon_proficiencies: Simple Weapons
class_resources:
  - name: Arcane Recovery
    max: 1
    used: 0
    reset: long-rest
class_features:
  - name: Spellcasting
    desc: Spellcasting ability is INT (spell save DC 13, spell attack +5).
  - name: Arcane Recovery
    desc: Recover up to 2 slot levels (none above level 5) on a Short Rest.
  - name: Ritual Adept
    desc: You can cast any spell as a Ritual if that spell has the Ritual tag and the spell is in your spellbook. You needn't have the spell prepared, but you must read from the book to cast a spell in this way.
  - name: Scholar
    desc: "While studying magic, you also specialized in another field of study. Choose one of the following skills in which you have proficiency: Arcana, History, Investigation, Medicine, Nature, or Religion. You have Expertise in the chosen skill."
  - name: Evocation Savant
    desc: Choose two Wizard spells from the Evocation school, each of which must be no higher than level 2, and add them to your spellbook for free.
  - name: Potent Cantrip
    desc: Your damaging cantrips affect even creatures that avoid the brunt of the effect.
species_traits:
  - name: Resourceful
    desc: You gain Heroic Inspiration whenever you finish a Long Rest.
  - name: Skillful
    desc: You gain proficiency in one skill of your choice.
  - name: Versatile
    desc: You gain an Origin feat of your choice (see "Feats"). Skilled is recommended.
feats:
  - name: Dark Bargain
  - name: Hero's Journey Boon
spellcasting_ability: Int
spell_save_dc: 13
spell_attack_bonus: 5
spellcasting:
  - name: Light
    cost: 1 Action
    range: Touch
    duration: 1 hour
    effect: You touch one Large or smaller object that isn't being worn or carried by someone else. Until the spell ends, the object sheds Bright Light in a 20-foot radius and Dim Light for an additional 20 feet. The light can be colored as you like.
  - name: Mold Earth
    cost: Action
    duration: Instantaneous
    effect: "*Transmutation Cantrip*"
  - name: Poison Spray
    cost: 1 Action
    range: 30 feet
    duration: instantaneous
    effect: You spray toxic mist at a creature within range. Make a ranged spell attack against the target. On a hit, the target takes 1d12 Poison damage.
    upcast: The damage increases by 1d12 when you reach levels 5 (2d12), 11 (3d12), and 17 (4d12).
    damage: 1d12
    type: Poison
tab_2:
  - name: Burning Hands
    cost: 1 Action
    range: Self
    duration: instantaneous
    effect: A thin sheet of flames shoots forth from you. Each creature in a 15-foot Cone makes a Dexterity saving throw, taking 3d6 Fire damage on a failed save or half as much damage on a successful one.
    upcast: The damage increases by 1d6 for each spell slot level above 1.
    damage: 3d6
    type: Fire
  - name: Charm Person
    cost: 1 Action
    range: 30 feet
    duration: 1 hour
    effect: One Humanoid you can see within range makes a Wisdom saving throw. It does so with Advantage if you or your allies are fighting it. On a failed save, the target has the Charmed condition until the spell ends or until you or your allies damage it.
    upcast: You can target one additional creature for each spell slot level above 1.
  - name: Comprehend Languages
    cost: 1 Action
    range: Self
    duration: 1 hour
    effect: For the duration, you understand the literal meaning of any language that you hear or see signed. You also understand any written language that you see, but you must be touching the surface on which the words are written.
  - name: Earth Tremor
    cost: Action
    duration: Instantaneous
    effect: "*Level 1 Evocation*"
slots:
  - name: Level 1
    max: 4
    used: 0
  - name: Level 2
    max: 2
    used: 0
actions:
  - name: Unarmed Strike
    range: 5 ft.
    attack: "+1"
    damage: "0"
    type: Bludgeoning
    text: "*Melee Weapon Attack:* +1 to hit. *Hit:* 0 Bludgeoning damage."
  - name: Quarterstaff
    range: 5 ft.
    attack: "+1"
    damage: 1d6-1
    type: Bludgeoning
    text: "*Melee Weapon Attack:* +1 to hit. *Hit:* 1d6-1 Bludgeoning damage (1d8-1 two-handed)."
    desc: Versatile (1d8)
  - name: Poison Spray
    range: 30 feet
    attack: "+5"
    damage: 1d12
    type: Poison
    text: "*Ranged Spell Attack:* +5 to hit. *Hit:* 1d12 Poison damage."
    desc: Cantrip, INT spellcasting.
equipment:
  - name: Wand of Burning Hands
    quantity: 1
    equipped: false
    attuned: false
  - name: Quarterstaff
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 4 lb.
      Cost: 2 SP

      Simple Melee Weapon
      1d6 Bludgeoning damage
      Properties: Versatile (1d8)
      Mastery: Topple
  - name: Backpack
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 5 lb.
      Cost: 2 GP

      A Backpack holds up to 30 pounds within 1 cubic foot. It can also serve as a saddlebag.
  - name: Clothes Common
    quantity: 1
    equipped: false
    attuned: false
  - name: Component Pouch
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 2 lb.
      Cost: 25 GP

      A Component Pouch is watertight and filled with compartments that hold all the free Material components of your spells.
  - name: Spellbook
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 3 lb.
      Cost: 50 GP

      Essential for wizards, a spellbook is a leather-­‐‑bound tome with 100 blank vellum pages suitable for recording spells.
  - name: Spell Scroll
    quantity: 4
    equipped: false
    attuned: false
    desc: |-
      Cost: 30 GP

      A Spell Scroll (Cantrip) or Spell Scroll (Level 1) is a magic item that bears the words of a cantrip or level 1 spell, respectively, determined by the scroll's…
  - name: Ink
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Cost: 10 GP

      Ink comes in a 1-ounce bottle, which provides enough ink to write about 500 pages.
  - name: Ink Pen
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Cost: 2 CP

      Using Ink, an Ink Pen is used to write or draw.
  - name: Bedroll
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 7 lb.
      Cost: 1 GP

      A Bedroll sleeps one Small or Medium creature. While in a Bedroll, you automatically succeed on saving throws against extreme cold (see "Gameplay Toolbox").
  - name: Lantern Hooded
    quantity: 1
    equipped: false
    attuned: false
  - name: Mess Kit
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 1 lb.
      Cost: 2 SP

      This tin box contains a cup and simple cutlery. The box clamps together, and one side can be used as a cooking pan and the other as a plate or shallow bowl.
  - name: Rations
    quantity: 10
    equipped: false
    attuned: false
    desc: |-
      Weight: 2 lb.
      Cost: 5 SP

      Rations consist of travel-ready food, including jerky, dried fruit, hardtack, and nuts. See "Malnutrition" in "Rules Glossary" for the risks of not eating.
  - name: Rope Hempen 50 Feet
    quantity: 1
    equipped: false
    attuned: false
  - name: Tinderbox
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 1 lb.
      Cost: 5 SP

      A Tinderbox is a small container holding flint, fire steel, and tinder (usually dry cloth soaked in light oil) used to kindle a fire.
  - name: Waterskin
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 5 lb.
      Cost: 2 SP

      A Waterskin holds up to 4 pints. If you don't drink sufficient water, you risk dehydration (see "Rules Glossary").
  - name: Henbane
    quantity: 1
    equipped: false
    attuned: false
  - name: Spices
    quantity: 1
    equipped: false
    attuned: false
  - name: Crab Craws
    quantity: 1
    equipped: false
    attuned: false
  - name: Cereal
    quantity: 1
    equipped: false
    attuned: false
  - name: Spider Acid
    quantity: 1
    equipped: false
    attuned: false
currency:
  - 0
  - 16
  - 0
  - 34
  - 0
heroic_inspiration:
  - name: Heroic Inspiration
    max: 1
    used: 0
hit_dice_spent: 0
notes_2: |-
  <!-- fv-sync:begin -->
  ### Armor Class
  - AC 12 (Fifth Vault's value; no armor or shield is equipped).

  ### Quick reference (not shown on the sheet face)
  - **Spells on the sheet:** Light, Mold Earth, Poison Spray, Burning Hands, Charm Person, Comprehend Languages, Earth Tremor

  ### Spellbook, not prepared
  - Level 1: Feather Fall, Find Familiar, Floating Disk, Fog Cloud, Grease, Identify, Silent Image, Sleep, Thunderwave
  - Level 2: Blindness/Deafness, Darkvision, Detect Thoughts, Dragon's Breath, Dust Devil, Flaming Sphere, Gust of Wind, Invisibility, Locate Object, Mind Spike, Mirror Image, Misty Step, Phantasmal Force, Ray of Enfeeblement, Rope Trick, Shatter, Spider Climb, Suggestion, Warding Wind, Web
  <!-- fv-sync:end -->
tags:
  - character
cssclasses:
  - dnd
  - character
  - class-wizard
  - species-human
  - tier-1
  - char-sequoia
  - race-human
atlas_sync_hash: ors8zhtbo9
atlas_sync_keys:
  - actions
  - arcana_prof
  - armor_training
  - background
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
  - investigation_prof
  - languages
  - level
  - notes_2
  - passive_insight
  - passive_investigation
  - passive_perception
  - pb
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
  - weapon_proficiencies
  - xp
atlas_brief_v: "1"
---
## Goals
- [ ] 
## Session Notes
- [ ] 
---
<!-- vault-characters:begin — managed, replaced on re-sync -->
```charsheet
version: 1
name: "Sequoia"
ddb_id: "local:b9ad8fc2-a04f-46bc-8518-e906d4cebcd7"
race: "Human"
background: "Sage"
classes: "Wizard (Evoker) 3"
level: 3
proficiency_bonus: 2
ac: 12
hp:
  current: 20
  max: 20
  temp: 0
speed: 30
initiative: 2
hit_dice:
  - label: "Wizard"
    formula: "3d6"
abilities:
  - label: "STR"
    score: 9
    mod: -1
  - label: "DEX"
    score: 14
    mod: 2
  - label: "CON"
    score: 15
    mod: 2
  - label: "INT"
    score: 16
    mod: 3
  - label: "WIS"
    score: 11
    mod: 0
  - label: "CHA"
    score: 13
    mod: 1
saves:
  - label: "STR"
    proficient: false
    total: -1
  - label: "DEX"
    proficient: false
    total: 2
  - label: "CON"
    proficient: false
    total: 2
  - label: "INT"
    proficient: true
    total: 5
  - label: "WIS"
    proficient: true
    total: 2
  - label: "CHA"
    proficient: false
    total: 1
skills:
  - name: "Acrobatics"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 2
  - name: "Animal Handling"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 0
  - name: "Arcana"
    ability: "INT"
    proficient: true
    expertise: false
    total: 5
  - name: "Athletics"
    ability: "STR"
    proficient: false
    expertise: false
    total: -1
  - name: "Deception"
    ability: "CHA"
    proficient: false
    expertise: false
    total: 1
  - name: "History"
    ability: "INT"
    proficient: true
    expertise: false
    total: 5
  - name: "Insight"
    ability: "WIS"
    proficient: true
    expertise: false
    total: 2
  - name: "Intimidation"
    ability: "CHA"
    proficient: false
    expertise: false
    total: 1
  - name: "Investigation"
    ability: "INT"
    proficient: true
    expertise: false
    total: 5
  - name: "Medicine"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 0
  - name: "Nature"
    ability: "INT"
    proficient: false
    expertise: false
    total: 3
  - name: "Perception"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 0
  - name: "Performance"
    ability: "CHA"
    proficient: false
    expertise: false
    total: 1
  - name: "Persuasion"
    ability: "CHA"
    proficient: false
    expertise: false
    total: 1
  - name: "Religion"
    ability: "INT"
    proficient: false
    expertise: false
    total: 3
  - name: "Sleight of Hand"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 2
  - name: "Stealth"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 2
  - name: "Survival"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 0
passives:
  perception: 10
  insight: 12
  investigation: 15
spellcasting:
  ability: "INT"
  mod: 3
  attack: 5
  dc: 13
attacks:
  - name: "Unarmed Strike"
    source: "feature"
    equipped: true
    range: "melee"
    activation: "action"
    attack: 1
    damage: "0"
    damageType: "bludgeoning"
    properties: []
feature_dice: []
spells:
  - level: 0
    spells:
      - "Light"
      - "Mold Earth"
      - "Poison Spray"
  - level: 1
    spells:
      - "Burning Hands"
      - "Charm Person"
      - "Comprehend Languages"
      - "Earth Tremor"
      - "Feather Fall"
      - "Find Familiar"
      - "Floating Disk"
      - "Fog Cloud"
      - "Grease"
      - "Identify"
      - "Silent Image"
      - "Sleep"
      - "Thunderwave"
  - level: 2
    spells:
      - "Blindness/Deafness"
      - "Darkvision"
      - "Detect Thoughts"
      - "Dragon's Breath"
      - "Dust Devil"
      - "Flaming Sphere"
      - "Gust of Wind"
      - "Invisibility"
      - "Locate Object"
      - "Mind Spike"
      - "Mirror Image"
      - "Misty Step"
      - "Phantasmal Force"
      - "Ray of Enfeeblement"
      - "Rope Trick"
      - "Shatter"
      - "Spider Climb"
      - "Suggestion"
      - "Warding Wind"
      - "Web"
avatar: null
subclasses:
  - "Evoker"
feats:
  - "Dark Bargain"
  - "Hero's Journey Boon"
spell_slots:
  "1": 4
  "2": 2
short_rest_slot_ranks: []
class_resources:
  - key: "arcane_recovery"
    name: "Arcane Recovery"
    uses: 1
    resets: "long_rest"
    roll: null
    detail: "Recover up to 2 slot levels (none above level 5) on a Short Rest"
feature_effects: []
vault_bake:
  effects:
    - type: "weapon_proficiency"
      category: "simple"
      source: "Wizard"
      sourceFeatureId: "wizard"
  proficiency_baseline:
    authored: true
    unresolved:
      weapons: []
      armor: []
senses: []
speeds:
  walk: 30
proficiencies:
  armor: []
  weapons:
    - "Simple"
  tools: []
  languages:
    - "Common"
```
<!-- vault-characters:end -->

## Notes

```vault-character
name: "Sequoia"
avatarUrl: null
race:
  id: "human"
  name: "Human"
  source: "SRD 5.2.1"
  subrace: null
  size: null
  spellcastingAbility: null
  cantrip: null
  version: null
classes:
  - id: "wizard"
    name: "Wizard"
    source: "SRD 5.2.1"
    level: 3
    subclass:
      id: "wizard-evoker"
      name: "Evoker"
    spellcastingAbility: "int"
    hit_die: 6
background:
  id: "sage"
  name: "Sage"
  source: "SRD 5.2.1"
originFeat: null
backgroundBonuses:
  primary: null
  secondary: null
abilityMethod: "manual"
abilityScores:
  str: 9
  dex: 14
  con: 15
  int: 16
  wis: 11
  cha: 13
saveProficiencies:
  - "int"
  - "wis"
skillProficiencies:
  - "arcana"
  - "history"
  - "insight"
  - "investigation"
skillExpertise: []
feats:
  - id: "dark-bargain"
    name: "Dark Bargain"
    source: "Homebrew"
  - id: "heros-journey-boon"
    name: "Hero's Journey Boon"
    source: "Homebrew"
featureChoices:
  feat_dark-bargain:
    type: "feat"
    featId: "dark-bargain"
    featName: "Dark Bargain"
    featSource: "Homebrew"
  feat_heros-journey-boon:
    type: "feat"
    featId: "heros-journey-boon"
    featName: "Hero's Journey Boon"
    featSource: "Homebrew"
  ddb:skills:
    - "insight"
    - "investigation"
familiars: []
spells:
  cantrips:
    - id: "light"
      name: "Light"
      source: "SRD 5.2.1"
      level: 0
    - id: "mold-earth"
      name: "Mold Earth"
      source: "Homebrew"
      level: 0
    - id: "poison-spray"
      name: "Poison Spray"
      source: "SRD 5.2.1"
      level: 0
  known:
    - id: "burning-hands"
      name: "Burning Hands"
      source: "SRD 5.2.1"
      level: 1
    - id: "charm-person"
      name: "Charm Person"
      source: "SRD 5.2.1"
      level: 1
    - id: "comprehend-languages"
      name: "Comprehend Languages"
      source: "SRD 5.2.1"
      level: 1
    - id: "earth-tremor"
      name: "Earth Tremor"
      source: "Homebrew"
      level: 1
    - id: "feather-fall"
      name: "Feather Fall"
      source: "SRD 5.2.1"
      level: 1
    - id: "find-familiar"
      name: "Find Familiar"
      source: "SRD 5.2.1"
      level: 1
    - id: "floating-disk"
      name: "Floating Disk"
      source: "SRD 5.2.1"
      level: 1
    - id: "fog-cloud"
      name: "Fog Cloud"
      source: "SRD 5.2.1"
      level: 1
    - id: "grease"
      name: "Grease"
      source: "SRD 5.2.1"
      level: 1
    - id: "identify"
      name: "Identify"
      source: "SRD 5.2.1"
      level: 1
    - id: "silent-image"
      name: "Silent Image"
      source: "SRD 5.2.1"
      level: 1
    - id: "sleep"
      name: "Sleep"
      source: "SRD 5.2.1"
      level: 1
    - id: "thunderwave"
      name: "Thunderwave"
      source: "SRD 5.2.1"
      level: 1
    - id: "blindness-deafness"
      name: "Blindness/Deafness"
      source: "SRD 5.2.1"
      level: 2
    - id: "darkvision"
      name: "Darkvision"
      source: "SRD 5.2.1"
      level: 2
    - id: "detect-thoughts"
      name: "Detect Thoughts"
      source: "SRD 5.2.1"
      level: 2
    - id: "dragons-breath"
      name: "Dragon's Breath"
      source: "SRD 5.2.1"
      level: 2
    - id: "dust-devil"
      name: "Dust Devil"
      source: "Homebrew"
      level: 2
    - id: "flaming-sphere"
      name: "Flaming Sphere"
      source: "SRD 5.2.1"
      level: 2
    - id: "gust-of-wind"
      name: "Gust of Wind"
      source: "SRD 5.2.1"
      level: 2
    - id: "invisibility"
      name: "Invisibility"
      source: "SRD 5.2.1"
      level: 2
    - id: "locate-object"
      name: "Locate Object"
      source: "SRD 5.2.1"
      level: 2
    - id: "mind-spike"
      name: "Mind Spike"
      source: "SRD 5.2.1"
      level: 2
    - id: "mirror-image"
      name: "Mirror Image"
      source: "SRD 5.2.1"
      level: 2
    - id: "misty-step"
      name: "Misty Step"
      source: "SRD 5.2.1"
      level: 2
    - id: "phantasmal-force"
      name: "Phantasmal Force"
      source: "SRD 5.2.1"
      level: 2
    - id: "ray-of-enfeeblement"
      name: "Ray of Enfeeblement"
      source: "SRD 5.2.1"
      level: 2
    - id: "rope-trick"
      name: "Rope Trick"
      source: "SRD 5.2.1"
      level: 2
    - id: "shatter"
      name: "Shatter"
      source: "SRD 5.2.1"
      level: 2
    - id: "spider-climb"
      name: "Spider Climb"
      source: "SRD 5.2.1"
      level: 2
    - id: "suggestion"
      name: "Suggestion"
      source: "SRD 5.2.1"
      level: 2
    - id: "warding-wind"
      name: "Warding Wind"
      source: "Homebrew"
      level: 2
    - id: "web"
      name: "Web"
      source: "SRD 5.2.1"
      level: 2
  prepared:
    - "burning-hands"
    - "charm-person"
    - "comprehend-languages"
    - "earth-tremor"
equipment:
  option: null
  choices: {}
  granted: true
hp:
  max: null
  current: null
speed: 30
size: null
masteredWeapons: []
languages: []
backgroundTools: []
toolReplacements: []
ddbImport:
  ddbId: "161254295"
  convertedAt: "2026-11-28T15:35:16.966Z"
  ddbHp:
    current: 20
    max: 20
  ddbBonusHp: 0
  unmatched: []
  ignoredFeats: []
  finalizedBonusSources: []
```

```vault-vitals
hp:
  damage: 0
  temp: 0
spell_slots_used:
  "1": 1
xp: 1400
updated_at: "2026-11-28T19:18:01.266Z"
```

```vault-inventory
currency:
  pp: 0
  gp: 34
  sp: 16
  cp: 0
items:
  - id: "inv-a8ee8699-754b-4246-86e3-bd116acb87c4"
    quantity: 1
    content_item_id: "wand-of-burning-hands"
    equipped: false
    attuned: false
  - id: "inv-38668418-e90d-4d84-b785-a6455182d7c1"
    quantity: 1
    content_item_id: "quarterstaff"
    equipped: false
    attuned: false
  - id: "inv-2c20dc82-ffd2-4309-af7f-233052de2e9c"
    quantity: 1
    content_item_id: "backpack"
    equipped: false
    attuned: false
  - id: "inv-5d78ede8-2490-4700-9fbb-064ddf59c062"
    quantity: 1
    content_item_id: "clothes-common"
    equipped: false
    attuned: false
  - id: "inv-183295f4-5a1e-42f7-b37c-34f43f368e49"
    quantity: 1
    content_item_id: "component-pouch"
    equipped: false
    attuned: false
  - id: "inv-9229e2fe-86fc-48aa-8728-6c10d93ca21d"
    quantity: 1
    content_item_id: "spellbook"
    equipped: false
    attuned: false
  - id: "inv-ce4f3a82-701c-447c-bf2c-4b460320e0a6"
    quantity: 1
    magic_item_id: "spell-scroll"
    equipped: false
    attuned: false
  - id: "inv-c19ea982-186b-4a2d-b0b3-297a65caca88"
    quantity: 1
    magic_item_id: "spell-scroll"
    equipped: false
    attuned: false
  - id: "inv-93e33c6d-fb2b-44b1-aca1-c958e4641b6e"
    quantity: 1
    magic_item_id: "spell-scroll"
    equipped: false
    attuned: false
  - id: "inv-1ec4875b-5d8b-4660-8252-967ce8da4402"
    quantity: 1
    content_item_id: "ink"
    equipped: false
    attuned: false
  - id: "inv-3d49f887-e02a-4717-a78a-e12ea105edbd"
    quantity: 1
    content_item_id: "ink-pen"
    equipped: false
    attuned: false
  - id: "inv-801e641f-8aeb-4d18-a9a1-55dfcbf7592d"
    quantity: 1
    content_item_id: "bedroll"
    equipped: false
    attuned: false
  - id: "inv-23412480-2f4f-42ee-91d8-f27f53a6a193"
    quantity: 1
    content_item_id: "lantern-hooded"
    equipped: false
    attuned: false
  - id: "inv-758d0dfa-fd9d-4832-a4a2-2cd0b3315fdd"
    quantity: 1
    content_item_id: "mess-kit"
    equipped: false
    attuned: false
  - id: "inv-682ac484-fdbe-4c22-a686-d04dc7ef65a6"
    quantity: 10
    content_item_id: "rations"
    equipped: false
    attuned: false
  - id: "inv-1b9d9fcc-9dde-4fac-b28f-5a57eaa6faa2"
    quantity: 1
    content_item_id: "rope-hempen-50-feet"
    equipped: false
    attuned: false
  - id: "inv-a98c5901-fb0f-41b6-b340-1162060c670a"
    quantity: 1
    content_item_id: "tinderbox"
    equipped: false
    attuned: false
  - id: "inv-4195b7e7-e641-44a0-a9d5-0b46a0a04516"
    quantity: 1
    content_item_id: "waterskin"
    equipped: false
    attuned: false
  - id: "inv-ce444443-7658-4866-8682-2bfb3a404398"
    quantity: 1
    content_item_id: "henbane"
    equipped: false
    attuned: false
  - id: "inv-6128ad52-e914-476e-a3bc-07d9fa2b09dc"
    quantity: 1
    content_item_id: "spices"
    equipped: false
    attuned: false
  - id: "inv-25a0d2ff-c006-45f9-b185-b61b8ca800cc"
    quantity: 1
    content_item_id: "crab-craws"
    equipped: false
    attuned: false
  - id: "inv-fee5fbf1-9031-43d2-bd5a-7b8b3199cf9a"
    quantity: 1
    magic_item_id: "spell-scroll"
    equipped: false
    attuned: false
  - id: "inv-bb3d3f08-88ec-45cb-93f6-9267f65d0d4a"
    quantity: 1
    content_item_id: "cereal"
    equipped: false
    attuned: false
  - id: "inv-7bf33f6c-9c31-4741-a192-c809932043d9"
    quantity: 1
    content_item_id: "spider-acid"
    equipped: false
    attuned: false
```
