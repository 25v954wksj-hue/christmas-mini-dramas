# 3D Cartoon Mini Dramas: VideoExpress Workflow v2.0.0

**Upload one photo of yourself, name a story, and get back a Christmas 3D cartoon mini drama starring you. Want another look? Ask for Realistic, Anime, Comic book, Watercolor, 2D cartoon or any style you can describe.**

Your AI agent does the rest inside [VideoExpress](https://app.videoexpress.ai/). It converts your photo into a character in your chosen style (a feature-film-quality 3D cartoon by default; other styles on request) that keeps your likeness, keeps that character the same in every shot, writes a fast hook-first story with heart, gives every character a voice designed in words (no cloning, no uploads), and dresses the whole thing for Christmas unless you pick another theme. Then it generates every shot, cuts the dead air on the timeline and exports a 1080×1920 MP4 for TikTok, Reels and Shorts. No audits, no approval stops: one reply from you, one finished video back.

![3D Cartoon Mini Dramas](assets/thumbnail/thumbnail-1200x630.png)

**Community page:** [3D Cartoon Mini Dramas Workflow](https://community.dualup.com/@videoexpress/workflows/3d-cartoon-mini-dramas-workflow) (page coming soon)

## Quick start (3 minutes)

1. **Sign in** to https://app.videoexpress.ai/.
2. **Upload your photo:** one clear, front-facing, head-and-shoulders photo (good light, no filter, one face). In VideoExpress: **Media Library** (right sidebar) → **My Media** → **Images** → **Upload file** → **+ Add files**, set **Media name** to `STAR - photo`, click **Upload files**.
   *By uploading it you confirm it's you, or an adult who agreed to it. No photos of children, celebrities or public figures.*
3. Open a **new chat that can control a browser**:
   - **ChatGPT (Mac/Windows app):** first set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu. Without it the browser automation can't start. The prompt's first message walks you through this. See [CHATGPT_SETUP.md](CHATGPT_SETUP.md).
   - **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser.
4. **Paste the short prompt** from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) (everything below the line, about 3,700 characters). It tells the AI to open the full [PLAYBOOK.md](PLAYBOOK.md) from this public repo in its browser. No GitHub login is needed, and it's short enough that ChatGPT keeps it as text instead of turning it into a file.
5. **Answer the one question** (or fill in the lines at the end of the prompt):
   - **Your photo:** say it's uploaded as `STAR - photo`, and give your character's name if you like
   - **Story:** e.g. "My grandma swaps my handmade gift with the fancy one", or "surprise me"
   - *(optional)* **Style:** 3D cartoon unless you name another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, or any look: claymation, line art…)
   - *(optional)* **Theme:** Christmas unless you name another (Halloween, summer, space, "no theme"…)
   - *(optional)* **Co-star:** a second adult's photo, uploaded the same way as `COSTAR - photo`, and who they are to you
   - *(optional)* **Length:** default 45 seconds (30–90 s)
6. **Wait.** The agent turns your photo into a character in your style, produces every shot, trims and exports, then sends you the download link.

There's no audit, no preflight and no approval step. The agent only comes back to you if it can't find your photo, or if VideoExpress needs you to sign in, accept its one-time Terms or Consistent Character disclaimer, or top up credits.

## How it works

| Stage | What the agent does in VideoExpress |
|---|---|
| Style | 3D cartoon by default. On request: Realistic, Anime, Comic book, Watercolor, Line art, 2D cartoon or any look you describe. One style for the whole drama |
| Photo → character | **Stylize Character** turns your photo into your style (**Style: 3D Pixar** for 3D cartoon; Anime, Comic Book, Watercolor or Line Art presets for those looks). 2D cartoon and other looks use **Smart Edit**; Realistic skips the restyle and uses your photo itself. Then a clean chest-up **character anchor** in the drama's outfit is made in *Create Video From Prompt*. The anchor is the reference for every shot |
| Look | The style's **Image Type** (3D cartoon: **Image Type: 3D**), then **Use Creative mode** on for every style, and the same style text in every image prompt (3D cartoon: a premium animated feature-film look, "3D Pixar-style" in the prompts) |
| Theme | Christmas by default (sets, wardrobe, props, light, sounds). Any other theme on request |
| Story | Hook first, then want, escalation, low point, twist, a heart beat and a comic button |
| Voices | Designed in words inside each video prompt, the same description every time. No cloning, no uploads, no music |
| Shots | Image first, then video. 4 s clips (5 s with dialogue), motion from frame 1, your character in the reference slot, public gallery off |
| Edit | Clips placed in order on track 1 with **Auto Align Clips** |
| **Dead-air trim** | Every frozen or silent head and tail cut out (Cut + Delete at 40 px/s), gaps closed |
| Export | High / FullHD 1080×1920 / MP4, with the link from **My Videos** |

## Files

| File | Use it for |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | **The prompt to paste.** Short, and loads PLAYBOOK.md from GitHub. Also what goes on the community page |
| [PLAYBOOK.md](PLAYBOOK.md) | **The full instructions** the AI reads from GitHub. Edit this to update every user at once |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | **ChatGPT:** the Full access setting it needs, plus an optional Project/custom GPT setup |
| [PROMPT_COMPACT.md](PROMPT_COMPACT.md) | Under 8,000 characters, for custom GPT instructions or Claude Project instructions |
| [examples/christmas-the-wrong-gift.md](examples/christmas-the-wrong-gift.md) | Complete storyboard, every prompt written out: "The Wrong Gift", 3D cartoon, Christmas, 45 s |
| [examples/christmas-snowed-in.md](examples/christmas-snowed-in.md) | Complete storyboard, every prompt written out: "Snowed In", Anime, Christmas, 30 s, two photos (star and co-star) |
| [skills/3d-cartoon-mini-dramas/](skills/3d-cartoon-mini-dramas/) | Agent Skill version with the VideoExpress UI map, the pacing/trim guide and the look-and-voice guide (every style row) |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Auto-loaded by Codex / Claude Code: "run nothing, use the browser" |
| [docs/troubleshooting.md](docs/troubleshooting.md) | How to run it in each assistant, plus symptom → fix |
| [docs/community-entry.md](docs/community-entry.md) | Copy-ready text for the DualUp community page |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | How to put v2.0.0 into the GitHub repo |

## Make a custom GPT or Claude Project (optional)
Paste [PROMPT_COMPACT.md](PROMPT_COMPACT.md) (the part below the line) into the instructions field and turn on browsing/agent capability. Then every new chat starts with the intake question. Don't put your photo in the project's files: upload it to VideoExpress as `STAR - photo`.

## Good to know
- Each image and video generation uses your VideoExpress credits. A 45 s drama is about 15 shot images plus 15 videos, plus 3–5 character images and a few retries.
- VideoExpress renders up to 5 videos in parallel. The agent waits and retries automatically when the cap is hit.
- AI can still drift a little: the likeness, a face between shots, or a voice between clips. The character anchor, the verbatim Character Bible and the verbatim voice description keep that to a minimum.
- Exports stay in **My Videos** for 40 days.
- Your photo and your character stay in your own VideoExpress Media Library (**My AI Images**), ready for your next drama. The project is saved as "[Title] – Mini Drama". Nothing is ever shared to the public gallery, and voices are never cloned.
- v2.0.0 was written from the VideoExpress 3.5 screen maps and sibling workflows; a first full test run in the live app is still pending, for 3D cartoon and for the other style rows (see [CHANGELOG.md](CHANGELOG.md), "Not yet verified live").

See [CHANGELOG.md](CHANGELOG.md) for what changed in v2.0.0.
