---
name: Cashiya Meere
image: atlas-vtt/assets/Warlock_1793904621316_5pwso8-2.webp
species: Half-Orc
background: Seamstress
class: Tailor
subclass: ""
level: 2
xp: 600
size: Medium
alignment: ""
heroic_inspiration:
  - name: Heroic Inspiration
    max: 1
    used: 0
    templateMax: 1
ac: 13
initiative: 1
speed: 30
hp: 15
hit_dice: 2d8
stats:
  - 10
  - 13
  - 13
  - 15
  - 10
  - 14
saves:
  Dex: 3
  Int: 4
insight_prof: ◆
investigation_prof: ◆
perception_prof: ◆
senses: Darkvision 60 ft.
languages: Common, Orc
armor_training: Light Armor
weapon_proficiencies: Dagger, Net, Whip
tool_proficiencies: Weaver's Tools
weapon_mastery:
  - name: Dagger
    desc: Nick
  - name: Whip
    desc: Slow
  - name: Net
    desc: |-
      Adventuring Gear

      Weight: 3 lb.
      Cost: 1 GP

      When you take the Attack action, you can replace one of your attacks with throwing a Net. Target a creature you can see within 15 feet of yourself. The target must succeed on a Dexterity saving throw (DC 8 plus your Dexterity modifier and Proficiency Bonus) or have the Restrained condition until it escapes. The target succeeds automatically if it is Huge or larger.

      To escape, the target or a creature within 5 feet of it must take an action to make a DC 10 Strength (Athletics) check, freeing the Restrained creature on a success. Destroying the Net (AC 10; 5 HP; Immunity to Bludgeoning, Poison, and Psychic damage) also frees the target, ending the effect.
actions:
  - name: Fasten
    range: 30 ft.
    attack: INT Saving Throw
    cost: 1 Node
    text: Target a creature you can see within 30 ft. of Medium size or smaller. *Intelligence Saving Throw:* DC 12. *Failure:* Speed becomes 0 and it can't take reactions until the end of your next turn. Each size category above Medium costs 1 additional Node.
    desc: Attempt to bind a creature of Medium size or smaller. INT saving throw or have their speed reduced to 0 and be unable to use reactions until the end of your next turn.
  - name: Dagger
    range: 20/60
    attack: "+3"
    damage: 1d4
    type: Piercing
    text: "*Melee or Ranged Attack Roll:* +3. *Hit:* 4 (1d4 + 1) Piercing damage."
    desc: "Finesse, Light, Thrown, Mastery: Nick"
  - name: Whip
    range: 10 ft.
    attack: "+3"
    damage: 1d4
    type: Slashing
    text: "*Melee Attack Roll:* +3, reach 10 ft. *Hit:* 4 (1d4 + 1) Slashing damage."
    desc: "Finesse, Mastery: Slow"
  - name: Arcane Sense
    range: 60 ft.
    uses: 3 / Long Rest
    desc: Until the end of your next turn you know the location of any elemental, genie or higher level spellcaster (can cast level 2 spells or above) that is not behind total cover. You know the type but not its identity.
tab_2_2:
  - name: Cinch
    range: 30 ft.
    attack: INT Saving Throw
    cost: 1 Node
    text: The Weave strains around a target you can see within 30 ft. *Intelligence Saving Throw:* DC 12. *Failure:* Disadvantage on spell attack rolls until the end of your next turn.
    desc: Strain a creature and cause it to have disadvantage on any spell attack rolls until the end of your next turn.
  - name: Clench
    range: 30 ft.
    attack: INT Saving Throw
    cost: 1 Node
    text: Wrap threads around the hands of a target you can see within 30 ft. *Intelligence Saving Throw:* DC 12. *Failure:* Disadvantage on weapon attack rolls until the end of your next turn.
    desc: Wrap threads around a creature's hands and cause it to have disadvantage on any weapon attack rolls until the end of your next turn.
tab_3_2:
  - name: Reflected Power
    text: "Trigger: A creature makes a roll-to-hit spell attack against you and misses. Response: Turn its own power back on it, dealing the damage it would have dealt on a hit."
    desc: You can use your reaction when a creature tries to hit with a roll-to-hit spell and fails, in order to use their own power and hit them back for the damage they would do if their hit went through.
class_resources:
  - name: Nodes
    max: 2
    used: 2
  - name: Arcane Sense
    max: 3
    used: 1
class_features:
  - name: Fasten
    desc: |-
      Cost: 1 Node
      As an Action, you can attempt to bind a creature you can see within 30 ft. of you that is Medium size or smaller. The target must succeed on an INT saving throw against your spell save DC or have their speed reduced to 0 and be unable to use reactions until the end of your next turn.
      You may affect creatures of greater size by expending one additional Node per size category above Medium.
  - name: Cinch
    desc: |-
      Cost: 1 Node
      As a bonus action, cause the Weave to become strained around a target you can see within 30 ft. of you. The target must succeed on an INT saving throw against your spell save DC or have disadvantage on any spell attack rolls until the end of your next turn.
  - name: Clench
    desc: |-
      Cost: 1 Node
      As a bonus action, wrap threads around a target's hands you can see within 30 ft. of you. The target must succeed on an INT saving throw against your spell save DC or have disadvantage on any weapon attack rolls until the end of your next turn.
