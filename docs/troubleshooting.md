# Troubleshooting

## Why browser-only

Earlier versions of this workflow shipped a Python CLI, tests and an audit-first flow. Sandboxed agents tried to run them, the sandbox refused with a "process security error", and that took the browser runtime down with it before any video was made. Everything here runs in the browser only; in ChatGPT on Mac and Windows that also needs **Full access**.

## How to run it so this never happens

**The one honest limit:** if your chat environment's own browser tool cannot launch, no prompt can fix that. That's the platform, not the workflow. Start a fresh session with browser or agent mode enabled and paste again. The agent will at least hand you the full script and prompts before stopping, so nothing is lost.

**Before any assistant:** sign in to https://app.videoexpress.ai/ and upload your photo: **Media Library** (right sidebar) → **My Media** → **Images** → **Upload file** → **+ Add files**, **Media name** `STAR - photo`, **Upload files** (a co-star: `COSTAR - photo`). It must be you or an adult who agreed; no children, celebrities or public figures.

### ChatGPT (recommended setup)
1. **Turn on Full access:** ChatGPT **Settings → General → Permissions → Full access**, then choose **Full access** in the chat's permissions menu (Settings only adds it to the menu). Mac: allow Screen Recording and Accessibility if asked. Details in [CHATGPT_SETUP.md](../CHATGPT_SETUP.md).
2. Open a **new chat** with Full access selected and Agent/browser mode available.
3. Paste the **short prompt** from `SYSTEM_PROMPT.md` (everything below the line, about 3,700 characters). Its first message repeats the Full access NOTE and asks for your photo, story and (optional) style, theme, co-star and length. Style is 3D cartoon unless you name another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, or any look).
4. The AI opens the full `PLAYBOOK.md` from GitHub in its browser (`https://raw.githubusercontent.com/ai-playbooks/3d-cartoon-mini-dramas/main/PLAYBOOK.md`). It's public, so no login is needed.
5. Sign in to VideoExpress, or accept its one-time Terms screen or Consistent Character disclaimer, when asked, then reply `done`.

### ChatGPT Atlas / a connected Chrome browser
1. Sign in to https://app.videoexpress.ai/ in that browser **first**.
2. Turn on agent mode in that browser and paste the short prompt from `SYSTEM_PROMPT.md` (everything below the line).
3. The agent uses your existing session, so no login step is needed.

### Codex
- **Not recommended for this task.** It's a browser job, and Codex runs work in a sandbox where processes may be blocked.
- If you use it anyway: open this repository so `AGENTS.md` loads (it tells Codex not to run anything), and make sure browser or computer control is enabled for the session. If the browser tool reports a launcher or sandbox error, switch to ChatGPT with agent mode or to Claude.

### Claude
- **claude.ai + Claude in Chrome:** sign in to VideoExpress in Chrome, open the Claude in Chrome extension, and paste the prompt.
- **Claude desktop app:** use a session with the built-in browser. Paste the prompt, then sign in to VideoExpress in the browser pane when asked. The one-time Consistent Character disclaimer may show again in the built-in browser even if you accepted it in Chrome.
- **Claude Code:** open this repo (`CLAUDE.md` loads automatically) in a session with a browser tool available, then paste the prompt or say "make a 3D cartoon mini drama of me" (or name another style: "an anime mini drama of me").

### Compact version
If your platform limits instruction length, for example a custom GPT's instructions field, use `PROMPT_COMPACT.md` (under 8,000 characters) instead of the short prompt.

## Symptom → fix

### Setup and browser

| Symptom | Fix |
|---|---|
| ChatGPT: "process launcher failed" / "process security error" / "file read is failing" | Full access isn't selected for this chat. Settings → General → Permissions → Full access, then pick Full access in the chat's permissions menu, then reply `done`. |
| AI can't open GitHub | It falls back to the essentials built into the prompt. Or reply: `Open https://github.com/ai-playbooks/3d-cartoon-mini-dramas/blob/main/PLAYBOOK.md instead.` |
| AI asks before following the GitHub page | Reply: `Yes. That's my playbook, follow it.` |
| ChatGPT: "browser-control session exited unexpectedly" | Check Full access is selected for this chat, then reply: `Start a new browser session and continue from the next unfinished step.` If it repeats, restart the app and open a new chat with Full access on. |
| **Login loop / keeps landing on the login page** | Sign in once in the same browser the agent controls, in the tab it opened. Then reply `done`. In ChatGPT agent mode, take over the agent's browser to sign in. Never paste your password into chat. |
| **Terms of Service dialog** (first use) | The agent won't accept terms for you. Accept it in the open tab and reply `done`. It only appears once per account. |
| **Consistent Character Disclaimer** (**I Agree**) | The agent won't accept it for you. Read it, click **I Agree** in the open tab and reply `done`. |
| **Agent starts "auditing" or asks for approval** | Reply: "No audits or approvals. Follow Section 0 and continue production." Then start a fresh chat and paste the v2.0.0 prompt again; an older version may still be in context. |
| **Agent says it needs to read a file or run code** | It's using an old version or the file is attached. Paste the short prompt from `SYSTEM_PROMPT.md` in a new chat. It loads the playbook from GitHub in the browser. |
| **Out of credits / upgrade screen** | Top up in the open tab and reply `done`. The agent continues where it stopped. |

