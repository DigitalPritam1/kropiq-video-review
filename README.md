# kropiq-video-review

A Claude skill that reviews Kropiq / Indian Farmer course videos on a Frame.io share link and posts timecoded comments: subtitles, numbers, repetition, accuracy, then module-level overlap.

The skill itself is in [`kropiq-video-review/SKILL.md`](kropiq-video-review/SKILL.md).

## Setup for a new Claude account

- **Claude plan:** a paid one (Pro, Max, Team or Enterprise). Claude in Chrome doesn't work on the Free plan.
- **Settings to turn on:** "Code execution and file creation" and **Skills**. On Team or Enterprise, an admin may need to allow skills first.
- **Chrome:** the latest version, with the Claude in Chrome extension signed in to the same account. Hindi/Marathi transcription uses Chrome's own speech recognition.
- **Nothing else to install:** no Python, no API keys, no other tools.
- **Frame.io:** a share link with commenting turned on, and a team email for the AI comments.

## Install the skill

1. Zip the `kropiq-video-review` folder (the zip must contain the folder with `SKILL.md` inside).
2. In Claude, open **Settings → Capabilities → Skills**, choose **Upload skill**, and pick the zip.

## Claude Desktop vs Claude in Chrome

- **Claude in Chrome:** open the Frame.io page, then run the command. You can leave out the link; Claude uses the page you have open.
- **Claude Desktop:** put the Frame.io link in the command. Claude opens it in a new Chrome tab, so Chrome must be open with the extension signed in.
- If Chrome isn't available, Claude stops and tells you what to fix.

## Example commands

```
/kropiq-video-review https://next.frame.io/share/XXXX
/kropiq-video-review https://next.frame.io/share/XXXX video: WATER SOURCES
/kropiq-video-review https://next.frame.io/share/XXXX videos: 1,3,5
/kropiq-video-review https://next.frame.io/share/XXXX module, script attached
/kropiq-video-review https://next.frame.io/share/XXXX module-only
/kropiq-video-review https://next.frame.io/share/XXXX focus: subtitles,numbers
/kropiq-video-review https://next.frame.io/share/XXXX lang: marathi
/kropiq-video-review https://next.frame.io/share/XXXX no-post report
/kropiq-video-review video: BLIND SPOTS      # in the Chrome side panel, link not needed
```

If typing `/` doesn't list the skill, start your message with "Use the kropiq-video-review skill:" instead.

Claude always shows the comment list before posting anything on Frame.io.

## What it reviews

Everything the team reviews on a draft: B-roll, graphics (arrows, tables, maps), supers, subtitles, framing, colour, audio, edit, facts, and the master Kropiq treatment. It also tags lines that work as ad copy, reels or quiz questions. What it comments on depends on the draft stage: big things on first drafts, fixes and consistency on second drafts, subtitle polish on final drafts.

The skill folder has:
- `SKILL.md`: the workflow and comment rules
- `references/reviewer-playbook.md`: how the team reviews, learned from about 700 real Frame.io comments across How to Start Farming, Tomato, Capsicum and Irrigation
- `references/treatment.md`: the master Kropiq treatment (https://f.io/nG5bv4rg), now used for every product
- `references/feedback-log.md`: the team's ratings of past AI comments
- `references/recipes.md`: the technical methods in Chrome
- `references/real-comments/`: the full raw reviewer comments per course (only in the private copy of the skill, not in this public repo)

## Comment style

Each comment starts with a tag and severity so the team can filter, then a short, specific note in the team's own style. For example:

```
[B-ROLL][Must-fix] He's talking about grapes for 40 s with no visuals. Use our grape harvest B-roll, the best-looking ones.
[TREATMENT][Should-fix] Put these costs in the table page (ref 0:54) instead of supers one by one.
[CONTENT CHECK][Should-fix] Netafim was founded in 1965, so 1964 looks off. SJ to confirm.
```

## Commenter name

Claude asks you for the commenter name every time, before posting anything, and uses exactly what you type.

## Improving it

When the team rates the AI comments, add the ratings to `references/feedback-log.md`. New patterns go into `references/reviewer-playbook.md`.

## Changelog

- **v3.2:** shoot notes and scripts are context only (never compare Santosh's wording to them). List every video via the asset counter, since the folder grid can hide some.

- **v3.1:** added checks for audio and visual glitches (clicks, cut-off words, level jumps, black/frozen frames, jump cuts), context (visuals that contradict him, wrong setting or stage, unexplained terms) and facts verified against sources with web search. Playbook rebuilt from all 237 comment exports (about 2,900 comments), including the full Capsicum course: CC reference frames, course-wide text placement, case-study rules, mobile readability, scientific formatting, PAN shots, standard trims.

- **v3:** full review like the team does, not just subtitles. Learned from real reviewer comments in 4 courses and Akash's ratings. Added the master Kropiq treatment, draft-stage rules, B-roll/graphics/frame/CC/audio/SFX checks, repurposing tags, an overall 00:00 comment, and new tags. Dropped Nit comments before final drafts and module-order suggestions.
- **v2:** human-style comments, `[TAG][Severity]` prefix kept, commenter name asked every run.
- **v1:** first version.
