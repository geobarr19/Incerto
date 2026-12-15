---
statblock: true
name: The Eye Collector
size: Medium
type: aberration
alignment: Neutral Evil
ac: 18
ac_class: natural armor
hp: 210
hit_dice: 20d8 + 120
speed: 30
other_speeds: climb 30 ft.
stats:
  - 14
  - 18
  - 22
  - 20
  - 18
  - 16
saves:
  - Dex: 8
  - Con: 10
  - Int: 9
  - Wis: 8
skills: Insight +8, Investigation +9, Perception +12, Stealth +8
damage_resistances: psychic; necrotic
condition_immunities: frightened
senses: truesight 60 ft., passive Perception 22
languages: Common, Deep Speech, telepathy 120 ft.
cr: "11"
passive_perception: 22
traits:
  - name: Many-Eyed Horror
    desc: The Eye Collector can't be Surprised and has advantage on Initiative rolls.
  - name: Adaptive Sight
    desc: The Eye Collector learns from repeated attacks. The first time each round the Eye Collector takes damage from a source, it records the damage type until the end of combat. The next time it takes the same type of damage, the damage is reduced by 5.
  - name: Shared Vision
    desc: The Eye Collector can see through the senses of any Marked creature. It ignores Half Cover and Three-Quarters Cover when attacking creatures within 10 feet of a Marked creature.
  - name: Marked for Collection
    desc: |-
      At the start of combat, up to 3 creatures the Eye Collector can see become Marked until the end of combat. A Marked creature sheds faint magical eyes across its skin. The Eye Collector always knows the location of Marked creatures while on the same plane of existence.

      Whenever a creature dies within 15 feet of a Marked creature, the Eye Collector gains one of the following benefits of its choice:
      - Regains 15 Hit Points.
      - Teleports up to 30 feet.
      - Recharges Shared Vision.

      A creature can remove its Mark as an action with a successful DC 17 Wisdom (Medicine) or Intelligence (Arcana) check.
actions:
  - name: Multiattack
    desc: The Eye Collector makes three attacks using Eye Scalpel or Grasping Tendril in any combination.
  - name: Eye Scalpel
    desc: "Melee Weapon Attack: +8 to hit, reach 5 ft., one target. Hit: 12 (2d6 + 5) slashing damage plus 9 (2d8) psychic damage."
  - name: Grasping Tendril
    desc: "Melee Weapon Attack: +8 to hit, reach 15 ft., one creature. Hit: 10 (1d10 + 5) bludgeoning damage, and the target is Grappled (escape DC 16)."
  - name: Shared Vision (Recharge 5-6)
    desc: The Eye Collector attacks through the eyes of the Marked. Each creature of the Eye Collector's choice within 15 feet of a Marked creature must make a DC 17 Wisdom saving throw. On a failed save, a creature takes 27 (6d8) psychic damage and has the Frightened condition until the end of its next turn. On a successful save, it takes half as much damage only.
  - name: Implant Eye (1/Day)
    desc: The Eye Collector targets one Incapacitated, Grappled, or willing Humanoid within 5 feet. The target must succeed on a DC 17 Constitution saving throw or become permanently Marked. A permanently Marked creature can't willingly attack the Eye Collector and occasionally sees through its eyes in dreams.
bonus_actions:
  - name: Crawl Through Flesh
    desc: The Eye Collector moves up to half its Speed without provoking Opportunity Attacks. During this movement, its body twists unnaturally as eyes and limbs shift beneath its skin.
reactions:
  - name: I've Seen This Before (2/Day)
    desc: When the Eye Collector is hit by an attack it has been hit by before, it gains a +4 bonus to AC against that attack, potentially causing it to miss.
legendary_actions:
  - name: Watch For Openings
    desc: The Eye Collector moves up to its Speed without provoking Opportunity Attacks.
  - name: Shift the Mark
    desc: The Eye Collector moves one Mark from a creature it can see to another creature within 60 feet.
  - name: Learned Weakness
    desc: The Eye Collector exploits an observed weakness. One creature the Eye Collector can see must succeed on a DC 17 Intelligence saving throw or have vulnerability to the next damage it takes before the end of the Eye Collector's next turn.
action_uses:
  - name: Implant Eye
    max: 1
    used: 0
  - name: I've Seen This Before
    max: 2
    used: 0
# --- OPTIONAL HOMEBREW (the original stat block has no Legendary Resistance). Uncomment to use. ---
# legendary_resistance:
#   - name: Cauldron Souls
#     max: 3
#     used: 0
atlas-template: monster-sheet-dnd-m04ggb
cssclasses:
  - dnd
  - monster
  - threat-boss
  - aberration
creature_type: Aberration
passive_stealth: 18
passive_insight: 18
---

