```css
.markdown-preview-view.dnd,
.markdown-source-view.dnd {
  --dnd-parchment: #f1e6c8;
  --dnd-ink: #3b2a1a;
  --dnd-accent: #8b1e1e;
  --background-primary: var(--dnd-parchment);
  --background-secondary: #e6d8b3;
  --text-normal: var(--dnd-ink);
  --h1-color: var(--dnd-accent);
  --h2-color: var(--dnd-accent);
  --h3-color: var(--dnd-accent);
  background-color: var(--dnd-parchment);
  color: var(--dnd-ink);
  font-family: Georgia, "Palatino Linotype", serif;
}

.markdown-source-view.dnd .cm-scroller,
.markdown-source-view.dnd .cm-sizer {
  background-color: var(--dnd-parchment);
}

.markdown-preview-view.dnd h1,
.markdown-preview-view.dnd h2,
.markdown-preview-view.dnd h3,
.markdown-source-view.dnd .cm-header-1,
.markdown-source-view.dnd .cm-header-2,
.markdown-source-view.dnd .cm-header-3 {
  color: var(--dnd-accent);
  font-variant: small-caps;
  letter-spacing: 0.04em;
}

.markdown-preview-view.dnd h1,
.markdown-preview-view.dnd h2 {
  border-bottom: 1px solid var(--dnd-accent);
}r-bottom: 1px solid var(--dnd-accent);
}
.markdown-preview-view.dnd { background: red !important; }
/* =====================================================
   PLACES THEME  (use with cssclasses: dnd, place)
   ===================================================== */

/* ---- Default: misty forest ---- */
.markdown-preview-view.dnd.place,
.markdown-source-view.dnd.place {
  --dnd-bg: #0c1511;
  --dnd-panel: #14211b;
  --dnd-panel-2: #1b2d25;
  --dnd-gold: #7fc8a0;
  --dnd-gold-soft: #4f8a6c;
  --dnd-text: #dfe9df;
  --dnd-muted: #93a89a;
  --place-glow: 127, 200, 160;
}

/* ---- Variant: town (Viktal) ---- */
.markdown-preview-view.dnd.place.town,
.markdown-source-view.dnd.place.town {
  --dnd-bg: #17100c;
  --dnd-panel: #241912;
  --dnd-panel-2: #30221a;
  --dnd-gold: #e0a05a;
  --dnd-gold-soft: #a8703a;
  --dnd-text: #efe2cf;
  --dnd-muted: #b09a82;
  --place-glow: 224, 160, 90;
}

/* ---- Variant: cursed ---- */
.markdown-preview-view.dnd.place.cursed,
.markdown-source-view.dnd.place.cursed {
  --dnd-bg: #110c18;
  --dnd-panel: #1c1426;
  --dnd-panel-2: #271c35;
  --dnd-gold: #b48ee0;
  --dnd-gold-soft: #7a58a8;
  --dnd-text: #e6dff0;
  --dnd-muted: #a496b8;
  --place-glow: 180, 142, 224;
}

/* ---- Shared colour wiring for all place moods ---- */
.markdown-preview-view.dnd.place,
.markdown-source-view.dnd.place {
  --background-modifier-border: color-mix(in srgb, var(--dnd-gold-soft) 55%, var(--dnd-bg));
  --background-modifier-hover: rgba(var(--place-glow), 0.12);
  --text-faint: color-mix(in srgb, var(--dnd-muted) 70%, var(--dnd-bg));
  --text-accent-hover: color-mix(in srgb, var(--dnd-gold) 70%, white);
  --h3-color: color-mix(in srgb, var(--dnd-gold) 75%, white);
  --h4-color: color-mix(in srgb, var(--dnd-gold) 75%, white);
  background:
    radial-gradient(ellipse at top, rgba(var(--place-glow), 0.13), transparent 55%),
    radial-gradient(ellipse at bottom, rgba(var(--place-glow), 0.07), transparent 60%),
    var(--dnd-bg) !important;
}

/* ---- Re-colour the hard-coded gold bits from the base theme ---- */
.dnd.place strong { color: color-mix(in srgb, var(--dnd-gold) 70%, white); }
.dnd.place em { color: var(--dnd-muted); }
.dnd.place .inline-title {
  text-shadow: 0 0 18px rgba(var(--place-glow), 0.4);
}
.markdown-preview-view.dnd.place h1,
.markdown-preview-view.dnd.place h2 {
  text-shadow: 0 0 12px rgba(var(--place-glow), 0.3);
}
.dnd.place hr::after {
  content: "❧";
  text-shadow: 0 0 10px rgba(var(--place-glow), 0.6);
}
.dnd.place .metadata-container { border-color: var(--background-modifier-border); }
.dnd.place th {
  background: linear-gradient(180deg, var(--dnd-panel-2), var(--dnd-panel));
}
.dnd.place td { border-color: var(--background-modifier-border); }
.dnd.place tr:hover td { background: rgba(var(--place-glow), 0.09); }
.dnd.place .bases-cards-item:hover { box-shadow: 0 0 18px rgba(var(--place-glow), 0.45); }
.dnd.place .callout[data-callout="lore"] {
  border-color: var(--background-modifier-border);
  border-left-color: var(--dnd-gold);
}
.dnd.place .callout[data-callout="lore"] .callout-content p:first-child::first-letter {
  text-shadow: 0 0 12px rgba(var(--place-glow), 0.55);
}

/* ---- Section headings get a little leaf ---- */
.markdown-preview-view.dnd.place h2::before {
  content: "❧ ";
  color: var(--dnd-gold-soft);
  font-size: 0.8em;
}

/* ---- Eyebrow above the title ---- */
.dnd.place .inline-title::before {
  content: "✦  L O C A T I O N  ✦";
  display: block;
  margin-bottom: 0.7em;
  font-family: 'EB Garamond', Georgia, serif;
  font-size: 0.28em;
  font-weight: 400;
  letter-spacing: 0.3em;
  color: var(--dnd-muted);
  text-shadow: none;
}

/* ---- Property panel as a location "plaque" ---- */
.dnd.place .metadata-property-key,
.dnd.place .metadata-property-key * {
  font-variant: small-caps;
  letter-spacing: 0.06em;
  color: var(--dnd-muted);
}
.dnd.place .metadata-property-value { color: var(--dnd-text); }

/* ---- Danger pill: add danger-safe / low / moderate / high / deadly to cssclasses ---- */
.dnd.place[class*="danger-"] .inline-title::after {
  display: block;
  width: fit-content;
  margin: 0.5em auto 0;
  padding: 0.15em 0.9em;
  border: 1px solid currentColor;
  border-radius: 999px;
  font-family: 'EB Garamond', Georgia, serif;
  font-size: 0.32em;
  font-weight: 400;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  text-shadow: none;
}
.dnd.place.danger-safe .inline-title::after     { content: "Safe";     color: #6fcf8a; }
.dnd.place.danger-low .inline-title::after      { content: "Low Danger"; color: #b5cf6f; }
.dnd.place.danger-moderate .inline-title::after { content: "Dangerous"; color: #e6b84f; }
.dnd.place.danger-high .inline-title::after     { content: "Very Dangerous"; color: #ee8a3a; }
.dnd.place.danger-deadly .inline-title::after   { content: "Deadly";   color: #e0483c; }

/* ---- Map embeds: ![[map.png|map]] ---- */
.dnd.place .internal-embed[alt="map"] { display: block; margin: 1em 0; }
.dnd.place .internal-embed[alt="map"] img {
  width: 100%;
  border: 2px solid var(--dnd-gold-soft);
  border-radius: 8px;
  box-shadow: 0 0 0 5px var(--dnd-panel), 0 0 26px rgba(var(--place-glow), 0.3), 0 8px 24px rgba(0, 0, 0, 0.6);
}

/* ---- Banner embeds pick up the place colours ---- */
.dnd.place .internal-embed[alt="banner"] img {
  box-shadow: 0 0 24px rgba(var(--place-glow), 0.28), inset 0 0 40px rgba(0, 0, 0, 0.5);
}

/* ---- Place callouts: [!npc] [!rumor] [!danger] [!secret] ---- */
.dnd.place .callout[data-callout="npc"],
.dnd.place .callout[data-callout="rumor"],
.dnd.place .callout[data-callout="danger"],
.dnd.place .callout[data-callout="secret"] {
  background: var(--dnd-panel);
  border: 1px solid var(--background-modifier-border);
  border-left: 3px solid rgb(var(--callout-color));
}
.dnd.place .callout[data-callout="npc"] .callout-title,
.dnd.place .callout[data-callout="rumor"] .callout-title,
.dnd.place .callout[data-callout="danger"] .callout-title,
.dnd.place .callout[data-callout="secret"] .callout-title {
  font-family: 'Cinzel', Georgia, serif;
  letter-spacing: 0.05em;
  color: rgb(var(--callout-color));
}
.dnd.place .callout[data-callout="npc"]    { --callout-color: 120, 180, 230; --callout-icon: lucide-user; }
.dnd.place .callout[data-callout="rumor"]  { --callout-color: 224, 190, 90;  --callout-icon: lucide-message-circle; }
.dnd.place .callout[data-callout="danger"] { --callout-color: 224, 72, 60;   --callout-icon: lucide-skull; }
.dnd.place .callout[data-callout="secret"] { --callout-color: 170, 130, 220; --callout-icon: lucide-eye-off; }
```