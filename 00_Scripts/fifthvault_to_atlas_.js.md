```js
/**
 * Fifth Vault  ->  Atlas VTT statblock sync   (QuickAdd user script, v12)
 *
 * - Reads the ```charsheet / ```vault-character / ```vault-vitals / ```vault-inventory
 *   blocks of a Fifth Vault character note. The source note's body is NEVER modified.
 * - IN_PLACE: the Atlas keys are written into the Fifth Vault note's own frontmatter, so one
 *   note is both the Fifth Vault character and the Atlas statblock. (IN_PLACE: false writes a
 *   separate linked note instead.)
 * - Only frontmatter keys this script manages are touched. Keys Fifth Vault already uses are
 *   never overwritten or deleted. Running it twice gives the same result.
 * - Anything that can't be moved to the sheet is listed in the Atlas `notes_2` field, inside a
 *   managed block (AC breakdown, rules to remember, quick reference, bonuses the sheet can't
 *   apply). Text you write in that field outside the block is kept. If there is nothing to
 *   list, the block is removed.
 * - A watcher re-syncs when something PERMANENT changes (level, items, equipped, spells,
 *   feats...) and ignores play state (HP, spent slots, used counters, hit dice).
 *   Run the macro once per session (or set it to "Run on plugin load") to start the watcher.
 * - Text for spells, items, feats and features is looked up in your vault first, then in the
 *   Open5e SRD, and shortened to what you need at the table (BRIEF).
 *
 * v12 changes
 *   - spellbook spells that aren't prepared (a Wizard knows far more than it prepares) are now
 *     listed in notes_2 under "Spellbook, not prepared", grouped by level, instead of vanishing
 *   - homebrew spells: the text is also read from the body of your vault note (and from a
 *     ```vault-spell block there), not only from its frontmatter
 *   - inventory: magic items (Spell Scroll...) no longer produce empty names, identical items
 *     are combined (Spell Scroll x4), names like "Wand of Burning Hands" keep their small words
 *
 * v11 changes
 *   - Fifth Vault doesn't say which spells a Paladin / Cleric has prepared, so the sheet now
 *     lists everything Fifth Vault lists under spells. The old saved `prepared_spells` list
 *     (which silently hid newly prepared spells such as Cure Wounds) is ignored and removed.
 *     Set USE_PREPARED_KEY to true to go back to picking spells by hand.
 *   - always-prepared subclass spells (Oath of Conquest: Command, Armor of Agathys) are
 *     granted spells: they are added on purpose. A granted spell with an unknown level is
 *     placed at level 1 and flagged in the pop-up. Armor of Agathys text is built in.
 *   - traits that only repeat an ability (Giant Ancestry = Stone's Endurance) and features of
 *     a higher level (Large Form at level 5) no longer appear in Reactions / Bonus Actions
 *   - empty text fields are no longer written (`senses: ""`); currency uses 0 instead of blanks
 *
 * v10 changes (spells)
 *   - spell names and prepared lists are compared without apostrophes / punctuation, so
 *     "Tasha's Hideous Laughter" now matches its id "tashas-hideous-laughter"
 *   - spells granted by species / feats / subclass (always prepared, free casts, bonus
 *     cantrips) are added even when Fifth Vault doesn't list them under `spells`; their level
 *     is read from the data, or from the SRD when missing
 *   - ONLY_PREPARED: true  = unprepared spellbook spells stay off the sheet (as before)
 *                    false = every known spell is listed, unprepared ones get `prepared: false`
 *   - after a manual sync a pop-up lists any spell that was left off, and why
 *
 * v9 changes: notes_2 trimmed to what the sheet can't show; numeric initiative / saves /
 *   spell attack; every creature size; empty `prepared` list ignored; weapon text refreshes
 *   with Weapon Mastery; currency has 5 slots (cp, sp, ep, gp, pp).
 *
 * SETUP: QuickAdd -> Manage Macros -> new macro -> add this file as a "User Script"
 *        -> add a Macro choice -> (optional) give it a hotkey.
 * USE:   open the Fifth Vault note and run it. If the active note is not a
 *        Fifth Vault character, ALL Fifth Vault characters in the vault are synced.
 */

// ───────────────────────── CONFIG ─────────────────────────
const CONFIG = {
  VERSION: "12",                                 // bump to force a full re-sync of every character
  IN_PLACE: true,                               // true = write into the Fifth Vault note itself; false = separate note
  AUTO_SYNC: true,                              // watch Fifth Vault notes and re-sync on permanent changes
  DEBOUNCE_MS: 2500,                            // wait this long after the last change before syncing
  BRIEF: true,                                  // shorten descriptions to what the player needs at the table
  MAX: { spell: 260, upcast: 110, feature: 240, feat: 260, item: 160, ability: 200 }, // max characters per kind of text
  BRIEF_KEY: "atlas_brief_v",                   // marker: existing long text is trimmed once, then left alone
  BRIEF_VERSION: "1",
  HASH_KEY: "atlas_sync_hash",                  // fingerprint of the permanent data (skips needless syncs)
  OWNED_KEY: "atlas_sync_keys",                 // keys written by this script (everything else is left alone)
  TARGET_FOLDER: "Atlas Characters",            // (IN_PLACE: false) "" = same folder as the source
  TARGET_SUFFIX: " (Atlas)",
  ATLAS_TEMPLATE: "character-sheet-dnd-focwhj",
  CURRENCY_ORDER: ["cp", "sp", "ep", "gp", "pp"], // order of Atlas `currency`; CHECK and edit
  PRESERVE_USAGE: true,                         // keep "used" counters you tracked in Atlas
  LINK_KEY: "fv_id",
  PREPARED_KEY: "prepared_spells",              // user-owned list when Fifth Vault doesn't say
  USE_PREPARED_KEY: false,                      // true = pick prepared spells by hand (saved in prepared_spells) when Fifth Vault doesn't say
  ONLY_PREPARED: true,                          // false = list every known / spellbook spell (unprepared ones get prepared: false)
  NOTES_KEY: "notes_2",                         // Atlas notes field
  KEY_SLOTS: "slots",                           // [{ name: "Level 1", max, used }]
  KEY_BONUS: "bonus_actions",                   // Atlas "Bonus actions"
  KEY_REACTION: "reactions",                    // Atlas "Reactions"
  KEY_OTHER: "other_actions",                   // Atlas "Other actions" (GUESSED key, edit if different)
  LEGACY_KEYS: { bonus: "tab_2_2", reaction: "tab_3_2", other: "tab_4_2" }, // old keys: migrated + removed
  FETCH_TEXT: true,                             // look up spell / item / feat / feature text online (Open5e SRD)
  VAULT_NOTE_LOOKUP: true,                      // first look for a vault note named after the spell/item/feat/feature
  OPEN5E: "https://api.open5e.com/v2/",
};
const spellTabKey = (level) => `tab_${level + 1}`; // Atlas key for spells of a given level
// ──────────────────────────────────────────────────────────

const SKILL_MARK = "◆";
const EXPERTISE_MARK = "❖";
const SIZE = { T: "Tiny", S: "Small", M: "Medium", L: "Large", H: "Huge", G: "Gargantuan" };
const SKILL_ABIL = { acrobatics: "DEX", "animal handling": "WIS", arcana: "INT", athletics: "STR", deception: "CHA",
  history: "INT", insight: "WIS", intimidation: "CHA", investigation: "INT", medicine: "WIS", nature: "INT",
  perception: "WIS", performance: "CHA", persuasion: "CHA", religion: "INT", "sleight of hand": "DEX",
  stealth: "DEX", survival: "WIS" };
const CASTING_TIME = {
  action: "1 Action", "bonus-action": "1 Bonus Action", reaction: "Reaction",
  "1minute": "1 Minute", "10minutes": "10 Minutes", "1hour": "1 Hour",
  "8hours": "8 Hours", "12hours": "12 Hours", "24hours": "24 Hours",
};
// name, category (S/M), kind (M/R), damage dice, damage type, properties, 2024 mastery
const WEAPONS = {
  club: ["Club","S","M","1d4","Bludgeoning","Light","Slow"],
  dagger: ["Dagger","S","M","1d4","Piercing","Finesse, Light, Thrown (20/60)","Nick"],
  greatclub: ["Greatclub","S","M","1d8","Bludgeoning","Two-Handed","Push"],
  handaxe: ["Handaxe","S","M","1d6","Slashing","Light, Thrown (20/60)","Vex"],
  javelin: ["Javelin","S","M","1d6","Piercing","Thrown (30/120)","Slow"],
  "light-hammer": ["Light Hammer","S","M","1d4","Bludgeoning","Light, Thrown (20/60)","Nick"],
  mace: ["Mace","S","M","1d6","Bludgeoning","","Sap"],
  quarterstaff: ["Quarterstaff","S","M","1d6","Bludgeoning","Versatile (1d8)","Topple"],
  sickle: ["Sickle","S","M","1d4","Slashing","Light","Nick"],
  spear: ["Spear","S","M","1d6","Piercing","Thrown (20/60), Versatile (1d8)","Sap"],
  "light-crossbow": ["Light Crossbow","S","R","1d8","Piercing","Ammunition (80/320), Loading, Two-Handed","Slow"],
  dart: ["Dart","S","R","1d4","Piercing","Finesse, Thrown (20/60)","Vex"],
  shortbow: ["Shortbow","S","R","1d6","Piercing","Ammunition (80/320), Two-Handed","Vex"],
  sling: ["Sling","S","R","1d4","Bludgeoning","Ammunition (30/120)","Slow"],
  battleaxe: ["Battleaxe","M","M","1d8","Slashing","Versatile (1d10)","Topple"],
  flail: ["Flail","M","M","1d8","Bludgeoning","","Sap"],
  glaive: ["Glaive","M","M","1d10","Slashing","Heavy, Reach, Two-Handed","Graze"],
  greataxe: ["Greataxe","M","M","1d12","Slashing","Heavy, Two-Handed","Cleave"],
  greatsword: ["Greatsword","M","M","2d6","Slashing","Heavy, Two-Handed","Graze"],
  halberd: ["Halberd","M","M","1d10","Slashing","Heavy, Reach, Two-Handed","Cleave"],
  lance: ["Lance","M","M","1d10","Piercing","Heavy, Reach, Two-Handed (unless mounted)","Topple"],
  longsword: ["Longsword","M","M","1d8","Slashing","Versatile (1d10)","Sap"],
  maul: ["Maul","M","M","2d6","Bludgeoning","Heavy, Two-Handed","Topple"],
  morningstar: ["Morningstar","M","M","1d8","Piercing","","Sap"],
  pike: ["Pike","M","M","1d10","Piercing","Heavy, Reach, Two-Handed","Push"],
  rapier: ["Rapier","M","M","1d8","Piercing","Finesse","Vex"],
  scimitar: ["Scimitar","M","M","1d6","Slashing","Finesse, Light","Nick"],
  shortsword: ["Shortsword","M","M","1d6","Piercing","Finesse, Light","Vex"],
  trident: ["Trident","M","M","1d8","Piercing","Thrown (20/60), Versatile (1d10)","Topple"],
  warhammer: ["Warhammer","M","M","1d8","Bludgeoning","Versatile (1d10)","Push"],
  "war-pick": ["War Pick","M","M","1d8","Piercing","Versatile (1d10)","Sap"],
  whip: ["Whip","M","M","1d4","Slashing","Finesse, Reach","Slow"],
  blowgun: ["Blowgun","M","R","1","Piercing","Ammunition (25/100), Loading","Vex"],
  "hand-crossbow": ["Hand Crossbow","M","R","1d6","Piercing","Ammunition (30/120), Light, Loading","Vex"],
  "heavy-crossbow": ["Heavy Crossbow","M","R","1d10","Piercing","Ammunition (100/400), Heavy, Loading, Two-Handed","Push"],
  longbow: ["Longbow","M","R","1d8","Piercing","Ammunition (150/600), Heavy, Two-Handed","Slow"],
};
// name, type (L/M/H/S), base AC, Dex cap (null = no cap, 0 = no Dex), stealth disadvantage, Str requirement
const ARMOR = {
  padded: ["Padded Armor","L",11,null,true,0],
  leather: ["Leather Armor","L",11,null,false,0],
  "studded-leather": ["Studded Leather Armor","L",12,null,false,0],
  hide: ["Hide Armor","M",12,2,false,0],
  "chain-shirt": ["Chain Shirt","M",13,2,false,0],
  "scale-mail": ["Scale Mail","M",14,2,true,0],
  breastplate: ["Breastplate","M",14,2,false,0],
  "half-plate": ["Half Plate Armor","M",15,2,true,0],
  "ring-mail": ["Ring Mail","H",14,0,true,0],
  "chain-mail": ["Chain Mail","H",16,0,true,13],
  splint: ["Splint Armor","H",17,0,true,15],
  plate: ["Plate Armor","H",18,0,true,15],
  shield: ["Shield","S",2,0,false,0],
};
const GEAR_ALIAS = { staff: "quarterstaff", "leather-armor": "leather", "padded-armor": "padded",
  "studded-leather-armor": "studded-leather", "hide-armor": "hide", "scale-mail-armor": "scale-mail",
  "splint-armor": "splint", "plate-armor": "plate", "half-plate-armor": "half-plate",
  "half-plate-armour": "half-plate", "chainmail": "chain-mail", "unarmed": "unarmed-strike" };
const MASTERY_TEXT = {
  Cleave: "if you hit with a melee attack, you can attack a second creature within 5 ft. of the first (once per turn); don't add your ability modifier to that damage unless it's negative.",
  Graze: "if your attack roll misses, the target takes damage equal to the ability modifier you used (same damage type).",
  Nick: "make the extra Light-weapon attack as part of the Attack action instead of as a Bonus Action (once per turn).",
  Push: "you can push a Large or smaller target up to 10 ft. straight away from you.",
  Sap: "target has Disadvantage on its next attack roll before the start of your next turn.",
  Slow: "target's Speed is reduced by 10 ft. until the start of your next turn.",
  Topple: "target makes a CON save (DC {dc}) or has the Prone condition.",
  Vex: "you have Advantage on your next attack roll against the target before the end of your next turn.",
};
const HANDLED_EFFECTS = /^(weapon_proficiency|armor_training|tool_proficiency|sense|spell_grant|feature_resource|speed|skill_proficiency|(ac|armor_class)(_bonus)?|.*(resist|vulnerab|immun).*)$/;
const NOTES_BEGIN = "<!-- fv-sync:begin -->";
const NOTES_END = "<!-- fv-sync:end -->";
// a few common non-SRD spells (always-prepared subclass spells...), used when neither your vault nor Open5e has them
const BUILTIN_SPELLS = {
  "armor of agathys": { level: 1, cost: "1 Action", range: "Self", duration: "1 hour",
    effect: "You gain 5 Temporary Hit Points. While you have them, any creature that hits you with a melee attack takes 5 Cold damage.",
    upcast: "Temporary Hit Points and Cold damage each increase by 5 for each spell slot level above 1." },
};
const MARTIAL_CLASSES = ["Barbarian", "Fighter", "Paladin", "Ranger", "Rogue"];
const SKIP_CLASS_FEATURE = /^(ability score improvement|epic boon.*|.*\bsubclass)$/i;
const SKIP_SPECIES_TRAIT = /^(size|creature type|languages?|speed)$/i;

// play state that must NOT trigger a re-sync (current HP, temp HP, used slots / counters, spent hit dice...)
const VOLATILE = /(^|_)(current|temp|temporary|used|spent|remaining|expended)(_|$)|^(death_saves|conditions|exhaustion|heroic_inspiration|inspiration)$/i;
const stable = (o) => {
  if (Array.isArray(o)) return o.map(stable);
  if (o && typeof o === "object") {
    return Object.fromEntries(Object.entries(o).filter(([k]) => !VOLATILE.test(k)).map(([k, v]) => [k, stable(v)]));
  }
  return o;
};
const hash53 = (str, seed = 0) => {
  let h1 = 0xdeadbeef ^ seed, h2 = 0x41c6ce57 ^ seed;
  for (let i = 0, ch; i < str.length; i++) {
    ch = str.charCodeAt(i);
    h1 = Math.imul(h1 ^ ch, 2654435761); h2 = Math.imul(h2 ^ ch, 1597334677);
  }
  h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909);
  h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909);
  return (4294967296 * (2097151 & h2) + (h1 >>> 0)).toString(36);
};

