# Technical recipes (Claude in Chrome on the Frame.io share page)

These are the working methods for getting audio, transcripts, frames and comments in and out of Frame.io. SKILL.md says when to use each.

## Gotchas learned
- The `video_h264_180.mp4` proxy has **no audio**. Audio is HLS on `sahls.frame.io` (`aac_cha2`).
- The cloud workspace cannot reach frame.io, and signed URLs are blocked from tool output. Keep everything **inside the page JS**.
- `javascript_tool` fails if a script awaits `video.play()` or runs long. Start async work without awaiting, store results on `window`, then poll in short calls (`await sleep(≤25s)`).
- `javascript_tool` output truncates at about 1,200 chars. Read long text in `slice()` chunks.
- The asset page is a single-page app, so `window` globals survive moving between assets with the `[aria-label="Next asset"]` / `[aria-label="Previous asset"]` buttons.
- Raise the timing buffer first: `performance.setResourceTimingBufferSize(2000)`.

## A. Get each asset's audio
On each asset page, after about 4 s, find the HLS token base for that asset and keep it:
```js
const n = performance.getEntriesByType('resource').map(e=>e.name)
  .find(n=>n.includes('sahls') && n.includes('/token/') && !Object.values(_bases).some(b=>n.startsWith(b)));
_bases[shortTitle] = n.match(/^(.*\/token\/[^/]+)/)[1];
```
Then fetch `base + '/aac_cha2/media-aud.m3u8'`, `init.mp4` and every `N.m4s` (batches of 6–8, retry each up to 4 times). Join them into one Blob, run `AudioContext.decodeAudioData`, and store the AudioBuffer.

Audio stats: per-second RMS and peak (dBFS) on the L+R mix. Flag peaks ≥ -1 dBFS, sample values >1.0 (corrupt), runs of silence below -45 dBFS in the middle of speech, and an L/R imbalance >3 dB. If the decoded audio is garbage, confirm in the real player (captureStream + AnalyserNode for a few seconds) before reporting it as broken.

## B. Transcribe (Chrome speech recognition, silent, in parallel)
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

## C. Visual sampling
Player = the visible `video` whose `src` starts with `blob:https://next.frame.io` (`getBoundingClientRect().width > 100`).
- Seek in 1.5 s steps (wait for `seeked` plus 60 ms).
- Crop the subtitle band (y 88.5%–98.5% of the frame) to a 1040 px wide canvas. Keep a crop only when a 160×14 grayscale diff from the previous one is > 6.
- Thumbnails: 344 px wide every 10–12 s, plus on a scene change (32×18 diff > 25, at least 2.5 s apart).
- Show a fixed overlay `div` (z-index max, dark background) with time labels: 26 strips per page (2 columns × 520 px) or 9 thumbnails per page. Screenshot strips at scale 0.85 and thumbnails at 0.55–0.6.
- Remove the overlay when done.
- Two-line subtitles get cut at the top of the band; seek the player and zoom to read them fully.

## D. Post comments on Frame.io
1. Open the comments panel (right-side panel icon, top right).
2. For each comment: set `player.currentTime = t` via JS, wait 1 s, **click the player timecode display** (bottom centre, about 246,692 in the narrow layout) and press Escape. This makes Frame.io pick up the new time.
3. Click the "Leave your comment…" box. Zoom in to **check the timecode chip matches**.
4. Type the comment, then take a screenshot to find the send button (it moves as the text box grows) and click it.
5. If a draft picked up the wrong timecode, clear it with cmd+a, then BackSpace (ctrl+a does not work there).
6. The first post asks for a name and email, and Save accepts Adobe's Terms. **Ask the user** in one message for the commenter name and email, and get their OK on the terms, before clicking Save. Enter the name exactly as given.
7. At the end, count the posted comments from `document.body.innerText` (look for `#N` and the number of entries under the commenter name used).


## E. Shot map (host vs B-roll vs page), for B-roll and frame checks
Build this once per video from the Recipe C thumbnails, every 1–2 s.
- For each sample, label it: `host` (Santosh/host on camera), `broll` (full-screen footage), `card` (B-roll card or image on the purple page), `table` (table/infographic page), `title` (intro, title slide, outro). Look at the contact sheets to label; don't guess from pixels alone.
- Merge equal labels into runs: `0:06–0:52 host`, `0:52–0:58 table`…
- **B-roll gaps:** any `host` run longer than about 20–25 s while he is describing something visual (a crop, a tool, a place, a process, a number) is a candidate. Check the transcript for that range and name what to show.
- **Frame play:** inside long `host` runs, compare the host's face box size between samples. If the framing never changes for 60 s or more, flag "single frame, no frame play". If the opening shot is already tight, flag "establish wide first, then punch in".
- **Repeated B-roll:** compare `broll` thumbnails (32×18 grayscale diff < 8) across the video. Same shot twice → `[B-ROLL] repeated`.
- **Head cut / framing:** zoom in on a few host frames. Flag a cut-off head, too much empty space below the host, or a frame much wider than the rest.

## F. Colour check
On the same thumbnails, per run compute mean luminance, mean saturation and the R–B balance (draw to a 64×36 canvas and average).
- Compare each `broll` run to the median `host` values. Flag a run that is clearly off (luminance ±18%, saturation ±25%, or an obvious yellow/green cast), and confirm by looking at the frame before commenting.
- Flag a host run whose face looks soft or oversaturated compared to the rest of the video.
- Compare the first host shot across videos of the same module; flag a video whose look is clearly different.

