# Visual Identity & Design System

## Scope

- Applies to every page. The astrophotography pages (`_astrophotography/`, `astrophotography.md`) use the **night theme**, a dark variant described under Astrophotography at the end of this document. Everything else here applies to them too, except where that section says otherwise.
- **No dark mode.** Apart from the night theme on astrophotography pages, the site is light only. Do not add a site-wide dark mode, a theme toggle, or `prefers-color-scheme` styles.
- Spacing and layout beyond the Typography section are not specified here. Keep the `minima` defaults unless asked to change them.

## Intent

The site is inspired by the Pacific Northwest: **warm stone, deep forest, a spark of ember.** It should read like a thoughtfully designed independent publication: warm, understated, editorial, and content-first. It should not look like a SaaS landing page, a corporate portfolio, or a generic developer blog.

When a decision is ambiguous, choose the option that is warmer, simpler, more understated, and more supportive of the content.

## Palette

Fifteen colors. The three **core** colors define the identity; the rest are variations of them. Do not add, remove, or change palette colors without explicit approval.

| Family | Name | Hex | Use for |
|---|---|---|---|
| Neutral | Porcelain | `#F8F6F2` | Raised surfaces, subtle background differentiation |
| Neutral | **Limestone** (core) | `#EDEAE4` | Page background, negative space, text on green surfaces |
| Neutral | Stone | `#D8D3CA` | Borders, dividers |
| Neutral | Pebble | `#A39E94` | Decorative muted elements only (never text) |
| Neutral | Charcoal | `#292E29` | Body text |
| Green | Mist | `#DCE6DD` | Tinted backgrounds; muted text on green surfaces |
| Green | Fern | `#72917A` | Decorative muted accents only (never text) |
| Green | Moss | `#426B50` | Muted/secondary text, secondary green elements |
| Green | **Forest** (core) | `#234B36` | Headings, site title, navigation, primary buttons, footer and other large green surfaces |
| Green | Pine | `#163324` | Hover state for Forest elements |
| Orange | Clay | `#F5DFD2` | Subtle accent backgrounds |
| Orange | Copper | `#EBA17B` | Links and orange accents on green surfaces |
| Orange | **Ember** (core) | `#CF592B` | Decorative accents, small graphics, active-nav indicators (not body-size text) |
| Orange | Rust | `#AD4521` | Links and orange text on light surfaces; focus ring |
| Orange | Iron | `#80351E` | Link hover; orange text on Clay |

**Distribution.** By perceived visual weight, roughly 60% neutrals, 30% greens, 10% oranges. Content-heavy pages should lean further toward neutral. Orange works because it is scarce: use it for emphasis, interaction, or deliberate visual interest, never to fill space.

## Tokens

Components use semantic tokens. Do not hardcode hex values or palette variables in components. Reuse an existing token before adding a new one. If you add one, map it to a palette color.

```css
:root {
  /* Palette: the only place hex values appear */
  --palette-porcelain: #F8F6F2;
  --palette-limestone: #EDEAE4;
  --palette-stone:     #D8D3CA;
  --palette-pebble:    #A39E94;
  --palette-charcoal:  #292E29;
  --palette-mist:      #DCE6DD;
  --palette-fern:      #72917A;
  --palette-moss:      #426B50;
  --palette-forest:    #234B36;
  --palette-pine:      #163324;
  --palette-clay:      #F5DFD2;
  --palette-copper:    #EBA17B;
  --palette-ember:     #CF592B;
  --palette-rust:      #AD4521;
  --palette-iron:      #80351E;

  /* Light surfaces (default) */
  --color-background:    var(--palette-limestone);
  --color-surface:       var(--palette-porcelain);
  --color-text:          var(--palette-charcoal);
  --color-text-muted:    var(--palette-moss);
  --color-heading:       var(--palette-forest);
  --color-brand:         var(--palette-forest);
  --color-accent:        var(--palette-ember);
  --color-accent-subtle: var(--palette-clay);
  --color-border:        var(--palette-stone);
  --color-link:          var(--palette-rust);
  --color-link-hover:    var(--palette-iron);
  --color-focus:         var(--palette-rust);
  --color-button:        var(--palette-forest);
  --color-button-hover:  var(--palette-pine);
  --color-button-text:   var(--palette-limestone);

  /* Inverse: content on Forest surfaces (e.g. the footer) */
  --color-inverse-background: var(--palette-forest);
  --color-inverse-text:       var(--palette-limestone);
  --color-inverse-text-muted: var(--palette-mist);
  --color-inverse-link:       var(--palette-copper);
  --color-inverse-link-hover: var(--palette-clay);
}
```

**Implementing on `minima`.** Styles live in `assets/main.scss`. `minima` 2.5 feeds its Sass variables (`$text-color`, `$background-color`, `$brand-color`, `$grey-color`) through `darken()`/`lighten()`, so they cannot be set to `var(...)` (the build breaks), so the variables stay at minima's defaults. Instead, the site theme is scoped under `body.theme-pnw` and overrides every minima rule it needs (including the off-palette shades minima derives for visited links, code blocks, and table rows) using the tokens.

## Typography

A serif carries the reading. A system sans is used for small interface text. Do not add other typefaces without explicit approval.

| Role | Family | Stack |
|---|---|---|
| Body text, headings, site title | Source Serif 4 (variable, with `opsz`) | `"Source Serif 4", Charter, Georgia, serif` |
| Navigation, dates, categories, buttons, labels, captions, tables | System sans | `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif` |
| Code | System monospace | `ui-monospace, "SF Mono", Menlo, Consolas, monospace` |