module.exports = async (params) => {
  const { app, obsidian, quickAddApi } = params;
  const { Notice, parseYaml, normalizePath, requestUrl } = obsidian;
  const missing = { spells: new Set(), items: new Set(), feats: new Set(), features: new Set(), grants: new Set() };

  // ───────── generic helpers ─────────
  const block = (text, lang) => {
    const m = text.match(new RegExp("```" + lang + "[ \\t]*\\r?\\n([\\s\\S]*?)\\r?\\n```"));
    if (!m) return null;
    try { return parseYaml(m[1]); } catch (e) { console.error(lang, e); return null; }
  };
  const isFVNote = (file) => !!app.metadataCache.getFileCache(file)?.frontmatter?.vc_ddb_id;
  const isEmpty = (v) => v === undefined || v === null || v === "";
  const clean = (o) => Object.fromEntries(Object.entries(o).filter(([, v]) => !isEmpty(v)));
  const signed = (n) => {
    if (isEmpty(n)) return undefined;
    const v = typeof n === "number" ? n : Number(String(n).trim());
    if (Number.isNaN(v)) return String(n);
    return v >= 0 ? `+${v}` : `${v}`;
  };
  const titleCase3 = (s) => s.charAt(0).toUpperCase() + s.slice(1).toLowerCase();
  const titleize = (id) => String(id).replace(/[-_]+/g, " ").replace(/\b\w/g, (c) => c.toUpperCase());
  const titleProper = (id) => titleize(id).replace(/(?<=\s)(Of|The|And|Or|In|To|On)\b/g, (w) => w.toLowerCase());
  const looksLikeId = (s) => /^[a-z0-9]+([-_][a-z0-9]+)+$/.test(String(s));
  const prettyName = (s) => (looksLikeId(s) ? titleProper(s) : String(s));
  const slug = (s) => String(s ?? "").toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "");
  const norm = (s) => String(s ?? "").toLowerCase().replace(/\(.*?\)/g, "").replace(/[’']/g, "")
    .replace(/[^a-z0-9]+/g, " ").trim();
  const idOf = (s) => { const k = slug(s); return GEAR_ALIAS[k] || k; };
  const tierOf = (lvl) => (lvl >= 17 ? 4 : lvl >= 11 ? 3 : lvl >= 5 ? 2 : 1);
  const resetLabel = (r) => (String(r).includes("short") ? "Short Rest" : "Long Rest");
  const sentence = (s) => { const t = String(s || "").trim(); return !t || /[.!?)]$/.test(t) ? t : t + "."; };
  const isStr = (x) => typeof x === "string" && x.trim();

  /** Merge generated entries into existing ones by `name`: hand-added fields are kept,
   *  generated fields refresh, a `desc` you wrote wins (unless __fresh), `used` is preserved. */
  const mergeByName = (fresh, old = [], { keepUsed = false } = {}) =>
    fresh.map((f0) => {
      const { __fresh, ...f } = f0;
      const o = Array.isArray(old) ? old.find((x) => x && x.name === f.name) : null;
      if (!o) return f;
      const merged = { ...o, ...clean(f) };
      if (!isEmpty(o.desc) && !__fresh) merged.desc = o.desc;
      if (keepUsed && CONFIG.PRESERVE_USAGE && typeof o.used === "number") {
        merged.used = Math.min(o.used, merged.max ?? o.used);
      }
      return merged;
    });
  const dedupeByName = (list) => {
    const seen = new Set();
    return list.filter((x) => { const k = norm(x.name); if (seen.has(k)) return false; seen.add(k); return true; });
  };

  /** All values stored under keys matching `re`, anywhere in an object tree. */
  const deepFind = (obj, re, out = [], depth = 0) => {
    if (!obj || typeof obj !== "object" || depth > 8) return out;
    for (const [k, v] of Object.entries(obj)) {
      if (re.test(k)) out.push(v);
      if (v && typeof v === "object") deepFind(v, re, out, depth + 1);
    }
    return out;
  };
  const namesFrom = (v) => {
    if (isEmpty(v)) return [];
    if (typeof v === "string") return [v];
    if (Array.isArray(v)) return v.flatMap(namesFrom);
    if (typeof v === "object") {
      const n = v.name ?? v.id ?? v.weapon;
      return n ? [String(n)] : Object.keys(v).filter((k) => v[k]);
    }
    return [];
  };
  /** [{ name, desc? }] from a list of strings / objects (feature lists in the Fifth Vault blocks). */
  const entriesFrom = (v) => {
    if (isEmpty(v)) return [];
    if (typeof v === "string") return [{ name: prettyName(v) }];
    if (Array.isArray(v)) return v.flatMap(entriesFrom);
    if (typeof v === "object") {
      const n = v.name ?? v.title ?? v.id;
      return n ? [{ name: prettyName(n), desc: v.desc ?? v.description ?? v.text ?? v.detail }] : [];
    }
    return [];
  };
  /** A subclass name from a string, an id ("oath-of-conquest") or an object ({ name }). */
  const subName = (x) => {
    if (isEmpty(x)) return null;
    if (typeof x === "string") return x.trim() ? prettyName(x.trim()) : null;
    if (typeof x === "object" && !Array.isArray(x)) return subName(x.name ?? x.title ?? x.label ?? x.id ?? x.key);
    return null;
  };
  const flatSub = (v) => [].concat(isEmpty(v) ? [] : v).map(subName).filter(Boolean);
  const resolveUses = (u) => {
    if (typeof u === "number") return u;
    if (typeof u === "string" && u.trim() !== "" && !Number.isNaN(Number(u))) return Number(u);
    if (u && typeof u === "object") for (const k of ["max", "value", "total", "current"]) if (typeof u[k] === "number") return u[k];
    return null;
  };
  const describeEffect = (e) => {
    if (typeof e === "string") return e;
    if (!e || typeof e !== "object") return String(e);
    const detail = e.detail ?? e.description ?? e.desc ?? e.value ?? e.amount ?? e.damage ?? e.skill ?? e.spell;
    const head = e.source || e.name || "";
    const what = e.type ? titleize(e.type) : "";
    const out = [head && `${head}:`, what, !isEmpty(detail) && `(${typeof detail === "object" ? JSON.stringify(detail) : detail})`]
      .filter(Boolean).join(" ");
    return out || JSON.stringify(e).slice(0, 140);
  };

  // ───────── short descriptions ─────────
  const spellFull = new Map(); // full spell text, kept only to read damage / attack / save before shortening
  /** Keep the first sentences that fit in `max` characters (never cuts a sentence in half unless one alone is too long). */
  const brief = (text, max) => {
    if (!CONFIG.BRIEF || isEmpty(text)) return text;
    const raw = String(text);
    if (raw.length <= max) return raw;
    const t = raw.replace(/\r/g, "").split("\n").filter((l) => !/^\s*\|/.test(l))
      .map((l) => l.replace(/^\s*(#+\s*|[-*•]\s+)/, "")).join(" ")
      .replace(/\*\*|__/g, "").replace(/\s+/g, " ").trim();
    if (t.length <= max) return t;
    let out = "";
    for (const sent of t.split(/(?<=[.!?])\s+(?=[A-Z])/)) {
      const next = out ? `${out} ${sent}` : sent;
      if (next.length > max) break;
      out = next;
    }
    if (out) return out;
    const cut = t.slice(0, max);
    const k = Math.max(cut.lastIndexOf("; "), cut.lastIndexOf(", "), cut.lastIndexOf(" "));
    return cut.slice(0, k > max * 0.5 ? k : max).replace(/[,;:\s]+$/, "") + "…";
  };
  /** Same for multi-paragraph item text: short paragraphs (weight, cost, stats) stay, one long paragraph is shortened. */
  const briefParas = (desc, max) => {
    if (!CONFIG.BRIEF || !isStr(desc)) return desc;
    let usedLong = false;
    const out = [];
    for (const p of String(desc).split(/\n{2,}/)) {
      if (p.length <= max) { out.push(p); continue; }
      if (usedLong) continue;
      usedLong = true;
      out.push(brief(p, max));
    }
    return out.join("\n\n");
  };
  /** One-time trim of text already stored on the note (runs once, then BRIEF_KEY marks it done). */
  const condenseData = (data) => {
    const M = CONFIG.MAX;
    const trim = (list, field, max) => { if (Array.isArray(list)) for (const x of list) if (x && isStr(x[field])) x[field] = brief(x[field], max); };
    for (const k of ["spellcasting", ...Array.from({ length: 9 }, (_, i) => spellTabKey(i + 1))]) {
      trim(data[k], "effect", M.spell); trim(data[k], "upcast", M.upcast);
    }
    trim(data.class_features, "desc", M.feature);
    trim(data.species_traits, "desc", M.feature);
    trim(data.feats, "desc", M.feat);
    for (const k of [CONFIG.KEY_BONUS, CONFIG.KEY_REACTION, CONFIG.KEY_OTHER]) { trim(data[k], "desc", M.ability); trim(data[k], "upcast", M.upcast); }
    if (Array.isArray(data.equipment)) for (const x of data.equipment) if (x && isStr(x.desc)) x.desc = briefParas(x.desc, M.item);
  };
  const featNames = (sheet, vc) => [...new Set([...(sheet.feats || []), ...(vc?.feats || [])]
    .map((f) => (typeof f === "string" ? prettyName(f) : f?.name ? prettyName(f.name) : null)).filter(isStr))];

  // ───────── vault + online lookups (spells, items, feats, features) ─────────
  const lookupCache = new Map();
  const cached = async (key, fn) => {
    if (!lookupCache.has(key)) lookupCache.set(key, await fn());
    return lookupCache.get(key);
  };

  let vaultIndex = null;
  const buildIndex = () => {
    vaultIndex = new Map();
    for (const f of app.vault.getMarkdownFiles()) {
      if (isFVNote(f)) continue;
      const fm = app.metadataCache.getFileCache(f)?.frontmatter;
      if (fm?.statblock) continue;
      for (const k of [f.basename, fm?.name, fm?.title, fm?.id, ...[].concat(fm?.aliases || [])]) {
        const n = norm(k);
        if (n && !vaultIndex.has(n)) vaultIndex.set(n, f);
      }
    }
  };
  /** { fm, body } of a vault note named after `name` (compendium / homebrew notes), or null. */
  const vaultEntry = async (name) => {
    if (!CONFIG.VAULT_NOTE_LOOKUP || !name) return null;
    if (!vaultIndex) buildIndex();
    const f = vaultIndex.get(norm(name));
    if (!f) return null;
    const fm = app.metadataCache.getFileCache(f)?.frontmatter || {};
    let body = "";
    try {
      body = (await app.vault.cachedRead(f)).replace(/^---\r?\n[\s\S]*?\r?\n---[ \t]*\r?\n?/, "").trim();
    } catch (e) { /* ignore */ }
    return { fm, body };
  };
  const fmText = (v) => {
    const t = v?.fm && (v.fm.desc ?? v.fm.description ?? v.fm.effect);
    return isEmpty(t) ? null : String(t);
  };
  /** The readable text of a compendium / homebrew note: drops the title heading, the "*Type | Source: X*" line,
   *  filler like "You gain the following benefits." and ```vault-* blocks (their benefit texts are pulled out). */
  const PLACEHOLDER = /^(imported from d&d beyond|write this (benefit|feature|text))/i;
  const cleanBody = (body, fm) => {
    const blocks = [];
    let t = String(body || "").replace(/\r/g, "")
      .replace(/`{3,}([\w-]*)[ \t]*\n([\s\S]*?)\n[ \t]*`{3,}/g, (_, lang, inner) => {
        if (lang === "vault-feat") {
          try {
            for (const b of parseYaml(inner)?.benefits || []) {
              const txt = String(b?.text ?? "").trim();
              if (!txt || PLACEHOLDER.test(txt) || /^you gain the following benefits?\.?$/i.test(txt)) continue;
              const nm = b.name && norm(b.name) !== norm(fm?.title ?? "") ? `${b.name}: ` : "";
              blocks.push(nm + txt);
            }
          } catch (e) { /* ignore */ }
        }
        return "\n";
      });
    t = t.replace(/<!--[\s\S]*?-->/g, "")
      .replace(/^\s*#{1,6}\s+.*$/gm, "")
      .replace(/^\s*\*[^*\n]*\|[^*\n]*Source:[^*\n]*\*\s*$/gmi, "")
      .replace(/^\s*---+\s*$/gm, "")
      .replace(/\[\[([^\]|]+)\|([^\]]+)\]\]/g, "$2").replace(/\[\[([^\]]+)\]\]/g, "$1");
    t = t.split("\n").filter((l) => !/^\s*you gain the following benefits?\.?\s*$/i.test(l)).join("\n");
    const out = [t.trim(), ...blocks].filter(Boolean).join("\n\n").trim();
    return out ? out.slice(0, 3000) : null;
  };
  const vaultBlock = (body, lang) => {
    const m = String(body || "").match(new RegExp("`{3,}" + lang + "[ \\t]*\\r?\\n([\\s\\S]*?)\\r?\\n[ \\t]*`{3,}"));
    if (!m) return null;
    try { return parseYaml(m[1]); } catch (e) { return null; }
  };
  const entryText = (v) => fmText(v) || (v?.body ? cleanBody(v.body, v.fm) : null);
  /** Text copied by an older version (raw note body with headings / source line / vault-feat block) is dropped so it regenerates clean. */
  const JUNK = /\|\s*Source:|`{3}|vault-(feat|spell|item)\b|Imported from D&D Beyond/i;
  const scrubExisting = (fm) => {
    const o = { ...fm };
    for (const [k, v] of Object.entries(o)) {
      if (!Array.isArray(v) || !v.some((x) => x && typeof x === "object")) continue;
      o[k] = v.map((x) => {
        if (!x || typeof x !== "object") return x;
        const y = { ...x };
        for (const f of ["desc", "effect"]) if (typeof y[f] === "string" && JUNK.test(y[f])) delete y[f];
        return y;
      });
    }
    return o;
  };

  async function open5e(endpoint, name) {
    if (!CONFIG.FETCH_TEXT) return null;
    const enc = encodeURIComponent(name);
    for (const q of [`name__iexact=${enc}`, `name__icontains=${enc}`]) {
      try {
        const r = await requestUrl({ url: `${CONFIG.OPEN5E}${endpoint}/?${q}&limit=20`, throw: false });
        if (r.status !== 200) continue;
        const hits = (r.json?.results || []).filter((s) => String(s.name).toLowerCase() === name.toLowerCase());
        if (!hits.length) continue;
        const docKey = (s) => String(s.document?.key ?? s.document ?? "");
        hits.sort((a, b) => (/2024/.test(docKey(b)) ? 1 : 0) - (/2024/.test(docKey(a)) ? 1 : 0));
        return hits[0];
      } catch (e) { console.warn("Open5e lookup failed", endpoint, name, e); }
    }
    return null;
  }

  const lookupSpell = (name) => cached("spell:" + name, async () => {
    let info = null;
    const v = await vaultEntry(name);
    const fm = v?.fm || {};
    const blk = vaultBlock(v?.body, "vault-spell") || {};
    const pick = (...ks) => {
      for (const k of ks) { const x = blk[k] ?? fm[k]; if (!isEmpty(x) && typeof x !== "object") return String(x); }
      return undefined;
    };
    const eff = fmText(v) || pick("description", "desc", "text", "effect") || (v?.body ? cleanBody(v.body, v.fm) : null);
    const kind = pick("damage_type", "damageType", "type");
    if (eff) info = clean({
      cost: pick("cost", "casting_time", "castingTime"), range: pick("range"), duration: pick("duration"), effect: eff,
      upcast: pick("upcast", "higher_level", "higherLevel", "at_higher_levels"), damage: pick("damage"),
      type: /^(spell|cantrip|abjuration|conjuration|divination|enchantment|evocation|illusion|necromancy|transmutation)$/i.test(kind || "") ? undefined : kind,
    });
    if (!info) {
      const s = await open5e("spells", name);
      if (s) info = clean({
        cost: CASTING_TIME[s.casting_time] ?? s.casting_time,
        range: s.range_text,
        duration: `${s.concentration ? "Concentration, " : ""}${s.duration ?? ""}`.replace(/, $/, ""),
        effect: s.desc, upcast: s.higher_level,
      });
    }
    if (!info && BUILTIN_SPELLS[norm(name)]) { const { level: _l, ...b } = BUILTIN_SPELLS[norm(name)]; info = clean(b); }
    if (info) {
      spellFull.set(name, info.effect);
      info = { ...info, effect: brief(info.effect, CONFIG.MAX.spell) };
      if (info.upcast) info.upcast = brief(info.upcast, CONFIG.MAX.upcast);
    }
    if (!info) missing.spells.add(name);
    return info;
  });

  const fmtCost = (c) => {
    const n = Number(c); if (!n) return "";
    return n >= 1 ? `${+n.toFixed(2)} GP` : n >= 0.1 ? `${+(n * 10).toFixed(1)} SP` : `${+(n * 100).toFixed(0)} CP`;
  };
  const fmtWeight = (w, unit) => { const n = Number(w); return n ? `${+n.toFixed(2)} ${unit || "lb"}.` : ""; };
  const lookupItem = (name) => cached("item:" + name, async () => {
    const eff = fmText(await vaultEntry(name));
    if (eff) return { desc: briefParas(eff, CONFIG.MAX.item) };
    const s = await open5e("items", name);
    return s ? { desc: brief(s.desc, CONFIG.MAX.item), weight: fmtWeight(s.weight, s.weight_unit), cost: fmtCost(s.cost) } : null;
  });
  const lookupFeat = (name) => cached("feat:" + name, async () => {
    const t = entryText(await vaultEntry(name));
    if (t) return brief(t, CONFIG.MAX.feat);
    const s = await open5e("feats", name);
    if (!s) { missing.feats.add(name); return null; }
    const body = s.desc || (s.benefits || []).map((b) => b.desc).filter(Boolean).join("\n");
    if (!body) { missing.feats.add(name); return null; }
    return brief(`${s.type ? s.type + ". " : ""}${body}`, CONFIG.MAX.feat);
  });

  // ───────── class / species / subclass features ─────────
  const levelOf = (f) => {
    const g = f.gained_at?.[0]?.level ?? f.level ?? f.gained_at_level;
    const n = Number(g);
    return g === undefined || g === null || Number.isNaN(n) ? null : n;
  };
  const classFeatureTable = (name, level) => cached(`classfeat:${name}:${level}`, async () => {
    const c = await open5e("classes", name);
    return (c?.features || [])
      .filter((f) => { const l = levelOf(f); return l !== null && l <= level && !SKIP_CLASS_FEATURE.test(String(f.name).trim()); })
      .map((f) => ({ name: f.name, desc: String(f.desc || "").trim() }));
  });
  const speciesTraits = (name) => cached(`species:${name}`, async () => {
    const s = await open5e("species", String(name).replace(/\s*\(.*\)\s*$/, ""));
    return (s?.traits || []).filter((t) => !SKIP_SPECIES_TRAIT.test(String(t.name).trim()))
      .map((t) => ({ name: t.name, desc: String(t.desc || "").trim() }));
  });

  async function gatherFeatures(sheet, vc, classes, level) {
    const out = { class: [], species: [] };
    const add = (list, f) => { const k = norm(f.name); if (k && !list.some((x) => norm(x.name) === k)) list.push({ ...f, desc: brief(f.desc, CONFIG.MAX.feature) }); };
    const textFor = async (f) => (!isEmpty(f.desc) ? String(f.desc) : entryText(await vaultEntry(f.name)));

    // 1. features Fifth Vault itself lists (names, sometimes text)
    const listedClass = [
      ...(vc?.classes || []).flatMap((c) => [...entriesFrom(c.features), ...entriesFrom(c.subclass?.features)]),
      ...entriesFrom(sheet.class_features), ...entriesFrom(sheet.features),
    ];
    for (const f of listedClass) {
      const d = await textFor(f);
      if (!d) missing.features.add(f.name);
      add(out.class, { name: f.name, desc: d || "" });
    }
    // 2. class + subclass features up to the character's level (vault note first, then SRD)
    for (const c of classes) {
      const lv = c.level ?? level;
      for (const nm of [c.name, c.sub].filter(Boolean)) {
        const table = await classFeatureTable(nm, lv);
        for (const f of table) add(out.class, { name: f.name, desc: (await textFor({ name: f.name })) || f.desc });
        if (nm === c.sub && !table.length && !(await vaultEntry(nm))) missing.features.add(`${nm} (subclass) features`);
      }
    }
    // 3. species traits
    const listedSpecies = [
      ...entriesFrom(vc?.race?.traits), ...entriesFrom(vc?.race?.features),
      ...entriesFrom(sheet.species_traits), ...entriesFrom(sheet.racial_traits), ...entriesFrom(sheet.traits),
    ];
    for (const f of listedSpecies) {
      const d = await textFor(f);
      if (!d) missing.features.add(f.name);
      add(out.species, { name: f.name, desc: d || "" });
    }
    for (const n of [vc?.race?.name || sheet.race, vc?.race?.subrace].filter(isStr)) {
      for (const t of await speciesTraits(n)) add(out.species, { name: t.name, desc: (await textFor({ name: t.name })) || t.desc });
    }
    return out;
  }

  // ───────── spells ─────────
  function detectPrepared(sheet, vc) {
    const names = new Set();
    let found = false;
    const add = (x) => { found = true; names.add(norm(typeof x === "string" ? x : x?.name ?? x?.id)); };
    // an EMPTY list means "not tracked" (known-spell casters), not "nothing prepared"
    if (Array.isArray(vc?.spells?.prepared) && vc.spells.prepared.length) vc.spells.prepared.forEach(add);
    if (Array.isArray(sheet?.prepared_spells) && sheet.prepared_spells.length) sheet.prepared_spells.forEach(add);
    for (const k of vc?.spells?.known || []) {
      if (k && typeof k === "object" && "prepared" in k) { found = true; if (k.prepared) add(k); }
    }
    return found ? names : null;
  }
  function chooseSpells(sheet, preparedSlugs) {
    const nameOf = (x) => (typeof x === "string" ? x : x?.name ?? x?.id ?? "");
    // spells granted by species / feats / subclass: always on the sheet
    const grants = [
      ...(sheet.granted_spells || []).map((g) => ({ name: nameOf(g), level: g.level })),
      ...(sheet.vault_bake?.effects || []).filter((e) => e.type === "spell_grant")
        .map((e) => ({ name: e.spell, level: e.level ?? (e.mode === "cantrip" ? 0 : undefined) })),
    ].filter((g) => isStr(g.name)).map((g) => ({ ...g, name: prettyName(g.name) }));
    const always = new Set(grants.map((g) => norm(g.name)));
    const isPrepared = (n) => !preparedSlugs || preparedSlugs.has(norm(n)) || always.has(norm(n));
    const filterOn = CONFIG.ONLY_PREPARED && !!preparedSlugs;

    const byLevel = {};
    for (const grp of sheet.spells || []) {
      byLevel[grp.level] = [...(byLevel[grp.level] || []), ...(grp.spells || []).map(nameOf).filter(isStr).map(prettyName)];
    }
    const levels = {}, skipped = [], skippedByLevel = {}, unprepared = new Set();
    for (let l = 1; l <= 9; l++) {
      const all = byLevel[l] || [];
      levels[l] = filterOn ? all.filter(isPrepared) : all;
      if (filterOn) { const sk = all.filter((n) => !isPrepared(n)); skipped.push(...sk); if (sk.length) skippedByLevel[l] = sk; }
      else if (preparedSlugs) all.filter((n) => !isPrepared(n)).forEach((n) => unprepared.add(norm(n)));
    }
    const cantrips = byLevel[0] || [];
    const placed = new Set([...cantrips, ...Object.values(levels).flat()].map(norm));
    const seenG = new Set();
    const pendingGrants = grants.filter((g) => {
      const k = norm(g.name);
      if (placed.has(k) || seenG.has(k)) return false;
      seenG.add(k);
      return true;
    });
    return { cantrips, levels, always, skipped, skippedByLevel, unprepared, pendingGrants };
  }
  async function askPrepared(options, preselected) {
    if (!quickAddApi?.checkboxPrompt || !options.length) return null;
    try { return await quickAddApi.checkboxPrompt(options, preselected); } catch { return null; }
  }
  /** damage / healing dice and type read from the spell text (fills only missing fields). */
  function finishSpell(e, spellMod) {
    if (isEmpty(e.effect)) return e;
    const out = { ...e };
    const src = spellFull.get(e.name) ?? e.effect;
    if (isEmpty(out.damage)) {
      const d = String(src).match(/(\d+d\d+)\s+([A-Za-z]+)\s+damage/);
      const h = String(src).match(/hit points equal to (\d+d\d+)/i);
      if (d) { out.damage = d[1]; out.type = d[2]; }
      else if (h) { out.damage = `${h[1]}${spellMod ? signed(spellMod) : ""}`; out.type = "Healing"; }
    }
    return out;
  }
  const scaleCantrip = (dice, level) => {
    const m = String(dice).match(/^(\d+)d(\d+)$/);
    if (!m) return dice;
    const mult = level >= 17 ? 4 : level >= 11 ? 3 : level >= 5 ? 2 : 1;
    return `${+m[1] * mult}d${m[2]}`;
  };

  // ───────── gear: equipment, weapon attacks, armor class, rules ─────────
  const fmtAtlasWeaponProf = (p) => (/^(simple|martial)$/i.test(p) ? `${p} Weapons` : p);
  function findMastery(sheet, vc) {
    const ids = new Set();
    for (const v of [...deepFind(vc, /master(y|ies|ed)/i), ...deepFind(sheet, /master(y|ies|ed)/i)]) {
      if (Array.isArray(v) || (v && typeof v === "object") || typeof v === "string") namesFrom(v).forEach((n) => ids.add(idOf(n)));
    }
    for (const a of sheet.attacks || []) if (a.mastery && !ids.has(idOf(a.name))) ids.add(idOf(a.name));
    return [...ids].filter((id) => WEAPONS[id]);
  }

  async function buildGear(sheet, vc, inv, existing) {
    const abil = Object.fromEntries((sheet.abilities || []).map((a) => [a.label, a]));
    const mod = (k) => abil[k]?.mod ?? 0;
    const pb = sheet.proficiency_bonus ?? 2;
    const wp = (sheet.proficiencies?.weapons || []).map((w) => w.toLowerCase());
    const ap = (sheet.proficiencies?.armor || []).map((a) => a.toLowerCase());
    const dex = mod("DEX");
    const mastered = new Set(findMastery(sheet, vc));
    const notes = [], actions = [], armorPieces = [];

    const isProf = (w) => wp.some((x) => x.startsWith(w[1] === "S" ? "simple" : "martial") || x === w[0].toLowerCase());
    const mkWeapon = (w, atk, dmg, dmg2) => {
      const [wn, , kind, , dtype, props, mastery] = w;
      const prof = isProf(w);
      const atkNum = parseInt(atk, 10) || 0;
      const dc = 8 + (atkNum - (prof ? pb : 0)) + pb;
      const isM = mastered.has(idOf(wn));
      const thrown = props.match(/Thrown \(([^)]+)\)/)?.[1];
      const ammo = props.match(/Ammunition \(([^)]+)\)/)?.[1];
      const rangeTxt = kind === "R" ? `${ammo} ft.` : thrown ? `${thrown} ft.` : /Reach/.test(props) ? "10 ft." : "5 ft.";
      const lead = kind === "R" ? "Ranged Weapon Attack" : thrown ? "Melee or Ranged Weapon Attack" : "Melee Weapon Attack";
      const mText = isM ? ` *${mastery}:* ${MASTERY_TEXT[mastery].replace("{dc}", dc)}` : "";
      return {
        name: wn, range: rangeTxt, attack: atk, damage: dmg, type: dtype,
        text: `*${lead}:* ${atk} to hit${kind === "R" || thrown ? `, range ${ammo || thrown} ft` : ""}. *Hit:* ${dmg} ${dtype} damage${dmg2 ? ` (${dmg2} two-handed)` : ""}.${mText}`,
        desc: `${props}${isM ? `${props ? ", " : ""}Mastery: ${mastery}` : ""}`,
        __fresh: true, // generated text: refresh it when your Weapon Mastery choices change
      };
    };
    const calc = (w) => {
      const [, , kind, dice, , props] = w;
      const m = kind === "R" ? dex : /Finesse/.test(props) ? Math.max(mod("STR"), dex) : mod("STR");
      const atk = signed(m + (isProf(w) ? pb : 0));
      const fmt = (d) => `${d}${m > 0 ? "+" + m : m < 0 ? m : ""}`;
      const v = props.match(/Versatile \((\d+d\d+)\)/)?.[1];
      return { atk, dmg: fmt(dice), dmg2: v ? fmt(v) : undefined };
    };

    // 1. attacks Fifth Vault lists (keeps its numbers), enriched from the weapon table
    const sheetAtt = sheet.attacks || [];
    const twoHand = Object.fromEntries(sheetAtt.filter((a) => /\(two-handed\)/i.test(a.name))
      .map((a) => [idOf(String(a.name).replace(/\s*\(two-handed\)\s*$/i, "")), a.damage]));
    const seen = new Set();
    for (const a of sheetAtt) {
      if (/\(two-handed\)/i.test(a.name)) continue;
      const id = idOf(a.name);
      seen.add(id);
      const atk = signed(a.attack_bonus ?? a.attack);
      const w = WEAPONS[id];
      if (w) {
        actions.push(mkWeapon(w, atk, a.damage ?? calc(w).dmg, twoHand[id] ?? (/Versatile/.test(w[5]) ? calc(w).dmg2 : undefined)));
      } else {
        const unarmed = id === "unarmed-strike";
        actions.push(clean({
          name: a.name, range: unarmed ? "5 ft." : a.range, attack: atk, damage: a.damage,
          type: a.damage_type || a.type || (unarmed ? "Bludgeoning" : undefined),
          text: unarmed || /melee/i.test(a.range || "") ? `*Melee Weapon Attack:* ${atk} to hit. *Hit:* ${a.damage} ${unarmed ? "Bludgeoning " : ""}damage.` : undefined,
        }));
      }
    }

    // 2. inventory: equipment list (+descriptions), armor, weapons not already listed
    const equipment = [];
    for (const it of inv?.items || []) {
      const id = idOf(it.content_item_id ?? it.base_content_item_id ?? it.magic_item_id ?? it.component_id ?? it.essence_id);
      const w = WEAPONS[id], a = ARMOR[id];
      const name = w?.[0] ?? a?.[0] ?? (isStr(it.custom_name) ? it.custom_name : isStr(it.name) ? it.name : null) ?? (id ? titleProper(id) : "Item");
      const entry = { name, quantity: it.quantity ?? 1, equipped: !!it.equipped, attuned: !!it.attuned };

      const old = (existing.equipment || []).find((x) => x?.name === name);
      if (isEmpty(old?.desc)) {
        let summary = "";
        if (w) summary = `${w[1] === "S" ? "Simple" : "Martial"} ${w[2] === "R" ? "Ranged" : "Melee"} Weapon\n${w[3]} ${w[4]} damage${w[5] ? `\nProperties: ${w[5]}` : ""}\nMastery: ${w[6]}`;
        if (a) {
          const lab = { L: "Light Armor", M: "Medium Armor", H: "Heavy Armor", S: "Shield" }[a[1]];
          summary = a[1] === "S" ? "Shield. +2 AC while wielded."
            : `${lab}. AC ${a[2]}${a[3] === null ? " + Dex modifier" : a[3] ? ` + Dex modifier (max ${a[3]})` : ""}.${a[4] ? "\nStealth: Disadvantage." : ""}${a[5] ? `\nRequires Strength ${a[5]}.` : ""}`;
        }
        const info = await lookupItem(name);
        const head = [info?.weight && `Weight: ${info.weight}`, info?.cost && `Cost: ${info.cost}`].filter(Boolean).join("\n");
        const apiDesc = !w && !a ? info?.desc : (info?.desc && info.desc.length > 40 ? info.desc : "");
        const desc = [head, [summary, apiDesc].filter(Boolean).join("\n\n")].filter(Boolean).join("\n\n");
        if (desc) entry.desc = desc; else missing.items.add(name);
      }
      equipment.push(entry);

      if (w && !seen.has(id)) {
        seen.add(id);
        const c = calc(w);
        actions.push(mkWeapon(w, c.atk, c.dmg, c.dmg2));
      }
      if (w && it.equipped && !isProf(w)) notes.push(`You aren't proficient with ${w[0]}: its attack bonus has no proficiency bonus.`);
      if (a) armorPieces.push({ a, equipped: !!it.equipped });
    }

    // 3. armor class, calculated from what is worn
    const clsStr = [sheet.classes, ...(vc?.classes || []).map((c) => c.name)].join(" ");
    const effAC = (a) => a[2] + (a[3] === 0 ? 0 : a[3] === null ? dex : Math.min(dex, a[3]));
    const worn = armorPieces.filter((p) => p.equipped);
    const body = worn.filter((p) => p.a[1] !== "S").map((p) => p.a).sort((x, y) => effAC(y) - effAC(x))[0];
    const hasShield = worn.some((p) => p.a[1] === "S");
    const acLines = [];
    let ac = null, speedPenalty = 0;

    if (body || hasShield) {
      let total, parts;
      if (body) {
        const dp = body[3] === 0 ? 0 : body[3] === null ? dex : Math.min(dex, body[3]);
        total = body[2] + dp;
        parts = [`${body[0]} ${body[2]}`];
        if (dp) parts.push(`Dex ${signed(dp)}`);
      } else if (/barbarian/i.test(clsStr)) {
        total = 10 + dex + mod("CON");
        parts = ["Unarmored Defense 10", `Dex ${signed(dex)}`, `Con ${signed(mod("CON"))}`];
      } else {
        total = 10 + dex;
        parts = ["Base 10", `Dex ${signed(dex)}`];
      }
      if (hasShield) { total += 2; parts.push("Shield +2"); }
      if (body && /"Defense"/.test(JSON.stringify([vc, sheet.feats]))) { total += 1; parts.push("Defense fighting style +1"); }
      for (const e of sheet.vault_bake?.effects || []) {
        if (!/^(ac|armor_class)(_bonus)?$/i.test(String(e.type))) continue;
        const n = Number(e.amount ?? e.value ?? e.bonus);
        if (n) { total += n; parts.push(`${e.source || e.name || "Bonus"} ${signed(n)}`); }
      }
      ac = total;
      acLines.push(`AC ${ac}: ${parts.join(", ")}.`);
      if (!isEmpty(sheet.ac) && sheet.ac !== ac) acLines.push(`Fifth Vault listed AC ${sheet.ac}; the sheet uses the calculated ${ac}.`);
    } else {
      ac = sheet.ac;
      acLines.push(`AC ${ac} (Fifth Vault's value; no armor or shield is equipped).`);
    }
    for (const p of armorPieces.filter((x) => !x.equipped)) {
      acLines.push(p.a[1] === "S" ? `Carried, not wielded: ${p.a[0]} (+2 AC if wielded).`
        : `Carried, not worn: ${p.a[0]} (AC ${effAC(p.a)} if worn).`);
    }

    // rules that come with worn armor
    if (body) {
      const [an, t, , , dis, strReq] = body;
      if (!ap.some((x) => x.startsWith({ L: "light", M: "medium", H: "heavy" }[t]))) {
        notes.push(`You aren't proficient with ${an}: Disadvantage on D20 Tests that use Strength or Dexterity, and you can't cast spells while wearing it.`);
      }
      if (dis) notes.push(`${an}: Disadvantage on Dexterity (Stealth) checks.`);
      if (strReq && (abil.STR?.score ?? 0) < strReq) {
        speedPenalty = 10;
        notes.push(`${an} needs Strength ${strReq} (yours is ${abil.STR?.score ?? "?"}): your Speed is 10 ft. lower (already applied to the sheet).`);
      }
    }
    if (hasShield && !ap.some((x) => x.startsWith("shield"))) {
      notes.push("You aren't proficient with Shields: Disadvantage on D20 Tests that use Strength or Dexterity, and you can't cast spells while wielding one.");
    }

    // identical items (four Spell Scrolls) become one line with a quantity
    const combined = [];
    for (const e of equipment) {
      const m = combined.find((x) => x.name === e.name && x.equipped === e.equipped && x.attuned === e.attuned);
      if (m) m.quantity += e.quantity; else combined.push(e);
    }
    const mastery = [...mastered].map((id) => ({ name: WEAPONS[id][0], desc: WEAPONS[id][6] }));
    return { equipment: combined, actions, mastery, notes, ac, acLines, speedPenalty,
      masteryMissing: !mastery.length && MARTIAL_CLASSES.includes((vc?.classes?.[0]?.name) || "") };
  }

  // ───────── classes / subclass ─────────
  function readClasses(sheet, vc, srcFm, existing) {
    const classes = vc?.classes?.length
      ? vc.classes.map((c) => ({
          name: c.name, level: c.level,
          sub: subName(c.subclass) ?? subName(c.subclass_name) ?? subName(c.subclassName) ?? subName(c.archetype) ?? null,
        }))
      : [{ name: String(sheet.classes || "").replace(/\s*\(.*\)\s*$/, "").trim(), level: sheet.level }];
    const level = sheet.level ?? classes.reduce((s, c) => s + (c.level || 0), 0);

    let subs = [
      ...classes.map((c) => c.sub),
      ...flatSub(sheet.subclasses), ...flatSub(sheet.subclass), ...flatSub(vc?.subclass),
      ...flatSub(srcFm?.subclass), ...flatSub(srcFm?.archetype),
      String(sheet.classes || "").match(/\(([^)]+)\)/)?.[1],
    ].filter(isStr);
    if (!subs.length) subs = [...deepFind(vc, /subclass|archetype/i), ...deepFind(sheet, /subclass|archetype/i)].flatMap(flatSub).filter(isStr);
    const subclass = [...new Map(subs.map((x) => [x.trim().toLowerCase(), x.trim()])).values()].join(" / ")
      || existing.subclass || "";
    const uniqueSubs = [...new Set(subs.map((s) => s.trim()))];
    if (uniqueSubs.length === 1 && !classes.some((c) => c.sub)) classes[0].sub = uniqueSubs[0];
    else if (!classes.some((c) => c.sub) && !subs.length && isStr(existing.subclass) && classes.length === 1) classes[0].sub = existing.subclass;
    return { classes, level, subclass, subclassFound: subs.length > 0 };
  }

  // ───────── conversion ─────────
  function build(sheet, vc, vitals, inv, existing, ctx, srcFm) {
    const out = {};
    const abil = Object.fromEntries((sheet.abilities || []).map((a) => [a.label, a]));
    const order = ["STR", "DEX", "CON", "INT", "WIS", "CHA"];
    const { classes, level, subclass } = ctx.cls;
    const spellMod = sheet.spellcasting?.mod;

    out.name = sheet.name;
    out.species = vc?.race?.subrace || vc?.race?.name || sheet.race;
    out.subspecies = vc?.race?.subrace || sheet.subspecies || null;
    if (sheet.background) out.background = sheet.background;
    out.class = classes.length === 1 ? classes[0].name : classes.map((c) => `${c.name} ${c.level}`).join(" / ");
    out.subclass = subclass || "";
    if (!ctx.cls.subclassFound && !existing.subclass) ctx.notes.todo.push("Subclass isn't in the Fifth Vault export: type it in the Subclass field.");

    out.level = level;
    if (vitals?.xp !== undefined) out.xp = vitals.xp;
    out.size = SIZE[vc?.size] || SIZE[vc?.race?.size] || "Medium";
    out.ac = ctx.gear.ac ?? sheet.ac;
    out.initiative = sheet.initiative; // plain number, like your Atlas examples
    const baseSpeed = sheet.speed ?? sheet.speeds?.walk;
    out.speed = typeof baseSpeed === "number" ? Math.max(0, baseSpeed - (ctx.gear.speedPenalty || 0)) : baseSpeed;
    out.pb = sheet.proficiency_bonus;
    out.hp = sheet.hp?.max;

    const hd = sheet.hit_dice || [];
    out.hit_dice = hd.map((h) => h.formula).join(" + ");
    const pool = hd.map((h) => {
      const m = String(h.formula).match(/(\d+)d(\d+)/);
      return m ? { name: `Hit Dice (d${m[2]})`, max: +m[1], used: 0, reset: "long-rest" } : null;
    }).filter(Boolean);
    out.hit_dice_pool = mergeByName(pool, existing.hit_dice_pool, { keepUsed: true });

    out.stats = order.map((k) => abil[k]?.score);
    out.saves = Object.fromEntries((sheet.saves || []).filter((s) => s.proficient).map((s) => [titleCase3(s.label), s.total]));
    const pbv = sheet.proficiency_bonus ?? 2;
    for (const s of sheet.skills || []) {
      const key = s.name.toLowerCase().replace(/[^a-z]+/g, "_") + "_prof";
      // expertise: Fifth Vault's flag, or the math (total bonus = ability mod + 2 x proficiency)
      const total = Number(s.total ?? s.bonus ?? s.modifier);
      const am = abil[SKILL_ABIL[s.name.toLowerCase()]]?.mod;
      const byMath = s.proficient && Number.isFinite(total) && typeof am === "number" && total === am + 2 * pbv;
      const expert = s.expertise || /expert/i.test(String(s.proficiency ?? s.proficiency_level ?? "")) || s.proficiency === 2 || byMath;
      out[key] = expert ? EXPERTISE_MARK : s.proficient ? SKILL_MARK : null;
    }
    out.passive_perception = sheet.passives?.perception;
    out.passive_investigation = sheet.passives?.investigation;
    out.passive_insight = sheet.passives?.insight;

    out.senses = (sheet.senses || []).map((s) => `${titleCase3(s.name)} ${s.range} ft.`).join(", ");
    out.languages = (sheet.proficiencies?.languages || []).join(", ");
    out.armor_training = (sheet.proficiencies?.armor || []).join(", ");
    out.weapon_proficiencies = (sheet.proficiencies?.weapons || []).map(fmtAtlasWeaponProf).join(", ");
    if ((sheet.proficiencies?.tools || []).length) out.tool_proficiencies = sheet.proficiencies.tools.join(", ");

    // resistances / immunities (only written when found)
    const defs = { damage_resistances: new Set(), damage_vulnerabilities: new Set(), damage_immunities: new Set(), condition_immunities: new Set() };
    for (const e of sheet.vault_bake?.effects || []) {
      const t = String(e.type);
      const v = e.damage ?? e.damageType ?? e.condition ?? e.value ?? e.name;
      if (isEmpty(v)) continue;
      if (/resist/i.test(t)) defs.damage_resistances.add(titleize(v));
      else if (/vulnerab/i.test(t)) defs.damage_vulnerabilities.add(titleize(v));
      else if (/immun/i.test(t)) (/condition/i.test(t) || e.condition ? defs.condition_immunities : defs.damage_immunities).add(titleize(v));
    }
    for (const [k, set] of Object.entries(defs)) if (set.size) out[k] = [...set].join(", ");

    // ───── counters ─────
    const resources = [];
    for (const r of sheet.class_resources || []) {
      const n = resolveUses(r.uses);
      if (n === null) ctx.notes.todo.push(`Set the number of uses for "${r.name}" (Fifth Vault's value couldn't be read).`);
      resources.push({ name: r.name, max: n ?? 1, used: 0, reset: String(r.resets || "long_rest").replace(/_/g, "-") });
    }
    const ranks = sheet.short_rest_slot_ranks;
    if (Array.isArray(ranks) && ranks.length) {
      const tally = {};
      for (const r of ranks) {
        const rank = typeof r === "object" ? r.rank ?? r.level : r;
        tally[rank] = (tally[rank] || 0) + (typeof r === "object" ? (r.count ?? r.slots ?? 1) : 1);
      }
      for (const [rank, n] of Object.entries(tally)) resources.push({ name: `Pact Magic Slots (Level ${rank})`, max: n, used: 0, reset: "short-rest" });
    }
    out.class_resources = mergeByName(resources, existing.class_resources, { keepUsed: true });

    // ───── features / traits (and which of them are actions) ─────
    const classKeys = classes.map((c) => slug(c.name));
    const isClassEffect = (e) => !e.source || classKeys.some((k) => String(e.sourceFeatureId || "").startsWith(k));
    const speciesRes = new Set((sheet.vault_bake?.effects || [])
      .filter((e) => e.type === "feature_resource" && !isClassEffect(e)).map((e) => e.name));

    const features = [];
    if (sheet.spellcasting) {
      features.push({ name: "Spellcasting", __fresh: true,
        desc: `Spellcasting ability is ${sheet.spellcasting.ability} (spell save DC ${sheet.spellcasting.dc}, spell attack ${signed(sheet.spellcasting.attack)}).` });
    }
    const abilities = []; // things that can be used: { name, text, uses }
    for (const r of sheet.class_resources || []) {
      const extra = r.short_rest_regain ? ` Regain ${r.short_rest_regain} use on a Short Rest.` : "";
      const n = resolveUses(r.uses);
      if (!speciesRes.has(r.name)) features.push({ name: r.name, __fresh: !!extra, desc: `${brief(sentence(r.detail), CONFIG.MAX.feature)}${extra}`.trim() });
      abilities.push({ name: r.name, text: r.detail || "", uses: n === null ? "" : `${n} / ${resetLabel(r.resets)}` });
    }
    // class + subclass features found in the vault / SRD
    const haveF = new Set(features.map((f) => norm(f.name)));
    for (const f of ctx.featureInfo.class) {
      if (haveF.has(norm(f.name))) continue;
      haveF.add(norm(f.name));
      features.push({ name: f.name, desc: f.desc || "" });
    }
    out.class_features = mergeByName(features, existing.class_features);

    const traits = [];
    const bySource = {};
    for (const e of sheet.vault_bake?.effects || []) {
      if (isClassEffect(e)) continue;
      const g = (bySource[e.source] ||= { parts: [], spells: [] });
      if (e.type === "sense") g.parts.push(`${titleCase3(e.sense)} ${e.range} ft.`);
      else if (e.type === "speed") g.parts.push(`Speed ${e.amount} ft.`);
      else if (e.type === "skill_proficiency") g.parts.push(`Proficiency: ${titleize(e.skill)}`);
      else if (e.type === "tool_proficiency") g.parts.push(`Proficiency: ${titleize(e.tool)}`);
      else if (e.type === "weapon_proficiency" || e.type === "armor_training") g.parts.push(`Proficiency: ${titleize(e.category)} ${e.type === "armor_training" ? "armor" : "weapons"}`);
      else if (e.type === "spell_grant") g.spells.push(`${e.spell}${e.mode === "cantrip" ? " (cantrip)" : ""}`);
      else if (e.type === "feature_resource") {
        const own = (sheet.class_resources || []).find((r) => r.name === e.name);
        const n = resolveUses(e.uses) ?? resolveUses(own?.uses);
        const uses = n === null ? "" : ` (${n} / ${resetLabel(e.resets)})`;
        const detail = String(e.detail || "");
        g.parts.push(`${detail.toLowerCase().startsWith(String(e.name).toLowerCase()) ? "" : e.name + ": "}${sentence(detail).replace(/\.$/, "")}${uses}`);
        if (!abilities.some((x) => x.name === e.name)) abilities.push({ name: e.name, text: detail, uses: n === null ? "" : `${n} / ${resetLabel(e.resets)}` });
      }
    }
    for (const [src, g] of Object.entries(bySource)) {
      const spells = g.spells.length ? `Spells: ${[...new Set(g.spells)].join(", ")}` : "";
      const desc = [...g.parts, spells].filter(Boolean).join("; ");
      if (desc) traits.push({ name: src, __fresh: true, desc: brief(sentence(desc), CONFIG.MAX.feature) });
    }
    const haveT = new Set(traits.map((t) => norm(t.name)));
    for (const f of ctx.featureInfo.species) {
      if (haveT.has(norm(f.name))) continue;
      haveT.add(norm(f.name));
      traits.push({ name: f.name, desc: f.desc || "" });
    }
    out.species_traits = mergeByName(traits, existing.species_traits);
    out.feats = mergeByName(featNames(sheet, vc).map((f) => ({ name: f, desc: ctx.featInfo[f] || "" })), existing.feats);

    // ───── spells ─────
    if (sheet.spellcasting) {
      out.spellcasting_ability = titleCase3(sheet.spellcasting.ability);
      out.spell_save_dc = sheet.spellcasting.dc;
      out.spell_attack_bonus = sheet.spellcasting.attack; // plain number, like your Atlas examples
    }
    const grantSrc = Object.fromEntries((sheet.granted_spells || []).map((g) => [norm(g.name), g.source]));
    const usesText = (n) => {
      const r = (sheet.class_resources || []).find((x) => slug(x.name).includes(slug(n)) || (grantSrc[norm(n)] && slug(x.name) === slug(grantSrc[norm(n)])));
      const u = r && resolveUses(r.uses);
      return r && u !== null ? `${u} / ${resetLabel(r.resets)} (free)` : undefined;
    };
    const entry = (n) => clean({ name: n, source: grantSrc[norm(n)], uses: usesText(n), prepared: ctx.chosen.unprepared.has(norm(n)) ? false : undefined, ...(ctx.spellInfo[n] || {}) });
    const finish = (list) => list.map((e) => finishSpell(e, spellMod));
    const cantrips = finish(mergeByName(ctx.chosen.cantrips.map(entry), existing.spellcasting));
    out.spellcasting = cantrips;
    const leveled = [];
    for (let l = 1; l <= 9; l++) {
      const key = spellTabKey(l);
      const list = ctx.chosen.levels[l].length ? finish(mergeByName(ctx.chosen.levels[l].map(entry), existing[key])) : [];
      out[key] = list.length ? list : null;
      leveled.push(...list.map((e) => ({ ...e, __level: l })));
    }

    // spell slots: one `slots` list, names "Level 1", "Level 2", ...
    const exSlots = [
      ...(Array.isArray(existing[CONFIG.KEY_SLOTS]) ? existing[CONFIG.KEY_SLOTS] : []),
      ...Array.from({ length: 9 }, (_, i) => {
        const o = existing[`slots_l${i + 1}`]?.[0];
        return o ? { name: `Level ${i + 1}`, used: o.used } : null;
      }).filter(Boolean),
    ];
    const slotList = [];
    for (let l = 1; l <= 9; l++) {
      const max = sheet.spell_slots?.[String(l)] ?? 0;
      if (max > 0) slotList.push({ name: `Level ${l}`, max, used: 0 });
      out[`slots_l${l}`] = null; // old per-level keys are removed
    }
    out[CONFIG.KEY_SLOTS] = slotList.length ? mergeByName(slotList, exSlots, { keepUsed: true }) : null;

    // ───── actions / bonus actions / reactions / other ─────
    const act = (t) => /\bReaction\b/i.test(t) ? "reaction" : /\bBonus Action\b/i.test(t) ? "bonus"
      : /\b(No Action|Free Action)\b/i.test(t) ? "other" : /\b(Magic action|Action)\b/i.test(t) ? "action" : null;
    const classify = (text) => {
      const t = String(text || "").slice(0, 250);
      const b = t.search(/Bonus Action/), r = t.search(/\bReaction\b/);
      if (b === -1 && r === -1) return null;
      if (r === -1) return "bonus";
      if (b === -1) return "reaction";
      return b < r ? "bonus" : "reaction";
    };
    const costOf = { reaction: "Reaction", bonus: "1 Bonus Action", action: "1 Action", other: "Free" };
    const tabs = { action: [], bonus: [], reaction: [], other: [] };

    for (const ab of abilities) {
      const t = act(ab.text);
      if (t) tabs[t].push(clean({ name: ab.name, cost: costOf[t], uses: ab.uses, desc: brief(ab.text, CONFIG.MAX.ability) }));
    }
    for (const sp of [...cantrips, ...leveled]) {
      const t = /reaction/i.test(sp.cost || "") ? "reaction" : /bonus/i.test(sp.cost || "") ? "bonus" : null;
      if (t) {
        const { __level, ...e } = sp;
        tabs[t].push(clean({ name: e.name, cost: e.cost, range: e.range, damage: e.damage, type: e.type, uses: e.uses,
          upcast: e.upcast, desc: e.effect }));
      }
    }
    // features whose own text says they use a Bonus Action / Reaction
    for (const f of [...out.class_features, ...out.species_traits]) {
      if (!f?.name || f.name === "Spellcasting" || abilities.some((a) => norm(a.name) === norm(f.name))) continue;
      if (abilities.some((a) => norm(f.desc).startsWith(norm(a.name)))) continue; // trait that just repeats an ability (Giant Ancestry -> Stone's Endurance)
      const gate = String(f.desc || "").match(/\b(?:starting at|at|from) (?:character )?level (\d+)/i);
      if (gate && +gate[1] > level) continue; // not available yet (Large Form at level 5)
      const t = classify(f.desc);
      if (t) tabs[t].push(clean({ name: f.name, cost: costOf[t], desc: f.desc }));
    }
    // damaging cantrips go on the Actions tab with their attack / save
    const sa = sheet.spellcasting?.attack, dc = sheet.spellcasting?.dc;
    for (const sp of cantrips) {
      if (isEmpty(sp.effect) || isEmpty(sp.damage) || sp.type === "Healing") continue;
      const dmg = scaleCantrip(sp.damage, level);
      const atk = String(spellFull.get(sp.name) ?? sp.effect).match(/(ranged|melee) spell attack/i);
      const save = String(spellFull.get(sp.name) ?? sp.effect).match(/(Strength|Dexterity|Constitution|Intelligence|Wisdom|Charisma) saving throw/i);
      if (atk) {
        tabs.action.push(clean({ name: sp.name, range: sp.range, attack: signed(sa), damage: dmg, type: sp.type,
          text: `*${titleCase3(atk[1])} Spell Attack:* ${signed(sa)} to hit. *Hit:* ${dmg} ${sp.type} damage.`,
          desc: `Cantrip, ${sheet.spellcasting?.ability} spellcasting.` }));
      } else if (save) {
        const ab3 = save[1].slice(0, 3).toUpperCase();
        tabs.action.push(clean({ name: sp.name, range: sp.range, attack: `${ab3} Saving Throw`, damage: dmg, type: sp.type,
          text: `*${save[1]} Saving Throw:* DC ${dc}. *Failure:* ${dmg} ${sp.type} damage.`,
          desc: `Cantrip, ${sheet.spellcasting?.ability} spellcasting.` }));
      }
    }
    const actionList = [...ctx.gear.actions, ...tabs.action];
    out.actions = actionList.length ? mergeByName(actionList, existing.actions) : null;

    // previous versions used tab_2_2 / tab_3_2 / tab_4_2: carry their custom text over, drop generated filler
    const legacy = (key) => (Array.isArray(existing[key]) ? existing[key] : []).map((x) => {
      const y = { ...x };
      if (/^(Level \d+ spell\.|Cantrip\.)$/.test(String(y.desc || "")) || y.desc === y.text) delete y.desc;
      delete y.text;
      return y;
    });
    const prev = (key, legacyKey) => [...(Array.isArray(existing[key]) ? existing[key] : []), ...legacy(legacyKey)];
    const put = (key, legacyKey, list) => {
      const l = dedupeByName(list);
      out[key] = l.length ? mergeByName(l, prev(key, legacyKey)) : null;
    };
    put(CONFIG.KEY_BONUS, CONFIG.LEGACY_KEYS.bonus, tabs.bonus);
    put(CONFIG.KEY_REACTION, CONFIG.LEGACY_KEYS.reaction, tabs.reaction);
    put(CONFIG.KEY_OTHER, CONFIG.LEGACY_KEYS.other, tabs.other);
    const current = new Set([CONFIG.KEY_BONUS, CONFIG.KEY_REACTION, CONFIG.KEY_OTHER]);
    for (const k of Object.values(CONFIG.LEGACY_KEYS)) if (!current.has(k)) out[k] = null;

    // ───── gear ─────
    out.weapon_mastery = ctx.gear.mastery.length ? mergeByName(ctx.gear.mastery, existing.weapon_mastery) : null;
    out.equipment = ctx.gear.equipment.length ? mergeByName(ctx.gear.equipment, existing.equipment) : null;

    const c = inv?.currency || {};
    out.currency = CONFIG.CURRENCY_ORDER.map((k) => c[k] || 0);
    out.statblock = true;
    out["atlas-template"] = CONFIG.ATLAS_TEMPLATE;

    return {
      data: out,
      once: {
        image: sheet.image, alignment: "",
        heroic_inspiration: [{ name: "Heroic Inspiration", max: 1, used: 0 }],
        hit_dice_spent: 0,
      },
      unmapped: [...new Set([
        ...(sheet.vault_bake?.effects || []).filter((e) => !HANDLED_EFFECTS.test(String(e.type))).map(describeEffect),
        ...(sheet.feature_effects || []).map(describeEffect),
      ])],
    };
  }

  // ───────── notes (only what the sheet can't show) ─────────
  function buildNotes({ sheet, gear, ctx, unmapped, conflicts = [] }) {
    const L = [];
    const sec = (title, lines) => { if (lines.length) L.push("", `### ${title}`, ...lines); };

    sec("Armor Class", gear.acLines.map((x) => `- ${x}`));
    sec("Rules to remember", gear.notes.map((x) => `- ${x}`));

    const quick = [];
    const tools = sheet.proficiencies?.tools || [];
    if (tools.length) quick.push(`- **Tool proficiencies:** ${tools.join(", ")}`);
    const prepared = [...ctx.chosen.cantrips, ...Object.values(ctx.chosen.levels).flat()];
    if (prepared.length) quick.push(`- **Spells on the sheet:** ${prepared.join(", ")}`);
    if (gear.mastery.length) quick.push(`- **Weapon Mastery:** ${gear.mastery.map((m) => `${m.name} (${m.desc})`).join(", ")}`);
    sec("Quick reference (not shown on the sheet face)", quick);
    sec("Spellbook, not prepared", Object.entries(ctx.chosen.skippedByLevel || {}).map(([l, names]) => `- Level ${l}: ${names.join(", ")}`));

    sec("Bonuses the sheet can't apply for you", unmapped.map((x) => `- ${x}`));
    sec("Left as Fifth Vault has them", conflicts.map((k) => `- \`${k}\` is already used by Fifth Vault on this note, so the sync did not overwrite it.`));

    return L.join("\n").trim();
  }
  /** Replaces the managed block with `md`. Text outside the block is yours and is kept.
   *  If `md` is empty the block is removed. Returns "" when nothing is left. */
  const mergeNotes = (old, md) => {
    const o = typeof old === "string" ? old : "";
    const i = o.indexOf(NOTES_BEGIN), j = o.indexOf(NOTES_END);
    const hasBlock = i !== -1 && j > i;
    if (!md) {
      return hasBlock ? `${o.slice(0, i).trimEnd()}\n\n${o.slice(j + NOTES_END.length).trimStart()}`.trim() : o.trim();
    }
    const blockText = `${NOTES_BEGIN}\n${md}\n${NOTES_END}`;
    if (hasBlock) return o.slice(0, i) + blockText + o.slice(j + NOTES_END.length);
    return o.trim() ? `${o.trimEnd()}\n\n${blockText}` : blockText;
  };

  // ───────── sync one note ─────────
  /** Returns true when the note was written. force=false skips notes whose permanent data didn't change. */
  async function syncOne(srcFile, { force = true, interactive = true } = {}) {
    for (const s of Object.values(missing)) s.clear();
    lookupCache.clear();
    spellFull.clear();
    vaultIndex = null; // vault notes may have been edited since the last run
    const inPlace = CONFIG.IN_PLACE;

    const text = await app.vault.read(srcFile);
    const sheet = block(text, "charsheet");
    if (!sheet) { if (interactive) new Notice(`No charsheet block in ${srcFile.basename}`); return false; }
    const vc = block(text, "vault-character");
    const vitals = block(text, "vault-vitals");
    const inv = block(text, "vault-inventory");
    const srcFm = app.metadataCache.getFileCache(srcFile)?.frontmatter || {};
    const id = sheet.ddb_id || srcFm.vc_ddb_id || srcFile.path;

    let target = inPlace ? srcFile : app.vault.getMarkdownFiles().find(
      (f) => app.metadataCache.getFileCache(f)?.frontmatter?.[CONFIG.LINK_KEY] === id);
    const existing = scrubExisting((target && app.metadataCache.getFileCache(target)?.frontmatter) || {});

    // permanent-data fingerprint: unchanged => nothing to do (HP, spent slots etc. are ignored)
    const hash = hash53(JSON.stringify(stable({
      v: CONFIG.VERSION, sheet, vc, inv, xp: vitals?.xp, sub: srcFm.subclass,
      prepared: existing[CONFIG.PREPARED_KEY], img: srcFm.image,
    })));
    if (!force && existing[CONFIG.HASH_KEY] === hash) return false;
    sheet.image = srcFm.image;

    // 1. prepared spells
    let preparedSlugs = detectPrepared(sheet, vc);
    let preparedSource = preparedSlugs ? "sheet" : null;
    let preparedNames = null;
    if (CONFIG.USE_PREPARED_KEY && !preparedSlugs && Array.isArray(existing[CONFIG.PREPARED_KEY])) {
      preparedNames = existing[CONFIG.PREPARED_KEY];
      preparedSlugs = new Set(preparedNames.map(norm));
      preparedSource = "atlas";
    }
    if (CONFIG.USE_PREPARED_KEY && !preparedSlugs && interactive) {
      const all = chooseSpells(sheet, null);
      const options = Object.values(all.levels).flat();
      const picked = await askPrepared(options, options.filter((n) => all.always.has(norm(n))));
      if (picked) { preparedNames = picked; preparedSlugs = new Set(picked.map(norm)); preparedSource = "new"; }
    }
    const chosen = chooseSpells(sheet, preparedSlugs);
    // spells granted by species / feats / subclass that Fifth Vault doesn't list under `spells`
    for (const g of chosen.pendingGrants) {
      let lvl = g.level;
      if (lvl === undefined || lvl === null) { const n = Number((await vaultEntry(g.name))?.fm?.level); if (Number.isFinite(n)) lvl = n; }
      if (lvl === undefined || lvl === null) lvl = BUILTIN_SPELLS[norm(g.name)]?.level ?? null;
      if (lvl === undefined || lvl === null) lvl = (await cached("spell-level:" + g.name, () => open5e("spells", g.name)))?.level ?? null;
      lvl = lvl === null || lvl === undefined ? null : Number(lvl);
      if (!Number.isInteger(lvl) || lvl < 0 || lvl > 9) { lvl = 1; missing.grants.add(g.name); } // level unknown: guess 1 and say so
      const list = lvl === 0 ? chosen.cantrips : chosen.levels[lvl];
      if (!list.some((n) => norm(n) === norm(g.name))) list.push(g.name);
    }

    // 2. classes, subclass, features, spell / feat text (only what's still missing)
    const cls = readClasses(sheet, vc, srcFm, existing);
    const featureInfo = await gatherFeatures(sheet, vc, cls.classes, cls.level);

    const spellInfo = {};
    const haveEffect = (n) => [existing.spellcasting, ...Array.from({ length: 9 }, (_, i) => existing[spellTabKey(i + 1)])]
      .some((l) => Array.isArray(l) && l.some((x) => x?.name === n && !isEmpty(x.effect)));
    for (const n of [...chosen.cantrips, ...Object.values(chosen.levels).flat()]) {
      if (haveEffect(n)) continue;
      const info = await lookupSpell(n);
      if (info) spellInfo[n] = info;
    }
    const featInfo = {};
    for (const f of featNames(sheet, vc)) {
      if ((existing.feats || []).some((x) => x?.name === f && !isEmpty(x.desc))) continue;
      const d = await lookupFeat(f);
      if (d) featInfo[f] = d;
    }

    // 3. gear + build
    const gear = await buildGear(sheet, vc, inv, existing);
    const ctx = { chosen, spellInfo, featInfo, featureInfo, gear, cls, notes: { todo: [] } };
    const { data, once, unmapped } = build(sheet, vc, vitals, inv, existing, ctx, srcFm);
    if (CONFIG.BRIEF && existing[CONFIG.BRIEF_KEY] !== CONFIG.BRIEF_VERSION) condenseData(data); // one-time trim of older long text

    // keys Fifth Vault already uses on this note are never overwritten or deleted
    const owned = new Set(Array.isArray(existing[CONFIG.OWNED_KEY]) ? existing[CONFIG.OWNED_KEY] : []);
    const blank = (v) => isEmpty(v) || (Array.isArray(v) && !v.length);
    const free = (k) => !inPlace || owned.has(k) || blank(existing[k]);
    const conflicts = inPlace
      ? Object.keys(data).filter((k) => data[k] != null && !free(k) && JSON.stringify(existing[k]) !== JSON.stringify(data[k]))
      : [];
    const md = buildNotes({ sheet, gear, ctx, unmapped, conflicts });

    // 4. create the separate note when not working in place
    if (!target) {
      const folder = CONFIG.TARGET_FOLDER ? normalizePath(CONFIG.TARGET_FOLDER) : srcFile.parent.path;
      if (folder && !app.vault.getAbstractFileByPath(folder)) await app.vault.createFolder(folder);
      const path = normalizePath(`${folder}/${sheet.name}${CONFIG.TARGET_SUFFIX}.md`);
      if (app.vault.getAbstractFileByPath(path)) {
        new Notice(`"${path}" exists but is not linked to this character. Not overwritten.`);
        return false;
      }
      target = await app.vault.create(path, "---\n---\n\n");
    }

    await app.fileManager.processFrontMatter(target, (fm) => {
      if (!inPlace) fm[CONFIG.LINK_KEY] = id;
      for (const [k, v] of Object.entries(data)) {
        if (inPlace && !free(k)) continue; // Fifth Vault's own key: leave it alone
        if (v === null || v === undefined || v === "") {
          if (!inPlace || owned.has(k)) delete fm[k];
        } else { fm[k] = v; owned.add(k); }
      }
      for (const [k, v] of Object.entries(once)) {
        if (fm[k] === undefined && !isEmpty(v)) { fm[k] = v; owned.add(k); }
      }
      if (preparedSource === "new" && fm[CONFIG.PREPARED_KEY] === undefined) { fm[CONFIG.PREPARED_KEY] = preparedNames; owned.add(CONFIG.PREPARED_KEY); }
      if ((preparedSource === "sheet" || !CONFIG.USE_PREPARED_KEY) && owned.has(CONFIG.PREPARED_KEY)) { delete fm[CONFIG.PREPARED_KEY]; owned.delete(CONFIG.PREPARED_KEY); }

      const notes = mergeNotes(fm[CONFIG.NOTES_KEY], md);
      if (notes) { fm[CONFIG.NOTES_KEY] = notes; owned.add(CONFIG.NOTES_KEY); }
      else { delete fm[CONFIG.NOTES_KEY]; owned.delete(CONFIG.NOTES_KEY); }

      const tags = new Set([].concat(fm.tags || []));
      tags.add("character");
      fm.tags = [...tags];
      const managed = /^(class-|species-|tier-|char-)/;
      const mine = [].concat(fm.cssclasses || []).filter((c) => !managed.test(c) && !["dnd", "character"].includes(c));
      fm.cssclasses = [
        "dnd", "character",
        ...cls.classes.map((c) => `class-${slug(c.name)}`),
        `species-${slug((vc?.race?.name || sheet.race || "").split(" ").pop())}`,
        `tier-${tierOf(cls.level)}`,
        `char-${slug(sheet.name.split(" ")[0])}`,
        ...mine,
      ];
      fm[CONFIG.HASH_KEY] = hash;
      fm[CONFIG.BRIEF_KEY] = CONFIG.BRIEF_VERSION;
      fm[CONFIG.OWNED_KEY] = [...owned].sort();
    });

    if (!inPlace) {
      // earlier versions put the notes block in the note body: remove it (now lives in the notes field)
      await app.vault.process(target, (c) => {
        const fmMatch = c.match(/^---\r?\n[\s\S]*?\r?\n---[ \t]*(\r?\n|$)/);
        const head = fmMatch ? fmMatch[0] : "";
        const body = c.slice(head.length);
        const i = body.indexOf(NOTES_BEGIN), j = body.indexOf(NOTES_END);
        if (i === -1 || j < i) return c;
        const before = body.slice(0, i).replace(/\s+$/, "");
        const after = body.slice(j + NOTES_END.length).replace(/^\s+/, "");
        return head + before + (before && after ? "\n\n" : "") + after + "\n";
      });
    }

    new Notice(`Atlas statblock ${interactive ? "synced" : "updated"}: ${sheet.name}`, interactive ? 4000 : 2500);

    // heads-up pop-up (manual runs only): what couldn't be filled in automatically
    if (interactive) {
      const heads = [...ctx.notes.todo];
      if (!sheet.background) heads.push("Background isn't set in Fifth Vault.");
      if (gear.masteryMissing) heads.push("Weapon Mastery choices weren't found: set `weapon_mastery` by hand.");
      for (const name of missing.feats) heads.push(`Feat text missing: ${name} (fill in the benefit in its vault note).`);
      if (chosen.skipped.length) heads.push(`${chosen.skipped.length} spellbook spells aren't prepared in Fifth Vault, so they're in the notes field, not on the sheet. Prepare them in Fifth Vault, or set ONLY_PREPARED to false.`);
      if (missing.grants.size) heads.push(`Granted spells placed at level 1 as a guess (level unknown, check): ${[...missing.grants].join(", ")}.`);
      const gaps = [...missing.spells, ...missing.items, ...missing.features];
      if (gaps.length) heads.push(`No text found for: ${gaps.join(", ")}.`);
      if (heads.length) new Notice(heads.join("\n"), 12000);
    }
    return true;
  }

  // ───────── queue + automatic watcher ─────────
  const WATCH = "__fvAtlasAutoSync";
  const busy = new Set();
  let chain = Promise.resolve();
  const runOne = (file, opts) => {
    const job = chain.then(async () => {
      busy.add(file.path);
      try { return await syncOne(file, opts); }
      catch (e) {
        console.error("Fifth Vault -> Atlas sync failed", file.path, e);
        new Notice(`Atlas sync failed for ${file.basename}: ${e.message}`, 8000);
        return false;
      } finally { setTimeout(() => busy.delete(file.path), 2000); } // ignore the events our own write causes
    });
    chain = job.catch(() => {});
    return job;
  };

  function installWatcher() {
    window[WATCH]?.dispose?.();
    if (!CONFIG.AUTO_SYNC) return;
    const timers = new Map(), stamps = new Map();
    const ref = app.metadataCache.on("changed", (file, _data, cache) => {
      if (!cache?.frontmatter?.vc_ddb_id || busy.has(file.path)) return;
      clearTimeout(timers.get(file.path));
      timers.set(file.path, setTimeout(async () => {
        // loop guard: if something keeps rewriting the note, stop after 3 writes a minute
        const now = Date.now();
        const recent = (stamps.get(file.path) || []).filter((t) => now - t < 60000);
        if (recent.length >= 3) {
          stamps.set(file.path, recent);
          new Notice(`Atlas auto-sync paused for ${file.basename}: the note keeps changing right after a sync.`, 8000);
          return;
        }
        const wrote = await runOne(file, { force: false, interactive: false });
        stamps.set(file.path, wrote ? [...recent, now] : recent);
      }, CONFIG.DEBOUNCE_MS));
    });
    window[WATCH] = { dispose() { app.metadataCache.offref(ref); timers.forEach(clearTimeout); } };
  }

  // ───────── run ─────────
  const firstRunThisSession = !window[WATCH];
  if (!app.workspace.layoutReady) await new Promise((r) => app.workspace.onLayoutReady(r));
  if (firstRunThisSession) await new Promise((r) => setTimeout(r, 2000)); // let the metadata cache settle at startup
  installWatcher();

  const active = app.workspace.getActiveFile();
  if (active && isFVNote(active)) {
    await runOne(active, { force: true, interactive: true });
  } else {
    // nothing open: catch up every character whose permanent data changed (e.g. edited on another device)
    const all = app.vault.getMarkdownFiles().filter(isFVNote);
    if (!all.length) { new Notice("No Fifth Vault character notes found."); return; }
    let n = 0;
    for (const f of all) if (await runOne(f, { force: false, interactive: false })) n++;
    if (!n && !firstRunThisSession) new Notice("All Atlas statblocks are up to date.");
  }
};
```