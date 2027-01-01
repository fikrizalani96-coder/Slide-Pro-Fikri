# Slide Pro Fikri v2 — Visual Transformation

**Turn amateur, cluttered slides into convincing, designer-led, editable PowerPoint presentations.** v2's default is a visual makeover, not a theme change or a generic template.

[Download the complete v2 skill](Slide_Pro_Fikri_v2.zip) · [Read the v2 workflow](SKILL-v2.md) · [Verification](VERIFICATION-v2.md)

![Slide Pro Fikri v2 transformation demonstration](before-after-v2.png)

## How to use

Download and unzip [Slide_Pro_Fikri_v2.zip](Slide_Pro_Fikri_v2.zip). Copy the full `slide-pro-fikri/skills/slide-pro-fikri` directory into your preferred agent's skills directory (for Codex, typically `~/.codex/skills/slide-pro-fikri`). The archive contains the skill, references, audit/compare/render tools, sample deck and source code.

Prompt: **Use $slide-pro-fikri. Transform this amateur deck into a premium presentation. Make the visual argument stronger, not just fonts and colors. Preserve every number, qualification, logo and speaker note, keep the text and charts editable, and show the final PPTX and before/after comparison.**

## What v2 does

1. Inspect the source and map exact facts, charts, notes and visual problems.
2. Art-direct a genuinely different composition for the audience and subject, using the right visual hierarchy for each slide.
3. Rebuild native editable slides, rather than placing the whole slide as a static image. Prefer a suitable reviewed PPT Master route or bespoke native authoring for complex makeovers.
4. Render every slide, inspect before/after, and repeat visual corrections. Structural and content gates catch lost text, changed data and notes; no automated score is a substitute for design judgment.
5. Deliver editable PPTX and useful preview while keeping private source documents private.

## Verified synthetic sample

- [Before PPTX](transformation-before-v2.pptx) · [After PPTX](transformation-demo-v2.pptx) · [Comparison](before-after-v2.png)
- Four slides rendered, visually inspected, with all source text, native chart data and speaker notes preserved. A negative test changing a source number was correctly rejected.
- Optional PPT Master v8.5.2 source is pinned; its attribution check passed and preflight identified missing dependencies in the test environment. The demo was created using the bespoke native fallback, not by claiming to have tested the upstream renderer.

## Original source and version history

[Slide_Pro_Fikri_v2.bundle](Slide_Pro_Fikri_v2.bundle) preserves the original Git history and all six pinned upstream Gitlinks. The GitHub web-uploaded distribution branch contains the downloadable archive and bundle; to view or edit the complete original source tree as a Git checkout:

```sh
git clone Slide_Pro_Fikri_v2.bundle slide-pro-fikri
cd slide-pro-fikri
# Optional, after reviewing licenses and dependencies:
git submodule update --init --depth 1 upstream/ppt-master
```

The upstream sources are independently owned and licensed. [Pinned source list](upstreams.json) · [Upstream roles](UPSTREAMS.md). No blanket upstream installation or external image API is required to use the skill instructions or local sample. The original [v1 archive](Slide_Pro_Fikri.zip) and [v1 demo](slide-pro-fikri-demo.pptx) remain available.
