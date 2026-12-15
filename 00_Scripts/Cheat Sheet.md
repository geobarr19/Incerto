## Rules

1. Every note has one kind tag in `tags:`. Plain words, no `#` in the Properties panel.
2. `owner` = plain text, exact file name. Everything else (`location`, `faction`, `keeper`) = link: `"[[Viktal]]"`.
3. `known: true` → players can see it in the Codex. Items use `identified` / `curse_known` instead.
4. Never type `cssclasses`. Set properties, then run **QuickAdd: Sync styles**.
5. `summary` is player-safe. Secrets go only in `[!secret]-` callouts. Don't show those notes.
6. Gold is a number in `money_gp`.
7. `type:` is reserved for Atlas (creature type). Don't use it for kinds.

## Kind tags

|Tag|What it is|
|---|---|
|`character`|a player character (needs `money_gp` to shop)|
|`npc`|non-player character|
|`monster`|creature|
|`place`|location|
|`shop`|a shop|
|`item`|an item|
|`faction`|group or organisation|
|`quest`|quest|
|`spell`|spell|
|`random-table`|random table|
|`session`|session log|

Extra tags (`dungeon`, `undead`, `tepest`) are free to add alongside the kind tag.

## Universal properties

|Property|Meaning|
|---|---|
|`summary`|one-line, player-safe blurb|
|`image`|art, `"[[file.png]]"`|
|`known`|true = players can see it|
|`accent`|colour name (list below). `mood` still works too|
|`bg`|background pattern (list below)|
|`location`|link to a place|
|`faction`|link to a faction|
|`status`|alive / dead / missing / open / done / failed|
|`aliases`|other names|

## Frontmatter by kind

```yaml
# character
tags: [character]
player:
race:
class:        # barbarian, bard, cleric, druid, fighter, monk, paladin, ranger, rogue, sorcerer, warlock, wizard, artificer, tailor
level:        # 5+ double portrait frame, 17+ glowing title
background:
money_gp: 0
accent:
bg:
location:
summary:
image:

# npc
tags: [npc]
role:
race:
attitude: neutral
accent:       # ally, villain, or any colour
location:
faction:
status: alive
known: false
summary:
image:

# monster
tags: [monster]
cr:
ac:
hp:
threat: standard
accent:       # undead, fey, or any colour
location:
known: false
summary:
image:

# place
tags: [place]
region:
ruler:
danger: low
accent:       # town, haunted, or any colour
known: false
summary:
image:

# shop
tags: [shop]
keeper:
location:
money_gp: 0
danger:
known: false
summary:
image:

# item
tags: [item]
owner:
qty: 1
weight: 0
value: 0
price:
rarity: common
attunement: false
identified: true
unidentified_name:
unidentified_image:
image:
description:
curse:
curse_known: false

# faction
tags: [faction]
leader:
attitude: neutral
accent:
location:
known: false
summary:
image:

# quest
tags: [quest]
quest_type:   # main, side, personal, bounty, mystery
status: open
giver:
reward:
location:
known: false
summary:

# spell
tags: [spell]
school:       # abjuration, conjuration, divination, enchantment, evocation, illusion, necromancy, transmutation
level:        # 0-9 or cantrip
casting_time:
range:
components:
duration:

# random-table
tags: [random-table]
table_type:   # encounter, loot, rumor, weather, name, event
die:
location:

# session
tags: [session]
number:
date:
summary:
```

## Properties that set the style

|Property|Values|
|---|---|
|`rarity` (item)|common, uncommon, rare, very rare, legendary|
|`curse_known: true` (item)|turns the item note crimson|
|`danger` (place, shop)|safe, low, moderate, high, deadly|
|`threat` (monster)|minion, standard, elite, boss|
|`attitude` (npc, faction)|friendly, neutral, wary, hostile|
|`quest_type`|main, side, personal, bounty, mystery|
|`status` (quest)|open, active, done, failed, hold, hidden|
|`school` (spell)|the 8 schools|
|`table_type`|encounter, loot, rumor, weather, name, event|
|`race` (character)|pill under the title (human, elf, half-orc, tiefling, … see the CSS for the full list)|

