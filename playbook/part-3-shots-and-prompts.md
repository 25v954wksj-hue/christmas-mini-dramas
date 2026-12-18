<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 3 of 4 (Sections 5–6): Christmas Mini Dramas

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-1-rules-intake-script.md) · [2](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-2-style-and-character.md) · [3](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-3-shots-and-prompts.md) · [4](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 5. GENERATE EVERY SHOT (S01 → S[N], in order)

**Ledger:** update the progress ledger (Section 2d) after each accepted generation (`S07 → generation ID, submitted`), and post a checkpoint in chat at least every five shots and after the last shot. Never wait for renders between shots; the 5-in-parallel rule and its wait apply exactly as below.

The dialog may keep the previous shot's text and images or reset some fields to their defaults (Image Type back to Human, Creative mode off, enhancers on, public gallery on), so set every field every time.

**Filling fields reliably:**
- Long prompts: use the browser's fill or paste action where available. After filling, re-read the field and check its beginning, its ending and any character limit shown. If it was cut short, shorten scene wording only; never drop the identity lines, the dialogue, `vertical 9:16` or the closing clause.
- Dropdowns: pick the exact visible option with the browser's select action or the keyboard, then re-read the displayed value.
- Checkboxes: read the current state before clicking and click only when it must change.
- **Before every Create Image and every Create Video**, re-read the dialog and verify: **Vertical 9:16** selected, **Image Type**, the reference thumbnails in each slot, the video length, both enhancers OFF and **Share this in the public gallery** OFF.

For each shot:

1. If the dialog is closed: **Create with AI** → **Create Video From Prompt**.
2. Click **Vertical 9:16** and re-read the page to confirm it is selected. If a **Warning** box appears ("Your video will be created in the original aspect ratio of your image..."), a wide start image from earlier is still selected: click **Close**, then make new images with **Create Image**; never reuse a start image of the other shape. The other settings and the reference slots are kept after **Close**, but re-read them anyway.
3. **Image Type** → your style row's Image Type (Section 3). Do this before step 4: ticking Creative mode greys out the dropdown.
4. **Use Creative mode** → ON.
5. **Automatically enhance my image prompt** → **OFF**, so your character text isn't rewritten.
6. **Use Consistent Character** → ON when a character with an anchor is in the shot, then set the slots for this shot. Slots can keep the previous shot's anchors, so empty or swap them (trash icon on a thumbnail, then **Reference Photo** / **Reference Photo 2** → **Select Image** → **My AI Images** → the anchor → **Choose**):
   - STAR alone → **Reference Photo** = STAR anchor, **Reference Photo 2** empty. Image Prompt: "Reference image 1 is NAME."
   - Two named characters → **Reference Photo** = STAR anchor if present (otherwise the larger character), **Reference Photo 2** = the other. Image Prompt: "Reference image 1 is NAME A; reference image 2 is NAME B."
   - Only an invented character → their anchor in slot 1, slot 2 empty.
   - One named character and the animal → character in slot 1, animal anchor in slot 2. With two named characters, the animal has no slot and is held by its Bible line only.
   - The animal alone → animal anchor in slot 1. No character at all (an insert of a gift) → **Use Consistent Character** OFF.
   - One reference per character in the shot, never an extra one: two references on a one-person shot confuse it.
   Check each slot's thumbnail: the right anchor must be in the right slot. **Use from Library** is not for characters.
7. **Lipsync HD Video** → OFF. **Narration Video** → OFF. The video prompt creates the dialogue and sound natively. Never use Text to Speech, Voice Changer, Add voiceover or AI Sound Maker: voices and sound come only from the Video and Audio Prompt.
8. **Image Prompt** → select all, delete, then type the shot's image prompt (template in Section 6). Deleting the prompt text can re-tick **Automatically enhance my image prompt**; check it is still OFF after typing. Before every new Create Image, re-read the Image Prompt box and check it holds this shot's full prompt (beginning and ending).
9. **Video and Audio Prompt** → select all, delete, then type the shot's video prompt (template in Section 6). It must begin with the shot tag, e.g. `S07 —`. The Media Library titles each clip by this text, and that's how you find clips later. The same tags recur in every drama the user makes, so later you match clips by shot number, the generation ID in the ledger and this production's creation time (Section 7a step 4), never by tag alone.
10. **Advanced Mode** → ON. Then:
    - **Automatically enhance my video prompt** → check it is unticked (it usually shows unticked once Advanced Mode is on; click it only if it is ticked)
    - **Video Only (No Sound)** → OFF
    - **Manual Video Length, sec** → ON, then set the slider to **4** (no dialogue) or **5** (dialogue). The slider runs 3 to 10 in steps of 1 and shows **5** when the box is first ticked; it keeps its last value between shots while the dialog stays open, so a silent shot after a dialogue shot still reads 5. Set it and re-read the value before every **Create Video**. To set it: click the slider, then press Arrow Left/Right until it reads 4 or 5, or drag it.
11. **Share this in the public gallery** → **uncheck it**. It is ON by default and turns back on when the dialog reopens.
12. Click **Create Image**. It takes about 30 to 55 s. Two images come back in a carousel at the TOP of the dialog (scroll the dialog up to see them; older results sit to the left, with arrows). Click the better one so it shows the ✓ and is the selected image in the carousel. Never click **Create Video** before one of this shot's new images shows the ✓.
13. Glance at it for 2 seconds. Regenerate ONCE only if it is clearly broken: a wide image instead of a tall one, a close-up or medium close-up that came out full-body (check the prompt used the UPPER-BODY Bible line and the mid-chest framing sentence from Section 6 first), wrong number of people or an extra person, a look that is not your chosen style, plastic or waxy look, off-model face or lost likeness, wrong outfit, mangled hands, or readable text. Otherwise keep it.
14. Scroll the dialog down if needed and click **Create Video** ONCE.
15. Read the result:
    - Toast *"Your video will appear in your Media Library…"* and/or *"Video: <id>"* → success. Write `S## → id, submitted` into the ledger now.
    - *"You can generate up to 5 AI videos in parallel…"* → nothing was created. Wait for a running job to finish (60 s, then 2 min, then 4 min), then click **Create Video** once more. After four tries with no progress, stop retrying this shot, mark it `blocked` in the ledger and follow Section 9.
    - No toast, a timeout, or you are not sure the click registered → do NOT click again yet. Open **My AI Videos** (Media Library), look for a new card with this shot number created just now, and check the ledger for a generation ID. Resubmit only if nothing was created. Never repeat an uncertain submission just because the notification disappeared.
    - Login, verification, Terms, payment or upgrade screen → see Section 9.
16. Do NOT wait for the video to render (in the live test, four 4 to 5 s videos rendered in parallel in about 8 to 9 minutes). When a video finishes, a toast "The generation of your AI Video has been successfully completed." with **Show me** appears; it can stay about 10 seconds and cover the top of the editor's ≡ menu, so wait for it to go or close it before clicking menu items. Go straight to the next shot: overwrite the prompts and re-check the settings (steps 2–11). After the last shot, post a checkpoint and go to Section 7. Close the dialog only if you must, using the top-right **X**, because the "Close" button is unreliable. Keeping the dialog open between shots also helps each voice stay the same.
17. If a payment or upgrade screen appears mid-job (credits ran out), stop generating and follow the Section 9 row "Credits run out mid-job".

## 6. PROMPT TEMPLATES (fast-paced by design)

### Image prompt = the first frame of the shot
```
[STYLE TAG] [THEME TAG] [Framing: extreme close-up / close-up / medium close-up / medium / wide / over-the-shoulder], vertical 9:16 composition. [If Use Consistent Character is ON: Reference image 1 is NAME A. / Reference image 1 is NAME A; reference image 2 is NAME B.] [Bible line of each visible character, verbatim: the UPPER-BODY Bible line for extreme close-up, close-up, medium close-up and over-the-shoulder; the full Character Bible line for medium and wide][ Close-up shots only: Framed from mid-chest up, legs and feet out of frame.], [pose already mid-action], [one face-emotion word], [screen position: left / right / centre], [eyeline]. [Location from the kit], [time of day], [lighting: practical source, direction, warm or cool]. [Hero props, each named once]. Exactly [one person / two people][ and one dog] in frame and no one else. Dynamic composition, subject fills the frame. [AVOID LINE]
```
**Framing and wardrobe:** in an extreme close-up, close-up or medium close-up, use the UPPER-BODY Bible line (hair, face, top, accessories only) and add the sentence `Framed from mid-chest up, legs and feet out of frame.` right after the character lines; over-the-shoulder shots use the UPPER-BODY line too. The full Bible line, with trousers, skirt, shoes or boots, goes only in medium, medium-wide and wide shots. In the live test (2026-12-18) a close-up prompt that named trousers and boots came out full-body, head to boots.
Show the character already in motion or mid-emotion. No neutral standing poses. Name each hero prop once (named twice → drawn twice). A speaking character's mouth is visible and not open wide in the start image (lips closed or slightly parted); the line comes from the video prompt.

### Video prompt = what happens in the clip

Dialogue shot (5 s):
```
S[##] — [3–6 word shot cue]. [STYLE TAG SHORT] [THEME CUE] Motion starts on the very first frame: no static opening, no slow start, no fade-in. [Camera]. [Other visible character: Short Tag] [silent action], lips closed and does not speak. Keep faces, hair, outfits and props identical to the start image. [MOUTH CLAUSE]; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. [Speaker's Short Tag] [one fast, decisive action], [face-emotion word], and after one quick breath says in [VOICE line, verbatim], [delivery tag]: "[line, 4–8 words]" Sound: [speaker's voice up front], [1–2 effects tied to visible actions], [location ambience, distant]. No music. No subtitles. No on-screen text.
```
The speaker's Short Tag is written once, directly before the quote. Leave out the "[Other visible character]" sentence when the speaker is alone.

Silent shot (4 s):
```
S[##] — [3–6 word shot cue]. [STYLE TAG SHORT] [THEME CUE] Motion starts on the very first frame: no static opening, no slow start, no fade-in. [Camera]. [Short Tag] [one fast, decisive action], [face-emotion word]. [Other visible character: Short Tag] [silent action]. Nobody speaks. Keep faces, hair, outfits and props identical to the start image. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Sound: [1–2 effects tied to visible actions], [location ambience, distant]. No music. No subtitles. No on-screen text.
```
A vocal effort on a silent shot (one gasp or one short laugh, one character only) is written into the action with the VOICE line: `[Short Tag] lets out a short gasp in [VOICE line]`. Never two characters making vocal sounds in one clip.

### Rules baked into every prompt
- **Line timing:** the line comes "after one quick breath", never on frame 1, so lip sync has something to lock onto. Motion still starts on frame 1, and the dead-air trim removes the breath.
- **The quoted line is followed only by the Sound line.** Nothing that reads like an instruction goes directly after the quote, because it can get spoken.
- **Line length:** 4 to 8 words; never 1 word alone (add an action effort after it). One quoted line per clip, one speaker per clip.
- **Delivery tag (pick one):** `quickly`, `firmly`, `brightly`, `warmly`, `cheerfully`, `softly`, `nervously`, `teasingly`, `flatly`, `proudly`, `sternly`, `with relief`, `a little worried`. Warmly, brightly, cheerfully, softly, proudly, with relief and a little worried hold the voice best; if a voice changes on one of the others, swap it for one of those.
- **Banned delivery words** (they change the generated voice): shouting, yelling, screaming, whispering, laughing, giggling, crying, sobbing, out of breath, panting, singing, humming, mumbling, muttering, excitedly, in a funny voice. Big emotion goes into the face-emotion word and the action, not the voice.
- **Camera:** dialogue shots `static` or `quick push-in`; silent shots may use `whip pan`, `snap zoom`, `handheld follow`, `fast push-in`, `locked`.
- **Pacing words:** use present-tense, high-energy verbs: *slams, grabs, whirls, snaps, lunges, freezes, shoves, rips, dives, scrambles*. Never write *slowly, gradually, pauses, lingers, takes a moment, contemplates, a long beat*. The clip ends on the action, not after it.
- **No known songs:** `No music.` in every prompt. Never write song, carol, choir, tune, jingle (as a song), soundtrack, score, sings, hums, or the name of any song, artist or film. Christmas comes from diegetic sound only.
- **No subtitles:** the single closing `No subtitles. No on-screen text.`, and the words "subtitles" or "captions" nowhere else, with one exception: when a spoken clip comes back with burned-in letters or a caption (Section 7a QC step), its one regeneration adds `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.` right after the quoted line, before the Sound line.
- **Prompt length:** a dialogue video prompt lands at about 130 to 170 words; hard maximum 180. If over, cut camera and sound adjectives and cut the shot cue to 3 words; never cut the VOICE line, the Short Tags or the closing clause. Silent prompts stay under 120 words.

### Worked example (3D cartoon style, Christmas, shot 1 of a 45 s drama)

This is an example STAR, written from an imagined photo. Your real STAR's lines are written from the user's photo in Section 4a.

- **Character Bible:** `JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar; round shape language.`
- **UPPER-BODY Bible line** (used below, because S01 is a close-up): `JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band; signature detail: a gold star pin on her collar; round shape language.` A medium or wide shot of JESS uses the full line above instead, trousers and boots included.
- **Short Tag:** `JESS (the woman with wavy chestnut hair in the red snowflake sweater)`
- **VOICE line:** `VOICE JESS = a woman's voice in her early thirties, mid-pitched, warm and slightly husky, quick natural pace, good-humoured, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction`

Shot **S01 — HOOK** of "The Wrong Gift" (45 s, 15 shots). Dialogue shot, 5 s, STAR alone: **Use Consistent Character** ON, **Reference Photo** = JESS anchor, **Reference Photo 2** empty, Advanced Mode ON, Manual Video Length 5. The image prompt uses the UPPER-BODY Bible line and the mid-chest framing sentence, because the shot is a close-up.

- **Image:** `3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close-up, vertical 9:16 composition. Reference image 1 is JESS. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band; signature detail: a gold star pin on her collar; round shape language. Framed from mid-chest up, legs and feet out of frame. Mid-dive toward camera with one arm stretched out, hair flying, panicked, centre frame, eyes locked on a lumpy wrapped present at the bottom edge of the frame. Living room on Christmas morning, glowing tree and crackling fireplace behind her, warm fireplace key from the left, cool blue window rim light from the right. One lumpy present with a red satin bow. Exactly one person in frame and no one else. Dynamic composition, subject fills the frame. No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.`
- **Video:** `S01 — The dive for the box. 3D Pixar-style animated feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Quick push-in. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. JESS (the woman with wavy chestnut hair in the red snowflake sweater) launches across the rug in a full dive, arm reaching for the lumpy present, panicked, and after one quick breath says in a woman's voice in her early thirties, mid-pitched, warm and slightly husky, quick natural pace, good-humoured, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction, quickly: "Nobody open that box!" Sound: Jess's voice up front, the whoosh of her dive, baubles clinking on the tree, a crackling log fire. No music. No subtitles. No on-screen text.`

The video prompt is about 175 words, near the 180 maximum because the hook carries a long action; a normal dialogue shot lands nearer 150.

END OF PART 3 OF 4. Next: https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md