## G. Audio levels, SFX and BGM
From the decoded AudioBuffer (Recipe A):
- **Loud start:** mean RMS of the first 10 s vs the median of the rest. More than 3 dB louder → flag at 00:00.
- **Uneven level:** 10 s windows of speech that differ from the median by more than 4 dB.
- **SFX on supers:** for each super/listicle item appearance time (from Recipe C strips/thumbnails), look for a short transient in the 300 ms around it (peak at least 6 dB above the surrounding 1 s of speech RMS). Missing on some supers but not others → "SFX inconsistent". Present but under 3 dB above speech → "SFX too low".
- **BGM:** non-speech energy in the 7–8 s after the title and the last 5 s. Music audible under speech in the middle → "BGM should drop out after the first 7–8 s".
- Clipping, silence and L/R balance as in Recipe A.

## H. Supers and text timing
From the Recipe C thumbnails at 0.5 s steps around each super:
- Read each super in full (zoom). Record its text, type (listicle, single, double, definition, screen super, item), and on/off times.
- Flag: full sentences instead of bullets, three lines, wording that repeats the course name, wrong tick/cross for a do/don't, numbers not written properly.
- Flag a super that appears during the orange wipe or before its B-roll. Flag bullets in one list that sit at different heights, or a super that stays after the others leave.
- Compare each element to `treatment.md`. Anything that isn't one of the treatment elements, or uses an old course look, is a `[TREATMENT]` comment.

## I. Comparing against the treatment video
At the start of a run, open https://f.io/nG5bv4rg in a second tab. Capture full-resolution frames at the reference times in `treatment.md` (logo 0:01, title 0:05, step listicle 0:12, do's 0:18, item supers 0:32, single super 0:36, definition 0:44, screen super 0:49, table 0:55, B-roll card 1:04, image cards 1:06, outro 1:14) and keep them on `window` for side-by-side comparison with the video under review. Close the tab at the end.

## J. Reading existing comments on an asset
Open the comments panel and read it with `get_page_text`: each comment shows as name, age, `#N`, timecode, text. Use this to skip anything a reviewer already said, and on second or third drafts to check whether earlier notes were fixed (seek to each old timecode and look).

## K. Learning from new comment exports in Drive
The team keeps Frame.io comment exports as `.txt` files in Drive (folder "Frame.io_Comments_15_projects", one sub-folder per course). To read many at once in Chrome:
- Open the course folder, collect each file's `data-id` from the list into `localStorage` (output of IDs is blocked, so keep them in the page).
- On any `drive.google.com` page, load each file's `/file/d/<id>/preview` in a hidden same-origin iframe, wait until its `body.innerText` stops growing, and store the text on `window`.
- Strip URLs and `?&=` characters, put the combined text in a full-page `<article>`, and read it with `get_page_text` (about 40,000 characters per read).
Then add new patterns to `reviewer-playbook.md`.

## L. Glitch detection (visual and audio)
**Visual**, from the player at 0.1–0.2 s steps around every cut (cuts = big 32×18 diff between neighbouring samples in Recipe C), plus a full pass at 0.5 s:
- Black or flash frame: mean luminance under 4% or over 96% for one or two samples that differ from both sides.
- Frozen frame: identical frames (64×36 diff < 1) for more than 1 s while the audio has speech and the shot should be moving.
- Jump inside a B-roll: a big diff between two samples with no cut expected (same shot before and after).
- Duplicated or dropped frames: two identical samples followed by a large jump.
- Flickering or popping super: a super present, absent, present within 0.5 s.
Seek to each candidate and look before reporting it.

**Audio**, on the decoded buffer:
- Click or pop: a sample-to-sample jump larger than 0.3 (full scale 1.0) or a 1–5 ms spike 12 dB above the surrounding 50 ms. Check especially within 100 ms of every cut.
- Cut-off word: speech energy ending abruptly (RMS dropping over 20 dB in under 10 ms) exactly at a cut, or the transcript showing half a word there.
- Level jump or dip at a cut: the 1 s RMS before and after a cut differs by more than 4 dB while he's still talking.
- Dropout: under -60 dBFS for 30–500 ms in the middle of speech.
- Noise: in pauses between sentences, a noise floor above -50 dBFS, a steady hum peak at 50/100 Hz (FFT), or hiss above 6 kHz that isn't in other videos of the course.
- Doubled word: the same word twice in the transcript within 0.5 s across a cut.
Listen to the spot in the real player (captureStream + AnalyserNode for a few seconds) before reporting. If you can't be sure, put it in the summary as "please check by ear at 2:14" instead of posting.

## M. Context check
For each 10–15 s of transcript, list what he's talking about (crop, tool, place, stage, number, term), then look at what's on screen at that time (shot map + thumbnails):
- Shot shows something different from what he names → `[CONTENT CHECK][Must-fix]`.
- Wrong setting or stage (open field vs shade net vs polyhouse, nursery vs harvest, season) → `[B-ROLL]`.
- On-screen number differs from the spoken one → `[CONTENT CHECK][Must-fix]`.
- First mention of a technical term, abbreviation or scheme without a definition super or a visual → `[SUPER]` with a ready one-line definition.
- A point he starts and doesn't finish, or a trim that makes the next line not follow → `[EDIT]`.

## N. Fact verification
1. List every factual claim and number from the transcript, supers and graphics (with timecode).
2. Recompute every calculation.
3. For each claim that isn't common knowledge or Santosh's own experience, run a web search and prefer government (ICAR, NHB, APEDA, state agriculture departments, PIB), university/KVK, FAO, or the company's own site.
4. Comment only when the claim is wrong or doubtful. Give the correct figure, the source in a few words, and "SJ to confirm" (or PP for that course).
5. Santosh's own numbers (his costs, his yield, his farm) are not "wrong" when they differ from averages. If they look unusual, ask, don't correct: "Is ₹19 lakh from 2 acres right? Looks high for ginger. SJ to confirm."
