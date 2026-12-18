# VideoExpress UI map

Observed live 2026-10-23; updated from the 2026-11-14 VideoExpress 3.5 capture. Labels are shown **bold**, exactly as they appear. If the UI changes, find the control by its visible text and keep going.

## Top bar
**New** · **Open** · **Save** (its arrow opens **Save Project As** / **Export Project**) · **My Videos** · **Public Gallery** · **Workflows** · orange **Export Video** button.

## Right sidebar
**Media Library** · **Create with AI** · Import Media / Text to Speech · Text Animations · Filters · Fast Cut · Automatic Captions · Audio Cutter.

## Uploading the user's photo
**Media Library** → **My Media** → open **Images** → **Upload file** → **+ Add files** → **Media name** (`STAR - photo` / `COSTAR - photo`) → **Upload files**. Files must be .jpg, .jpeg, .png or .gif, up to 15 MB; HEIC/WEBP need converting first. **Import Media** has no upload for this; use the Media Library.

## Create with AI → Stylize Character (photo → likeness in your style)
- The card sits in the **Create with AI** list directly under **Smart Edit** (scroll the list a little).
- Click the **select** link in "Please select an image." to open the **Select Image** picker. **Choose Image** swaps the source image later.
- The style dropdown appears only after an image is loaded. Options: **Style: Realistic**, **Style: 3D Pixar** (the default), **Style: Anime**, **Style: Comic Book**, **Style: Line Art**, **Style: Watercolor**.
- Which one the playbook uses (PLAYBOOK Section 3):

| Drama style | Stylize Character preset |
|---|---|
| 3D cartoon (default) | **Style: 3D Pixar** |
| Realistic | none: skip Stylize Character; `STAR - photo` itself is the anchor's reference |
| Anime | **Style: Anime** |
| Comic book | **Style: Comic Book** |
| Watercolor | **Style: Watercolor** |
| Line art | **Style: Line Art** |
| 2D cartoon | none in the list: use **Smart Edit** (below) |
| Any other look | none: use **Smart Edit** (below) |

  **Style: Realistic** is not used by the playbook.
- No prompt box, no aspect control and no prompt enhancer. Nothing is remembered between openings.
- **Create Image** makes the stylized version. **Save Image** is disabled until a result exists. Where the saved image lands was not seen live: look in **My AI Images**, then **Images** and **Default**, sorted **Newest**.
- Only **Close** exits the card (there is no X).

## Create with AI → Smart Edit (restyle for 2D cartoon and other looks; fallback for the rest)
**Smart Edit Prompt** (textarea) · **Reference Photo** · **Reference Photo 2** (optional) · **Reference Photo Type** dropdown (Human / 2D / 3D / PhotoRealistic / Other; set it to match the source photo, **Human** for a real photo) · **Automatically enhance my image prompt** (ON by default; turn it OFF) · **Landscape 16:9** / **Vertical 9:16** · **Create Image** · **Save Image** (saves to **My AI Images**). The result is newly generated, so faces can change.

## Create with AI → Create Video From Prompt (the generation dialog)
Menu entries include: **Create Video From Prompt** (Image to Video · Lipsync HD · Narrate · Consistent Character, "3.5" badge), Text To Video, First Frame Last Frame, Smart Edit, Stylize Character, Image To Video (Old Algorithm), Lipsync Video (Old Algorithm), Outpainting, Change Aspect Ratio, AI Sound Maker. **Use Create Video From Prompt for anchors and every shot.** The "3.5" badge is a version label. It is not a model name you need to check.

