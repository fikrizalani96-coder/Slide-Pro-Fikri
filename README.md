# Slide Pro Fikri

One reusable, presentation-focused AI agent skill for native editable PowerPoint, executive storytelling, premium styling, image-led visual direction, reference reconstruction and delivery QA.

## Start here

Download [Slide_Pro_Fikri.zip](Slide_Pro_Fikri.zip) and unzip. The package contains the full skill and source tree, original Git bundle, pinned upstream list, scripts, documentation, five themes, seven starter slide types, and an editable demo deck. To use it with Codex, copy the whole `slide-pro-fikri/skills/slide-pro-fikri` folder to your preferred agent's skills folder and invoke `$slide-pro-fikri`.

The browser-uploaded repository carries the complete source package and original Git history as a bundle because a direct Git push was not available. For a checkout preserving the original commit and all six pinned upstream submodules, download [Slide_Pro_Fikri.bundle](Slide_Pro_Fikri.bundle), then:

```sh
git clone Slide_Pro_Fikri.bundle slide-pro-fikri
cd slide-pro-fikri
# Optional; downloads the six public upstreams; review licenses and scripts first.
git submodule update --init --depth 1
```

You do not need the upstream clones to run the standalone skill or starter generator. To use the starter after unpacking the source directory, install its declared Node dependency, then run `npm run demo` and `npm run validate`.

## Preview

![Six-slide demonstration](preview.png)

- [Editable demo deck](slide-pro-fikri-demo.pptx)
- [PDF preview](slide-pro-fikri-demo.pdf)
- [Six pinned original sources](upstreams.json)
- [Source roles and project links](UPSTREAMS.md)

The demo is intentionally synthetic. Six slides were generated, validated structurally and rendered for visual inspection; a native chart and editable text are present. Upstream specialist engines were not executed. Original projects remain separately owned and licensed; inspect the upstream licenses before use or redistribution.
