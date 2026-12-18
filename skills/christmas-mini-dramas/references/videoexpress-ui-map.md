# VideoExpress UI map

Observed live 2026-10-23; updated from the 2026-11-14 VideoExpress 3.5 capture and corrected from a live test run on 2026-12-18. Labels are shown **bold**, exactly as they appear. If the UI changes, find the control by its visible text and keep going. Items marked "seen live on 2026-12-18" were used in that run.

The app steps were checked in a small full run in the live app on 2026-12-18 (a 3D cartoon test, two shots, in 9:16 and 16:9, from character anchor to saved projects and exports). Not yet verified live: a full-length 45-second drama, the Realistic and other non-3D styles, a co-star in the second reference slot, and a real uploaded photo (the test used an AI-generated portrait).

## Top bar and the ≡ menu (seen live on 2026-12-18)
- At narrower browser widths the editor's top bar shows only **Save**, the orange **Export Video** button and **My Videos**. Wider windows may show more items.
- **New** and **Open** are in the menu button (**≡**) at the top right. That menu also lists My Videos, My Purchases, Public Gallery, Workflows, Edit profile, Tutorials, Support and Log out. Click only **New** and **Open** there, nothing else.
- When a video finishes, a grey toast "The generation of your AI Video has been successfully completed." with **Show me** appears. It can cover the top of the **≡** menu for about 10 seconds: wait for it to go or close it before clicking **New** or **Open**.
- The arrow next to **Save** (with **Save Project As** / **Export Project**) comes from the 3.5 screen map and may be hidden at narrow widths. It is not needed: see the project menu below.

### Project menu
- **New** (**≡** menu, seen live): starts a clean, empty project with two empty tracks. Used once, before assembling the drama. Never discard unsaved user work.
- **Save** (top bar, seen live): on a new project, plain **Save** opens a **Save project** dialog with a **Project name:** field and Save / Close buttons, so the first **Save** after **New** names the project. Name: `[Title] – Mini Drama` (e.g. `The Wrong Gift – Mini Drama`; en dashes are accepted). Toast: "Project is successfully saved." On a project you opened again to fix, **Save** re-saves it under its current name.
- **Save Project As** (under the arrow next to **Save**, when that arrow is visible): use it only if the arrow is visible and the project's name must change. It was hidden in the live test.
- **Open** (**≡** menu, seen live): opens the **Open Project** dialog (Import project, Search..., the project list with date and time, Open / Close), for example to go back to the project for a fix, or to check that it is saved under its name. Its banner says files are hosted for up to 50 days.
- **Export Project** (arrow next to **Save**): not used in this workflow. Video files come from the orange **Export Video** button.

## Right sidebar
**Media Library** · **Create with AI** · Import Media / Text to Speech · Text Animations · Filters · Fast Cut · Automatic Captions · Audio Cutter.

## Uploading the user's photo (not yet verified live)
**Media Library** → **My Media** → open **Images** → **Upload file** → **+ Add files** → **Media name** (`STAR - photo` / `COSTAR - photo`) → **Upload files**. Files must be .jpg, .jpeg, .png or .gif, up to 15 MB; HEIC/WEBP need converting first. **Import Media** has no upload for this; use the Media Library. (The live test used an AI-generated portrait already in the library, so this upload path was not exercised.)

## Create with AI → Stylize Character (photo → likeness in your style)
- The card sits in the **Create with AI** list directly under **Smart Edit** (scroll the list a little).
- Click the **select** link in "Please select an image." to open the **Select Image** picker. **Choose Image** swaps the source image later.
- The style dropdown appears only after an image is loaded. Options: **Style: Realistic**, **Style: 3D Pixar** (the default), **Style: Anime**, **Style: Comic Book**, **Style: Line Art**, **Style: Watercolor**.
- Which one the playbook uses (PLAYBOOK Section 3):

