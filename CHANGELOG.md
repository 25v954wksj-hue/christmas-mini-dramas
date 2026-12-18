# Changelog

## 2.1.0 (2026-12-18): ChatGPT compatibility and live-test corrections

A review of the package against today's ChatGPT, applied, plus the corrections from a small full run in the live app. The Full access note and its process-error recovery steps are unchanged, the 3D cartoon style tags still say "3D Pixar-style", and shot tags stay `S07 —`.

- **ChatGPT routes updated.** Recommended: the ChatGPT desktop app (Mac or Windows) with **Work** and its **built-in browser**. Also: ChatGPT web or mobile with the **cloud browser** (sign in to VideoExpress inside it by taking over the browser), a ChatGPT **Project** with `PLAYBOOK.md` as a source and a short loader as the Project instructions, and **Codex with browser control**. Removed: "Agent mode" (no longer a separate mode), ChatGPT Atlas (retired) and the custom GPT setup (custom GPTs are retiring).
- **Where the prompts go:** a placement table in `CHATGPT_SETUP.md`. The short prompt goes in a chat message; neither prompt goes in Custom Instructions (1,500 characters on Free and Go, 5,000 on paid plans); `PROMPT_COMPACT.md` is a backup file or paste, not Project instructions.
- **Playbook in four parts.** `PLAYBOOK.md` stays complete and now ends with an END OF PLAYBOOK marker line. The same text is published as four part files in `playbook/` (Sections 0–2, 3–4, 5–6, 7–9); if the full page comes back cut off, the agent loads the parts, and it may reload one part at the stage it needs.
- **Reading supplied copies is allowed:** the playbook, examples and checkpoints pasted or attached in the chat, stored in the Project or present in the repository. Still no shell commands, scripts, installs or tests, and no reading of unrelated personal files.
- **Production checkpoint and resume** (PLAYBOOK Section 2d): a progress ledger with the production title and start date, posted in the chat at least every five shots and after the last shot, plus a resume block. Clips are matched by shot number, the generation ID in the ledger and this production's creation time, never only because they are the newest with that shot number.
- **Confirmations:** routine creative and production steps need no approval, but the agent respects any confirmation, security or takeover request from its own platform or from VideoExpress, pauses only for that action and resumes from its checkpoint. For sign-in, verification, Terms or the Consistent Character Disclaimer the user takes over the browser. The agent never asks for passwords or codes in chat and never accepts legal terms, buys credits, upgrades, changes billing or enables public sharing. The "No audits or approvals" replies are gone from the troubleshooting tables.
- **Intake:** "surprise me" picks one premise and starts; "give me ideas" offers three one-line premises and waits.
- **Statuses and delivery:** the video is submission-complete, edit-ready or delivered; the delivery reports its real status (exported, queued, saved project only, incomplete or blocked).
- **Retries:** stop after four tries without progress; check My AI Videos before resubmitting an unclear submission; an export still queued at the end of a session is reported as queued with resume steps.
- **Editor fallback:** if clips can't be dragged onto the timeline, the agent saves the project, gives the ordered clip list and asks the user to take over that step.
- **Blind trim corrected:** without playback the fallback trims are no-dialogue −0.5 s / −1.0 s and dialogue −0.3 s / −1.0 s (leaving 2.5 s and 3.7 s), so a default 45 s drama (6 silent, 9 dialogue shots) lands at about 48 s. That small overrun is accepted rather than risk cutting words, and the trims are reported as estimates.
- **Photo refusals (Route D):** a person's likeness is never recreated from a description when the refusal is about consent, age or identity. The troubleshooting reply for a real-person refusal now just states the facts.
- **New troubleshooting rows:** browser takeover, checkpoint and resume, cut-off playbook, editor drag failure, queued export at session end, unclear submissions.
- **Prompt sizes:** `SYSTEM_PROMPT.md` below the line is about 5,100 characters; `PROMPT_COMPACT.md` is about 13,000 characters (no longer meant for instruction fields).
- `CHATGPT_SETUP.md`, README, troubleshooting, `AGENTS.md`, `CLAUDE.md`, `GITHUB_UPLOAD.md`, both prompts, the community page, the playbook, the skill and the examples updated to match.

