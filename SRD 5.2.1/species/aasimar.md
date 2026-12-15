---
title: Aasimar
source: XPHB
edition: 5.5e
size: Small or Medium
speed: 30 ft.
creature_type: humanoid
darkvision: 60
tags:
  - species
  - size/small
  - size/medium
  - 5-5e
  - xphb
aliases:
  - Aasimar
  - Aasimar (2024)
  - Aasimar 5.5e
export_hash: sha256-e818f408720f
---

# Aasimar

*Small or Medium, 30 ft. | Source: XPHB (5.5e)*

**Celestial Resistance.** You have Resistance to Necrotic damage and Radiant damage.

**Darkvision.** You have Darkvision with a range of 60 feet.

**Healing Hands.** As a Magic action, you touch a creature and roll a number of d4s equal to your Proficiency Bonus. The creature regains a number of Hit Points equal to the total rolled. Once you use this trait, you can't use it again until you finish a Long Rest.

**Light Bearer.** You know the Light cantrip. Charisma is your spellcasting ability for it.

**Celestial Revelation.** When you reach character level 3, you can transform as a Bonus Action using one of the options below (choose the option each time you transform). The transformation lasts for 1 minute or until you end it (no action required). Once you transform, you can't do so again until you finish a Long Rest.

Once on each of your turns before the transformation ends, you can deal extra damage to one target when you deal damage to it with an attack or a spell. The extra damage equals your Proficiency Bonus, and the extra damage's type is either Necrotic for Necrotic Shroud or Radiant for Heavenly Wings and Inner Radiance.

Here are the transformation options:

- **Heavenly Wings:** Two spectral wings sprout from your back temporarily. Until the transformation ends, you have a Fly Speed equal to your Speed.
- **Inner Radiance:** Searing light temporarily radiates from your eyes and mouth. For the duration, you shed Bright Light in a 10-foot radius and Dim Light for an additional 10 feet, and at the end of each of your turns, each creature within 10 feet of you takes Radiant damage equal to your Proficiency Bonus.
- **Necrotic Shroud:** Your eyes briefly become pools of darkness, and flightless wings sprout from your back temporarily. Creatures other than your allies within 10 feet of you must succeed on a Charisma saving throw (DC 8 plus your Charisma modifier and Proficiency Bonus) or have the [[Frightened]] condition until the end of your next turn.

```vault-species
traits:
  - key: celestial_resistance
    name: Celestial Resistance
    text: You have Resistance to Necrotic damage and Radiant damage.
  - key: darkvision
    name: Darkvision
    text: You have Darkvision with a range of 60 feet.
  - key: healing_hands
    name: Healing Hands
    text: As a Magic action, you touch a creature and roll a number of d4s equal to your Proficiency Bonus. The creature regains a number of Hit Points equal to the total rolled. Once you use this trait, you can't use it again until you finish a Long Rest.
  - key: light_bearer
    name: Light Bearer
    text: You know the Light cantrip. Charisma is your spellcasting ability for it.
  - key: celestial_revelation
    name: Celestial Revelation
    text: |-
      When you reach character level 3, you can transform as a Bonus Action using one of the options below (choose the option each time you transform). The transformation lasts for 1 minute or until you end it (no action required). Once you transform, you can't do so again until you finish a Long Rest.

      Once on each of your turns before the transformation ends, you can deal extra damage to one target when you deal damage to it with an attack or a spell. The extra damage equals your Proficiency Bonus, and the extra damage's type is either Necrotic for Necrotic Shroud or Radiant for Heavenly Wings and Inner Radiance.

      Here are the transformation options:

      - **Heavenly Wings:** Two spectral wings sprout from your back temporarily. Until the transformation ends, you have a Fly Speed equal to your Speed.
      - **Inner Radiance:** Searing light temporarily radiates from your eyes and mouth. For the duration, you shed Bright Light in a 10-foot radius and Dim Light for an additional 10 feet, and at the end of each of your turns, each creature within 10 feet of you takes Radiant damage equal to your Proficiency Bonus.
      - **Necrotic Shroud:** Your eyes briefly become pools of darkness, and flightless wings sprout from your back temporarily. Creatures other than your allies within 10 feet of you must succeed on a Charisma saving throw (DC 8 plus your Charisma modifier and Proficiency Bonus) or have the Frightened condition until the end of your next turn.
speciesSpellcasting:
  trait: Light Bearer
  ability: cha
  spells:
    - level: 1
      key: light
      cantrip: true
      kind: known
      id: light
      name: Light
```
