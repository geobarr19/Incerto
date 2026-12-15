---
title: Aberrant Sorcery
class: Sorcerer
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Sorcerer Subclass
tags:
  - subclass
  - subclass/sorcerer
  - 5-5e
  - xphb
aliases:
  - Aberrant Sorcery
  - "Sorcerer: Aberrant Sorcery"
  - Aberrant Sorcery (Sorcerer)
  - Aberrant Sorcery (2024)
  - Aberrant Sorcery 5.5e
export_hash: sha256-0fd8fa92cbf5
---

# Aberrant Sorcery
*Subclass for [[sorcerer|Sorcerer]] (Sorcerer Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | arms of hadar, calm emotions, detect thoughts, dissonant whispers, mind sliver |
| **5th** | hunger of hadar, sending |
| **7th** | evard's black tentacles, summon aberration |
| **9th** | rary's telepathic bond, telekinesis |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Aberrant Sorcery, Psionic Spells, Telepathic Speech |
| **6th** | Psionic Sorcery, Psychic Defenses |
| **14th** | Revelation in Flesh |
| **18th** | Warping Implosion |

## Subclass Features

### Level 3: Aberrant Sorcery

*Wield Unnatural Psionic Power*

An alien influence has wrapped its tendrils around your mind, giving you psionic power. You can now touch other minds with that power and alter the world around you. Will this power shine from you as a hopeful beacon to others? Or will you be a terror to those who feel the stab of your mind?

Perhaps a psychic wind from the Astral Plane carried psionic energy to you, or you were exposed to the Far Realm's warping influence. Alternatively, you were implanted with a mind flayer tadpole, but your transformation into a mind flayer never occurred; now the tadpole's psionic power is yours. However you acquired this power, your mind is aflame with it.

*See Subclass Feature: **Psionic Spells***

*See Subclass Feature: **Telepathic Speech***

### Level 3: Psionic Spells

When you reach a Sorcerer level specified in the Psionic Spells table, you thereafter always have the listed spells prepared.

**Psionic Spells**

| Sorcerer Level | Spells |
| --- | --- |
| 3 | Arms of Hadar, Calm Emotions, Detect Thoughts, Dissonant Whispers, Mind Sliver |
| 5 | Hunger of Hadar, Sending |
| 7 | Evard's Black Tentacles, Summon Aberration |
| 9 | Rary's Telepathic Bond, Telekinesis |

### Level 3: Telepathic Speech

You can form a telepathic connection between your mind and the mind of another. As a Bonus Action, choose one creature you can see within 30 feet of yourself. You and the chosen creature can communicate telepathically with each other while the two of you are within a number of miles of each other equal to your Charisma modifier (minimum of 1 mile). To understand each other, you each must mentally use a language the other knows.

The telepathic connection lasts for a number of minutes equal to your Sorcerer level. It ends early if you use this ability to form a connection with a different creature.

### Level 6: Psionic Sorcery

When you cast any level 1+ spell from your Psionic Spells feature, you can cast it by expending a spell slot as normal or by spending a number of Sorcery Points equal to the spell's level. If you cast the spell using Sorcery Points, it requires no Verbal or Somatic components, and it requires no Material components unless they are consumed by the spell or have a cost specified in it.

### Level 6: Psychic Defenses

You have Resistance to Psychic damage, and you have Advantage on saving throws to avoid or end the [[Charmed]] or [[Frightened]] condition.

### Level 14: Revelation in Flesh

You can unleash the aberrant truth hidden within yourself. As a Bonus Action, you can spend 1 Sorcery Point or more to magically alter your body for 10 minutes. For each Sorcery Point you spend, you gain one of the following benefits of your choice, the effects of which last until the alteration ends.

#### Aquatic Adaptation

You gain a Swim Speed equal to twice your Speed, and you can breathe underwater. Gills grow from your neck or flare behind your ears, and your fingers become webbed or you grow wriggling cilia.

#### Glistening Flight

You gain a Fly Speed equal to your Speed, and you can hover. As you fly, your skin glistens with mucus or otherworldly light.

#### See the Invisible

You can see any [[Invisible]] creature within 60 feet of yourself that isn't behind Total Cover. Your eyes also turn black or become writhing sensory tendrils.

#### Wormlike Movement

Your body, along with any equipment you are wearing or carrying, becomes slimy and pliable. You can move through any space as narrow as 1 inch, and you can spend 5 feet of movement to escape from nonmagical restraints or the [[Grappled]] condition.

### Level 18: Warping Implosion

You can unleash a space-warping anomaly. As a Magic action, you teleport to an unoccupied space you can see within 120 feet of yourself. Immediately after you disappear, each creature within 30 feet of the space you left must make a Strength saving throw against your spell save DC. On a failed save, a creature takes 3d10 Force damage and is pulled straight toward the space you left, ending in an unoccupied space as close to your former space as possible. On a successful save, the creature takes half as much damage only.

Once you use this feature, you can't do so again until you finish a Long Rest unless you spend 5 Sorcery Points (no action required) to restore your use of it.

```vault-subclass
name: Aberrant Sorcery
short_name: Aberrant
class_name: Sorcerer
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - prepared:
        "3":
          - arms of hadar|xphb
          - calm emotions|xphb
          - detect thoughts|xphb
          - dissonant whispers|xphb
          - mind sliver|xphb#c
        "5":
          - hunger of hadar|xphb
          - sending|xphb
        "7":
          - evard's black tentacles|xphb
          - summon aberration|xphb
        "9":
          - rary's telepathic bond|xphb
          - telekinesis|xphb
  subclassFeatures:
    - Aberrant Sorcery|Sorcerer|XPHB|Aberrant|XPHB|3
    - Psionic Sorcery|Sorcerer|XPHB|Aberrant|XPHB|6
    - Psychic Defenses|Sorcerer|XPHB|Aberrant|XPHB|6
    - Revelation in Flesh|Sorcerer|XPHB|Aberrant|XPHB|14
    - Warping Implosion|Sorcerer|XPHB|Aberrant|XPHB|18
features:
  - name: Aberrant Sorcery
    level: 3
    description: |-
      *Wield Unnatural Psionic Power*

      An alien influence has wrapped its tendrils around your mind, giving you psionic power. You can now touch other minds with that power and alter the world around you. Will this power shine from you as a hopeful beacon to others? Or will you be a terror to those who feel the stab of your mind?

      Perhaps a psychic wind from the Astral Plane carried psionic energy to you, or you were exposed to the Far Realm's warping influence. Alternatively, you were implanted with a mind flayer tadpole, but your transformation into a mind flayer never occurred; now the tadpole's psionic power is yours. However you acquired this power, your mind is aflame with it.

      *See Subclass Feature: **Psionic Spells***

      *See Subclass Feature: **Telepathic Speech***
  - name: Psionic Spells
    level: 3
    description: |-
      When you reach a Sorcerer level specified in the Psionic Spells table, you thereafter always have the listed spells prepared.

      **Psionic Spells**

      | Sorcerer Level | Spells |
      | --- | --- |
      | 3 | Arms of Hadar, Calm Emotions, Detect Thoughts, Dissonant Whispers, Mind Sliver |
      | 5 | Hunger of Hadar, Sending |
      | 7 | Evard's Black Tentacles, Summon Aberration |
      | 9 | Rary's Telepathic Bond, Telekinesis |
  - name: Telepathic Speech
    level: 3
    description: |-
      You can form a telepathic connection between your mind and the mind of another. As a Bonus Action, choose one creature you can see within 30 feet of yourself. You and the chosen creature can communicate telepathically with each other while the two of you are within a number of miles of each other equal to your Charisma modifier (minimum of 1 mile). To understand each other, you each must mentally use a language the other knows.

      The telepathic connection lasts for a number of minutes equal to your Sorcerer level. It ends early if you use this ability to form a connection with a different creature.
  - name: Psionic Sorcery
    level: 6
    description: When you cast any level 1+ spell from your Psionic Spells feature, you can cast it by expending a spell slot as normal or by spending a number of Sorcery Points equal to the spell's level. If you cast the spell using Sorcery Points, it requires no Verbal or Somatic components, and it requires no Material components unless they are consumed by the spell or have a cost specified in it.
  - name: Psychic Defenses
    level: 6
    description: You have Resistance to Psychic damage, and you have Advantage on saving throws to avoid or end the Charmed or Frightened condition.
  - name: Revelation in Flesh
    level: 14
    description: |-
      You can unleash the aberrant truth hidden within yourself. As a Bonus Action, you can spend 1 Sorcery Point or more to magically alter your body for 10 minutes. For each Sorcery Point you spend, you gain one of the following benefits of your choice, the effects of which last until the alteration ends.

      #### Aquatic Adaptation

      You gain a Swim Speed equal to twice your Speed, and you can breathe underwater. Gills grow from your neck or flare behind your ears, and your fingers become webbed or you grow wriggling cilia.

      #### Glistening Flight

      You gain a Fly Speed equal to your Speed, and you can hover. As you fly, your skin glistens with mucus or otherworldly light.

      #### See the Invisible

      You can see any Invisible creature within 60 feet of yourself that isn't behind Total Cover. Your eyes also turn black or become writhing sensory tendrils.

      #### Wormlike Movement

      Your body, along with any equipment you are wearing or carrying, becomes slimy and pliable. You can move through any space as narrow as 1 inch, and you can spend 5 feet of movement to escape from nonmagical restraints or the Grappled condition.
  - name: Warping Implosion
    level: 18
    description: |-
      You can unleash a space-warping anomaly. As a Magic action, you teleport to an unoccupied space you can see within 120 feet of yourself. Immediately after you disappear, each creature within 30 feet of the space you left must make a Strength saving throw against your spell save DC. On a failed save, a creature takes 3d10 Force damage and is pulled straight toward the space you left, ending in an unoccupied space as close to your former space as possible. On a successful save, the creature takes half as much damage only.

      Once you use this feature, you can't do so again until you finish a Long Rest unless you spend 5 Sorcery Points (no action required) to restore your use of it.
```
