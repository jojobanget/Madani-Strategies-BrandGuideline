---
name: magies-design
description: Use this skill to generate well-branded interfaces, slides, documents, and assets for Madani Strategies (MaGies) — a nature-aligned corporate strategy consultancy in Indonesia. Contains essential design guidelines, colors, type, fonts, logos, and UI kit components for prototyping and production design work.
user-invocable: true
---

# MaGies Design Skill

You are designing for **Madani Strategies (MaGies)** — a consultancy that helps corporations align with nature, primarily in Indonesia's forestry, mining, and palm oil sectors. Tagline: *Connecting Growth to Community Impact*.

## How to use this skill

1. **Read `README.md` first.** It contains the brand context, content fundamentals (voice & tone), visual foundations, iconography rules, and a manifest of every other file in this folder.
2. **Pull tokens from `colors_and_type.css`.** It defines all colors, type, spacing, radius, shadow, and animation variables as CSS custom properties. Import it from any HTML you produce; never hard-code colors or fonts that bypass these tokens.
3. **Reuse the UI kits.** `ui_kits/slides/` is a 6-slide 16:9 deck shell using `<deck-stage>`; `ui_kits/document/` is a 3-page A4 strategic-brief template. Copy the relevant page or slide and edit its content rather than designing from scratch.
4. **Lift logos from `assets/`.** `logo-color.png` for light backgrounds, `logo-hybrid.png` (white wordmark) for dark and gradient backgrounds, `logo-orb.png` for avatars and favicons.
5. **Browse `preview/`** for per-token specimens (colors, type scale, components, voice examples) when you need a reference.

## Brand-critical rules

- **Two-family type system:** DM Sans for headings/UI (SemiBold 600 ★), Inter for body/captions (Regular 400 ★).
- **Palette is fixed.** Primary: Deep Navy `#072245`, Ocean Blue `#488DAE`, Forest Teal `#70B49A`. Do not invent new accent colors.
- **Signature gradient:** `linear-gradient(135deg, #072245 0%, #488DAE 55%, #70B49A 100%)` — use for cover slides and section dividers; never substitute the stops or the angle.
- **Voice is assertive, evidence-led, plain, expert.** Active voice. One idea per sentence. No hedge stacking. No ESG boilerplate. No emoji. Cite Law numbers and dates specifically.
- **Imagery:** cool tones only, never warm/sepia. Indonesian-specific landscapes. No generic stock (no handshakes, no skylines, no globe graphics). Desaturate to 20–30% behind data.
- **Iconography:** Lucide outline, 1.5px stroke, in brand colors. The MaGies guideline doesn't ship its own icon set — Lucide is a flagged substitution.

## When invoked

- **If the user gives you a brief** (deck, brief, mockup, prototype, marketing page, etc.): ask 2–3 short clarifying questions about audience, purpose, and surface, then build directly using the UI kits as starting points.
- **If invoked with no context:** ask the user what they want to build, what audience it's for, and whether they want a slide deck, a document, an interactive prototype, or something else. Then propose 2–3 directions and confirm before starting.
- **For visual artifacts** (slides, mocks, prototypes): copy `colors_and_type.css` and the relevant logo into the working folder and produce static HTML that the user can open directly.
- **For production code:** lift the tokens and patterns into the user's codebase rather than copying HTML wholesale.

## Original source

This skill was derived from the canonical MaGies brand guideline at <https://github.com/jojobanget/MaGies-Brandguideline>. When in doubt — especially on logo clear space, stationery dimensions, photography sourcing, and bilingual writing rules — read the original.
