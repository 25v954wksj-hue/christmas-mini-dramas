<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 2 of 4 (Sections 3–4): Christmas Mini Dramas

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-1-rules-intake-script.md) · [2](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-2-style-and-character.md) · [3](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-3-shots-and-prompts.md) · [4](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 3. STYLE AND LOOK SETTINGS (pick ONE row, use it for every image and every shot)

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

**Use Creative mode is ON for every style.** Set **Image Type** first, then tick Creative mode (ticking it greys out the dropdown). If **Use Creative mode** is already ticked (the dropdown is greyed out), untick it first, set **Image Type**, then tick **Use Creative mode** again. The reference image must be in the same style as the Image Type, which is why the photo is restyled first (except Realistic, where the photo already matches).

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

**Settings** (every time the dialog opens, every generation):

| Control | Setting | Note |
|---|---|---|
| **Vertical 9:16** | click it | the start image's shape must match; re-check it at S01 |
| **Image Type** | your style row's Image Type | set FIRST; it resets to Human on reopen. Greyed out because Creative mode is still ticked: untick **Use Creative mode**, set it, tick again |
| **Use Creative mode** | **ON** | tick AFTER Image Type, because ticking it greys out the dropdown |
| **Automatically enhance my image prompt** | OFF | |
| **Use Consistent Character** | ON when a named character with an anchor is in the shot | slots per Section 5 step 6 |
| **Lipsync HD Video** / **Narration Video (Choose my Audio)** | OFF | voice is native, from the prompt |
| **Share this in the public gallery** | OFF | turns back on at every open |
| **Advanced Mode** | ON → check **Automatically enhance my video prompt** is unticked (it shows unticked once Advanced Mode is on; click only if it is ticked), **Video Only (No Sound)** OFF, **Manual Video Length, sec** ON, slider 4 (no dialogue) or 5 (dialogue) | the slider runs 3 to 10 in steps of 1 and starts at **5** when first ticked; it keeps its last value between shots while the dialog stays open, so set it and read the shown value before every **Create Video** |

Never used anywhere in this workflow: **Text to Speech**, **Voice Changer**, **Save Audio**, **Add voiceover**, **AI Sound Maker**, **Lipsync HD Video**, **Narration Video**, **Enhance Prompt**, **Fast Cut**. The dialog also has a **Use from Library** button (under the reference slots) and a **Multi-Shot** toggle (next to "Video and Audio Prompt"): leave both alone.

**Prompt entry and form controls (every dialog):**
- **Long prompts:** use the browser's fill or paste operation where available rather than typing key by key. After filling, check the box's beginning and end and any character limit shown. If the prompt was cut off, shorten only the scene wording; keep identity (Bible lines, Short Tags, VOICE lines), dialogue, `vertical 9:16` and the AVOID LINE.
- **Dropdowns** (Image Type, Style): pick the exact visible option with the browser's select control or keyboard navigation, then read the displayed value to confirm it.
- **Checkboxes and toggles:** read the current state before clicking and change it only when it is wrong (a click on an already-correct box turns it off).
- **Right before every Create Image or Create Video:** check **Vertical 9:16**, Image Type, reference thumbnails, duration slider, both enhance toggles (OFF) and **Share this in the public gallery** (OFF).

## 4. YOUR PHOTO → CHARACTER IN YOUR STYLE (before the shots)

Route order: **A. Stylize Character** (4a, primary, for styles with a preset in the Section 3 table) → **B. Smart Edit** (4e; the FIRST route for 2D cartoon and any other look) → **C. raw photo in Reference Photo** (4e; the FIRST and normal route for **Realistic**) → **D. Bible-only** (4e, last resort).

After route A, B or C, always build a **character anchor** (4b): a clean chest-up portrait in your style and in the drama's wardrobe, made with the stylized image (Realistic: the photo itself) as reference. The anchor, not the raw photo and not the Stylize output, is the reference for every shot: the Stylize output keeps the photo's background and clothes, while the anchor fixes the wardrobe and a plain background and matches your style's Image Type. Chest-up, because Consistent Character works best with close-up references and a full-body anchor pulls every later shot wide; the anchor prompt therefore uses the UPPER-BODY Bible line (Section 2), and wardrobe below the chest lives only in the full Character Bible line used by medium, medium-wide and wide shots. Record in the ledger (Section 2d) which My AI Images tile is which character's anchor.

Attempt caps: Stylize Character 2 rounds · Smart Edit 2 rounds · anchor 2 rounds · each shot image 1 regeneration · each video 2 attempts.

### 4a. Turn the photo into your style (once per photo)
0. Agent upload only. The default is the user's own upload to VideoExpress (Section 1); do this step only if the user attached the photo in chat, it is not in **Images** yet, your browser tool supports putting a chat image into a file input, and the user agreed to send it to VideoExpress: right sidebar → **Media Library** → **My Media** → open **Images** → **Upload file** → **+ Add files** → give the file input the chat image → **Media name** `STAR - photo` → **Upload files**. If the file picker can't reach the image, ask once for the user's direct upload and wait for "done".
1. Right sidebar → **Create with AI** → scroll the card list a little → **Stylize Character** (directly under **Smart Edit**).
2. Click the **select** link in "Please select an image." The **Select Image** picker opens. Open the **Images** folder with a SINGLE click (a double-click can close the whole picker; if it opens on a folder showing "Empty.", click **Back** first), sort **Newest** (the default), click the tile named `STAR - photo` so it shows as selected, then click **Choose**. (Folder tiles may not show in the page text; use a screenshot and click them. **Choose** does nothing until a tile is visibly selected.)
   - Can't find it: type `STAR` in **Search...**, or check **My AI Images** and **Default**. Still nothing → ask the user once (Section 1 photo follow-up) and wait for "done".
3. Look at the photo now (the preview is small; take a screenshot, or open it with **Preview** in the Media Library for a bigger view). Write the STAR's face part of the Character Bible line (Section 2), the age and gender part of the VOICE line, and the name if it is still missing. Check Rule 9 (a child, several people, a hidden face → Section 4e rows).
4. **Realistic style: stop here.** Click **Close** and go to 4b; in 4b step 6 the reference is `STAR - photo` itself, from **Images**. **2D cartoon or any other look:** click **Close** and use Smart Edit (4e, Route B) instead of steps 4–7. **Every other style:** Style dropdown → your row's preset from Section 3 (**Style: 3D Pixar** is the default shown; the list is Realistic, 3D Pixar, Anime, Comic Book, Line Art, Watercolor). The dropdown appears only after the image is loaded.
5. Click **Create Image**. Wait until the result appears (allow up to 90 s).
6. Likeness check (Section 4d). If it fails, click **Create Image** once more; keep whichever result on screen is better.
7. Make sure the new (stylized) version is the one showing, not the original, then click **Save Image**. It should land in **Media Library → My Media → My AI Images** (if it is not there, check **Images** and **Default**, sorted **Newest**). In the picker its tile is captioned "Stylize Character".
8. Click **Close** (this card has no X).
Co-star: repeat 4a with `COSTAR - photo`.

### 4b. Make the character anchor (once per character)
1. **Create with AI** → **Create Video From Prompt**. Click **Vertical 9:16**.
2. **Image Type** → your style row's Image Type (Section 3). Do this BEFORE step 3: ticking Creative mode greys out the dropdown.
3. **Use Creative mode** → ON.
4. **Automatically enhance my image prompt** → OFF.
5. **Use Consistent Character** → ON. The first time, VideoExpress may show a one-time **Disclaimer** with only an **I Agree** button. Don't click it. Ask the user to take over the browser (Section 0 rule 4): "VideoExpress is showing a one-time Consistent Character disclaimer. Please take over the browser, read it and click I Agree yourself, then hand control back (or reply 'done')." When control returns, re-read the dialog, then continue.
6. Empty both slots (trash icon at the top right of any thumbnail). Click **Reference Photo** (the first click may only scroll it into view; if the picker did not open, click it again) → **Select Image** → single-click **My AI Images** (or wherever 4a step 7 found it; never double-click a folder, it can close the picker; "Empty." → **Back**) → the newest stylized image of this person, captioned "Stylize Character" (from 4a; for Realistic, `STAR - photo` in **Images**) → click it so it shows a check → **Choose**. Leave **Reference Photo 2** empty. Look at the slot thumbnail to confirm it is the right image in the FIRST slot.
7. **Lipsync HD Video** OFF, **Narration Video** OFF, **Share this in the public gallery** OFF.
8. **Image Prompt** → select all, delete, fill in the anchor prompt (below) from the production record. Confirm the box shows only your text, with its beginning and end intact (Section 3, prompt entry). Deleting the prompt text can re-tick **Automatically enhance my image prompt**: check it is still OFF.
9. Click **Create Image**. Two images come back (about 30–55 s) in a carousel at the TOP of the dialog: scroll up to see them (older results sit to the left, with arrows). Click the one with the closer likeness so it shows the ✓.
10. Likeness check (Section 4d) and **anchor framing check**: the chosen image must be chest-up (head and shoulders to mid-chest, no legs or feet). If both fail the likeness check, or neither is chest-up: check the Image Prompt box still holds the full anchor prompt (paste it again if anything is missing), click **Create Image** once more (this regeneration counts toward the anchor cap of 2 rounds), and keep the best of all four, preferring a chest-up image. Regenerate for framing only once; if it is still not chest-up, keep the best likeness and move on.
11. Hover the chosen image: three icons appear (zoom, **Save Image** as a floppy-disk icon, delete). Click **Save Image**. The toast reads "saved in your Media Library in the category ..."; the first toast may show an empty category name (""), but the image is in **My AI Images**. If Save Image is missing, click **+ Consistent Character** instead (it saves the selected image to My AI Images too).
12. Do NOT click **Create Video**. Record in the ledger (Section 2d) which tile in My AI Images is which character's anchor (newest first). Repeat for the co-star. The picker sorts **Newest** first and captions each saved image with the first words of its prompt (an anchor reads like "3D Pixar-style animated feature-film loo..."; the Stylize result reads "Stylize Character"), not a name you choose, so all anchors share a caption. Tell the tiles apart by look, not only by position or caption: the Stylize output keeps the photo's background and clothes; an anchor has a plain warm-grey background and the drama's outfit. Write a list such as "My AI Images, Newest: 1 NANA anchor, 2 STAR anchor, 3 STAR-Stylize" and re-check it by look in the picker before every slot change.

**Anchor prompt, photo character** (STAR or CO-STAR):
```
[STYLE TAG] Character reference of [NAME]: the person in the reference image, re-created as a [STYLE NOUN] character and instantly recognisable as them. Keep their face shape, hairline, hair colour and style, brow shape, eye shape, spacing and colour, nose, smile and skin tone; keep any glasses, facial hair, freckles or marks. [LIKENESS CLAUSE] [UPPER-BODY BIBLE LINE, verbatim]. One single character, chest-up, framed from mid-chest up, legs and feet out of frame, slight three-quarter turn toward camera, warm friendly expression, lips closed, plain softly lit warm-grey background, soft key light from front-left, cool rim light. Exactly one person and no one else. [AVOID LINE]
```

**Anchor prompt, invented character** (no reference image, **Use Consistent Character** OFF):
```
[STYLE TAG] Character reference of [NAME], an original [STYLE NOUN] character. [UPPER-BODY BIBLE LINE, verbatim]. One single character, chest-up, framed from mid-chest up, legs and feet out of frame, slight three-quarter turn toward camera, warm friendly expression, lips closed, plain softly lit warm-grey background, soft key light from front-left, cool rim light. Exactly one character and no one else. [AVOID LINE]
```
`[STYLE NOUN]` comes from your Section 3 row. `[LIKENESS CLAUSE]`: every style except Realistic → `Gentle, flattering stylisation: adult proportions, same apparent age, eyes only slightly enlarged.` (Anime: end it with `eyes enlarged in the anime manner.` instead); Realistic → `True to life: same apparent age and build, nothing beautified or slimmed.`
For an animal sidekick use its full Bible line, replace "chest-up, framed from mid-chest up, legs and feet out of frame" with "full body, sitting", and skip the chest-up framing check; "Exactly one character" stays.

### 4c. Invented characters
Every invented character, Santa and the animal sidekick get an anchor. Same dialog and settings as 4b, but **Use Consistent Character** OFF and the invented anchor prompt, then **Create Image** → pick → **Save Image**. One regeneration if clearly broken or not chest-up (animal sidekick: full body, sitting). An invented character never uses a reference photo. With "no photo", the STAR is invented the same way.

### 4d. Likeness check (10 seconds, silent)
Put the result next to the photo and check five things: face shape, hair (colour, style, hairline), skin tone, eye shape and colour, signature marks (glasses, beard, freckles). Pass = it reads as the same person at a glance and at least 4 of the 5 match. Also fail it if it is not in your chosen style (for 3D cartoon: photoreal, 2D/anime or plastic; for Realistic: cartoonish or waxy; and so on), looks much younger or slimmer, or shows two people.
Fail → one retry at that step. After the retry keep the best result and move on. Never more than 2 rounds per step. Never report the check to the user.

### 4e. Fallbacks (never block here)

| Situation | Do this |
|---|---|
| **Stylize Character** card missing, errors, or fails the likeness check twice | Route B: **Create with AI** → **Smart Edit**. **Reference Photo** → Images → `STAR - photo` → **Choose**. **Reference Photo Type** → **Human**. **Vertical 9:16**. **Automatically enhance my image prompt** OFF. **Smart Edit Prompt**: the Smart Edit restyle prompt below. **Create Image** → likeness check (one retry) → **Save Image**. Then 4b as normal |
| Smart Edit also fails twice | Route C: in 4b step 6 put `STAR - photo` itself in **Reference Photo**, everything else the same |
| A technical failure stops an otherwise eligible photo from working (no route keeps the likeness, uploads or references keep failing) | Route D: write the Character Bible line from the photo (Section 2), make the anchor with 4c (no reference), and add one line to the final delivery: "VideoExpress couldn't keep your likeness from the photo, so your character is drawn from a description of it." |
| The app or your platform refuses the photo for consent, age, identity or another safety reason | Do NOT recreate that person's likeness from a description. Ask once for an eligible replacement photo (counts as the photo follow-up), or, with the user's agreement, use an original fictional adult character (4c) |
| **Save Image** and **+ Consistent Character** both fail | Leave **Use Consistent Character** OFF for that character; consistency then comes from the verbatim Character Bible line |
| Picker shows "Empty." | Click **Back** (that usually fixes it at once); if the folder is still empty, wait 15 s and open it again with a single click |
| Picker closed after a double-click on a folder | Open it again and single-click the folder |
| Clicking **Reference Photo** did nothing | The first click may only scroll it into view: click it again |
| "Please select a reference photo." | Slot 1 is empty: fill **Reference Photo**, or untick **Use Consistent Character** |
| Character lands in the wrong slot | Use the FIRST slot button (the two slot buttons share one style; clicking by style alone can fill slot 2). Confirm by the thumbnail |
| Upload rejected | Files must be .jpg, .jpeg, .png or .gif, up to 15 MB. Ask the user to re-upload as JPG. HEIC/WEBP need converting first |
| Photo shows several people | Ask once which person is the star (counts as the photo follow-up) |

Smart Edit restyle prompt:
```
Turn this person into a [STYLE NOUN] character, instantly recognisable as them: same face shape, hairline, hair colour and style, brows, eye shape and colour, nose, smile and skin tone, any glasses or facial hair kept. Gentle, flattering stylisation, adult proportions. [The craft details from your STYLE TAG, after its colon.] Chest-up, facing the camera, lips closed, plain softly lit warm-grey background. No text.
```

END OF PART 2 OF 4. Next: https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-3-shots-and-prompts.md
