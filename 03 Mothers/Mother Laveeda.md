---
statblock: true
name: Mother Laveeda (The Red Thread Witch)
size: Large
type: fey
alignment: Chaotic Evil
ac: 18
ac_class: natural armor (threaded skin)
hp: 127
hit_dice: 15d8 + 60
speed: 30
other_speeds: She can move through her lair without it being difficult terrain.
image: images/Red Thread Witch.png
stats:
  - 9
  - 16
  - 18
  - 14
  - 15
  - 18
saves:
  - Dex: 6
  - Wis: 5
  - Cha: 7
skills: Arcana +5, Deception +7, Perception +5
damage_resistances: psychic
condition_immunities: charmed
senses: darkvision 60 ft., passive Perception 15
languages: Common, Sylvan
cr: "7"
initiative: 3
passive_perception: 15
passive_stealth: 16
passive_insight: 14
traits:
  - name: Threads of Fate
    desc: |-
      When initiative is rolled, the Witch magically connects creatures she can see within 60 ft. in pairs. A visible red thread stretches in a straight line between each pair.

      If a threaded creature ends its turn more than 10 ft. from the creature at the other end of its thread, both creatures take 7 (2d6) psychic damage and are pulled up to 10 ft. toward each other. The threads can't be damaged or severed by other creatures. A thread ends if either creature dies.
  - name: Crimson Bond
    desc: |-
      When the Witch is first reduced to 63 hit points or fewer, she severs one existing thread and magically connects herself to one other creature she can see within 60 ft. of her. The maximum distance of this thread is 20 ft. If either creature ends its turn more than 20 ft. from the other, both the Witch and the creature take 14 (4d6) psychic damage and are pulled up to 10 ft. toward each other.

      The Crimson Bond ends when the Witch is dead.
  - name: Tangled Threads (Lair)
    desc: When the Witch starts connecting creatures with threads, the area within 60 ft. of her becomes difficult terrain for everyone but her.
actions:
  - name: Multiattack
    desc: The Witch makes 2 Needle of Fate attacks.
  - name: Needle of Fate
    desc: "Melee or Ranged Weapon Attack: +8 to hit, reach 5 ft. or range 60 ft., one target. Hit: 15 (3d6 + 5) piercing damage."
  - name: Threaded Lash (Recharge 5-6)
    desc: The Witch lashes magical threads through a 30-ft. long, 5-ft. wide line. Each creature in the line must make a DC 14 Dexterity saving throw. On a failed save the creature takes 18 (4d8) psychic damage and is pulled up to 15 ft. toward the Witch. On a successful save it takes half damage only.
bonus_actions:
  - name: Eye Minions
    desc: The Witch spawns 1d4 Hag Eyes near her, drawn from her pool of stolen eyes (14 total, never more than 8 alive at once).
  - name: Pull the Strings
    desc: The Witch chooses one creature connected to one of her threads within 60 ft. of her. The target must make a DC 14 Strength saving throw or be pulled up to 15 ft. toward the creature at the other end of its thread.
reactions:
  - name: Eyebite (Feast of Eyes)
    desc: The Witch eats a Hag Eye within 5 ft. of her to automatically succeed on a saving throw she has just failed, or to heal 8 (2d4 + 2) hit points. (This uses an eye from the pool and replaces Legendary Resistance.)
  - name: Tangled Escape
    desc: When a creature ends its turn within 5 ft. of the Witch, she can move up to 10 ft. without provoking opportunity attacks from that creature.
legendary_actions:
  - name: Needle
    desc: The Witch makes one Needle of Fate attack.
  - name: Yank the Strings
    desc: The Witch uses Pull the Strings.
legendary_resistance:
  - name: From Eyes
    max: 14
    used: 0
  - name: Legendary Actions
    max: 3
    used: 0
action_uses:
  - name: Threaded Lash
    max: 1
    used: 0
atlas-template: monster-sheet-dnd-m04ggb
cssclasses:
  - dnd
  - monster
  - threat-boss
creature_type: Fey
type_tag: Witch
---

> Stat block unchanged (CR 7). Everything below is voice, lore and table use.
> Related: [[Mother Lorinda - The Eye Collector]] · [[Laticia - The Raven Shepherd]] · [[Mother of Viktal]] · [[The Three Witches of Ash]]

> [!info] How this note is laid out
> **Part One** is how to play her as an NPC across the campaign: what she says, does, leaves behind, and how she scares people before any dice are rolled. **Part Two** is the fight, in phases, with dread beats.
> **Campaign secret:** the players must not learn that Laveeda, Laticia, the Goddess and Lorinda are connected until very late. Give them tiny, deniable hints only (see *Kinship Hints*). If they connect it early, never confirm. Let another NPC deny it.

# PART ONE: LAVEEDA AS AN NPC

## Who She Is

