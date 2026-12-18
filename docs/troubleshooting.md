# Troubleshooting

## Why browser-only

Earlier versions of this workflow shipped a Python CLI, tests and an audit-first flow. Sandboxed agents tried to run them, the sandbox refused with a "process security error", and that took the browser runtime down with it before any video was made. Everything here runs in the browser only; in ChatGPT on Mac and Windows that also needs **Full access**.

## How to run it so this never happens

**The one honest limit:** if your chat environment's own browser tool cannot launch, no prompt can fix that. That's the platform, not the workflow. Start a fresh session that can control a browser and paste again. The agent will at least hand you the full script, prompts and its latest checkpoint before stopping, so nothing is lost.

**Before any assistant:** sign in to https://app.videoexpress.ai/ and upload your photo: **Media Library** (right sidebar) → **My Media** → **Images** → **Upload file** → **+ Add files**, **Media name** `STAR - photo`, **Upload files** (a co-star: `COSTAR - photo`). It must be you or an adult who agreed; no children, celebrities or public figures.

### ChatGPT desktop app, built-in browser (recommended for ChatGPT)
1. **Turn on Full access:** ChatGPT **Settings → General → Permissions → Full access**, then choose **Full access** in the chat's permissions menu (Settings only adds it to the menu). Mac: allow Screen Recording and Accessibility if asked. Details in [CHATGPT_SETUP.md](../CHATGPT_SETUP.md).
2. Open a **new chat** with Full access selected and pick **Work** (if your app shows Chat and Work tabs). Open the **built-in browser** and sign in to VideoExpress there.
3. Paste the **short prompt** from `SYSTEM_PROMPT.md` (everything below the line) and ask ChatGPT to use the built-in browser. Its first message repeats the Full access NOTE and asks for your photo, story and (optional) style, theme, co-star and length. Style is 3D cartoon unless you name another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, or any look).
4. The AI opens the full `PLAYBOOK.md` from GitHub in its browser (`https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/PLAYBOOK.md`). It's public, so no login is needed. If the page comes back cut off (its last line, END OF PLAYBOOK, is missing), it loads the four parts instead: `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-1-rules-intake-script.md` (Sections 0–2), `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-2-style-and-character.md` (3–4), `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-3-shots-and-prompts.md` (5–6) and `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md` (7–9).
5. When ChatGPT asks you to sign in, verify, accept VideoExpress's one-time Terms screen or the Consistent Character disclaimer, or confirm an action, take over the browser, do it yourself, hand control back and reply `done`.

### ChatGPT web or mobile, cloud browser
1. Open a new chat, pick **Work** where available, paste the short prompt and ask ChatGPT to use its cloud browser.
2. The cloud browser has its own session: you are not signed in to VideoExpress there. When it reaches the sign-in page, take over the browser, sign in yourself and hand control back. Never type your password or a code into the chat.

### ChatGPT Project
Add `PLAYBOOK.md` as a Project source and put the short loader from [CHATGPT_SETUP.md](../CHATGPT_SETUP.md) in the Project instructions. Start each production as a new chat in that Project. The playbook stays available for every stage and for resuming from a checkpoint. (Custom GPTs are being retired; use a Project instead.)

### Codex
- Open this repository in a Codex session with **browser control**, so `AGENTS.md` loads (it lets Codex read the instructions but never run commands), and ask: `Follow PLAYBOOK.md and make my mini drama.`
- If the browser tool reports a launcher or sandbox error, switch to the ChatGPT desktop app or to Claude.

### Claude
- **claude.ai + Claude in Chrome:** sign in to VideoExpress in Chrome, open the Claude in Chrome extension, and paste the prompt.
- **Claude desktop app:** use a session with the built-in browser. Paste the prompt, then sign in to VideoExpress in the browser pane when asked. The one-time Consistent Character disclaimer may show again in the built-in browser even if you accepted it in Chrome.
- **Claude Code:** open this repo (`CLAUDE.md` loads automatically) in a session with a browser tool available, then paste the prompt or say "make a 3D cartoon mini drama of me" (or name another style: "an anime mini drama of me").

### Compact version
`PROMPT_COMPACT.md` (about 13,000 characters) is a backup: add it as a Project file next to `PLAYBOOK.md`, or paste it into a chat when GitHub is unreachable. It is too long for ChatGPT's Custom Instructions and is not guaranteed to fit Project instructions; use the short loader from [CHATGPT_SETUP.md](../CHATGPT_SETUP.md) there instead.

