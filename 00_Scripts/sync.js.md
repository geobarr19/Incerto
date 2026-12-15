```js
module.exports = async (params) => {
  const { app, quickAddApi: qa, obsidian } = params;
  const { Notice } = obsidian;
  try {
    // true = leave notes that have an Atlas stat block (a "stats" field) alone
    const SKIP_STATBLOCKS = false;

    // kind tag -> class (order = priority when a note has several kind tags)
    const KINDS = {
      item: "item", shop: "shop", place: "place", monster: "monster",
      faction: "faction", npc: "npc", character: "character",
      spell: "spell", quest: "quest", "random-table": "rtable", session: "session",
    };

    // Everything this script owns. Any other class you add by hand is kept.
    // (Old names like town/cursed/species-/slvl- are listed so old notes get cleaned up.)
    const MANAGED = /^(dnd|item|shop|place|monster|faction|npc|character|spell|quest|rtable|session|concentration|ritual|town|cursed|undead|fey|ally|villain|mood-.*|accent-.*|bg-.*|class-.*|race-.*|species-.*|tier-.*|char-.*|rarity-.*|danger-.*|threat-.*|attitude-.*|status-.*|lvl-.*|slvl-.*|school-.*|qtype-.*|ttype-.*)$/;

    const fmOf = (f) => app.metadataCache.getFileCache(f)?.frontmatter ?? {};
    const tagsOf = (fm) =>
      [].concat(fm.tags ?? fm.tag ?? [])
        .flatMap((x) => String(x).split(/[,\s]+/))
        .map((x) => x.replace(/^#/, "").toLowerCase())
        .filter(Boolean);
    const slug = (v) => String(v).trim().toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-+|-+$/g, "");
    const filled = (v) => v !== null && v !== undefined && String(v).trim() !== "";
    const current = (fm) =>
      [].concat(fm.cssclasses ?? fm.cssclass ?? [])
        .flatMap((x) => String(x).split(/[,\s]+/)).filter(Boolean);

    const desired = (fm) => {
      const tags = tagsOf(fm);
      const kind = Object.keys(KINDS).find((k) => tags.includes(k));
      if (!kind) return null;
      if (SKIP_STATBLOCKS && fm.stats) return null;

      const next = ["dnd", KINDS[kind]];
      const add = (prefix, v) => { if (filled(v)) next.push(`${prefix}-${slug(v)}`); };

      // colour: cursed items turn crimson, otherwise accent (or mood)
      const cursedItem = kind === "item" && fm.curse_known === true;
      add("accent", cursedItem ? "cursed" : (fm.accent ?? fm.mood));

      // background pattern (bg: false also works as "none")
      add("bg", fm.bg === false ? "none" : fm.bg);

      switch (kind) {
        case "item":
          add("rarity", fm.rarity);
          break;
        case "shop":
        case "place":
          add("danger", fm.danger);
          break;
        case "monster":
          add("threat", fm.threat);
          break;
        case "npc":
        case "faction":
          add("attitude", fm.attitude);
          break;
        case "quest":
          add("qtype", fm.quest_type);
          add("status", fm.status);
          break;
        case "random-table":
          add("ttype", fm.table_type);
          break;
        case "spell": {
          add("school", fm.school);
          if (filled(fm.level)) {
            const lv = /cantrip/i.test(String(fm.level)) ? 0 : Number(fm.level);
            if (Number.isInteger(lv) && lv >= 0 && lv <= 9) next.push(`lvl-${lv}`);
          }
          break;
        }
        case "character": {
          const rawClass = [].concat(fm.class ?? [])[0];
          const firstClass = String(rawClass ?? "")
            .split(/[\/,&+]|\band\b/i)[0].replace(/[0-9]+/g, "").trim();
          add("class", firstClass);
          add("race", fm.race ?? fm.species ?? fm.subtype);
          const lvl = Number(fm.level ?? String(rawClass ?? "").match(/\d+/)?.[0]);
          if (lvl >= 1) next.push(`tier-${lvl <= 4 ? 1 : lvl <= 10 ? 2 : lvl <= 16 ? 3 : 4}`);
          break;
        }
      }

      return next.concat(current(fm).filter((c) => !MANAGED.test(c)));
    };

    const same = (a, b) => JSON.stringify([...a].sort()) === JSON.stringify([...b].sort());

    const mode = await qa.suggester(["This note", "All notes"], ["one", "all"]);
    const files = mode === "one"
      ? [app.workspace.getActiveFile()].filter(Boolean)
      : app.vault.getMarkdownFiles();

    let changed = 0;
    for (const f of files) {
      const fm = fmOf(f);
      const want = desired(fm);
      if (!want || same(current(fm), want)) continue;
      await app.fileManager.processFrontMatter(f, (m) => {
        delete m.cssclass;
        m.cssclasses = want;
      });
      changed++;
    }
    new Notice(`Style synced on ${changed} note(s).`);
  } catch (e) {
    if (e) console.error(e);
  }
};
```