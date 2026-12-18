# Putting v2.1.0 on GitHub

Repo: https://github.com/ai-playbooks/christmas-mini-dramas

The repo exists in the `ai-playbooks` organization and is **public** (switched on 2026-12-18), so the short prompt can load `PLAYBOOK.md` from the raw link without a login:
`https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/PLAYBOOK.md`

This is **Christmas Mini Dramas** v2.1.0 (ChatGPT compatibility and live-test corrections), 3D cartoon by default with other styles (Realistic, Anime, Comic book, Watercolor, 2D cartoon, any look) on request. v2.0.0 was the first release. v2.1.0 carries the corrections from the live test run of 2026-12-18 (see `CHANGELOG.md`, "Corrected from the live test"); after uploading, paste the updated code block from `docs/community-entry.md` into the community page too.

The playbook is also published in four parts, for agents whose browser cuts the full page off. They must be online at these raw links (the `playbook/` folder on `main`):
- `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-1-rules-intake-script.md`
- `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-2-style-and-character.md`
- `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-3-shots-and-prompts.md`
- `https://raw.githubusercontent.com/ai-playbooks/christmas-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md`

After every change to `PLAYBOOK.md`, regenerate the four parts so they match it, and upload them in the same commit.

## (a) The repo: file tree

```
christmas-mini-dramas/
├── README.md               ← start here (what it does, quick start)
├── SYSTEM_PROMPT.md        ← the short copy-paste prompt (loads PLAYBOOK.md from GitHub)
├── PLAYBOOK.md             ← the full instructions the AI reads from GitHub (ends with the END OF PLAYBOOK line)
├── PROMPT_COMPACT.md       ← backup version when GitHub is unreachable
├── CHATGPT_SETUP.md        ← ChatGPT routes, Full access, Project loader, where each prompt goes
├── AGENTS.md               ← tells Codex: read the instructions, run nothing, browser only
├── CLAUDE.md               ← tells Claude Code: read the instructions, run nothing, browser only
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
├── playbook/               ← PLAYBOOK.md in four parts (Sections 0–2, 3–4, 5–6, 7–9)
│   ├── part-1-rules-intake-script.md
│   ├── part-2-style-and-character.md
│   ├── part-3-shots-and-prompts.md
│   └── part-4-edit-deliver-troubleshoot.md
├── examples/
│   ├── README.md
│   ├── christmas-the-wrong-gift.md
│   └── christmas-snowed-in.md
└── skills/
    └── christmas-mini-dramas/
        ├── SKILL.md
        └── references/
            ├── videoexpress-ui-map.md     ← exact VideoExpress controls
            ├── fast-pacing-and-trim.md    ← pacing + dead-air trimming
            └── cartoon-look-and-voice.md  ← per-style look, theme kit, voice lines
```

Upload **everything inside the `christmas-mini-dramas/` folder**. The folder is the source of truth if this tree and the folder ever differ. Never upload a real photo of anyone: the examples describe their photos in words.

## (b) Option 1: GitHub website (no terminal)

1. Open https://github.com/ai-playbooks/christmas-mini-dramas.
2. Click **Add file → Upload files** (on an empty repo: **uploading an existing file**). Drag in everything from the `christmas-mini-dramas/` folder: the files *and* the `assets`, `docs`, `examples`, `playbook` and `skills` folders. GitHub keeps the folder structure and replaces files that already exist.
3. Commit message: `v2.1.0: ChatGPT compatibility and live-test corrections`. Click **Commit changes**.
4. Check the tree on GitHub against section (a), and open the four part links above to check they load.
5. **Tag:** **Releases → Draft a new release → Choose a tag →** type `v2.1.0` → **Create new tag** → title `v2.1.0` → **Publish release**.

`.gitignore` starts with a dot and may be hidden in Finder. Press **Cmd+Shift+.** to show it before dragging.

## (b) Option 2: terminal

Run these one at a time from inside the `christmas-mini-dramas/` folder.

If v2.0.0 is already on GitHub, the simplest way for this update is to clone the repo (`git clone https://github.com/ai-playbooks/christmas-mini-dramas.git`), copy the new files over the clone's files, and start at `git add -A` from inside the clone (skip `git init`, `git remote add` and `git branch -M main`). The full list below is for an empty repo.

```bash
git init
```

```bash
git remote add origin https://github.com/ai-playbooks/christmas-mini-dramas.git
```

```bash
git add -A
```

```bash
git status
```

Check that no photo of a real person is listed, then commit:

```bash
git commit -m "v2.1.0: ChatGPT compatibility and live-test corrections"
```

```bash
git branch -M main
```

```bash
git push -u origin main
```

Tag the release:

```bash
git tag -a v2.1.0 -m "v2.1.0: ChatGPT compatibility and live-test corrections"
```

```bash
git push origin v2.1.0
```

If the folder is already a git repository, skip `git init`, and skip `git remote add` if `git remote -v` already shows the URL above. If the push is rejected because the GitHub repo already has commits (for example a starter README), use Option 1 instead, or ask whoever manages the repo to merge.

## (c) Add the DualUp community page

Page: https://community.dualup.com/@videoexpress/workflows/christmas-mini-dramas-workflow

1. Create the workflow entry (or edit it if it already exists) with the slug `christmas-mini-dramas-workflow`.
2. Paste the content of **`docs/community-entry.md`**, including the full system prompt in its code block.
3. Set **Version** to `2.1.0`.
4. Set the title, short description and tags from the top of `docs/community-entry.md`.
5. Use the thumbnail `assets/thumbnail/thumbnail-1200x630.png`.
6. Save or publish.

**Rolling back:** every version stays in git history. On GitHub, open **Commits**, find the commit you want, and **Browse files** to see or download it.
