---
name: minnan-red-brick
description: Design content-adaptive presentations inspired by Minnan red-brick architecture through brick red and swallowtail gray, fired-clay texture, brick-stone transitions, and graceful roofline rhythm; do not present bricks or complete buildings as standalone subjects.
---

# Minnan Red Brick Architecture

Use this skill when the user wants to design or revise a presentation inspired by Minnan red-brick architecture. Let content length, information density, logic, and slide purpose determine each composition. Integrate brick, stone, masonry order, and spatial atmosphere into the page's visual language instead of displaying components as objects. Read [`assets/README.md`](assets/README.md) before designing; consult [`references/sources.md`](references/sources.md) as needed for regional history, craft, or architectural claims.

## Design language

- **Color:** Build the palette around brick red, swallowtail gray, and warm ivory. Brick red establishes regional identity, gray adds restraint and structure, and ivory protects reading space. Adjust their balance to the content; avoid a single red field or letting ivory overwhelm the brick character.
- **Clay texture:** Suggest fine grains, natural firing variation, tiny pores, narrow mortar traces, and slight edge irregularity. Integrate texture into background layers, page edges, dividers, and information fields. Keep body text and annotations on stable, high-contrast areas. Do not repeatedly place loose bricks or turn brick samples into the slide subject.
- **Masonry rhythm:** Translate staggered joints, interweaving, overlap, density, and variation within repetition into hierarchy, section boundaries, chart groups, and pacing. Let content determine the combination. Do not tile the page with a repeated brick pattern or require the same motif on every slide.
- **Swallowtail cadence:** Use a gently rising curve, restrained turns, and shifts in height to guide attention or shape an edge or background layer. Suggest the rhythm rather than drawing a roof; do not make a swallowtail outline a fixed header or border.
- **Brick-stone transition:** Express brick and swallowtail gray/ivory through material transitions, offset boundaries, local depth, and contact shadows. Unless the content specifically discusses the technique, do not substitute a standalone wall photograph or material callout diagram for page design.
- **Space and light:** Use foreground/background layers, partial occlusion, perspective, soft side light, contact shadows, and whitespace to convey architectural depth and courtyard atmosphere. Spatial forms must support titles, reading areas, charts, or components. Avoid complete buildings, fortresses, panoramic walls, and isolated 3D ornament.
- **Content adaptation:** Historical development may use chronology or narrative sections; craft relationships may use comparison or process; space and climate may use an open relationship diagram; regional memory may use a concise closing. These are options, not templates. Design charts, tables, and information components around the actual relationships in the content.
- **Character and readability:** Preserve warmth, simplicity, craft, composure, and contemporary architectural editorial quality. Keep body text, small text, and chart annotations on areas with stable value and low texture. Add a light reading field or reduce local texture when needed; material effects must not compromise readability.
- **Historical scope:** Minnan regions, periods, house types, and construction practices vary. Do not generalize a documented chronology or specific spatial practice into a universal feature of every Minnan building. Modern color, texture, and composition are design interpretations, not historical reconstructions.

## Visual references

Read [`assets/README.md`](assets/README.md) first. Consult the relevant page in `assets/examples/` when calibrating brick-red/swallowtail-gray relationships, integrating fired-clay texture into a page, or tuning spatial depth and information layout. These user-approved images are modern design references, not historical architectural photographs, reconstructions, or fixed templates. Extract material relationships, texture strength, curve cadence, spatial depth, and information treatment only; do not copy complete compositions, wording, or element placement.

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
