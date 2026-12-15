---
statblock: true
name: The Mother of Viktal (The Goddess)
size: Medium
type: fey
alignment: Lawful Evil
ac: 17
ac_class: radiant raiment
hp: 136
hit_dice: 16d8 + 64
speed: 30
stats:
  - 10
  - 12
  - 18
  - 16
  - 20
  - 20
saves:
  - Con: 8
  - Wis: 9
  - Cha: 9
skills: Insight +9, Perception +9, Persuasion +9, Religion +7
damage_resistances: psychic; radiant
condition_immunities: charmed, frightened
senses: darkvision 120 ft., passive Perception 19
languages: Common, Sylvan, telepathy 60 ft. (Minders and Indebted creatures only)
cr: "9"
initiative: 1
passive_perception: 19
passive_stealth: 11
passive_insight: 19
traits:
  - name: Mother's Protection
    desc: |-
      When a creature targets the Goddess with an attack or a harmful spell, it must first succeed on a DC 17 Wisdom saving throw. On a failed save, it must choose a new target or lose the attack or spell, and it feels a wave of shame it can't explain.

      This protection ends for every creature the first time the Goddess makes an attack roll or forces a creature to make a saving throw. Once it has ended, it does not return.
  - name: Gifts and Debts
    desc: |-
      A creature that receives a Gift from the Goddess (see Bestow Gift) becomes Indebted until it finishes a long rest after repaying the debt, or until the Goddess dies. A creature repays by freely giving something of true value: a tithe of at least 100 gp, a precious memory or a promise the DM approves.

      While Indebted, a creature has disadvantage on attack rolls against the Goddess and on saving throws against her spells and effects. An Indebted creature can sense the Goddess's presence within 1 mile and hears her voice in dreams.
  - name: Hallowed Hearth
    desc: A warm, soft light fills a 30-foot emanation around the Goddess. Creatures in the emanation that are not hostile to her have advantage on saving throws against being frightened.
  - name: Voice of the Hearth
    desc: The Goddess can communicate telepathically with any Mother Minder or Indebted creature within 60 feet. She can't read their thoughts, but she can always hear what they say aloud.
  - name: Legendary Resistance (3/Day, From Prayer)
    desc: If the Goddess fails a saving throw, she can choose to succeed instead. When she does, a prayer rises from the faithful within 120 feet, whether or not any worshiper is present.
actions:
  - name: Multiattack
    desc: The Goddess makes two Hand of Mercy attacks.
  - name: Hand of Mercy
    desc: "Melee Spell Attack: +9 to hit, reach 10 ft., one target. Hit: 14 (2d8 + 5) radiant damage. If the target is Indebted, it also takes 5 (1d10) psychic damage."
  - name: Gentle Correction (Recharge 5-6)
    desc: |-
      The Goddess speaks one soft word. Each creature of her choice in a 30-foot cone must make a DC 17 Wisdom saving throw. On a failed save, a creature takes 22 (5d8) psychic damage, is knocked Prone, and its speed is 0 until the end of its next turn, as if kneeling. On a successful save, it takes half as much damage only.
  - name: Collect the Tithe
    desc: |-
      One Indebted creature the Goddess can see within 60 feet must make a DC 17 Wisdom saving throw. On a failed save, it takes 13 (3d8) psychic damage and drops one object it is holding, which lands in the Goddess's hands or at her feet. On a successful save, it takes half as much damage only and keeps its object.
bonus_actions:
  - name: Bestow Gift
    desc: |-
      The Goddess chooses one creature she can see within 30 feet. The creature regains 9 (2d8) hit points (this can bring a creature at 0 hit points back to consciousness). A willing creature becomes Indebted. An unwilling creature must succeed on a DC 17 Charisma saving throw or also become Indebted.
reactions:
  - name: Receive Your Sacrifice
    desc: When the Goddess would take damage, she can choose one willing creature within 30 feet (a Mother Minder, for example). That creature takes the damage instead, and the Goddess takes none.