Laveeda is the sister who wanted **out**. She is quick, sharp, funny, spiteful, and the cleverest person in any room she is made to stand in. She has spent a very long time on someone else's leash, so she does the one thing she still can: she holds everyone else's. Control is not a hobby for her. It is the only thing she has left.

She is not trying to kill the party. She is trying to **arrange** them, and she wants an audience while she does it.

- **Her law:** if I can't move, nobody moves.
- **Her tell:** she plucks a thread like a harp string before she does something cruel. Cat's cradle between her fingers while she talks. Players learn it. (One round she plucks and does nothing. Later she strikes without it.)
- **Her habit:** nicknames, always a little insulting. She counts out loud in a sing-song. She laughs half a beat late, and sometimes at nothing. She says "darling". She never calls herself Mother and hates being called it.
- **Her nicknames:** Atilla is "Big One". Jin is "Lizard". The Druid is "Leaf". The Reformed Thief is "Light-Fingers". The Wizard is "Chalk".

## The Truth (DM only)

> [!warning] Spoilers for the whole arc

- **Whose voice this is.** Laveeda is one of three sisters whose souls [[Mother Lorinda - The Eye Collector|Lorinda]] keeps simmering in her cauldron. Lorinda wears Laveeda's shape here, but the personality in front is **Laveeda's own**: sharp, teasing, resentful. Lorinda is the leash, and the leash only shows when Laveeda pulls against it (see *The leash tugs*).
- **Why she is arranging them.** Laveeda wanted to leave. Lorinda's answer to wanting to leave is to tie everyone down. This ritual is the same instinct, applied to seven children. Laveeda cannot refuse the work. She can only do it badly, slowly and out loud.
- **Her small rebellions.** She ties one knot loose. She narrates her own plan like a bad magician. She hints. She never says the plain truth while a Hag Eye is alive, because Lorinda hears through every one.
- **The eyes are Lorinda's.** Every Hag Eye is a window. When the last eye dies, Laveeda gets **one plain sentence** she can finally say (see *Using Her Out of Combat*).
- **She wants to be beaten, a little.** Laveeda's soul would take any exit. The party is the first thing in a long time to threaten the arrangement.
- **Crimson Bond is her wish.** She ties herself to the PC who flinched first because she wants someone else to hold the other end. "Now you know how it feels."
- **What happens when she dies.** The body dies. Laveeda's soul is **pulled back to the cauldron**, and she is the first of the three lost to the final fight: Lorinda has **one fewer Cauldron Soul**. Laveeda returns in [[The Three Witches of Ash]].

## How She Looks Like a God

To the towns she is **the Matchmaker**: a thin woman in a too-big shawl who ties people together with red thread. She never calls herself a god. She does not need to. Everything she does works the first time, nobody sees how, and nobody asks what it cost.

| Trait | What the town sees | What is actually happening |
|---|---|---|
| **Threads of Fate** | She ties two strangers with a thread only they can see. A lost child finds a parent. A widow finds a friend. Two feuding neighbours become inseparable. | The thread cannot be cut and they cannot stray more than 10 ft. apart. People she "blessed" decades ago have never spent a night apart, and some no longer like each other. |
| **Pull the Strings / Yank the Strings** | A toddler is snatched off a cliff edge. A farmer is yanked from under a cart. "Luck," they say. | It always works. It can be done the other way, once, to prove a point: a drunk at a bridge, a horse at a gate. |
| **Tangled Threads (Lair)** | A mob dissolves because nobody can run down the street. Her path is clear. | Everyone else is slowed. She is not, and never explains. |
| **Mimicry** | She comforts a grieving child in the voice of its dead mother: "_I'm fine, sweetheart._" | The child never grieves again, and never stops listening for the voice. |
| **Needle of Fate** | She sews a deep wound shut in one pass, from a distance. | The scar is a red thread that never fades. |
| **Hag Eyes** | A scatter of small crawling lanterns light her way. "_My little lanterns._" | Every one is a window. |
| **Eyebite** | She eats something from a small jar and sighs. "_A lucky charm._" | It is an eye. |

**Presence checklist (use at least three per scene):**

- Nobody in the room reacts to her, as if she has always been there.
- She is already sitting where the party was about to walk.
- Strings hum when she speaks. Dogs sit.
- She finishes a PC's sentence in that PC's voice, half a beat late.
- She is never surprised, hurried or out of breath.
- Everyone near her stands a little too close to a partner.

## How She Acts

- **Entrances.** She is never arriving. She is already there, high up or just beyond the light, a thread across her fingers, counting. She appears *after* the tying is done.
- **Distance.** She stays about 20 ft. away and never touches a PC. She touches the thread between them.
- **Attention.** She picks the loudest PC as a favourite. Nicknames inside the first minute. She remembers every name after hearing it once.
- **Favours.** Small and mocking: reties a boot through a thread, straightens a collar, pulls a falling coin back into a PC's pocket. "_You're welcome._"

