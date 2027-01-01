# Keynote Corporate — default corporate art direction (v4)

A self-contained, Apple-inspired editorial presentation system: restrained, bright, spacious, modern and business-appropriate. Do not copy Apple's slides or use its trademarks or fonts as branding. The visual reference is clarity, hierarchy and intentional spacing. Use a supplied corporate brand or requested visual language ahead of this default.

## A functional type system

Use one family throughout the presentation, **Inter** (regular 400 and bold 700). Its open-source [font family](https://github.com/rsms/inter) supports accessible, high-x-height forms and tabular numerals. The included static TTF files are distributed under SIL OFL 1.1; keep the license with them. Install the files on the destination device before editing, or use the supplied PDF for exact appearance. If Inter is unavailable, choose one verified installed corporate fallback (Arial on standard Office systems; Aptos only where installed), reflow the entire output and re-render. Never rely on silent font substitution. Do not redistribute or embed Apple SF Pro; use Apple's public [typography guidance](https://developer.apple.com/design/human-interface-guidelines/typography) as a conceptual reference only.

Size targets at 16:9 13.333 × 7.5 in; actual demand varies by font, viewing distance and language. Assign each visible text shape a semantic role before choosing a size. Do not use a single style for everything.

| Role | Default | Weight | Function |
| --- | ---: | --- | --- |
| Hero / cover | 48 pt | 700 | One dominant short statement; 40–60 allowed |
| Slide title | 34 pt | 700 | Communicate the message in one or two lines; 28–40 |
| Section kicker | 12 pt | 700 | Quiet navigation/context only; optional uppercase, slight tracking |
| Subtitle | 19 pt | 400 | Explain the title without stealing focus |
| Hero metric | 46 pt | 700 | Primary verified number, with unit/context; 32–68 |
| Card/section heading | 22 pt | 700 | Group name or supporting section label |
| Body | 18 pt | 400 | Main explanatory sentence; 16 pt minimum generally |
| Label | 13 pt | 700 | Axis/category or financial column header |
| Data | 17 pt | 700 | Important values in charts or comparisons, 14+ |
| Caption | 12 pt | 400 | Context and supporting labels, 11+ |
| Footnote | 11 pt | 400 | Required caveat, source, qualification, 10+ where necessary |
| Footer | 10 pt | 400 | Navigation and page identifier only, 9+ |

Use sentence case for headings; only sectional cues may be uppercase. Use bold selectively where hierarchy demands it. Avoid ambiguous blends of weights and novelty typography. Keep line spacing and tracking optical, not mechanically compressed. Measure line wraps and reserve at least one text-line worth of breathing room. Use aligned numeric columns, consistent precision and currency/units; enable tabular figures only if the authoring engine and font actually support them. Never change the underlying value or claim. Do not auto-shrink body text into unreadable type; reorganize the slide first. Footnotes are secondary, not disposable.

The machine-readable [role tokens](../assets/apple-corporate.tokens.json) and [native JS helpers](../scripts/keynote-corporate.cjs) implement explicit roles, primary font, consistent palette and floor checks. For a body of 18 pt use the `body` role, not the `heading` role at 18; roles are semantic. Helper validates the minimum; the designer still checks fit and reading order.

## Layout and palette

- 16:9, wide 12-column grid, ~0.72 in outer margins, aligned shared axis, 0.18 in nominal gutters.
- Neutral surfaces: white / pearl (#F5F6F8), charcoal ink (#171A22), cool muted slate (#515B69). One brand-compatible accent (#205ACD cobalt by default), pale tints sparingly. Dark graphite (#151D2D) for significant transitions or emphasis.
- Use large-scale editorial focal point, clear title/body contrast, wide whitespace, subtle rounded panels only where grouping serves a purpose; do not turn every slide into an app dashboard. Alternate hero, icon grid, process, chart, comparison, decision and closing according to the argument.
- Keep one strong result or story per slide. Use dimensional custom icons in a subdued monochrome/brand-accent family where meaning is improved. Avoid random decorations, tiny clipart, multiple competing gradients and fake glass panels.
- Charts default to native editable, precise zero baselines where appropriate, sparse neutral axes, direct labels, a single accent for the key data series. Keep the chart honest; labels and values take priority over effects.
- Use the user's existing brand if provided. If a source logo is visibly poor, retrieve the exact same current official brand asset from the organization's own website or media kit when authorized. Verify identity and logo lockup against the source before replacing; prefer SVG or high-resolution transparent PNG, keep aspect ratio, preserve brand colors, and note the official source privately. Never counterfeit, generatively redraw, stretch, or substitute an unrelated brand. Do not publish user/client logos or decks in shared examples.

## Deliver and verify

Open the actual exported PowerPoint/PDF at slide size; inspect all slides and all chart labels and footnotes. Validate source content and notes, confirm all text remains real editable text, verify PDF font resources (e.g. Inter-Regular, Inter-Bold) and review substitute fonts on the target device if possible. For a true font-fidelity handoff, provide the original licensed Inter font files or official download and a matching PDF. The PPTX itself does not automatically embed font files. Verify final output after adjusting any label. See [quality gate](quality-gate.md).

The generic editable seven-layout deck in `examples/keynote-corporate` demonstrates use of the type roles. It is not a fixed template that must be forced onto every source.