### Corrected from the live test

- **Menu ≡:** at narrower browser widths the top bar shows only **Save**, **Export Video** and **My Videos**; **New** and **Open** are in the **≡** menu at the top right, and the agent clicks only those two items there. A completion toast ("...successfully completed." with **Show me**) can cover the menu for about 10 seconds: wait or close it.
- **Saving:** on a new project the first plain **Save** opens a **Save project** dialog with a **Project name:** field, so it names the project. **Save Project As** (under the Save arrow, possibly hidden) is used only if the arrow is visible and a name must change.
- **Canvas after New** keeps no fixed default: **Vertical 9:16** is always clicked before any clip is dragged.
- **Export dialog:** File name, Quality, Resolution, Format (defaults already High / FullHD / mp4, still checked); the button is **Create**, and the toast reads "Your movie creation is currently number N in the queue." If **Export Video** opens a **Progress 1/1** box for an earlier export, the agent clicks **Close**, never **Stop**, waits about 30 seconds and tries again. Queued exports survive **New**; **My Videos** is a dialog with Play, Download and Delete, and Delete is never clicked.
- **Hosting:** files are hosted for up to **50 days** (was "40 days").
- **Manual Video Length slider:** 3 to 10 s, starts at **5** (not 10) and keeps its value between shots; it is set and read back on every shot. "Automatically enhance my video prompt" is checked to be unticked rather than unticked. The app does not shorten the Image Prompt after Create Image.
- **Picker:** single-click a folder (a double-click closes the picker); the first click on Reference Photo may only scroll it into view; "Empty." → Back. Tiles sort Newest and are captioned by their prompt's first words (the Stylize result "Stylize Character"). Use from Library and Multi-Shot are left alone.
- **Create Image returns two images** in a carousel at the top of the dialog; one is clicked (check mark) before Create Video. Save Image is the floppy icon on hover; the first toast may show an empty category, the image is in **My AI Images**.
- **Timings:** start images 30 to 55 s; four 4 to 5 s videos rendered in parallel in about 8 to 9 minutes; exports 2 to 3 minutes. Finished clips are titled with the start of the video prompt, so the shot tag is the title.
- **Timeline:** the first clip snaps to 00:00 and later ones land where dropped, so Auto Align Clips always runs. Zoom doubles per step (about 20 px per second at default, about 160 after three); pixels per second are measured as a clip's width divided by its known length (the fixed "40 px/s" is gone). Dragging a clip's right edge left trims its tail; Auto Align Clips runs again after trimming; the trim carried into the export.
- **Close-ups came out full-body:** the anchor and every close-up or medium close-up prompt now use an upper-body Bible line (hair, face, top, accessories) plus "framed from mid-chest up, legs and feet out of frame"; the full outfit line is only for medium-wide and wide shots; the anchor is regenerated once if it is not chest-up.
- **Burned-in garbled caption:** a QC step before assembly scrubs every spoken clip and regenerates a captioned clip once with "The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame." New troubleshooting rows for this, full-body close-ups, the Progress box, New/Open in the ≡ menu, the canvas after New and the zoom scale.
- **Consistency:** the character matched across the test shots, and the 3D look held.

### Live verification (2026-12-18)

The app steps were checked in a small full run in the live app on 2026-12-18 (a 3D cartoon test, two shots, in 9:16 and 16:9, from character anchor to saved projects and exports). Not yet verified live: a full-length 45-second drama, the Realistic and other non-3D styles, a co-star in the second reference slot, and a real uploaded photo (the test used an AI-generated portrait).

## 2.0.0 (2026-12-18): first release as christmas-mini-dramas