| If the party... | She... |
|---|---|
| **Is polite** | Treats it as a joke. Hands out a nickname. |
| **Is rude** | Delighted. Answers with a better insult. |
| **Is violent** | Steps aside and lets a thread do the work: a PC is yanked into the swing. |
| **Is kind to a child** | Goes quiet for one breath, then covers it with a joke. |
| **Asks for help** | "_What's it worth? ...Oh, never mind. Take it._" She helps, and ties something on them. |
| **Mentions the cave** | Changes the subject too fast. Counts out loud. |

## What She Wants

| Want | What it looks like here |
|---|---|
| **Out** | Never said plainly. Shows in the loose knot and the way she looks at the cave mouth. |
| **An audience** | She talks through the whole fight. She wants applause or a scream, and takes either. |
| **Control** | Children in the ring, PCs in pairs, candles in rows. Everything where she put it. |
| **To needle Lorinda** | Small rebellions. Every one is a risk. |
| **Someone to understand the leash** | Why she threads the party. It is not an attack, it is a lesson. |
| **To learn them** | Every move the party makes goes into Lorinda's dossier (below). She knows it. She hates it. |

**What she will trade:** gossip, riddles, truths wrapped in insults, a game with rules she is allowed to follow. She cannot be bribed and does not want pity.
**What she will never do:** hurt, thread or target a child. This is the one line she holds on purpose.

## Voice

Quick, sing-song, theatrical, amused. Her sentences wink. She is warm the way a cat is warm, right before it isn't. She never raises her voice, because she does not need to: she is always the funniest person speaking.

> [!lore] "_Oh, look. Company. And I haven't even tidied. Mind the threads, darling, they bite._"

![[Pasted image 20261112155554.png|portrait]]

**Things she says (pick by mood):**

| Mood | Lines |
|---|---|
| **Delighted** | "_An audience! Sit, sit. No, don't sit. Stay exactly where you are._" |
| **Mocking** | "_Is that the best face you've got? Do it again, I wasn't looking._" |
| **Bored** | "_Everyone does the voice. The heroic one. Skip to the part where you bleed._" |
| **Needled** | "_That's not how you hold a needle, Lizard. Here. Let me show you._" |
| **Cornered** | "_Don't. Don't look at me like I chose this._" |
| **Winning** | "_See? Tidy. Not even a scratch on the children._" |
| **Losing** | "_Closer. Come on, closer. Pull harder, I can take it._" |

**One quip per round (pick):**

- "_Seven knots, seven names. I'd say I'm sorry, but I'm counting._"
- "_Left a little. No, your other left. Thank you._"
- "_You're standing on the wrong side of the fire, Chalk. Everyone does, at first._"
- "_Lovely. Now do that again, but meaning it._"
- "_I'd stay still if I were you. I'm not you. I'd stay still anyway._"

**Personal quips (once each, after her first Pull the Strings):**

- **Jin:** "_Edmond and Eric are so quiet when they're tucked in, Lizard. I could teach you the trick. Mind, it's rude to teach._"
- **Atilla:** "_Lysera forgave you, Big One. I know where she's resting. Shall I draw a map, or shall we make it interesting?_"
- **The Reformed Thief:** "_Magnificus kept a ledger, Light-Fingers. I've read it. Your name is in the margins, and not kindly._"
- **The Wizard:** "_Tara's been ever so good, Chalk. Ask her what for. No, go on, ask. I'll wait._"
- **The Druid:** "_Nobody asked you to love the trees, Leaf. They tell me everything you whisper to them._"

### The leash tugs (Lorinda leaking through)

Once or twice per fight, when Laveeda **disobeys, hesitates or is touched by something true**, her voice flattens **mid-sentence** into Lorinda's calm. Her hand straightens something she did not mean to straighten. Then the sharp voice drags itself back, furious.

| Trigger | What happens |
|---|---|
| She leaves a knot loose, or helps a PC | "_Left it a little... Tidy, love. Everything in its place._" (a beat) "_...Don't. Don't let her talk._" |
| A PC says "Laveeda" kindly, as a person | "_...Nobody says it like that anymore. Don't do it again, darling._" A free beat for the party. |
| A PC says "Lorinda" or "Mother" | Her voice goes flat and warm: "_Hush now. Mother's got you._" Then she snarls and tears the thread she was holding. |
| A child is freed | "_Good._" (silence) The lullaby, slightly flat, comes out of her mouth. She stares at her own hand. |
| She is bloodied | One sharp laugh. "_Good. Now we're both holding on._" |
| The last Hag Eye dies | She stops mid-sentence, then says one plain sentence in her own voice (see below). |

These are the first hints that she is not one person. Don't explain them.

## What She Thinks (DM only)

Use these to decide what she does, never to say aloud.

- "_They're so loud. I'd forgotten loud._"
- "_If I tie it wrong she won't see. She sees everything. She'll see._"
- "_Don't look at the cave. Don't look at the cave._"
- "_Someone look at me properly. Not at the shawl._"
- "_I like this one. That's a problem._"
- "_Everyone gets a knot. That's the rule. I didn't make the rule._"

