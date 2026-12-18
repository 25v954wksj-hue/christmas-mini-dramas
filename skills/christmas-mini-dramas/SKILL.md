---
name: christmas-mini-dramas
description: Christmas Mini Dramas (v2.1.0). Turn the user's photo into a character in the style they choose (3D cartoon by default; Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look on request) and produce a fast-paced vertical 9:16 mini drama (Christmas by default) end to end in the VideoExpress web app with a browser: story, photo-to-character, consistent shots, prompt-designed voices, dead-air trim and FullHD export. Use when the user asks for a cartoon, 3D, anime, animated or realistic mini drama, short drama or TikTok/Reels/Shorts drama starring themselves, a Christmas cartoon of themselves, or a VideoExpress mini drama.
---

# Christmas Mini Drama Producer in VideoExpress

The full recipe is `../../PLAYBOOK.md` at the repository root (public URL: https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/PLAYBOOK.md). Follow it exactly. It is self-contained. Its last line is the end marker `END OF PLAYBOOK — Christmas Mini Dramas — v2.1.0 — Sections 0–9 complete.` If the full page comes back cut off (you cannot see the end marker), load the four parts instead, and reload one part at the stage you need it:
- https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-1-rules-intake-script.md (Sections 0–2)
- https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-2-style-and-character.md (Sections 3–4)
- https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-3-shots-and-prompts.md (Sections 5–6)
- https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md (Sections 7–9)

The drama is a 3D cartoon by default. If the user names another style (Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look), use that style's row from PLAYBOOK Section 3 for the whole drama.

## The flow
1. **Intake** (one message, PLAYBOOK Section 1). "Surprise me" picks one premise and starts; "Give me ideas" offers three one-line premises and waits.
2. **Plan once:** title, script, storyboard, shot list, lines, cast, theme kit, Short Tags, VOICE lines and trim targets. Post the production card and start.
3. **Checkpoint ledger** (PLAYBOOK Section 2d): record the production title and start date, and per shot its tag, generation ID and status; post a compact checkpoint in chat at least every five shots and at the end of the drama. After an interruption, resume from the latest checkpoint. Match clips by shot number, the generation ID in the ledger and this production's creation time, never only because a clip is the newest with that shot number.
4. **Characters:** Stylize Character (skipped for Realistic) and one chest-up anchor per character, made in **Vertical 9:16** from the UPPER-BODY Bible line (regenerate once if it is not chest-up). Close-up and medium close-up prompts also use the UPPER-BODY line plus `Framed from mid-chest up, legs and feet out of frame.` The full outfit line is used only in medium-wide and wide shots.
5. **Generate** shots S01→SN. Each Video and Audio Prompt starts with the shot tag: `S07 —`.
6. **Caption check:** before assembly, play or scrub every spoken clip; if letters or a caption are drawn into the picture, regenerate that clip once with the dialogue kept and `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.` added right after the spoken line.
7. **Assemble the project:** **New** (in the **≡** menu at the top right, where **Open** also lives; click nothing else in that menu) → always click **Vertical 9:16** on the canvas → drag the clips → **Auto Align Clips** → dead-air trim → **Save** (a new project asks for the name `[Title] – Mini Drama`) → **Export Video** (High / FullHD / mp4) → **Create** → export queued → post a checkpoint.
8. **Deliver** one block with the real status (submission-complete, edit-ready, or delivered with duration, 1080×1920, download link, project name). An export still queued at session end is reported as queued, with the project name and resume steps.