- **New repo and name:** product **Christmas Mini Dramas**, agent persona **Christmas Mini Drama Producer**, repo `ai-playbooks/christmas-mini-dramas`, skill `skills/christmas-mini-dramas/`. The history it inherits is listed below.
- **Style is a user input.** The intake asks for an optional **Style**: **3D cartoon** unless the user names another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, or any look such as claymation or line art). One style for the whole drama. PLAYBOOK Section 3 has one row per style: **Stylize Character** preset, **Image Type**, STYLE NOUN, STYLE TAG, STYLE TAG SHORT, STYLE AVOID (plus a COMMON AVOID), the VOICE closing clause and the MOUTH CLAUSE. Rows: 3D cartoon (default), Realistic, Anime, Comic book, Watercolor, Line art, 2D cartoon and Any other look.
- **Use Creative mode is ON for every style**, set after the style's **Image Type** (ticking Creative mode greys out the dropdown).
- **Your photo → a character in your style.** The user uploads one photo to the VideoExpress Media Library as `STAR - photo` (co-star: `COSTAR - photo`). The agent runs **Stylize Character** with the style's preset (**Style: 3D Pixar** by default; Anime, Comic Book, Watercolor, Line Art), or **Smart Edit** for 2D cartoon and other looks; **Realistic** skips the restyle and uses the photo itself as the reference. It then builds a chest-up **character anchor** in *Create Video From Prompt*, with a likeness check (one retry) and fallbacks: Smart Edit → raw photo in **Reference Photo** → Bible-only character.
- **Consent rule (Rule 9):** only the user or an adult who agreed; no photos of children, celebrities or public figures; an affectionate portrayal in the chosen style; every other character invented. New Rule 10: family-friendly.
- **3D cartoon look texts:** a feature-film STYLE TAG ("3D Pixar-style animated feature-film look…"), a STYLE TAG SHORT for video prompts and an AVOID LINE against plastic, photoreal, anime and video-game looks. If a prompt is refused for its wording, `3D Pixar-style` becomes `Premium 3D` (other styles: brand, studio or artist words are replaced by craft words).
- **Reference slots for characters:** each character's anchor goes into **Reference Photo** / **Reference Photo 2**, with "Reference image 1 is NAME…" in the image prompt.
- **Voices designed in the prompt:** a fixed VOICE line per speaking character, pasted verbatim into every video prompt; the line comes "after one quick breath"; an allowed and a banned list of delivery tags. No cloning, no uploads, no music. Realistic swaps the closing clause to natural film acting.
- **Christmas is the default theme**, as a theme kit (story, wardrobe, sets, props, light, palette, sound, THEME TAG, THEME CUE), with rules for swapping in any other theme or "no theme". Twelve Christmas premises for "surprise me".
- **Story structure with heart:** hook, want, escalation, low point, twist at S(round(N × 0.7)), a silent heart beat, payoff and comic button.
- **Length is 30–90 s** (default 45 s), so every drama has room for the full beat structure.
- **Intake:** one question for photo, story, style (optional, default 3D cartoon), theme (optional, default Christmas), co-star and length.
- **Project name:** saved as "[Title] – Mini Drama".
- **Prompt sizes:** `SYSTEM_PROMPT.md` below the line is about 3,700 characters; `PROMPT_COMPACT.md` is under 8,000 characters.
- New examples: `examples/christmas-the-wrong-gift.md` (3D cartoon, 45 s) and `examples/christmas-snowed-in.md` (Anime, 30 s, two photos). New skill reference `cartoon-look-and-voice.md` with the full per-style tables.

### Live verification

v2.0.0 was written from the VideoExpress 3.5 screen maps and sibling workflows. See the 2.1.0 entry above for what the live run of 2026-12-18 checked and what is still to confirm.

## Inherited history (realistic-mini-dramas)

### 1.1.1 (2026-10-23): Full access note first

- **Root cause confirmed:** on Mac and Windows, ChatGPT's browser automation can't start unless the chat is in **Full access** mode (Settings → General → Permissions, then selected in the chat). The earlier "process launcher failed" errors were this, not VideoExpress and not the long paste.
- The prompt's **first message now shows a Full access NOTE** with a 3-step guide (plus Mac Screen Recording/Accessibility) before asking for the topic. Claude and other assistants skip the note.
- Browser/process errors during a run now trigger the same note and a "reply done" wait, then a new browser session.
- `CHATGPT_SETUP.md`, README, troubleshooting, PROMPT_COMPACT and the community page updated to match.