> Stat block above is the Dungeon's Loot Eye Collector exactly as printed (CR 11). Everything homebrew lives in the sections below and is labelled **(homebrew)**.
> Related: [[Mother Laveeda]] · [[Laticia - The Raven Shepherd]] · [[Mother of Viktal]] · [[The Three Witches of Ash]]

> [!info] How this note is laid out
> **Part One** is how to play her as an NPC across the whole campaign, including the master *Floor Drops* ladder that controls what the players think they know. **Part Two** is the Hearth fight, in phases, with dread beats.
> **Campaign secret:** the players must not learn that Lorinda, the Goddess, Laveeda and Laticia are connected until very late. Hints only. If they connect it early, never confirm.

# PART ONE: LORINDA AS AN NPC

## Who She Is

This is the one under all the others. Mother Lorinda is not a goddess, not a witch and not three sisters. She is a **collector** who wears her sisters like coats, because coats are warm and she has always been cold. The sisters and [[Mother of Viktal|the Goddess]] each have a personality of their own. This note is only about Lorinda.

She is not cruel the way a villain is cruel. She is cruel the way a loving person is cruel when love has curdled into **keeping**. Everything she takes, she takes to *hold*. Eyes, voices, names, sisters, children. She cannot understand why anyone would want to be let go.

- **Her law:** nothing that is loved is ever allowed to leave.
- **Her tell:** she looks at things for a long time. Not at the person. At the *eyes* of the person.
- **Her habit:** she calls herself "Mother", says "love", never raises her voice, and hums a lullaby slightly flat. These are **hers**. Her sisters and the Goddess only ever say them when her will overrides theirs.
- **What she never does:** hurry, threaten, or ask twice. She waits.

## The Truth (DM only)

> [!warning] Spoilers for the whole arc
> Read this once, then keep it in your head, not on the table.

- **The coven.** Three sisters, Lorinda, Laveeda and Laticia, once shared a single eye (like the Graeae). It was the only way the three of them could see. Lorinda, the eldest, loved the other two more than anything.
- **The fear.** When Laveeda wanted to leave to chase her own life, and Laticia wanted to rest and die, Lorinda could not bear it. She made a bargain (Infernal, written, binding: see [[The Three Witches of Ash]]) to keep them forever.
- **The cauldron.** The sisters were not killed. They were **simmered**: their souls, their wants, their voices, kept warm in the cauldron.
- **The Collector.** The bargain made Lorinda what she is: a thing that keeps, and a thing that *sees*. Every eye she takes is another way to watch the people she loves.
- **The masks.** Lorinda speaks with her sisters' mouths because she misses them, and because the world is easier to handle with three faces. [[Mother of Viktal|The Goddess]] is her *own* public face, a performance with a statblock and a personality of its own. [[Mother Laveeda|Laveeda]] and [[Laticia - The Raven Shepherd|Laticia]] are her sisters' faces, worn like gloves, and *their* personalities are in front.
- **The Gurgyl.** Her seat of power is the walking fortress [[The Gurgyl]]: a nest of thorns, wicker and giants' bones on three skeletal dragon legs. The Old Cauldron is its engine, and her sisters' souls are the fuel. She has been blind for a long time. Every eye she collects is borrowed sight.
- **Why the sisters are not simply her puppets.** They are still *in there*. Laveeda still resents the leash. Laticia still wants to stop. Each of them leaks through the mask when something pushes the right way, and Lorinda leaks through them when they pull.
- **Why fire.** The oath is written on thread, feather and eye, and all three burn. Lorinda cannot stand fire for a reason she never says aloud: it is the only thing that could end the arrangement.

## How She Looks Like a God

To the people of Tepest she is **the Blind Mother**: a woman who has never opened her eyes and sees everything. Nobody can describe her face. Everyone remembers being looked at. Long before the party meets her, her gifts have already arrived in their lives.

| Trait | What people see | What is actually happening |
|---|---|---|
| **Shared Vision / Marks** | She knows where a lost child is, or what you saw last night. "The Mother sees." | Every Marked person is a window. She sees what they see. |
| **Implant Eye** | A blind man opens glass eyes and weeps. "A miracle." | He can no longer willingly attack her, and sees through her eyes in dreams. |
| **Many-Eyed Horror** | Nobody can ambush her, lie to her, or hold a private talk. | She is always already looking. |
| **Adaptive Sight** | A thief who tried once to rob her shrine never tries again. A second visitor finds the door already open. | She remembers every trick and adjusts. |
| **Truesight (60 ft.)** | Disguises, illusions and lies fall away in front of her. | She sees what is under, and says so kindly. |
| **Telepathy (120 ft.)** | She hears every prayer whispered in Tepest. | She answers some. She keeps the rest. |
| **Crawl Through Flesh** | She is somewhere in the crowd, and nobody saw which one. | Her body shifts, and eyes move beneath the skin. |
| **Learned Weakness** | She says what frightens you, tenderly, and you flinch. | She is not guessing. |