species_traits:
  - name: Arcane Sense
    text: As an action, until the end of your next turn you know the location of any elemental, genie, or higher-level spellcaster (level 2+ spells) within 60 feet that is not behind total cover. You know the type of each being you sense, but not its identity. Within the same radius you also detect any place or object that has been enchanted.
    desc: |-
      The presence of strong magic registers on your senses like various odors, some much more pleasant than others. As an action, you can open your awareness to detect such forces. Until the end of your next turn, you know the location of any elemental, genie, or higher level spellcaster (can cast level 2 spells or above) within 60 feet of you that is not behind total cover. You know the type (elemental, undead, genie, etc.) of any being whose presence you sense, but not its identity (the Lich Acererak, for instance). Within the same radius, you also detect the presence of any place or object that has been enchanted, such as an artificer's magic items.
      You can use this feature a number of times equal to **3 (1 + your Intelligence modifier)**. When you finish a long rest, you regain all expended uses.
  - name: Fated
    text: I can see an ethereal thread extending from strong-willed souls, and I need to see where the threads lead.
  - name: Can't Swim
    text: Cashiya doesn't know how to swim.
spellcasting_ability: Int
spell_save_dc: 12
spell_attack_bonus: 4
spellcasting:
  - name: Encode Thoughts
    cost: 1 Action
    range: Self
    duration: 8 hours
    effect: Pull a memory, idea, or message from your mind into a tiny glowing thought strand; casting it again while holding a strand lets you receive what it contains.
  - name: Shocking Grasp
    cost: 1 Action
    range: Touch
    damage: 1d8
    type: Lightning
    duration: Instantaneous
    effect: Melee spell attack, with Advantage if the target wears metal armor. On a hit the target can't take Reactions until the start of its next turn.
slots_l1:
  - name: Slots
    max: 3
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
  - name: Alarm
    cost: Ritual, 1 min
    range: 30 ft.
    duration: 8 hours
    effect: Set a mental or audible alarm on a door, window, or 20-ft cube area; you are alerted when a creature touches or enters it.
  - name: Faerie Fire
    cost: 1 Action
    range: 60 ft.
    duration: Concentration, 1 minute
    effect: DEX save for creatures in a 20-ft cube; on a fail they're outlined, attacks against them have Advantage, and they can't benefit from being invisible.
  - name: Feather Fall
    cost: Reaction
    range: 60 ft.
    duration: 1 minute
    effect: Up to five falling creatures descend slowly and take no fall damage.
  - name: Identify
    cost: Ritual, 1 min
    range: Touch
    duration: Instantaneous
    effect: Learn an object's magic properties and how to use them, or which spells are affecting a creature. Needs a pearl worth 100+ GP and an owl feather.
  - name: Longstrider
    cost: 1 Action
    range: Touch
    duration: 1 hour
    effect: Target's Speed increases by 10 ft.
    upcast: One additional creature per slot level above 1st.
statblock: true
atlas-template: character-sheet-dnd-focwhj
tags:
  - character
cssclasses:
  - dnd
  - character
  - class-tailor
  - race-half-orc
  - tier-1
hit_dice_pool:
  - name: Hit Dice (d8)
    max: 2
    used: 0
    reset: long-rest
passive_perception: 12
passive_investigation: 14
passive_insight: 12
pb: 2
equipment:
  - name: Red fibers, 3 + 2 cm, unknown material; walnut scent
    desc: My arcane weave turns red instead of blue when it interacts with this fiber.
notes_2: "1234"
death_save_failure:
  - name: Failure
    max: 3
    used: 1
    templateMax: 3
death_save_success:
  - name: Success
    max: 3
    used: 2
    templateMax: 3
---
![[Warlock_1791055072095_jekp7h.webp|medallion|182]]
> [!lore] Background
> Where they come from.

> [!trait] Trait
> Outside of tailoring I am actually quite clumsy and unrefined.

> [!ideal] Ideal
> Fated. I can see an ethereal thread extending from strong-willed souls, and I need to see where the threads lead. (Any)

> [!bond] Bond
> My teacher taught me more about sewing than my parents ever taught me about anything.

> [!flaw] Flaw
> My hands are more important to me than anything else, and if they were lost or damaged somehow, I would be destroyed.

> [!goal] Goal
> - [ ] Follow the threads of reality

---

> [!journal]- Session journal
> 1. Doens't trust Huva

## Inventory

```base
filters:
  and:
    - file.hasTag("item")
    - owner == this.file.name
formulas:
  rarity_icon: if(rarity == "legendary", "🟠", if(rarity == "very rare", "🟣", if(rarity == "rare", "🔵", if(rarity == "uncommon", "🟢", "⚪"))))
  shown_name: if(identified == false && unidentified_name, unidentified_name, file.name)
  card_name: if(identified == false && unidentified_name, "❔ " + unidentified_name, formula.rarity_icon + " " + file.name)
  card_image: if(identified == false, unidentified_image, image)
  shown_desc: if(identified == false, "", description)
  shown_curse: if(curse_known, curse, "")
  shown_price: if(price, price, value)
  total_weight: qty * weight
properties:
  formula.shown_name:
    displayName: Item
  formula.shown_desc:
    displayName: Description
  formula.shown_curse:
    displayName: Curse
  formula.shown_price:
    displayName: Value (gp)
  formula.total_weight:
    displayName: Weight
views:
  - type: cards
    name: Cards
    order:
      - formula.card_name
      - qty
      - formula.shown_price
    image: formula.card_image
    imageFit: cover
  - type: table
    name: Inventory
    order:
      - formula.shown_name
      - qty
      - formula.shown_desc
      - formula.shown_curse
      - formula.shown_price
      - formula.total_weight
    summaries:
      formula.total_weight: Sum

```
