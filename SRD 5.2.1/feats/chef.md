---
title: Chef
source: XPHB
edition: 5.5e
kind: general
prerequisite: Level 4+
abilities:
  - con
  - wis
benefit_count: 4
modelled_count: 1
tags:
  - feat
  - feat/general
  - 5-5e
  - xphb
aliases:
  - Chef
  - Chef (2024)
  - Chef 5.5e
export_hash: sha256-e005d5d54e5f
---

# Chef

*general · Level 4+ | Source: XPHB (5.5e)*

You gain the following benefits.

**Cook's Utensils.** You gain proficiency with Cook's Utensils if you don't already have it.

**Replenishing Meal.** As part of a Short Rest, you can cook special food if you have ingredients and Cook's Utensils on hand. You can prepare enough of this food for a number of creatures equal to 4 plus your Proficiency Bonus. At the end of the Short Rest, any creature who eats the food and spends one or more Hit Dice to regain Hit Points regains an extra 1d8 Hit Points.

**Bolstering Treats.** With 1 hour of work or when you finish a Long Rest, you can cook a number of treats equal to your Proficiency Bonus if you have ingredients and Cook's Utensils on hand. These special treats last 8 hours after being made. A creature can use a Bonus Action to eat one of those treats to gain a number of Temporary Hit Points equal to your Proficiency Bonus.

```vault-feat
benefits:
  - key: ability_score_increase
    name: Ability Score Increase
    text: Increase your Constitution or Wisdom score by 1, to a maximum of 20.
    effects:
      - type: ability_score_choice
        options:
          - con
          - wis
        amount: 1
        max: 20
  - key: overview
    text: You gain the following benefits.
  - key: cook_s_utensils
    name: Cook's Utensils
    text: You gain proficiency with Cook's Utensils if you don't already have it.
  - key: replenishing_meal
    name: Replenishing Meal
    text: As part of a Short Rest, you can cook special food if you have ingredients and Cook's Utensils on hand. You can prepare enough of this food for a number of creatures equal to 4 plus your Proficiency Bonus. At the end of the Short Rest, any creature who eats the food and spends one or more Hit Dice to regain Hit Points regains an extra 1d8 Hit Points.
  - key: bolstering_treats
    name: Bolstering Treats
    text: With 1 hour of work or when you finish a Long Rest, you can cook a number of treats equal to your Proficiency Bonus if you have ingredients and Cook's Utensils on hand. These special treats last 8 hours after being made. A creature can use a Bonus Action to eat one of those treats to gain a number of Temporary Hit Points equal to your Proficiency Bonus.
```