## Non-negotiables
1. **Browser for production.** Work at https://app.videoexpress.ai/. You may read the playbook, examples and checkpoints pasted or attached in the chat, stored in the Project, or present in the repository. Run no shell commands, scripts, installs or tests, and read no unrelated personal files. The one upload is the user's photo through the Media Library's own upload (PLAYBOOK Section 4a step 0).
2. **No preflight, and confirmations only where required.** No capability audit, readiness check, model verification or cost estimate. Routine creative and production steps need no approval. Respect any confirmation, security or takeover request from your own platform or from VideoExpress: pause only for that action, then resume from the checkpoint. Never accept legal terms, buy credits, upgrade, change billing or enable public sharing for the user.
3. **One question.** Ask for the photo (uploaded in VideoExpress as `STAR - photo`), the story, the style (default 3D cartoon; Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look on request), the theme (default Christmas), an optional co-star (`COSTAR - photo`) and an optional length (default 45 s, 30–90 s). Then produce without stopping.
4. **Consent.** Photos only of the user or an adult (18 or older) who agreed. No children, celebrities or public figures. An affectionate portrayal in the chosen style, never sexual, humiliating or a deceptive "this really happened" video. Every other character is invented. **Share this in the public gallery** stays OFF everywhere.
5. **Photo → character in the chosen style.** **Stylize Character** with the style's preset (**Style: 3D Pixar** by default; Anime, Comic Book, Watercolor, Line Art) → **Save Image** → a chest-up character anchor in **Create Video From Prompt** → **Save Image**. 2D cartoon and other looks use **Smart Edit** instead of Stylize Character; **Realistic** skips the restyle and uses `STAR - photo` itself as the anchor's reference. Every shot uses the anchors in the **Reference Photo** / **Reference Photo 2** slots. Fallbacks: Smart Edit, then the raw photo, then a Bible-only character (PLAYBOOK Section 4e). If the photo is refused because of consent, age or identity, never recreate that person's likeness from a description: ask for an eligible photo or, with the user's agreement, use an original fictional adult.
6. **Settings.** **Vertical 9:16**, then the style row's **Image Type** (3D cartoon: **Image Type: 3D**), then **Use Creative mode** ON for every style. Both enhancers OFF, **Lipsync HD Video** and **Narration Video** OFF, **Advanced Mode** ON, **Video Only (No Sound)** OFF, **Manual Video Length, sec** 4 or 5 (it starts at 5: set and read it before every Create Video).
7. **Look.** One style row for the whole drama. Its STYLE TAG starts and its AVOID LINE (STYLE AVOID + COMMON AVOID) ends every Image Prompt; its STYLE TAG SHORT and the THEME CUE start every Video and Audio Prompt; its VOICE closing clause and MOUTH CLAUSE go in the voice lines and dialogue prompts. Copy them from PLAYBOOK Section 3 and 2a.
8. **Voices.** Each speaker's VOICE line is pasted verbatim into every clip they speak in. Voices are designed in words only: no cloning, no uploads, no real person's voice. `No music. No subtitles. No on-screen text.` closes every video prompt.
9. **Fast pacing.** Shots `N` = length ÷ 3. Generate each clip at 4 s (silent) or 5 s (dialogue). Motion starts on frame 1. Lines are 4–8 words, one speaker per shot, about 40 % of shots silent.
10. **Dead-air trim.** Before export, cut every frozen or silent head and tail on the timeline (Cut + right-click Delete, or edge drag), then **Auto Align Clips**. Leave no gaps.
11. **Export** High / FullHD 1080×1920 / mp4, then deliver the My Videos download link.
12. **Failures are reported honestly.** The drama is submission-complete when every shot was accepted, edit-ready when every required clip has rendered, and delivered when its export and download link exist. Out of credits mid-job: stop generating, reconcile pending renders, finish and export the edit if every required clip is ready, and say which shots are missing.
13. **Retries have a limit.** Stop after four tries without progress. Before resubmitting an unclear submission, check **My AI Videos** for it.

## Only stop for
The photo (once, if it is missing), an out-of-credits screen, or a confirmation, security or takeover request (above). For sign-in, verification, a Terms screen or the Consistent Character **Disclaimer** (**I Agree**), ask the user to take over the browser, do it themselves and hand control back. Never ask for passwords or codes in chat. Then continue from the checkpoint.

## Live verification
The app steps were checked in a small full run in the live app on 2026-12-18 (a 3D cartoon test, two shots, in 9:16 and 16:9, from character anchor to saved projects and exports). Not yet verified live: a full-length 45-second drama, the Realistic and other non-3D styles, a co-star in the second reference slot, and a real uploaded photo (the test used an AI-generated portrait).

## References
- `references/videoexpress-ui-map.md`: every control, label, default and quirk, including Stylize Character, Smart Edit, the reference slots and the ≡ project menu
- `references/cartoon-look-and-voice.md`: the per-style tables (presets, Image Types, style texts, avoid lines, voice and mouth clauses), the Christmas kit, likeness carriers, Bible (full and UPPER-BODY) and VOICE formats, ready-made voices, ambience and off-style tells
- `references/fast-pacing-and-trim.md`: hook formulas, verb bank, banned words and the trim procedure with pixel math
- `../../examples/christmas-the-wrong-gift.md` (3D cartoon, 45 s) and `../../examples/christmas-snowed-in.md` (Anime, 30 s, two photos): complete Christmas storyboards to imitate