**Presence checklist (use at least three per scene):**

- The room goes quiet, with no cause anyone can name.
- No open flame is lit anywhere near her. Nobody remembers why.
- She answers before the question is finished.
- The party cannot lie, and does not remember trying.
- She turns her face exactly to whoever is speaking, with her eyes closed.
- Birds stop singing.

## How She Acts

- **Entrances.** She is already seated, hands folded, eyes closed, in a place the party has been walking toward for hours.
- **Stillness.** She does not fidget. She does not hurry. She waits a full breath after each sentence.
- **Attention.** She looks at the **eyes**, not the face. She says "Let Mother see."
- **Touch.** She does not ask permission. She touches a cheek or a brow, lightly, and the person does not step back.
- **Questions.** She asks questions she already knows the answers to. She never asks twice.
- **Gifts.** She gives freely and never mentions a price.

| If the party... | She... |
|---|---|
| **Is polite** | Is gentle. Notes what they were polite about. |
| **Lies** | Waits. "_Would you like to try that again, love?_" |
| **Is rude** | Is patient. "_You're tired. Mother can see it._" |
| **Is violent** | Does not move. Something else does. |
| **Names a sister** | The voice splits into three. "_Don't say her name in this house._" |
| **Brings a flame** | Her voice goes flat. "_Not that, love. Please._" |

## What She Wants

| Want | What it looks like in the world |
|---|---|
| **To keep** | Every child, every sister, every secret. She does not kill what she can keep. |
| **To see** | Eyes, glass eyes, "blessed lenses", Marks. If someone has been looked at by her, she can look back through them. |
| **To be needed** | Debt, gratitude, dependence. She *rescues* people into obligation. |
| **To not be alone** | The deepest want. Everything else serves it. |
| **To be seen as she is** | Rare, and almost never said. In her quietest moments she wants one person to look at her true face and *not look away*. |

**What she will trade:** time, comfort, answers, a safe place to sleep, the name of a lost person.
**What she will never give:** a sister. A child. A Marked creature back.
**What she cannot do:** lie well. She has **no Deception, no Persuasion** and a Charisma of 16. She does not need them. Everything she says is true *from where she stands*, and the horror is that it usually sounds like love.

## Voice

Flat, soft, patient. When she speaks as the Eye Collector, her voice comes from **more than one throat at once**, slightly out of sync, as if Laveeda and Laticia were saying it with her a half-second later.

- Never hurried. Never loud.
- Asks questions she already knows the answer to.
- Talks about what she *has* rather than what she *wants*.
- When she is most dangerous she is gentlest.
- Her lullaby is a note flat. The Goddess's hymn is in tune. That is how a player can tell them apart, if they ever notice.

> [!lore] "_There you are. Mother's been looking for you. Come closer, love. Let Mother see._"

**Things she says (pick by mood):**

| Mood | Lines |
|---|---|
| **Watching** | "_You're so tired. Mother can see it in your eyes._" · "_Mother counted. You're all here._" |
| **Gently ominous** | "_Everything is where it should be._" · "_Mother keeps what she loves._" |
| **Hurt** | "_Why would you want to leave? Mother gave you everything._" |
| **Cornered** | "_They stayed. Mother made sure they stayed._" · "_You're making Mother do this._" |
| **Winning** | "_Good. Very good. Now hold still._" |
| **Losing** | "_Mother has seen this before._" · "_Oh, love. Mother learns._" |
| **When a sister is named** | (three voices) "_Don't say her name in this house._" |

**One whisper per round (pick):**

- "_Mother can hear your heartbeat in every one of them._"
- "_Look at me. No, love. At me._"
- "_Shh. Mother is only counting._"
- "_Your friend just blinked. Mother saw it three ways._"
- "_There's a place for everyone. Even you._"
- "_You'll thank Mother when you can't remember being afraid._"

**Personal whispers (once each; these are drafts, so edit to fit canon):**

- **Jin:** "_Edmond and Eric say your name in their sleep. Mother kept the sound._"
- **Atilla:** "_Lysera forgave you. Mother kept the look on her face. Would you like to see it?_"
- **The Reformed Thief:** "_Magnificus's ledger is in good hands. Mother read it through three pairs of eyes._"
- **The Wizard:** "_Tara looks at you so kindly. Mother helped her see._"
- **The Druid:** "_The trees have eyes too, love. Mother has counted them all._"

## What She Thinks (DM only)

