---
title: Circle of the Stars
class: Druid
source: XPHB
edition: 5.5e
type: subclass
subclass_title: Druid Subclass
tags:
  - subclass
  - subclass/druid
  - 5-5e
  - xphb
aliases:
  - Circle of the Stars
  - "Druid: Circle of the Stars"
  - Circle of the Stars (Druid)
  - Circle of the Stars (2024)
  - Circle of the Stars 5.5e
export_hash: sha256-21a9002631eb
---

# Circle of the Stars
*Subclass for [[druid|Druid]] (Druid Subclass) | Source: XPHB (5.5e)*

### 📜 Always-Prepared Spells

| Character Level | Spells |
| :---: | :--- |
| **3rd** | guiding bolt |


### Archetype Feature Milestones

| Level | Features Unlocked |
| :---: | :--- |
| **3rd** | Circle of the Stars, Star Map, Starry Form, Archer, Chalice, Dragon |
| **6th** | Cosmic Omen |
| **10th** | Twinkling Constellations |
| **14th** | Full of Stars |

## Subclass Features

### Level 3: Circle of the Stars

*Harness Secrets Hidden in Constellations*

The Circle of the Stars has tracked heavenly patterns since time immemorial, discovering secrets hidden amid the constellations. By understanding these secrets, the Druids of this circle seek to harness the powers of the cosmos.

*See Subclass Feature: **Star Map***

*See Subclass Feature: **Starry Form***

### Level 3: Star Map

You've created a star chart as part of your heavenly studies. It is a Tiny object, and you can use it as a Spellcasting Focus for your Druid spells. You determine its form by rolling on the Star Map table or by choosing one.

While holding the map, you have the Guidance and Guiding Bolt spells prepared, and you can cast Guiding Bolt without expending a spell slot. You can cast it in that way a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.

If you lose the map, you can perform a 1-hour ceremony to magically create a replacement. This ceremony can be performed during a Short or Long Rest, and it destroys the previous map.

**Star Map**

| 1d6 | Map Form |
| --- | --- |
| 1 | A scroll bearing depictions of constellations |
| 2 | A stone tablet with fine holes drilled through it |
| 3 | An owlbear hide tooled with stellar symbols |
| 4 | A collection of maps bound in an ebony cover |
| 5 | A crystal engraved with starry patterns |
| 6 | A glass disk etched with constellations |

### Level 3: Starry Form

As a Bonus Action, you can expend a use of your Wild Shape feature to take on a starry form rather than shape-shifting.

While in your starry form, you retain your game statistics, but your body becomes luminous, your joints glimmer like stars, and glowing lines connect them as on a star chart. This form sheds Bright Light in a 10-foot radius and Dim Light for an additional 10 feet. The form lasts for 10 minutes. It ends early if you dismiss it (no action required), have the [[Incapacitated]] condition, or use this feature again.

Whenever you assume your starry form, choose which of the following constellations glimmers on your body; your choice gives you certain benefits while in the form.

*See Subclass Feature: **Archer***

*See Subclass Feature: **Chalice***

*See Subclass Feature: **Dragon***

### Level 3: Archer

A constellation of an archer appears on you. When you activate this form and as a Bonus Action on your subsequent turns while it lasts, you can make a ranged spell attack, hurling a luminous arrow that targets one creature within 60 feet of yourself. On a hit, the attack deals Radiant damage equal to 1d8 plus your Wisdom modifier.

### Level 3: Chalice

A constellation of a life-giving goblet appears on you. Whenever you cast a spell using a spell slot that restores Hit Points to a creature, you or another creature within 30 feet of you can regain Hit Points equal to 1d8 plus your Wisdom modifier.

### Level 3: Dragon

A constellation of a wise dragon appears on you. When you make an Intelligence or a Wisdom check or a Constitution saving throw to maintain Concentration, you can treat a roll of 9 or lower on the d20 as a 10.

### Level 6: Cosmic Omen

Whenever you finish a Long Rest, you can consult your Star Map for omens and roll a die. Until you finish your next Long Rest, you gain access to a special Reaction based on whether you rolled an even or an odd number on the die:

- **Weal (even):** Whenever a creature you can see within 30 feet of you is about to make a D20 Test, you can take a Reaction to roll 1d6 and add the number rolled to the total.
- **Woe (odd):** Whenever a creature you can see within 30 feet of you is about to make a D20 Test, you can take a Reaction to roll 1d6 and subtract the number rolled from the total.

You can use this Reaction a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.

### Level 10: Twinkling Constellations

The constellations of your Starry Form improve. The 1d8 of the Archer and the Chalice becomes 2d8, and while the Dragon is active, you have a Fly Speed of 20 feet and can hover.

Moreover, at the start of each of your turns while in your Starry Form, you can change which constellation glimmers on your body.

### Level 14: Full of Stars

While in your Starry Form, you become partially incorporeal, giving you Resistance to Bludgeoning, Piercing, and Slashing damage.

