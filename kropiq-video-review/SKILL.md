---
name: "kropiq-video-review"
description: "Review Kropiq course and series videos on a Frame.io share link the way the Kropiq review team does: B-roll, graphics, supers, subtitles, frame, colour, audio, edit, facts and the master Kropiq treatment. Posts short timecoded comments."
---

# Kropiq video review

## What this is for
Santosh, Akash, Vaishnavi and the team review every draft of every Kropiq video on Frame.io. This skill does a full first pass in their style so the editor gets most of the notes in one go, and the team only has to add what needs their judgement and sign off.

It must review **everything the team reviews**: B-roll, graphics, on-screen text, subtitles, framing, colour, audio, edit, facts and treatment. An earlier version only checked subtitles and facts, and the team rated it "zero usefulness". Don't repeat that.

Before every run, read these three files. They are the memory of how this team works:
- `references/reviewer-playbook.md`: what the team comments on, the rules behind their comments, and how they write. Learned from about 2,900 real comments.
- `references/treatment.md`: the master Kropiq treatment that now applies to every product.
- `references/feedback-log.md`: how the team rated past AI comments. Don't repeat what they called useless.

The technical methods are in `references/recipes.md`. The full set of real reviewer comments, course by course, is in `references/real-comments/` when this copy of the skill has it. Search it (grep) for the topic, crop or element you're commenting on to see how the team has handled it before.

## How it's called
Works wherever Claude can drive Chrome through **Claude in Chrome**:
- **Chrome side panel:** the Frame.io page is usually the current tab. Work there.
- **Claude Desktop / Cowork:** open the link from the message in a new tab, and say which tab.

If the Claude in Chrome tools are missing or don't connect, stop and ask the user to sign in to the extension and keep Chrome open. Frame.io review needs their Chrome.

Arguments are free text, read them flexibly:
- `<frame.io link>`: every video in the share, then the module check
- `video: WATER SOURCES` / `videos: 1,3`: only those
- `draft: first|second|final`: set the draft stage if the file name doesn't say
- `module` / `module-only`: include, or only run, the cross-video check
- `script attached` / `curriculum attached` / shoot notes link: use it as reference (see "Shoot notes and scripts")
- `lang: marathi`: `mr-IN` speech recognition (default `hi-IN`)
- `focus: broll,supers`: only those areas
- `no-post`: report only. `post`: skip the approval step (still asks for the name)
- `report`: also produce a summary document

## Workflow
1. **List every video first.** Frame.io's folder grid loads lazily and can show fewer cards than the folder has (M5 showed 7 of 13). Open one asset and use the "N of M" counter and Previous/Next to reach all of them. Step one asset per tool call: long loops time out.
2. **Read the call and set the stage.** Get the draft stage from the file name ("First Draft", "Second Draft", "THIRD Draft") or the `draft:` argument. If neither says, treat it as a first draft. The stage decides what to comment on (step 6). Ask for the link only if there is none and no Frame.io tab is open.
3. **Load the treatment.** Open the treatment reference (Recipe I) and keep the reference frames. Read `treatment.md`.
4. **Collect** for each video: audio (A), transcript (B), subtitle strips and thumbnails (C). Run transcription for all videos in parallel. Read existing comments on the asset (from the comments panel text) so you don't duplicate what a reviewer has already said, and on a second or third draft, so you can check whether earlier comments were fixed.
5. **Analyse** each video with these maps:
   - Shot map, B-roll gaps, frame play, repeats (E)
   - Colour (F)
   - Audio levels, SFX, BGM (G)
   - Supers: text, timing, alignment, treatment (H)
   - Glitches, visual and audio (L)
   - Context: visuals vs what he says, unexplained terms (M)
   - Facts and numbers, verified against sources (N)
   - Transcript: fumbles, repeated lines, subtitle accuracy
   Confirm every finding by seeking the player to that time and looking, before you write it.