- "_Hold still. Mother is only looking._"
- "_So many. All mine._"
- "_Not that. Never that._"
- "_They'll thank me when they can't remember being afraid._"
- "_I can hear them breathing in every room._"
- "_Someone look at my face and don't look away._"

## Trinkets and Calling Cards

| Item | Where it turns up | What it does or hints |
|---|---|---|
| **A glass eye** | A blind person's gift. | Follows the party. Warm. |
| **A blessed lens** | A shop window, a friend's gift. | Sees too well. Lorinda sees through it. |
| **A jar of eyes** | A shrine, a cellar. | Fourteen, always. Never fifteen. |
| **A ribbon with an eye sewn on** | A child's hair. | The child hums the lullaby, a note flat. |
| **A hand mirror** | An inn room. | Shows too many eyes on a PC. |
| **A music box** | A nursery. | Plays a lullaby a note flat, then stops. |
| **A child's drawing** | A wall, a floor. | A woman with many eyes, and one big one. |
| **A candle snuffer** | Left on a hearth. | Every flame the party lights goes out. |

## How She Watches the World

She does not need to be in the room. She is **always** in the room.

| Method | Whose eyes | What the party might notice |
|---|---|---|
| **Marked creatures** | The Eye Collector (*Shared Vision*, *Marked for Collection*) | Faint, wet-looking eyes on someone's skin in a mirror. Dreams of a cauldron and a hum. |
| **Mother's Minders** | Lorinda (canon) | She sees through their empty left eye sockets as through hag eyes. She can teleport next to any Minder, **crawling out of the socket**. | A goat-masked Minder who goes still and stares at a spot behind you. |
| **Ravens** | [[Laticia - The Raven Shepherd\|Laticia]] (telepathy 120 ft. with her ravens) | A raven that is always on the roof opposite. A feather left on a pillow. Ravens that go silent when she's named. |
| **Red threads** | [[Mother Laveeda\|Laveeda]] (Threads of Fate) | A thread between two companions that nobody tied. It hums. |
| **The Goddess's blessings** | [[Mother of Viktal\|The Goddess]] (Gifts and Debts) | Someone who was healed and now dreams of a warm hand. A debt nobody remembers making. |
| **Glass eyes and lenses** | Lorinda herself | Gifts to the blind that "see too well". A shopkeeper's new glass eye following the party. |
| **The cauldron** | All three | Reflection on its surface that shows the party, from above. |
| **Scarecrows** | Laticia (*False Appearance*) | One in every field, facing a slightly different direction each morning. |

**Ways the players can notice:**
- A Marked PC sees extra eyes on their skin in any reflective surface.
- *Detect Magic* shows a faint divination aura on gifts she handed out.
- *Truesight* shows extra, open eyes on a "gift" or a "blessing".
- *Detect Evil and Good* pings **aberration** and **fey** in the same body.
- Animals avoid her. Birds stop singing when she is near.

## Meeting Her Before the Hearth (Traits, Ladder, Parley, Gifts)

She is the endgame boss, which means she should be felt for the whole campaign and *spoken to* at least once before the fight. Her stat block is a toolbox for scenes as much as for combat.

### Trait to scene (use the stat block as a prop)

| Trait | Out-of-combat use |
|---|---|
| **Many-Eyed Horror** | Nobody can ambush her, and nobody can sneak a conversation. Players who try to talk about her in private find the room is already listening. NPCs near her go silent when she looks at them. |
| **Adaptive Sight** | She remembers. Any trick the party used on [[Mother Laveeda]], the Goddess, or a Minder comes back as a polite remark: "_You like fire, love. Mother noticed._" |
| **Shared Vision** | She knows what a Marked PC has seen. She can quote something only that player's character saw, once, to prove it. Don't explain. |
| **Marked for Collection** | The Mark is a status that **creeps in before it matters**. A PC gets a warm, tickling sensation after a "kindness" (a lens, a sip, a blessing). Mirrors show extra eyes. At the finale, it starts for real. |
| **Implant Eye** | The permanent version is a story choice, not just a mechanic. Offer it to a dying, willing or grieving PC or NPC as a *rescue*. It costs nothing at first. They can no longer willingly attack her. |
| **I've Seen This Before** | Repetition is her tell. Say the same line twice in different rooms. Players notice she says it *first*. |
| **Crawl Through Flesh** | Her canon arrival. She crawls out of a Minder's empty eye socket, under the goat mask. Use it for her first on-screen appearance. Also body horror in a crowd. She is somewhere among the kept at the Ring, and the party cannot say which one is she. Use once, in a quiet scene. |
| **Learned Weakness** | She names a PC's weakness gently, in conversation, like a kindness. "_You carry that left shoulder like it's someone else's, love._" |

### Foreshadowing ladder (by campaign beat)