## Trinkets and Calling Cards

| Item | Where it turns up | What it does or hints |
|---|---|---|
| **A red thread bracelet** | Given free, or tied to a gatepost. | Warm, hums, tugs at night. Wearers feel one another. |
| **A cat's cradle** | In dust, flour or frost. | Shaped like an arrow toward her next place. |
| **A spool with no end** | A market stall. | The thread never runs out. Pulling it leads toward the cave. |
| **A thimble holding a child's tooth** | On a windowsill. | Left where a child went missing. No explanation. |
| **A string with seven knots** | On a door. | Four tied. Next time, five. |
| **A needle in a doorframe** | In a room the party slept in. | It points at the sleeper. She watched. |
| **A nickname scratched where only one PC would look** | Under a table, inside a boot. | She learned the name before meeting them. |
| **A glass eye in her pocket** | In her sleeve, never used. | A hint toward Lorinda. |

## How She Reaches the World

| Method | What the party might notice |
|---|---|
| **Threads** | A red thread between two PCs that nobody tied. It hums. Cat's cradle shapes left in dust, frost or flour. |
| **Mimicry** | She speaks in the missing children's voices and in each player's, a half-beat late. She is a cruel mimic and a very good one. |
| **The Hag Eyes** | Wet, spider-like eyes crawling toward her. Lorinda sees through each. |
| **Knots** | Her handwriting is knots. A knotted string on a door, a bed, a gatepost. The number of knots is a count. |
| **The dark** | She sees through the cavern's dark spots, because the eyes are there. |

