# MaGies Design System

**Madani Strategies** (MaGies) is a nature-aligned corporate strategy consultancy based in Indonesia. The firm advises corporations on environmental integrity and commercial performance — particularly in forestry, mining, and palm oil — with grounded expertise in law, ecology, and systems thinking. Engagements span landscape mapping, FPIC processes, regulatory due diligence, and strategic briefs.

> **Tagline:** *Connecting Growth to Community Impact*

This design system is the executable, agent-ready version of the MaGies brand guideline. It contains the colors, typography, voice rules, iconography, and component recreations needed to produce brand-consistent decks, documents, prototypes, and marketing assets.

---

## Sources

This system was derived from a single canonical source. Refer back to it whenever the guidance below feels ambiguous — the original guideline is the source of truth.

- **GitHub:** [`jojobanget/MaGies-Brandguideline`](https://github.com/jojobanget/MaGies-Brandguideline) — eleven static HTML guideline pages plus the original logo source. Cover topics: font system options, color palette, logo usage, type scale, tone of voice (EN + ID), layout grids, imagery/photography style, stationery, and the final business card design.

If you're using this system to design a real deliverable for MaGies, **open the GitHub repo** and read the section relevant to your output — the imagery rules, stationery specs, and logo clear-space diagrams are richer there than what this skill captures.

---

## File index

| Path | Purpose |
|---|---|
| `README.md` | This file — brand context, content & visual foundations, iconography |
| `SKILL.md` | Agent-skill manifest (compatible with Claude Code Skills) |
| `colors_and_type.css` | Base tokens + semantic CSS variables, font imports |
| `assets/` | Logos (color + hybrid + orb-only), original source PNG |
| `fonts/` | Webfont sources — *via Google Fonts CDN; no local files* |
| `preview/` | Per-token design-system cards (rendered in the Design System tab) |
| `ui_kits/document/` | Strategic brief & report layouts (A4 / Letter, two-column with sidebar) |
| `ui_kits/slides/` | 16:9 presentation templates — cover, content, section divider, data, quote |
| `MaGies_Logo_Source.png` | Original logo file (JPEG-as-PNG, opaque black background) |

---

## CONTENT FUNDAMENTALS

### Four voice pillars

1. **Assertive (Tegas).** MaGies takes positions. No hedging behind passive constructions. When data supports a finding, state it directly.
2. **Evidence-led (Berbasis Data).** Every claim traces to a source: legal text, empirical data, named expertise. Quantify when possible. Distinguish what the evidence shows from what we recommend.
3. **Plain (Sederhana).** Shortest word that carries the full meaning. Active voice. Define jargon once, then use consistently. Plain ≠ simplistic — it is sophistication made accessible.
4. **Expert (Berkompeten).** Expertise shows through the analysis, not through credentials. Write as practitioner, not academic. Never cite our own work as authority.

### Voice positioning

| Dimension | Setting |
|---|---|
| Formality | **Professional, not stiff** — register lands ~65% formal |
| Complexity | **Simple sentences for complex ideas** — one idea per sentence, short paragraphs |
| Warmth | **Lean institutional** — acknowledge human stakes without sentimentalizing |
| Urgency | **Urgency from facts, not language** — the data creates pressure, we don't amplify it |
| Perspective | **Positioned** — we are not journalism; clients hire us for judgment, not balance |

### Casing, person, and grammar

- **Active voice. Always.** If you cannot identify who does what in a sentence, rewrite it.
- **One idea per sentence.** Split anything joined by "which", "that", "whereby".
- **No hollow intensifiers.** Cut: *very, highly, extremely, significantly, substantially*. If the word needs an intensifier, find a stronger word.
- **Define acronyms once,** then use the acronym exclusively. e.g. "Free, Prior and Informed Consent (FPIC)" then "FPIC" throughout.
- **First person:** "Madani Strategies recommends…", "Our analysis shows…". In Indonesian, **`kami`** (not `kita`) in formal documents.
- **No emoji.** No exclamation marks in body copy. Title Case for headings, sentence case for body.

### Bilingual rules (Indonesian)

- Use **`kami`** in formal documents, not `kita`. `Kita` invites the reader into our group — fine for community narrative, wrong for a corporate brief.
- **Avoid bureaucratic nominalisation.** "Pelaksanaan penerapan kebijakan…" → "Perusahaan menerapkan kebijakan…"
- **Keep technical terms in their original language.** `proses FPIC`, `due diligence lingkungan`, `carbon credit` — don't force unfamiliar translations.
- **Indonesian is adaptation, not conversion.** Indonesian readers expect a longer context opening before the findings — rewrite, don't translate.

### Prohibited patterns

- ESG boilerplate ("holistic, stakeholder-centric, nature-positive, planet-friendly")
- Hedge stacking ("may potentially suggest that it could be possible to consider…")
- False urgency ("catastrophic, existential threat demanding immediate emergency action")
- Credential signaling ("with our 20+ years of experience, we are uniquely positioned…")
- Passive recommendations ("efforts should be made to improve compliance")
- Bureaucratic Indonesian ("dalam rangka optimalisasi pemanfaatan sumber daya hayati…")

### Voice examples (English)

| ✗ Avoid | ✓ Madani voice |
|---|---|
| "It could be argued that Indonesia's current regulatory framework may present certain challenges for corporations seeking to align their operations with emerging sustainability standards…" | "Indonesia's forestry regulations create three compliance gaps that expose corporations to legal and reputational risk. This brief identifies each gap, maps its legal basis, and recommends the minimum steps to close it before the next concession renewal cycle." |
| "Stakeholders should consider exploring opportunities to potentially leverage existing community engagement mechanisms…" | "The company must establish a Free, Prior and Informed Consent process before the Q2 2026 concession renewal. Without it, the license faces a legal challenge under Law No. 32/2009. We recommend starting the community mapping no later than October 2025." |

### The one-sentence test

> Before publishing, ask: **could a competitor have written this?** If yes, it does not yet carry our voice. Rewrite until the answer is no.

---

## VISUAL FOUNDATIONS

### Palette

The MaGies palette is derived directly from the logo's globe gradient and wordmark color. The system runs **light** — Off-White and White dominate; the navy / blue / teal trio appears as accents and on dark headers and section dividers.

**Primary**
- **Deep Navy `#072245`** — logo text, headings, dark backgrounds, navigation
- **Ocean Blue `#488DAE`** — accents, links, subheadings, chart fills (globe left hemisphere)
- **Forest Teal `#70B49A`** — highlights, CTA buttons, tags, callouts (globe right hemisphere)

**Secondary**
- **Deep Teal `#49848D`** — globe center; mid-weight accents, dividers, secondary buttons
- **Slate Grey `#55656F`** — captions, footnotes, secondary text, borders (wave/mist at globe base)
- **Mist White `#EEF4F2`** — page backgrounds, section fills, table rows

**Neutrals**
- **Ink `#111820`** — body text on light backgrounds. **Never pure black.**
- **Off-White `#F5F7F6`** — default page/document background
- **White `#FFFFFF`** — cards, content panels

The gradient inside the globe runs Ocean Blue → Deep Teal → Forest Teal. Reuse this gradient on cover slides and section dividers as a `linear-gradient(135deg, #072245 0%, #488DAE 55%, #70B49A 100%)` — that exact angle and stops carry brand association.

### Typography

A **two-family system**: **DM Sans** for everything structural (headings, UI, overlines, tags) and **Inter** for everything that runs as prose (body, lead, captions, footnotes).

- **Heading weight: SemiBold 600** is the canonical heading weight. Light 300 for sub-headings/UI labels on dark backgrounds; Bold 700 reserved for overlines and data emphasis only.
- **Body weight: Regular 400** for running text; Light 300 for lead paragraphs.
- **Italics** only for publication titles, legal case names, or emphasis within a sentence. Never decorative.
- See `colors_and_type.css` for the full token set; the type scale ranges from 36px display down to 9px overline tags.

### Imagery vibe

- **Real, specific landscapes** — aerial forest, peatland, mangrove, river systems, concession edges. **Indonesian-specific**, not generic "nature."
- **Cool tone, never warm.** Reduce saturation 10–15% from the original. No sepia, golden hour, or orange. Apply a Deep Navy `#072245` tint at 25–40% opacity for cover and section backgrounds.
- **Desaturate to 20–30%** when an image sits behind data, charts, or tables — data is always the focus.
- **No generic stock.** No handshakes, no skylines, no globe graphics, no smiling executives at whiteboards.
- **No emoji or clip art** as illustration. Use a simple geometric shape from the brand palette instead.

### Backgrounds & section treatments

- Page bodies sit on **Off-White `#F5F7F6`** or **Warm Off-White `#F0F1EE`** (the guideline doc default).
- Document and slide **headers** are full-width Deep Navy with white wordmark and a Forest Teal overline tag.
- Document and slide **footers** are Mist White with a slate caption left and an Ocean Blue page number right.
- Section dividers in decks use the navy → ocean → teal **diagonal gradient** with a giant ghost numeral (`rgba(255,255,255,0.12)`) over the gradient.
- No repeating patterns, no textures, no grain. The page is structurally calm so the data and prose can be loud.

### Animation & states

- **Animation is restrained.** 120–400ms ease-out (`cubic-bezier(0.16, 1, 0.3, 1)`). Fades and gentle position shifts only — no bounces, no springs, no parallax.
- **Hover:** card border transitions from transparent to Deep Teal `#2C5F6E`, plus a subtle 4px teal-tinted shadow. Buttons darken ~8% on hover.
- **Press:** 1–2% scale-down on tappable elements (`scale(0.98)`), color stays.
- **Focus:** 2px Ocean Blue outline with 2px offset. Never remove without replacement.
- **Disabled:** 40% opacity; preserve color identity, don't grey-shift.

### Borders, shadows, corners

- **Corners:** generally **12px (cards), 10px (smaller cards), 6–8px (chips/buttons), 20px+ pill (tags)**. Never sharp 0px unless it's a document edge.
- **Hair rules:** `1px solid #EEF4F2` to separate sections within cards.
- **Accent rule:** `3px solid var(--magies-forest)` top border on important callout cards.
- **Card shadow:** `0 1px 6px rgba(0,0,0,0.06)` — restrained, almost flat. Sheet/document mockups use `0 2px 10px rgba(0,0,0,0.10)`.
- **No glassmorphism, no blur backdrops, no inner shadows.** No left-border-only colored accents.

### Layout

- **Document:** A4 primary (25mm side margins, 25mm top, 20mm bottom). 65/35 main-column-plus-sidebar split for any doc > 6 pages; single column below. 8mm gutter. 18mm dark header bar; 10mm mist footer bar.
- **Slides:** 16:9 at 1920×1080. 7% side padding for cover/section; 5% for content. Dark cover with the gradient orb top-right; content slides use a 18%-tall navy header strip and a 7% mist footer.
- **Spacing rhythm:** 4-pt grid. Token names `--sp-1` through `--sp-11`.

### Use of transparency, blur, depth

- **Transparency is for tinting photos**, not for surfaces. Navy at 35% over a landscape; navy at 75% as a text scrim on cover photos.
- **No backdrop-filter blur.** The brand is sharp and analytical, not soft.
- **Ghost numerals** on section dividers — large display digits at `rgba(255,255,255,0.12)` over the gradient. This is the only place transparency is decorative.

---

## ICONOGRAPHY

The MaGies brand guideline does **not specify a primary icon system**. The guideline is explicit on what icons must *not* be: no emoji-as-illustration, no flat icon packs ("clip art"), no default software palettes. When a diagram needs an icon, the guideline says to use a simple geometric shape from the brand palette instead.

This system ships a **bespoke 16-icon set** drawn for MaGies — stored in `assets/icons/` as standalone SVGs.

### Style

- **24×24 viewBox**, **1.5px stroke**, round caps and round joins, no fill.
- **Curves over corners.** Wherever a generic icon set would use a straight edge or sharp corner, the MaGies set uses a soft Bézier curve — echoing the flowing white lines inside the logo's globe and the wave at its base.
- **Deep Navy `#072245`** is the default stroke. Repaint to **Ocean Blue** for links/active states and **Forest Teal** for CTA-paired or "positive trend" usage.
- **Forest Teal dot accents** mark emphasis points inside an icon (e.g. the seed in `roots`, the centre of `community`, the pin in `concession`). This is unique to the MaGies set — never apply teal accents to off-the-shelf icon libraries; the visual vocabulary will conflict.

### Available icons

| Theme | Icons |
|---|---|
| Nature & landscape | `canopy`, `leaf`, `tree`, `mangrove`, `roots` |
| Water systems | `river`, `watershed`, `wave` |
| Place & sky | `horizon`, `dawn` |
| Strategy & territory | `concession`, `compass` |
| People & process | `community`, `consent` |
| Documents | `brief`, `seal` |

### Usage

```html
<img src="assets/icons/leaf.svg" width="24" height="24" alt="">
```

Sizing: **16px** in dense UI, **20px** inline with body, **24px** in headers, **40px+** in feature cards or process diagrams.

> **Tinting:** SVGs ship with Deep Navy strokes baked in. To recolour at scale, either (a) inline the SVG and override `stroke` via CSS, or (b) use a CSS mask: `background: var(--magies-ocean); mask: url(assets/icons/leaf.svg) no-repeat center / contain;`.

### Need an icon that isn't here?

If the bespoke set doesn't cover what you need, draw a new one in the same style — single-stroke 1.5px curves on a 24×24 grid, round caps, optional Forest Teal dot for emphasis — and add it to `assets/icons/`. Only fall back to Lucide as a last resort, and never mix Lucide icons next to MaGies icons in the same composition; the stroke and curve language won't read as one system.

### Indicator dots and numeric markers

For process diagrams and numbered sequences (a common pattern in MaGies materials), prefer **numbered round badges** in brand colors over icon glyphs. Light Forest Teal → mid Ocean Blue → dark Navy across the sequence reads as "early to final" without needing icons.

### Logo assets (in `assets/`)

| File | When to use |
|---|---|
| `MaGies_Logo_Source.png` | Original source — JPEG-on-black. Reference only; do not place in designs. |
| `assets/logo-color.png` | **Default.** Color version with transparent background. Use on light backgrounds. |
| `assets/logo-hybrid.png` | Hybrid version — globe in color, wordmark in **white**. Use on dark/navy backgrounds. |
| `assets/logo-orb.png` | Just the globe symbol, transparent. Use as a watermark, social avatar, or favicon. |

> ⚠️ **Logo caveat — flag to MaGies:** The transparent versions in `assets/` were generated by masking the black background from the JPEG-as-PNG source. They are good enough for screen mockups but **not print-ready**. For production, request the original vector (AI or SVG) from MaGies and replace these files.

### Emoji & unicode

**No.** Not in body, not in UI labels, not in headings, not in chart legends. Replace with a Lucide icon, a numeric marker, or a colored geometric chip.

### Photography library

The guideline asks for a transition to MaGies' own field documentation. Until then, image needs are met from Unsplash with the search terms: *aerial forest Indonesia / Borneo / Sumatra / Kalimantan*, *peatland, mangrove, tropical rainforest canopy*, *community meeting outdoor*, *palm oil plantation aerial*, *mining site drone*. Avoid: *nature abstract, green background, business meeting, handshake, ESG graphic*.

This design system does not ship sample photography — drop your own into `assets/photos/` when a deliverable needs imagery.

---

## Font substitutions

No font files were provided in the source repo, but **both fonts are open-source Google Fonts** and load directly from the Google Fonts CDN. `colors_and_type.css` pulls them in. If you need offline-ready bundles, download from:

- DM Sans: <https://fonts.google.com/specimen/DM+Sans>
- Inter: <https://fonts.google.com/specimen/Inter>

No substitution is being made — these are the canonical brand fonts, and they remain freely available.

---

## Caveats & open questions for MaGies

- **Logo:** transparent PNGs in `assets/` are generated from the JPEG source. Request the vector for print work.
- **Iconography:** the guideline doesn't specify an icon system. This skill ships a bespoke 16-icon set in `assets/icons/`, drawn in the brand's flowing-curve style. Extend as needed; only fall back to Lucide if you can't draw an in-style match.
- **Sample photography:** none shipped. Add your own field documentation to `assets/photos/` as it becomes available.
- **Print specs:** A4 + Letter dimensions are tokenised, but full PDF export pipelines (bleed marks, color profiles) live in the source guideline's stationery section, not here.
