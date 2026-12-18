# AGENTS.md

This repository is a **prompt package**: **Christmas Mini Dramas**. It makes one fast-paced 9:16 mini drama from the user's photo in VideoExpress. It contains no software.

## What to do
1. Read `PLAYBOOK.md` (the full instructions) and follow it exactly, starting at **Section 1 (Intake)**. Its last line is the END OF PLAYBOOK marker; if you can't see it, read the four part files listed at the top of `PLAYBOOK.md` instead.
2. Do all production work in the VideoExpress web app (https://app.videoexpress.ai/) with your **browser tool**.
3. You may read the Markdown instructions, examples and production checkpoints in this repository or supplied by the user in the chat. Useful: `examples/` (finished storyboards to imitate) and `skills/christmas-mini-dramas/references/` (UI click map, pacing and trim guide, look and voice guide with every style row).
4. Post a checkpoint in the chat at least every five shots and after the last shot (PLAYBOOK Section 2d).

The drama is a 3D cartoon by default; the user may name another style at intake (Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look), and PLAYBOOK Section 3 gives the settings and texts for each.

## What NOT to do
- Do not run any commands, scripts, tests, installs, linters, Python, Node or shell.
- Do not build, validate, scan or package anything. There is no CLI. Do not read unrelated personal files.
- Do not run a capability audit, readiness check or model verification, and do not add approval rounds: the user's request covers every routine creative and production step with their existing credits.
- Respect any confirmation, security or takeover request from your own platform or from VideoExpress: pause only for that action, then resume from your checkpoint. For sign-in, verification, Terms or the Consistent Character Disclaimer, ask the user to take over the browser, do it themselves and hand control back. Never ask for passwords or codes in chat.
- Never accept legal terms, buy credits, upgrade, change billing or turn on public sharing for the user.
- Otherwise ask the user only for the Section 1 intake and their photo (once, if it is missing).

## Why
Earlier versions of this workflow shipped a CLI that sandboxed agents tried to run, which crashed the browser runtime. The only tool you need is the browser.