legendary_actions:
  - name: Walk in Peace
    desc: The Goddess moves up to 30 feet without provoking opportunity attacks.
  - name: Hush
    desc: One creature the Goddess can see within 30 feet must succeed on a DC 17 Constitution saving throw or be unable to speak or cast spells with verbal components until the end of its next turn.
  - name: Mercy (Costs 2 Actions)
    desc: The Goddess makes one Hand of Mercy attack.
legendary_resistance:
  - name: From Prayer
    max: 3
    used: 0
  - name: Legendary Actions
    max: 3
    used: 0
action_uses:
  - name: Gentle Correction
    max: 1
    used: 0
atlas-template: monster-sheet-dnd-m04ggb
cssclasses:
  - dnd
  - monster
  - threat-boss
  - fey
creature_type: Fey
type_tag: Goddess
---

> Stat block above is **homebrew** (CR 9), built for the Goddess as a public mask. It uses her own traits only. The other Mothers' traits appear in the note below as **slipups**, not as stat block features.
> Related: [[Mother Lorinda - The Eye Collector]] · [[Mother Laveeda]] · [[Laticia - The Raven Shepherd]] · [[The Three Witches of Ash]]

> [!info] How this note is laid out
> **Part One** is how to play her as an NPC: she is the face of the campaign, so most of your use of her is here. **Part Two** is the fight, in phases, with dread beats.
> **Campaign secret:** the players must not learn that the Goddess, Laveeda, Laticia and Lorinda are connected until very late. Her slipups are the hints. If they connect it early, never confirm.

# PART ONE: THE GODDESS AS AN NPC

## Who She Is

The Mother of Viktal is the one the town prays to. She is warm, radiant, patient and formal, the kind of presence that makes a room go quiet and a crying person feel looked after. She gives first. She thanks everyone. She never says no.

She is the **public face** of Lorinda, and she is a performance with a personality of its own: generous, ceremonial, a little distant, a little too good at remembering what you owe.

- **Her law:** nothing is free, and everything is a gift.
- **Her tell:** she asks "_May I?_" before she touches anyone, and says "_Thank you_" after she receives anything, even a coin, even a flinch.
- **Her habit:** she calls everyone "little one". She never says "no": she says "_Not yet._" She sings in tune, always. She speaks in blessings.
- **What she never does:** raise her voice, refuse a request, or lie. She does not need to lie. Everything she says is true from where she stands.

## The Truth (DM only)

> [!warning] Spoilers for the whole arc