| Drama style | Stylize Character preset |
|---|---|
| 3D cartoon (default) | **Style: 3D Pixar** |
| Realistic | none: skip Stylize Character; `STAR - photo` itself is the anchor's reference (not yet verified live) |
| Anime | **Style: Anime** |
| Comic book | **Style: Comic Book** |
| Watercolor | **Style: Watercolor** |
| Line art | **Style: Line Art** |
| 2D cartoon | none in the list: use **Smart Edit** (below) |
| Any other look | none: use **Smart Edit** (below) |

  **Style: Realistic** is not used by the playbook.
- No prompt box, no aspect control and no prompt enhancer. Nothing is remembered between openings.
- **Create Image** makes the stylized version. **Save Image** is disabled until a result exists. The saved image lands in **My AI Images**, where its picker tile is captioned "Stylize Character" (seen live on 2026-12-18).
- Only **Close** exits the card (there is no X).

## Create with AI → Smart Edit (restyle for 2D cartoon and other looks; fallback for the rest; not yet verified live)
**Smart Edit Prompt** (textarea) · **Reference Photo** · **Reference Photo 2** (optional) · **Reference Photo Type** dropdown (Human / 2D / 3D / PhotoRealistic / Other; set it to match the source photo, **Human** for a real photo) · **Automatically enhance my image prompt** (ON by default; turn it OFF) · **Landscape 16:9** / **Vertical 9:16** · **Create Image** · **Save Image** (saves to **My AI Images**). The result is newly generated, so faces can change.

## Create with AI → Create Video From Prompt (the generation dialog)
Menu entries include: **Create Video From Prompt** (Image to Video · Lipsync HD · Narrate · Consistent Character, "3.5" badge), Text To Video, First Frame Last Frame, Smart Edit, Stylize Character, Image To Video (Old Algorithm), Lipsync Video (Old Algorithm), Outpainting, Change Aspect Ratio, AI Sound Maker. **Use Create Video From Prompt for anchors and every shot.** The "3.5" badge is a version label. It is not a model name you need to check. At narrow widths the dialog fills the screen and scrolls.

Every row below was seen live on 2026-12-18 unless marked otherwise.

