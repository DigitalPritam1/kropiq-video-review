---
name: "kropiq-video-review"
description: "Review Kropiq/Indian Farmer course videos on a Frame.io share link and post timecoded comments: subtitles, numbers, repetition, accuracy, then module-level overlap."
---

# Kropiq course video review (AI first pass)

## Why this exists
Today Vaishnavi, Akash and Santosh each review every video from start to finish: subtitles, bullets, wording, pacing, continuity, CC, audio, B-roll, transitions, plus whether the content is right (repeats, fumbles, wrong facts, wrong calculations). That costs the whole team a lot of time.

The AI takes over about 70–80% of that: the **text, numbers and content** checks. The human reviewers then only check what needs a human eye. No custom tools are built; everything runs with Claude in Chrome on the Frame.io share page.

## Who checks what

**AI (this skill) — focus here**
1. **Subtitles, bullets and on-screen text vs Kropiq style**
   - Translation accuracy against the spoken Hindi/Marathi (meaning, not word-for-word).
   - Spelling, grammar, punctuation, sentences that start lowercase because a word was dropped ("first was choosing…").
   - Numbers in subtitles must match the audio AND the graphic/poster on screen.
   - House style consistency across videos (see Style reference). Flag a video whose subtitle font or style differs from the others.
   - Lower-thirds or title boxes that cover the subtitle line; subtitles that are hard to read over busy or white backgrounds.
2. **Calculations, tables, numbers**
   - Recompute every calculation said, subtitled or shown (percentages, flow rates, acreage, cost, yield, profit).
   - Check that percentage breakdowns add up to 100%.
   - Check units (L/hr, HP, inch, feet, acre, ₹/kg) and that a table matches what is said.
   - Sense-check claims against a known source. Do not "correct" the expert: flag them as CONTENT CHECK for the subject expert, and show the working.
3. **Repetition and flow**
   - Within a video: the same point made twice (e.g., at 4:00 and again at 7:00). Give both timecodes and suggest which one to trim.
   - Fumbles, restarts and filler the editor left in (look for duplicated phrases in the transcript).
4. **Accuracy and context**
   - Wrong statements, claims that contradict the visuals (e.g., "electric valve" over a manual valve), and missing or unclear explanations.
5. **Module level (after all videos in a module are done)**
   - Build a point inventory per video (timecode → point → numbers used).
   - Cross-compare the videos. Flag a point repeated in another video of the module (e.g., 1.2 vs 1.4), the same figure used inconsistently or wrongly across videos, and a recap that leaves out sections.
   - If the module script is provided, compare each video against it: points missed, points added, order changes.
   - Course level (all modules) is the long-term goal; same method, run once all modules exist.
6. **Technical red flags only** — report, don't deep-review: broken or missing audio, clipping (peaks ≥ -1 dBFS), long silences, missing intro or end card.

**Humans (Vaishnavi / Akash / Santosh) — leave to them, mention in the summary only**
- B-roll choice and quality, overall packaging and feel, pacing and audio feel, whether CC is present and enabled, final sign-off.

## Comment format
- Post as **Pritam AI**, one comment per issue, pinned to the exact timecode.
- Start each comment with a tag so humans can filter: `[SUBTITLE]` `[NUMBERS]` `[REPEAT]` `[CONTENT CHECK]` `[GRAPHICS]` `[AUDIO-TECH]` `[MODULE]`, plus a severity: **Must-fix** (wrong fact or number, mistranslation, broken audio), **Should-fix** (readability, clash, repeat), **Nit**.
- Structure: what's wrong → evidence (what the audio, poster or subtitle says) → suggested fix with ready-to-paste text.
- Example: `[SUBTITLE][Must-fix] The audio says this 1% is salty water (खारा पानी); the subtitle says "freshwater". Poster: Saltwater lakes 0.9%. Fix: "Around 1% is salty water in inland lakes and ponds, which we can't use."`
- Module-level findings go on the later video, and the comment names the earlier video and its timecode.

## Where it runs and how it's called
Works anywhere Claude can drive Chrome through the **Claude in Chrome** extension:
- **Claude in Chrome side panel** — the Frame.io page is usually the current tab. Work in that tab.
- **Claude Desktop (Cowork)** — the link comes in the message. Open it in a new Chrome tab with the Claude in Chrome tools, and tell the user the tab's title.

If the Claude in Chrome tools are missing or don't connect, stop and tell the user to install or sign in to the extension and keep Chrome open. Don't try another browser; Frame.io review needs the user's Chrome.

Typical calls (the arguments are free text; read them flexibly):
- `/kropiq-video-review <frame.io link>` → every video in the share, then the module check
- `/kropiq-video-review <link> video: WATER SOURCES` → that video only
- `/kropiq-video-review <link> videos: 1,3` → those positions in the share list
- `/kropiq-video-review <link> module` / `module-only` → the full review with the module check, or only the cross-video module check
- `... script attached` → compare against the attached module script
- `... lang: marathi` → `mr-IN` speech recognition (default `hi-IN`)
- `... post` → post without showing the list first (default: show the list, then post on approval)
- `... no-post` → report only, nothing posted on Frame.io
- `... focus: subtitles,numbers` → only those checks
- `... report` → also produce a summary document of all findings

## Workflow
1. **Read the call; ask only what's missing.** If a link and scope were given, start. If there's no link and no Frame.io tab open, ask for the link. Ask about a module script only for a module review. Default to showing the comment list before posting.
2. **Collect audio** for each asset (see Recipes A–B). Run transcription for all videos in parallel; it runs in real time and is silent.
3. **Collect visuals** (Recipe C): subtitle strips and thumbnails, viewed as contact-sheet screenshots.
4. **Review** each video against the AI checklist. Zoom into the real frame (seek the player) to confirm anything before reporting it.
5. **Module pass**: point inventory → cross-video repeats and inconsistencies → compare against the script if provided.
6. **Show the draft comment list** in chat, grouped by video, then post the approved comments (Recipe D).
7. **Summary for humans**: counts by tag and severity, top must-fixes, module-level findings, and the human-only checks still pending.

