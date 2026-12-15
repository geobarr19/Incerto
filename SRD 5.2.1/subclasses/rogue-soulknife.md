---
title: Soulknife
class: Rogue
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Rogue Subclass
tags:
  - subclass
  - subclass/rogue
  - 5-5e
  - xphb
aliases:
  - Soulknife
  - "Rogue: Soulknife"
  - Soulknife (Rogue)
  - Soulknife (2024)
  - Soulknife 5.5e
export_hash: sha256-66200dfbd350
---

# Soulknife
*Subclass for [[rogue|Rogue]] (Rogue Subclass) | Source: XPHB (5.5e)*

### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Soulknife, Psionic Power, Psychic Blades, Psi-Bolstered Knack, Psychic Whispers |
| **9th** | Homing Strikes, Psychic Teleportation, Soul Blades |
| **13th** | Psychic Veil |
| **17th** | Rend Mind |

## Subclass Features

### Level 3: Soulknife

*Strike Foes with Psionic Blades*

A Soulknife strikes with the mind, cutting through barriers both physical and psychic. These Rogues discover psionic power within themselves and channel it to do their roguish work. As a Soulknife, your psionic abilities might have haunted you since childhood, revealing their full potential only as you experienced the stress of adventure. Or you might have sought out an order of psychic adepts and spent years learning how to manifest your power.

*See Subclass Feature: **Psionic Power***

*See Subclass Feature: **Psychic Blades***

### Level 3: Psionic Power

You harbor a wellspring of psionic energy within yourself. It is represented by your Psionic Energy Dice, which fuel certain powers you have from this subclass. The Soulknife Energy Dice table shows the number of these dice you have when you reach certain Rogue levels, and the table shows the die size.

**Soulknife Energy Dice**

| Rogue Level | Die Size | Number |
| --- | --- | --- |
| 3 | D6 | 4 |
| 5 | D8 | 6 |
| 9 | D8 | 8 |
| 11 | D10 | 8 |
| 13 | D10 | 10 |
| 17 | D12 | 12 |

Any features in this subclass that use a Psionic Energy Die use only the dice from this subclass. Some of your powers expend a Psionic Energy Die, as specified in a power's description, and you can't use a power if it requires you to use a die when your Psionic Energy Dice are all expended.

You regain one of your expended Psionic Energy Dice when you finish a Short Rest, and you regain all of them when you finish a Long Rest.

*See Subclass Feature: **Psi-Bolstered Knack***

*See Subclass Feature: **Psychic Whispers***

The first time you use this power after each Long Rest, you don't expend the Psionic Energy Die. All other times you use the power, you expend the die.

### Level 3: Psychic Blades

You can manifest shimmering blades of psychic energy. Whenever you take the Attack action or make an Opportunity Attack, you can manifest a Psychic Blade in your free hand and make the attack with that blade. The magic blade has the following traits:

The blade vanishes immediately after it hits or misses its target, and it leaves no mark if it deals damage.

After you attack with the blade on your turn, you can make a melee or ranged attack with a second psychic blade as a Bonus Action on the same turn if your other hand is free to create it. The damage die of this bonus attack is 1d4 instead of 1d6.

### Level 3: Psi-Bolstered Knack

If you fail an ability check using a skill or tool with which you have proficiency, you can roll one Psionic Energy Die and add the number rolled to the check, potentially turning failure into success. The die is expended only if the roll then succeeds.

### Level 3: Psychic Whispers

You can establish telepathic communication between yourself and others. As a Magic action, choose one or more creatures you can see, up to a number of creatures equal to your Proficiency Bonus, and then roll one Psionic Energy Die. For a number of hours equal to the number rolled, the chosen creatures can speak telepathically with you, and you can speak telepathically with them. To send or receive a message (no action required), you and the other creature must be within 1 mile of each other. A creature can end the telepathic connection at any time (no action required).

### Level 9: Homing Strikes

If you make an attack roll with your Psychic Blade and miss the target, you can roll one Psionic Energy Die and add the number rolled to the attack roll. If this causes the attack to hit, the die is expended.

