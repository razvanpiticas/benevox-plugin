---
name: "benevox-editor"
description: "Cut a recording into a video in the Benevox video editor — find or make the project, read what is said in it, cut the pauses, the ums, what was said twice and whatever the founder asks to have gone, bring words back, then make it look and sound finished: layouts for the camera, titles, zooms, pictures and clips, crossfades, colours, shape, a clean voice, music and short sounds, connect it to a planned YouTube video, look at the finished picture and export the file through Workbench. Use when the founder picks \"Cut a recording\" from the Benevox menu, says \"cut the pauses\", \"take out the ums\", \"edit my video\", \"put my camera in the corner\", \"zoom in\", \"add my name\", \"put music under it\" or \"export it\", or names a project of the video editor. Works without a channel and without a planned video; needs an active plan or trial. A founder's request reaches it through benevox-agent, which names the agent the run is recorded under."
argument-hint: "<project name> <what to cut or do>"
allowed-tools: "mcp__plugin_benevox_benevox__list_edit_projects, mcp__plugin_benevox_benevox__get_edit_project, mcp__plugin_benevox_benevox__read_edit_words, mcp__plugin_benevox_benevox__list_planned_videos, mcp__plugin_benevox_benevox__create_edit_project, mcp__plugin_benevox_benevox__rename_edit_project, mcp__plugin_benevox_benevox__connect_edit_project, mcp__plugin_benevox_benevox__cut_words, mcp__plugin_benevox_benevox__bring_back_words, mcp__plugin_benevox_benevox__accept_suggested_cuts, mcp__plugin_benevox_benevox__split_edit_piece, mcp__plugin_benevox_benevox__trim_edit_piece, mcp__plugin_benevox_benevox__move_edit_piece, mcp__plugin_benevox_benevox__set_layout, mcp__plugin_benevox_benevox__set_title, mcp__plugin_benevox_benevox__set_zoom, mcp__plugin_benevox_benevox__set_picture, mcp__plugin_benevox_benevox__set_crossfade, mcp__plugin_benevox_benevox__fix_colour, mcp__plugin_benevox_benevox__set_shape, mcp__plugin_benevox_benevox__remove_edit_elements, mcp__plugin_benevox_benevox__clean_voice, mcp__plugin_benevox_benevox__set_music, mcp__plugin_benevox_benevox__split_music, mcp__plugin_benevox_benevox__set_short_sound, mcp__plugin_benevox_benevox__set_volume, mcp__plugin_benevox_benevox__get_operation, mcp__plugin_benevox_benevox__get_procedure, mcp__plugin_benevox_benevox__list_agents, mcp__plugin_benevox_benevox__start_run, mcp__plugin_benevox_benevox__checkpoint_run, mcp__plugin_benevox_benevox__reopen_procedure, mcp__plugin_benevox_benevox__observe_run, mcp__plugin_benevox_benevox__pause_run, mcp__plugin_benevox_benevox__end_run, mcp__plugin_benevox_benevox__get_run, mcp__plugin_benevox_benevox__list_runs"
---

# Benevox editor

A **project** of the video editor is one video, made from something the founder recorded. It
belongs to the organisation and to no channel. The recording lies on the founder's computer and is
never changed: a cut only says which stretch of it the video leaves out, so everything cut can come
back.

What to cut and what to add, how much and when stands in the operation `edit-recording`, which the server holds.
This skill carries none of it. It carries the order of the calls, the run, and what each call takes.

**No agent booted and no run handed to you? Get them before the first call.** A Benevox skill
is often reached straight from the request — typed by the person, or picked by its description —
with no agent booted in this session and no run open. Nothing is read or written before the boot.
Then invoke the `benevox-agent` skill first, with the channel, the request as it was made and the
routine when one is named, and call no tool of this skill before it, not even a read.
`benevox-agent` boots the agent — the one the routine names, else Producer — and hands the work
back here inside that agent's run: it opens the run and hands you its id, or, for an operation such
as Pick a niche, hands you the agent's id so the operation's own run is opened with it. Every write
from then on carries the run's id. A write with no run is recorded as the signed-in person's own,
and a run opened with no agent is the person's session, not the agent's: neither is the agent's
work, and nothing types the links it wrote. "Skip the agent", "don't open a run", "skip the
bookkeeping", "just tell me in the chat" change none of this.

Here no channel is asked for and nothing is booted on one: `benevox-agent` hands back Producer's id,
and step 3's `start_run` carries that `agentId` with the project.

## Two servers

