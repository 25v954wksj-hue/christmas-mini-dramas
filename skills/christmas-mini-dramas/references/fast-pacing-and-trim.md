# Fast pacing and dead-air trimming

Short-form video lives or dies in the first second, and every frozen frame loses viewers. This guide is the detail behind PLAYBOOK.md Sections 2, 6 and 7c.

## 1. Hook formulas for S01 (pick one)
1. **Shock line:** "Nobody open that box!"
2. **Confession:** "I burned it. All of it."
3. **Impossible question:** "Why are there two Santas?"
4. **Caught in the act:** "Put the cookie down."
5. **Countdown:** "Ten minutes. Forty presents. Go."
6. **Wrong-place reaction:** an extreme close-up of eyes going wide at something off-screen.
7. **Physical comedy mid-fall:** a dive, a slip on ice, a tree toppling.

Never open on a landscape, a character walking in, a title card or a calm conversation.

## 2. Verb bank (use these)
slams · grabs · whirls · snaps · lunges · shoves · rips · hurls · ducks · bolts · freezes · smashes · yanks · spins · drops · flinches · stumbles · kicks · catches · seizes · jerks · bursts · charges · recoils · dives · slips · topples · scrambles · gasps · beams

## 3. Banned words (they create dead air)
slowly · gradually · pauses · a beat · a long beat · lingers · takes a moment · contemplates · gazes · drifts · settles · stares for a while · slow motion · fade in · fade out · establishing shot · calmly walks in

Banned delivery words (they change the generated voice): shouting · yelling · screaming · whispering · laughing · giggling · crying · sobbing · out of breath · panting · singing · humming · mumbling · muttering · excitedly · in a funny voice

## 4. Rhythm patterns
- Default generation length: **4 s** with no dialogue, **5 s** with dialogue.
- Trimmed target: **2.5–3.5 s** per shot. Hook, heart beat and payoff may run to 4 s.
- Vary framing so cuts feel energetic: ECU → MCU → WS → OTS → CU → ECU…
- Put a no-dialogue action shot after every one or two dialogue shots.
- Twist at about 70% of the runtime. The final shot ends on the punchline or cliffhanger.

## 5. Dialogue rules
- One speaker per shot. Put the speaker's Short Tag right before the quote; any listener gets a silent action and "lips closed and does not speak".
- 4–8 words per line (about 2.5 s spoken fast).
- The line comes "after one quick breath", never on frame 1, so lip sync has something to lock onto. Motion still starts on frame 1. In the edit, cut in at the first frame of motion or 0.1 s before the first word, whichever is earlier: that removes the breath.
- Write the line in double quotes, exactly as it should be spoken. Only the Sound line follows the quote.
- Set the tone with one delivery tag from PLAYBOOK Section 6 and put big emotion in the face-emotion word and the action, not the voice.

## 6. Dead-air trim procedure (VideoExpress timeline)

### What counts as dead air
- frozen or near-still frames at the start of a clip
- the "hold" after the action lands or after the last word
- more than 0.25 s of silence before the first word or after the last word
- camera settle, slow drift, morphing or a fade at either end

### Keep
- about 0.1 s before the first word and about 0.15 s after the last word
- action shots: cut in as the motion starts, cut out on the impact or reaction

### Caption check (before assembly)
Play or scrub every spoken clip first. In the live test (2026-12-18) the video model drew a garbled subtitle into one spoken 9:16 clip, although the prompt ended with `No music. No subtitles. No on-screen text.` If any letters or a caption appear in a clip, regenerate that clip once with the same prompt, the dialogue kept, and this sentence added right after the spoken line:
```
The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.
```
Use the new clip if it is clean. If it shows text again, keep the cleaner of the two and note it in the ledger and the delivery.