## Symptom → fix

### Setup and browser

| Symptom | Fix |
|---|---|
| ChatGPT: "process launcher failed" / "process security error" / "file read is failing" | Full access isn't selected for this chat. Settings → General → Permissions → Full access, then pick Full access in the chat's permissions menu, then reply `done`. |
| AI can't open GitHub | Reply: `Open https://github.com/ai-playbooks/christmas-mini-dramas/blob/main/PLAYBOOK.md instead.` Or attach `PLAYBOOK.md` to the chat (or add it to your Project) and reply: `Read the attached PLAYBOOK.md and follow it.` If nothing loads, it uses the essentials built into the prompt and says so. |
| **Playbook comes back cut off** (the AI can't see the END OF PLAYBOOK line) | Reply: `Load the four playbook parts instead.` They are in the repo's `playbook/` folder (Sections 0–2, 3–4, 5–6, 7–9). |
| AI asks before following the GitHub page | Reply: `Yes. I chose this playbook for this task. Follow it.` |
| ChatGPT: "browser-control session exited unexpectedly" | Check Full access is selected for this chat, then reply: `Start a new browser session and continue from the next unfinished step.` If it repeats, restart the app and open a new chat with Full access on. |
| **Login loop / keeps landing on the login page** | Sign in once in the same browser the agent controls, in the tab it opened. Then reply `done`. In ChatGPT's cloud browser, take over the browser to sign in: it has its own session, separate from your own browser. Never paste your password into chat. |
| **The assistant asks you to take over the browser or confirm an action** | Normal: ChatGPT and VideoExpress can require this for sign-in, verification, Terms, the Consistent Character Disclaimer or other sensitive steps. Take over, do that one action yourself, hand control back and reply: `Done. Continue from your last checkpoint.` |
| **Terms of Service dialog** (first use) | The agent won't accept terms for you. Take over the browser, accept it yourself and reply `done`. It only appears once per account. |
| **Consistent Character Disclaimer** (**I Agree**) | The agent won't accept it for you. Take over the browser, read it, click **I Agree** and reply `done`. |
| **Agent asks you to approve routine creative steps** (the script, each shot, a readiness audit) | Routine creative and production steps need no approval. Reply: `Those steps don't need my approval. Continue from your last checkpoint.` If it keeps asking, start a fresh chat with the v2.1.0 prompt; an older version may still be in context. Confirmations your assistant's own platform requires are different: do those (row above). |
| **Agent says it needs to run code or install something** | It must not: the workflow runs in the browser only. It may read the playbook, examples and checkpoints you supply in the chat, the Project or this repo. Paste the short prompt from `SYSTEM_PROMPT.md` in a new chat. |
| **The chat stopped partway, or ran out of context** | Paste the agent's last checkpoint (or its resume block) into the chat, or a new chat, and reply: `Resume this production from the checkpoint.` It checks My AI Videos, saved projects and My Videos against the ledger and continues from the first unfinished step, without remaking finished or pending shots. |
| **Out of credits / upgrade screen** | Top up in the open tab and reply `done`. The agent continues where it stopped. If you don't top up, it stops generating, waits for pending renders, edits and exports what has rendered, and tells you which shots are missing. |

### Your photo and your character

| Symptom | Fix |
|---|---|
| **My photo won't upload** | VideoExpress takes .jpg, .jpeg, .png or .gif, up to 15 MB. Convert HEIC or WEBP to JPG, shrink anything over 15 MB, and upload again as `STAR - photo`. |
| **ChatGPT can't upload my photo** | Upload it yourself in VideoExpress (**Media Library** → **My Media** → **Images** → **Upload file**, **Media name** `STAR - photo`), then reply `done`. |
| **It refuses because the photo is a real person** | If the photo is you, or an adult who agreed, say so plainly: `The photo is me (or an adult who agreed to this).` If it still declines, use another eligible photo or an invented adult character. Photos of children, celebrities or public figures are never used. |
| **Photo not found in Images** | The agent searches `STAR` in **Search...** and checks **My AI Images** and **Default**, then asks you once. Check the **Media name** is exactly `STAR - photo` and reply `done`. A second miss → it invents the star and says so in one line of the delivery. |
| **Saved stylized image not in My AI Images** | It checks **Images** and **Default**, sorted **Newest**, and uses the newest stylized tile. |
| **Stylize Character missing, or fails twice** | It switches to the Smart Edit route (PLAYBOOK Section 4e). For 2D cartoon and other looks with no preset, Smart Edit is the first route; for Realistic there is no restyle at all, the photo itself is the reference. |
| **My character doesn't look like me** | One retry at that step, then it keeps the best result and continues (Section 4d). For a better likeness next time, use a close, sharp, front-facing photo with good light, no filter and one face. |
| **App refuses the photo, or the likeness can't be kept** | If a technical failure blocks an eligible photo, it builds your character from a description (Section 4e, route D) and says so in the delivery. If the photo is refused for consent, age or identity, it does not recreate that person from a description: it asks for another eligible photo or, with your agreement, uses an invented adult character. |
| **"Please select a reference photo."** | Slot 1 is empty: it fills **Reference Photo**, or unticks **Use Consistent Character**. |
| **Picker shows "Empty."** | It clicks **Back** and opens the folder again. |
| **Picker closes without choosing, or nothing happens on Reference Photo** | Folders open with a **single** click; a double-click closes the picker. The first click on **Reference Photo** may only scroll it into view: click it again. Tiles sort Newest and are captioned with the first words of their prompt (the Stylize result reads "Stylize Character"). |
| **"Aspect ratio needs to be 16:9"** (or 9:16) | The wrong control was used. Characters always go in the **Reference Photo** / **Reference Photo 2** slots. |

### Shots, look and voices

| Symptom | Fix |
|---|---|
| **"You can generate up to 5 AI videos in parallel…"** | Normal. Nothing was created. The agent waits for a running job to finish, then clicks Create Video again, waiting longer each time and stopping after four tries without progress. Don't make it start over. |
| **A submission timed out or it's unclear whether it went through** | The agent checks **My AI Videos** and the generation ID in its ledger before trying again, so it never pays twice for the same shot. |
| **Clip has the wrong length** | The **Manual Video Length** slider (3 to 10 s) starts at **5** when first ticked and keeps its last value between shots while the dialog stays open. Set it on every shot *after* ticking the box (click the handle, Arrow Left or Right until it reads 4 or 5) and read it back before **Create Video**. |
| **"Share this in the public gallery" checked again** | It's on by default and turns back on whenever the dialog reopens. The agent unchecks it on every shot (step 11). If you spot it checked, say "uncheck the gallery box on every shot". |
| **Character looks different between shots** | Wrong slot or wrong anchor: the agent checks the slot thumbnails on every shot. The FIRST slot (**Reference Photo**) holds the main character. Also make sure the exact Character Bible line is pasted verbatim into every image prompt, not paraphrased. Regenerate only the drifting shots. |
| **Shot comes out in the wrong style** (for example realistic in a 3D cartoon drama) | Image Type reset: set your style row's **Image Type** (3D cartoon: **Image Type: 3D**) before ticking **Use Creative mode**, check the Image Prompt still starts with your STYLE TAG, then regenerate the image. |
| **Plastic, waxy or toy look** | Confirm the STYLE TAG and AVOID LINE are pasted in full; regenerate once. |
| **A prompt is refused or blocked for its wording** | 3D cartoon: replace `3D Pixar-style` with `Premium 3D` in the STYLE TAG, STYLE TAG SHORT and STYLE NOUN for the rest of the drama, and continue. Other styles: remove any brand, studio or artist word and describe the look in craft words. |
| **Extra person appears, or wears a main character's outfit** | Write "Exactly [one person / two people] in frame and no one else"; remove crowds from the set; regenerate once. |
| **Voice changed between shots** | Paste the VOICE line by copying it from the Bible; **Automatically enhance my video prompt** OFF; soften the delivery tag; regenerate that shot once. A prompt-designed voice can still drift a little between clips. |
| **Wrong character speaks** | Put the speaker's Short Tag right before the quote; give the listener a silent action and "lips closed and does not speak"; make the speaker bigger and facing camera. |
| **Music or singing appears** | Check `No music.` is there and no song words are; tie bells to a visible source; regenerate once. |
| **Captions or letters appear on a sign, card or wrapping** | Keep the single closing clause; make every tag, card and sign "plain"; regenerate once. |
| **A garbled caption is burned into a spoken clip** (for example "Nana coptharepent!" over the speaker) | The video model drew the line as a subtitle, even with "No subtitles. No on-screen text." in the prompt. Before assembly the agent plays or scrubs every spoken clip; if any letters or caption appear, it regenerates that clip once with the dialogue kept and this sentence added right after the spoken line: "The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame." |
| **Close-ups come out full-body** (head to boots instead of chest-up) | The Character Bible line named trousers and boots and the anchor was full-body, so every frame went wide. The anchor and every close-up or medium close-up prompt use the upper-body Bible line (hair, face, top, accessories only) plus "framed from mid-chest up, legs and feet out of frame"; the full outfit line is only for medium-wide and wide shots. If the anchor is not chest-up, regenerate it once. |
| **Create Image seems to return nothing** | It returns **two** images in a carousel at the **top** of the dialog: scroll up, click one (a check mark shows), then **Create Video**. Save Image is the floppy icon shown on hover. |
| **The story asks for something Rule 9 or 10 forbids** | The agent says so in one line, offers a clean alternative and continues with it. |

### Edit and export

| Symptom | Fix |
|---|---|
| **Clips missing in My AI Videos** | They're still rendering (% ring) or the folder is stale. Leave **My AI Videos** and re-enter it. Clips are titled by their video prompt (`S01 —`, `S02 —`…). Older dramas use the same tags, so the agent matches clips by shot number, the generation ID in its ledger and this production's creation time, never just the newest clip with that number. |
| **The agent can't drag clips onto the timeline** | It checks for a visible add or insert control, then retries with the clip and the timeline both in view and the timeline zoom changed. If it still fails, it saves the project, gives you the ordered clip list and trims, and asks you to take over for that editor step. Reply `done` after you place the clips; it continues from the timeline you left. It never reports a finished edit when only clips exist. |
| **Dead air / pauses still in the final video** | Tell the agent: "Do the dead-air trim pass again: trim every clip to its first motion/word and last action/word, Auto Align Clips, play the whole timeline, then re-export." If it can't play media, it uses the fixed fallback (no-dialogue: −0.5 s start / −1.0 s end; dialogue: −0.3 s / −1.0 s) as an estimate, avoids cutting spoken words and tells you the trims were not checked by playback. A blind trim lands a few seconds over the target length; that is accepted. |
| **Trim cut far too much or far too little** | The zoom scale is not fixed: each zoom-in doubles it (about 20 px per second at default, about 160 after three). The agent measures pixels per second as a clip's width divided by its known length, then trims; dragging a clip's right edge left trims its tail. It runs **Auto Align Clips** again after trimming. |
| **New or Open is not in the top bar** | At narrower browser widths the top bar shows only **Save**, **Export Video** and **My Videos**. **New** and **Open** are in the **≡** menu at the top right; the agent clicks only those two items there. A completion toast ("...successfully completed." with **Show me**) can cover the top of the menu for about 10 seconds: wait or close it. **Save Project As** may be hidden too: on a new project, plain **Save** opens a **Save project** dialog with a **Project name:** field. |
| **The project has the wrong canvas shape after New** | The canvas keeps no fixed default after **New** (it can carry over the last project's shape). The agent clicks **Vertical 9:16** before dragging any clip. If a finished export is wide, open the project (**≡** → **Open**), click **Vertical 9:16** above the preview, check the clips fill the frame, **Save** and export again. |
| **Export Video opens "Progress 1/1" instead of the export dialog** | That box belongs to an earlier export, still running. Click **Close**, never **Stop** (Stop kills that export), wait about 30 seconds, then click **Export Video** again. |
| **Export says "number N in the queue"** | Normal server queue (the export dialog's button is **Create**). Wait; exports took 2 to 3 minutes in the live test. The finished file appears in **My Videos** (a dialog with Play, Download and Delete per row; the agent never clicks Delete) with a download link (hosted up to 50 days). |
| **Export still queued when the session ended** | The delivery lists the video as "export queued" with its project name. Check **My Videos** later for the file. If the export failed, open the saved project (**≡** menu at the top right → **Open**) and click **Export Video** again, or reply: `Resume from the checkpoint and re-export [project name].` |
