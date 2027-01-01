# Slide Pro Fikri v3 — Visual Transformation + AI Icon Studio

**Turn amateur slides into a polished, editable designer-led PowerPoint.** New in v3: original, custom AI-generated icons tailored to your presentation's visual language, with transparent cutouts and real PPTX embedding.

[Download v3 complete skill](Slide_Pro_Fikri_v3.zip) · [Read v3 skill](SKILL-v3.md) · [AI Icon Studio workflow](AI-Icon-Studio.md) · [Verification](VERIFICATION-v3.md)

![Original generic AI-generated icon family](ai-icon-atlas-preview.png)

## How to use

Download and unzip the [complete v3 package](Slide_Pro_Fikri_v3.zip). Copy the full `slide-pro-fikri/skills/slide-pro-fikri` directory into your agent's skills directory (Codex usually `~/.codex/skills/slide-pro-fikri`). The full package also includes the original independent workflow, pinned MIT [Custom Icons Skill](https://github.com/JKc66/custom-icons-skill), license, tools, examples and validation scripts.

> Use $slide-pro-fikri. Transform this amateur deck into a designer-quality presentation. Create high-quality original AI-generated icons as a cohesive visual family, embed them as individual picture objects, preserve all source facts, logos, speaker notes and chart data, keep text and charts editable, and show a rendered before/after comparison.

## What's new

- Semantic icon mapping and consistent visual art direction from the supplied deck.
- Real generation through the host's [official imagegen skill](https://github.com/openai/skills/blob/main/skills/.system/imagegen/SKILL.md).
- Transparent icon atlas slicing, trimming, normalization, PNG embedding and accessibility descriptions. The included helper prepares existing generated images; it does not itself generate images.
- Optionally use the pinned Custom Icons Skill for raster/vector format routing and asset validation.
- Bespoke visual transformation, native editable PowerPoint and strict content/render QA from v2 remain.

## Verified examples

16 original 3D navy-and-gold icons were generated and independently validated: 512×512 transparent PNGs with matching canvases. The workflow was applied to a real 14-slide deck; all 14 rendered, 2 native charts and 14 speaker notes retained, and strict visual-only comparison against the previous makeover passed. That private deck is **not** in the repo.

![Earlier v2 synthetic transformation](before-after-v2.png)

[v2 before PPTX](transformation-before-v2.pptx) · [v2 after PPTX](transformation-demo-v2.pptx) · [v2 archive](Slide_Pro_Fikri_v2.zip) · [v1 archive](Slide_Pro_Fikri.zip).

## Full source

[Git bundle v3](Slide_Pro_Fikri_v3.bundle) retains original history and seven pinned upstream Gitlinks. The browser-distributed archive includes the complete authored skill plus vendored MIT custom-icons source and license. Use:
```sh
git clone Slide_Pro_Fikri_v3.bundle slide-pro-fikri
cd slide-pro-fikri
```
[Pinned upstreams](upstreams.json) · [Upstream roles](UPSTREAMS.md). No blanket third-party install or API key required for local normalization or validation; actual generation requires a capable host image tool.