### Level 9: Psychic Teleportation

As a Bonus Action, you manifest a Psychic Blade, expend one Psionic Energy Die and roll it, and throw the blade at an unoccupied space you can see up to a number of feet away equal to 10 times the number rolled. You then teleport to that space, and the blade vanishes.

### Level 9: Soul Blades

You can now use the following powers with your Psychic Blades.

*See Subclass Feature: **Homing Strikes***

*See Subclass Feature: **Psychic Teleportation***

### Level 13: Psychic Veil

You can weave a veil of psychic static to mask yourself. As a Magic action, you gain the [[Invisible]] condition for 1 hour or until you dismiss this effect (no action required). This invisibility ends early immediately after you deal damage to a creature or you force a creature to make a saving throw.

Once you use this feature, you can't do so again until you finish a Long Rest unless you expend a Psionic Energy Die (no action required) to restore your use of it.

### Level 17: Rend Mind

You can sweep your Psychic Blades through a creature's mind. When you use your Psychic Blades to deal Sneak Attack damage to a creature, you can force that target to make a Wisdom saving throw (DC 8 plus your Dexterity modifier and Proficiency Bonus). If the save fails, the target has the [[Stunned]] condition for 1 minute. The [[Stunned]] target repeats the save at the end of each of its turns, ending the effect on itself on a success.

Once you use this feature, you can't do so again until you finish a Long Rest unless you expend three Psionic Energy Dice (no action required) to restore your use of it.

