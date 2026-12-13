# DESIGN.md — Sayback

World: **pocket phrasebook** — the self-study conversation manual (Berlitz /
Assimil print tradition), applied to a working web app shell. Assigned by
impeccable seed `seed:93b7ba568b23d807` (direction roll 2026-12-14). The world
lends type, palette, density, and one signature move; layout, navigation, and
controls stay standard web product.

## Tokens

```css
--paper: #fdfdfa;      /* bright newsprint white — never cream */
--paper-2: #f2f3ec;    /* tinted surface (tips, meter track) */
--ink: #1b2342;        /* blue-black print ink */
--ink-2: #46516e;      /* secondary print ink */
--line: #d7d9df;       /* hairline rules */
--line-strong: #b9bdcb;
--cobalt: #20419a;     /* brand ink: header band, primary actions, hit underline */
--cobalt-deep: #16294f;
--cobalt-tint: #e8edf8;
--verm: #c13a2b;       /* correction ink: misses, recording state */
--verm-deep: #a92e21;
--radius: 4px;         /* sharp print corners */
```

## Type

- **Archivo Narrow** — shell voice: header, tabs (uppercase, +0.08em), buttons,
  small print, meta. Weights 400–700.
- **Spectral** — phrase voice: target sentence (1.7rem/600), the diff "say-it"
  line (1.25rem, 1.75 leading), scores (2.1rem/700), tips, italic notes.

## Signature move

The say-it line: feedback re-typesets the target as a phrasebook entry — hit
words carry a 2px cobalt stress-underline, missed words are struck through in
vermilion, leftover transcript words land as a daggered (†) italic margin note.
Words settle with a staggered 22ms-per-word rise, like a line being set. One
authored moment; everything else moves only on state (recording pulse, card
rise).

## Palette jobs

Cobalt owns the shell (header band, tabs' active rule, primary button, hit
underline). Vermilion is correction ink only: miss strikes, low scores (<50),
recording state, error text. Paper-2 tint marks supporting surfaces. No other
hues.

## Components

- Header: full-bleed cobalt band; brand mark (outlined mic), name + italic
  Spectral subline; `<polli-connect>` button themed to sit directly on the
  band — solid paper, sharp corners, ink text (page rule beats the package
  stylesheet; widget palette set to cobalt via `--polli-hue: 268`).
- Tabs: uppercase Archivo Narrow, 2.5px cobalt underline for the active level,
  hairline bottom rule across.
- Entry card: № number (italic Spectral, top right), phrase, dotted leader
  rule, action row with `best` italic serif on the right.
- Record: full-width cobalt; while recording it turns vermilion with a pulse
  ring and a marching-dashes timer tail.
- Feedback: score (serif numeral) + "x% words matched", 5px rule meter, diff
  line, margin note, small-print transcript, paper-2 coach tip (cobalt bulb
  icon, red "say it" example), audio player (`accent-color: cobalt`).
- Sign-in: `<polli-connect>` only; the notice modal points at the header
  button and auto-continues on the element's `change` event.

## States & a11y

Hover deepens, focus-visible = 2px cobalt ring, disabled at 45% opacity with
`cursor: not-allowed`/`wait`. `aria-pressed` on tabs, `aria-live` on result,
labels on inputs, `prefers-reduced-motion` kills all animation. Contrast: ink
13:1, secondary 7:1, cobalt 7.5:1, vermilion ≥5:1 on paper.

## Browser parts (themed)

`::selection` cobalt-tint, `caret-color` cobalt, `accent-color` cobalt,
`scrollbar-color` line-strong/paper. `color-scheme: light`.

## Responsive

Single column below 960px; at ≥960px a 1fr/360px grid with a sticky feedback
panel. Type does not scale with width; the header subline wraps naturally on
narrow phones.
