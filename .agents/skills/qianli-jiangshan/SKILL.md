---
name: qianli-jiangshan
description: Design content-adaptive presentations inspired by Northern Song blue-green landscape painting through mineral azurite and malachite hues, silk texture, and handscroll spatial rhythm; do not reproduce the original painting or fixed example layouts.
---

# A Thousand Li of Rivers and Mountains

Use this skill when a user wants a presentation inspired by the aesthetics of *A Thousand Li of Rivers and Mountains* and Northern Song blue-green landscape painting. Let content length, information density, logic, and narrative purpose determine each composition. Build coherence through mineral color layers, silk texture, spatial depth, and handscroll rhythm. Read [`assets/README.md`](assets/README.md) first; consult [`references/sources.md`](references/sources.md) as needed for the work's date, attribution, dimensions, pigments, or painting methods.

## Design language

- **Color:** Use mineral stone blue and stone green as the defining hues, silk ivory for whitespace and reading areas, and restrained ochre for warm-cool transitions. Muted gold is only a contemporary accent; do not claim it as a historical pigment in the work. Adjust color proportions to information density rather than enforcing fixed values or ratios.
- **Material and layers:** Suggest fine silk fibers, mineral pigment granulation, layered pigment density, translucent color veils, and soft luster. Integrate texture around text, components, and background layers; do not substitute a full scenic illustration or isolated color blocks for page design. Avoid coarse distress and dense grain that harms legibility.
- **Spatial atmosphere:** Translate distance, emptiness and solidity, gathering and dispersal, and opening and closure into foreground/background layers, shifting visual focus, and whitespace. Abstract landscape motifs may appear as color layers or local rhythm; do not use the original painting as a full-slide background or pile up peaks, rivers, pavilions, or clouds merely to signal the style.
- **Handscroll narrative:** Translate gradual unfolding, continuous viewing, and shifting viewpoints into deck-level narrative continuity, pacing, and changes of focus. Do not require every slide to be horizontal or force continuous color bands, mountain contours, or fixed transitions.
- **Content adaptation:** Let the input determine page structure, information components, and focal hierarchy. A work dossier may foreground key facts and provenance; a page on viewing methods may compare viewpoints; color, technique, or collecting history may use comparison, process, layers, or narrative components. These are options, not templates. Vary compositions while keeping mineral blue-green color, silk texture, spatial depth, and mood coherent.
- **Legibility:** Keep body copy, small labels, and chart annotations on stable, low-texture areas away from bright pigment, dense grain, and color boundaries. Add a quiet reading field or reduce local texture when needed.
- **Historical and design boundaries:** Use reliable sources for historical claims about color, pigments, and the work. Examples are modern design interpretations, not details cropped from the original, artifact images, color measurements, or reconstructions. Muted gold, palette ratios, enhanced silk texture, and layout are design choices. Source discrepancies are documented in the references; do not state disputed figures as settled facts.

## Reference assets

Read [`assets/README.md`](assets/README.md) first for the approved examples and their boundaries. Consult relevant files in `assets/examples/` when calibrating silk texture, mineral blue-green color, whitespace, hierarchy, or ending mood; there is no need to load every image for every task. Extract the design language only. Do not reproduce a full composition, wording, pigment placement, or element arrangement. Let actual presentation content drive every slide.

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
