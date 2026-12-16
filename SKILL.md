---
name: xxd-panel-430
description: "XXD Panel 430｜Ink-Pen Almanac: keeps the photograph above and turns the lower half into a black-and-white ink-pen almanac page on a pure white ground. The subject becomes a solid-ink silhouette, revealed inside the black only by reversed white lines, while objects become small icons and data in a hand-drawn grid. Pen line, solid ink, reversed outlines and dense hatching stay black and white only, stern yet wry, with no hues from the photograph. One headline names a concrete object, action or place from the photo beside one English word; cells hold column annotations, some reversed out in white, with no reflective musings. Chinese, when used, is in simplified characters, and the letters share the ink pen. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-430 or asks for an ink-pen almanac, solid-ink silhouette or deadpan column notes from a photo."
---

# XXD Panel 430

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The transformed design keeps the photograph above, true to its photographic look and with no added words, and turns the lower half into a black-and-white ink-pen information illustration in the manner of a Chinese almanac page on a pure white ground. The subject becomes a solid-ink silhouette on the central axis, standing on the horizontal dividing line and appearing inside the black only through reversed white lines, while objects become small icons and data in a hand-drawn grid. Pen line, solid ink blocks, reversed white outlines and dense hatching carry a black-and-white monochrome of strong contrast, stern yet wry, taking no hues from the photograph. The grid is dense but orderly and weighted low; image and text fill most of the lower half, a hairline left at the bottom and even margins on the other sides, nothing touching the edge. One headline names a concrete object, action or place from the photograph, with one English word beside it; the cells hold column annotations, some reversed in white, with no reflective musings. Text may be in any language, Chinese in simplified characters, lettered with the same ink pen as the picture. Reject a coloured or photographic lower half, hues from the photo, an outline without solid ink, a silhouette not revealed by reversed white lines, an empty or uniform grid, reflective musings, traditional Chinese characters, a different lettering hand, anything touching the edge, and a headline that does not name a concrete object, action or place beside one English word.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-430/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-430-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
