---
name: palace-caisson
description: Create content-adaptive presentations inspired by the layered spatial order, mineral blue-green painting, and aged surfaces of palace caisson ceilings; express courtly depth without copying fixed motifs or layouts.
---

# Palace Caisson

Let the content determine page structure and information density. Build recognition through layered space, mineral stone-blue and stone-green tones, restrained gold, and the patina of historic painted surfaces. Read [`assets/README.md`](assets/README.md) before designing. Historical evidence and interpretation boundaries are in [`references/sources.md`](references/sources.md).

## Visual language

- **Color:** Use stone blue and stone green as the main color layers, with gold reserved for limited focal accents, fine rules, or highlights. Adjust proportions to the content; do not present this palette as a universal historical scheme for all palace caissons. Warm gray, paper tones, or deep ink may support legibility.
- **Material:** Translate mineral pigment granularity, layered edges, subtle wear, and accumulated time into the visual system. Mural-like texture is a modern visual interpretation; it does not imply that caissons are made from mural materials. Let texture support the page rather than appear only as an isolated ornament.
- **Spatial hierarchy:** Derive depth, focus, and information hierarchy from the caisson's layered and upward-converging structure. Abstract square, octagonal, and circular relationships only when useful to the content; they are not required on every slide and should not become repeated frames or badges.
- **Figurative motifs:** The examples do not reproduce the dragon holding a pearl in the Hall of Supreme Harmony caisson. Unless a page specifically discusses a historical motif and a literal image is needed for understanding, avoid dragons, flowers, auspicious animals, or complete caisson patterns. Prefer their color relations, density, structural rhythm, and spatial mood.
- **Content adaptation:** Explain structure with an exploded view, hierarchy labels, or comparison; present history and conservation with timelines, material layers, or evidence cards; use a strong title, concise annotations, and open space for argumentative content. Layout, components, and density must change with the input; do not reuse example pages as templates.
- **Professional typography:** Maintain clear contrast for headings, body copy, annotations, and charts over textured surfaces. Keep small text away from gold highlights, dense pigment grain, and abrupt tonal boundaries. Add a stable reading field or reduce local texture when needed.
- **Historical boundaries:** Caissons vary by period, building, and craft tradition. Do not generalize a single example. Pigment evidence for stone blue and stone green comes from specific architectural painting samples and is not automatically a pigment analysis of the Hall of Supreme Harmony caisson. Consult [`references/sources.md`](references/sources.md) for claims.

## Using the resources

Read [`assets/README.md`](assets/README.md) first. When visual calibration is useful, consult the relevant image in `assets/examples/`. Extract color, material, texture, hierarchy, and mood only; never copy the full composition, wording, or element placement. Let the actual content drive each page.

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
