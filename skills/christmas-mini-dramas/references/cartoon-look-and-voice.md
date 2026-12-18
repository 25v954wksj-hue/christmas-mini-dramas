# Look and voice (every style)

The detail behind PLAYBOOK.md Sections 2, 2a, 3 and 6. Every text in a code block or table cell is copied from PLAYBOOK.md; if the two ever differ, PLAYBOOK.md wins. The drama is a **3D cartoon** by default; the user may name another style at intake, and one row below is then used for the whole drama.

## 1. Style rows (copied from PLAYBOOK Section 3)

The user's **Style** answer picks one row. Missing → **3D cartoon**. Everything in the row is fixed for the whole drama.

| Style | **Stylize Character** preset (Section 4a) | **Image Type** | STYLE NOUN |
|---|---|---|---|
| **3D cartoon** (default) | **Style: 3D Pixar** | **Image Type: 3D** | `3D Pixar-style animated feature-film` |
| **Realistic** | none: skip the restyle, the photo itself is the reference | **Image Type: Photorealistic (Cinematic)** | `photorealistic live-action` |
| **Anime** | **Style: Anime** | **Image Type: 2D** | `anime feature-film` |
| **Comic book** | **Style: Comic Book** | **Image Type: 2D** | `comic-book illustration` |
| **Watercolor** | **Style: Watercolor** | **Image Type: Other** | `watercolor storybook illustration` |
| **Line art** | **Style: Line Art** | **Image Type: 2D** | `clean line-art illustration` |
| **2D cartoon** | none in the list: use **Smart Edit** (Section 4e, Route B) | **Image Type: 2D** | `2D hand-drawn cartoon` |
| **Any other look** (claymation, pixel art, felt puppets…) | none: use **Smart Edit** (Section 4e, Route B) | **Image Type: Other** | `[user's style words]` |

**Use Creative mode is ON for every style.** Set **Image Type** first, then tick Creative mode (ticking it greys out the dropdown). The reference image must be in the same style as the Image Type, which is why the photo is restyled first (except Realistic, where the photo already matches).

**STYLE TAG** (starts every Image Prompt, scenes and anchors) and **STYLE TAG SHORT** (starts every Video and Audio Prompt; it is the first clause of the STYLE TAG, so there is still one look). Use your row's pair:

| Style | STYLE TAG | STYLE TAG SHORT |
|---|---|---|
| **3D cartoon** | `3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, vertical 9:16.` | `3D Pixar-style animated feature-film look, vertical 9:16.` |
| **Realistic** | `Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, vertical 9:16.` | `Photorealistic cinematic live-action look, vertical 9:16.` |
| **Anime** | `Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16.` | `Anime feature-film look, vertical 9:16.` |
| **Comic book** | `Comic-book illustration look: bold inked outlines, dynamic hatching, flat saturated colours with halftone shading, strong graphic shadows, dramatic angles, vertical 9:16.` | `Comic-book illustration look, vertical 9:16.` |
| **Watercolor** | `Watercolor storybook illustration look: soft translucent washes, visible paper grain, gentle pencil linework, blooming edges, warm hand-painted light, vertical 9:16.` | `Watercolor storybook illustration look, vertical 9:16.` |
| **Line art** | `Clean line-art illustration look: confident even ink lines, minimal flat colour accents, generous white space, expressive simplified faces, vertical 9:16.` | `Clean line-art illustration look, vertical 9:16.` |
| **2D cartoon** | `2D hand-drawn cartoon look: clean bold line art, flat cel shading, vibrant saturated colours, expressive faces with clear shapes, painted backgrounds, vertical 9:16.` | `2D hand-drawn cartoon look, vertical 9:16.` |
| **Any other look** | `[User's style words] look, the same [style] in every frame: [3 or 4 craft details you choose for that look: materials, line, light, colour], vertical 9:16.` | `[User's style words] look, vertical 9:16.` |

Never write "Disney" in any prompt, and never name a film, a character or an actor. The craft words carry the look. If a prompt is refused for its wording, see Section 9.

