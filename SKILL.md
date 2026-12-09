---
name: xxd-panel-375
description: "XXD Panel 375｜Die-Cut Sticker Callouts: keeps the photograph and turns the design side into a doodle-annotated photo-cutout meme on a warm white ground. It distils the subject and its hugging scene into one irregular organic cutout keeping real texture and natural hues, lifted off the achromatic ground by a die-cut white border and one wobbly marker outline in strong contrast. Centred slightly low with even margins, it sits beneath a bold two-line marker headline voiced in the first person about a concrete object, action or place — never reflective sayings, Simplified characters when Chinese — with a curved arrow, symmetrical callouts pointing inward, and sparse corner dashes. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-375 or asks for a die-cut photo sticker, marker callouts or playful meme layout from a photo."
---

# XXD Panel 375

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The transformed design keeps the photograph above in its true photographic look with no added words, while the lower half turns it into a doodle-annotated photo-cutout meme on a warm white ground. Distil the photo's subject together with the scene hugging it, cut along its silhouette into one irregular organic block that preserves its real photographic texture and original hues at natural chroma. Lift the photo block off the achromatic warm white ground with a die-cut white border and a single wobbly achromatic marker outline in strong value contrast, carrying a relaxed, playful sticker-meme aesthetic. Compose with central-axis symmetrical balance: set the photo block centred slightly low so it occupies most of the area with even margins on all four sides and anchors visual weight in the lower half. Centre a bold two-line headline at the top with a curved arrow leading to the subject, arrange short callouts symmetrically left and right with inward leader arrows, and scatter sparse dashes only in the empty corners. Write the headline as a first-person inner voice about a concrete object, action or place from the photo — never reflective sayings — using the same marker for all lettering in any requested language, with Simplified characters when Chinese. Reject an uncropped full background, an illustrated or recoloured subject, tinted ink or a dark coloured ground, missing white borders or double outlines, printed fonts, clutter outside empty corners, off-balance placement, reflective sayings, Traditional Chinese characters, and text on the photograph.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-375/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-375-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
