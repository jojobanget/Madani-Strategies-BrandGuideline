# MaGies — Document Templates

Three A4-proportional document pages recreating the strategic-brief format from the MaGies brand guideline. All pages share the same header/footer pattern; layout switches based on page role.

## Pages included

1. **Cover** — Navy header strip, large display title, ocean-blue subtitle, an italic Forest Teal-bordered abstract, three-up metadata strip, and a corner-orb watermark.
2. **Interior — two-column with sidebar** — 65/35 split. Main column carries H2 + lead + body + numbered findings list + callout + data table. Sidebar holds a headline stat, audit-scope stat, method paragraph, and cited authorities list.
3. **Recommendation** — Single column, three time-stamped recommendation cards (teal-topped, ocean-topped, full navy) with named deadlines. Bottom cost / exposure strip.

## Patterns

- **Header strip** is consistent across all pages: navy background, white wordmark right, document-type overline left in Forest Teal.
- **Meta bar** (mist white, 10px) appears on interior pages only, carrying brief code, section number, and status.
- **Footer strip** carries the document name and page number in Ocean Blue.
- **Numbered cards** ramp the top border colour (forest → ocean → navy) as you move through a sequence.

## Print readiness

These templates are A4-proportional but rendered at 800px wide for web preview. For a print-ready PDF:
- Set page size to A4 (210 × 297 mm) in the print dialog
- Margins are 25mm sides, 25mm top, 20mm bottom (baked in as 56px / 1131px ratio)
- Add 3mm bleed in the production tool if printing physically

> The visual chrome is implemented in `<style>` blocks inside `index.html`. Tokens come from `../../colors_and_type.css` — change a token there and every page updates.
