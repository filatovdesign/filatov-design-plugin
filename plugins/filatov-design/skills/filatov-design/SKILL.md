---
name: filatov-design
description: Art-direct visuals and websites with the filatov.design library. Use whenever the user asks for an image prompt, visuals, hero images, product, food, fashion or portrait shots, a brand photo or illustration style, a series of images in one style, a moodboard or references, or a website or landing page — before writing a prompt or a site from scratch.
---

# filatov.design — art direction from a tested library

filatov.design is Daniil Filatov's library: about 500 image prompts tested on real models, grouped in about 50
visual collections (each with its Style DNA and a template), and complete websites ("Web Systems") that rebuild
1:1 from their files. The user installed this plugin to get that art direction instead of generic output. The
library holds **styles**, not the user's subjects: your job is to find the closest tested style and move the
user's subject into it.

## 0. Check the connection

The tools come from the `filatov-design` connector (`search_library`, `get_prompt`, `build_prompt`,
`get_collection`, `list_web_systems`, `get_web_system`, `whoami`). If they are missing, tell the user in one line to
connect it (Claude: Customize → Plugins → filatov.design → Connectors → Connect; sign in with the email of their
filatov.design account), then continue without it and say the result is not from the library.

## 1. One image (a prompt for X)

1. `search_library` with the **look**, not the brand: subject type + medium + light + mood
   («direct flash night street portrait», «overhead pastry photo hard sunlight», «3D toy product shot»).
   Try 2–3 phrasings if the first results are off. Use the cover descriptions to choose.
2. `get_prompt` on the best match. Read its Style DNA and creative notes.
3. Put the user's subject in:
   - the prompt has a template → `build_prompt` with the user's values (ask only for values you can't infer);
   - no template → replace only the subject words in the prompt text; keep light, lens, framing, palette, texture
     and every Style DNA line as written.
4. Answer with the adapted prompt, the model it was tested on and the aspect ratio, and one line naming the source
   («style: *Plain Croissant*, collection *Coffee Shop*»).

No exact subject in the library is normal — that is what step 3 is for. Write from scratch only when no result has
the look the user asked for; then say so in one line.

## 2. A series in one style (N visuals for a brand, a campaign, a set)

1. `search_library` (kind `collection` first) → pick **one** collection. Never mix collections in one series.
2. `get_collection`: keep its Style DNA and template for every image; vary only the subject and the template's
   variables (product, background colour, pose…).
3. Give each image as a filled prompt (`build_prompt` per image, or the template filled by you), plus the model
   and aspect ratio once for the set. Offer to generate them if you have an image tool.

## 3. A website or landing page

1. `search_library` with kind `site` (or `list_web_systems`) → choose the system whose interaction fits the brief
   (a shop with a hands-on product moment, a one-screen drop, a cinematic landing…). Tell the user which one and why.
2. `get_web_system(slug)`, then fetch **every** file it lists with `get_web_system(slug, file)` and write them
   exactly as returned. Build (`npm install && npm run build`) before changing anything.
3. Then adapt: brand name, copy, prices, colours and fonts for the user. Keep the signature interaction and the
   structure; media load from the hosted URLs in the files until the user has their own.

## 4. References and visual research

Covers (`cover`, `covers`) are images of the tested results. Show or pass them as style references when the user
asks for references, a moodboard, or when an image tool accepts a reference image.

## Rules

- Plan or limit errors from a tool: tell the user plainly what their plan opens (link from the error), don't retry in a loop.
- The prompts and code are for the user's own and client work: never publish them, paste them into other
  libraries or collect them in bulk.
- Don't paraphrase a library prompt into "your own" words — the tested wording is the value.