| Control | Default | Set it to |
|---|---|---|
| **Landscape 16:9** / **Vertical 9:16** (dialog header) | Vertical | **Vertical 9:16** (check it every shot) |
| **Image Prompt** (textarea) | keeps last value | select all, delete, type the new prompt |
| **Video and Audio Prompt** (textarea) | keeps last value | select all, delete, type a new prompt starting with the shot tag, e.g. `S07 —` |
| **Multi-Shot** toggle (next to Video and Audio Prompt) | off | leave it alone (off) |
| **Image Type** (select) | **Image Type: Human** | Your style row's Image Type (table below). Options: **Image Type: Human**, **Image Type: 2D**, **Image Type: 3D**, **Image Type: Photorealistic (Cinematic)**, **Image Type: Other**. Set it before Creative mode |
| **Use Creative mode** | off | **ON** for every style. Ticking it greys out **Image Type**, so set Image Type first |
| **Automatically enhance my image prompt** | **on** | **OFF** (it rewrites your character text). Deleting the prompt text can re-tick it: check again after typing |
| **Use Consistent Character** | may already be ticked | ON when a character with an anchor is in the shot; fill the **Reference Photo** / **Reference Photo 2** slots (below) |
| **Lipsync HD Video** / **Narration Video (Choose my Audio)** | off | OFF |
| **Share this in the public gallery** | **ON** | **uncheck** it. It stayed unticked between shots while the dialog stayed open, but turns back on when the dialog reopens: check it every shot |
| **Advanced Mode** | off | **ON** |
| → **Automatically enhance my video prompt** | showed unticked once Advanced Mode was on | check it is unticked (tick nothing) |
| → **Video Only (No Sound)** | off | OFF |
| → **Manual Video Length, sec** (slider 3–10, step 1) | **5** when first ticked; then keeps its value between shots while the dialog stays open | ON, then set the slider to **4** (no dialogue) or **5** (dialogue) and read it back before **Create Video** |
| Buttons | | **Enhance Prompt** (don't use) · **Create Image** · **+ Consistent Character** · **Create Video** |

### Ratio buttons (Vertical 9:16 / Landscape 16:9) (seen live on 2026-12-18)
- The two buttons sit in the dialog header of Create Video From Prompt (and in Smart Edit). The start image comes out in the shape of the selected ratio, and the video follows the start image. This workflow always uses **Vertical 9:16**.
- **Ratio switch warning.** If **Landscape 16:9** gets clicked by mistake while a vertical result is selected, a **Warning** appears: "Your video will be created in the original aspect ratio of your image..." with a **Close** button. Click **Close**, click **Vertical 9:16** again, and check that the selected start image is tall. All other settings and the reference slots are kept.
- If the start image comes back in the wrong shape, the wrong button was selected: click **Vertical 9:16** and **Create Image** again.

**Image Type per style** (PLAYBOOK Section 3; **Image Type: Human** is never used):

| Drama style | Image Type |
|---|---|
| 3D cartoon (default) | **Image Type: 3D** (seen live) |
| Realistic | **Image Type: Photorealistic (Cinematic)** (not yet verified live) |
| Anime, Comic book, Line art, 2D cartoon | **Image Type: 2D** |
| Watercolor, Any other look | **Image Type: Other** |

The reference image must be in the same style as the Image Type ("This style must match your image type."), which is why the photo is restyled first, except for Realistic, where the photo already matches.

### Consistent Character slots
- Tooltip: "For best results, please only use close up shots." That is why anchors are chest-up. The anchor prompt uses the UPPER-BODY Bible line and "framed from mid-chest up, legs and feet out of frame"; in the live test a prompt that named trousers and boots gave a full-body anchor, and every close-up made from it came out full-body too. If the chosen anchor is not chest-up, regenerate once.
- **Reference Photo** (note "This style must match your image type.") and **Reference Photo 2** ("Optional"). Each opens **Select Image**. The first click on **Reference Photo** may only scroll it into view: if the picker did not open, click it again (seen live). A trash icon at the top right of a thumbnail empties the slot; the slot then shows its **Reference Photo** button again.
- A **Use from Library** button sits under the slots: leave it alone.
- The two slot buttons share one style; clicking by style alone can fill slot 2. Use the FIRST slot button for the main character and confirm by the thumbnail. A co-star in **Reference Photo 2** is not yet verified live.
- "Please select a reference photo." means slot 1 is empty.
- The first time, VideoExpress may show a one-time **Disclaimer** with only an **I Agree** button. The user clicks it, not you: ask them to take over the browser, click it and hand control back, then re-read the dialog.
- Characters go only in the **Reference Photo** / **Reference Photo 2** slots. If "Aspect ratio needs to be 16:9" (or 9:16) appears, a start image was loaded from the library by mistake: use the slots instead.
- **+ Consistent Character** has no name field. It saves the selected image to **My AI Images**; use it only when the **Save Image** icon is missing.
- The Image Prompt is not shortened after **Create Image** in this build (seen live: the full text stayed). Still check the prompt box before the next shot.

### Select Image picker (seen live on 2026-12-18)
Folders: **Audio**, **Default**, **Images**, **My AI Audio**, **My AI Images**, **My AI Videos**, **Videos**. Controls: **Search...**, order by name / **Newest** / **Oldest** (images sort **Newest** first by default), **Upload file**, **Choose**, **Back**, **Close**. A banner says your project's files are hosted for up to 50 days.
- **Single-click** a folder to open it. A double-click closed the whole picker without choosing.
- The picker may open inside a folder that shows "Empty.": click **Back**, then open the folder you need.
- Folder tiles may not show in the page text: use a screenshot and click them.
- A saved image's tile is captioned with the first words of its prompt (for example "3D Pixar-style animated feature-film loo..."), not a name you choose; the Stylize result is captioned "Stylize Character". Tiles are square crops, so check framing in the dialog, not in the picker. Note in the ledger which tile (by caption and position, newest first) is which anchor.
- **Choose** does nothing until a tile is visibly selected (it shows a check). After **Choose**, the slot shows the thumbnail with a trash icon.

### Dialog quirks
- The dialog may keep the previous shot's text and images or reset some fields to their defaults (Image Type back to Human, Creative mode off, enhancers on, public gallery on), so set every field every time. Slots can keep old anchors: check the thumbnails every shot.
- **Create Image** takes about 30 to 55 s and returns **two images** in a carousel at the TOP of the dialog (scroll up to see them; older results sit to the left, with arrows). Click one to select it: a check mark shows on its top-right. Make sure the new one is selected before you click **Create Video**.
- Hover the selected image for three icons: zoom, **Save Image** (the floppy icon) and delete. The first toast may read `...saved in your Media Library in the category "".` with an empty name; the image is in **My AI Images**.
- After **Manual Video Length** is ticked, set the slider and read it back every shot. Click the handle and use Arrow Left/Right if dragging misses.
- **Create Video** is often below the fold. Scroll inside the dialog with the mouse wheel. All controls grey out for a few seconds after the click.
- The **Close** button is unreliable. Use the top-right **X**.
- Element references go stale after every change. Re-read the page before each click so you don't toggle the wrong checkbox.
- Generated images are 1088×1920 (vertical).
- Creative mode can rewrite the Image Prompt text in the box. That's expected with Creative mode ON.
- Keeping the dialog open from the first shot to the last helps each voice stay the same, and keeps the slider and unticked share box.

### Submission results (seen live on 2026-12-18)
- Success: *"Your video will appear in your Media Library under the My Media tab when it's ready."* plus *"Video: <id>"*, and a toast *"Your video will appear in the Media Library here under My AI Videos once completed. Show me"*. Record the id in the ledger.
- Timing seen: four 4 to 5 s videos rendered in parallel in about 8 to 9 minutes. When each finishes, the completion toast ("The generation of your AI Video has been successfully completed." with **Show me**) appears and can cover the **≡** menu for about 10 seconds.
- *"You can generate up to 5 AI videos in parallel…"*: nothing was created. Wait for an existing job to finish (60 s, then longer each time) and click **Create Video** once more. Stop after four tries without progress.
- No toast, a timeout or an unclear result: check **My AI Videos** (and the generation ID in the ledger) before resubmitting. Never repeat a submission only because the toast disappeared.
- Login / verification / Terms / Disclaimer: ask the user to take over the browser, do it themselves and hand control back. Never ask for passwords or codes in chat. Upgrade / payment screen: never click it; stop generating (PLAYBOOK Section 9). Then continue from the checkpoint.

### Not used in this workflow
**Text to Speech**, **Voice Changer**, **Save Audio**, **Add voiceover**, **AI Sound Maker**, **Lipsync HD Video**, **Narration Video**, **Use from Library**, **Multi-Shot**. Voices and sound come only from the Video and Audio Prompt.

## Media Library
**Media Library** → **My Media** tab → open the **My AI Videos** folder (sort **Newest**, the default). Each card is titled with the start of its Video and Audio Prompt, so the shot tag is the title (seen live). That is why every prompt starts with the shot tag (`S07 —`). The same tags recur in every production on the account, so match each card by shot number, the generation ID noted in the ledger and this production's creation time; never pick a clip only because it is the newest with that shot number. Rendering clips show a **% ring**. Leave and re-enter the folder to refresh. Thumbnails can look cropped, so trust the title. Anchors and saved stylized images are in **My AI Images**; **Preview** opens a bigger view of an image.

**Caption check before assembly.** Play or scrub every spoken clip. In the live test one spoken 9:16 clip had a garbled subtitle drawn into the picture by the video model, although its prompt ended with "No music. No subtitles. No on-screen text." If any letters or a caption appear, regenerate that clip once with the dialogue kept and this sentence added right after the spoken line: `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.`

## Timeline editor (seen live on 2026-12-18)
- **Preview** top-left, with the canvas buttons **Landscape 16:9** / **Vertical 9:16** above it. Player buttons: **Step backward**, **Play**, **Step forward**. The time readout shows whole seconds only.
- **Canvas-format switch** (the two buttons above the preview, same labels as in the dialog): the canvas keeps no fixed default after **New** (in the live test it was Landscape once and Vertical once, carried over from the previous project). Always click **Vertical 9:16** BEFORE dragging any clip in, even if it already looks selected. The canvas must match the clips, or the video is letterboxed or cropped. Re-read which one is selected before export.
- **Timeline toolbar:** Undo · Redo | **Zoom out** · **Zoom in** | Add track below · Add track at top | Copy · Paste · **Cut** (scissors, which splits the clip under the playhead; no selection needed) | Save current frame.
- **Track row, left side:** **Auto Align Clips** (`+|+`, packs clips together and closes gaps) · Fast Cut Toggle · Mute · Disable video · trash. ⚠️ The trash icon deletes the whole TRACK. Never use it for a clip.
- **Adding clips:** drag a thumbnail from My AI Videos onto track 1. The first clip dropped on an empty track snaps to 00:00; later clips land where they are dropped and can leave gaps, so always click **Auto Align Clips** afterwards. Confirm each placement (track 1, expected duration, this production's shot). If dragging fails, use a visible Add to timeline or Insert control if there is one, or retry with source and track both visible; if it still fails, save the project, keep the ordered clip list and trim notes in the ledger, and ask the user to take over that editor step.
- **Selecting:** left-click a clip. There's no properties panel and there are no numeric start/end/duration fields.
- **Right-click a clip:** Properties (volume only), Resize and move, Voice Changer, Save Audio, Separate Audio and Video, Transition In/Out/Between, Add voiceover, **Delete**.
- **Deleting a clip piece:** right-click → **Delete**. The keyboard Delete/Backspace keys do nothing. Deleting leaves a gap (no ripple), so click **Auto Align Clips**.
- **Trimming by edge:** both clip edges are drag handles (about 8 px wide, full clip height). Dragging the right edge leftward trims the clip's tail (seen live; the trim carried into the export). Left edge rightward trims the start but shifts the clip and leaves a gap. Click **Auto Align Clips** again after every trim. Minimum clip width is 10 px.
- **Playhead:** click the ruler strip above the tracks, or use Step forward/backward, or focus the playhead handle and press Arrow Left/Right (1 px per press). There's no timecode input.
- **Scale:** each **Zoom in** doubles the scale: about 20 px per second at the default zoom, about 40 px/s after one zoom-in, about 80 px/s after two and about 160 px/s after three (seen live: a 5 s clip measured 807 px after three). Do not rely on a fixed figure: measure pixels per second as the width in pixels of a clip of known length (4 s or 5 s, from its generation setting) divided by that length, then convert every trim (seconds × px/s). Re-measure after any zoom change.
- **No audio waveform** on the timeline. Judge cut points from the preview frame and by playing the audio.
- **Fast Cut** adds transitions only. Don't use it for dead-air removal.

## Save and export (seen live on 2026-12-18)
1. Click **Save**. On a new project it opens **Save project** with a **Project name:** field: type `[Title] – Mini Drama` and save. Then check under **≡** → **Open** that it is listed with that name.
2. Click **Export Video**. The dialog has **File name** (prefilled with the project name), **Quality**, **Resolution** and **Format**. Check they read **High** / **FullHD** / **mp4** (they were already the defaults in the live test) and click **Create** (the button is not called "Export"). Toast: "Your movie creation is currently number N in the queue." FullHD is 1080×1920 for 9:16. Exports took about 2 to 3 minutes.
3. **Export Video while another export runs:** clicking **Export Video** may open a **Progress 1/1** box for an earlier export, with **Stop** and **Close**. Click **Close**, never **Stop** (Stop kills that export), wait about 30 seconds, then click **Export Video** again.
4. Post a checkpoint.
5. **My Videos** (top bar) opens as a dialog inside the editor, with **Play**, **Download** and **Delete** icons on each row; never click **Delete**. The finished file has a download link. Files are hosted for up to 50 days. An export still queued when the session must end is reported as queued, with the project name and resume steps; re-export only after it has clearly failed.
