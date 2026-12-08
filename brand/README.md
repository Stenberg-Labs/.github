# Stenberg Labs design language

Stenberg Labs is the parent company. Its brand is the calm one in the family: it sets the tone and stays out of the way of the products it endorses. Vitni has its own, louder identity (teal, rowan red, the witness dot); this guide does not replace it.

Machine-readable tokens: [`tokens.json`](tokens.json) and [`tokens.css`](tokens.css) (light and dark).

## Principles

1. **Plain before clever.** Say what the thing does. If a sentence needs a second read, rewrite it.
2. **Proof over promise.** Show the evidence, the commit, the number. No claims we cannot back.
3. **Quiet by default.** Stone and granite carry the page; colour is used to mean something.
4. **Built to last.** Open formats, open fonts, and choices that still look right in ten years.

## Voice and tone

- British English: organisation, licence (noun), colour, programme.
- Short sentences, active voice, concrete nouns. "Every change is a commit", not "leveraging Git-native workflows".
- Nordic-understated: no superlatives, no exclamation marks, no "revolutionary", "seamless" or "best-in-class".
- Precise about status: "in development", "early access" and "available" mean different things; use the right one.
- Name what is certified, audited or tested only when it is, and say by whom.
- Sentence case for headings and buttons.

## The logo

### Concept

*Stenberg* is Norwegian for "stone mountain" (*stein* + *berg*). The mark is a two-peaked ridge cut into three strata, like a mountain read as layers of rock:

- **The strata** are the layers we build in: a stable base, structure on top, and the visible work at the summit. Each layer rests on the one below; nothing floats.
- **The summit** is picked out in Fjord blue. It is the part people see: the products.
- **The gaps** keep the layers distinct, the way a good system keeps concerns separate and auditable.

The shape is built from straight lines on a 64-unit grid, so it stays crisp from a 16 px favicon to a banner. The wordmark is IBM Plex Sans (SemiBold "Stenberg", Medium "Labs"), converted to outlines so it renders the same everywhere.

### Files (`logo/`)

| File | Use |
| --- | --- |
| `stenberg-labs-mark-{light,dark}.svg` | Mark alone: favicons, small spaces, social |
| `stenberg-labs-logo-horizontal-{light,dark}.svg` | Default lockup: headers, documents, slides |
| `stenberg-labs-logo-stacked-{light,dark}.svg` | Square-ish spaces: title slides, packaging, posters |
| `stenberg-labs-mark.svg`, `-logo-horizontal.svg`, `-logo-stacked.svg` | Single colour using `currentColor`, for inline SVG that inherits text colour |
| `stenberg-labs-avatar.svg` | 1024 × 1024 avatar: paper strata on granite |
| `png/` | Raster previews (avatar 512 and 1024; marks 512; lockups 512/1024) |

`light` files are for light backgrounds; `dark` files are for dark backgrounds.

### Clear space

Keep clear space around the logo of at least **one quarter of the mark's height** on every side. The 64-unit grid in the mark files already contains this margin; do not crop into it.

### Minimum size

| Asset | Digital | Print |
| --- | --- | --- |
| Mark | 16 px | 6 mm |
| Horizontal lockup | 120 px wide | 30 mm wide |
| Stacked lockup | 72 px wide | 20 mm wide |

### Don't

- Don't redraw, re-type or re-space the wordmark; use the outlined files.
- Don't change the proportions, rotate, skew or add effects (shadows, gradients, outlines, glows).
- Don't recolour outside the palette. Allowed: the two-colour version, or single colour in ink, granite or paper.
- Don't place the light logo on dark or busy backgrounds; use the dark variant or a solid paper or granite panel.
- Don't put the mark inside another shape, other than the square avatar.
- Don't combine the mark with a product logo into a new symbol. See "Product family" below.

## Colour

Granite and stone carry the brand; Fjord blue is the single accent. Semantic colours are for status only, never decoration.

### Light

| Token | Hex | Role | Contrast on paper `#f4f3ef` | On surface `#fbfaf7` |
| --- | --- | --- | --- | --- |
| `paper` | `#f4f3ef` | Page background | – | – |
| `surface` | `#fbfaf7` | Cards, panels | – | – |
| `ink` | `#15191d` | Text | 15.91:1 | 16.93:1 |
| `stone` | `#575f68` | Secondary text | 5.83:1 | 6.21:1 |
| `primary` (Granite) | `#2e4053` | Brand, primary buttons, strata | 9.58:1 | 10.19:1 |
| `accent` (Fjord) | `#2b5c99` | Links, focus, summit | 6.11:1 | 6.50:1 |
| `success` | `#256a3b` | Passed, healthy | 5.90:1 | 6.28:1 |
| `warn` | `#8a5300` | Attention | 5.70:1 | 6.06:1 |
| `danger` | `#a8281e` | Failed, destructive | 6.33:1 | 6.74:1 |
| `border` | `#7a828a` | Control outlines | 3.51:1 (non-text) | 3.73:1 |
| `divider` | `#d9d6ce` | Decorative hairlines only | – | – |

### Dark