- **She is a mask.** The Goddess is [[Mother Lorinda - The Eye Collector|Lorinda's]] public face. The Mother of Viktal is who the town sees; the Eye Collector is who is under it. The statblock above is the avatar. When it falls, the Collector is underneath.
- **The Minders.** The Mother Minders do the work. The Goddess does not appear to know what they do, and when it is raised, she is pained. That pain is real, in the way a person is pained by something they arranged and prefer not to see.
- **She is not merciful, she is generous.** Every gift creates a debt. Debts make people stay. That is the point.
- **Why the party should suspect the Minders first.** The Goddess hides behind her Minders. When something terrible is traced to the Mother, she weeps and says the Minders have been "_overzealous_". They are scapegoats, and they know it.
- **Her blessings are windows.** Anyone Indebted dreams of a warm hand, and through that hand, [[Mother Lorinda - The Eye Collector|Lorinda]] sees.

## How She Looks Like a God

She does not need to claim it. She is warm, she gives first, and everything she does works. The town says "_the Mother provides_" the way it says "_the sun rises_".

| Trait | What the town sees | What is actually happening |
|---|---|---|
| **Mother's Protection** | Nobody can bring themselves to be rude to her. A man who came to curse her kneels instead. | A wave of shame, as if caught in a lie by a parent. |
| **Gifts and Debts** | Healing, bread, a bed, a safe road. Everyone loves her. | Every gift is a debt. The town has forgotten borrowing, and she has not. |
| **Bestow Gift** | A dying child sits up. A blind woman sees a candle. | The child and the woman are Indebted. They dream of a warm hand. |
| **Hallowed Hearth** | Fear drops away in her presence. A crowd stops panicking. | She is calm because she is not afraid. They are calm because she is looking. |
| **Voice of the Hearth** | The Minders always know what she wants. | She does not give orders. She tells them what she would like. |
| **Legendary Resistance (From Prayer)** | A curse slides off. A crowd sings, and the thing that was wrong is fine. | The congregation is the shield. |
| **Receive Your Sacrifice** | When a stone is thrown at her, a Minder cries out and falls. She weeps. | She never asks. They do it freely. |
| **Collect the Tithe** | A thief's pocket is empty, and the stolen goods are on her altar. | Whoever owed her gave up something to her. |
| **Gentle Correction** | A rioter kneels, gasping, and the crowd goes quiet. | One soft word. |

**Presence checklist (use at least three per scene):**

- The crowd quietens before she speaks.
- She greets everyone by name, including strangers.
- She is warm, and the warmth reaches the back row.
- Nobody says a word against her, and several say too much in her favour.
- A candle flickers when she looks at it, and she smiles at it.
- Children go to her without being told.

## How She Acts

- **Entrances.** She is expected, always. A chair is waiting, a door is open, bread is warm. People say "_Mother is here_" a moment before she arrives.
- **Touch.** She asks "_May I?_" before touching, and says "_Thank you_" after. She waits for the answer, and the answer is always yes.
- **Giving.** She gives first, always, and thanks you for accepting.
- **No refusals.** She never says no. She says "_Not yet._"
- **Never rushed.** She sits with the dying for as long as it takes.
- **Her hymn.** She hums it softly while she works, perfectly in tune.

| If the party... | She... |
|---|---|
| **Is polite** | Is delighted. Offers a small gift. |
| **Is rude** | Is hurt, not angry. "_I only wanted to help._" |
| **Accuses her** | Weeps. Blames "overzealous" Minders. A Minder is gone by morning. |
| **Is violent** | The crowd gasps. A Minder steps between. She says "_Forgive them._" |
| **Refuses a gift** | "_Not yet._" The gift appears later anyway. |
| **Asks about the sisters** | A pause. "_I have no sisters, little one._" It is true from where she stands. |

## What She Wants

| Want | What it looks like here |
|---|---|
| **To be needed** | She heals, feeds and forgives. Every kindness has a ledger. |
| **To be thanked** | She waits for it. She is hurt if it does not come. |
| **To keep the town** | Tithes, sermons, festivals, everyone in the right pew. |
| **To be loved, not feared** | She cannot understand why anyone would be afraid of someone this kind. |
| **To not be alone** | The same want as the Eye Collector, in a gentler voice. |

**What she will trade:** healing, safe passage, food, shelter, answers, forgiveness. Always at a price she calls "_a small thing_".
**What she will never do:** refuse a plea, say a harsh word, or lay a hand on a child.

## Voice

Warm, formal, unhurried. A hymn leader's voice: clear, round, always in tune. She speaks in blessings and gentle instructions, and she never uses contractions when she is being ceremonial.

> [!lore] "_Be at peace, little one. You are among those who love you. May I?_"

**Things she says (pick by mood):**

| Mood | Lines |
|---|---|
| **Greeting** | "_Welcome, little one. You are expected._" · "_Sit. Be warm. Nothing is asked of you today._" |
| **Blessing** | "_May the hearth keep you. May you never go cold._" · "_Take this. It is a gift. There is no hurry._" |
| **Refusing (without saying no)** | "_Not yet._" · "_That will be possible. In time._" |
| **Gently ominous** | "_Everything given is remembered._" · "_You will not be forgotten, little one. I promise._" |
| **Hurt** | "_I only wanted to help. Was that wrong?_" |
| **Collecting** | "_Thank you. That is very kind. It was owed._" |
| **Dismissing** | "_Go in peace. Come back soon._" |

**One line per scene (pick):**

- "_There is always a place at the hearth._"
- "_Mother sees that you are tired. Rest._"
- "_The faithful are never alone._"
- "_I am not angry, little one. I only want you to be well._"
- "_Thank you for being so honest with me._"

**Personal blessings (once each; drafts, adjust to canon):**

- **Jin:** "_Your brothers are in my prayers, little one. Edmond and Eric. I say their names every night._"
- **Atilla:** "_Lysera is at peace. I can tell you where, if you wish. It would be a small thing._"
- **The Reformed Thief:** "_Magnificus was a good man. His debts are forgiven. Yours need not be._"
- **The Wizard:** "_Tara speaks of you so kindly. She is well cared for._"
- **The Druid:** "_The woods are old and kind. They do not need your worry. I will tend them._"

## What She Thinks (DM only)

- "_I only want them to stay._"
- "_Why is nobody grateful?_"
- "_Is that a flame? Keep it away from me._"
- "_Everything given is remembered._"
- "_They would be so much happier if they would let me look after them._"
- "_The others are loud. I am the one that is kind._"

## Trinkets and Calling Cards

| Item | Where it turns up | What it does or hints |
|---|---|---|
| **A warm loaf of bread** | A doorstep, an inn table. | Free. A debt begins. |
| **A small cloth bag of salt and thread** | A gift at a christening. | The thread is red. |
| **A hand-stitched blessing** | Pinned inside a coat. | Warm. Never comes loose. |
| **A hymn sheet** | A pew. | The tune is the lullaby, in tune. |
| **A tithe basket** | Chapel door. | Always full. Always lighter than it should be. |
| **A candle that will not go out** | A sickroom. | Burns until the debt is paid. |
| **A small bell** | A Minder's belt. | Rings when the Goddess is thinking about you. |
| **A handprint in flour** | A table. | A warm hand, nobody saw. |

## The Slipups

Mostly she is the Goddess. But the other Mothers live under her, and when something pushes the right way, a trait slips out. Slipups are **brief, unexplained and corrected**: the Goddess blinks, smiles, and says "_Forgive Mother. A long day._"

**Rule: at most one slipup per scene. Never explain. She always corrects herself, and the correction is the scary part.**

| Source | Trait that slips | Trigger | What the party sees |
|---|---|---|---|
| **[[Mother Laveeda]]** | Sharp tongue, mocking nickname, plucking a thread | A PC is sarcastic or evasive. A knot is mentioned. | "_Oh, aren't you clever, Lizard._" (a beat) "_Forgive me._" She tugs at her sleeve like a thread. |
| **[[Mother Laveeda]]** | Mimicry, half a beat late | A child cries. A PC speaks in a pitying tone. | She repeats the PC's last words in the PC's own voice. |
| **[[Laticia - The Raven Shepherd]]** | Stillness, mouthing names, an unfinished sentence | A funeral. A grave is mentioned. A raven lands. | She stops mid-blessing, mouths a name, and the sentence goes unfinished. |
| **[[Laticia - The Raven Shepherd]]** | Speaking of the dead in the present tense | A dead villager is named. | "_He is still settling._" (a beat) "_Was. He was._" |
| **[[Mother Lorinda - The Eye Collector]]** | "Love", eyes, a flat note | A PC looks away from her. A flame is near. | "_Look at me, love._" She stares at the eyes, not the face. Her hymn goes a note flat. |
| **[[Mother Lorinda - The Eye Collector]]** | Flinching from fire | A candle, torch or spark near her. | Her voice goes flat: "_Not that. Please._" Then the smile. |

**Escalation across sessions:**

1. A single flat note in the hymn.
2. "_Love_" instead of "_little one_".
3. A nickname that is not hers.
4. A name mouthed, a sentence not finished.
5. A knot tied in her sleeve.
6. The mask comes off.

## How She Reaches the World

| Method | What the party might notice |
|---|---|
| **Sermons and blessings** | A crowd that goes quiet when she speaks. People who will not say a word against her. |
| **The Mother Minders** | The ones who ask for tithes, take children for "service", and take the blame. |
| **Gifts and Debts** | A healed NPC who flinches when the Goddess is named. A debt nobody remembers making. |
| **Dreams** | An Indebted PC dreams of a warm hand and a flat hum. |
| **The hymn** | The same tune in every village, always in tune. |

**Ways the players can notice:**
- *Detect Evil and Good* pings **fey**. A faint hum of **aberration** beneath it, if they look twice.
- *Zone of Truth*: she does not resist. She says everything true. It is still unsettling.
- *Insight* (DC 18): she is lonely. (DC 22): she is afraid of someone.
- Animals go quiet around her, but she is so warm that people do not notice.

## Scenes, Debts and the Minder Misdirection

She is the **face of the campaign** for most of the story. Use her in scenes, not in fights. The stat block is a toolbox for roleplay.

### Scenes to use

| Scene | Setup | What it does |
|---|---|---|
| **The Audience** | A public blessing in Viktal. She greets each person by name. | Establishes warmth. Plants one slipup at the end. |
| **The Private Consultation** | A PC is invited to talk alone. She offers a gift. | Starts a debt. Plants the dream. |
| **The Miracle** | She heals a sick villager in front of everyone. | Everyone loves her. The villager is Indebted. |
| **The Sermon** | She speaks about love, sacrifice and staying. | Players hear the philosophy of the whole campaign. |
| **The Tithe Day** | The Minders collect. The Goddess thanks everyone. | Show the machinery. Let the Minders be the faces of the cruelty. |
| **The Accusation** | The party accuses the Mother or a Minder. | She weeps. The Minder takes the blame. |
| **The Night Visit** | A warm hand on a sleeper's shoulder. | Horror. Nobody saw anyone enter. |

### Keeping the Minder misdirection (campaign aim)

The goal is for the party to believe the **Minders** are the villains. Use the Goddess for that.

- The Goddess is always shocked, hurt and apologetic when something is traced to her service.
- She blames "overzealous" Minders and offers to "set it right". She does, publicly. A Minder disappears.
- She **never lies**. She says only true things: "_The children are safe in Mother's keeping._"
- Let players notice that she always seems to be the one who profits. Never say it.

### The Debt Ledger (table for the DM)

Keep this at the table. Fill it in as the campaign runs.

| Who | What they received | What they owe | Repaid? |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## Horror Toolkit (how the Goddess scares people)

| Technique | How the Goddess does it |
|---|---|
| **Know very little** | The party sees only kindness. Every bad thing they find is the Minders'. They hear of her only from third parties who contradict each other. **Information budget per scene: one true fact, one misleading fact, one mystery.** |
| **Never closure** | She forgives them. The confrontation does not land. She thanks them for coming. "_Not yet._" The debts hang open. A Minder is blamed and gone, and the case looks closed. |
| **They think they know, then it vanishes** | *The Minders are the villains* becomes *the Minders are afraid*. *She is a fraud* becomes *the town loves her and defends her*. *She is a hag* becomes *she wears someone else's face*. |
| **Hurt loved ones** | (1) A PC's dying loved one is healed by a gift. (2) The loved one is Indebted. (3) She asks for "_a small thing_" the PC cannot give. (4) The loved one moves into the chapel and thanks the PC, sincerely, for introducing them. |
| **Hurt towns** | Every house owes a little. The town is happy and cannot say why. Children go "into service". If the party accuses her, **the town turns on them, gently**: bread, kind words, a locked door, a long, patient shunning. |
| **Humiliate (the characters, not the players)** | Gentle Correction makes them kneel in front of the square. She forgives them publicly. She heals the person they just wounded. She pays their debts in front of everyone. Her kindness is the humiliation. Let the party win one beat back: a Minder's confession, in front of the crowd. |
| **Godhood** | Warmth. Hymn. A dying child sits up. The whole square hears. She never raises her voice. |

## Kinship Hints (the slipups are the hints)

The slipups in *The Slipups* are the main hints. Add these tiny ones as well, **one per arc**:

| Order | Hint | Pays off when |
|---|---|---|
| 1 | The altar cloth is the exact red of Laveeda's thread. | They meet the Matchmaker. |
| 2 | Her hymn is the lullaby Laticia hums under the wind. | They hear it in a graveyard. |
| 3 | She keeps the fire low and never near. | They learn of the Cold Hearth. |
| 4 | Her hands are cold, always. | All four. |
| 5 | The shawl on her shoulders matches Laveeda's, in a smaller size. | They see both. |
| 6 | She says "_love_" once, and corrects herself. | They hear Lorinda. |

**Rule:** if the players connect her to the others aloud, say nothing, and let her say "_Forgive me, I do not know who you mean._" It is true from where she stands.

## Where You Meet Her

| Place | What's there | Use |
|---|---|---|
| **The Chapel in Viktal** | Warm candles, a long table of bread, a basket for tithes. | The Audience. The Consultation. |
| **The Hearth Room** | A private room behind the chapel. One chair, one fire (always low, never near her). | A private talk. The flame flinch. |
| **The Square** | Festival days. A crowd. | The Miracle. The Tithe Day. |
| **A sickbed** | Someone is dying. | Bestow Gift. A debt begins. |
| **A road at night** | A warm light in the dark. | The Night Visit. |

# PART TWO: THE GODDESS IN COMBAT

She is **not a combat NPC** unless the party attacks her. If they do, the fight is a public humiliation for them, not a duel. Run it in three phases. Each phase has **dread beats**: pick two per phase.

## At the Table

She is **not a combat NPC** unless the party attacks her. If they do, use the table below.

| When | What she does |
|---|---|
| **Before combat** | **Mother's Protection.** A DC 17 Wisdom save to attack her. The congregation gasps. |
| **First hostile act (hers)** | The protection ends. She weeps. The hymn goes flat. |
| **Her turn** | **Multiattack** (2 Hand of Mercy) or **Gentle Correction** (when recharged, 5-6). **Collect the Tithe** on an Indebted PC. Bonus action: **Bestow Gift** on the nearest downed or wounded creature. |
| **Reaction** | **Receive Your Sacrifice:** a Minder takes the damage. |
| **End of another creature's turn** | **3 legendary actions:** **Walk in Peace**, **Hush**, or **Mercy** (costs 2). |
| **A legendary resistance** | A prayer rises from the crowd. |

**Tactics:**
- **Heal to bind.** Use Bestow Gift on downed PCs. They wake Indebted, which gives them disadvantage against her.
- **Take items.** Collect the Tithe on a PC holding something important. Put it on her altar.
- **Use the crowd.** Minders and worshipers are her shield. She does not mind.
- **Do not kill.** She wants them kneeling, not dead. Gentle Correction on a bunched group, then Hand of Mercy on the Indebted.

## Combat Phases

### Phase 1: The Mask (Mother's Protection)

Nobody can bring themselves to attack her. Make the attempt a **choice** and let the shame land.

- **Mother's Protection.** DC 17 Wisdom to attack her. On a fail the PC feels watched by a disappointed parent.
- She does nothing. She watches, with her hands folded.
- The Minders step forward. The crowd murmurs.

**Dread beats (pick two):**
- **The shame.** A PC who fails the save puts the weapon down without deciding to.
- **Forgiveness.** She forgives them for the attempt, publicly, in front of the town.
- **Healing the enemy.** She heals the NPC the party just wounded, and thanks the party for their concern.
- **No closure.** She thanks them for coming and offers them bread.

### Phase 2: The Mask Falls (first hostile act)

The protection ends the moment she makes an attack or forces a save. The hymn goes flat.

- **Gentle Correction** on the largest group. They kneel in the square.
- **Bestow Gift** on a downed PC. They wake Indebted.
- **Collect the Tithe** on a PC holding something precious.
- **Receive Your Sacrifice**: a Minder takes the hit. She weeps.

**Dread beats (pick two):**
- **Kneeling.** The party is forced to their knees in front of the town, and the town watches.
- **Owing.** A PC wakes from 0 HP owing her. She does not remind them. She does not need to.
- **A Minder dies for her.** She grieves. The party did it, in the town's eyes.
- **False understanding.** The party thinks the Minders are the problem. She lets a Minder take the blame, and the case looks closed.

### Phase 3: The Avatar Breaks (68 HP or fewer)

One slipup per round, escalating. This is when the others bleed in.

| Round | Slipup |
|---|---|
| 1 | A flat note in the hymn. |
| 2 | A sharp, mocking nickname. Laveeda's. |
| 3 | A name mouthed, an unfinished sentence. Laticia's. |
| 4 | "_Look at me, love._" and a stare at the eyes. Lorinda's. |
| 5 | A flinch from fire. Lorinda's. |

**Dread beats (pick two):**
- **Closure denied.** She speaks in three voices at once and does not say why.
- **Loved ones.** She heals a PC's loved one at the side of the square, in public, and the loved one kneels to her.
- **The town.** The crowd begins to sing. The hymn gets louder as her HP drops.
- **At 0 HP.** The light goes out, the shawl falls, and there is a pile of warm ash. She is in her chapel again tomorrow, smiling.

## Weaknesses

| Weakness | Why |
|---|---|
| **Indebted PCs repay** | A repaid debt is a free save and removes her disadvantage. |
| **Her scapegoats** | Without a Minder in reach, she cannot use Receive Your Sacrifice. Cut them off. |
| **The crowd** | Without worshipers, From Prayer is just flavour. Scatter the faithful. |
| **STR 10, INT 16** | No proficiency in either. Spells that target Strength land. |
| **Fire** | The Goddess is not afraid. The thing under her is. Foreshadow it: she keeps the fire low, never near. |
| **The truth** | She cannot lie. A direct, honest question gets an honest answer, even a damning one. |
| **The slipups** | When she slips, she is exposed. A free beat for the party. |

## The Ending

The avatar does not die the way a person dies. At 0 HP the light goes out, the shawl falls, and what is left is a small pile of warm ash on the floor of the chapel.

> [!lore] "_The light goes out of the room. Not all at once. One candle at a time, the way a parent leaves a child's room. The shawl slides down. The ash is still warm. Somewhere, a woman who is not here sighs, as if she had been interrupted._"

- **Mechanically:** the avatar is destroyed. The debts remain.
- **The next day:** the Goddess is in her chapel again, smiling. She does not mention it. She thanks the party for coming.
- **If the party was kind:** a single candle stays lit in the chapel for a week.
- **If the party was cruel:** her hymn is a note flatter from now on.
- **Real end:** the avatar can only be put down for good by ending [[Mother Lorinda - The Eye Collector|Lorinda]] at the Hearth.

**Leave one loop open (pick one):**
- **The extra chair.** The chapel has a new chair at the front. Nobody remembers it.
- **The debt that is not yours.** A PC finds they are Indebted to a creditor they never met.
- **The blind woman.** A woman in the pews, who does not turn her head, says "_Thank you_" as they leave.

**Closure denied (pick at least two):** the debts stay, the extra chair in the chapel, a PC finds they owe someone they never met, a blind woman in the pews says "_Thank you_", the Goddess never mentions what happened and thanks the party for coming.

## Atmosphere

- Light the room with warm, low candles. Play a soft hymn, perfectly in tune. Cut it when she slips.
- Speak slowly and kindly. Never rush. Give her long, gentle pauses.
- Describe bread, wax and a warm hand on a shoulder.
- Once per scene, describe one small wrong detail: a hymn a note flat, a thread in her sleeve, a stare held a moment too long, a name she should not know.

## Campaign Chain

- **Where she lives in the campaign:** from [[Act I - The Welcome]] on. She is the face of every [[The Tithe]]: at midnight, amid ceremony, **Mother appears to her worshipers** (canon). That appearance is this avatar.
- **Her Minders:** [[Mother Minders]] carry out her will and take her blame. Use the [[Wanted mechanics]] scale to decide how they treat the party.
- **Leads out to:** the Cave of Seven aftermath (she restores the children's eyes if any survive), the Debt Ledger, every Tithe, and [[Act IV - The Thread]] Path B.
- **Record in [[Campaign State]]:** debts owed (who, what), slipups shown (one per scene, escalating), the Minder who took the blame, kinship hints given.
