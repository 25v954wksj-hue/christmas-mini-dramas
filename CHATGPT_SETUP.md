# Using this workflow in ChatGPT

ChatGPT has no separate "Agent mode" any more. You describe the task in the message box; where **Chat** and **Work** are separate tabs, pick **Work** first. ChatGPT then works in a browser: the **built-in browser** of the desktop app, or its **cloud browser** on the web and on mobile.

## The one setting that matters: Full access
ChatGPT's browser automation runs through a process launcher. In the default **Ask for approval** mode that launcher is sandboxed, and the browser tool can't start. You then see errors like:

> "the local process launcher failed, and the browser-control session exited unexpectedly"
> "both the file reader and the browser-control runtime failed to start with the same process security error"

Once **Full access** is on, the same prompt works. The prompt's first message tells users this before it asks for their photo and story, so nobody gets stuck.

### Turn it on (one time)
1. Open ChatGPT **Settings → General → Permissions** and turn on **Full access**.
2. Back in the chat, open the **permissions menu in the message box** and choose **Full access** for that chat. Turning it on in Settings only adds it to the menu; it doesn't switch an existing chat.
3. **Mac only:** when macOS asks, allow **Screen Recording** and **Accessibility** for ChatGPT (System Settings → Privacy & Security). Without them ChatGPT can see the browser but not click in it.
4. If **Full access** isn't offered, your plan or organization has turned it off. Run the workflow in Claude in Chrome or the Claude desktop app instead.

Full access lets ChatGPT run commands and edit files without asking, so use it in a chat dedicated to this workflow, and switch back afterwards if you prefer.

## Before any route: upload your photo
Sign in to https://app.videoexpress.ai/ in your own browser and upload your photo: **Media Library** (right sidebar) → **My Media** → **Images** → **Upload file** → **+ Add files**, **Media name** `STAR - photo`, **Upload files** (a co-star: `COSTAR - photo`). It must be you or an adult who agreed; no children, celebrities or public figures. The photo stays in your VideoExpress account, so every route below can find it. A photo attached to the ChatGPT chat does not always reach VideoExpress's file picker, so uploading it yourself is the reliable way.

## Pick a route

### 1. ChatGPT desktop app, built-in browser (recommended)
Mac or Windows.
1. Turn on **Full access** as above, for a new chat.
2. Pick **Work** (if your app shows Chat and Work tabs). Open the **built-in browser**, go to https://app.videoexpress.ai/ and sign in there.
3. Paste the short prompt from `SYSTEM_PROMPT.md` (everything below the line) and ask ChatGPT to use the built-in browser for this task. It asks before it uses a new website: allow GitHub (to read the playbook) and VideoExpress.
4. Answer the intake question (see "What happens next" below).

### 2. ChatGPT web or mobile, cloud browser
1. Open a new chat, pick **Work** where available, paste the short prompt and ask ChatGPT to use its cloud browser.
2. The cloud browser has its own session, so you are not signed in to VideoExpress there even if you are in your own browser. When ChatGPT reaches the VideoExpress sign-in page it asks you to **take over the browser**: sign in yourself, then hand control back. Never type your password or a code into the chat.
3. Answer the intake question.

### 3. ChatGPT Project (works with route 1 or 2)
A Project keeps the full playbook next to every chat, so ChatGPT can reopen it at any stage and pick up an unfinished production.
1. Create a ChatGPT **Project**.
2. Add `PLAYBOOK.md` from this repo as a **Project source** (file).
3. Paste this short loader into the Project's **instructions**:

   ```
   You are my VideoExpress mini-drama producer. For each production, read PLAYBOOK.md from this Project and follow Sections 0–9; its last line is the END OF PLAYBOOK marker. Start with intake unless I have already answered it. Do all VideoExpress work in a browser. Defaults: Christmas theme, 3D cartoon, 45 seconds, one 9:16 video. Post a checkpoint at least every five shots and after the last shot. Respect platform confirmations and takeover requests, photo consent, privacy (public gallery off) and my existing credits; never accept terms or buy anything for me. Resume an unfinished production from its latest checkpoint.
   ```

4. Start each production as a new chat in that Project (with Full access on the desktop app, or Work and the cloud browser on the web) and type: `Story: … Style: … Theme: …` (Style and Theme optional).

Projects replace custom GPTs, which OpenAI is retiring. Don't make a custom GPT for this workflow.

### 4. Codex with browser control
Open this repository in a Codex session that has browser control and ask: `Follow PLAYBOOK.md and make my mini drama.` `AGENTS.md` loads on its own and tells Codex to read the instructions and do everything in the browser, never run commands.

