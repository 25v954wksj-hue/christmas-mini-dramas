# Snowed In (Anime, Christmas, 30 s)

A complete worked example built to `PLAYBOOK.md` v2.0.0 in the **Anime** style row, to show how a non-default style changes the settings and the fixed texts. It uses Section 2b premise 3 (**Snowed In**) with a STAR and a CO-STAR made from two photos and one animal sidekick. The two people are invented for this example; their "photos" are described in words below and are not real photos.

**Premise.** Christmas Eve, snowed in at the family cabin. MAYA wants out, and her grumpy older brother OWEN won't even talk to her. **Hook:** "The door won't open. Neither will you." **Twist (S07):** the soaking-wet mittens and the snow-caked shovel were Owen's: he has been secretly shovelling Maya's path to her car every morning. **Button:** their snowman collapses on cue, onto BISCUIT the beagle.

- WANT: Maya wants to dig out and leave. · FLAW: stubbornness (both of them). · OBSTACLE: the snow, and Owen. · PLANT: Owen's wet mittens and the snow-caked shovel (S03). · HEART: being wanted at home.

## Settings

| Setting | Value |
|---|---|
| Style | **Anime** (Section 3 row) |
| Theme | Christmas (default kit, Section 2a): THEME TAG and THEME CUE copied verbatim |
| Length / shots | 30 s · 10 shots · 6 dialogue (5 s) + 4 silent (4 s) · twist at S07 (round(10 × 0.7)) |
| Stylize Character preset (4a) | **Style: Anime**, for both photos |
| Image Type | **2D**, set FIRST, every time the dialog opens |
| Use Creative mode | **ON**, ticked AFTER Image Type (ticking it greys out the dropdown) |
| Aspect | **Vertical 9:16** |
| Automatically enhance my image prompt | OFF |
| Use Consistent Character | ON for every shot (slots listed per shot); OFF for the BISCUIT anchor |
| Lipsync HD Video / Narration Video | OFF |
| Share this in the public gallery | OFF, every open |
| Advanced Mode | ON · Automatically enhance my video prompt OFF · Video Only (No Sound) OFF · Manual Video Length ON, slider 5 (dialogue) or 4 (silent) |
| STYLE NOUN | `anime feature-film` |
| STYLE TAG | `Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16.` |
| STYLE TAG SHORT | `Anime feature-film look, vertical 9:16.` |
| AVOID LINE (Anime STYLE AVOID + COMMON AVOID) | `No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.` |
| LIKENESS CLAUSE (Anime) | `Gentle, flattering stylisation: adult proportions, same apparent age, eyes enlarged in the anime manner.` |
| THEME CUE | `Cosy Christmas scene.` |
| MOUTH CLAUSE | `Clear animated mouth shapes in sync with the words` |
| VOICE closing clause | `animated-feature voice acting: clear, expressive delivery with crisp diction` |

THEME TAG (Christmas), placed right after the STYLE TAG in every Image Prompt:
```
Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos.
```

## Photo to character

**Photo 1, `STAR - photo` (imagined, described in words):** A front-facing head-and-shoulders phone photo, taken by a window in daylight, of a woman in her mid-30s: round face, a chin-length straight black bob with a full fringe, straight dark brows, dark-brown almond eyes, a small nose, a big open smile, light-tan skin, a small beauty mark under her right eye, a plain grey T-shirt. No glasses, no filter, one face.

**Photo 2, `COSTAR - photo` (imagined, described in words):** A front-facing head-and-shoulders phone photo, taken outdoors on an overcast day, of a man in his early 40s: square jaw, short sandy-brown hair receding at the temples, a short ginger-brown beard, grey-blue eyes behind rectangular dark-framed glasses, freckles across the nose, fair skin, a navy hoodie. The user says he is her older brother and agreed to be in the video.

Route A for both: **Create with AI** → **Stylize Character** → select the photo → **Style: Anime** → **Create Image** → likeness check (one retry) → **Save Image** → **Close**. Then build each anchor in **Create Video From Prompt** (Section 4b): **Vertical 9:16**, **Image Type: 2D**, then **Use Creative mode** ON, **Use Consistent Character** ON with the stylized image in **Reference Photo** and **Reference Photo 2** empty, then paste the anchor prompt (it uses the UPPER-BODY Bible line), **Create Image**, pick one of the two results at the top of the dialog (✓), check it is chest-up with no legs or feet (if neither is, check the full prompt is still in the box and regenerate once), **Save Image**. Do not click Create Video.