Default colours: character, quest, session = gold; place = green; monster = red; npc = blue; item = by rarity; shop = copper; faction = periwinkle; spell = indigo (or by school); random table = steel.

## Colours (`accent:` or `mood:`)

- Colours: `crimson` `blood` `ember` `amber` `gold` `bone` `lime` `emerald` `forest` `teal` `ice` `sky` `azure` `indigo` `violet` `magenta` `rose` `silver`
- Moods: `town` `cursed` `haunted` `undead` `fey` `ally` `villain`
- Class, rarity and school set a colour automatically. `accent` overrides it.

**Changing colours yourself** (in `dnd.css`):

- Whole kind: edit the hex in the "NOTE KINDS" section, e.g. `.dnd.place { --acc: #7fc8a0; ... }`
- Everything at once: edit `--acc` at the top ("EDIT ME")
- New named colour: add one line at the very bottom, `.dnd.dnd.accent-mine { --acc: #ff66aa; }`, then use `accent: mine`
- Darkness of the page: `--bg-tint`. Glow strength: `--glow`

## Backgrounds (`bg:`)

`grain` (default) · `stars` · `diamonds` · `grid` · `arcane` · `embers` (slowly drifting) · `none`

## Callouts

Callouts work in every note kind. Use whichever fits.

- Everywhere: `[!lore]` `[!scroll]` `[!letter]` `[!readaloud]` `[!dm]` `[!hook]` `[!boon]` `[!journal]`
- Place: `[!npc]` `[!rumor]` `[!danger]` `[!secret]`
- Monster: `[!tactics]` `[!weakness]` `[!lair]` `[!loot]`
- NPC: `[!voice]` `[!wants]` `[!secret]`
- Character: `[!trait]` `[!ideal]` `[!bond]` `[!flaw]` `[!goal]`
- Item: `[!properties]` `[!history]` `[!attunement]` `[!curse]`
- Spell: `[!upcast]` `[!material]` `[!variant]`
- Quest: `[!objective]` `[!clue]` `[!complication]` `[!reward]`
- Built-in ones (`[!note]`, `[!tip]`, `[!warning]`…) get the same look
- Add `-` after the name to collapse: `[!secret]-`

## Images (any note, any kind, any place)

Images are never automatic. Add one only where you want it.

- `![[x.png|banner]]` wide banner
- `![[x.png|portrait]]` arched portrait, floats right (`portrait-left` for left)
- `![[x.png|medallion]]` round portrait, floats right (`medallion-left` for left)
- `![[x.png|item]]` framed square art, floats right
- `![[x.png|map]]` framed wide map
- `![[x.png|art]]` plain framed picture, centred
- `---` divider (ornament matches the note kind or class)
- Sizes: `--banner-h`, `--portrait-w`, `--medallion-w`, `--item-w` at the top of `dnd.css`

## Bases

- Codex note: what the party knows
- Connections block: what links to this note
- Inventory block: what this note holds (`owner` = its name)
- Shop stock block: safe-to-show stock
- DM Dashboard: every item and who holds it

## Commands (Ctrl/Cmd + P)

- QuickAdd: Buy
- QuickAdd: Give
- QuickAdd: Sync styles
- QuickAdd: Convert type to tags (one time)

## If something looks off

- No styling: run Sync styles. Check the kind tag is spelled right.
- Old look still showing after updating: run Sync styles on **All notes** once (it cleans the old classes).
- Pill missing under the title: the value isn't in the CSS list. Add `.dnd.race-yourrace { --pill: "Your Race"; }`.
- Colour name does nothing: add it at the bottom of `dnd.css` (see above).
- Item missing from an inventory: `owner` doesn't match the note name exactly, or the note has no `item` tag.
- Buy says no money: `money_gp` isn't a number.
- Buy says no characters or shops: missing `character` or `shop` tag.
- Atlas stat block acting up: check `type` is still the creature type, and try `SKIP_STATBLOCKS = true` in the Sync script.