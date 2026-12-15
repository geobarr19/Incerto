---
statblock: true
tags:
  - monster
cr: "2"
ac: 13
hp: 33
speed: "30ft."
threat: standard
mood:
location:
known: false
summary:
image: images/cultist.png
cssclasses:
  - dnd
  - monster
  - threat-standard
atlas-template: monster-sheet-5e-2024-rules-ujdiwr
name: Cult Fanatic
type: Humanoid
hit_dice: 6d8+6
size: Medium
subtype: Any race
alignment: Any Alignment
stats:
  - 11
  - 14
  - 12
  - 10
  - 13
  - 14
initiative: 2
pb: 2
skills:
  - Deception: 4
  - Persuasion: 4
  - Religion: 2
passive_perception: 11
traits:
  - name: Dark Devotion
    desc: The fanatic has advantage on saving throws against being charmed or frightened.
spellcasting_ability: Wisdom
spell_save_dc: 11
spell_attack_bonus: 3
slots:
  - name: Level 1
    max: 4
    used: 1
  - name: Level 2
    max: 2
    used: 1
actions:
  - name: Multiattack
    desc: The fanatic makes two melee attacks.
  - name: Dagger (melee)
    range: 5ft.
    attack: "+4"
    damage: 1d4 + 2
    type: piercing
  - name: Dagger (ranged)
    range: 20/60ft.
    attack: "+4"
    damage: 1d4 + 2
    type: piercing
languages: Any One Language (Usually Common)
spells:
  - desc: "The fanatic has the following cleric spells prepared: • Cantrips (at will): light, sacred flame, thaumaturgy • 1st level (4 slots): command, inflict wounds, shield of faith • 2nd level (3 slots): hold person, spiritual weapon"
  - name: Light
    range: 40ft.
    desc: |-
      You touch one Large or smaller object that isn’t being worn or carried by someone else. Until the spell ends, the object sheds Bright Light in a 20-foot radius and Dim Light for an additional 20 feet. The light can be colored as you like.

      Covering the object with something opaque blocks the light. The spell ends if you cast it again.
    duration: 1h.
spells_innate: []
spells_cantrip:
  - desc: |-
      You touch one Large or smaller object that isn’t being worn or carried by someone else. Until the spell ends, the object sheds Bright Light in a 20-foot radius and Dim Light for an additional 20 feet. The light can be colored as you like.

      Covering the object with something opaque blocks the light. The spell ends if you cast it again.
    name: Light
    casting_time: 1A
    range: Touch
    components: V / M
    duration: 1h.
  - name: Sacred Flame
    casting_time: 1A
    range: 60ft.
    components: V / S
    duration: Instanteneous
    desc: |-
      Flame-like radiance descends on a creature that you can see within range. The target must succeed on a Dexterity saving throw or take 1d8 Radiant damage. The target gains no benefit from Half Cover or Three-Quarters Cover for this save.

      Cantrip Upgrade. The damage increases by 1d8 when you reach levels 5 (2d8), 11 (3d8), and 17 (4d8).
  - name: Thaumaturgy
    casting_time: 1A
    range: 30ft.
    components: V
    duration: Up to 1m.
    desc: |-
      You manifest a minor wonder within range. You create one of the effects below within range. If you cast this spell multiple times, you can have up to three of its 1-minute effects active at a time.

      **Altered Eyes.** You alter the appearance of your eyes for 1 minute.

      **Booming Voice**. Your voice booms up to three times as loud as normal for 1 minute. For the duration, you have Advantage on Charisma (Intimidation) checks.

      **Fire Play**. You cause flames to flicker, brighten, dim, or change color for 1 minute.

      **Invisible Hand**. You instantaneously cause an unlocked door or window to fly open or slam shut.

      **Phantom Sound**. You create an instantaneous sound that originates from a point of your choice within range, such as a rumble of thunder, the cry of a raven, or ominous whispers.

      **Tremors**. You cause harmless tremors in the ground for 1 minute.
spells_l1:
  - name: Command
    casting_time: 1A
    range: 30ft.
    components: V
    duration: Instantaneous
    desc: |-
      You speak a one-word command to a creature you can see within range. The target must succeed on a Wisdom saving throw or follow the command on its next turn. Choose the command from these options:

      Approach. The target moves toward you by the shortest and most direct route, ending its turn if it moves within 5 feet of you.

      Drop. The target drops whatever it is holding and then ends its turn.

      Flee. The target spends its turn moving away from you by the fastest available means.

      Grovel. The target has the Prone condition and then ends its turn.

      Halt. On its turn, the target doesn’t move and takes no action or Bonus Action.

      Using a Higher-Level Spell Slot. You can affect one additional creature for each spell slot level above 1.
  - name: Inflict Wounds
    casting_time: 1A
    range: Touch
    components: V / S
    duration: Instantaneous
    desc: |-
      A creature you touch makes a Constitution saving throw, taking 2d10 Necrotic damage on a failed save or half as much damage on a successful one.

      Using a Higher-Level Spell Slot. The damage increases by 1d10 for each spell slot level above 1.
  - name: Shield of Faith
    casting_time: 1BA
    range: 60ft.
    components: V / S / M
    material: a prayer scroll
    duration: C / up to 10m.
    desc: A shimmering field surrounds a creature of your choice within range, granting it a +2 bonus to AC for the duration.