| Token | Hex | Role | Contrast on paper `#111518` | On surface `#1a1f24` |
| --- | --- | --- | --- | --- |
| `paper` | `#111518` | Page background | – | – |
| `surface` | `#1a1f24` | Cards, panels | – | – |
| `ink` | `#ebe9e3` | Text | 15.12:1 | 13.67:1 |
| `stone` | `#a3abb3` | Secondary text | 7.89:1 | 7.14:1 |
| `primary` | `#b6c4d3` | Brand, primary buttons, strata | 10.33:1 | 9.35:1 |
| `accent` | `#8fb6ea` | Links, focus, summit | 8.78:1 | 7.94:1 |
| `success` | `#7fcb97` | Passed, healthy | 9.52:1 | 8.61:1 |
| `warn` | `#e7b562` | Attention | 9.77:1 | 8.84:1 |
| `danger` | `#ff9184` | Failed, destructive | 8.42:1 | 7.61:1 |
| `border` | `#6b747d` | Control outlines | 3.86:1 (non-text) | 3.49:1 |
| `divider` | `#2a3138` | Decorative hairlines only | – | – |

### Pairs

| Pair | Ratio |
| --- | --- |
| `primary-ink` `#f4f3ef` on Granite `#2e4053` (buttons, avatar) | 9.58:1 |
| `accent-ink` `#ffffff` on Fjord `#2b5c99` | 6.79:1 |
| Dark `primary-ink` `#111518` on `#b6c4d3` | 10.33:1 |
| Dark `accent-ink` `#111518` on `#8fb6ea` | 8.78:1 |
| Summit `#8fb6ea` on Granite `#2e4053` (avatar) | 5.09:1 |

All text pairs meet WCAG 2.2 AA for body text (4.5:1); most meet AAA (7:1). Borders meet the 3:1 non-text minimum. Dividers are decorative and must not be the only cue for anything. Never signal status by colour alone: pair it with a word or an icon.

## Typography

| Role | Font | Licence |
| --- | --- | --- |
| Sans (headings, body, UI) | [IBM Plex Sans](https://github.com/IBM/plex) 400 / 500 / 600 | SIL Open Font Licence 1.1 |
| Mono (code, IDs, hashes, data, small labels) | [DM Mono](https://github.com/googlefonts/dm-mono) 400 / 500 | SIL Open Font Licence 1.1 |

DM Mono is shared with Vitni, so code and data read the same across the family. Plex Sans keeps the parent distinct from Vitni's Schibsted Grotesk. Self-host the font files; do not hotlink.

Scale (ratio 1.25, base 16 px):

| Token | Size | Line height | Weight | Use |
| --- | --- | --- | --- | --- |
| `3xl` | 2.441rem / 39 px | 1.1 | 600, tracking −0.01em | Page titles |
| `2xl` | 1.953rem / 31 px | 1.2 | 600 | Section titles |
| `xl` | 1.563rem / 25 px | 1.3 | 600 | Sub-sections |
| `lg` | 1.25rem / 20 px | 1.45 | 500 | Lead paragraphs |
| `base` | 1rem / 16 px | 1.6 | 400 | Body |
| `sm` | 0.875rem / 14 px | 1.5 | 400 | UI, captions |
| `xs` | 0.75rem / 12 px | 1.5 | DM Mono 500, uppercase, tracking 0.06em | Eyebrow labels |

Keep body lines between 60 and 75 characters. Use tabular figures for numbers that line up.

## Space, radius, elevation

- **Space:** 4 px base: 4, 8, 12, 16, 24, 32, 48, 64, 96 (`--sl-space-1` … `--sl-space-24`). Prefer fewer, larger gaps over many small ones.
- **Radius:** `sm` 4 px (inputs, tags), `md` 6 px (buttons, cards; same as Vitni), `lg` 10 px (dialogs), `full` (pills, avatars). Sharp corners are fine for data tables and diagrams.
- **Elevation:** two levels only. `1` is a hairline plus a soft shadow for cards; `2` is for menus and dialogs. In dark mode, use an outline rather than a shadow.
- **Motion:** 150 ms, ease-out. Nothing bounces. Respect `prefers-reduced-motion`.

## Iconography

- Outline icons on a 24 px grid, 1.5 px stroke, round caps and joins, matching Plex's open forms. [Lucide](https://lucide.dev) (ISC) is the default set.
- One colour: `ink` or `stone`; use `accent` only for interactive icons and semantic colours only for status icons.
- Icons support a label; they do not replace one, except for universal controls (close, search, menu) that have an accessible name.
- Diagrams use the same strokes, square-ish shapes and the palette above. No 3D, no stock illustration.

## Product family

Stenberg Labs uses an **endorsed brand** model. Each product has its own name, mark and colour, and is endorsed by the parent:

> **Vitni** — by Stenberg Labs

- The product leads; the endorsement follows in `stone`, at no more than half the product name's size, set in IBM Plex Sans Medium.
- Product modules take the product's name, not the parent's: Vitni Watch, Vitni GRC, Vitni PQC.
- Use the endorsement in footers, about pages, legal notices, documentation covers and the GitHub organisation. Product UI shows the product brand only.
- Future products follow the same pattern: own name and mark, shared DM Mono and shared radius, "— by Stenberg Labs" endorsement.
- Never merge the Stenberg Labs mark with a product mark.

## Licence

The Stenberg Labs name, logos and brand assets in this folder are © Stenberg Labs. All rights reserved. They are not open-licensed; you may use them unchanged to refer to Stenberg Labs and its products. Fonts are not included here and remain under their own licences (IBM Plex Sans and DM Mono: SIL Open Font Licence 1.1). Design tokens (colour values, scales) may be reused freely in projects that build on Stenberg Labs products.