**AVOID LINE** (ends every Image Prompt, scenes and anchors; never used in video prompts) = your row's STYLE AVOID + the COMMON AVOID, written as one sentence:

| Style | STYLE AVOID |
|---|---|
| **3D cartoon** | `No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting,` |
| **Realistic** | `No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting,` |
| **Anime** | `No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour,` |
| **Comic book**, **Line art**, **2D cartoon** | `No photoreal or 3D-render look, no anime style, no muddy or messy linework, no off-model faces, no toddler proportions,` |
| **Watercolor** | `No photoreal or 3D-render look, no hard digital outlines, no flat vector colour, no off-model faces, no toddler proportions,` |
| **Any other look** | `No photoreal look, no mixed styles, no off-model faces, no toddler proportions,` (drop "No photoreal look" only if the user's look is itself realistic) |

COMMON AVOID (every style):
```
no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```
So the full 3D cartoon AVOID LINE reads:
```
No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Two more texts change with the style:**
- **VOICE closing clause** (the end of every VOICE line, Section 2). Every style except Realistic: `animated-feature voice acting: clear, expressive delivery with crisp diction`. **Realistic:** `natural film acting: believable, conversational delivery with clear diction`. The ready-made VOICE lines in Section 2 are written with the animated clause; for Realistic swap only that closing clause.
- **MOUTH CLAUSE** (in the dialogue video prompt, Section 6). Every style except Realistic: `Clear animated mouth shapes in sync with the words`. **Realistic:** `Natural lip movement in sync with the words`.

In the Character Bible, the closing "[round / square / angular] shape language" part is for drawn and 3D styles; leave it out for Realistic.

If a prompt is refused or blocked for its wording: 3D cartoon: replace `3D Pixar-style` with `Premium 3D` in the STYLE TAG, STYLE TAG SHORT and STYLE NOUN for the rest of the drama, and continue. Other styles: remove any brand, studio or artist word the user's style brought in and describe the look in craft words.

## 2. The Christmas kit (default theme)

- **Story:** family, gifts, surprises, home, generosity, being together. Secular Christmas (Santa, trees, snow, lights); a nativity only if the user asks.
- **Wardrobe:** chunky cable-knit or Fair Isle sweaters, a comic Christmas sweater, plaid flannel pyjamas, a wool coat or puffer, a pom-pom beanie, a generic Santa hat, velvet party dress, fuzzy slippers, snow boots. Scarves are worn low around the neck and beards are trimmed clear of the lips on anyone who speaks (lip sync needs a visible mouth). Each character's outfit is visibly different in colour from the others' (two Santa suits: one classic red, one green-trimmed). Sweaters carry patterns (snowflakes, reindeer shapes, stripes), never words.
- **Sets:** cosy living room with a decorated tree and fireplace; kitchen on Christmas Eve; snowy suburban street with house lights; front porch with a wreath; a cabin in snowfall; an office Christmas party; a toy-shop window; a frozen pond.
- **Props:** wrapped presents with satin bows, stockings on the mantel, baubles, string lights, gingerbread cookies, cocoa mugs with marshmallows, a snow globe, mistletoe, a wreath, a sled, a generic Santa suit, an inflatable lawn snowman. Name each hero prop once; decorations stay background dressing, not counted objects.
- **Light:** warm amber fairy-light bokeh and flickering fireplace glow inside; cool blue snowy twilight outside; snowflakes catching the rim light. Colour script: hook and conflict shots cooler with harder shadows, the twist brings in one warm practical, heart beat and payoff go full warm amber.
- **Palette:** cranberry red, pine green, warm gold, cream, with deep blue night outside.
- **Sound:** crackling log fire, wind against frosted windows, boots crunching in snow, wrapping paper tearing, a bauble clinking, a mug set down on wood, a kettle whistle, a door with a wreath thudding shut; outdoors only, with the sleigh in frame: the harness bells of a passing sleigh. Bells are always tied to a source the camera can see; never a bell sound without one.

**THEME TAG (Christmas)** (right after the STYLE TAG in every Image Prompt):
```
Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos.
```

**THEME CUE (Christmas)** (after the STYLE TAG SHORT in every Video and Audio Prompt): `Cosy Christmas scene.`

### Swapping the theme
1. The user names a theme (Halloween, summer beach, space, Valentine's, Lunar New Year, anything) → write a new kit with the same fields from their words, in the same shape and length as the Christmas kit. Drop every Christmas item. Keep the blank-text sentence at the end of the THEME TAG for any theme with signs, cards or labels.
2. "No theme" or "everyday" → an everyday kit: contemporary home or town, natural light, no seasonal props; THEME TAG `Everyday contemporary world, warm natural light, lived-in detail. Signs and labels are plain, with no letters, numbers or logos.`; THEME CUE `Everyday scene.`
3. The story clearly belongs to a theme and none was named → infer the theme from the story.
4. Everything else (story structure, shot math, templates, voice rules, editing) stays exactly the same.

## 3. Christmas ambience and effects

Voice up front, effects tied to visible actions, ambience underneath and distant. For a 5 s clip use the voice, 1 or 2 effects and 1 ambience. Keep the ambience the same within a location across shots, so cuts don't jump in room tone.

| Location | Ambience bed (pick 1–2) | Effects tied to action |
|---|---|---|
| Living room by the tree | `a crackling log fire`, `a ticking mantel clock`, `soft wind against frosted windows` | `wrapping paper tearing`, `a glass bauble clinking on a branch`, `a cardboard box thudding onto the rug` |
| Kitchen | `a bubbling pot`, `the low hum of a warm oven` | `a baking tray clattering`, `a wooden spoon tapping a bowl`, `a mug set down on wood` |
| Snowy street / porch | `a soft winter wind`, `muffled snowfall quiet` | `boots crunching in deep snow`, `a front door creaking open`, `a snowball thumping into a coat`; only with the sleigh in frame: `the jingle of the sleigh's harness bells outside` |
| Workshop | `the busy clatter of a toy workshop in the distance` | `a tiny hammer tapping`, `a wind-up toy whirring`; only when the cap is visible: `a jingle-bell cap jingling as he turns` |
| Rooftop / sky | `a howling wind` | `hooves clattering on roof tiles`, `snow sliding off a roof`; only with the sleigh in frame: `the jingle of the sleigh's harness bells outside` |

Bells and jingling can tip the model into a tune. Never write one without a visible source, and keep `No music.` in every prompt.

## 4. Likeness carriers (for the STAR's Character Bible line)

Write each as a concrete phrase, in this order, describing only what the photo shows:
1. **Face shape** and jaw or chin (round, long oval, square jaw, heart).
2. **Hair:** colour (including any grey), style, texture, volume, part side, hairline. Hair is the biggest shape in a cartoon silhouette.
3. **Brows:** thickness, angle, arch.
4. **Nose:** size and shape, bridge.
5. **Mouth:** lip fullness, width, signature smile (dimple, gap, crooked grin).
6. **Eyes:** shape, spacing, colour. Keep the shape; enlarge only slightly.
7. **Skin tone with undertone**, stated plainly ("light olive skin with a warm undertone"). Without it, stylisers drift lighter or more orange.
8. **Marks:** glasses (frame shape and colour), beard or stubble, freckles, moles, earrings. These survive stylisation best; never drop them.
9. **Age cues:** smile lines, grey at the temples. Keep a few; removing them all makes anyone look much younger.

Push the two or three most distinctive features a little and simplify the rest. Flatter, never mock: no exaggerated weight, skin colour or ethnic features. Never guess ethnicity, religion, job or anything sensitive.

## 5. Character formats

**Character Bible line** (40 to 75 words, written once, never paraphrased):
```
NAME — [adult age band] [man/woman/creature]: [face shape], [hair: colour, style, hairline], [brows], [eye shape and colour], [nose], [mouth or signature smile], [skin tone with undertone], [glasses / facial hair / freckles / marks]; wearing [exact outfit, garment by garment, with colours, no logos]; signature detail: [one item]; [round / square / angular] shape language.
```

**UPPER-BODY Bible line** (the second fixed line per named person, written once right under the full line): the same words, cut to what shows from mid-chest up: hair, face, marks, the top garment(s) with colours and accessories worn above the chest (scarf, hat, pin, glasses, earrings), the signature detail if it is worn above the chest, and the shape-language ending (left out for Realistic, as in the full line). Drop trousers, skirts, leggings, socks, slippers, shoes and boots; change nothing else.
```
NAME — [same face and hair words]; wearing [top garment(s) only, with colours]; signature detail: [the same item, if worn above the chest]; [round / square / angular] shape language.
```
Example: `JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band; signature detail: a gold star pin on her collar; round shape language.`

**Which line goes where.** The UPPER-BODY line goes in the character anchor prompt and in every close-up, extreme close-up, medium close-up and over-the-shoulder Image Prompt. Close-up, extreme close-up and medium close-up prompts (and the anchor) also add `Framed from mid-chest up, legs and feet out of frame.` right after the character lines. The full line, with the lower outfit, goes only in medium, medium-wide and wide shots. Why (live test, 2026-12-18): a close-up prompt whose Bible line named trousers and boots, with a full-body anchor as reference, came out full-body, head to boots, and so did the anchor itself. Anchor check: if the chosen anchor is not chest-up, regenerate it once. An animal sidekick keeps only the full line (its anchor is full body, sitting).

**Short Tag** (6 to 14 words; used in video prompts):
```
NAME (the [hair] [man/woman] in the [top garment])
```

**VOICE line** (20 to 35 words, one per speaking character; only the text after `=` is pasted into prompts):
```
VOICE NAME = [age + gender voice], [pitch], [1–2 texture words], [pace], [energy], [accent phrase], animated-feature voice acting: clear, expressive delivery with crisp diction
```
The closing clause shown is for every style except Realistic; Realistic ends with `natural film acting: believable, conversational delivery with clear diction` instead (Section 1). Likewise the "[round / square / angular] shape language" part of the Character Bible line is left out for Realistic.

Slot choices (ONE each): Pitch: `deep`, `low`, `mid-pitched`, `bright and high`. Texture: `warm`, `rich`, `raspy`, `gravelly`, `husky`, `breathy`, `velvety`, `crisp`, `round`. Pace: `quick natural pace`, `brisk`, `unhurried`, `clipped`. Energy: `good-humoured`, `bouncy`, `gentle`, `grumbling`, `deadpan`, `jovial`, `frazzled but loving`.

Accent phrases (each is the whole accent slot, pasted verbatim): `speaking English with a neutral General American accent` (default) · `speaking English with a neutral British accent` · `speaking English with a warm Irish accent` · `speaking English with a soft Scottish accent` · `speaking English with a natural Australian accent` · `speaking English with a neutral Canadian accent` · `speaking English with a relaxed Southern American accent` · anything else: `speaking English with a [user's words] accent`.

Voice rules: voices across the cast differ on at least two of age, pitch, texture, accent. Photo characters' age and gender presentation follow the photo; never describe, imitate or ask for the real person's voice. Never write a celebrity, actor or character name, "cartoon voice", "squeaky", "chipmunk", "baby voice", "robotic", "with an accent", "musical" or "sings". An animal sidekick has no voice line and makes animal sounds only.

## 6. Ready-made supporting VOICE lines

Rename NAME to fit the story; keep every other word. For Realistic swap only the closing clause (Section 1):
```
VOICE NANA = an elderly woman's voice in her late seventies, mid-pitched, warm and raspy, unhurried, gentle, speaking English with a warm Irish accent, animated-feature voice acting: clear, expressive delivery with crisp diction
VOICE GRANDPA = an elderly man's voice in his seventies, low, rich and round, unhurried, jovial, speaking English with a soft Scottish accent, animated-feature voice acting: clear, expressive delivery with crisp diction
VOICE NEIGHBOUR = a man's voice in his sixties, deep, gravelly, clipped, grumbling, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction
VOICE SANTA = an older man's voice, deep, rich and velvety, unhurried, jovial, speaking English with a neutral Canadian accent, animated-feature voice acting: clear, expressive delivery with crisp diction
VOICE HOST = a woman's voice in her late thirties, bright and high, breathy, brisk, frazzled but loving, speaking English with a relaxed Southern American accent, animated-feature voice acting: clear, expressive delivery with crisp diction
VOICE COUSIN = a man's voice in his late twenties, mid-pitched, crisp, quick natural pace, deadpan, speaking English with a neutral British accent, animated-feature voice acting: clear, expressive delivery with crisp diction
VOICE RIVAL = a woman's voice in her forties, low, velvety, unhurried, deadpan, speaking English with a natural Australian accent, animated-feature voice acting: clear, expressive delivery with crisp diction
VOICE SNOWMAN = a cheerful creature's voice, adult male, bright and high, round, brisk, bouncy, speaking English with a natural Australian accent, animated-feature voice acting: clear, expressive delivery with crisp diction
```
Only if the story asks for a child: `VOICE KID = a girl's voice, about nine years old, bright and high, crisp, quick natural pace, bouncy, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction`. Pick lines that differ from the STAR's voice on at least two of age, pitch, texture, accent.

## 7. Delivery tags

**Allowed (pick one):** `quickly`, `firmly`, `brightly`, `warmly`, `cheerfully`, `softly`, `nervously`, `teasingly`, `flatly`, `proudly`, `sternly`, `with relief`, `a little worried`. Warmly, brightly, cheerfully, softly, proudly, with relief and a little worried hold the voice best; if a voice changes on one of the others, swap it for one of those.

**Banned** (they change the generated voice): shouting, yelling, screaming, whispering, laughing, giggling, crying, sobbing, out of breath, panting, singing, humming, mumbling, muttering, excitedly, in a funny voice. Big emotion goes into the face-emotion word and the action, not the voice.

Prompt length: a dialogue video prompt lands at about 130 to 170 words; hard maximum 180. Silent prompts stay under 120 words.

**No text on screen.** Every video prompt closes with `No music. No subtitles. No on-screen text.`, and the words "subtitles" or "captions" appear nowhere else, with one exception. In the live test (2026-12-18) one spoken 9:16 clip still came back with a garbled subtitle drawn into the picture by the video model. So before assembly, play or scrub every spoken clip; if any letters or a caption appear, regenerate that clip once with the dialogue kept word for word and this sentence added right after the spoken line, before the Sound line:
```
The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.
```
That one regeneration may run a few words over the 180-word maximum (up to about 185); never cut the VOICE line, the Short Tags or the closing clause to make room.

## 8. Off-style tells (regenerate the image once if you see one)

For 3D cartoon (the default):

- Plastic, waxy or glossy vinyl-toy skin.
- Dead eyes: no catchlight, unfocused stare.
- Uncanny semi-realism: photoreal pores or eyes on cartoon proportions.
- Mixed styles: a realistic background behind a cartoon character, anime eyes on a 3D body, 2D outlines.
- Flat, sourceless front light with no shadows and no rim.
- Mobile-game look: oversaturated, glossy, low-poly props, chunky outlines.
- The same generic doll face on every character, or the STAR's likeness lost.
- Bobblehead or toddler proportions on an adult, or a child drawn as a toddler.
- An empty, clean CG void instead of a lived-in set.
- Malformed hands, an extra person, or readable letters on cards, sweaters or signs.
- A close-up, extreme close-up or medium close-up that came out full-body (head to boots). First check the prompt used the UPPER-BODY Bible line and `Framed from mid-chest up, legs and feet out of frame.`, and that the anchor is chest-up.

For every other style: the image is not in your chosen style (for Realistic: cartoonish or waxy; for drawn styles: photoreal or 3D-render), mixed styles in one frame, an off-model or generic face, the STAR's likeness lost, toddler proportions on an adult, malformed hands, an extra person, or readable letters. Your row's STYLE AVOID lists what to watch for.

After the one regeneration, keep the better image and move on.