spells_l2:
  - name: Hold Person
    casting_time: 1A
    range: 60ft.
    components: V / S / M
    material: a straight piece of iron
    duration: C / up to 1m.
    desc: |-
      Choose a Humanoid that you can see within range. The target must succeed on a Wisdom saving throw or have the Paralyzed condition for the duration. At the end of each of its turns, the target repeats the save, ending the spell on itself on a success.

      Using a Higher-Level Spell Slot. You can target one additional Humanoid for each spell slot level above 2.
  - name: Spiritual Weapon
    casting_time: 1BA
    range: 60ft.
    components: V / S
    duration: C / up to 1m.
    desc: |-
      You create a floating, spectral force that resembles a weapon of your choice and lasts for the duration.

      The force appears within range in a space of your choice, and you can immediately make one melee spell attack against one creature within 5 feet of the force. On a hit, the target takes Force damage equal to 1d8 plus your spellcasting ability modifier.

      As a Bonus Action on your later turns, you can move the force up to 20 feet and repeat the attack against a creature within 5 feet of it.

      Using a Higher-Level Spell Slot. The damage increases by 1d8 for every slot level above 2.
---

![[cultist.png|banner]]

## Encounter
1. He is sitting down in a forest weeping / murmiring, he doesn't seem scared of the players except they talk about Minders / Viktal, but talking about Mother calms him.

 
> [!weakness] Lines
> Κλάμα & Παράνοια (Βασική κατάσταση)
> - _«Όχι, όχι, δεν μπορούν να με βρουν εδώ... όχι. Η Μητέρα θα με προστατέψει. Δεν είμαι αιρετικός. Δεν έκανα τίποτα κακό.»_
> - _«Οι ρίζες δεν μιλάνε στους ξένους. Οι ρίζες κρατάνε μυστικά. Σσσς, ησυχία, ησυχία...»_
> - _«Γιατί κάνουν τόσο θόρυβο οι μπότες σας; Ακούει τα βαριά βήματα. Όλα ακούνε.»_
> - _«Έδωσα το μερίδιό μου. Τραγούδησα το τραγούδι. Γιατί κάνει ακόμα τόσο κρύο;»_
> 
> Όταν τρομάζει / Υποψιάζεται ότι τον πρόδωσαν (Minders / Viktal)
> - _«Όχι... μα αν μπορέσατε εσείς να με βρείτε, μπορούν κι εκείνοι. Εκείνοι σας έστειλαν. Όλα είναι δικό σας φταίξιμο!»_
> - _«Σας έστειλε κάποιος Φύλακας (Minder); Πείτε μου πως δεν κοιτάξατε μέσα στο σκοτάδι. Μην την αφήσετε να με δει απ’ τα μάτια σας.»_
> - _«Φέρατε λάσπη απ’ έξω. Φέρατε τη μυρωδιά του δρόμου. Θα τη μυρίσει πάνω σας.»_
> - _«Αν πείτε στο Βίκταλ πού κάθομαι, θα πω πως με σπρώξατε. Θα πω πως εσείς με χτυπήσατε πρώτοι.»_
> 
>  Όταν ηρεμεί ακούγοντας για τη «Μητέρα»
> - _«Η Μητέρα... ναι. Η Μητέρα ξέρει πότε πεινάς. Η Μητέρα σκεπάζει τα μικρά.»_
> - _«Είναι καλή όταν δεν λες ψέματα. Βάζει τα κακά πράγματα βαθιά στο χώμα.»_
> - _«Μην λες τ’ όνομά της δυνατά... απλώς σιγοτραγούδα το. Σαν νανούρισμα. Σαν να πας για ύπνο. Αυτό έκανα κι εγώ. Μόνο που μία άλλη φωνή απάντησε, όχι η Μητέρα. Μην τραγουδήσεις στο ποτάμι.»_
> - _(Με μια ξαφνική, ανατριχιαστική αλλαγή)_ _«Η Μητέρα αγαπάει όλα τα παιδιά της... ακόμα κι εκείνα που κομματιάζονται. Ειδικά εκείνα.»_