**Anchor prompt, MAYA** (Reference Photo = MAYA's Anime stylized image):
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Character reference of MAYA: the person in the reference image, re-created as an anime feature-film character and instantly recognisable as them. Keep their face shape, hairline, hair colour and style, brow shape, eye shape, spacing and colour, nose, smile and skin tone; keep any glasses, facial hair, freckles or marks. Gentle, flattering stylisation: adult proportions, same apparent age, eyes enlarged in the anime manner. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke; signature detail: a cranberry-red pom-pom beanie; round shape language. One single character, chest-up, framed from mid-chest up, legs and feet out of frame, slight three-quarter turn toward camera, warm friendly expression, lips closed, plain softly lit warm-grey background, soft key light from front-left, cool rim light. Exactly one person and no one else. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Anchor prompt, OWEN** (Reference Photo = OWEN's Anime stylized image):
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Character reference of OWEN: the person in the reference image, re-created as an anime feature-film character and instantly recognisable as them. Keep their face shape, hairline, hair colour and style, brow shape, eye shape, spacing and colour, nose, smile and skin tone; keep any glasses, facial hair, freckles or marks. Gentle, flattering stylisation: adult proportions, same apparent age, eyes enlarged in the anime manner. OWEN — man in his early 40s: square face, short sandy-brown hair receding at the temples, straight ginger-brown brows, deep-set grey-blue eyes, broad nose, short ginger-brown beard trimmed clear of the lips, fair skin with a ruddy undertone, freckles, rectangular dark-framed glasses; wearing a pine-green and black buffalo-check flannel shirt; signature detail: a grey knit scarf worn low around the neck; square shape language. One single character, chest-up, framed from mid-chest up, legs and feet out of frame, slight three-quarter turn toward camera, warm friendly expression, lips closed, plain softly lit warm-grey background, soft key light from front-left, cool rim light. Exactly one person and no one else. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Anchor prompt, BISCUIT** (invented, Section 4c: **Use Consistent Character** OFF, no reference):
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Character reference of BISCUIT, an original anime feature-film character. BISCUIT — adult dog: a tricolour beagle with a tan head, a white muzzle, chest and paws, a black saddle across the back, long soft brown ears, big round dark-brown eyes and a shiny black nose; signature detail: a red plaid collar with a plain round brass disc; round shape language. One single character, full body, sitting, slight three-quarter turn toward camera, warm friendly expression, lips closed, plain softly lit warm-grey background, soft key light from front-left, cool rim light. Exactly one character and no one else. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

## Character Bible, Short Tags, VOICE lines

Character Bible lines (pasted verbatim into every Image Prompt that shows the character). MAYA and OWEN each have a full line and, right under it, an UPPER-BODY line (the same words without leggings, socks, trousers or boots). The UPPER-BODY line goes into the anchor prompts and every close-up, extreme close-up, medium close-up and over-the-shoulder Image Prompt, with `Framed from mid-chest up, legs and feet out of frame.` added on the close shots; the full line only into medium and wide shots (S03, S08, S10). BISCUIT, an animal, has only the full line.
```
MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke, charcoal leggings and red-and-white knit slipper socks; signature detail: a cranberry-red pom-pom beanie; round shape language.
MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke; signature detail: a cranberry-red pom-pom beanie; round shape language.
OWEN — man in his early 40s: square face, short sandy-brown hair receding at the temples, straight ginger-brown brows, deep-set grey-blue eyes, broad nose, short ginger-brown beard trimmed clear of the lips, fair skin with a ruddy undertone, freckles, rectangular dark-framed glasses; wearing a pine-green and black buffalo-check flannel shirt, brown canvas work trousers and tan snow boots; signature detail: a grey knit scarf worn low around the neck; square shape language.
OWEN — man in his early 40s: square face, short sandy-brown hair receding at the temples, straight ginger-brown brows, deep-set grey-blue eyes, broad nose, short ginger-brown beard trimmed clear of the lips, fair skin with a ruddy undertone, freckles, rectangular dark-framed glasses; wearing a pine-green and black buffalo-check flannel shirt; signature detail: a grey knit scarf worn low around the neck; square shape language.
BISCUIT — adult dog: a tricolour beagle with a tan head, a white muzzle, chest and paws, a black saddle across the back, long soft brown ears, big round dark-brown eyes and a shiny black nose; signature detail: a red plaid collar with a plain round brass disc; round shape language.
```

Short Tags (used in every Video and Audio Prompt):
```
MAYA (the woman with a black bob in the cream snowflake sweater)
OWEN (the bearded man with glasses in the green check flannel)
BISCUIT (the beagle in the red plaid collar)
```

VOICE lines (only the text after `=` is pasted; BISCUIT makes animal sounds only and has no voice line). The two voices differ on age, pitch and texture:
```
VOICE MAYA = a woman's voice in her mid-thirties, bright and high, crisp, quick natural pace, frazzled but loving, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction
VOICE OWEN = a man's voice in his early forties, low, gravelly, clipped, grumbling, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction
```

## Anchors

| Character | Source | Route | Use Consistent Character | Reference Photo | Framing | Saved in |
|---|---|---|---|---|---|---|
| MAYA (STAR) | `STAR - photo` | A: Stylize Character, Style: Anime | ON | MAYA stylized image | chest-up | My AI Images (MAYA anchor) |
| OWEN (CO-STAR) | `COSTAR - photo` | A: Stylize Character, Style: Anime | ON | OWEN stylized image | chest-up | My AI Images (OWEN anchor) |
| BISCUIT (beagle) | invented | 4c | OFF | none | full body, sitting | My AI Images (BISCUIT anchor) |

## Shot list

| Shot | Beat | Framing | Action | Line | Sound | Generated s | Trim s |
|---|---|---|---|---|---|---|---|
| S01 | HOOK | Close-up | Maya yanks the frozen door handle, whips round | MAYA: "The door won't open. Neither will you." | door thud, wind | 5 | 4.0 |
| S02 | WANT | Medium close-up | Owen sinks deeper into the armchair; Biscuit thumps his tail | OWEN: "Then we wait. Like grown-ups do." | armchair creak, fire | 5 | 3.0 |
| S03 | PLANT | Medium | Maya flings Owen's soaking-wet green mittens onto the hearth by a snow-caked shovel | (silent) | wet slap, hiss, fire | 4 | 2.5 |
| S04 | ESCALATION | Close-up | Maya rams the front door, bounces off in a puff of snow | MAYA: "Fine. I'll dig us out myself." | thud, wind | 5 | 3.0 |
| S05 | ESCALATION | Over-the-shoulder | Owen jabs a thumb at the door; Maya stiffens | OWEN: "You always leave first anyway. Go." | log shifts, wind | 5 | 3.0 |
| S06 | LOW POINT | Extreme close-up | Maya turns to the frosted window, one tear spills | (silent) | wind, log settles | 4 | 2.5 |
| S07 | TWIST | Medium close-up | Maya opens the back door on a freshly shovelled path to her car | MAYA: "You shovelled my path. Every single morning?" | door bangs, wind | 5 | 3.4 |
| S08 | HEART BEAT | Wide | Maya flings her arms round Owen; he hugs back, eyes shut | (silent) | wool rustle, door creak | 4 | 3.5 |
| S09 | PAYOFF | Medium close-up | Owen squeezes her shoulder, glances away | OWEN: "Somebody had to keep you coming back." | pat on wool, fire | 5 | 3.2 |
| S10 | BUTTON | Wide | The snowman collapses onto Biscuit, who bursts out sneezing | (silent) | thump, sneeze | 4 | 2.8 |
| **Total** | | | | | | 46 | **30.9** |

## Shots: full prompts

Every shot: set the Settings table values, set the slots, paste the Image Prompt, **Create Image**, pick, paste the Video and Audio Prompt, set Manual Video Length, uncheck the public gallery, **Create Video** once.

### S01 — HOOK

Use Consistent Character ON · Reference Photo = MAYA anchor · Reference Photo 2 empty · Manual Video Length **5**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close-up, vertical 9:16 composition. Reference image 1 is MAYA. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke; signature detail: a cranberry-red pom-pom beanie; round shape language. Framed from mid-chest up, legs and feet out of frame. Both hands yanking a frozen front-door handle as she whips her head round toward camera, fringe flying, lips slightly parted, exasperated, centre frame, eyes toward camera-left. Front hallway of a log cabin on Christmas Eve night, snow packed against the frosted door glass, cool blue snow-light through the glass behind her, warm amber fairy lights on the ceiling beams. One pine wreath with a red satin bow on the door. Exactly one person in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S01 — Door won't budge. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Quick push-in. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. MAYA (the woman with a black bob in the cream snowflake sweater) yanks the frozen door handle and whips round toward camera, exasperated, and after one quick breath says in a woman's voice in her mid-thirties, bright and high, crisp, quick natural pace, frazzled but loving, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction, firmly: "The door won't open. Neither will you." Sound: Maya's voice up front, the wreath thudding on the stuck door, wind against frosted windows. No music. No subtitles. No on-screen text.
```

### S02 — WANT

Use Consistent Character ON · Reference Photo = OWEN anchor · Reference Photo 2 = BISCUIT anchor · Manual Video Length **5**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Medium close-up, vertical 9:16 composition. Reference image 1 is OWEN; reference image 2 is BISCUIT. OWEN — man in his early 40s: square face, short sandy-brown hair receding at the temples, straight ginger-brown brows, deep-set grey-blue eyes, broad nose, short ginger-brown beard trimmed clear of the lips, fair skin with a ruddy undertone, freckles, rectangular dark-framed glasses; wearing a pine-green and black buffalo-check flannel shirt; signature detail: a grey knit scarf worn low around the neck; square shape language, slumped deep in the armchair with his arms folded tight, lips slightly parted, smug, left of frame, eyes toward camera-right. BISCUIT — adult dog: a tricolour beagle with a tan head, a white muzzle, chest and paws, a black saddle across the back, long soft brown ears, big round dark-brown eyes and a shiny black nose; signature detail: a red plaid collar with a plain round brass disc; round shape language, chin resting on the armrest and gazing up at him, right of frame. Framed from mid-chest up, legs and feet out of frame. Log cabin living room on Christmas Eve night, glowing decorated tree and crackling fireplace behind them, warm fireplace key from the right, cool blue window rim light from the left. One worn leather armchair. Exactly one person and one dog in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S02 — Owen won't move. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Static. BISCUIT (the beagle in the red plaid collar) thumps its tail on the armrest, lips closed and does not speak. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. OWEN (the bearded man with glasses in the green check flannel) folds his arms tighter and sinks into the armchair, smug, and after one quick breath says in a man's voice in his early forties, low, gravelly, clipped, grumbling, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction, flatly: "Then we wait. Like grown-ups do." Sound: Owen's voice up front, the armchair creaking, crackling log fire. No music. No subtitles. No on-screen text.
```

### S03 — PLANT

Use Consistent Character ON · Reference Photo = MAYA anchor · Reference Photo 2 empty · Manual Video Length **4**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Medium, vertical 9:16 composition. Reference image 1 is MAYA. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke, charcoal leggings and red-and-white knit slipper socks; signature detail: a cranberry-red pom-pom beanie; round shape language, mid-fling with one arm whipping toward the hearth, irritated, right of frame, eyes on the hearth at frame left. Log cabin living room on Christmas Eve night, crackling fireplace at frame left, warm fireplace key from the left, cool blue window light from the right, harder shadows. A pair of soaking-wet pine-green knit mittens flying from her hand; one snow-caked shovel leaning against the fireplace stones, dripping meltwater. Exactly one person in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S03 — The wet mittens. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap zoom. MAYA (the woman with a black bob in the cream snowflake sweater) flings the soaking-wet green mittens onto the hearth by the shovel, irritated. Nobody speaks. Keep faces, hair, outfits and props identical to the start image. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Sound: a wet slap on stone, crackling log fire, distant. No music. No subtitles. No on-screen text.
```

### S04 — ESCALATION

Use Consistent Character ON · Reference Photo = MAYA anchor · Reference Photo 2 empty · Manual Video Length **5**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close-up, vertical 9:16 composition. Reference image 1 is MAYA. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke; signature detail: a cranberry-red pom-pom beanie; round shape language. Framed from mid-chest up, legs and feet out of frame. Shoulder rammed against the front door and bouncing off in a puff of snow, fringe blown up, lips slightly parted, determined, left of frame, eyes toward camera. Front hallway of the log cabin on Christmas Eve night, snow hissing through the door frame, cool blue snow-light through the frosted door glass, warm amber fairy lights on the beams. One heavy wooden front door with a pine wreath. Exactly one person in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S04 — Shoulder to the door. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Quick push-in. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. MAYA (the woman with a black bob in the cream snowflake sweater) rams her shoulder into the front door and bounces off in a puff of snow, determined, and after one quick breath says in a woman's voice in her mid-thirties, bright and high, crisp, quick natural pace, frazzled but loving, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction, proudly: "Fine. I'll dig us out myself." Sound: Maya's voice up front, a heavy thud on the door, wind outside. No music. No subtitles. No on-screen text.
```

### S05 — ESCALATION

Use Consistent Character ON · Reference Photo = MAYA anchor · Reference Photo 2 = OWEN anchor · Manual Video Length **5**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Over-the-shoulder, vertical 9:16 composition. Reference image 1 is MAYA; reference image 2 is OWEN. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke; signature detail: a cranberry-red pom-pom beanie; round shape language, seen from behind her right shoulder in the foreground, shoulders stiff, lips closed, left edge of frame. OWEN — man in his early 40s: square face, short sandy-brown hair receding at the temples, straight ginger-brown brows, deep-set grey-blue eyes, broad nose, short ginger-brown beard trimmed clear of the lips, fair skin with a ruddy undertone, freckles, rectangular dark-framed glasses; wearing a pine-green and black buffalo-check flannel shirt; signature detail: a grey knit scarf worn low around the neck; square shape language, standing by the fireplace and jabbing a thumb toward the front door, lips slightly parted, bitter, centre-right, three-quarter toward camera, eyes on Maya. Log cabin living room on Christmas Eve night, crackling fireplace behind him, warm firelight key from the right, hard cool shadows from the left. Plain stockings on the mantel. Exactly two people in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S05 — Owen's low blow. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Static. MAYA (the woman with a black bob in the cream snowflake sweater) stiffens, back to camera, lips closed and does not speak. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. OWEN (the bearded man with glasses in the green check flannel) jabs a thumb toward the front door, bitter, and after one quick breath says in a man's voice in his early forties, low, gravelly, clipped, grumbling, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction, flatly: "You always leave first anyway. Go." Sound: Owen's voice up front, crackling log fire. No music. No subtitles. No on-screen text.
```

### S06 — LOW POINT (silent)

Use Consistent Character ON · Reference Photo = MAYA anchor · Reference Photo 2 empty · Manual Video Length **4**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Extreme close-up, vertical 9:16 composition. Reference image 1 is MAYA. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke; signature detail: a cranberry-red pom-pom beanie; round shape language. Framed from mid-chest up, legs and feet out of frame. Face turned sharply toward a frosted window, eyes welling with a single tear, lips pressed together, hurt, centre frame, eyes on the window at frame right. Back room of the log cabin on Christmas Eve night, cool blue snow-light from the window across her face, hard shadows, faint warm amber glow behind her. Fern-like frost patterns on one small window pane. Exactly one person in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S06 — Maya is stung. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked. MAYA (the woman with a black bob in the cream snowflake sweater) turns sharply to the frosted window as one tear spills over, hurt. Nobody speaks. Keep faces, hair, outfits and props identical to the start image. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Sound: wind against the frosted window, a log settling in the fire, distant. No music. No subtitles. No on-screen text.
```

### S07 — TWIST

Use Consistent Character ON · Reference Photo = MAYA anchor · Reference Photo 2 empty · Manual Video Length **5**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Medium close-up, vertical 9:16 composition. Reference image 1 is MAYA. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke; signature detail: a cranberry-red pom-pom beanie; round shape language. Framed from mid-chest up, legs and feet out of frame. In the wide-open back doorway, turning back toward camera three-quarter, lips slightly parted, stunned, centre-left, eyes toward camera-right. Back door of the log cabin on Christmas Eve night, blue snowy twilight outside, warm lantern light spilling onto the snow, warm amber cabin glow on her face from the right. A pair of soaking-wet pine-green knit mittens clutched in her hands; a neatly shovelled path through deep snow leading to one small red car; one lopsided snowman with a carrot nose and a red bucket on its head beside the path; one glowing brass porch lantern above the door. Exactly one person in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S07 — The shovelled path. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Quick push-in. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. MAYA (the woman with a black bob in the cream snowflake sweater) wrenches the back door wide, clutching the wet green mittens, and spins to camera, stunned, and after one quick breath says in a woman's voice in her mid-thirties, bright and high, crisp, quick natural pace, frazzled but loving, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction, softly: "You shovelled my path. Every single morning?" Sound: Maya's voice up front, the back door banging open, wind gusting over fresh snow. No music. No subtitles. No on-screen text.
```

### S08 — HEART BEAT (silent)

Use Consistent Character ON · Reference Photo = MAYA anchor · Reference Photo 2 = OWEN anchor · Manual Video Length **4**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Wide, vertical 9:16 composition. Reference image 1 is MAYA; reference image 2 is OWEN. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke, charcoal leggings and red-and-white knit slipper socks; signature detail: a cranberry-red pom-pom beanie; round shape language, arms flung around Owen's neck in mid-hug, cheek on his shoulder, eyes shining with tears, moved, left of centre. OWEN — man in his early 40s: square face, short sandy-brown hair receding at the temples, straight ginger-brown brows, deep-set grey-blue eyes, broad nose, short ginger-brown beard trimmed clear of the lips, fair skin with a ruddy undertone, freckles, rectangular dark-framed glasses; wearing a pine-green and black buffalo-check flannel shirt, brown canvas work trousers and tan snow boots; signature detail: a grey knit scarf worn low around the neck; square shape language, caught mid-step and hugging her back hard with his eyes shut, right of centre. Open back doorway of the log cabin on Christmas Eve night, full warm amber glow from the cabin behind them, soft snow falling, cool blue twilight beyond. One glowing brass porch lantern above them. Exactly two people in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S08 — The big hug. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld follow. MAYA (the woman with a black bob in the cream snowflake sweater) flings her arms around Owen in the open doorway, moved. OWEN (the bearded man with glasses in the green check flannel) hugs her back hard, eyes shut. Nobody speaks. Keep faces, hair, outfits and props identical to the start image. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Sound: wool rustling, distant wind. No music. No subtitles. No on-screen text.
```

### S09 — PAYOFF

Use Consistent Character ON · Reference Photo = MAYA anchor · Reference Photo 2 = OWEN anchor · Manual Video Length **5**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Medium close-up, vertical 9:16 composition. Reference image 1 is MAYA; reference image 2 is OWEN. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke; signature detail: a cranberry-red pom-pom beanie; round shape language, tucked under his arm with her head on his shoulder, smiling, lips closed, left of frame, eyes up at him. OWEN — man in his early 40s: square face, short sandy-brown hair receding at the temples, straight ginger-brown brows, deep-set grey-blue eyes, broad nose, short ginger-brown beard trimmed clear of the lips, fair skin with a ruddy undertone, freckles, rectangular dark-framed glasses; wearing a pine-green and black buffalo-check flannel shirt; signature detail: a grey knit scarf worn low around the neck; square shape language, squeezing her shoulder and glancing aside, lips slightly parted, sheepish, right of frame, eyes toward camera-left. Framed from mid-chest up, legs and feet out of frame. Back doorway of the log cabin on Christmas Eve night, full warm amber light from the porch lantern and the fireplace inside, snow drifting behind them. A pair of soaking-wet pine-green knit mittens dangling from her hand. Exactly two people in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S09 — Owen finally confesses. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Static. MAYA (the woman with a black bob in the cream snowflake sweater) rests her head on his shoulder, smiling, lips closed and does not speak. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. OWEN (the bearded man with glasses in the green check flannel) squeezes her shoulder and glances aside, sheepish, and after one quick breath says in a man's voice in his early forties, low, gravelly, clipped, grumbling, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction, warmly: "Somebody had to keep you coming back." Sound: Owen's voice up front, a pat on wool, crackling log fire inside. No music. No subtitles. No on-screen text.
```

### S10 — BUTTON (silent)

Use Consistent Character ON · Reference Photo = MAYA anchor · Reference Photo 2 = OWEN anchor · BISCUIT held by his Bible line only · Manual Video Length **4**

**Image Prompt**
```
Anime feature-film look: clean confident line art, cel shading with soft gradient shadows, large expressive eyes with layered highlights, detailed flowing hair, richly painted backgrounds, glowing atmospheric light, cinematic composition, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Wide, vertical 9:16 composition. Reference image 1 is MAYA; reference image 2 is OWEN. MAYA — woman in her mid-30s: round face, jet-black hair in a chin-length blunt bob with a full fringe, straight dark brows, dark-brown almond-shaped eyes, small button nose, bright wide smile, warm light-tan skin with a golden undertone, a small beauty mark under her right eye; wearing a cream Fair Isle sweater with a cranberry-red snowflake yoke, charcoal leggings and red-and-white knit slipper socks; signature detail: a cranberry-red pom-pom beanie; round shape language, arm in arm with Owen in the lit back doorway in the background, both whirling toward the yard, upper centre. OWEN — man in his early 40s: square face, short sandy-brown hair receding at the temples, straight ginger-brown brows, deep-set grey-blue eyes, broad nose, short ginger-brown beard trimmed clear of the lips, fair skin with a ruddy undertone, freckles, rectangular dark-framed glasses; wearing a pine-green and black buffalo-check flannel shirt, brown canvas work trousers and tan snow boots; signature detail: a grey knit scarf worn low around the neck; square shape language, beside her in the doorway, upper centre-right. BISCUIT — adult dog: a tricolour beagle with a tan head, a white muzzle, chest and paws, a black saddle across the back, long soft brown ears, big round dark-brown eyes and a shiny black nose; signature detail: a red plaid collar with a plain round brass disc; round shape language, bursting head-first out of a heap of falling snow in the foreground, ears flying, startled, lower centre. Snowy back yard of the log cabin on Christmas Eve night, deep blue twilight, warm amber glow from the doorway and the porch lantern behind them. One lopsided snowman with a carrot nose and a red bucket on its head, mid-collapse onto the dog. Exactly two people and one dog in frame and no one else. Dynamic composition, subject fills the frame. No photoreal or 3D-render look, no western cartoon style, no muddy or messy linework, no off-model faces, no chibi or toddler proportions, no flat lifeless colour, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
S10 — The snowman collapses. Anime feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked. BISCUIT (the beagle in the red plaid collar) bursts sneezing from the collapsing snowman, startled. MAYA (the woman with a black bob in the cream snowflake sweater) and OWEN (the bearded man with glasses in the green check flannel) turn. Nobody speaks. Keep faces, hair, outfits and props identical to the start image. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Sound: a thump, a sneeze, distant wind. No music. No subtitles. No on-screen text.
```

## Edit notes

- Before assembling, play or scrub every spoken clip (S01, S02, S04, S05, S07, S09). If any letters or a caption are drawn into the picture, regenerate that clip once with the same prompt, the dialogue kept, and this sentence added right after the spoken line: `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.`
- **≡** (top right) → **New**, then click **Vertical 9:16** above the preview (the canvas keeps no fixed default after New).
- Drop S01 to S10 on track 1 in order (find each by its `S## —` title in **My AI Videos**), then **Auto Align Clips** (the first clip snaps to 00:00, later ones land where dropped).
- Trim each clip to the **Trim s** column with Cut + Delete (Section 7c): dialogue clips keep about 0.1 s before the first word and 0.15 s after the last; silent clips cut in on the first motion and out on the landing.
- S01 (hook) keeps up to 4.0 s; S08 (heart beat) keeps 3.5 s so the hug lands; S10 cuts out on the sneeze, not after it.
- Trims add up to **30.9 s** (target 29 to 31 s). Auto Align again, play from 0:00, check there are no gaps, black frames or frozen holds, then click **Save** and type `Snowed In – Mini Drama` in the **Save project** dialog's **Project name:** field (a new project always asks), then **Export Video** → check High / FullHD / mp4 → **Create**. If a **Progress 1/1** box for an earlier export opens instead, click **Close** (never **Stop**), wait about 30 seconds and click **Export Video** again.
- Trim by pixels: after **Zoom in**, measure pixels per second as a clip's width ÷ its known length (each zoom step doubles the scale), then drag or cut.
- If a voice drifts between Maya's shots, re-paste her VOICE line from the Bible block above and swap the delivery tag for `warmly` or `softly`; regenerate that shot once.