| Control | Default | Set it to |
|---|---|---|
| **Landscape 16:9** / **Vertical 9:16** | Vertical | **Vertical 9:16** |
| **Image Prompt** (textarea) | keeps last value | select all, delete, type the new prompt |
| **Video and Audio Prompt** (textarea, "New – Multi-Shot" label) | keeps last value | select all, delete, type a new prompt starting with `S## —` |
| **Image Type** (select) | **Image Type: Human** (resets at every open) | Your style row's Image Type (table below). Options: **Image Type: Human**, **Image Type: 2D**, **Image Type: 3D**, **Image Type: Photorealistic (Cinematic)**, **Image Type: Other**. Set it before Creative mode |
| **Use Creative mode** | off | **ON** for every style. Ticking it greys out **Image Type**, so set Image Type first |
| **Automatically enhance my image prompt** | **on** | **OFF** (it rewrites your character text). Deleting the prompt text can re-tick it: check again after typing |
| **Use Consistent Character** | off (resets every open) | ON when a character with an anchor is in the shot; fill the **Reference Photo** / **Reference Photo 2** slots (below) |
| **Lipsync HD Video** / **Narration Video (Choose my Audio)** | off | OFF |
| **Share this in the public gallery** | **ON** | **uncheck** on every shot (it turns back on when the dialog reopens) |
| **Advanced Mode** | off | **ON** |
| → **Automatically enhance my video prompt** | off | OFF |
| → **Video Only (No Sound)** | off | OFF |
| → **Manual Video Length, sec** (slider 3–10) | off / 5 | ON, then set the slider to **4** (no dialogue) or **5** (dialogue) |
| Buttons | | **Enhance Prompt** (don't use) · **Create Image** · **+ Consistent Character** · **Create Video** |

**Image Type per style** (PLAYBOOK Section 3; **Image Type: Human** is never used):

| Drama style | Image Type |
|---|---|
| 3D cartoon (default) | **Image Type: 3D** |
| Realistic | **Image Type: Photorealistic (Cinematic)** |
| Anime, Comic book, Line art, 2D cartoon | **Image Type: 2D** |
| Watercolor, Any other look | **Image Type: Other** |

The reference image must be in the same style as the Image Type ("This style must match your image type."), which is why the photo is restyled first, except for Realistic, where the photo already matches.

### Consistent Character slots
- Tooltip: "For best results, please only use close up shots." That is why anchors are chest-up.
- **Reference Photo** (note "This style must match your image type.") and **Reference Photo 2** ("Optional"). Each opens **Select Image**. A trash icon on a thumbnail empties the slot.
- The two slot buttons share one style; clicking by style alone can fill slot 2. Use the FIRST slot button for the main character and confirm by the thumbnail.
- "Please select a reference photo." means slot 1 is empty.
- The first time, VideoExpress may show a one-time **Disclaimer** with only an **I Agree** button. The user clicks it, not you.
- Characters go only in the **Reference Photo** / **Reference Photo 2** slots. If "Aspect ratio needs to be 16:9" (or 9:16) appears, a start image was loaded from the library by mistake: use the slots instead.
- **+ Consistent Character** has no name field. It saves the selected image to **My AI Images**; use it only when the **Save Image** icon is missing.
- After **Create Image** with Use Consistent Character on, the app shortens the Image Prompt in the box. Paste the full prompt again before any new Create Image.

### Select Image picker
Folders: **Audio**, **Default**, **Images**, **My AI Audio**, **My AI Images**, **My AI Videos**, **Videos**. Controls: **Search...**, order by name / **Newest** / **Oldest**, **Upload file**, **Choose**, **Back**, **Close**. Folder tiles may not show in the page text: use a screenshot and click them. **Choose** does nothing until a tile is visibly selected. If a folder shows "Empty.", click **Back**, wait 15 s and open it again.

### Dialog quirks
- The dialog may keep the previous shot's text and images or reset some fields to their defaults (Image Type back to Human, Creative mode off, enhancers on, public gallery on), so set every field every time. Slots can keep old anchors: check the thumbnails every shot.
- Ticking **Manual Video Length** resets the slider to **10**. Set the slider after ticking, then re-read it. Click the handle and use Arrow Left/Right if dragging misses.
- **Create Video** is often below the fold. Scroll inside the dialog with the mouse wheel.
- The **Close** button is unreliable. Use the top-right **X**.
- Element references go stale after every change. Re-read the page before each click so you don't toggle the wrong checkbox.
- Generated images are 1088×1920 (vertical) and appear in a carousel, two per **Create Image**. Make sure the new one is selected (✓) before you click Create Video. Hover an image for its **Save Image** icon (toast: "saved in your Media Library in the category 'My AI Images'").
- Creative mode can rewrite the Image Prompt text in the box. That's expected with Creative mode ON.
- Keeping the dialog open from the first shot to the last helps each voice stay the same.

### Submission results
- Success: toast *"Your video will appear in your Media Library under the My Media tab when it's ready."* plus *"Video: <id>"*.
- *"You can generate up to 5 AI videos in parallel…"*: nothing was created. Wait 60 s and click **Create Video** once more.
- Login / Terms / Disclaimer / upgrade / payment screen: the user must click it. Ask them, wait for "done", then continue.

### Not used in this workflow
**Text to Speech**, **Voice Changer**, **Save Audio**, **Add voiceover**, **AI Sound Maker**, **Lipsync HD Video**, **Narration Video**. Voices and sound come only from the Video and Audio Prompt.

## Media Library
**Media Library** → **My Media** tab → double-click the **My AI Videos** folder (sort **Newest**). Each card is titled with the start of its video prompt, which is why every prompt starts with `S## —`. Rendering clips show a **% ring**. Leave and re-enter the folder to refresh. Thumbnails can look cropped, so trust the title. Anchors and saved stylized images are in **My AI Images**; **Preview** opens a bigger view of an image.

## Timeline editor
- **Preview** top-left, with the canvas buttons **Landscape 16:9** / **Vertical 9:16** above it. Player buttons: **Step backward**, **Play**, **Step forward**. The time readout shows whole seconds only.
- **Timeline toolbar:** Undo · Redo | **Zoom out** · **Zoom in** | Add track below · Add track at top | Copy · Paste · **Cut** (scissors, which splits the clip under the playhead; no selection needed) | Save current frame.
- **Track row, left side:** **Auto Align Clips** (`+|+`, packs clips together and closes gaps) · Fast Cut Toggle · Mute · Disable video · trash. ⚠️ The trash icon deletes the whole TRACK. Never use it for a clip.
- **Adding clips:** drag a thumbnail from My AI Videos onto track 1. It lands where you drop it, so click Auto Align Clips afterwards.
- **Selecting:** left-click a clip. There's no properties panel and there are no numeric start/end/duration fields.
- **Right-click a clip:** Properties (volume only), Resize and move, Voice Changer, Save Audio, Separate Audio and Video, Transition In/Out/Between, Add voiceover, **Delete**.
- **Deleting a clip piece:** right-click → **Delete**. The keyboard Delete/Backspace keys do nothing. Deleting leaves a gap (no ripple), so click **Auto Align Clips**.
- **Trimming by edge:** both clip edges are drag handles (about 8 px wide, full clip height). Right edge leftward trims the end. Left edge rightward trims the start but shifts the clip and leaves a gap, so click Auto Align Clips. Minimum clip width is 10 px.
- **Playhead:** click the ruler strip above the tracks, or use Step forward/backward (about 0.1 s per press after 3 zoom-ins), or focus the playhead handle and press Arrow Left/Right (1 px per press). There's no timecode input.
- **Scale:** after clicking **Zoom in** 3 times from the default, the ruler labels every 3 s, 120 px apart: **40 px = 1 s**, **1 px = 25 ms**.
- **No audio waveform** on the timeline. Judge cut points from the preview frame and by playing the audio.
- **Fast Cut** adds transitions only. Don't use it for dead-air removal.

## Save and export
1. **Save** (name the project `[Title] – Mini Drama`; use **Save Project As** to rename).
2. **Export Video** → **High** / **FullHD** / **mp4** → server queue ("number N in the queue").
3. **My Videos** lists the finished file with a download link. Files are hosted for 40 days.
