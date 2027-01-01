# Custom AI Icon Studio (v3)

Use this branch when the user wants distinctive new imagery, custom icons, premium pictograms or a truly bespoke visual language. These are generated specifically for the concepts and deck rather than downloaded clip art or emoji. Use plain native shapes or diagrams when they communicate data more accurately.

## 1. Map concepts to icons
Audit the slide content and identify which visual anchors add meaning. Produce a manifest: concept, semantic slug, target slides, role (hero, explanatory, process, supporting), intended displayed size, and optional accessibility description. Preserve brand logos as supplied; never generate a replacement logo or fake a person's portrait. Avoid decoration on financial tables/charts if it competes with evidence.

## 2. Set a visual family
Choose one direction suited to the deck and audience: editorial duotone, enamel-and-metal dimensional, soft clay, restrained monoline, geometric vector, or illustrated ink. Specify palette, consistent viewing angle, proportions, focal light, detail level, and actual alpha background. In a small icon, silhouette wins over texture. Use original image generation for premium bitmap illustrations; use authored SVG when editable geometric icons are explicitly preferred. Never mislabel library icons or SVG code as image-generator output.

## 3. Generate and inspect
Use the installed official [OpenAI imagegen skill](https://github.com/openai/skills/blob/main/skills/.system/imagegen/SKILL.md) with the host's image-generation tool. Its CLI/API alternative requires explicit user choice and credentials; if no generator is available, report the limitation instead of claiming images were generated.
For a related icon family, a single regular sprite atlas can lock material, palette, angle, lighting and detail. Define exact rows/columns and semantic order. Leave generous gutters; ask for genuine transparent alpha, no words, no halo, no panel borders and no detached artifacts. For an oversized hero or any failed cell, generate a separate high-resolution asset. Do not send full confidential slides or identifiable names to external generators; only generic concept/visual specifications unless the user authorized the data transfer.

Example prompt: "One transparent 2-by-2 square icon atlas; each standalone cell center has matching satin-gold and navy enamel isometric 3D icon. Top row: compass, book. Bottom row: handshake, gear. Equal optical scale, clear silhouette, wide gutters, no text, no tile backgrounds. Same camera and light."

## 4. Prepare production assets
For an alpha atlas with equal cells, run:
```sh
python3 skills/slide-pro-fikri/scripts/split-icon-atlas.py atlas.png --cols 2 --rows 2 --names compass,book,partnership,gear --out icons
```
Dependencies: Python 3, Pillow, NumPy and SciPy. The helper checks alpha, removes small isolated alpha specks, trims, centers onto padded 512px square canvases, and records source bounds and edge-review warnings. A higher pixel count from resizing does not create new source detail. Open each cutout on both the real light and dark slide backgrounds to inspect transparency, clipping, edge contamination, consistent visual size, silhouette and semantic meaning. If cells overlap, crop manually or regenerate. If input has no alpha, regenerate or use a reviewed transparent-background cleanup route. Never use a guessed background removal that erases legitimate detail.

An optional upstream [Custom Icons Skill](https://github.com/JKc66/custom-icons-skill) provides raster cleanup, SVG tracing and validation guidance (MIT). The pinned MIT skill is also included at third_party/custom-icons/skills in the complete distribution. It is an optional format-routing and asset-validation dependency; read its license and review code before execution. Its validator can check transparent corners and matching dimensions with --require-transparent-corners --require-matching-canvas. This integration is independently authored for PowerPoint.

## 5. Embed as actual PowerPoint objects
Place each PNG or supported SVG independently as an embedded picture in the PPTX package; do not link to an external URL or flatten the entire slide. Fit aspect ratio, use a consistent optical box, keep icons sharp at display size, and add accurate alt text. Keep titles, labels, numeric visuals, chart series, speaker notes and required logos native and editable. Raster icons are separate movable/resizable assets, not editable vector internals.

Reserve larger illustration icons for concept grids, cover metaphors and process steps; use small anchors on supporting sections. Don't force icons onto every slide. Ensure labels are separate from imagery, text does not overlap, and illustrations never imply a new claim.

## 6. Verify in the real deck
Count unique embedded assets and placements; open the PowerPoint/PDF and inspect all rendered slides. Check transparent padding against backgrounds; each icon must still be legible at slide viewing size. Compare source/output facts, wording, notes and charts using the existing QA gate. Keep a private local asset manifest; never place supplied client material or actual decks in a public example. Only generic original demonstration assets belong in this repo.