1. **Early:** glass eyes, a lens given to a blind shopkeeper, birds that stop singing.
2. **Mid:** red threads, ravens, the Goddess's gifts that come with debts. Players should begin to suspect the Minders.
3. **Late-mid:** Marked dreams. A PC wakes with the sound of a hum in their ears.
4. **Pre-finale:** the sisters fall one by one. She says nothing, then says one thing: "_One of mine is missing._"
5. **Finale:** the Hearth.

### Parley scene (Phase 1 is the best talk in the campaign)

She sits, folded hands, by the cold cauldron, in the Goddess's face. She answers truthfully. She cannot lie, so the horror is how reasonable it sounds.

| The party asks | She says | Why it hurts |
|---|---|---|
| "Where are the children?" | "_Safe. Warm. Mother kept them._" | It is true. They are not coming back. |
| "Why do you take eyes?" | "_So nothing I love ever looks away._" | A confession. |
| "Are you the Goddess?" | "_Mother wears many faces, love. Which one did you want?_" | Reveals the masks. |
| "What happened to your sisters?" | "_They stayed. Mother made sure they stayed._" | Her definition of love. |
| "What do you want from us?" | "_To keep you. All of you. Just as you are._" | She means it. |
| "Can we leave?" | "_Of course. Mother never kept anyone who wanted to go._" | A lie she believes. She has no Deception. |

**Insight (DC 19):** she is lonely. **Insight (DC 22):** she is afraid of the fire pit in the corner.

### Gifts she can hand out (to seed Marks)

| Gift | What it does | The catch |
|---|---|---|
| **A blessed lens** | A PC with poor sight sees perfectly. | Lorinda sees what they see. |
| **A glass eye** | A blind NPC gets sight. | It follows the party. |
| **A warm blanket** | A cold night is easy. | The sleeper dreams of a cauldron. |
| **A sweet** | Calms a crying child. | The child hums the lullaby, slightly flat. |
| **A true answer** | A lost person's name or fate. | The answer costs a memory. |
| **A safe room** | An inn that never has a draft. | The door cannot be opened from the inside until morning. |

### Keeping the Minder misdirection (campaign aim)

The party should think the Minders are the villains, and Mother Lorinda is merely a far-off, kind presence. Use the Goddess for that. Lorinda herself should stay in the background until the Hearth: glass eyes, dreams, and a warm hand on a shoulder nobody saw.

## Horror Toolkit (how Lorinda scares people)

| Technique | How Lorinda does it |
|---|---|
| **Know very little** | She is a rumour. The Blind Mother of Tepest. No two accounts of her match. Those who meet her remember the feeling of being looked at, not her face. She is **defined by absence**: where watching happens, where flames do not burn. **Information budget per scene: one true fact, one misleading fact, one mystery.** |
| **Never closure** | Every answer is true and none is satisfying. She answers the question, then asks one back that proves they said too much. She never confirms she is the villain. |
| **They think they know, then it vanishes** | See *The Floor Drops*. Every time the party solves a layer, a deeper layer opens. |
| **Hurt loved ones** | (1) A loved one is Marked softly and sees through her eyes in dreams. (2) A loved one is healed, cured of blindness, returned "improved". (3) The loved one looks at the PC and does not blink. (4) The loved one can no longer willingly raise a hand against her, and is grateful. |
| **Hurt towns** | Every window has an eye, and every door. The town sees itself. Nobody leaves. The children in the Ring are quiet and kept. People forget they ever wanted to go. |
| **Humiliate (the characters, not the players)** | She pities them. She reads their worst moment back to them gently, in front of NPCs. Learned Weakness is delivered as a kindness. She never mocks. Her patience is what humiliates. Let the party win one beat back: a Mark successfully removed. |
| **Godhood** | The room is quiet. No flame. The party cannot lie. She answers before they ask. She does not look at them. She looks at what is behind their eyes. |

## The Floor Drops (the master false-understanding ladder)

This is the spine of the campaign. At each stage the players should feel certain, and then lose the floor. Give them the satisfaction first, then pull it.

| Stage | What the players believe | What you give them | What pulls it away |
|---|---|---|---|
| **1** | The Mother Minders are the villains. | Minder cruelty. A captured Minder confesses. | The Minder says "_Mother told us_", and cannot say which Mother. |
| **2** | [[Mother of Viktal]] is the villain. | Debts. A slipup. A Minder scapegoat. | She weeps, the town defends her, a Minder disappears, and the case "closes". |
| **3** | A coven of hags, led by the Goddess. | [[Mother Laveeda]] and [[Laticia - The Raven Shepherd]]. | Laveeda is on a leash. Laticia says "Mother" in a voice that is not hers. They are afraid of someone. |
| **4** | The blind woman in Tepest is the BBEG. | The Hearth. | She wears the Goddess's face. The sisters are her coats. |
| **5** | Killing her ends it. | Fire. | Three women stand in the ash, and the bargain is still written. |