### Your photo and your character

| Symptom | Fix |
|---|---|
| **My photo won't upload** | VideoExpress takes .jpg, .jpeg, .png or .gif, up to 15 MB. Convert HEIC or WEBP to JPG, shrink anything over 15 MB, and upload again as `STAR - photo`. |
| **ChatGPT can't upload my photo** | Upload it yourself in VideoExpress (**Media Library** → **My Media** → **Images** → **Upload file**, **Media name** `STAR - photo`), then reply `done`. |
| **It refuses because the photo is a real person** | Reply: `It's me (or an adult who agreed). Follow the playbook.` Photos of children, celebrities or public figures are never used. |
| **Photo not found in Images** | The agent searches `STAR` in **Search...** and checks **My AI Images** and **Default**, then asks you once. Check the **Media name** is exactly `STAR - photo` and reply `done`. A second miss → it invents the star and says so in one line of the delivery. |
| **Saved stylized image not in My AI Images** | It checks **Images** and **Default**, sorted **Newest**, and uses the newest stylized tile. |
| **Stylize Character missing, or fails twice** | It switches to the Smart Edit route (PLAYBOOK Section 4e). For 2D cartoon and other looks with no preset, Smart Edit is the first route; for Realistic there is no restyle at all, the photo itself is the reference. |
| **My character doesn't look like me** | One retry at that step, then it keeps the best result and continues (Section 4d). For a better likeness next time, use a close, sharp, front-facing photo with good light, no filter and one face. |
| **App refuses the photo, or the likeness can't be kept** | It builds your character from a description of the photo (Section 4e, route D) and says so in one line of the delivery. |
| **"Please select a reference photo."** | Slot 1 is empty: it fills **Reference Photo**, or unticks **Use Consistent Character**. |
| **Picker shows "Empty."** | It clicks **Back**, waits 15 s and reopens the folder. |
| **"Aspect ratio needs to be 16:9"** (or 9:16) | The wrong control was used. Characters always go in the **Reference Photo** / **Reference Photo 2** slots. |

### Shots, look and voices

| Symptom | Fix |
|---|---|
| **"You can generate up to 5 AI videos in parallel…"** | Normal. Nothing was created. The agent waits 60 s and clicks Create Video again. Don't make it start over. |
| **Duration slider stuck at 10** | Ticking "Manual Video Length, sec" resets the slider to 10. Set the slider *after* ticking the box: click the handle, press Arrow Left until it reads 4 or 5, then re-read it. |
| **"Share this in the public gallery" checked again** | It's on by default and turns back on whenever the dialog reopens. The agent unchecks it on every shot (step 11). If you spot it checked, say "uncheck the gallery box on every shot". |
| **Character looks different between shots** | Wrong slot or wrong anchor: the agent checks the slot thumbnails on every shot. The FIRST slot (**Reference Photo**) holds the main character. Also make sure the exact Character Bible line is pasted verbatim into every image prompt, not paraphrased. Regenerate only the drifting shots. |
| **Shot comes out in the wrong style** (for example realistic in a 3D cartoon drama) | Image Type reset: set your style row's **Image Type** (3D cartoon: **Image Type: 3D**) before ticking **Use Creative mode**, check the Image Prompt still starts with your STYLE TAG, then regenerate the image. |
| **Plastic, waxy or toy look** | Confirm the STYLE TAG and AVOID LINE are pasted in full; regenerate once. |
| **A prompt is refused or blocked for its wording** | 3D cartoon: replace `3D Pixar-style` with `Premium 3D` in the STYLE TAG, STYLE TAG SHORT and STYLE NOUN for the rest of the drama, and continue. Other styles: remove any brand, studio or artist word and describe the look in craft words. |
| **Extra person appears, or wears a main character's outfit** | Write "Exactly [one person / two people] in frame and no one else"; remove crowds from the set; regenerate once. |
| **Voice changed between shots** | Paste the VOICE line by copying it from the Bible; **Automatically enhance my video prompt** OFF; soften the delivery tag; regenerate that shot once. A prompt-designed voice can still drift a little between clips. |
| **Wrong character speaks** | Put the speaker's Short Tag right before the quote; give the listener a silent action and "lips closed and does not speak"; make the speaker bigger and facing camera. |
| **Music or singing appears** | Check `No music.` is there and no song words are; tie bells to a visible source; regenerate once. |
| **Captions or letters appear** | Keep the single closing clause; make every tag, card and sign "plain"; regenerate once. |
| **The story asks for something Rule 9 or 10 forbids** | The agent says so in one line, offers a clean alternative and continues with it. |

### Edit and export

| Symptom | Fix |
|---|---|
| **Clips missing in My AI Videos** | They're still rendering (% ring) or the folder is stale. Leave **My AI Videos** and re-enter it. Clips are titled by their video prompt (`S01 —`, `S02 —`…). |
| **Dead air / pauses still in the final video** | Tell the agent: "Do the dead-air trim pass again: trim every clip to its first motion/word and last action/word, Auto Align Clips, play the whole timeline, then re-export." If it can't play media, it uses the fixed fallback (no-dialogue: −0.5 s start / −1.0 s end; dialogue: −0.3 s / −0.6 s). |
| **Export says "number N in the queue"** | Normal server queue. Wait. The finished file appears in **My Videos** with a download link (hosted 40 days). |