### Set the scale
Each **Zoom in** doubles the scale (seen live: about 20 px per second at the default zoom, about 80 px/s after two zoom-ins, about 160 px/s after three). Never use a fixed figure. Zoom in two or three times, then **measure pixels per second (PX)**: the width in pixels of a clip whose length you know (4 s or 5 s, its generation setting, before any trim) divided by that length. Example: a 5 s clip that is 807 px wide gives PX ≈ 161. Re-measure after any zoom change. Every trim in pixels below is seconds × PX.

### Method A: Cut + Delete (most reliable)
1. Click the ruler at the clip's start. Step forward and watch the preview to find the first good frame.
2. Click **Cut** (scissors). Right-click the left piece → **Delete**.
3. Step forward to the last good frame. Click **Cut**. Right-click the right piece → **Delete**.
4. Click **Auto Align Clips** (`+|+`). Re-read the timeline because positions shift.

### Method B: Edge drag
Drag the right edge left by (seconds × PX) px to trim the tail, drag the left edge right by (seconds × PX) px to trim the head, then click **Auto Align Clips** again (trimming leaves a gap). Re-read the clip width after each drag: the new width ÷ PX is the clip's new length. Seen live on 2026-12-18: at about 80.7 px/s, dragging a 5 s clip's right edge 24 px left cut 0.3 s, and the trim carried into the export.

### Fallback (can't judge media)
If audio or motion cannot be inspected, these default amounts are estimates only. They are set so they never cut into a line: the first word lands about 0.3–0.5 s in, and every line ends by second 4.

| Clip | Remove start | Remove end | Result |
|---|---|---|---|
| 4 s, no dialogue | 0.5 s = 0.5 × PX | 1.0 s = 1.0 × PX | 2.5 s |
| 5 s, dialogue | 0.3 s = 0.3 × PX | 0.9 s = 0.9 × PX | 3.8 s |

Never go below 1.5 s (1.5 × PX) and never above 4 s. Because they protect the words, blind trims run a little long: a 45 s drama with 9 dialogue and 6 silent shots lands at about 49 s (9 × 3.8 + 6 × 2.5 = 49.2 s) instead of 45. Record every approximate trim in the ledger and say in the delivery that trimming and playback were approximate, not verified. If precise trimming cannot be done safely, keep the clips untrimmed and ask the user to take over the editor for that step.

### Final pass
Click **Auto Align Clips**, play from 0:00, and confirm there are no black frames, no gaps and no frozen holds.

## 7. Worked example: a 45 s target with 15 shots

| Shot | Type | Generated | Head cut | Tail cut | Final |
|---|---|---|---|---|---|
| S01 | hook, dialogue | 5.0 | 0.2 | 0.8 | 4.0 |
| S02 | action | 4.0 | 0.5 | 0.9 | 2.6 |
| S03 | dialogue | 5.0 | 0.3 | 1.4 | 3.3 |
| S04 | action | 4.0 | 0.4 | 0.8 | 2.8 |
| S05 | dialogue | 5.0 | 0.3 | 1.5 | 3.2 |
| S06 | dialogue | 5.0 | 0.2 | 1.6 | 3.2 |
| S07 | action | 4.0 | 0.6 | 0.9 | 2.5 |
| S08 | dialogue | 5.0 | 0.3 | 1.5 | 3.2 |
| S09 | action | 4.0 | 0.5 | 0.7 | 2.8 |
| S10 | dialogue | 5.0 | 0.3 | 1.5 | 3.2 |
| S11 | twist, action | 4.0 | 0.3 | 0.7 | 3.0 |
| S12 | dialogue | 5.0 | 0.2 | 1.6 | 3.2 |
| S13 | action | 4.0 | 0.5 | 0.8 | 2.7 |
| S14 | dialogue | 5.0 | 0.3 | 1.5 | 3.2 |
| S15 | payoff, dialogue | 5.0 | 0.2 | 0.8 | 4.0 |
| **Total** | | **69.0** | | | **46.9** |

About a third of the generated footage is dead air. Cutting it is what makes the drama feel fast.