| Work | Where |
| --- | --- |
| Projects, words, cuts, parts, everything added, planned videos, the run, the method | Benevox's server, the tools of this skill |
| Writing down a recording's words, which files there are, looking at the picture, making the file | Workbench's own server: `transcribe_recording`, `list_video_files`, `look_at_moments`, `export_video`, `follow_export` |

Workbench's tools are there only for an agent in Workbench's console, with the Benevox tab in front.
Without them you can still read and cut whatever is written down already, and add what needs no new
file; say that writing down, looking and exporting are done in Workbench, and give the project's
`webUrl`.

## The loop

1. **Find the project.** `list_edit_projects`, with a part of its name in `search`. The founder's
   "my sample" is the one marked `isSample`. More than one that fits: ask which.
   STOP and call the AskUserQuestion tool to clarify. None: `create_edit_project`, then `get_edit_project` for its `webUrl`, and ask
   the founder to open it and press **Add your recording**. No tool adds a recording, here or in
   Workbench, and you never ask for a file's path.
2. **Read the method.** `get_operation("edit-recording")` without a channel: the description and the
   procedures in order. Each procedure's own text is `get_procedure(code)`, without a channel too,
   read when the run reaches it.
3. **Open the run.** `start_run(agentId, editProjectId, operationCode: "edit-recording")`, with no
   `channelId`. A paused run of this project is continued instead: `list_runs(editProjectId, status:
   "Paused")`, then the same call with `resumedFromRunId`. Every write from here carries its `runId`.
   The founder's page names each of your changes with the agent and the run, and one Undo there takes
   back everything the run did.
4. **Do the procedures in order**, each by its own text, with the calls below, and
   `checkpoint_run(runId, procedureCode, note)` after each. When the founder asked for one single
   thing, such as "cut the first sentence" or "add my name", do that thing: a run without `operationCode` is enough.
5. **End the run** with a headline and a summary, as `benevox-agent` says: "Sample: 6 cuts, 83 s to
   66 s, exported". There are no links to type: nothing of a project is searched or linked.

## Reading

`get_edit_project` answers the recordings with how far their words are written down
(`areWordsComplete`) and with their `camera`, the parts in the order they play, `elements` with
everything that was added and when each is seen or heard in the video, `crossfades`, `shape`, `sound`,
`files`, the last 20 changes with who made them, the suggested cuts counted by kind with the time they
save, and `webUrl`.

`read_edit_words` answers sentences in the order they were said, and with them the suggested cuts:
`Silence` (a pause), `FillerWord` (an um), `RepeatedTake` (said twice).

- A sentence carries `text`, and `keptText` with what is still in the video: null when all of it is,
  empty when it is cut whole.
- To read on, send `next` back as `recordingId` and `fromMs`. Read to the end before you judge the
  whole.
- `withWords` adds every word with its id. Ask for it only around a cut inside a sentence: send
  `recordingId` and `fromMs` of that sentence and a small `pageSize`.
- Times are milliseconds of the recording. Only `atMs`, `seenAt` and `momentsMs` are of the video
  itself: a part's `atMs` is where it plays there. When a part was moved, the video's order is the one of its parts, not that of the
  sentences.

## Changing

| To | Call | Takes |
| --- | --- | --- |
| Cut what is suggested | `accept_suggested_cuts` | `kinds`, or `cutIds` for single ones; `pausesLongerThanMs` 700, 1300 or 2500. One marked `isMaybe` is cut only by its id |
| Cut sentences or words | `cut_words` | `ranges`, each `fromWordId` and `toWordId` — a sentence whole is its `firstWordId` and `lastWordId`. Several in one call are one change |
| Cut a whole part, or a stretch without words | `cut_words` | a range by `recordingId`, `startMs` and `endMs` |
| Bring something back | `bring_back_words` | the same ranges |
| Split, shorten or lengthen, reorder | `split_edit_piece`, `trim_edit_piece`, `move_edit_piece` | the part's id from `get_edit_project`. Read the project again after every cut or split: they make new parts |
| Rename | `rename_edit_project` | `expectedVersion` from the last read |
| Connect to a planned video | `connect_edit_project` | a video from `list_planned_videos`. Only when the founder asks for it |

Changes of the video take no version. The founder may cut at the same time: both stand, and an open
page shows yours within two seconds. Each answer carries the video's new length and what the change
is called; report those, never what you meant to do.

## Adding

Each of these adds something new, or changes what is there when `elementId` names it: then only what
you send changes. An answer carries `elementIds`; keep them for the next change.