```vault-subclass
name: Soulknife
short_name: Soulknife
class_name: Rogue
class_source: XPHB
source: XPHB
data:
  subclassFeatures:
    - Soulknife|Rogue|XPHB|Soulknife|XPHB|3
    - Soul Blades|Rogue|XPHB|Soulknife|XPHB|9
    - Psychic Veil|Rogue|XPHB|Soulknife|XPHB|13
    - Rend Mind|Rogue|XPHB|Soulknife|XPHB|17
  subclassTableGroups:
    - subclasses:
        - name: Soulknife
          source: XPHB
      colLabels:
        - "{@tip Die Size|Soulknife Energy Die Size}"
        - "{@tip Number|Soulknife Energy Die Number}"
      rows:
        - - 0
          - 0
        - - 0
          - 0
        - - "{@dice D6}"
          - 4
        - - "{@dice D6}"
          - 4
        - - "{@dice D8}"
          - 6
        - - "{@dice D8}"
          - 6
        - - "{@dice D8}"
          - 6
        - - "{@dice D8}"
          - 6
        - - "{@dice D8}"
          - 8
        - - "{@dice D8}"
          - 8
        - - "{@dice D10}"
          - 8
        - - "{@dice D10}"
          - 8
        - - "{@dice D10}"
          - 10
        - - "{@dice D10}"
          - 10
        - - "{@dice D10}"
          - 10
        - - "{@dice D10}"
          - 10
        - - "{@dice D12}"
          - 12
        - - "{@dice D12}"
          - 12
        - - "{@dice D12}"
          - 12
        - - "{@dice D12}"
          - 12
features:
  - name: Soulknife
    level: 3
    description: |-
      *Strike Foes with Psionic Blades*

      A Soulknife strikes with the mind, cutting through barriers both physical and psychic. These Rogues discover psionic power within themselves and channel it to do their roguish work. As a Soulknife, your psionic abilities might have haunted you since childhood, revealing their full potential only as you experienced the stress of adventure. Or you might have sought out an order of psychic adepts and spent years learning how to manifest your power.

      *See Subclass Feature: **Psionic Power***

      *See Subclass Feature: **Psychic Blades***
  - name: Psionic Power
    level: 3
    description: |-
      You harbor a wellspring of psionic energy within yourself. It is represented by your Psionic Energy Dice, which fuel certain powers you have from this subclass. The Soulknife Energy Dice table shows the number of these dice you have when you reach certain Rogue levels, and the table shows the die size.

      **Soulknife Energy Dice**

      | Rogue Level | Die Size | Number |
      | --- | --- | --- |
      | 3 | D6 | 4 |
      | 5 | D8 | 6 |
      | 9 | D8 | 8 |
      | 11 | D10 | 8 |
      | 13 | D10 | 10 |
      | 17 | D12 | 12 |

      Any features in this subclass that use a Psionic Energy Die use only the dice from this subclass. Some of your powers expend a Psionic Energy Die, as specified in a power's description, and you can't use a power if it requires you to use a die when your Psionic Energy Dice are all expended.

      You regain one of your expended Psionic Energy Dice when you finish a Short Rest, and you regain all of them when you finish a Long Rest.

      *See Subclass Feature: **Psi-Bolstered Knack***

      *See Subclass Feature: **Psychic Whispers***

      The first time you use this power after each Long Rest, you don't expend the Psionic Energy Die. All other times you use the power, you expend the die.
  - name: Psychic Blades
    level: 3
    description: |-
      You can manifest shimmering blades of psychic energy. Whenever you take the Attack action or make an Opportunity Attack, you can manifest a Psychic Blade in your free hand and make the attack with that blade. The magic blade has the following traits:

      The blade vanishes immediately after it hits or misses its target, and it leaves no mark if it deals damage.

      After you attack with the blade on your turn, you can make a melee or ranged attack with a second psychic blade as a Bonus Action on the same turn if your other hand is free to create it. The damage die of this bonus attack is 1d4 instead of 1d6.
  - name: Psi-Bolstered Knack
    level: 3
    description: If you fail an ability check using a skill or tool with which you have proficiency, you can roll one Psionic Energy Die and add the number rolled to the check, potentially turning failure into success. The die is expended only if the roll then succeeds.
  - name: Psychic Whispers
    level: 3
    description: You can establish telepathic communication between yourself and others. As a Magic action, choose one or more creatures you can see, up to a number of creatures equal to your Proficiency Bonus, and then roll one Psionic Energy Die. For a number of hours equal to the number rolled, the chosen creatures can speak telepathically with you, and you can speak telepathically with them. To send or receive a message (no action required), you and the other creature must be within 1 mile of each other. A creature can end the telepathic connection at any time (no action required).
  - name: Homing Strikes
    level: 9
    description: If you make an attack roll with your Psychic Blade and miss the target, you can roll one Psionic Energy Die and add the number rolled to the attack roll. If this causes the attack to hit, the die is expended.
  - name: Psychic Teleportation
    level: 9
    description: As a Bonus Action, you manifest a Psychic Blade, expend one Psionic Energy Die and roll it, and throw the blade at an unoccupied space you can see up to a number of feet away equal to 10 times the number rolled. You then teleport to that space, and the blade vanishes.
  - name: Soul Blades
    level: 9
    description: |-
      You can now use the following powers with your Psychic Blades.

      *See Subclass Feature: **Homing Strikes***

      *See Subclass Feature: **Psychic Teleportation***
  - name: Psychic Veil
    level: 13
    description: |-
      You can weave a veil of psychic static to mask yourself. As a Magic action, you gain the Invisible condition for 1 hour or until you dismiss this effect (no action required). This invisibility ends early immediately after you deal damage to a creature or you force a creature to make a saving throw.

      Once you use this feature, you can't do so again until you finish a Long Rest unless you expend a Psionic Energy Die (no action required) to restore your use of it.
  - name: Rend Mind
    level: 17
    description: |-
      You can sweep your Psychic Blades through a creature's mind. When you use your Psychic Blades to deal Sneak Attack damage to a creature, you can force that target to make a Wisdom saving throw (DC 8 plus your Dexterity modifier and Proficiency Bonus). If the save fails, the target has the Stunned condition for 1 minute. The Stunned target repeats the save at the end of each of its turns, ending the effect on itself on a success.

      Once you use this feature, you can't do so again until you finish a Long Rest unless you expend three Psionic Energy Dice (no action required) to restore your use of it.
```