## Kinship Hints (the master list)

These are the tiny, deniable hints that connect all four Mothers. Give **one per arc**, spread across the campaign.

| Order | Hint | Which Mother carries it |
|---|---|---|
| 1 | The red thread on the Goddess's altar matches Laveeda's. | Goddess, Laveeda |
| 2 | Ravens go quiet when "Lorinda" is said. | Laticia |
| 3 | A lullaby, in tune in the chapel, flat from the Matchmaker, under the wind from the Keeper. | All |
| 4 | Laveeda swerves around "Mother". | Laveeda |
| 5 | Laticia mouths "Laveeda" at a funeral before the party has heard it. | Laticia |
| 6 | A glass eye in Laveeda's pocket. | Laveeda |
| 7 | Every Mother's hands are cold. | All |
| 8 | None of them will sit near an open flame. | All |
| 9 | The Goddess says "_love_" once. | Goddess |
| 10 | A Marked PC sees the Goddess's eyes in a mirror. | Goddess, Lorinda |

**Rule:** if the players connect the Mothers aloud, say nothing. Let an NPC deny it with total conviction, and let the denial be slightly too warm.

# PART TWO: LORINDA IN COMBAT

She does not fight blind, she does not hurry, and she does not shout. Run the Hearth in three phases. Each phase has **dread beats**: pick two per phase.

## Where You Meet Her: The Mother's Hearth

The Old Cauldron chamber at the heart of [[The Gurgyl]], cold and round. (In [[Act IV - The Thread|Path B]] you can bring a version of it to Viktal.) **No open flame has burned here for a very long time.**

| Zone | What's there | Use |
|---|---|---|
| **The Ring** | A circle of low beds / stools, where the "kept" sit. Lullaby humming from here. | Social scene. NPCs to protect. Cover that she will not attack through. |
| **The Cauldron** | Huge, black, banked with grey ash and **cold coals**. Faint steam. Three faces in the surface if anyone looks. | The sisters' souls. The only source of fire in the room. |
| **The Eye Wall** | Shelves of glass eyes, jars of real ones, a thousand points of light. They all turn to track the party. | Shared Vision flavour. Marks. A place to hide. |
| **The Roost** | Rafters thick with ravens. | Laticia's reach. Raven telepathy. |
| **The Loom** | A tall frame strung with red thread from floor to ceiling. | Laveeda's reach. Threads. |

> [!lore] "_There is no fire in this house, love. Fire is for people who would rather forget._"

**Fire sources in the room (for the finale, and foreshadow them early):** the banked cauldron coals, lamp oil in cold lanterns, a candle one of the kept is hiding, the tinderbox in a child's pocket, anything the party brought. She will politely ask for any open flame to be put out. She will ask more than once.

## Everything Mother Has Seen

She does not fight blind. The masks that fought the party before this feed her.

**After [[Mother Laveeda]] and [[Laticia - The Raven Shepherd]] are done, fill in this dossier (homebrew pre-load):**

| Field | Fill in | How it is used |
|---|---|---|
| **Damage types used most** | e.g. fire, radiant | Pre-record up to **2** types for *Adaptive Sight*. First hit of each is already reduced by 5. |
| **Signature attacks** | e.g. Sneak Attack, a named spell | *I've Seen This Before* (2/day) can trigger on any attack a PC used against a mask earlier. |
| **Fear used** | e.g. the Druid's trees | *Learned Weakness* flavour: she names it. |
| **Who she wants Marked** | the three PCs she has the most hooks on | *Marked for Collection* targets. |

> Laveeda ended with *"There. Now Mother knows how you work."* This section is the payoff for that line.

## At the Table

| When | What she does |
|---|---|
| **Before combat** | Talk. If the party is Marked, **Marked for Collection** happens at the start of combat, not before. Describe the Marks as warm and tickling. |
| **Initiative** | **Many-Eyed Horror:** advantage on initiative, cannot be Surprised. |
| **Her turn** | **Multiattack** (3 attacks). **Grasping Tendril** (reach 15 ft., grapples) on the squishiest or whoever is hanging back, then **Eye Scalpel** (12 slashing + 9 psychic) on the grappled target. Bonus action: **Crawl Through Flesh** (half Speed, no opportunity attacks). |
| **Shared Vision (5-6)** | Only creatures within **15 ft. of a Marked creature** are targeted. Mark the three PCs who like to stand together, then punish bunching. |
| **Reaction** | **I've Seen This Before** (+4 AC against an attack that has hit her before), 2/day. |
| **End of another creature's turn** | **3 legendary actions:** **Watch for Openings** (full move, no opportunity attacks: hit-and-run), **Shift the Mark** (move a Mark up to 60 ft. onto the PC she wants hit by Shared Vision next), **Learned Weakness** (DC 17 Int save or vulnerability to the next damage). One option per turn, only at the end of another creature's turn. |
| **When a creature dies within 15 ft. of a Marked creature** | Choose: heal 15, teleport 30 ft., or recharge Shared Vision. (NPCs count. Children count. She will not hurt a child, but she will *use* a death.) |

