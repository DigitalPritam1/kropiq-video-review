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

## Comment style

Each comment keeps a tag and severity at the start so the team can filter, then a short note written like an editor on the team: one or two sentences, with the exact fix in quotes. For example:

```
[SUBTITLE][Must-fix] Audio says खारा पानी (salty), sub says "freshwater". Change to "About 1% is salty water in lakes and ponds, which we can't use."
[NUMBERS][Must-fix] 200 L/hr × 4 hrs = 800 L, not 600. Fix it in the sub and the graphic.
[REPEAT][Should-fix] Drip spacing already explained at 4:02. Cut this one.
```

## Commenter name

Claude asks you for the commenter name every time, before posting anything, and uses exactly what you type. It never posts under a default name.

## Changelog

- **v2:** human-style comments. Kept the `[TAG][Severity]` prefix, rewrote the note after it to be short and plain, added word limits, a banned-phrase list, before/after examples and a self-check before posting. Commenter name is now asked every run instead of fixed. Shorter draft list and team summary.
- **v1:** first version.