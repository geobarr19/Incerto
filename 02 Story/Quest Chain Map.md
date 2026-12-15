---
tags: [dm, story, map]
cssclasses: [dnd]
---
# Quest Chain Map

> [!tip] Read this to see how everything chains. Solid arrows are required. Dotted arrows are optional or choice-based.

```mermaid
flowchart TD
  subgraph ACT1["Act I: The Welcome"]
    A1["Arrive in Viktal"] --> A2["Huva: Holy Elixir quest"]
    A2 --> A3["Hearth herbs (Bentwitch)"]
    A3 --> A4["Cave of Seven: Laveeda"]
    A4 --> A5["Goddess restores eyes (debt)"]
    A5 --> T1["Tithe I"]
  end
  subgraph ACT2["Act II: The Names"]
    T1 --> B1["Old Straw and the funeral"]
    B1 --> B2["Briggdarrow"]
    B1 --> B3["Nobody's Inn: garlic"]
    B2 --> B4["Lake Kronov: aquatic herbs"]
    B3 --> B5["Gobliwood: fey poisons"]
    B4 --> B6["Laticia fight"]
    B5 --> B6
    B6 --> T2["Tithe II"]
  end
  subgraph ACT3["Act III: The Eyes"]
    T2 --> C1["Mount Arak: fey monarchs"]
    C1 --> C2["Gwydion's Claw: foxglove"]
    C2 --> C3["Gurgyl heist: lemon balm"]
    C3 --> C4["Brew the Holy Elixir"]
    C4 --> T3["Tithe III"]
  end
  subgraph ACT4["Act IV: The Thread"]
    T3 --> D1["Black Root: 14 herbs"]
    D1 --> D2["Sisters freed, Goristro dies"]
    D2 --> D3["The cry, dolls, Wanted +100"]
    D3 --> D4["Path A: the Gurgyl"]
    T3 -.-> D5["Path B: Tithe IV in Viktal"]
    D4 --> D6["The ash"]
    D5 --> D6
  end
  C4 -.-> D4
  A4 -.-> S1["Cauldron Souls fray"]
  B6 -.-> S1
  S1 -.-> D4
```

## What unlocks what
| Needs | Unlocks |
|---|---|
| Hearth herbs (4) | Greater healing potions ([[Herb Atlas]]) |
| Fey-touched poisons (4) | Weapon poison, antidote |
| Aquatic restoratives (2) | Supreme healing, restore potion |
| Rebel's Root (garlic) | Protection potion: Mother and her creations will not enter the circle |
| Arsenal (foxglove, mandrake, lemon balm) | **Holy Elixir** and the ultimate healing potion |
| All **14** herbs | The **trigger** at [[Black Root]] |
| Fey Alliance ([[Side Quests]]) | Fey help at Tithe III and Tithe IV |
| Friends of the Shadow | Shadow creatures help kill Goristro before Lorinda |

## Side quests slot-in
[[Side Quests]] lists each side quest with the act it fits best.

## If the party goes off the map
Pick the nearest unfinished node. If they are fighting Lorinda too early, let Goristro appear and shriek first ([[Laoirse and Goristro]]).
