---
name: SoKaiL's
vc_ddb_id: local:1e3d56d5-3390-4574-8dc3-7e5137594edc
vc_synced: 2026-11-28T15:18:47.045Z
vc_sheet_version: 1
statblock: true
ac: 15
hp: 21
vc_ddb_source: "161359589"
atlas-template: character-sheet-dnd-focwhj
vc_atlas_mirror: true
class: Druid
image: atlas-vtt/assets/Cleric_1793904621311_c2obn9-2.webp
species: Wood Elf
subspecies: Wood Elf
subclass: Circle of the Land
level: 3
xp: 1100
size: Medium
initiative: 5
speed: 35
pb: 2
hit_dice: 3d8
hit_dice_pool:
  - name: Hit Dice (d8)
    max: 3
    used: 0
    reset: long-rest
stats:
  - 14
  - 20
  - 13
  - 13
  - 18
  - 13
saves:
  Int: 3
  Wis: 6
animal_handling_prof: ◆
arcana_prof: ◆
athletics_prof: ◆
perception_prof: ◆
survival_prof: ◆
passive_perception: 16
passive_investigation: 11
passive_insight: 14
senses: Darkvision 60 ft.
languages: Common
armor_training: Light Armor, Shields
weapon_proficiencies: Simple Weapons
tool_proficiencies: Herbalism kit
class_resources:
  - name: Wild Shape
    max: 2
    used: 0
    reset: long-rest
  - name: Longstrider (Wood Elf)
    max: 1
    used: 0
    reset: long-rest
class_features:
  - name: Spellcasting
    desc: Spellcasting ability is WIS (spell save DC 14, spell attack +6).
  - name: Wild Shape
    desc: "Bonus Action: Beast form for 1 hour, 3 temp HP. Regain 1 use on a Short Rest."
  - name: Druidic
    desc: You know Druidic, the secret language of Druids. While learning this ancient tongue, you also unlocked the magic of communicating with animals; you always have the *Speak with Animals* spell prepared.
  - name: Primal Order
    desc: You have dedicated yourself to one of the following sacred roles of your choice. Magician. You know one extra cantrip from the Druid spell list.
  - name: Wild Companion
    desc: You can summon a nature spirit that assumes an animal form to aid you. As a Magic action, you can expend a spell slot or a use of Wild Shape to cast the *Find Familiar* spell without Material components.
  - name: Circle of the Land Spells
    desc: "Whenever you finish a Long Rest, choose one type of land: arid, polar, temperate, or tropical. Consult the table below that corresponds to the chosen type; you have the spells listed for your Druid level and lower prepared."
  - name: Land's Aid
    desc: As a Magic action, you can expend a use of your Wild Shape and choose a point within 60 feet of yourself. Vitality-giving flowers and life-draining thorns appear for a moment in a 10-foot-radius Sphere centered on that point.
species_traits:
  - name: Elf
    desc: "Darkvision 60 ft.; Proficiency: Survival."
  - name: Elven Lineage (Wood Elf)
    desc: "Longstrider (Wood Elf): Cast without a spell slot (1 / Long Rest); Speed 35 ft.; Spells: Druidcraft (cantrip), Longstrider."
  - name: Darkvision
    desc: You have Darkvision with a range of 60 feet.
  - name: Fey Ancestry
    desc: You have Advantage on saving throws you make to avoid or end the Charmed condition.
  - name: Keen Senses
    desc: You have proficiency in the Insight, Perception, or Survival skill.
  - name: Trance
    desc: You don't need to sleep, and magic can't put you to sleep. You can finish a Long Rest in 4 hours if you spend those hours in a trancelike meditation, during which you retain consciousness.
feats:
  - name: Dark Bargain