**Loading.** Self-host Source Serif 4 as `.woff2` under `assets/fonts/`. Use the Latin subset, a weight range of 400–700 in roman and italic, and `font-display: swap`. Do not load it from Google Fonts or another CDN, because self-hosting keeps visitors' IP addresses from going to a third party. Keep `font-optical-sizing: auto` so that headings use the display cuts of the font.

**Scale and rhythm.**

- Body text: 19px (`1.1875rem`), line height 1.6–1.65, in Charcoal.
- Reading measure: post bodies at most about 680px wide, or roughly 65–70 characters per line. This is narrower than `minima`'s 800px content width.
- Headings: weight 600 (never 700+), Forest, slight negative letter-spacing at display sizes, `text-wrap: balance`. Use a sizing ratio of about 1.25 between levels, for example page title 48–52px, h2 30px, h3 24px.
- Interface text: system sans at 14–15px, never below 13px. Dates and other metadata use Moss.
- Italic serif is for emphasis, subtitles, and pull quotes. Do not use all caps or letter-spaced capital labels.

## Accessibility

Accessibility outranks aesthetics. Target WCAG 2.2 AA: 4.5:1 for normal text, 3:1 for large text and essential UI boundaries. Pre-computed ratios:

| Foreground → Background | Ratio | Verdict |
|---|---|---|
| Charcoal → Limestone / Porcelain | 11.5 / 12.8 | Any text |
| Forest → Limestone / Porcelain | 8.2 / 9.1 | Any text |
| Moss → Limestone / Porcelain | 5.1 / 5.6 | Any text |
| Rust → Limestone / Porcelain | 4.8 / 5.3 | Any text |
| Iron → Limestone | 7.2 | Any text |
| Rust → Clay | 4.5 (4.48) | **Fails** for normal text; use Iron on Clay |
| Ember → Limestone / Porcelain | 3.4 / 3.8 | Large text and non-text UI only |
| Limestone / Mist → Forest | 8.2 / 7.7 | Any text |
| Copper / Clay → Forest | 4.7 / 7.7 | Any text |
| Fern, Pebble, Stone → Limestone | 2.9 / 2.2 / 1.2 | Decorative only |

For any pairing not listed, verify contrast against the actual component background. Do not rely on color alone to convey state or meaning, and keep visible keyboard focus indicators.

## Principles

- **Content first.** Build hierarchy with typography, spacing, and composition before adding color or decoration. Not every element needs a background, border, shadow, or accent.
- **Warm, never cold.** No pure white or black surfaces and no cool, blue-tinted greys.
- **Subtle depth.** Use background shifts, whitespace, and hairline borders rather than shadows or elevation. Add cards and containers only when they clearly improve organization.
- **Editorial, not promotional.** Use journal and independent-publication patterns. Avoid marketing funnels, SaaS dashboards, and conversion-oriented landing pages.
- **No decoration for its own sake.** Do not use gradients, glassmorphism or heavy transparency, heavy drop shadows, gratuitous pills or cards, large saturated orange areas, or off-palette decorative colors. Do not add dependencies just for visual effects.

Functional colors such as errors, warnings, and syntax highlighting may go beyond the palette when needed. Keep them muted and warm.

## Astrophotography (night theme)

The astrophotography pages are the same site after dark: the same type, header, hairlines, ember accents, and treeline footer, on a near-black sky. **The photos are the point.** Page chrome stays quiet so that eyes go to the images.

**How it works.** `_layouts/default.html` adds `theme-night` beside `theme-pnw` on `<body>` for these pages. `body.theme-night` re-maps the semantic tokens; components are shared. The night block in `assets/main.scss` adds layout rules only for the gallery, photo page, and footer (stars). It must not hardcode colors; use tokens.

**Night palette.** Four colors used only by the night theme. Do not use them on light pages, and do not add more without explicit approval.

| Name | Hex | Use for |
|---|---|---|
| Night | `#0E1417` | Page background. Kept nearly neutral so it does not tint how photos read |
| Dusk | `#161F23` | Raised surfaces, image placeholders while loading |
| Ridge | `#27343A` | Borders, dividers |
| Shadow | `#070B0C` | Treeline silhouette and footer |

**Token mapping.**

| Token | Night value |
|---|---|
| `--color-background` / `--color-surface` / `--color-border` | Night / Dusk / Ridge |
| `--color-text` / `--color-heading`, `--color-brand` | Stone / Limestone |
| `--color-text-muted` | Fern (it passes for text on Night; it stays decorative-only on light surfaces) |
| `--color-link` / `--color-link-hover`, `--color-focus` | Copper / Clay, Copper |
| `--color-accent` / `--color-accent-subtle` | Ember / Iron |
| `--color-inverse-background` | Shadow |

**Contrast on Night.** Limestone 15.5, Stone 12.5, Copper 8.8, Fern 5.3 (all pass for any text; Fern is 4.8 on Dusk). Ember is 4.5, right at the threshold: keep it to large text and non-text UI, as on light pages.

**Layout.**

- Gallery (`astrophotography-page` layout): the newest photo large beside its title and first paragraph, then earlier photos in a two-column grid. Gallery images are cropped square with `object-fit: cover`.
- Photo page (`astrophotography` layout): the photo first, at most 720px wide and linked to the full-size file, then the title and write-up in the 680px reading column, the gear list, and older/newer links with thumbnails. An optional `caption` in front matter adds a line under the photo.
- On phones, photos run edge to edge.
- No cards, borders, or shadows around photos, and no drop cap. The gallery heading stays small (30px); the photo-page title is 44px (30px on phones).

**Details.** A few static stars sit above the treeline in the footer, and the footer ember pulses (it stops under `prefers-reduced-motion`). The stars do not twinkle: they sit at the bottom of the page, where a one-off animation would finish unseen and a looping one would add motion for no gain. Do not add starfield backgrounds, gradients, or glows behind content.
