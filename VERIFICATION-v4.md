# Verification record — v2 visual transformation

**Synthetic demonstration only.** No customer, user or company documents are included. The four-slide source was intentionally plain, not a real customer's deck.

- `before.pptx` and `after.pptx` were generated locally with native PowerPoint text and charts. Both converted to four-page PDFs using LibreOffice. The rendered eight pages were inspected side by side. The main changes are a focal 12→7 day visual, direct labels and hero metric on a real native sales chart, ordered timeline and strong decision slide.
- `compare-decks.py --mode visual-only` passed for the four-slide makeover, preserving all source text, precise chart labels and series values, and speaker notes. An intentionally changed target in a separate test failed the strict content gate. `validate-pptx.py` passed 4 slides, 1 native chart, 4 notes parts and XML/ZIP checks. Rendered contact sheet is included. These structural checks are not an aesthetic benchmark against other engines.
- [PPT Master](https://github.com/hugohe3/ppt-master) was checked out at the exact upstream Gitlink `a75f83209f125be8fc57b213def55fb6bdff04d0` (v8.5.2); its attribution guard succeeded. Its official `beautify` preflight correctly stopped with two missing packages (`skia-pathops>=0.9.2` and `uharfbuzz>=0.50.0`) and optional Flask advisory. No upstream deck generation was claimed, no guard bypass or package installation performed. In a compatible environment, follow the upstream official installation and route. The demo uses the independent bespoke PptxGenJS fallback.
- v1's six-slide synthetic quick starter remains available. The six upstream pins remain unchanged; source licensing and attribution are preserved by referencing their official repositories.

## v3 icon workflow
Generated one original transparent 4×4 atlas; normalized 16 individual cutouts, no edge-review flags. Inspected rendered cutouts and a real 14-slide private deck; all 16 concepts embedded, 2 editable charts and 14 notes preserved. Visual-only structural comparison against the preceding makeover passed; private deck and source are not published. Example atlas/preview contain generic concepts only.
Upstream MIT raster validator passed all 16 transparent icons, with matching 512×512 canvases and transparent corners.

## v4 Keynote Corporate
- 7-slide generic editable template: rendered, inspected, validated; 1 native chart. Role helpers use Inter Regular/Bold and reject role sizes below minimum.
- 14-slide private demonstration: recreated with palette and typography roles; new 16-icon family; exact same three brand identities retrieved from official websites. Strict text, chart and notes comparison to v3 passed, 2 native charts and all 14 notes retained. All pages visually reviewed; slight quadrant collision was corrected and rendered again.
- PDF font resources showed only Inter Regular and Bold in both decks. Source PPTX uses editable Inter text, not flattened imagery. Inter fonts (OFL) are included separately, not embedded in PPTX.
- Private slide deck, official client logo assets and financial figures are excluded from publication.