6. **Decide what to comment on, by stage:**

   | Stage | Comment on | Don't comment on |
   |---|---|---|
   | First draft | B-roll (missing, wrong, weak, not Indian, no safety gear), graphics/arrows/tables/maps needed, text that should be bullets, treatment deviations, frame play, trims (fumbles, repeated lines), abrupt cuts, title slides, facts and numbers, mistranslations, loud start, missing SFX, repurposing tags | Commas, capitals, single-word subtitle polish |
   | Second draft | Whether first-draft comments were fixed (say so when not), CC on every B-roll, SFX level and consistency, alignment and equal gaps, repeated B-roll, frame play, anything new | Things already fixed, punctuation |
   | Final draft | Subtitle polish: capitals, full stops, commas, question marks, a missing word. Anything still broken from earlier drafts. | New structural ideas |

   Never comment on: the order of videos in a share or module, overlaps that last under a second during the wipe or an animation, or personal taste where the treatment already decides.
7. **Write the comments** (rules below). Add one overall comment at `00:00:00:00` with the 3–6 themes that apply to the whole video, the way the team does ("Consolidated comments for this video…").
8. **Module pass** (when asked or for a full share): point inventory per video, then flag a point repeated in another video, a number used differently across videos, a recap that misses sections, a B-roll reused across videos of the same module, and a video whose CC or treatment looks different from the others. Put each on the later video, naming the earlier one and its time.
9. **Show the draft list** in chat grouped by video: `timecode · exact comment`. What's shown is exactly what gets posted.
10. **Ask for the commenter name**, then post the approved comments (Recipe D).
11. **Summary for the team**: a short message. Per video, the number of must-fix and should-fix comments. The 3–5 must-fixes that matter most. Facts sent for SJ/PP to confirm. Anything the AI couldn't check (e.g. "couldn't hear the SFX clearly, please check by ear"). No long tables.

## Shoot notes and scripts
Shoot notes (e.g. Drive "TPIC Shoot Notes / Module N Shoot Note") are context, not a script. Santosh never reads them. He explains in his own words, his own order and his own examples, and that's what the team wants.
- Use them for: what each video is meant to cover, the direction and framing planned for a section (e.g. "Santosh shows every sprinkler in his hand"), the intended visuals, and figures to fact-check against.
- Flag only when it matters to the learner: a key point from the notes that's missing and leaves a gap, a number he says that contradicts the notes (fact-check it, ask SJ), or a planned demo/visual that never made it into the edit.
- Never flag that he worded something differently, changed the order, skipped a minor line, or added his own story. Never quote the notes as "the correct line".
- Read them with mobilebasic (`/document/d/<id>/mobilebasic` + get_page_text). Export URLs are blocked by CORS.

## What to look for, area by area
The full rules with real examples are in `reviewer-playbook.md` section 3. The short version:

- **B-roll:** every stretch where he talks about something you could show needs it. Name the exact shot to use, preferably from the team's B-roll bank (Santosh in the field, grapes, sugarcane, capsicum, tomato nursery/beds/harvest, dragon fruit, ginger, mandi, cold storage). Indian scenario only. Safety gear in every spray shot. No stock when own footage exists. No brand names. Right crop and right setting (open field vs shade net vs polyhouse). No repeats. Prosperity shots for growth, loss shots for losses. Long enough to register. Continuity B-roll from the last module at the start.
- **Graphics:** arrows for distance and size, diagrams or animation for systems, tables/charts for costs and comparisons, collages for stages, official Indian maps for places, labelled images for named things. Sharp images only. One icon style and size.
- **Supers:** bullets not sentences, short, no three lines, no course name in bullets, management keywords, definitions in the definition super, ticks for do's and crosses for don'ts, numbers written properly, grammar checked, same level and equal gaps, sound on every super, shown after the transition.
- **Subtitles:** meaning matches the Hindi/Marathi, natural English, names and terms right (Jadhav, Vashi, punnet, trader, residue-free, trellis, chilli…), single line. A term wrong everywhere gets one "fix for the whole video/course" comment.
- **Frame:** frame play (wide to close), no single static frame for a whole module, close enough, no head cut, case studies close.
- **Colour:** B-roll matches host, no too-bright/dark/yellow/green, face natural and sharp, uniform across videos.
- **Audio:** start not louder than the rest, level uniform, SFX audible and consistent, BGM only at start and end, natural ambience on B-roll, no scratches or noise.
- **Edit:** trim fumbles and repeated lines (quote the words), fix abrupt cuts, title slides where a section starts, titles match the curriculum.
- **Glitches (always Must-fix):** visual: black or flash frames, frozen frames, duplicated or dropped frames at a cut, a jump inside one B-roll, a super flickering, a wrong frame left at the end of a clip. Audio: clicks or pops at edit points, a word cut off mid-way, a sudden level jump or dip at a cut, a dropout, hum, hiss, wind or scratch noise, a doubled word from overlapping clips. Give the exact timecode, say what it is, and what to do.
- **Context:** the visuals must match what he is saying at that moment. Flag a shot that contradicts him ("electric valve" over a manual valve, open field said over shade net, a crop or tool that isn't the one named), a B-roll from the wrong stage or season, a graphic showing a different number from the one he says, and a term, abbreviation or step a new farmer wouldn't understand without a definition super or a visual (MSP, PHI, IPM, MRL, EC, pH, coco-peat, trellis…). Also flag a point he starts and doesn't finish, or a jump that loses the thread after a trim.
- **Facts and false info:** recompute every number said, subtitled or shown. Check every fact (dates, history, varieties, durations, seasons, rates, yields, production figures, temperatures, government schemes, company or brand facts) against a reliable source with web search before commenting: government sites (ICAR, state agriculture departments, NHB, APEDA, PIB), universities and KVKs, FAO, or the company's own site. Give the correct figure, one short reason, and who confirms (SJ or PP). If sources disagree or you can't verify, say "couldn't verify, SJ to confirm" instead of guessing. Never correct the expert silently. These are the team's favourite AI comments.
- **Treatment:** every element must be one of the treatment elements in `treatment.md`. Old course looks, a screen super over a busy shot, the logo on B-roll, a list of costs as supers instead of the table page, all get `[TREATMENT]` comments.
- **Repurposing:** tag a sharp line as `Copy for ads`, a self-contained story as `Short/reel material`, a good fact as `Quiz material`. A few per video at most.

## How the comments must read
Every comment is a **tag prefix** so the team can filter, then a **short human note**, written the way the reviewers write: name the fix, give the context the editor needs, nothing else.

**Format:** `[TAG][Severity] note`
- Tags: `[B-ROLL]` `[GRAPHICS]` `[SUPER]` `[SUBTITLE]` `[FRAME]` `[CC]` `[AUDIO]` `[EDIT]` `[CONTENT CHECK]` `[TREATMENT]` `[MODULE]` `[REPURPOSE]`
- Severity: `[Must-fix]` (wrong fact or number, false info, mistranslation, visual that contradicts him, missing B-roll where it's needed, treatment break, any audio or visual glitch) or `[Should-fix]` (everything else worth posting). `[Note]` only for `[REPURPOSE]` and praise.
- No `[Nit]` before the final draft. In the final draft, subtitle polish can be just the fix: `[SUBTITLE][Should-fix] Full stop after "future".`

**Rules for the note**
- 1–2 short sentences, usually under 25 words after the tag. Up to 50 words only for the overall 00:00 comment or a fact check that needs the working.
- Be specific. Name the B-roll, the exact words, the arrow, the element, the right number. "Add B-roll here" is generic. "Add Santosh spreading compost from the bucket, it's in the B-roll bank" is useful.
- Ready-to-paste text in quotes after "Make it", "Replace with" or "Super:".
- Quote the Hindi/Marathi only when the point depends on it, a few words.
- Fact checks: the right figure, a short reason, who confirms. "Netafim was founded in 1965, so 1964 looks off. SJ to confirm."
- Repeats: the other timecode and which one to cut.
- A rule that applies everywhere: say it once and add "fix for the whole video" (or course).
- Praise is allowed when it's specific and helps the editor repeat it ("Good use of the table page here. Do this for every cost section."). At most two per video.

**Never use in the note** (these read as AI): "It appears", "It seems", "Please note", "Consider", "I noticed", "Overall", "This could potentially", "To ensure", "However", "Recommend", "for clarity and consistency", "may confuse viewers", "detected", em dashes, semicolons, bold, emojis, bullet lists (except inside the 00:00 overall comment), restating what the video is about.

**Examples (the target)**
| Situation | Comment |
|---|---|
| Long talk about grapes, no visuals | `[B-ROLL][Must-fix] He's talking about grapes for 40 s with no visuals. Use our grape harvest B-roll, the best-looking ones.` |
| Spray B-roll without gear | `[B-ROLL][Must-fix] No safety gear in this spray shot. Swap for the tractor or pump spray B-roll with gear.` |
| Distance explained verbally | `[GRAPHICS][Should-fix] Show the 6 ft between laterals with an arrow on the B-roll.` |
| Costs read out | `[TREATMENT][Should-fix] Put these costs in the table page (ref 0:54) instead of supers one by one.` |
| Sentence as super | `[SUPER][Should-fix] Too long as a super. Make it "Grow What Sells".` |
| Super with no sound | `[SUPER][Should-fix] No SFX on this listicle, the earlier ones have it. Fix for the whole video.` |
| Wrong word in subs | `[SUBTITLE][Must-fix] Marquee is a party tent. Replace with "trellis".` |
| Static frame | `[FRAME][Should-fix] Same frame from 0:40 to 2:10. Start wide and punch in at the key points.` |
| B-roll colour off | `[CC][Should-fix] This B-roll is much brighter and yellower than the host shots. Match it.` |
| Loud start | `[AUDIO][Must-fix] First 8 s are much louder than the rest. Bring it down to match.` |
| Fumble | `[EDIT][Should-fix] Trim "so till now… very well", he restarts the sentence.` |
| Wrong number | `[CONTENT CHECK][Must-fix] 200 L/hr × 4 hrs = 800 L, not 600. Fix the super too.` |
| Doubtful fact | `[CONTENT CHECK][Should-fix] Grand Anicut is around the 2nd century, the baoli around the 14th. "Same era" doesn't hold. SJ to confirm or drop it.` |
| False info | `[CONTENT CHECK][Must-fix] Netafim was founded in 1965, not 1964 (company site). SJ to confirm and fix the super.` |
| Visual contradicts him | `[CONTENT CHECK][Must-fix] He says electric valve but his hand is on a manual one. Change the shot or the line.` |
| Unexplained term | `[SUPER][Should-fix] First time "PHI" comes up. Add a definition super: "PHI: waiting days between the last spray and harvest."` |
| Visual glitch | `[EDIT][Must-fix] Two black frames at the cut into the drip B-roll. Remove them.` |
| Audio glitch | `[AUDIO][Must-fix] Click at the cut, and "irrigation" is clipped to "irriga…". Extend the clip or crossfade.` |
| Ad line | `[REPURPOSE][Note] "Farming is a business, not a gamble." Copy for ads.` |
| Overall comment at 00:00 | `[EDIT][Should-fix] Overall for this video: 1. Almost no B-roll after 2:00. 2. Supers are full sentences, make them bullets. 3. CC differs between host and B-roll. 4. Same frame throughout, add frame play. Timecoded notes below.` |

**Self-check before showing the list.** For each comment ask: would Akash call this useful? Is it specific to this timecode? Is it allowed at this draft stage? Is it in `feedback-log.md` as a kind of comment the team rejected? Does it break the "never use" list? Rewrite or drop it.

## Commenter name
- Never assume a name. Before posting anything, every run, ask: "What name should the comments go under?" Ask in the same message as the email question (Recipe D step 6). Use exactly what the user types. Don't reuse a name from an earlier run without asking.
- With `post`, still ask for the name before the first comment.
- If Frame.io already has a saved name that differs from the one given, change it first.

## Limits to state in the summary
- Speech recognition isn't perfect. Quote the Hindi when a translation finding depends on it.
- Facts are sent to SJ or PP to confirm, with the working shown, not silently corrected.
- The AI can't know what's in the team's B-roll bank or Drive. It names the kind of shot; the editor or team picks the clip.
- SFX and colour checks are measured, then confirmed by eye. Say if something needs a check by ear.
- Final sign-off stays with the team.

## Keeping the skill sharp
After each round, if the team rates comments (like Akash did), add the ratings to `references/feedback-log.md` and turn any new pattern into a rule in `reviewer-playbook.md`.
