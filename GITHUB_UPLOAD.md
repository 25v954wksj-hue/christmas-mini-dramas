# Putting v2.0.0 on GitHub

Repo: https://github.com/ai-playbooks/3d-cartoon-mini-dramas

The repo exists in the `ai-playbooks` organization and is **private** until the owner switches it to public. **Switch it to public before you share the prompt** (repo **Settings** → **Danger Zone** → **Change visibility** → public). The prompt loads `PLAYBOOK.md` from the raw GitHub URL without a login, so while the repo is private the agent can't read it and falls back to the short essentials built into the prompt.

This is the first release of the repo: 3D Cartoon Mini Dramas, 3D cartoon by default with other styles (Realistic, Anime, Comic book, Watercolor, 2D cartoon, any look) on request.

## (a) The repo: file tree

```
3d-cartoon-mini-dramas/
├── README.md               ← start here (what it does, quick start)
├── SYSTEM_PROMPT.md        ← the short copy-paste prompt (loads PLAYBOOK.md from GitHub)
├── PLAYBOOK.md             ← the full instructions the AI reads from GitHub
├── PROMPT_COMPACT.md       ← short version for instruction-length limits
├── CHATGPT_SETUP.md        ← ChatGPT: Full access + optional Project/GPT setup
├── AGENTS.md               ← tells Codex: run nothing, browser only
├── CLAUDE.md               ← tells Claude Code: run nothing, browser only
├── CHANGELOG.md
├── GITHUB_UPLOAD.md        ← this file
├── .gitignore              ← keeps users' photos out of the repo
├── assets/
│   └── thumbnail/
│       ├── thumbnail-1200x630.png
│       ├── thumbnail-animated.gif
│       ├── thumbnail-animated.mp4
│       └── thumbnail.html
├── docs/
│   ├── community-entry.md  ← paste into the DualUp community page
│   └── troubleshooting.md  ← how to run it + symptom → fix
├── examples/
│   ├── README.md
│   ├── christmas-the-wrong-gift.md
│   └── christmas-snowed-in.md
└── skills/
    └── 3d-cartoon-mini-dramas/
        ├── SKILL.md
        └── references/
            ├── videoexpress-ui-map.md     ← exact VideoExpress controls
            ├── fast-pacing-and-trim.md    ← pacing + dead-air trimming
            └── cartoon-look-and-voice.md  ← per-style look, theme kit, voice lines
```

Upload **everything inside the `3d-cartoon-mini-dramas/` folder**. The folder is the source of truth if this tree and the folder ever differ. Never upload a real photo of anyone: the examples describe their photos in words.

## (b) Option 1: GitHub website (no terminal)

1. Open https://github.com/ai-playbooks/3d-cartoon-mini-dramas.
2. Click **Add file → Upload files** (on an empty repo: **uploading an existing file**). Drag in everything from the `3d-cartoon-mini-dramas/` folder: the files *and* the `assets`, `docs`, `examples` and `skills` folders. GitHub keeps the folder structure.
3. Commit message: `v2.0.0: 3D Cartoon Mini Dramas`. Click **Commit changes**.
4. Check the tree on GitHub against section (a).
5. **Tag:** **Releases → Draft a new release → Choose a tag →** type `v2.0.0` → **Create new tag** → title `v2.0.0` → **Publish release**.
6. Switch the repo to public (see the top of this file) when you are ready to share the prompt.

`.gitignore` starts with a dot and may be hidden in Finder. Press **Cmd+Shift+.** to show it before dragging.

## (b) Option 2: terminal

Run these one at a time from inside the `3d-cartoon-mini-dramas/` folder.

```bash
git init
```

```bash
git remote add origin https://github.com/ai-playbooks/3d-cartoon-mini-dramas.git
```

```bash
git add -A
```

```bash
git status
```

Check that no photo of a real person is listed, then commit:

```bash
git commit -m "v2.0.0: 3D Cartoon Mini Dramas"
```

```bash
git branch -M main
```

```bash
git push -u origin main
```

Tag the release:

```bash
git tag -a v2.0.0 -m "v2.0.0: 3D Cartoon Mini Dramas"
```

```bash
git push origin v2.0.0
```

If the folder is already a git repository, skip `git init`, and skip `git remote add` if `git remote -v` already shows the URL above. If the push is rejected because the GitHub repo already has commits (for example a starter README), use Option 1 instead, or ask whoever manages the repo to merge.

## (c) Add the DualUp community page

Page (new entry): https://community.dualup.com/@videoexpress/workflows/3d-cartoon-mini-dramas-workflow

1. Create a new workflow entry with the slug `3d-cartoon-mini-dramas-workflow`.
2. Paste the content of **`docs/community-entry.md`**, including the full system prompt in its code block.
3. Set **Version** to `2.0.0`.
4. Set the title, short description and tags from the top of `docs/community-entry.md`.
5. Use the thumbnail `assets/thumbnail/thumbnail-1200x630.png`.
6. Save or publish, after the repo is public.

**Rolling back:** every version stays in git history. On GitHub, open **Commits**, find the commit you want, and **Browse files** to see or download it.