```vault-subclass
name: Circle of the Stars
short_name: Stars
class_name: Druid
class_source: XPHB
source: XPHB
data:
  additionalSpells:
    - known:
        "3":
          - guidance|xphb#c
      prepared:
        "3":
          - guiding bolt|xphb
  subclassFeatures:
    - Circle of the Stars|Druid|XPHB|Stars|XPHB|3
    - Cosmic Omen|Druid|XPHB|Stars|XPHB|6
    - Twinkling Constellations|Druid|XPHB|Stars|XPHB|10
    - Full of Stars|Druid|XPHB|Stars|XPHB|14
features:
  - name: Circle of the Stars
    level: 3
    description: |-
      *Harness Secrets Hidden in Constellations*

      The Circle of the Stars has tracked heavenly patterns since time immemorial, discovering secrets hidden amid the constellations. By understanding these secrets, the Druids of this circle seek to harness the powers of the cosmos.

      *See Subclass Feature: **Star Map***

      *See Subclass Feature: **Starry Form***
  - name: Star Map
    level: 3
    description: |-
      You've created a star chart as part of your heavenly studies. It is a Tiny object, and you can use it as a Spellcasting Focus for your Druid spells. You determine its form by rolling on the Star Map table or by choosing one.

      While holding the map, you have the Guidance and Guiding Bolt spells prepared, and you can cast Guiding Bolt without expending a spell slot. You can cast it in that way a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.

      If you lose the map, you can perform a 1-hour ceremony to magically create a replacement. This ceremony can be performed during a Short or Long Rest, and it destroys the previous map.

      **Star Map**

      | 1d6 | Map Form |
      | --- | --- |
      | 1 | A scroll bearing depictions of constellations |
      | 2 | A stone tablet with fine holes drilled through it |
      | 3 | An owlbear hide tooled with stellar symbols |
      | 4 | A collection of maps bound in an ebony cover |
      | 5 | A crystal engraved with starry patterns |
      | 6 | A glass disk etched with constellations |
  - name: Starry Form
    level: 3
    description: |-
      As a Bonus Action, you can expend a use of your Wild Shape feature to take on a starry form rather than shape-shifting.

      While in your starry form, you retain your game statistics, but your body becomes luminous, your joints glimmer like stars, and glowing lines connect them as on a star chart. This form sheds Bright Light in a 10-foot radius and Dim Light for an additional 10 feet. The form lasts for 10 minutes. It ends early if you dismiss it (no action required), have the Incapacitated condition, or use this feature again.

      Whenever you assume your starry form, choose which of the following constellations glimmers on your body; your choice gives you certain benefits while in the form.

      *See Subclass Feature: **Archer***

      *See Subclass Feature: **Chalice***

      *See Subclass Feature: **Dragon***
  - name: Archer
    level: 3
    description: A constellation of an archer appears on you. When you activate this form and as a Bonus Action on your subsequent turns while it lasts, you can make a ranged spell attack, hurling a luminous arrow that targets one creature within 60 feet of yourself. On a hit, the attack deals Radiant damage equal to 1d8 plus your Wisdom modifier.
  - name: Chalice
    level: 3
    description: A constellation of a life-giving goblet appears on you. Whenever you cast a spell using a spell slot that restores Hit Points to a creature, you or another creature within 30 feet of you can regain Hit Points equal to 1d8 plus your Wisdom modifier.
  - name: Dragon
    level: 3
    description: A constellation of a wise dragon appears on you. When you make an Intelligence or a Wisdom check or a Constitution saving throw to maintain Concentration, you can treat a roll of 9 or lower on the d20 as a 10.
  - name: Cosmic Omen
    level: 6
    description: |-
      Whenever you finish a Long Rest, you can consult your Star Map for omens and roll a die. Until you finish your next Long Rest, you gain access to a special Reaction based on whether you rolled an even or an odd number on the die:

      - **Weal (even):** Whenever a creature you can see within 30 feet of you is about to make a D20 Test, you can take a Reaction to roll 1d6 and add the number rolled to the total.
      - **Woe (odd):** Whenever a creature you can see within 30 feet of you is about to make a D20 Test, you can take a Reaction to roll 1d6 and subtract the number rolled from the total.

      You can use this Reaction a number of times equal to your Wisdom modifier (minimum of once), and you regain all expended uses when you finish a Long Rest.
  - name: Twinkling Constellations
    level: 10
    description: |-
      The constellations of your Starry Form improve. The 1d8 of the Archer and the Chalice becomes 2d8, and while the Dragon is active, you have a Fly Speed of 20 feet and can hover.

      Moreover, at the start of each of your turns while in your Starry Form, you can change which constellation glimmers on your body.
  - name: Full of Stars
    level: 14
    description: While in your Starry Form, you become partially incorporeal, giving you Resistance to Bludgeoning, Piercing, and Slashing damage.
```