spellcasting_ability: Wis
spell_save_dc: 14
spell_attack_bonus: 6
spellcasting:
  - name: Acid Splash
    cost: 1 Action
    range: 60 feet
    duration: instantaneous
    effect: You create an acidic bubble at a point within range, where it explodes in a 5-foot-radius Sphere. Each creature in that Sphere must succeed on a Dexterity saving throw or take 1d6 Acid damage.
    upcast: The damage increases by 1d6 when you reach levels 5 (2d6), 11 (3d6), and 17 (4d6).
    damage: 1d6
    type: Acid
  - name: Druidcraft
    source: Elven Lineage (Wood Elf)
    cost: 1 Action
    range: 30 feet
    duration: instantaneous
    effect: Whispering to the spirits of nature, you create one of the following effects within range. *Weather Sensor.* You create a Tiny, harmless sensory effect that predicts what the weather will be at your location for the next 24 hours.
  - name: Elementalism
    cost: 1 Action
    range: 30 feet
    duration: instantaneous
    effect: You exert control over the elements, creating one of the following effects within range. *Beckon Air.* You create a breeze strong enough to ripple cloth, stir dust, rustle leaves, and close open doors and shutters, all in a 5-foot Cube.
  - name: Frostbite
    cost: 1 Action
    range: 90 feet
    duration: Concentration, 1 minute
    effect: Biting cold settles onto a creature you can see. The creature must make a Constitution saving throw. On a failed save, the creature takes 4d8 cold damage.
    upcast: When you cast this spell using a spell slot of 6th level or higher, you can target two additional creatures…
    damage: 4d8
    type: cold
  - name: Message
    cost: 1 Action
    range: 120 feet
    duration: 1 round
    effect: You point toward a creature within range and whisper a message. The target (and only the target) hears the message and can reply in a whisper that only you can hear.
tab_2:
  - name: Animal Friendship
    cost: 1 action
    range: 30 feet
    duration: 24 hour
    effect: "Casting Time: 1 action Range: 30 feet Components: V, S, M (a morsel of food) Duration: 24 hour Classes: Bard, Druid, Ranger Target a Beast that you can see within range."
  - name: Earth Tremor
    cost: Action
    duration: Instantaneous
    effect: "*Level 1 Evocation*"
  - name: Entangle
    cost: 1 action
    range: 90 feet
    duration: Concentration, up to 1 minute
    effect: "Casting Time: 1 action Range: 90 feet Components: V, S Duration: Concentration, up to 1 minute Classes: Druid, Ranger Grasping plants sprout from the ground in a 20-foot square within range."
  - name: Find Familiar
    source: Druid
    cost: 1 Hour
    range: 10 feet
    duration: instantaneous
    effect: "You gain the service of a familiar, a spirit that takes an animal form you choose: Bat, Cat, Frog, Hawk, Lizard, Octopus, Owl, Rat, Raven, Spider, Weasel, or another Beast that has a Challenge Rating of 0."
  - name: Fog Cloud
    cost: 1 action
    range: 120 feet
    duration: Concentration, up to 1 hour
    effect: "Casting Time: 1 action Range: 120 feet Components: V, S Duration: Concentration, up to 1 hour Classes: Druid, Ranger, Sorcerer, Wizard You create a 20-foot-radius Sphere of fog centered on a point within range. The Sphere is Heavily Obscured."
  - name: Ice Knife
    cost: 1 action
    range: 60 feet
    duration: Instantaneous
    effect: "Casting Time: 1 action Range: 60 feet Components: S, M (a drop of water or a piece of ice) Duration: Instantaneous Classes: Druid, Sorcerer, Wizard You create a shard of ice and fling it at one creature within range."
    damage: 1d10
    type: Piercing
  - name: Longstrider
    source: Elven Lineage (Wood Elf)
    uses: 1 / Long Rest (free)
    cost: 1 Action
    range: Touch
    duration: 1 hour
    effect: You touch a creature. The target's Speed increases by 10 feet until the spell ends.
    upcast: You can target one additional creature for each spell slot level above 1.
  - name: Ray of Sickness
    cost: 1 action
    range: 60 feet
    duration: Instantaneous
    effect: "Casting Time: 1 action Range: 60 feet Components: V, S Duration: Instantaneous Classes: Sorcerer, Wizard You shoot a greenish ray at a creature within range. Make a ranged spell attack against the target."
    damage: 2d8
    type: Poison
  - name: Speak with Animals
    source: Druidic
    cost: 1 Action
    range: Self
    duration: 10 minutes
    effect: For the duration, you can comprehend and verbally communicate with Beasts, and you can use any of the Influence action's skill options with them.
slots:
  - name: Level 1
    max: 4
    used: 0
  - name: Level 2
    max: 2
    used: 0
