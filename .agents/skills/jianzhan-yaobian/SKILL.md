---
name: jianzhan-yaobian
description: Design presentations with Jian ware Yaobian’s deep black ground, shadowy blue iridescent spots, and restrained silver glints. Adapt layouts to content; do not copy example compositions.
---

# Jian Ware Yaobian

Choose page structures to fit the content and use deep black, shadowy blue, and shifting iridescence as a coherent visual language. Read `assets/README.md` first and consult relevant examples as needed. Follow `references/sources.md` for historical claims and keep collection evidence separate from modern visual interpretation.

## Visual language

- **Color:** Use near-black, charcoal, and ink blue as the ground. Bring out the iridescent spots with deep indigo, cobalt, shadowy blue, and restrained blue-violet. Silver-white belongs only in small text, fine rules, or pinpoint highlights as a modern design accent, not as a historical glaze claim.
- **Material and texture:** Suggest the depth, gloss, and changing light of a black glaze. Build identity with irregular clusters of crystalline spots in varied sizes and their surrounding graduated halos. Let the texture gather densely or disperse into open space. Avoid generic starfields, regular rings, neon-tech effects, and unsupported crackle patterns.
- **Gloss:** Reveal blue iridescence locally and shift its emphasis with the page’s focal point. Preserve large dark areas and subtle tonal depth; avoid uniform blue gradients or blown-out silver light.
- **Composition and hierarchy:** Choose title pages, explanatory diagrams, timelines, comparisons, or data components according to the information. Texture may extend across backgrounds, cards, and charts, but reduce it in dense text areas or provide a stable dark text field.
- **Readability:** Body text, small labels, and chart annotations need strong contrast; keep them off bright spots and shifting halos.
- **Objects:** Express the style abstractly through black glaze, crystalline spots, and iridescence by default. Add a Jian bowl only when the content calls for it.

## Resource use

All paths are relative to this skill folder. Read `assets/README.md`, then select the examples in `assets/examples/` that fit the task. Observe the black tonal range, crystal-spot shapes, blue-violet halos, silver pinpoints, and text contrast. Extract the visual language; do not copy full compositions, wording, or element placement. Compose each slide around the actual content.

## Default typography

Applies to every slide this skill creates or revises (slide images and editable slides) and takes precedence over the letterforms shown in example images.

- **Titles:** Song (Ming) typeface in bold, for example SimSun or Noto Serif CJK. Titles are slide titles, section titles, and the main title of cover and ending slides.
- **Body and all other text:** Hei (Gothic sans-serif) typeface, for example SimHei or Noto Sans CJK. This covers subtitles, subheadings, body copy, data, chart labels, notes, and footers; vary the weight with hierarchy, importance, and the visual design.
- **Image generation:** State in the prompt that titles use a bold Song-style serif and all other text uses a Hei-style sans-serif. Check the rendered letterforms; if they differ, regenerate or use editable text layers, and tell the user if neither is possible.
- **Exceptions:** Use other typefaces only when the user explicitly asks; use calligraphy only when the user requests calligraphic elements. Express style differences through color, material, and layout, not by changing the default typefaces.
- **Other scripts:** For scripts Song and Hei typefaces do not cover, substitute faces of similar character as described under "Multilingual output".

## Multilingual output

This section takes precedence over any other statement in this skill about language or reading direction. Default typefaces are set under "Default typography"; this section only governs substitutes for other scripts.

- **Instruction language is not output language:** This file is written in English; it does not set the language of the presentation.
- **Choosing the output language automatically:** Follow the user's explicit choice. Otherwise infer it from the language and intent of the current input (slide content, request wording, context). No language is fixed, and neither the repository nor the instruction language is a default. Any language and mixed-language content are in scope.
- **Preserve the user's wording:** Never translate, rewrite, convert between Simplified and Traditional Chinese, or transliterate supplied content on your own initiative, including names, quotations, code, numbers, and units. Translate only when explicitly asked. Supplied text must appear character for character, including punctuation, capitalization, numbers, and units: add no terminal punctuation and swap no marks; line breaks may move but must not add or remove characters. If the requested output language differs from the supplied text and translation was not mentioned, no fixed follow-up question is needed: decide the language of newly written text from the user's input and keep the supplied text as it is.
- **Fit layout to the text:** Adjust type hierarchy, line breaks, columns, and slide count to actual text length. Do not force content in by shrinking it past legibility or clipping it.
- **Font coverage:** Use an available font that covers the target script, with no missing or invented glyphs. For scripts that Song and Hei typefaces do not cover, set titles in a bold serif of similar character and all other text in a matching sans-serif.
- **Reading direction:** For right-to-left scripts such as Arabic and Hebrew, mirror alignment, reading order, timelines, and process flow, keeping numbers, Latin words, and punctuation correct in mixed text. Use vertical setting only when the script supports it and the content calls for it.
- **Scope:** This section governs presentation content and layout. Layout advice, including calls for short captions, does not authorize cutting or condensing the user's wording. If supplied text conflicts with checkable history or this skill's historical boundaries, point it out and change it only after the user confirms.
- **Change the language, keep the style:** Preserve this skill's color, material, texture, gloss, depth, character, and atmosphere. Chinese text in example images is sample text: do not copy it or treat it as the default language.
- **Check before delivery:** When calling image generation, quote the slide text exactly in the prompt and state that no punctuation may be added, removed, or replaced. Before delivery, compare the text actually rendered with the user's text character by character, including the end of every line; fix or disclose any difference, and report what the image really shows. Also look for missing glyphs, misspellings, broken lines, and direction errors. If image generation cannot render a script reliably, use editable text layers; if that is not possible, tell the user.