**Best combo:** Learned Weakness on one PC at the end of the previous PC's turn, then Grasping Tendril to pull them in and Eye Scalpel for a vulnerable 21-point hit.

**If the fight is too easy:** have the dossier pre-load Adaptive Sight for two damage types, and let her Shift the Mark away from anyone who removes one.
**If the fight is too hard:** cut her HP to ~170 and drop to 2 legendary actions. (Built for 4-5 PCs at levels 9-10. For lower levels, the Marks and Shared Vision are the most dangerous parts: remove one Mark.)

### Phase 1: Mother Sits (before combat)

She is in a chair by the cold cauldron, **sitting**, with her hands folded. She is in the Goddess's face. Show the party the Ring, the kept, the glass eyes. Let them ask what they will. She answers truthfully (see *Parley scene*).

**Phase 1 ends** when someone raises a weapon, puts a flame near the hearth, names a sister, or touches the cauldron.

**Dread beats (pick two):**
- **Truth that closes nothing.** She answers every question truthfully. The party leaves the conversation knowing less.
- **Reading them back.** She recites each PC's worst moment from the campaign, gently, in front of the Ring. "_You did so well, love._"
- **A voice from the Ring.** A child in the Ring speaks in a PC's loved one's voice and says the PC's name flatly.
- **How Laveeda died.** She describes it calmly, step by step, as if she watched. She did.

### Phase 2: The Eyes Open

The mask comes off, **not like a veil, like a lid**. The Mark eyes open on three PCs. Roll initiative.

- Use Tendril + Scalpel early.
- Spend legendary actions on Shift the Mark and Learned Weakness.
- Don't announce her pool. Let them realise *"she keeps getting better."*

**Dread beats (pick two):**
- **Humiliation.** Grasping Tendril pulls the proudest PC to her face. She straightens their collar and names what they are afraid of, in front of everyone.
- **They knew nothing.** Mid-fight she reveals she has known each of them for months. A detail only they could know.
- **Closure denied.** She answers any "why" with something true that makes it worse.
- **The Mark.** A PC sees an eye open on their own arm, mid-round, and it blinks.

### Phase 3: Bloodied (105 HP or fewer)

The sisters leak through. Pick **one** each round (homebrew, flavour only, no numbers change):

| Sister | What it looks like |
|---|---|
| **Laveeda** | Red thread bursts from her hair and ties two PCs together for a round. A sharp, bitter laugh in the middle of her calm. Describe, don't add damage. Favour Tendril. |
| **Laticia** | A raven's cry comes from her throat. Her stare slides to a corpse or a fallen PC. A sentence she does not finish. Favour Shared Vision when a creature has just died. |
| **The Goddess** | She smiles. Her voice goes gentle and in tune for one line. Favour Implant Eye on an Incapacitated or Grappled PC. |

**Dread beats (pick two):**
- **The sisters plead.** Laveeda's voice cuts through, bitter. Laticia's says the name of a PC's dead. The Goddess's voice goes gentle and in tune for one line. The party hears all three at once.
- **Using a death.** A creature dies within 15 ft. of a Marked PC and she heals, calmly, without looking at the body.
- **The party's mercy.** If they spared an eye or freed a child earlier, she names it. If they were cruel, she names that.
- **Not a boss death.** When she is close to dying, she does not flee. She Marks one more PC for life.

### Homebrew: Cauldron Souls (optional)

Three souls keep her going. Uncomment the legendary resistance block above.

- Spending one: the cauldron *screams*, steam forms a face, Lorinda shrugs it off.
- **Earlier victories matter:** if the party beat [[Mother Laveeda]], she has **1 fewer** Cauldron Soul. If they beat [[Laticia - The Raven Shepherd]], **1 fewer**. (Their souls are frayed.) If they did both, she has **1**.
- The players see the cost: a face in the steam is **screaming** each time. That should hurt to watch.

### Homebrew: Name a Sister (optional)

An action: a creature **speaks one sister's true name** and says something true about her. DC 17 Wisdom (Insight) or Charisma (Persuasion). On a success the named sister speaks through Lorinda for a moment, in her own voice, and Lorinda **loses her next legendary action** until the end of her next turn. Use sparingly. Each name works once.

