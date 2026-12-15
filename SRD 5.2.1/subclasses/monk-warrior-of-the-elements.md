---
title: Warrior of the Elements
class: Monk
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Monk Subclass
tags:
  - subclass
  - subclass/monk
  - 5-5e
  - xphb
aliases:
  - Warrior of the Elements
  - "Monk: Warrior of the Elements"
  - Warrior of the Elements (Monk)
  - Warrior of the Elements (2024)
  - Warrior of the Elements 5.5e
export_hash: sha256-e1f5f120408b
---

# Warrior of the Elements
*Subclass for [[monk|Monk]] (Monk Subclass) | Source: XPHB (5.5e)*

### 📜 Subclass Spells Known *(Spellcasting Ability: WIS)*

| Character Level | Spells |
| :---: | :--- |
| **3rd** | elementalism |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Elemental Attunement, Manipulate Elements, Warrior of the Elements |
| **6th** | Elemental Burst |
| **11th** | Stride of the Elements |
| **17th** | Elemental Epitome |

## Subclass Features

### Level 3: Elemental Attunement

At the start of your turn, you can expend 1 Focus Point to imbue yourself with elemental energy. The energy lasts for 10 minutes or until you have the [[Incapacitated]] condition. You gain the following benefits while this feature is active.

#### Reach

When you make an Unarmed Strike, your reach is 10 feet greater than normal, as elemental energy extends from you.

#### Elemental Strikes

Whenever you hit with your Unarmed Strike, you can cause it to deal your choice of Acid, Cold, Fire, Lightning, or Thunder damage rather than its normal damage type. When you deal one of these types with it, you can also force the target to make a Strength saving throw. On a failed save, you can move the target up to 10 feet toward or away from you, as elemental energy swirls around it.

### Level 3: Manipulate Elements

You know the Elementalism spell. Wisdom is your spellcasting ability for it.

### Level 3: Warrior of the Elements

*Wield Strikes and Bursts of Elemental Power*

Warriors of the Elements tap into the power of the Elemental Planes. Harnessing their supernatural focus, these Monks momentarily tame the energy of the Elemental Chaos to empower themselves in and out of battle.

*See Subclass Feature: **Elemental Attunement***

*See Subclass Feature: **Manipulate Elements***

### Level 6: Elemental Burst

As a Magic action, you can expend 2 Focus Points to cause elemental energy to burst in a 20-foot-radius Sphere centered on a point within 120 feet of yourself. Choose a damage type: Acid, Cold, Fire, Lightning, or Thunder.

Each creature in the Sphere must make a Dexterity saving throw. On a failed save, a creature takes damage of the chosen type equal to three rolls of your Martial Arts die. On a successful save, a creature takes half as much damage.

### Level 11: Stride of the Elements

While your Elemental Attunement is active, you also have a Fly Speed and a Swim Speed equal to your Speed.

### Level 17: Elemental Epitome

While your Elemental Attunement is active, you also gain the following benefits.

**Damage Resistance.** You gain Resistance to one of the following damage types of your choice: Acid, Cold, Fire, Lightning, or Thunder. At the start of each of your turns, you can change this choice.

**Destructive Stride.** When you use your Step of the Wind, your Speed increases by 20 feet until the end of the turn. For that duration, any creature of your choice takes damage equal to one roll of your Martial Arts die when you enter a space within 5 feet of it. The damage type is your choice of Acid, Cold, Fire, Lightning, or Thunder. A creature can take this damage only once per turn.

**Empowered Strikes.** Once on each of your turns, you can deal extra damage to a target equal to one roll of your Martial Arts die when you hit it with an Unarmed Strike. The extra damage is the same type dealt by that strike.

```vault-subclass
name: Warrior of the Elements
short_name: Elements
class_name: Monk
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - known:
        "3":
          - elementalism|xphb#c
      ability: wis
  subclassFeatures:
    - Warrior of the Elements|Monk|XPHB|Elements|XPHB|3
    - Elemental Burst|Monk|XPHB|Elements|XPHB|6
    - Stride of the Elements|Monk|XPHB|Elements|XPHB|11
    - Elemental Epitome|Monk|XPHB|Elements|XPHB|17
features:
  - name: Elemental Attunement
    level: 3
    description: |-
      At the start of your turn, you can expend 1 Focus Point to imbue yourself with elemental energy. The energy lasts for 10 minutes or until you have the Incapacitated condition. You gain the following benefits while this feature is active.

      #### Reach

      When you make an Unarmed Strike, your reach is 10 feet greater than normal, as elemental energy extends from you.

      #### Elemental Strikes

      Whenever you hit with your Unarmed Strike, you can cause it to deal your choice of Acid, Cold, Fire, Lightning, or Thunder damage rather than its normal damage type. When you deal one of these types with it, you can also force the target to make a Strength saving throw. On a failed save, you can move the target up to 10 feet toward or away from you, as elemental energy swirls around it.
  - name: Manipulate Elements
    level: 3
    description: You know the Elementalism spell. Wisdom is your spellcasting ability for it.
  - name: Warrior of the Elements
    level: 3
    description: |-
      *Wield Strikes and Bursts of Elemental Power*

      Warriors of the Elements tap into the power of the Elemental Planes. Harnessing their supernatural focus, these Monks momentarily tame the energy of the Elemental Chaos to empower themselves in and out of battle.

      *See Subclass Feature: **Elemental Attunement***

      *See Subclass Feature: **Manipulate Elements***
  - name: Elemental Burst
    level: 6
    description: |-
      As a Magic action, you can expend 2 Focus Points to cause elemental energy to burst in a 20-foot-radius Sphere centered on a point within 120 feet of yourself. Choose a damage type: Acid, Cold, Fire, Lightning, or Thunder.

      Each creature in the Sphere must make a Dexterity saving throw. On a failed save, a creature takes damage of the chosen type equal to three rolls of your Martial Arts die. On a successful save, a creature takes half as much damage.
  - name: Stride of the Elements
    level: 11
    description: While your Elemental Attunement is active, you also have a Fly Speed and a Swim Speed equal to your Speed.
  - name: Elemental Epitome
    level: 17
    description: |-
      While your Elemental Attunement is active, you also gain the following benefits.

      **Damage Resistance.** You gain Resistance to one of the following damage types of your choice: Acid, Cold, Fire, Lightning, or Thunder. At the start of each of your turns, you can change this choice.

      **Destructive Stride.** When you use your Step of the Wind, your Speed increases by 20 feet until the end of the turn. For that duration, any creature of your choice takes damage equal to one roll of your Martial Arts die when you enter a space within 5 feet of it. The damage type is your choice of Acid, Cold, Fire, Lightning, or Thunder. A creature can take this damage only once per turn.

      **Empowered Strikes.** Once on each of your turns, you can deal extra damage to a target equal to one roll of your Martial Arts die when you hit it with an Unarmed Strike. The extra damage is the same type dealt by that strike.
```