**Detection:** *Detect Evil and Good* pings **fey** (Laveeda's body) *and* **aberration** (the eye-work behind it). That should confuse the party. Don't explain.

## Meeting Her Before the Cave (Parley, Lore, Foreshadowing)

She wants an audience, which makes her usable long before the cave. Most of what makes her scary is how she talks, not what she hits for.

### Foreshadowing ladder (before B7)

| Beat | What the party finds | What it plants |
|---|---|---|
| 1 | A red thread tied round a gatepost or an empty bed, in a knot that does not come undone. | Someone is tying things. |
| 2 | A villager says "I don't want to be here" in a voice that is slightly not theirs. | Mimicry. Something is listening. |
| 3 | A cat's cradle left in the dust, shaped like an arrow toward Bentwitch Woods. | She is inviting them. |
| 4 | A string with seven knots on a doorknob, four tied. Next time, five. | The clock starts before they see the cave. |
| 5 | A rude nickname scratched where only a PC would see it ("Big One", "Leaf"), before she has met them. | She has been watching through the eyes. |

### What she can say, and when

- **While any Hag Eye lives:** she cannot say Lorinda's name or any plain truth about her. She speaks in jokes, riddles and "rules of the game". Everything she says is technically true.
- **When the last Hag Eye dies:** she gets **one plain sentence**, whispered, in her own voice. Pick one: "_She can see through the eyes. Get out of the dark._" or "_Seven. Not six. Count again._" or "_Don't let her keep another one of us._"
- **After that:** the sharp voice is back, the leash tugs, and she pretends nothing was said.

### Parley (she will stop to talk)

She will pause the ritual, at least for a round, if someone speaks to her with real interest. Let a social scene happen before the dice.

| If the party... | She... |
|---|---|
| **Flatters her** | Delighted and suspicious. Gives them a nickname. Starts to perform. |
| **Threatens her** | Bored. "_Everyone does the voice._" Plucks a thread and waits. |
| **Pities her** | Her coldest reaction. "_Don't._" The leash tugs. |
| **Asks about the children** | "_Seven. Count them, I did. Twice._" Offers the Knot Game: three questions, every answer true and twisted. |
| **Asks about her sisters** | A joke, then a pluck. "_Count the chairs at her table, darling._" |
| **Offers to free her** | "_Oh, you sweet idiot._" She cannot accept. The next knot she ties is loose. |
| **Says her name kindly** | The free beat. See *The leash tugs*. |

**Insight (DC 15):** her hands shake whenever she talks about leaving. **Insight (DC 18):** every joke is aimed at someone who is not in the room.

### Lore she can seed (riddled)

| Topic | How she says it | What it points to |
|---|---|---|
| Lorinda's fear | "_Ever notice the old lady never sits near a fire?_" | The Cold Hearth. |
| The eyes | "_Fourteen. Never fifteen. If you find a fifteenth, don't pick it up._" | The fifteenth eye loop. |
| Three sisters | "_Count the chairs at her table._" | There were three of them. |
| The Minders | "_Ask who sweeps up after me. Not the children._" | Keeps the misdirection: players blame the Minders. |
| The ritual | "_Seven knots, seven names. She likes tidy. I like seven._" | The Clock. |

### Aftermath hooks

- The knotted thread burns out. **One knot does not burn.** A PC can keep it. It is the loose one.
- If the party was kind: the thread on a PC's finger (see *The Ending*) is warm and tugs once, gently. If cruel: it is cold.
- She is the first sister lost. Make the party feel it three sessions later when Lorinda says, flatly, "_One of mine is missing._"

## Horror Toolkit (how Laveeda scares people)

| Technique | How Laveeda does it |
|---|---|
| **Know very little** | They meet her in pieces: a hand, a thread, a voice from the dark, a nickname. Four rumours, none agree: a matchmaker, a witch, a man in a shawl, the thing that took the children. **Information budget per scene: one true fact, one misleading fact, one mystery.** Never show her whole face before Phase 2. |
| **Never closure** | She leaves mid-sentence: "_Ask me next time._" The last question is always unanswered. Never reveal whether the couples she tied were happy. One thread is always left unfollowed. |
| **They think they know, then it vanishes** | *Kind matchmaker* (proved by real reunions) becomes *the reunited are the kept*. *Child-taker* (true) becomes *she is a prisoner*. *She is a prisoner* becomes *she still ties the seventh knot*. Each time a theory is confirmed, move the floor. |
| **Hurt loved ones** | (1) A red thread on a loved one's finger. (2) It leads to her. (3) The loved one is tied to a PC, so they must travel together and are in danger. (4) The thread goes slack. Never confirm whether they live. |
| **Hurt towns** | She ties a town in pairs. Nobody walks alone. At feasts, partners must sit together. When one partner dies, the survivor feels the thread end. Seven children are missing, and their parents are tied to strangers. |
| **Humiliate (the characters, not the players)** | Public nicknames. She puppets a proud PC into a bow. Two enemies are made to embrace. Mimicry says a PC's secret in their own voice in front of townsfolk. Always leave a clever way out, and let the party win one beat back. |
| **Godhood** | She is never hurried and never surprised. A flick of her finger stops a fight. The world is a puppet show and she is bored by it. She takes a threat seriously only when it works, and then she is delighted. |

## Kinship Hints (tiny, deniable)

Give **one per arc**. Never connect them aloud. If the players connect them early, do not confirm: let another NPC deny it.

| Order | Hint | Pays off when |
|---|---|---|
| 1 | Her thread is the exact red of the cloth on the Goddess's altar. | They see the altar. |
| 2 | She swerves around the word "Mother": "_the old... the woman._" | They hear the Goddess called Mother. |
| 3 | Her too-big shawl, which she hates. | Same pattern on the Goddess's shoulders. |
| 4 | She hums two bars of a lullaby, then stops: "_Not that one._" | They hear it again in Laticia's wind. |
| 5 | A glass eye in her pocket that she never uses. | They meet the Eye Collector. |
| 6 | Hag Eyes face the same direction as the ravens: toward Tepest. | The seat of power. |

## Where You Meet Her

**The [[Cave of Seven]] (Bentwitch Forest).** The firelight only reaches the ring of children. Beyond it, the dark.

| Zone | What's there | Use |
|---|---|---|
| **The Ring** | Seven children, masked, entranced, humming the lullaby. | Rescue objective. Cover she will never attack through. |
| **The Fire Pit** | The ritual fire. The red thread runs into it. | The knots. The clock. |
| **The Dark Spots** | Three shadows at the edge of the cavern, each within 60 ft. of the ring. | Where she hides in Phase 1. |
| **The Clock** | A red thread with seven knots, in her hand and across the floor. | The countdown. |

# PART TWO: LAVEEDA IN COMBAT

She wants an audience, wants to be beaten a little, and cannot say either. Run the fight in three phases. Each phase has **dread beats**: pick two per phase.

## Ritual Protection

The ritual is warded against interruption. These are preparations made before the party arrives. They do not change her stat block.

**Shield of Faith** (1st-level Abjuration). A shimmering field grants **+2 AC** for the duration. It is being cast by a child (DC 20 Perception or DC 15 Arcana to notice).

**Globe of Invulnerability** (6th-level Abjuration). An immobile, 10-foot-radius shimmering sphere. Spells of 5th level or lower cast from *outside* the barrier cannot affect anything inside it.

## At the Table

| When | What she does |
|---|---|
| Initiative is rolled | **Threads of Fate** pairs creatures within 60 ft. **Tangled Threads:** the 60 ft. around her becomes difficult terrain. |
| Her turn | **Multiattack** (2 Needles) **or** **Threaded Lash** (when recharged, 5-6). Bonus action: **Eye Minions** (1d4) **or** **Pull the Strings**. |
| Reaction | **Eyebite** (eat an eye within reach: auto-save, or heal 8) or **Tangled Escape** (move 10 ft., no opportunity attacks). |
| End of another creature's turn | 3 legendary actions: **Needle** or **Yank the Strings**. |
| First time at 63 HP or fewer | **Crimson Bond.** |

**Pairing.** At initiative, pick pairs on purpose: the two who trust each other least. Never thread a child. If the count is odd, leave one creature unpaired and say nothing. Use "more than 10 ft. apart" at the end of their turn.

**Control, not kill.** CR 7 is brutal for a level 2-3 party. She wants them arranged, not dead: in Phases 1 and 2, spend legendary actions on Yank the Strings instead of Needle. Drop PCs to 0 and she "tucks them in" (they are stable). Save the Needles for Phase 3. If it is still too deadly, lower her HP, not her wit.

## The Clock

A red thread runs from her hand in the dark, across the floor, into the fire pit. It has seven knots, one per child. At initiative 20 each round, you hear her tie one knot and say something cutting.

- When the seventh knot is tied, the ritual is finished.
- Freeing a child unties one knot. (An action and a DC 13 check, or the Lullaby Tin Whistle.)
- **Her loose knot (optional).** One knot is a slipknot. A PC who watches her hands (DC 14 Perception) notices it. She will not say so. Pulling it undoes one knot for free.
- **Outcome (name it now, even vaguely):** the fire takes the seventh name and Viktal forgets all seven children. Their parents stop looking. Their beds are empty and nobody remembers why. Swap in your own.
- If the clock runs out, the fight goes on. She is quieter, and the players have lost something they cannot get back.

## Phase 1: the Hidden Ritual

**Setup.** She is finishing the ritual when the party arrives. Give them a visible clock: the knotted thread, a candle, a lullaby that gets louder. Name the outcome, even vaguely, so they feel the pressure.

**Where she hides.** The firelight only reaches the ring of children. Pick 3 dark spots at the edge of the cavern, each within 60 ft. of the ring, because she needs to stay within 60 ft. for her threads. Each round she walks to the next one. The players learn her pattern, then you break it.

**What she does.** Threads at initiative. Pull the Strings from the dark. Threaded Lash as a red line cutting across the room out of nowhere. One Needle per turn, thrown from the dark. Eye Minions as a bonus action. She narrates all of it.

- **Don't announce the spell source.** Describe the effect and the sound:

> [!lore] "_A voice from the walls says your name, and the thread around your wrist pulls tight._"

- **Use mimicry.** She speaks in the missing children's voices and in each player's voice, a beat late. A player hears their own character say, from the dark:

> [!lore] "_I don't want to be here._", "_Please help me_", "_You're too late_"

- **The eyes let her watch.** While any Hag Eye is alive, she sees through it. When the last one dies, she is blind to that part of the room, and the players should notice.

**Phase 1 ends** when she is first damaged, when the clock ends, or when 3 children are freed. Then she steps into the light.

**Dread beats (pick two):**
- **They know almost nothing.** If they ask who she is, the voice answers in an NPC's voice they trust.
- **Humiliation.** A PC who charges the dark is yanked feet first to the fire's edge, in front of the children's ring. "_Sit. Good._"
- **Their own voice.** A PC's voice confesses something small and true to the room.
- **No answers.** She answers a question nobody asked.

## Phase 2: Laveeda

> [!lore] "_She steps into the firelight. Lorinda's shawl is still on her shoulders, and Lorinda's face is the first thing you see. Then it slides off, like a veil lifted from a bed. Underneath, someone is grinning. Iron teeth. Long fingers. Threads running from her hair to every one of you. "Ugly, isn't it?" she says, plucking at the shawl. "Not mine."_"

She does not chase. She waits where you will be pulled.
![[Pasted image 20261113143621.png|portrait]]

- Uses Pull the Strings and Tangled Escape to keep them in reach. Threaded Lash whenever it is recharged.
- Tangled Threads: the ground around her is difficult terrain, so approaching her is slow and being pulled to her is fast.
- Spends legendary actions on Yank the Strings.
- Plucks a thread before each Lash. Players will learn this.
- **The leash tugs** (table above) once, around the middle of this phase.

**Dread beats (pick two):**
- **The wrong monster.** They expected the calm Mother-voice. This is someone else, and it shakes whatever they thought they knew.
- **No closure.** She refuses a straight question and answers an unasked one.
- **Humiliation.** Pull the Strings pairs the two PCs who trust each other least and makes them dance.
- **A loved one.** From the shadows, a PC's loved one speaks in the PC's own voice: "_Don't leave me here._" Do not confirm whether it is real.

## Phase 3: Crimson Bond (63 HP)

She severs one thread (the one they have relied on) and ties herself to one creature: the PC who flinched first. "_You. You flinched. I'll keep you, darling. Somebody has to hold the other end._"

- If the bonded creature is more than 20 ft. away at the end of its turn, both take psychic damage. She resists psychic, so it costs her 7. She smiles when it hits.
- Let the players exploit it for two rounds. She never reacts to the damage.
- She stops hiding behind the eyes. Legendary actions are now Needles. She is done performing and is still not angry. She is, for the first time, quiet.

> [!lore] "_Good. Now we're both holding on._"

**Dread beats (pick two):**
- **The bond stays.** If the PC survives, the thread does not vanish. It goes slack and sits on their finger.
- **A name she should not know.** She says a loved one's name, flatly, in her own voice, for the first time.
- **No closure.** "_Ask me next time._" and then she laughs, and there is no next time.

## The Hag Eyes

There are **14** stolen eyes in total (7 children x 2). The stat block's From Eyes counter is that pool. There are never more.

- **Spawning.** Eye Minions spawns 1d4 from the pool, near her. At most 8 alive at once. They are spider-like, wet, and crawl toward her. (Suggested stats: Tiny, AC 10, 1 HP, 20 ft. climb, darkvision 60 ft.)
- **Feast of Eyes.** She eats a living or fallen eye within 5 ft. as a reaction: auto-save, or heal 8 (this replaces Legendary Resistance). Dead eyes drop a wet pale eye. If the party steps on every one, she starves. Tell them, in the fiction, that she is _hungry for them_.
- **When the pool is gone,** she has no more Eyebite and no more minions. Players will think that is the win condition. It is also the moment she gets her one plain sentence.
- **Keep or crush? (campaign rule).** Eyes that survive can be returned to the children by [[Mother of Viktal|the Goddess]], as blessed glass eyes that are secretly Marks. Eyes the party crushes are gone for good: that child stays blind. Starving Laveeda and saving the children pull in opposite directions. Never tell the party this.
- **Distant sisters.** You are not bound by the "Coven Only" backlash, so she takes nothing when an eye dies. But the first time one is destroyed, someone far away, in Tepest, screams. Do not explain it. (That is [[Mother Lorinda - The Eye Collector|Lorinda]], feeling the eye go dark.) If you want a consequence later: a sister is blinded for 24 hours, and she knows who did it.

## Weaknesses

| Weakness | How it works |
|---|---|
| **Eyes** | Her Legendary Resistance and healing come from the 14-eye pool. Starve her. |
| **Strength and Intelligence saves** | STR 9 (-1), INT 14 (+2), no proficiency in either. |
| **Constitution saves** | CON 18 (+4), but no proficiency, so a control spell can bite. |
| **Psychic** | She **resists** it, so it is the wrong tool. Thread damage still hurts the creature at the other end. |
| **Charm** | Immune. Don't bother. |
| **Distance** | Threads punish spread. Bunching beats Threads of Fate (and she wants that, see below). |
| **Her tell** | She plucks before she strikes. Learn it. |
| **Her name, said kindly** | A free beat for the party, and a loose knot. |
| **Pity** | It makes her worse, not better. She snarls and the leash tugs harder. |
| **Fire** | She does not fear it here, because it is Lorinda's fear, not hers. But the ritual fire pit is the only warm thing in the cavern. Foreshadow it. |

## What They Will Think They Know

| They will conclude | Reward it | What stays unexplained |
|---|---|---|
| Her eyes are her sight and her food. | Killing and crushing eyes starves her and blinds the dark. | With every eye dead, she still calls out the one hiding behind the stag child. |
| Threads punish distance, so stay close. | Bunching up beats Threads of Fate. | She wanted them close. The Lash loves a line. Never admit it. |
| Her tell is the plucking. | They learn it and dodge. | One round she plucks and does nothing. Later she does the terrible thing without plucking. |
| She will not hurt the children. | She never targets one, never pulls through one, never threads one. They can use them as cover. | Never say why. |
| She is happiest when she is losing. | She is. | She is also cheerful when she is winning. The cheer is a choice. |

Never resolve the last column.

## About the children

This is the part that needs care. You are asking players to fight over missing children, and you decide how graphic it gets:

- **Check lines and veils** before the fight if you haven't already.
- **Keep it implied.** The children are blinded, masked, entranced, and humming the lullaby. The spiders come from "the dark behind their eyes", described in a sentence and then moved on from.
- **Make them rescuable.** An action and a DC 13 check (or the Lullaby Tin Whistle) cuts the red thread on a mask and wakes a child. Rescue becomes a real choice between killing her and saving them, which is better horror than a shock image.
- **If she eats an eye that belonged to a child,** keep it off-screen and cut to the party's reaction.

## Everything Mother Learns (the dossier)

Fill this in as the fight happens. It feeds [[Mother Lorinda - The Eye Collector]] (*Adaptive Sight*, *I've Seen This Before*, *Learned Weakness*, *Marked for Collection*).

| Field | Fill in |
|---|---|
| **Damage types used most** (up to 2) | |
| **Signature attacks or spells** | |
| **Fear she used on whom** | |
| **Who flinched first** (she keeps this one) | |
| **How they treated the children** | |
| **What they did with the eyes** | |
| **Did anyone say "Laveeda" aloud, and how?** | |
| **Did anyone offer her a way out?** | |

## The Ending

When she drops to 0, she does not scream. For one breath her face goes slack with relief, and she says, in her own voice, "_Oh. Oh, that's lovely._" Her hands fold across her chest. The shawl settles. Then the calm comes down over her like a lid, and Lorinda's face comes back, smiling.

> [!lore] "_There. Now Mother knows how you work._"

The last line is the leash, not Laveeda. Make the voice change obvious.

Every red thread goes slack at once. The knotted thread burns out, all but one knot. The children wake.

- **Mechanically:** her body dies. Laveeda's soul is pulled back to the cauldron. In the final fight, [[Mother Lorinda - The Eye Collector|Lorinda]] has **one fewer Cauldron Soul**, and the dossier above is loaded.
- **If the party freed children and spared eyes:** the unpaired thread (below) is gentler.
- **If the party was cruel:** the lullaby the children hum afterward is a note flatter.

**Leave one loop open (pick one):**

- **The fifteenth eye.** In the fire, one more eye, not from the pool, looking at them.
- **The unpaired thread.** One PC finds a red thread tied around their finger that ends nowhere. It is warm. It tugs once.
- **The sister.** Somewhere in Tepest a blind woman turns her face toward the cave.

**Closure denied (pick at least two):** the unburnt knot, the voice that is not hers, a question she never answered, the dossier no one can see, no confirmation of what happened to the children afterward, a warm thread with no other end.

## Atmosphere

- Light the room with candles only. Turn off music, then play one soft lullaby when the clock is near its end.
- Her lines are fast and light. Speak them with a smile in your voice, then drop to a whisper for the leash.
- Plucking a thread, a small hum of a string, a snapped pause. Use a real thread if you can.
- Between rounds, describe one small wrong detail: the children's lips moving in unison with a voice that isn't theirs, or a cold spot that follows one player.

## Relevant Photos

## Campaign Chain

- **Where she lives in the campaign:** [[Act I - The Welcome]], the first Mother the party meets. The scene is the [[Cave of Seven]].
- **Canon link:** Laveeda and Laticia are imprisoned in the Old Cauldron by an Imprisonment spell (bound with lemon balm). Lorinda sends Laveeda's soul out in her old body, like a glove. Killing the puppet pulls the soul back into the cauldron and **frays** it (see [[The Freed Sisters]]).
- **Leads out to:** the Goddess's miracle in Viktal (the children's eyes), [[Tithe I]], the Crying River, and the first Floor Drop ([[Reveal Ladder]]).
- **Record in [[Campaign State]]:** how she ended (killed / spared / fled), knots tied, eyes kept vs crushed, who flinched first, whether anyone said "Laveeda" kindly, kinship hints given.
- **Pays off in:** [[Act IV - The Thread]] when she is freed for real: free, she is exactly who she was in the cave, minus the leash.

## Befriended Branch (what happened in session 1)

> [!info] The party fought her, saw her strength, and **befriended** her. She promised to cure the children and return them. She did.

**What she actually did (DM truth, swap anything):**
- The children's "disease" was the hollow Lorinda left behind. Laveeda cannot give back Lorinda's gift, so she **bled her own hex-thread into their veins** and wove new eyes of thread and glass. They see. They are **hex-blooded** ([[The Seven Children]]).
- **The crowns:** white camellias that appeared on each child's head the moment they crossed into Viktal. She did not plan them. "_I can't take them off, darling. Believe me. I tried._" They are Lorinda's.
- **The jar:** she still has the **14 eyes**, in a jar. Fourteen. Never fifteen. If a Hag Eye is uncovered, Lorinda can see through it. Cloth stops it. She will not say why.
- **Her price:** an audience, and a favour she cannot ask plainly.

**How she plays as an ally**
- She appears at thresholds (doors, gates, bridges), already sitting, a thread across her fingers.
- Gives each PC a **nickname** and a thread bracelet (warm, hums).
- Speaks in riddles and "rules of the game" while any eye lives. The leash tugs if she says too much ([[Mother Laveeda#The leash tugs (Lorinda leaking through)]]).
- **Trust track (record in [[Campaign State]]):** ☐ a kindness ☐ her name said kindly ☐ a free knot ☐ the jar entrusted.

**Requests she can make (d6)**
1 Hold the jar for her. 2 Tell her what the Goddess looks like. 3 Tie a thread on a child. 4 Cut one thread, any thread. 5 Keep the Dance Queen safe. 6 Find out who stood between the Laoirse and the Favorite at the 502nd.

**Consequences**
- She is **not** frayed (Cauldron Souls stay 3). If she is freed later ([[The Freed Sisters]]), she is **unfrayed** and gives her gift.
- If the Minders learn the party befriended a hag: Wanted +5 ([[Wanted mechanics]]).
- Lorinda's dossier now reads: *the party is gentle with Laveeda.* She will use it.