## The Cold Hearth (how she can actually die)

She is bound by the oath, and the oath is written on things that burn.

> [!warning] Homebrew rule (recommended)
> **Mother Keeps.** While the cauldron is banked and cold, if Lorinda would be reduced to 0 HP by damage that is **not fire damage**, she is reduced to **1 HP** instead. The cauldron hisses; a sister's face screams in the steam.
>
> **Fire ends it.** If fire damage reduces her to 0 HP, she dies. See *The Ending*.

- Adaptive Sight still applies: after the first fire hit, later fire hits are reduced by 5. A party that spams Fire Bolt hurts itself. Reward a party that *varies the fire* (oil, lantern, cauldron coals, spells, a torch).
- She **never** stands near the fire sources. She moves away, politely.
- She cannot hide the fear. At the first sight of flame, her voice goes flat for one line: "_Not that, love. Please._"

## Weaknesses

| Weakness | Why |
|---|---|
| **Fire** | Story weakness. Her oath is made of thread, feather and eye. (Rule above.) |
| **Strength and Charisma saves** | She has **no proficiency** in either (STR +2, CHA +3). Banishment-style effects and shoves land. |
| **Adaptive Sight punishes repetition** | Same damage type again and again: -5. Vary it. |
| **Marks can be removed** | DC 17 Wisdom (Medicine) or Intelligence (Arcana), as an action. Each removal costs her one of her three eyes. |
| **Her kit demands that her enemies cluster** | Shared Vision needs targets near a Marked creature. Spread out. |
| **No Deception, no Persuasion** | Pressure her with truth. She cannot talk her way around a straight question. |
| **The sisters** | They are still in there. Name them. Free them. |
| **Not unlimited** | She has no healing apart from the Mark benefit. Don't let the party stand near a dying NPC. |

## What They Will Think They Know

| They will conclude | Reward it | What stays unexplained |
|---|---|---|
| Marked creatures are her eyes. | Removing a Mark or stepping out of Shared Vision range actually works. | She always seems to know who removed it. |
| She's afraid of fire. | She is. | She never says why. |
| She can't lie. | Zone of Truth and Insight confirm it. | She tells the truth in ways that still ruin them. |
| The sisters are her weakness. | Naming them works. | She loves them more than the party ever will. |
| She is calmest when she is losing. | She is. | She is calm when winning, too. |

## The Ending

When fire takes her below 0, she does not burn the way a monster burns. Her coats come off.

> [!lore] "_The eyes close one by one, not all at once. Each one looks at you as it does. There are so many. The last is the biggest, and it looks, not at you, but past you, at the cold cauldron, as if it were a door. The thread goes slack. The feathers curl. The hum stops. Then three women stand in the ash where one body fell._"

Go to [[The Three Witches of Ash]].

**Leave one loop open (pick one):**
- **The fifteenth eye.** One more eye, not from any pool, in the ash, still looking.
- **The warm thread.** One PC finds a red thread tied around their finger. It tugs once.
- **The blind woman.** In Tepest, a blind woman lifts her face to the south and is, for the first time in years, smiling.

**Closure denied (pick at least two):** the fifteenth eye, a PC who can no longer willingly raise a hand against her, a woman in Tepest who is smiling, the bargain still written in the ash, the three women who do not thank the party, the question the party asked and never got answered.

## Atmosphere

- Light the room with candles only, **cold-white or electric**, never warm, until the fire. Then change the light to warm and keep it.
- Play a soft lullaby while the party enters, slightly flat. Cut it when she stops being gentle.
- Describe the Eye Wall turning to follow each PC.
- Describe one small wrong detail per round: the children mouthing words in unison, a raven that blinks sideways, a reflection with too many eyes.

## Campaign Chain

- **Where she lives in the campaign:** felt from [[Act I - The Welcome]] (Minders, glass eyes), spoken to in [[Act III - The Eyes]] (the Gurgyl heist), fought in [[Act IV - The Thread]].
- **Two ways to fight her** (your canon): at the Gurgyl with Lair traits, or at Viktal before the sacrifice with 3 Mother's Minders at her side. Run sheets are in [[Act IV - The Thread]].
- **Cauldron Souls (homebrew):** start at 3. Each puppet the party beats (Laveeda, Laticia) frays one. The **Holy Elixir** ([[Side Quests]]) sets them to 0 and cuts her coven spells and her power to wear her sisters. Record in [[Campaign State]].
- **Her child:** [[Laoirse and Goristro]] protect her. If the sisters are freed, they kill Goristro and she kills them in return ([[The Freed Sisters]]).
- **The master ladder** of what the players believe is in [[Reveal Ladder]].
