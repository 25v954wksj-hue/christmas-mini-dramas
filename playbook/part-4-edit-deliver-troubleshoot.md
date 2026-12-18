<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 4 of 4 (Sections 7–9): Christmas Mini Dramas

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-1-rules-intake-script.md) · [2](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-2-style-and-character.md) · [3](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-3-shots-and-prompts.md) · [4](https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 7. ASSEMBLE, CUT THE DEAD AIR, EXPORT

Update the ledger (Section 2d) after each editing stage (clips collected, timeline built, trimmed, saved, export queued).

### Editor map
- The app steps were checked in a small full run in the live app on 2026-12-18 (a 3D cartoon test, two shots, in 9:16 and 16:9, from character anchor to saved projects and exports). Not yet verified live: a full-length 45-second drama, the Realistic and other non-3D styles, a co-star in the second reference slot, and a real uploaded photo (the test used an AI-generated portrait). Re-read which canvas button is selected before export.
- **Top bar and ≡ menu:** at narrower browser widths the top bar shows only **Save**, **Export Video** and **My Videos**. **New** and **Open** are in the menu button (≡) at the top right. That menu lists other items too (My Videos, My Purchases, Public Gallery, Workflows, Edit profile, Tutorials, Support, Log out): click only **New** and **Open** there. The video-finished toast ("The generation of your AI Video has been successfully completed." with **Show me**) can cover the top of the ≡ menu for about 10 seconds; wait for it to go or close it first.
- **Save** on a new project opens a **Save project** dialog with a **Project name:** field, so the first Save names it. The arrow next to Save (**Save Project As**) may be hidden at narrow widths.
- **My Videos** opens as a dialog inside the editor, with **Play**, **Download** and **Delete** per row. Never click **Delete**.
- **Preview** is top-left. Above it are the canvas buttons **Landscape 16:9** / **Vertical 9:16**. Below it are **Step backward**, **Play** and **Step forward**. The time readout shows whole seconds only.
- The **timeline toolbar** sits under the preview: Undo, Redo | **Zoom out**, **Zoom in** | Add track | Copy, Paste, **Cut** (scissors icon, which splits at the playhead) | Save current frame.
- The **left end of each track row** has **Auto Align Clips** (icon `+|+`), Fast Cut Toggle, Mute, Disable video and a trash icon. ⚠️ That trash icon deletes the WHOLE TRACK, so never use it to remove a clip.
- **Right-click a clip** for its menu (Properties, Resize and move, …, **Delete**). The keyboard Delete/Backspace keys do NOT delete clips. Use right-click → **Delete**.
- **Zoom:** each **Zoom in** click doubles the scale (about 20 px per second at the default zoom, about 160 px/s after three clicks). Never assume a fixed px/s figure: measure it (7c).
- **Dropping clips:** the first clip dropped on an empty track snaps to 00:00; later clips land where you drop them, which can leave gaps, so always run **Auto Align Clips** after placing clips.
- **Clip edges** are drag handles. Dragging the right edge left trims the end. Dragging the left edge right trims the start but leaves a gap, and **Auto Align Clips** closes it.
- Deleting a piece leaves a gap (no ripple delete), so always click **Auto Align Clips** afterwards.
- The timeline shows thumbnails only, with no audio waveform. Judge cut points by looking at the preview frame and by playing the audio.
- Ignore "Fast Cut". It adds transitions and does not remove dead air.

### 7a. Collect the clips
1. Close the dialog (top-right **X**).
2. Open the ≡ menu at the top right and click **New** to start a clean project. Never discard unsaved work: if **New** asks about the current project, keep it unchanged (it is the user's own project), and never save the user's own project with your clips in it. Confirm the timeline is empty before you go on.
3. Click **Vertical 9:16** above the preview. Always click it, even if it already looks selected, before dragging any clip: after **New** the canvas has no fixed default (in the live test it was Landscape once and kept the previous Vertical once).
4. Right sidebar → **Media Library** → **My Media** tab → double-click the **My AI Videos** folder, sorted **Newest**. Each card is titled with the start of its Video and Audio Prompt, so the shot tag is the title. Clips still rendering show a % ring (in the live test, four clips rendering in parallel took about 8 to 9 minutes). Leave the folder and re-enter it every 30–60 s to refresh, until every S01…S[N] card of this production is finished. If a card still shows the % ring after 20 minutes with no change, treat it as failed (step 5). Type `S` plus the shot number in **Search...** to filter the list if it helps; the tag uses an em dash: `S07 —`. Earlier dramas in the same account carry the same tags, so match each clip by shot number, the generation ID in the ledger and a creation time after this production's start date. Never pick a clip only because it is the newest with that shot number. If two cards of this production share a tag, use the one whose ID is in the ledger, or the newest finished one created during this production. If titles don't show the tag, identify clips by creation order within this production (sorted Newest, the clips run S[N] … S01). Mark each clip `rendered` or `failed` in the ledger.
5. If a clip **failed**, regenerate that one shot (Section 5, same tag; check My AI Videos first so you never duplicate a pending one) and keep going with the rest. Max 2 attempts per shot. If it fails twice, drop the shot and tighten the story around it.
   - **Burned-in text QC (required, before 7b):** play or scrub every spoken (dialogue) clip from start to end and look for letters, a subtitle or a caption drawn into the picture. The model can draw a garbled subtitle of the spoken line even when the prompt ends with "No music. No subtitles. No on-screen text." (seen live on a 9:16 dialogue clip on 2026-12-18). If any appear, regenerate that shot ONCE (Section 5, same tag and start image settings, check My AI Videos first so you never duplicate a pending one) with the dialogue kept word for word and this sentence added right after the quoted line, before the Sound line: `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.` Use the new clip if it is clean; if the text comes back, use the cleaner of the two and say so in one line of the delivery. Note the result in the ledger.

### 7b. Build the timeline
6. Drag each clip of this production onto **track 1** in story order: S01, S02, S03… The first clip on the empty track snaps to 00:00; each later clip lands where you drop it, so drop each one just to the right of the previous clip (step 8's **Auto Align Clips** closes any gap). Identify clips by their title text (`S01 —`, `S02 —`…) and the ledger, never by position in the list.
   - **Verify each placement:** after the first drop, re-read the timeline and check the clip is on track 1 and has the expected length (about 4 or 5 s). Check every later drop the same way before the next one.
   - **If dragging fails:** look for a visible **Add to timeline**, **Insert** or similar control on the clip card and use it only if it is there. Otherwise retry the drag with the clip card and track 1 both visible on screen and the timeline zoomed out.
   - **If you still cannot place clips accurately:** save the project under its 7d step 1 name (**Save**, which asks for the name on a new project), post the ordered clip list and the trim plan in chat, and ask the user to take over the browser for the placement (for example: "Please drag these clips onto track 1 in this order in the open tab, then hand control back and reply 'done'."). When they hand back, re-read the timeline and continue from what is actually there.
   - Never report a finished edit when only generated clips exist.
7. After all drops, re-read the timeline and confirm the order. Fix any clip that's out of place or from an earlier drama (right-click → **Delete**).
8. Click track 1's **Auto Align Clips** (`+|+`) to pack the clips together from 0:00.

### 7c. Dead-air trim (required; this is what makes it feel fast)

**Set up the scale first:** click **Zoom in** 1 or 2 times so each clip is wide enough to drag precisely. Each Zoom in doubles the scale (about 20 px/s at the default zoom, about 40 px/s after one click, 80 after two, 160 after three), so never assume a fixed figure: **measure it**. Read one clip's width in pixels and divide by its known length (4 or 5 s, from the slider setting in the ledger): px per second = clip width ÷ clip seconds. Write that number down as **P**; 0.1 s = P ÷ 10 px. Measure again if you change the zoom. Each **Step forward/backward** press moves the playhead about 0.1 s. You can also click the ruler to jump the playhead, or focus the playhead handle and press Arrow Left/Right (1 px per press).
"Dead air" is any stretch inside a clip where nothing meaningful happens. Cut it all.

**What counts as dead air:**
- the opening frames before the motion or the first word starts (AI clips often begin with a near-frozen frame or a slow drift)
- frames after the action finishes or the last word ends: the "hold", the settle, the stare
- any silent gap of more than 0.25 s between the cut and the first word, or after the last word
- slow-motion drift, camera settling, morphing or a fade at either end

**How much to keep:**
- Keep about 0.1 s before the first word and about 0.15 s after the last word. Never cut into a word. Lines now start after a quick breath, so the first word lands about 0.3–0.5 s in. Cut in at the first frame of motion or 0.1 s before the first word, whichever is earlier.
- For action shots, cut IN just as the motion starts and cut OUT the instant it lands, on the impact or reaction.
- Target 2.5–3.5 s per clip, with a hard floor of 1.5 s. The hook (S01), the heart beat and the payoff (last shot) may run to 4 s.

**Procedure, clip by clip from S01** (Method A, Cut + Delete, is the most reliable):
1. Click the ruler at the clip's start, then press **Play** or **Step forward** while watching the preview. Find the **first good frame**, where real motion or the first word starts.
2. Put the playhead exactly there (Step forward/backward to fine-tune) and click **Cut** (scissors). The clip splits at the playhead.
3. Right-click the small piece on the LEFT of the cut → **Delete**.
4. Keep stepping forward to the **last good frame**, where the action lands or the last word ends plus about 0.15 s. Click **Cut**.
5. Right-click the piece on the RIGHT of the cut → **Delete**.
6. Click track 1's **Auto Align Clips** to close the gaps.
7. Move to the next clip. Its start position changed after Auto Align, so re-read the timeline first.

**Method B (edge drag, faster when you know the amounts):** drag the clip's RIGHT edge left by the number of pixels to remove (seconds × P; e.g. at P = 80, 1.0 s = 80 px), then drag its LEFT edge right by the start amount. Click **Auto Align Clips** again after trimming. Re-read the clip's width after each drag to confirm it changed by the expected amount (new width ÷ P = new length). In the live test an edge-drag trim carried into the export.

**If you cannot judge motion or audio** (your browser tool can't play media, or you're unsure), use these default trims as estimates, with Method B at your measured P (pixels = seconds × P):
- **no-dialogue clip (4 s):** remove the first **0.5 s (0.5 × P px)** and the last **1.0 s (P px)**, leaving 2.5 s (the prompt makes the action complete by second 3)
- **dialogue clip (5 s):** remove the first **0.3 s (0.3 × P px)** and the last **1.0 s (P px)**, leaving 3.7 s (the prompt makes the line end by second 4, so the cut-out lands right after it)
- never leave a clip shorter than 1.5 s (1.5 × P px) or longer than 4 s
- Arithmetic for the default 45 s drama (15 shots: 6 silent, 9 dialogue): 6 × 2.5 + 9 × 3.7 ≈ 48 s. A blind trim lands a few seconds over the target; that is accepted, because cutting deeper without hearing the audio risks cutting words. Never remove what might be a spoken word to hit the target.
- Record in the ledger that these trims are approximate, and say in the delivery that playback was not verified. If you cannot trim safely at all, save the project with its clips untrimmed and ask the user to take over the browser for the trim, then continue from the timeline you find.

**Close every gap:** after trimming all clips, click **Auto Align Clips** once more. Then click the ruler at 0:00 and play the whole timeline once. There must be NO black frames, NO empty space between clips and NO frozen holds. If you see one, cut it, delete it and Auto Align again. Check that the total runtime is close to the target length.

### 7d. Save and export
1. Name and save the project as `[Title] – Mini Drama`. Because the project was started with **New** (7a step 2), its first **Save** (top bar) opens the **Save project** dialog with a **Project name:** field: type the name there and click **Save**. Use **Save Project As** (the arrow next to Save) only if the arrow is visible and a name must change; it may be hidden at narrow widths. If plain **Save** saves without asking for a name, stop: the editor still held an earlier project (Section 9). Then open **Open** (≡ menu) and check the project is listed under its name. Record the project name in the ledger.
2. Click the orange **Export Video** button (top bar). If a **Progress 1/1** box opens instead (an earlier export is still running, with **Stop** and **Close**), click **Close**, never **Stop**, wait about 30 seconds, then click **Export Video** again. The export dialog has **File name** (prefilled with the project name; keep it), **Quality**, **Resolution** and **Format**. Check they read **High** / **FullHD** (1080×1920) / **mp4** (these were already the defaults in the live test) and fix any that differ, then click **Create** (there is no "Export" button).
3. The export goes into a server queue: the toast reads "Your movie creation is currently number N in the queue." Mark it `export queued` in the ledger and post a checkpoint. Exports took about 2 to 3 minutes each in the live test.
4. Open **My Videos** (top bar; a dialog inside the editor with Play, Download and Delete per row; never click **Delete**) and check every 30–60 s until the file is listed with a download link. Use Play or the download link to confirm it. If the export is still queued when the session must end, mark it `queued` in the ledger and report it as queued with its project name and how to resume (open **My Videos** later, or **Open** the project and export again only if the export shows failed). Re-export only after confirming a failure: click **Open** (≡ menu), open the project by name, and click **Export Video** again (High / FullHD / mp4 → **Create**).

## 8. FINAL DELIVERY (your last message)

Report the video's real status: **exported** (download link seen), **queued** (export in the queue), **saved project only**, **incomplete** (shots missing) or **blocked** (and why).

> **[Title]** — [status] · [verified shot count] shots · [duration] s, 1080×1920 · [Style] · [Theme].
> **Download:** [link from My Videos, if exported] (VideoExpress hosts files for up to 50 days)
> **Project:** saved as "[Title] – Mini Drama" in VideoExpress
> **Trim:** [verified by playback / approximate default trims, playback not verified]
> **Your character:** saved in Media Library → My AI Images, ready for your next drama
> [Only if something went wrong: one line, e.g. "S09 failed twice and was cut; the story still flows."]

Report only what you actually saw on screen: never write a download link, duration or shot count you did not see. If the export is still queued when you finish, say so, say it will appear in **My Videos**, and add the resume block (Section 2d) for anything unfinished.

## 9. IF SOMETHING GOES WRONG (fix it and keep going)

| Situation | What to do |
|---|---|
| A click or locator times out | Re-read the page. If the change already happened, move on. If not, try once more by visible text, by role or by coordinates. |
| Element not found | Scroll the dialog (mouse wheel over it), zoom out, or search the page for the visible label text. The "Create Video" button is often below the fold. |
| Checkbox toggled the wrong thing | Re-read the page; element references go stale after every change. Fix the checkbox and continue. |
| Slider won't take a value | Click the slider handle, then press Arrow Left/Right and read the shown value after each press. |
| Image looks wrong (see Section 5 step 13) | Regenerate once. Then keep the better one and move on. |
| Video failed or won't render | Regenerate that shot once. If it fails again, drop it and continue. |
| "Up to 5 AI videos in parallel" | Nothing was created. Wait for a running job to finish (60 s, then 2 min, then 4 min) and click Create Video once more. After four tries with no progress, mark the shot `blocked` in the ledger, post a checkpoint and move on to editing what has rendered. |
| No toast, a timeout, or unsure whether Create Video registered | Don't click again yet. Check **My AI Videos** for a new card with this shot number created during this production, and the ledger for a generation ID. Resubmit only if nothing was created. |
| Library not updating | Leave the My AI Videos folder and re-enter it. |
| Deleted the wrong piece, or a whole track vanished | Click **Undo** in the timeline toolbar right away, then redo the step. |
| Gaps between clips after trimming | Click the track's **Auto Align Clips** (`+|+`). |
| Delete key does nothing on a clip | Expected. Right-click the clip → **Delete**. |
| Photo not found in Images | Search `STAR` in **Search...**; check **My AI Images** and **Default**. Then ask once (Section 1 photo follow-up) and wait for "done". A second miss → invent the star (Section 4c) and add one line to the delivery. |
| Saved stylized image not in My AI Images | Check **Images** and **Default**, sorted **Newest**; use the newest stylized tile. |
| "Aspect ratio needs to be 16:9" (or 9:16) | You used **Use from Library**. Use the **Reference Photo** slot instead. |
| Stylize Character missing, or fails twice | Smart Edit route (Section 4e). |
| Cartoon doesn't look like the person | One retry at that step, then keep the best and continue (Section 4d). |
| The likeness can't be kept for a technical reason (the photo is eligible but the tools fail) | Bible-only character from a permitted text description (Section 4e, route D), one line in the delivery. |
| App or platform refuses the photo for consent, age, identity or another safety reason | Do not recreate that person's likeness from a description. Tell the user in one line: "If the photo is yours or shows a consenting adult, you can say so; if the service still declines, send another eligible photo or I'll use an original fictional adult character." Continue with what they choose. |
| "Please select a reference photo." | Fill **Reference Photo**, or untick **Use Consistent Character**. |
| Picker shows "Empty." | Click **Back**, wait 15 s, reopen the folder. |
| Different face every shot | Wrong slot or wrong anchor: check the slot thumbnails. The FIRST slot holds the main character. |
| Shot comes out in the wrong style (for example realistic in a 3D cartoon drama) | Image Type reset: set your style row's **Image Type** before ticking **Use Creative mode**, check the Image Prompt still starts with your STYLE TAG, then regenerate the image. |
| Plastic, waxy or toy look | Confirm the STYLE TAG and AVOID LINE are pasted in full; regenerate once. |
| Extra person appears, or wears a main character's outfit | Write "Exactly [one person / two people] in frame and no one else"; remove crowds from the set; regenerate once. |
| Voice changed between shots | Paste the VOICE line by copying it from your Bible; **Automatically enhance my video prompt** OFF; soften the delivery tag; regenerate that shot once. |
| Wrong character speaks | Put the speaker's Short Tag right before the quote; give the listener a silent action and "lips closed and does not speak"; make the speaker bigger and facing camera. |
| Music or singing appears | Check `No music.` is there and no song words are; tie bells to a visible source; regenerate once. |
| Captions or letters appear | Keep the single closing clause; make every tag, card and sign "plain"; regenerate once. |
| A spoken clip has a burned-in (often garbled) subtitle or caption, found in the 7a QC scrub | The video model drew it, even with "No subtitles. No on-screen text." in the prompt. Regenerate that shot once with the same tag and the dialogue kept word for word, adding right after the quoted line: `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.` Use the clean clip; if both show text, use the cleaner one and say so in one delivery line. Never place a clip with visible text without checking it first. |
| Close-up or medium close-up start image comes out full-body | The Image Prompt used the full Bible line (trousers, boots) or lacked the framing sentence. Swap in the UPPER-BODY Bible line, add `Framed from mid-chest up, legs and feet out of frame.` right after the character lines, check the anchor in the slot is chest-up, and click **Create Image** once more. |
| Start image is wide instead of tall | The ratio button was not set or reset. Click **Vertical 9:16**, check the STYLE TAG and composition say `vertical 9:16`, then click **Create Image** again. If the video was already created, regenerate that shot with the same tag. |
| **Warning** box after clicking **Vertical 9:16** ("Your video will be created in the original aspect ratio of your image...") | A start image of the other shape is still selected. Click **Close**, then make new images with **Create Image** and select one (✓) before **Create Video**. Never reuse a start image of the other shape. The other settings and the reference slots are kept; re-read them. |
| A prompt is refused or blocked for its wording | 3D cartoon: replace `3D Pixar-style` with `Premium 3D` in the STYLE TAG, STYLE TAG SHORT and STYLE NOUN for the rest of the drama, and continue. Other styles: remove any brand, studio or artist word the user's style brought in and describe the look in craft words. |
| The story asks for something Rule 9 or 10 forbids | Say so in one line, offer a clean alternative, and continue with it. |
| Login page or verification step | Update the ledger, then ask the user to take over the browser: "Please take over the browser, sign in to VideoExpress (and finish any verification), then hand control back and reply 'done'." A cloud browser has its own session, so they may need to sign in inside it even if they are signed in elsewhere. When control returns, re-read the page and continue exactly where you stopped. Never ask for passwords or codes in chat. |
| Terms of Service dialog (first use), or the Consistent Character **Disclaimer** (**I Agree**) | Never accept these yourself. Ask the user to take over the browser. Terms: "VideoExpress is showing its one-time Terms screen. Please take over the browser, read and accept it yourself, then hand control back and reply 'done'." Disclaimer: "VideoExpress is showing a one-time Consistent Character disclaimer. Please take over the browser, read it and click I Agree yourself, then hand control back and reply 'done'." Re-read the dialog after control returns, then continue. |
| Your assistant's platform or VideoExpress asks for a confirmation, security check or takeover | Respect it. Pause only that action, tell the user in one line what is needed, and resume from the latest checkpoint once it is done. Routine creative and production steps need no approval. Never accept legal terms, buy credits, upgrade, change billing or turn on public sharing for the user. |
| Credits run out mid-job (out of credits / upgrade / payment screen) | Don't buy anything and don't click it. Close the dialog with the top-right **X** and stop generating. Statuses: the drama is **submission-complete** when **Create Video** was accepted for every shot, **edit-ready** when every required clip has finished rendering, and **delivered** when its export and download link are available. Let pending renders finish and update the ledger. If the shots already rendered still tell the story, assemble, save and export them (Section 7) and say which shots are missing in one line; otherwise save what exists and report it as **incomplete**, e.g. "VideoExpress ran out of credits after S09. Top up in the open tab and reply 'done' and I'll finish it." If the user replies "done", reuse every clip of this production that already exists in My AI Videos (matched as in Section 7a step 4), generate only the shot numbers still missing, then assemble and export, and send one more delivery block. |
| The browser editor can't be operated (drag, cut or trim keeps failing) | Save the project under its 7d name (**Save**, which asks for the name on a new project), post the ordered clip list and trim plan, and ask the user to take over the browser for that editor step, then hand control back (Section 7b). Continue from the timeline you find. Never report a finished edit when only clips exist. |
| An export is still queued when the session must end | Mark it `queued` in the ledger, report it as queued with its project name, and tell the user it will appear in **My Videos**. Give the resume block. Re-export only after confirming the export failed. |
| Interrupted, context summarised, or resuming in a new chat | Read the latest checkpoint or resume block and the playbook section for the next step (reload the matching playbook part if needed). Reconcile the ledger against **My AI Videos**, **Open** (saved projects) and **My Videos**, then resume from the first genuinely unfinished action. Never regenerate a shot that is finished or still rendering just because its earlier conversation is gone. |
| **Export Video** opens a **Progress 1/1** box (Stop / Close) instead of the export dialog | An earlier export is still running. Click **Close**, never **Stop** (Stop kills that export), wait about 30 seconds, then click **Export Video** again. |
| **New** or **Open** not in the top bar | At narrower widths they are in the ≡ menu at the top right. Click only **New** or **Open** there. If the video-finished toast ("...successfully completed." with **Show me**) covers the menu, wait about 10 seconds for it to go or close it. |
| Plain **Save** saves without asking for a project name on what should be a new project | The editor still held an earlier project, and Save just overwrote it with this drama's clips. If the Save arrow is visible, use **Save Project As** with this drama's name now; otherwise click **New**, click **Vertical 9:16** and rebuild from 7a. Tell the user in one line which earlier project was changed. |
| Project canvas in the wrong format | Click **Vertical 9:16** above the preview before exporting, then play it once to check nothing is cut off. |
| "Browser-control session exited unexpectedly" | Start a NEW browser session (don't use a terminal or local process), open https://app.videoexpress.ai/, and resume at the next unfinished step. Finished clips are safe in My AI Videos. If it happens twice in ChatGPT, show the Full access NOTE from Section 1 and wait for "done". |
| "Process launcher failed" / "process security error" / "file read is failing" | In ChatGPT this almost always means **Full access** isn't selected for this chat. Show the user the Full access NOTE from Section 1, wait for "done", then start a new browser session and continue. Never try to fix it with code or a terminal. |
| Browser tab crashed or handle went stale | Open https://app.videoexpress.ai/ again (or switch to the existing tab). Finished clips are safe in My AI Videos, so resume at the next unfinished step. |
| Your browser tool will not start at all | Retry it once. In ChatGPT, show the Full access NOTE from Section 1 and wait for "done". If your environment offers a different browser tool (built-in browser, cloud browser, connected Chrome), use that. Do not try to fix it with code or a terminal. If no browser tool works even with Full access on, reply with one line: "My browser tool didn't start, which is an issue with this chat's environment, not VideoExpress. Restart the app and start a new chat with Full access on and a browser it can operate, and I'll go straight to production." Before stopping, give the user the script and all prompts so nothing is lost. |
| You feel the urge to audit, verify a model name, estimate cost or ask for creative approval | Don't. Go to the next production step. (Confirmations your platform or VideoExpress requires are different: follow the confirmation row above.) |

Your goal is a finished, saved and exported, fast-paced 9:16 mini drama in the user's chosen style with no dead air. Plans, audits and reports are not the goal.

END OF PLAYBOOK — Christmas Mini Dramas — v2.1.0 — Sections 0–9 complete.
