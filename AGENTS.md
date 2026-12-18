# AGENTS.md

This repository is a **prompt package**. It contains no software.

## What to do
1. Open `PLAYBOOK.md` (the full instructions) and follow it exactly, starting at **Section 1 (Intake)**.
2. Do all production work in the VideoExpress web app (https://app.videoexpress.ai/) with your **browser tool**.
3. Optional reading: `examples/` (finished storyboards to imitate) and `skills/3d-cartoon-mini-dramas/references/` (UI click map, pacing and trim guide, look and voice guide with every style row).

The drama is a 3D cartoon by default; the user may name another style at intake (Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look), and PLAYBOOK Section 3 gives the settings and texts for each.

## What NOT to do
- Do not run any commands, scripts, tests, installs, linters, Python, Node or shell.
- Do not build, validate, scan or package anything. There is no CLI.
- Do not run a capability audit, readiness check, model verification or approval gate.
- Do not ask the user for anything except the Section 1 intake, their photo (once, if it is missing), a sign-in, or a Terms/disclaimer/credits screen they must click themselves.

## Why
Earlier versions of this workflow shipped a CLI that sandboxed agents tried to run, which crashed the browser runtime. The only tool you need is the browser.
