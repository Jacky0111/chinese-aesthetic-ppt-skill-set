---
name: tang-timber-architecture
description: Design modern, content-adaptive presentations inspired by Tang timber architecture. Translate deep wood, cinnabar, earth yellow, horizontal span, layered support, and structural rhythm into a flexible visual language without literal architectural imitation or fixed example layouts.
---

# Tang Timber Architecture

Use this skill when a user wants slides designed or revised in the aesthetic of Tang timber architecture. Let each page respond to the content's length, information density, relationships, and narrative purpose. Before designing, read [`assets/README.md`](assets/README.md). For historical context or architectural claims, consult [`references/sources.md`](references/sources.md) as needed.

## Visual language

- **Color relationships:** Use deep wood tones as a grounded base, cinnabar sparingly for emphasis and cadence, and earth yellow with warm ivory for warmth and readable space. Adjust the balance to the content. Avoid a full-page sepia cast, red borders, or empty flat-color backgrounds.
- **Material:** Suggest depth with naturally varied fine wood grain, shifts in timber value, and raking warm light. Integrate texture into content areas, backgrounds, and selected components; vary its strength with information density. It must not remain an isolated backdrop or overwhelm text.
- **Structural translation:** Turn the horizontal and vertical order of beams and columns into information hierarchy and alignment rhythm. Translate interlocking, bearing, and layering into relationships among components, overlap, and visual emphasis. Express the reach of eaves through horizontal movement and spatial tension. These are organizing principles, not diagrams to draw on every page.
- **Atmosphere:** Aim for a strong, open, plainspoken, stable, and spatially expansive contemporary expression. Avoid dated faux-antique styling, stacked distressed paper, over-geometric structures, literal joinery showcases, and empty slides with only a wood texture or solid color.
- **Content adaptation:** Chronology may use a timeline or period narrative; structural relationships may use hierarchy, a path, or a concise diagram; multiple heritage categories may use staggered editorial groups; dense content may use clear divisions and concise explanations. Choose components from the actual content; these are options, not templates.
- **Flexible composition:** Vary each page's focal point, horizontal or vertical direction, texture flow, grouping, and negative space. The five examples are visual evidence only; do not copy their full-page composition, background placement, wording, or annotations.
- **Legibility:** Put body text, small labels, and chart notes in stable, lower-texture areas. Keep them clear of high-contrast grain, strong light, and color boundaries. Add a stable reading field, reduce local texture, or strengthen contrast when needed.
- **Historical boundaries:** Tang timber architecture spans regions, types, and building traditions. Nanchan Temple Main Hall and Foguang Temple East Hall are specific cases, not proxies for all Tang architecture. Do not present modern design translation as historical color measurement, architectural reconstruction, or a universal typology. See `references/sources.md` and `assets/README.md` for factual boundaries and image limitations.

## Using the resources

Read [`assets/README.md`](assets/README.md) before designing. Consult only the relevant page-role examples in `assets/examples/` when visual calibration is useful. Extract wood-tone relationships, texture density, horizontal movement, cinnabar cadence, warm light, and information hierarchy. Do not copy slide text, historical annotations, or full compositions; let the supplied content drive every page.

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