actions:
  - name: Sickle
    range: 5 ft.
    attack: "+4"
    damage: 1d4+2
    type: Slashing
    text: "*Melee Weapon Attack:* +4 to hit. *Hit:* 1d4+2 Slashing damage."
    desc: Light
  - name: Quarterstaff
    range: 5 ft.
    attack: "+4"
    damage: 1d6+2
    type: Bludgeoning
    text: "*Melee Weapon Attack:* +4 to hit. *Hit:* 1d6+2 Bludgeoning damage (1d8+2 two-handed)."
    desc: Versatile (1d8)
  - name: Acid Splash
    range: 60 feet
    attack: DEX Saving Throw
    damage: 1d6
    type: Acid
    text: "*Dexterity Saving Throw:* DC 14. *Failure:* 1d6 Acid damage."
    desc: Cantrip, WIS spellcasting.
  - name: Frostbite
    range: 90 feet
    attack: CON Saving Throw
    damage: 4d8
    type: cold
    text: "*Constitution Saving Throw:* DC 14. *Failure:* 4d8 cold damage."
    desc: Cantrip, WIS spellcasting.
bonus_actions:
  - name: Wild Shape
    cost: 1 Bonus Action
    uses: 2 / Long Rest
    desc: "Bonus Action: Beast form for 1 hour, 3 temp HP"
equipment:
  - name: Shield
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 6 lb.
      Cost: 10 GP

      Shield. +2 AC while wielded.
  - name: Leather Armor
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 10 lb.
      Cost: 10 GP

      Light Armor. AC 11 + Dex modifier.
  - name: Sickle
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 2 lb.
      Cost: 1 GP

      Simple Melee Weapon
      1d4 Slashing damage
      Properties: Light
      Mastery: Nick
  - name: Backpack
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 5 lb.
      Cost: 2 GP

      A Backpack holds up to 30 pounds within 1 cubic foot. It can also serve as a saddlebag.
  - name: Herbalism Kit
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 3 lb.
      Cost: 5 GP

      Ability: Intelligence. Utilize: Identify a plant (DC 15). Craft: Antitoxin, Potion of Healing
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
  - name: Oil
    quantity: 2
    equipped: false
    attuned: false
    desc: |-
      Weight: 1 lb.
      Cost: 1 SP

      You can douse a creature, object, or space with Oil or use it as fuel, as detailed below. Dousing a Creature or an Object.
  - name: Rope
    quantity: 1
    equipped: false
    attuned: false
    desc: |-
      Weight: 5 lb.
      Cost: 1 GP

      As a Utilize action, you can tie a knot with Rope if you succeed on a DC 10 Dexterity (Sleight of Hand) check.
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
currency:
  - 0
  - 0
  - 0
  - 32
  - 0
heroic_inspiration:
  - name: Heroic Inspiration
    max: 1
    used: 0