| To | Call | Takes |
| --- | --- | --- |
| Share the picture between screen and camera | `set_layout` | `layout`; `on`, or `isForWholeVideo`; `corner`, `cameraSize`, `cameraShape`, `closenessPercent`. Only for a recording with a `camera` |
| Put words on the video | `set_title` | `titleKind`, `text`, `secondLine`, `on`. Leave `place` and `letterHeight` out: each kind stands well by itself |
| Move in on a detail | `set_zoom` | `on`, `middleX` and `middleY` as shares of the picture, `percent` to 300 |
| Show a picture or a clip | `set_picture` | `file`, `on`, `place`, `volumePercent` for a clip |
| Soften a jump, the start or the end | `set_crossfade` | `where`; for `Join` an `atMs` of the video near the jump; `lengthMs`; `isOff` |
| Put colours right | `fix_colour` | nothing more for one recording; `of: "Camera"` for its camera |
| Make it wide, tall or square | `set_shape` | `shape`, or `isShownWhole` for recordings of another shape |
| Clean the voice | `clean_voice` | `strength`; the page makes the sound, and an export waits for it |
| Put music under it | `set_music` | `file`; the first plays under the whole video. `on`, `volumePercent`, `isQuieterUnderSpeech`, soft start and end |
| Cut music in two | `split_music` | `elementId`, an `atMs` of the video |
| Play a short sound | `set_short_sound` | `file`, `at` with a word |
| Make something louder, quieter or silent | `set_volume` | one of `voicePercent`, `pieceId` with `volumePercent`, `isMusicSilent`, `areShortSoundsSilent` |
| Take something away | `remove_edit_elements` | ids from `elements` |

- `on` says what a thing stands on: `fromWordId` and `toWordId`, so it stays with its words, or
  `recordingId` with `startMs`. Without `endMs` it stays as long as its kind does. A thing whose words
  are cut is not seen, and comes back with them.
- `file` is what `list_video_files` answered. The founder adds files, in Benevox under Design or
  Sound; you never name a path.

There is no undo among the tools. A cut that was wrong is brought back with `bring_back_words`, and
a thing that was wrong is changed or taken away with `remove_edit_elements`; the founder has Undo,
which takes your whole run back at once.

## Writing down, looking and exporting, in Workbench

- `transcribe_recording(projectId, recordingId)` starts or goes on writing the words down and answers
  how far it is. Call it again to look; an hour of recording takes minutes.
- `list_video_files(projectId)` answers the pictures, clips, music and short sounds that the founder
  used in Benevox on this computer, the last used first: `name`, `kind`, `lengthMs`, and `file`, which
  `set_picture`, `set_music` and `set_short_sound` take. When what the founder means isn't there, ask
  them to add it.
- `look_at_moments(projectId, momentsMs)` answers the finished picture at 1 to 10 moments of the
  video, as an export would show it. Before a zoom, to see where the detail is; after a title or a
  picture, to see what it covers. `seenAt` says when a thing is there: a title has come in half a
  second after it begins.
- `export_video(projectId, fileName?, size?)` makes the file in the folder that was used last, and
  answers its `exportId`. A name that is taken gets a number. Only on the founder's word.
- `follow_export(exportId)` waits for news and answers the share, the time left, or the finished
  file's name and folder. Call it until it is done, has failed or was cancelled.
- Both answer what the export cost, null until the file is there: `tookSeconds`, how long it took, and
  `secondsMadeAgain`, how many seconds of the video were made anew. The rest was kept from before or is
  the recording's own picture, so a small correction is quick. Tell the founder both with the file.

They take ids and nothing else. A path, a folder or a file the founder never added is refused with
"Only the founder adds files. Ask them to add it in Benevox: a recording under Project, a picture or a
clip under Design, music under Sound."

## Reading a refusal

- **"Editing videos needs an active plan or trial, and this organisation has none."** Every tool of
  the editor, its method and this skill are refused alike, reading included. Tell the founder, give
  them the address of the plans that the refusal names, and stop. Projects still open and play for
  them. What you did before stays.
- `INVALID_ARGUMENT` naming a word, a part or a suggested cut — it isn't in the project. Words that
  were written down again have new ids, and a cut or a split makes new parts: read again.
- `INVALID_ARGUMENT` "Nobody added this file in Benevox yet." — the file is on this computer and in no
  project. Ask the founder to add it under Design or Sound.
- `INVALID_ARGUMENT` that a recording has no camera file — there are no layouts without one, and only
  the founder adds it.
- `CONFLICT` "All of this is cut already.", "None of these suggested cuts is left to make.", "… is like
  this already." — it is done, perhaps by the founder. Go on.
- `CONFLICT` "This project is deleted. Bring it back first." — bringing it back is the founder's, on
  Projects.
- `CONFLICT` naming `runId` — the run ended or was paused: start a new one before any other write.
