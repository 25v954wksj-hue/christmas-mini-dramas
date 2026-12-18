---
name: 3d-cartoon-mini-dramas
description: Turn the user's photo into a character in the style they choose (3D cartoon by default; Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look on request) and produce a fast-paced vertical 9:16 mini drama (Christmas by default) end to end in the VideoExpress web app with a browser: story, photo-to-character, consistent shots, prompt-designed voices, dead-air trim and FullHD export. Use when the user asks for a cartoon, 3D, anime, animated or realistic mini drama, short drama or TikTok/Reels/Shorts drama starring themselves, a Christmas cartoon of themselves, or a VideoExpress mini drama.
---

# 3D Cartoon Mini Drama Producer in VideoExpress

The full recipe is `../../PLAYBOOK.md` at the repository root (public URL: https://raw.githubusercontent.com/ai-playbooks/3d-cartoon-mini-dramas/main/PLAYBOOK.md). Follow it exactly. It is self-contained.

The drama is a 3D cartoon by default. If the user names another style (Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look), use that style's row from PLAYBOOK Section 3 for the whole drama.

## Non-negotiables
1. **Browser only.** Work at https://app.videoexpress.ai/. Run no code, shell, tests or file processing. The one file action allowed is uploading a photo the user attached in chat through the Media Library's own upload (PLAYBOOK Section 4a step 0).
2. **No preflight.** No capability audit, readiness check, model verification, cost estimate or approval gate.
3. **One question.** Ask for the photo (uploaded in VideoExpress as `STAR - photo`), the story, the style (default 3D cartoon; Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look on request), the theme (default Christmas), an optional co-star (`COSTAR - photo`) and an optional length (default 45 s, 30–90 s). Then produce without stopping.
4. **Consent.** Photos only of the user or an adult (18 or older) who agreed. No children, celebrities or public figures. An affectionate portrayal in the chosen style, never sexual, humiliating or a deceptive "this really happened" video. Every other character is invented. **Share this in the public gallery** stays OFF everywhere.
5. **Photo → character in the chosen style.** **Stylize Character** with the style's preset (**Style: 3D Pixar** by default; Anime, Comic Book, Watercolor, Line Art) → **Save Image** → a chest-up character anchor in **Create Video From Prompt** → **Save Image**. 2D cartoon and other looks use **Smart Edit** instead of Stylize Character; **Realistic** skips the restyle and uses `STAR - photo` itself as the anchor's reference. Every shot uses the anchors in the **Reference Photo** / **Reference Photo 2** slots. Fallbacks: Smart Edit, then the raw photo, then a Bible-only character (PLAYBOOK Section 4e).
6. **Settings.** The style row's **Image Type** first (3D cartoon: **Image Type: 3D**), then **Use Creative mode** ON for every style. Both enhancers OFF, **Lipsync HD Video** and **Narration Video** OFF, **Advanced Mode** ON, **Video Only (No Sound)** OFF, **Manual Video Length, sec** 4 or 5.
7. **Look.** One style row for the whole drama. Its STYLE TAG starts and its AVOID LINE (STYLE AVOID + COMMON AVOID) ends every Image Prompt; its STYLE TAG SHORT and the THEME CUE start every Video and Audio Prompt; its VOICE closing clause and MOUTH CLAUSE go in the voice lines and dialogue prompts. Copy them from PLAYBOOK Section 3 and 2a.
8. **Voices.** Each speaker's VOICE line is pasted verbatim into every clip they speak in. Voices are designed in words only: no cloning, no uploads, no real person's voice. `No music. No subtitles. No on-screen text.` closes every video prompt.
9. **Fast pacing.** Shots `N` = length ÷ 3. Generate each clip at 4 s (silent) or 5 s (dialogue). Motion starts on frame 1. Lines are 4–8 words, one speaker per shot, about 40 % of shots silent.
10. **Dead-air trim.** Before export, cut every frozen or silent head and tail on the timeline (Cut + right-click Delete, or edge drag), then **Auto Align Clips**. Leave no gaps.
11. **Export** High / FullHD 1080×1920 / mp4, then deliver the My Videos download link.

## Only stop for
A login page, the photo (once, if it is missing), a one-time Terms screen or Consistent Character **Disclaimer** (**I Agree**), or an out-of-credits screen. The user clicks it, says "done", and you continue where you stopped.

## References
- `references/videoexpress-ui-map.md`: every control, label, default and quirk, including Stylize Character, Smart Edit and the reference slots
- `references/cartoon-look-and-voice.md`: the per-style tables (presets, Image Types, style texts, avoid lines, voice and mouth clauses), the Christmas kit, likeness carriers, Bible and VOICE formats, ready-made voices, ambience and off-style tells
- `references/fast-pacing-and-trim.md`: hook formulas, verb bank, banned words and the trim procedure with pixel math
- `../../examples/christmas-the-wrong-gift.md` (3D cartoon, 45 s) and `../../examples/christmas-snowed-in.md` (Anime, 30 s, two photos): complete Christmas storyboards to imitate