hit_dice_spent: 0
notes_2: |-
  <!-- fv-sync:begin -->
  ### Armor Class
  - AC 15 (Fifth Vault's value; no armor or shield is equipped).
  - Carried, not wielded: Shield (+2 AC if wielded).
  - Carried, not worn: Leather Armor (AC 16 if worn).

  ### Quick reference (not shown on the sheet face)
  - **Tool proficiencies:** Herbalism kit
  - **Spells on the sheet:** Acid Splash, Druidcraft, Elementalism, Frostbite, Message, Animal Friendship, Earth Tremor, Entangle, Find Familiar, Fog Cloud, Ice Knife, Longstrider, Ray of Sickness, Speak with Animals, Web
  <!-- fv-sync:end -->
tags:
  - character
cssclasses:
  - dnd
  - character
  - class-druid
  - species-elf
  - tier-1
  - char-sokail-s
  - race-wood-elf
atlas_sync_hash: 1r73dromd2c
atlas_sync_keys:
  - actions
  - animal_handling_prof
  - arcana_prof
  - armor_training
  - athletics_prof
  - bonus_actions
  - class_features
  - class_resources
  - currency
  - equipment
  - feats
  - heroic_inspiration
  - hit_dice
  - hit_dice_pool
  - hit_dice_spent
  - initiative
  - languages
  - level
  - notes_2
  - passive_insight
  - passive_investigation
  - passive_perception
  - pb
  - perception_prof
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
  - subspecies
  - survival_prof
  - tab_2
  - tab_3
  - tool_proficiencies
  - weapon_proficiencies
  - xp
atlas_brief_v: "1"
tab_3:
  - name: Web
    cost: 1 action
    range: 60 feet
    duration: Concentration, up to 1 hour
    effect: "Casting Time: 1 action Range: 60 feet Components: V, S, M (a bit of spiderweb) Duration: Concentration, up to 1 hour Classes: Sorcerer, Wizard You conjure a mass of sticky webbing at a point within range. The webs fill a 20-foot Cube there for the duration."
    damage: 2d4
    type: Fire
---
## Goals
- [ ] 
## Session Notes
- [ ] 
---
<!-- vault-characters:begin — managed, replaced on re-sync -->
```charsheet
version: 1
name: "SoKaiL's"
ddb_id: "local:1e3d56d5-3390-4574-8dc3-7e5137594edc"
race: "Elf"
background: null
classes: "Druid (Circle of the Land) 3"
level: 3
proficiency_bonus: 2
ac: 15
hp:
  current: 21
  max: 21
  temp: 0
speed: 35
initiative: 5
hit_dice:
  - label: "Druid"
    formula: "3d8"
abilities:
  - label: "STR"
    score: 14
    mod: 2
  - label: "DEX"
    score: 20
    mod: 5
  - label: "CON"
    score: 13
    mod: 1
  - label: "INT"
    score: 13
    mod: 1
  - label: "WIS"
    score: 18
    mod: 4
  - label: "CHA"
    score: 13
    mod: 1
saves:
  - label: "STR"
    proficient: false
    total: 2
  - label: "DEX"
    proficient: false
    total: 5
  - label: "CON"
    proficient: false
    total: 1
  - label: "INT"
    proficient: true
    total: 3
  - label: "WIS"
    proficient: true
    total: 6
  - label: "CHA"
    proficient: false
    total: 1
skills:
  - name: "Acrobatics"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 5
  - name: "Animal Handling"
    ability: "WIS"
    proficient: true
    expertise: false
    total: 6
  - name: "Arcana"
    ability: "INT"
    proficient: true
    expertise: false
    total: 3
  - name: "Athletics"
    ability: "STR"
    proficient: true
    expertise: false
    total: 4
  - name: "Deception"
    ability: "CHA"
    proficient: false
    expertise: false
    total: 1
  - name: "History"
    ability: "INT"
    proficient: false
    expertise: false
    total: 1
  - name: "Insight"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 4
  - name: "Intimidation"
    ability: "CHA"
    proficient: false
    expertise: false
    total: 1
  - name: "Investigation"
    ability: "INT"
    proficient: false
    expertise: false
    total: 1
  - name: "Medicine"
    ability: "WIS"
    proficient: false
    expertise: false
    total: 4
  - name: "Nature"
    ability: "INT"
    proficient: false
    expertise: false
    total: 1
  - name: "Perception"
    ability: "WIS"
    proficient: true
    expertise: false
    total: 6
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
    total: 1
  - name: "Sleight of Hand"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 5
  - name: "Stealth"
    ability: "DEX"
    proficient: false
    expertise: false
    total: 5
  - name: "Survival"
    ability: "WIS"
    proficient: true
    expertise: false
    total: 6
passives:
  perception: 16
  insight: 14
  investigation: 11
spellcasting:
  ability: "WIS"
  mod: 4
  attack: 6
  dc: 14
attacks: []
feature_dice: []
spells:
  - level: 0
    spells:
      - "Acid Splash"
      - "Druidcraft"
      - "Elementalism"
      - "Frostbite"
      - "Message"
  - level: 1
    spells:
      - "Animal Friendship"
      - "Earth Tremor"
      - "Entangle"
      - "Find Familiar"
      - "Fog Cloud"
      - "Ice Knife"
      - "Longstrider"
      - "Ray of Sickness"
      - "Speak with Animals"
  - level: 2
    spells:
      - "Web"
avatar: null
subclasses:
  - "Circle of the Land"
feats:
  - "Dark Bargain"
spell_slots:
  "1": 4
  "2": 2
short_rest_slot_ranks: []
granted_spells:
  - name: "Druidcraft"
    id: "druidcraft"
    mode: "cantrip"
    source: "Elven Lineage (Wood Elf)"
    ability: "wis"
  - name: "Find Familiar"
    id: null
    mode: "prepared"
    source: "Druid"
  - name: "Longstrider"
    id: "longstrider"
    mode: "prepared"
    source: "Elven Lineage (Wood Elf)"
    ability: "wis"
  - name: "Speak with Animals"
    id: null
    mode: "prepared"
    source: "Druidic"
class_resources:
  - key: "wild_shape"
    name: "Wild Shape"
    uses: 2
    resets: "long_rest"
    roll: null
    short_rest_regain: 1
    detail: "Bonus Action: Beast form for 1 hour, 3 temp HP"
  - key: "species_wood_elf_longstrider"
    name: "Longstrider (Wood Elf)"
    uses: 1
    resets: "long_rest"
    roll: null
    detail: "Cast without a spell slot"
feature_effects: []
vault_bake:
  effects:
    - type: "weapon_proficiency"
      category: "simple"
      source: "Druid"
      sourceFeatureId: "druid"
    - type: "armor_training"
      category: "light"
      source: "Druid"
      sourceFeatureId: "druid"
    - type: "armor_training"
      category: "shield"
      source: "Druid"
      sourceFeatureId: "druid"
    - type: "tool_proficiency"
      tool: "herbalism-kit"
      source: "Druid"
      sourceFeatureId: "druid"
    - type: "sense"
      sense: "darkvision"
      range: 60
      source: "Elf"
      sourceFeatureId: "elf"
    - type: "spell_grant"
      mode: "cantrip"
      spell: "Druidcraft"
      spellId: "druidcraft"
      ability: "wis"
      source: "Elven Lineage (Wood Elf)"
      sourceFeatureId: "elf"
    - type: "spell_grant"
      mode: "prepared"
      spell: "Longstrider"
      spellId: "longstrider"
      ability: "wis"
      source: "Elven Lineage (Wood Elf)"
      sourceFeatureId: "elf"
    - type: "feature_resource"
      key: "species_wood_elf_longstrider"
      name: "Longstrider (Wood Elf)"
      uses: 1
      resets: "long_rest"
      detail: "Cast without a spell slot"
      source: "Elven Lineage (Wood Elf)"
      sourceFeatureId: "elf"
    - type: "speed"
      mode: "walk"
      amount: 35
      source: "Elven Lineage (Wood Elf)"
      sourceFeatureId: "elf"
    - type: "skill_proficiency"
      skill: "survival"
      source: "Elf"
      sourceFeatureId: "elf"
    - mode: "prepared"
      type: "spell_grant"
      spell: "Speak with Animals"
      source: "Druidic"
      sourceFeatureId: "druid:1:druidic"
    - type: "spell_grant"
      mode: "prepared"
      spell: "Speak with Animals"
      spellId: null
      source: "Druid"
      sourceFeatureId: "druid:additional-spells"
    - type: "spell_grant"
      mode: "prepared"
      spell: "Find Familiar"
      spellId: null
      source: "Druid"
      sourceFeatureId: "druid:additional-spells"
  proficiency_baseline:
    authored: true
    unresolved:
      weapons: []
      armor: []
senses:
  - name: "darkvision"
    range: 60
    source: "Elf"
speeds:
  walk: 35
proficiencies:
  armor:
    - "Light Armor"
    - "Shields"
  weapons:
    - "Simple"
  tools:
    - "Herbalism kit"
  languages:
    - "Common"
```
<!-- vault-characters:end -->

## Notes

```vault-character
name: "SoKaiL's"
avatarUrl: null
race:
  id: "elf"
  name: "Elf"
  source: "SRD 5.2.1"
  subrace: "Wood Elf"
  size: null
  spellcastingAbility: "wis"
  cantrip: null
  version: null
  proficiencies:
    skill:
      - "survival"
classes:
  - id: "druid"
    name: "Druid"
    source: "SRD 5.2.1"
    level: 3
    subclass:
      id: "druid-circle-of-the-land"
      name: "Circle of the Land"
    spellcastingAbility: "wis"
    hit_die: 8
background: null
originFeat: null
backgroundBonuses:
  primary: null
  secondary: null
abilityMethod: "manual"
abilityScores:
  str: 14
  dex: 20
  con: 13
  int: 13
  wis: 18
  cha: 13
saveProficiencies:
  - "int"
  - "wis"
skillProficiencies:
  - "animal_handling"
  - "arcana"
  - "athletics"
  - "perception"
skillExpertise: []
feats:
  - id: "dark-bargain"
    name: "Dark Bargain"
    source: "Homebrew"
featureChoices:
  feat_dark-bargain:
    type: "feat"
    featId: "dark-bargain"
    featName: "Dark Bargain"
    featSource: "Homebrew"
  ddb:skills:
    - "athletics"
    - "perception"
familiars: []
spells:
  cantrips:
    - id: "acid-splash"
      name: "Acid Splash"
      source: "SRD 5.2.1"
      level: 0
    - id: "druidcraft"
      name: "Druidcraft"
      source: "SRD 5.2.1"
      level: 0
    - id: "elementalism"
      name: "Elementalism"
      source: "SRD 5.2.1"
      level: 0
    - id: "frostbite"
      name: "Frostbite"
      source: "Homebrew"
      level: 0
    - id: "message"
      name: "Message"
      source: "SRD 5.2.1"
      level: 0
  known:
    - id: "animal-friendship"
      name: "Animal Friendship"
      source: "SRD 5.2.1"
      level: 1
    - id: "earth-tremor"
      name: "Earth Tremor"
      source: "Homebrew"
      level: 1
    - id: "entangle"
      name: "Entangle"
      source: "SRD 5.2.1"
      level: 1
    - id: "find-familiar"
      name: "Find Familiar"
      source: "SRD 5.2.1"
      level: 1
    - id: "fog-cloud"
      name: "Fog Cloud"
      source: "SRD 5.2.1"
      level: 1
    - id: "ice-knife"
      name: "Ice Knife"
      source: "SRD 5.2.1"
      level: 1
    - id: "longstrider"
      name: "Longstrider"
      source: "SRD 5.2.1"
      level: 1
    - id: "ray-of-sickness"
      name: "Ray of Sickness"
      source: "SRD 5.2.1"
      level: 1
    - id: "speak-with-animals"
      name: "Speak with Animals"
      source: "SRD 5.2.1"
      level: 1
    - id: "web"
      name: "Web"
      source: "SRD 5.2.1"
      level: 2
equipment:
  option: null
  choices: {}
  granted: true
hp:
  max: null
  current: null
speed: 30
size: "M"
masteredWeapons: []
languages: []
backgroundTools: []
toolReplacements: []
ddbImport:
  ddbId: "161359589"
  convertedAt: "2026-11-28T15:18:47.008Z"
  ddbHp:
    current: 21
    max: 21
  ddbBonusHp: 0
  unmatched: []
  ignoredFeats: []
  finalizedBonusSources: []
```

```vault-vitals
hp:
  damage: 0
  temp: 0
xp: 1100
updated_at: "2026-11-28T16:56:37.308Z"
```

```vault-inventory
currency:
  pp: 0
  gp: 32
  sp: 0
  cp: 0
items:
  - id: "inv-068c5db6-e8e9-44fa-9f7b-6482f3ac09ca"
    quantity: 1
    content_item_id: "shield"
    equipped: false
    attuned: false
  - id: "inv-f49ebb7f-aa62-444c-a97f-e7b74efe3dd6"
    quantity: 1
    content_item_id: "leather"
    equipped: false
    attuned: false
  - id: "inv-aa36936d-2efb-4088-ab3a-e709a82258df"
    quantity: 1
    content_item_id: "sickle"
    equipped: false
    attuned: false
  - id: "inv-adf98c4b-0825-465c-8572-4e4847b46f64"
    quantity: 1
    content_item_id: "backpack"
    equipped: false
    attuned: false
  - id: "inv-b6d45778-c5f9-41da-aa9e-78250aac6fa8"
    quantity: 1
    content_item_id: "herbalism-kit"
    equipped: false
    attuned: false
  - id: "inv-730a5020-9e39-4fdb-b5e1-34d43c786c67"
    quantity: 1
    content_item_id: "staff"
    equipped: false
    attuned: false
  - id: "inv-52498342-3a99-450d-8877-bc49bcc11387"
    quantity: 2
    content_item_id: "oil"
    equipped: false
    attuned: false
  - id: "inv-dfd40d42-cec5-47aa-bb4f-262fa83f8ce6"
    quantity: 1
    content_item_id: "rope"
    equipped: false
    attuned: false
  - id: "inv-c8a6c988-8eea-403d-9f47-097c940019d9"
    quantity: 1
    content_item_id: "tinderbox"
    equipped: false
    attuned: false
  - id: "inv-d9f2bbb9-3f88-44e0-9223-e53fc64f9e95"
    quantity: 1
    content_item_id: "waterskin"
    equipped: false
    attuned: false
```