### 1.1.0 (2026-10-23): load the playbook from GitHub

- **`SYSTEM_PROMPT.md` is now a short prompt (about 2,500 characters)** that tells the AI to open the full instructions from GitHub in its browser: `https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/PLAYBOOK.md`, falling back to the github.com page. It's public, so no login is needed. Short enough that ChatGPT keeps it as text instead of turning it into a file.
- **New `PLAYBOOK.md`:** the full instruction set, moved here from the old long SYSTEM_PROMPT. Updating it on GitHub updates every user at once.
- The prompt says which browser to use: the connected external browser if there is one, otherwise the built-in browser, both for reading GitHub and for working in VideoExpress.
- Built-in fallback essentials, so the AI can still produce if GitHub won't load.
- README, CHATGPT_SETUP, AGENTS/CLAUDE.md, the skill, the examples and the community page now point to PLAYBOOK.md.

### 1.0.1 (2026-10-23): ChatGPT paste fix

- **CHATGPT_SETUP.md:** ChatGPT turns long pastes into a file and then fails to open it ("file read is failing", "process launcher failed"). The instructions now go in Project or custom GPT Instructions, and you send a short first message.
- Both prompts now forbid opening "pasted text" attachments or starting local processes, and say how to recover when the browser-control session exits.
- README and troubleshooting point ChatGPT users to the new setup.

### 1.0.0 (2026-10-23): zero-preflight browser workflow

A rewrite that makes the workflow run out of the box in ChatGPT and Claude through browser automation alone.

#### Removed
- The Python CLI (`mini-drama`, `src/mini_drama/`), unit tests (`tests/`) and JSON schemas (`schemas/`). In sandboxed agents like Codex, running these tripped the "process security error" that also took down the browser runtime.
- The capability audit, model-name verification, readiness report, approval gates (A/B/C/E), state machine and operation-count limits.
- Instructions to read other repo files before starting.
- Old example packs (`returned-key`, `farmer-zombie`, `-v2`, `-v3-3d`) and the observation docs (`browser-regression`, `capabilities`, `evidence-ledger`, `run-report`). They remain in git history.

#### Added / changed
- **Self-contained prompt** (`SYSTEM_PROMPT.md`): paste it as text and it carries everything. Browser only: no code, no terminal, no file reading.
- **Compact prompt** (`PROMPT_COMPACT.md`) for platforms with instruction-length limits.
- **One intake question:** topic, style (Realistic / 3D / 2D / other), an optional reference video and an optional length (default 45 s).
- **Style routing:** Realistic → Image Type *Photorealistic (Cinematic)* with Creative mode **off**. 3D / 2D / other → matching Image Type with Creative mode **on**.
- **Consistent characters through VideoExpress** (+ Consistent Character, then Use Consistent Character on each shot), with a verbatim Character Bible as fallback.
- **Fast-paced generation:** clips are generated at 4 s (action) or 5 s (dialogue). Prompts start motion on frame 1 and end on the action. Lines are 8 words or fewer, with one speaker per shot. S01 is the hook.
- **Mandatory dead-air trim pass** in the VideoExpress timeline before export (2.5–3.5 s per clip, no gaps), with a fixed fallback trim when the agent can't play media.
- **9:16 vertical** is the default everywhere, exported at FullHD 1080×1920 mp4.
- **Never-stop error table:** retry another way, switch browser tool, and ask the user only for login, terms or credits.
- `AGENTS.md` (Codex) and `CLAUDE.md` (Claude Code) say run nothing and use the browser.
- New examples, `docs/troubleshooting.md`, an updated `docs/community-entry.md` and `GITHUB_UPLOAD.md`.

### 0.3.0 (2026-10-23)
- Browser-startup recovery branch, and live-default model policy (a hidden model name no longer blocked).
- Still required an audit phase, approval gates and operation limits, and pointed agents at the local CLI.

### 0.2.0 (2026-10-23)
- Live-tested per-shot recipe (three "Hold the Line" pilots), 5-parallel queue cap documented, thumbnail added.

### 0.1.0
- Initial candidate: four-shot dialogue pilot ("The Returned Key"), dry-run CLI only.