## Recipes (Claude in Chrome on the Frame.io share page)

### Gotchas learned
- The `video_h264_180.mp4` proxy has **no audio**. Audio is HLS on `sahls.frame.io` (`aac_cha2`).
- The cloud workspace cannot reach frame.io, and signed URLs are blocked from tool output. Keep everything **inside the page JS**.
- `javascript_tool` fails if a script awaits `video.play()` or runs long. Start async work without awaiting, store results on `window`, then poll in short calls (`await sleep(≤25s)`).
- `javascript_tool` output truncates at about 1,200 chars. Read long text in `slice()` chunks.
- The asset page is a single-page app, so `window` globals survive moving between assets with the `[aria-label="Next asset"]` / `[aria-label="Previous asset"]` buttons.
- Raise the timing buffer first: `performance.setResourceTimingBufferSize(2000)`.

### A. Get each asset's audio
On each asset page, after about 4 s, find the HLS token base for that asset and keep it:
```js
const n = performance.getEntriesByType('resource').map(e=>e.name)
  .find(n=>n.includes('sahls') && n.includes('/token/') && !Object.values(_bases).some(b=>n.startsWith(b)));
_bases[shortTitle] = n.match(/^(.*\/token\/[^/]+)/)[1];
```
Then fetch `base + '/aac_cha2/media-aud.m3u8'`, `init.mp4` and every `N.m4s` (batches of 6–8, retry each up to 4 times). Join them into one Blob, run `AudioContext.decodeAudioData`, and store the AudioBuffer.

Audio stats: per-second RMS and peak (dBFS) on the L+R mix. Flag peaks ≥ -1 dBFS, sample values >1.0 (corrupt), runs of silence below -45 dBFS in the middle of speech, and an L/R imbalance >3 dB. If the decoded audio is garbage, confirm in the real player (captureStream + AnalyserNode for a few seconds) before reporting it as broken.

### B. Transcribe (Chrome speech recognition, silent, in parallel)
For each buffer: `src = ctx.createBufferSource(); dest = ctx.createMediaStreamDestination(); src.connect(dest)` (do not connect to speakers). Then:
```js
const r = new (window.SpeechRecognition||webkitSpeechRecognition)();
r.lang='hi-IN'; r.continuous=true; r.interimResults=true;
r.start(dest.stream.getAudioTracks()[0]); src.start();
```
- Record finals with timestamps measured from `ctx.currentTime`.
- On `onend`, if not finished, push any partial interim and start a new recognizer.
- Finals arrive in long chunks of about 60 s; get finer timing from the subtitle strips.
- A gap (recognizer dropped) is possible. Fall back to the subtitles for that range and say so.
- Use `mr-IN` for Marathi videos.

### C. Visual sampling
Player = the visible `video` whose `src` starts with `blob:https://next.frame.io` (`getBoundingClientRect().width > 100`).
- Seek in 1.5 s steps (wait for `seeked` plus 60 ms).
- Crop the subtitle band (y 88.5%–98.5% of the frame) to a 1040 px wide canvas. Keep a crop only when a 160×14 grayscale diff from the previous one is > 6.
- Thumbnails: 344 px wide every 10–12 s, plus on a scene change (32×18 diff > 25, at least 2.5 s apart).
- Show a fixed overlay `div` (z-index max, dark background) with time labels: 26 strips per page (2 columns × 520 px) or 9 thumbnails per page. Screenshot strips at scale 0.85 and thumbnails at 0.55–0.6.
- Remove the overlay when done.
- Two-line subtitles get cut at the top of the band; seek the player and zoom to read them fully.

### D. Post comments on Frame.io
1. Open the comments panel (right-side panel icon, top right).
2. For each comment: set `player.currentTime = t` via JS, wait 1 s, **click the player timecode display** (bottom centre, about 246,692 in the narrow layout) and press Escape. This makes Frame.io pick up the new time.
3. Click the "Leave your comment…" box. Zoom in to **check the timecode chip matches**.
4. Type the comment, then take a screenshot to find the send button (it moves as the text box grows) and click it.
5. If a draft picked up the wrong timecode, clear it with cmd+a, then BackSpace (ctrl+a does not work there).
6. The first post asks for a name and email, and Save accepts Adobe's Terms. Name = **Pritam AI**. **Ask the user** which email to use and get their OK on the terms before clicking Save.
7. At the end, count the posted comments from `document.body.innerText` (look for `#N` and the number of "Pritam AI" entries).

## Style reference (observed in Module 1 — confirm with the team and replace with the official Kropiq style guide)
- Subtitles: white, rounded sans (Poppins-style) with soft shadow, centred, at most 2 lines. *Blind Spots used a monospace font — inconsistent.*
- Lower-thirds and key-point boxes: purple box, thin orange border, white UPPERCASE text, placed above the subtitle line without touching it.
- Kropiq logo top-right throughout; orange-arrow intro → Kropiq logo card at the start; Kropiq logo end card on purple.
- Numbers: % with no space (1.5%), thousands separators (50,000 liters), HP for motors, ₹ for money.
- Facts reused across modules (e.g., usable water %, the UN/FAO 2050 food figure) must be the same everywhere and match a cited source.

## Limits to state in the summary
- Speech recognition is good but not perfect; quote the Hindi when a translation finding depends on it.
- Facts and figures are flagged for the subject expert with the working shown, not silently corrected.
- B-roll, packaging, pacing feel and CC presence remain human checks.