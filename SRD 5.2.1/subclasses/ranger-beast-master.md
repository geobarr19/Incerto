---
title: Beast Master
class: Ranger
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Ranger Subclass
tags:
  - subclass
  - subclass/ranger
  - 5-5e
  - xphb
aliases:
  - Beast Master
  - "Ranger: Beast Master"
  - Beast Master (Ranger)
  - Beast Master (2024)
  - Beast Master 5.5e
export_hash: sha256-38ab22070d6c
---

# Beast Master
*Subclass for [[ranger|Ranger]] (Ranger Subclass) | Source: XPHB (5.5e)*

### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Beast Master, Primal Companion |
| **7th** | Exceptional Training |
| **11th** | Bestial Fury |
| **15th** | Share Spells |

## Subclass Features

### Level 3: Beast Master

*Bond with a Primal Beast*

A Beast Master forms a mystical bond with a special animal, drawing on primal magic and a deep connection to the natural world.

*See Subclass Feature: **Primal Companion***

### Level 3: Primal Companion

You magically summon a primal beast, which draws strength from your bond with nature. Choose its stat block: Beast of the Land, Beast of the Sea, or Beast of the Sky. You also determine the kind of animal it is, choosing a kind appropriate for the stat block. Whatever beast you choose, it bears primal markings indicating its supernatural origin.

The beast is Friendly to you and your allies and obeys your commands. It vanishes if you die.

#### The Beast in Combat

In combat, the beast acts during your turn. It can move and use its Reaction on its own, but the only action it takes is the Dodge action unless you take a Bonus Action to command it to take an action in its stat block or some other action. You can also sacrifice one of your attacks when you take the Attack action to command the beast to take the Beast's Strike action. If you have the [[Incapacitated]] condition, the beast acts on its own and isn't limited to the Dodge action.

#### Restoring or Replacing the Beast

If the beast has died within the last hour, you can take a Magic action to touch it and expend a spell slot. The beast returns to life after 1 minute with all its Hit Points restored.

Whenever you finish a Long Rest, you can summon a different primal beast, which appears in an unoccupied space within 5 feet of you. You choose its stat block and appearance. If you already have a beast from this feature, the old one vanishes when the new one appears.

### Level 7: Exceptional Training

When you take a Bonus Action to command your Primal Companion beast to take an action, you can also command it to take the Dash, Disengage, Dodge, or Help action using its Bonus Action.

In addition, whenever it hits with an attack roll and deals damage, it can deal your choice of Force damage or its normal damage type.

### Level 11: Bestial Fury

When you command your Primal Companion beast to take the Beast's Strike action, the beast can use it twice.

In addition, the first time each turn it hits a creature under the effect of your Hunter's Mark spell, the beast deals extra Force damage equal to the bonus damage of that spell.

### Level 15: Share Spells

When you cast a spell targeting yourself, you can also affect your Primal Companion beast with the spell if the beast is within 30 feet of you.

```vault-subclass
name: Beast Master
short_name: Beast Master
class_name: Ranger
class_source: XPHB
source: XPHB
data:
  subclassFeatures:
    - Beast Master|Ranger|XPHB|Beast Master|XPHB|3
    - Exceptional Training|Ranger|XPHB|Beast Master|XPHB|7
    - Bestial Fury|Ranger|XPHB|Beast Master|XPHB|11
    - Share Spells|Ranger|XPHB|Beast Master|XPHB|15
features:
  - name: Beast Master
    level: 3
    description: |-
      *Bond with a Primal Beast*

      A Beast Master forms a mystical bond with a special animal, drawing on primal magic and a deep connection to the natural world.

      *See Subclass Feature: **Primal Companion***
  - name: Primal Companion
    level: 3
    description: |-
      You magically summon a primal beast, which draws strength from your bond with nature. Choose its stat block: Beast of the Land, Beast of the Sea, or Beast of the Sky. You also determine the kind of animal it is, choosing a kind appropriate for the stat block. Whatever beast you choose, it bears primal markings indicating its supernatural origin.

      The beast is Friendly to you and your allies and obeys your commands. It vanishes if you die.

      #### The Beast in Combat

      In combat, the beast acts during your turn. It can move and use its Reaction on its own, but the only action it takes is the Dodge action unless you take a Bonus Action to command it to take an action in its stat block or some other action. You can also sacrifice one of your attacks when you take the Attack action to command the beast to take the Beast's Strike action. If you have the Incapacitated condition, the beast acts on its own and isn't limited to the Dodge action.

      #### Restoring or Replacing the Beast

      If the beast has died within the last hour, you can take a Magic action to touch it and expend a spell slot. The beast returns to life after 1 minute with all its Hit Points restored.

      Whenever you finish a Long Rest, you can summon a different primal beast, which appears in an unoccupied space within 5 feet of you. You choose its stat block and appearance. If you already have a beast from this feature, the old one vanishes when the new one appears.
    choices:
      type: feature_option
  - name: Beast of the Land
    level: 3
    description: Your primal companion uses the Beast of the Land stat block.
    data:
      optionOf: Primal Companion
  - name: Beast of the Sea
    level: 3
    description: Your primal companion uses the Beast of the Sea stat block.
    data:
      optionOf: Primal Companion
  - name: Beast of the Sky
    level: 3
    description: Your primal companion uses the Beast of the Sky stat block.
    data:
      optionOf: Primal Companion
  - name: Exceptional Training
    level: 7
    description: |-
      When you take a Bonus Action to command your Primal Companion beast to take an action, you can also command it to take the Dash, Disengage, Dodge, or Help action using its Bonus Action.

      In addition, whenever it hits with an attack roll and deals damage, it can deal your choice of Force damage or its normal damage type.
  - name: Bestial Fury
    level: 11
    description: |-
      When you command your Primal Companion beast to take the Beast's Strike action, the beast can use it twice.

      In addition, the first time each turn it hits a creature under the effect of your Hunter's Mark spell, the beast deals extra Force damage equal to the bonus damage of that spell.
  - name: Share Spells
    level: 15
    description: When you cast a spell targeting yourself, you can also affect your Primal Companion beast with the spell if the beast is within 30 feet of you.
```
