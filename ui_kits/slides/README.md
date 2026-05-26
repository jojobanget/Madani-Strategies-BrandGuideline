# MaGies — Slide Templates

A 16:9 (1920×1080) presentation kit recreating the slide patterns from the MaGies brand guideline's layout section. Designed as static, directly-editable HTML inside a `<deck-stage>` shell — click any heading or paragraph in edit mode and retype.

## Slides included

1. **Cover** (`.s-cover`) — full-bleed navy with a corner gradient orb. Overline tag, large display title, supporting subtitle, hybrid logo top-right, foot rule with metadata + URL.
2. **Section divider** (`.s-section`) — signature 135° gradient with a giant ghost numeral, eyebrow tag, big title, accent rule, and sub-explanation.
3. **Two-column content** — standard inside slide: navy header strip (overline tag + title + logo), left column with H2 + lead + body paragraphs, right column with numbered finding cards. Mist footer with page number.
4. **Data / KPI grid** — three KPI cards (white · dark navy · teal) with brand-coloured units. Data source line below.
5. **Pull quote** — minimal off-white slide. Oversized Forest Teal quotation mark, display-weight quote, ocean rule + attribution.
6. **Closing / next steps** — dark navy with three numbered steps separated by teal top-rules, plus a contact block and logo.

## Components used

| Selector | Purpose |
|---|---|
| `.header-strip` / `.footer-strip` | Standard content-slide chrome |
| `.slide-overline` | DM Sans 700, 0.20em tracking, Forest Teal |
| `.finding` | Numbered card with `border-top: 3px solid forest` |
| `.kpi-card` (+ `.dark`, `.teal`) | Stat card variants |
| `.ghost-num` | Massive translucent-white display digit on section dividers |

## Tokens

All colours, fonts, and spacing come from `../../colors_and_type.css`. If you change a token there, the deck updates.

## Editing

Slides are plain HTML. To add a slide, copy an existing `<section>` block. Add a `data-screen-label` so comments in design mode can refer to it by name (e.g. `data-screen-label="07 Recommendations"`). The `<deck-stage>` shell handles scaling, keyboard nav, and the page count overlay automatically.

> ⚠️ The closing slide's contact email (`name@magies.id`) is the placeholder used in the source guideline. Replace with the actual MaGies contact before delivering.