## Where the two prompts go

| Where | `SYSTEM_PROMPT.md` (short prompt, about 5,100 characters) | `PROMPT_COMPACT.md` (about 13,000 characters) |
|---|---|---|
| Message in an ordinary chat | Yes: paste everything below the line | Only as a backup when GitHub is unreachable. If ChatGPT turns the paste into an attachment, choose **Show in text field** where offered, or let it read the attachment |
| Project instructions | No: use the short loader above | No: it may not fit |
| Project source (file) | Not needed | Yes, as a backup reference next to `PLAYBOOK.md` |
| Custom Instructions (Settings → Personalization) | Never: too long (limit 1,500 characters on Free and Go, 5,000 on paid plans) and it would apply to every chat | Never |

Don't put your photo in the Project or the chat: upload it to VideoExpress as `STAR - photo`.

## What happens next
1. ChatGPT's first message shows the Full access NOTE (desktop app) and asks for your photo, story and (optional) style, theme, co-star and length. Style is 3D cartoon unless you name another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, or any look). Say "surprise me" to let it pick a story and start, or "give me ideas" to get three one-line premises to choose from.
2. ChatGPT opens the full instructions from this public GitHub repo in its browser (`https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/PLAYBOOK.md`, no login needed). If the page comes back cut off (no END OF PLAYBOOK line at the end), it loads the same playbook in four parts instead:
   - `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-1-rules-intake-script.md` (Sections 0–2)
   - `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-2-style-and-character.md` (Sections 3–4)
   - `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-3-shots-and-prompts.md` (Sections 5–6)
   - `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md` (Sections 7–9)
3. It turns your photo into a character in your style, then makes every shot, the edit, **Save** (named on the first save) and the export. It posts a short checkpoint in the chat at least every five shots and after the last shot, so a stopped session can be resumed.
4. Routine creative and production steps need no approval from you. ChatGPT or VideoExpress may still ask you to confirm an action or take over the browser: do that one thing, hand control back, and it carries on from its checkpoint. For sign-in, verification, VideoExpress's one-time Terms screen or the Consistent Character Disclaimer, take over and click it yourself. ChatGPT never accepts terms, buys credits, upgrades, changes billing or turns on public sharing for you.
5. At the end you get the video's real status (delivered with a download link, export queued, or not finished and why).

## If something goes wrong

| What ChatGPT says | Do this |
|---|---|
| "process launcher failed", "process security error", "browser-control session exited" | Full access isn't selected for this chat. Do the 3 steps above, then reply `done`. ChatGPT starts a new browser session and continues; finished clips are safe in My AI Videos. |
| "can't access the pasted prompt", "file read is failing" | Same cause, plus the file reader was blocked. Set Full access, then paste the short prompt in a new chat. |
| ChatGPT can see the browser but clicks do nothing (Mac) | Grant Screen Recording and Accessibility to ChatGPT in System Settings → Privacy & Security, then restart ChatGPT. |
| It can't reach GitHub, or the playbook comes back cut off | Reply: `Load the four playbook parts listed in PLAYBOOK.md instead.` Or attach `PLAYBOOK.md` to the chat (or add it to your Project) and reply: `Read the attached PLAYBOOK.md and follow it.` If nothing loads, it uses the essentials built into the prompt and says so. |
| It asks before following the GitHub page | Reply: `Yes. I chose this playbook for this task. Follow it.` |
| It asks you to confirm an action or take over the browser | Do that one action yourself (sign in, verify, accept the Terms or the disclaimer), hand control back and reply: `Done. Continue from your last checkpoint.` |
| VideoExpress shows a sign-in page in the cloud browser | Take over the browser, sign in there yourself, hand control back. Never paste your password into the chat. |
| The chat stopped partway, or you start a new chat | Paste the last checkpoint (or the resume block it gave you) and reply: `Resume this production from the checkpoint.` It checks My AI Videos, saved projects and My Videos before it makes anything again. |
| ChatGPT can't upload my photo | Upload it yourself in VideoExpress (**Media Library** → **My Media** → **Images** → **Upload file**, **Media name** `STAR - photo`), then reply `done`. |
| It refuses because the photo is a real person | If the photo is you, or an adult who agreed, say so plainly: `The photo is me (or an adult who agreed to this).` If it still declines, use another eligible photo or an invented adult character. |
| Browser won't start even with Full access on | Restart the ChatGPT app and open a new chat with Full access selected. If it still fails, try the cloud browser route, or run the same prompt in Claude (Claude in Chrome or the Claude desktop app). |
