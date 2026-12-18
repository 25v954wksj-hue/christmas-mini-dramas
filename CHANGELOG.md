# Changelog

## 2.0.0 (2026-12-18): first release as 3d-cartoon-mini-dramas

- **New repo and name:** product **3D Cartoon Mini Dramas**, agent persona **3D Cartoon Mini Drama Producer**, repo `ai-playbooks/3d-cartoon-mini-dramas`, skill `skills/3d-cartoon-mini-dramas/`. The history it inherits is listed below.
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

### Not yet verified live

Nothing in v2.0.0 has been tested in the live app yet. It was written from the VideoExpress 3.5 screen maps and sibling workflows; a first full test run is still pending. These points in particular need a signed-in run to confirm:
- **Stylize Character** output (likeness quality) and where **Save Image** saves it.
- **Image Type** with **Use Creative mode** ON (whether the greyed-out Image Type still affects the image).
- Likeness carried through the **Reference Photo** slot.
- A prompt-designed voice holding across shots.
- The non-default style rows (Realistic, Anime, Comic book, Watercolor, Line art, 2D cartoon, Any other look): presets, Image Types and style texts.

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
