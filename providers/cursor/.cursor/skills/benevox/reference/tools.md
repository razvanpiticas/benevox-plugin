# The tools, in full

Benevox has 156 tools. The video editor, including looks, templates and skills, has 56 of them.

Every tool publishes its own input schema. Read it there rather than guessing at field names —
this file carries what the schema cannot say: which permission each tool demands, whether it
changes anything, and whether it takes a version or a run.

Every tool that reads needs `mcp:tools.read`; every tool that writes needs `mcp:tools.write`.
None of them is anonymous: every one requires a signed-in caller who belongs to a tenant.

**`runId`** is the run the call is made from inside. Every write takes it except `start_run`, which
opens the run, and the routine tools, which are the person's own act. Inside a run, send it on every
write until the run ends; the change history then records the write against Producer and the run.
A write without it is recorded as the signed-in person's own. `cancel_run` takes it and is refused
with it: a cancel is made on the founder's word, with no run.

**`expectedVersion`** is the version a read answered. Every write on a niche — the niche itself,
its potential niches, the shortlist, combinations, TAMs and the pick, promise statements, promise
groups and their outliers, segments, items and value propositions — takes the niche's version and
answers the whole niche with the new one. Every write on a watch channel — what was typed about it,
its role, its monitoring, its offers and its links — takes the watch channel's version and answers
the whole watch channel; `add_watch_channel` and `profile_watch_channel` take none. `update_agent`,
`set_agent_status`, `update_routine` and `set_channel_brand` take the version of what they change.
`set_video_strategy` takes none.

## Server and health

| Tool | Changes state | Reaches |
| --- | --- | --- |
| `server_info` | No | Nothing. Answers from the process itself: deployment, route, the tools it publishes |
| `ads_health`, `growth_health`, `publishing_health`, `seo_health`, `studio_health` | No | That service, over HTTP: whether this server reached it and was accepted |

## Runs

| Tool | Changes state | Takes |
| --- | --- | --- |
| `start_run` | **Yes** | `agentId`, `channelId` or, for a project of the video editor, `editProjectId`, for a look `lookId`, both with `program` and no agent, `operationCode` for an operation run (one that works on a look makes a new look without a `lookId`), `isSingleThing` in its place on a project when only a title or the like was asked for, `resumedFromRunId` to continue a paused run, on a project or a look also one that was stopped. For a routine, its `routineId` and `startedAs`: `Session` when the founder asked for it in this session, on or off and on whichever computer it runs, `Schedule` when an entry on a computer started it, with that `computerId` and `computerName`. The run answers how it started, and one that may not start is refused with a finished sentence |
| `checkpoint_run` | **Yes** | `runId`, the `procedureCode` the run just finished, a note. Refused while the subject lacks what the procedure must leave on it, with the sentence saying what is missing — "Shortlist exactly three potential niches before checkpointing Potential niches shortlist (2 shortlisted).", "Every shortlisted niche needs 3 promise statements with 10 keywords each (8 of 9 complete)." |
| `reopen_procedure` | **Yes** | `runId` (required: the operation run going back), the `procedureCode` to go back to. That procedure and every finished one after it are unfinished again; the subject keeps everything written on it; checkpoint each again as it is finished again. Refused for a procedure the run has not completed: "<procedure name> is not checkpointed." |
| `observe_run` | **Yes** | `runId`, a note |
| `pause_run` | **Yes** | `runId`, `headline` (1–120 characters), `summary` |
| `end_run` | **Yes** | `runId`, `outcome` `Completed` or `Failed`, `headline` (1–120 characters), `summary`, `reason` on a failure |
| `cancel_run` | **Yes** | `targetRunId`, the run to stop; `runId` as on every write. A person's act: send it on the founder's word with no `runId`, and the call is theirs. Sent with one, Studio refuses it with "Only a person cancels a run. End or pause the run you are in, and cancel a run only on the founder's word, with no run: that call is the founder's own act." The founder also cancels on Studio → Runs — Cancel, on a running or paused run |
| `get_run`, `list_runs` | No | a run's events, checkpoints (each `Finished` or `Reopened`), progress and, for a routine, how it started; a channel's, a project's, a look's or a routine's runs by status |

## Agent

| Tool | Changes state | Takes |
| --- | --- | --- |
| `list_agents`, `get_agent` | No | — |
| `boot_agent` | No | `agentId`, `channelId`, `routineId` when the session runs a routine. Answers the brief: instructions, the channel and its niches, videos by stage, how many inbox items wait on this channel, the escalations this session's stream raised on the channel — that routine's runs, or the founder's own sessions with no `routineId` — resolved since that stream's last run, with the founder's note, where we left off, changes since |
| `update_agent` | **Yes** | the agent's title and instructions, `expectedVersion` — on the person's word |
| `set_agent_status` | **Yes** | `Active`, `Paused` or `Archived`, `expectedVersion` — on the person's word |

## Method

| Tool | Changes state | Takes |
| --- | --- | --- |
| `list_operations`, `get_operation` | No | `channelId`; left out for the skills of the video editor, such as `edit-recording`, `first-cut` and `brand-kit`, which need an active plan or trial and are listed by `list_edit_skills`. The operation as this channel has it: description, validated-when and if-not, thresholds, the procedures in order — each by code, name, source and version, never its text — and a resumable run |
| `get_procedure` | No | the procedure's code, `channelId`; for a procedure of the video editor `editProjectId` in its place, which answers the text that counts for that project, or neither for one that works on a look. Inside a run its `runId`, which answers the text that the run began with. Its instructions, the only read that carries them |
| `list_part_descriptions`, `get_part_description` | No | the part's code. What a niche part is for, as the organisation has it |

## Insights

| Tool | Changes state | Takes |
| --- | --- | --- |
| `record_procedure_insight` | **Yes** | the procedure, `channelId`, title, body, `proposedText` for a whole new text; for a procedure of the video editor `editProjectId` in place of the channel, or neither for one that works on a look and for a better text of a skill. That text stands under its step on Method until the founder decides |
| `record_operation_insight` | **Yes** | the operation, `channelId`, title, body, pitfall, the niche it applies to — never a text |
| `record_part_description_insight` | **Yes** | the part, title, body, `proposedText` for a whole new description |
| `supersede_insight`, `contradict_insight` | **Yes** | the insight, and for supersede the newer one |
| `list_insights`, `get_insight` | No | channel, subject and state filters; at most 50 rows and a count of the rest |

Applying or rejecting a proposal is the founder's, on Studio → Insights. No tool does it.

## Inbox

| Tool | Changes state | Takes |
| --- | --- | --- |
| `send_message` | **Yes** | `channelId`, title, body, the subject it is about, `runId` |
| `raise_escalation` | **Yes** | the same; the body ends with the proposed answer |

Reading, marking and resolving the inbox are the founder's, on Studio → Inbox. Studio files two
kinds itself: an insight review for each proposal an agent records, and a run report — the
headline and summary — when a routine's run ends Completed or Failed.

## Routines

| Tool | Changes state | Takes |
| --- | --- | --- |
| `list_routines`, `get_routine` | No | `channelId`; one routine whole. Both answer when it is due next (`nextDueAtUtc`), the computer that runs it (`runner`), what it is doing (`current`) and what came of it last (`last`) |
| `update_routine` | **Yes** | schedule, zone and instructions together, `expectedVersion` — no `runId` |
| `enable_routine` | **Yes** | the routine — no `runId`. With `computerId`, `computerName` and `agent`, on that computer; `replacesComputerId` once the founder agreed to move it from another. Changes nothing when it is on already |
| `disable_routine` | **Yes** | the routine — no `runId`. Changes nothing when it is off already |

Made inside a run, each is refused with "Only a person changes a routine. Call the routine tools
with no run: they are the founder's own act." Studio works out when a routine
is due and which computer runs it; Workbench or the plugin on that computer starts it.

## Finding things

| Tool | Changes state | Takes |
| --- | --- | --- |
| `search` | No | a question of at most 1,000 characters, a limit of 1 to 20 (5 by default). Search by meaning |
| `get_neighbours` | No | a row's table and id. Search by connection |
| `run_analytical_query` | No | one `SELECT` over the property graph `studio`, at most 4,000 characters. Search by query; read-only, timed, capped. Studio asks for its write permission, `studio:videos.write`, though it only reads; a read-only organisation may still run it |
| `get_history` | No | a run, or a subject's table and id. Who changed what, person or agent, in which run |
| `search_articles` | No | The published blog posts and wiki pages of benevox.dev about something, by their words and their meaning together: each with its id, title, kind, the passage that matched and its public address (publicUrl), the link to give the person. Never a draft |
| `read_article` | No | One published blog post or wiki page whole, by the id search_articles answered, in parts of whole paragraphs when long |

## Links

| Tool | Changes state | Takes |
| --- | --- | --- |
| `list_untyped_links` | No | `runId` for the links touching one run's rows, the session's own; or `channelId` for one channel's backlog, the nightly pass's, with no `runId`; a cursor. Answers the words that may be typed with |
| `type_link` | **Yes** | the link, the word, the direction, a magnitude and unit, a new word, `runId` |

Confirming and rejecting a link are the founder's, on Studio → Links.

## Channels and the niche

| Tool | Changes state | Takes |
| --- | --- | --- |
| `list_channels`, `get_channel` | No | — |
| `get_niche` | No | the niche whole: its own fields; `minDemandChannels`; the procedures of the operation run on it, each done or not; potential niches best rank first, each with its skill score, like, shortlist and pick marks, TAM, outliers, distinct channels, proven promises, promise statements with their counts, promise groups with their outliers and whether each is proven, and its watch channels' offers; segments with their items; value propositions with their items, distinct channels and the watch channels behind them; readiness, every blocker in order |
| `set_channel_brand` | **Yes** | `OnPerson`, `Hybrid` or `Faceless`, `expectedVersion`, `runId` |
| `create_niche`, `update_niche`, `delete_niche` | **Yes** | the channel for a new draft, which keeps the current niche's founder's skills and likes; the niche's fields whole — founder's skills and likes, promise statement, audience, problem, method, keywords, TAM, adjacent niches, confidence note — and version |
| `add_potential_niche`, `update_potential_niche`, `remove_potential_niche` | **Yes** | a potential niche whole — name, rank, who it serves, problem, how it makes money, advantage, skill score 1–5, liked — for an add or an update; at most ten, ranks 1 to n; removing one is refused once one is picked; the niche's version |
| `shortlist_potential_niche` | **Yes** | `isShortlisted`; only one the founder likes, three at most, the picked one stays; the niche's version |
| `combine_potential_niches` | **Yes** | two potential niches and the combination whole, with its rank and skill score; it carries both parts' statements, groups and findings, and has no TAM; the niche's version |
| `set_potential_niche_tam` | **Yes** | a shortlisted potential niche's TAM whole: low and high views per video, evidence note, adjacent niches, the watch channels and library videos it rests on (at least one); the niche's version |
| `pick_potential_niche` | **Yes** | a shortlisted potential niche whose TAM is written and one of its promise statements; copies the statement, audience, problem, method, keywords, TAM and adjacent niches onto the niche; picking another moves it; the niche's version |
| `add_promise_statement`, `update_promise_statement` | **Yes** | under a shortlisted potential niche: sentence, audience, problem, method, up to ten keywords (complete with ten); at most three per potential niche; the niche's version |
| `add_promise_group` | **Yes** | under a shortlisted potential niche: its promise, in a line; the niche's version |
| `add_promise_group_outlier` | **Yes** | a promise group, the library video, the promise statement and keyword of it that found the video; one group per video per potential niche; the niche's version |
| `add_segment`, `update_segment`, `retire_segment`, `set_beachhead` | **Yes** | the niche's version |
| `add_segment_item`, `update_segment_item`, `retire_segment_item` | **Yes** | a job, pain or gain; the niche's version |
| `add_value_proposition_from_promise_group`, `update_value_proposition`, `retire_value_proposition` | **Yes** | for an add, the promise group of the picked potential niche it is made from and the segment it is for, one live per group; its demand is the group's outliers; the niche's version |
| `add_proposition_item`, `update_proposition_item`, `retire_proposition_item` | **Yes** | a product, pain reliever, gain creator, dream outcome, enhancer or name; the niche's version |
| `set_video_strategy` | **Yes** | a video's value propositions and segments, at least one of each, all of one niche |

Making a draft current is the founder's, on the channel screen. No tool does it.

## The video editor

Every one of these needs an active plan or trial, **reading included**. Without one each is refused
with the reason and the address of the plans. Every change of a project is made inside a run on that
project, so each of these but `create_edit_project` needs its `runId`. How to use them is the
`benevox-editor` skill.

| Tool | Changes state | Takes |
| --- | --- | --- |
| `list_edit_projects` | No | a part of the name, a page. The organisation's projects, the latest change first |
| `get_edit_project` | No | the project, its kind, film, scenes, voices, effects, groups, intended findings, its recordings and how far their words are written down, its first 100 parts, everything added to it with when it is seen, its crossfades and transitions, shape, sound and files, the look it wears and how that stands, its background and its template, its last 20 changes with author and run, the suggested cuts counted by kind, what an agent did there last and whether that can go on, its connection, its page |
| `read_edit_words` | No | the project, where to begin, `asLines` for a line with a short name for each sentence, `order` for all that was said or for what plays now, `withWords` for single words. With what of it is kept and the suggested cuts among it |
| `read_edit_work` | No | the project, where to begin, or the look. What agents did there, change by change, what the founder kept and took back, and the words they brought back |
| `read_edit_script` | No | the project, where to begin. What the founder wanted to say, part by part: the script of the planned video it is connected to, with outline, call to action, title, intro, format and each part's purpose and sources, or the text they pasted |
| `read_edit_comments` | No | the project, whether the done ones come too, where to begin. What the founder and colleagues pinned on the picture: the words, the moment and the place, the thing it is on, and what was said under it |
| `list_planned_videos` | No | a part of the title. The planned YouTube videos, and the project each has |
| `create_edit_project` | **Yes** | a name, a planned video, `withoutRecording` with `width`, `height`, `picturesASecond` for a motion video |
| `set_film` | **Yes** | Change size, speed of the pictures, end, blur or loudness. `size` or `width` and `height`, `picturesASecond`, `endsAtMs` or `endsByItself`, `blur`, `fileLufs`, `isVoiceSilent` |
| `set_scene` | **Yes** | Show a page or change a scene. `page`, `name`, `shows`, `settings`, `values`, `startMs` and `lengthMs`, `on` or `insertBeforeMs`. Change one by `elementId` |
| `read_scene` | No | Read a scene, its trial, the folder or the code. `elementId` or `page`, `part` of `Scene`, `Files` or `Code`, `path`, `from` |
| `set_voice` | **Yes** | Add speech or replace a take. `file`, `atMs`, `volumePercent`, `speedPercent`, `language`, `group`. Give `elementId` for a new take |
| `set_loudness` | **Yes** | Vary how loud a sound is. `elementId`, `points` by `atMs`, `percent` or `decibels` and `bend`. An empty list clears the curve |
| `set_effect` | **Yes** | Change pictures or sounds together. `kind`, `name`, `line`, `file`, `values`, `on`. Change it everywhere by `effectId`, or turn it off with `on` and `isOff` |
| `hang_element` | **Yes** | Keep an edge in time. `elementId`, `begins`, `ends` or `isUnlinked` |
| `mark_as_meant` | **Yes** | Set aside a finding the founder intended. `findings` as returned, with `kind`, `elementId` and `what`, `isMeant` |
| `rename_edit_project` | **Yes** | a name, `expectedVersion` |
| `connect_edit_project` | **Yes** | a planned video without a project |
| `make_edits` | **Yes** | 1 to 200 edits of any kind below, but colours, shape and sound, made in order and saved together; what they are, for the founder. One that can't be made says why, and the others stand. `commentId` when they are made for a comment. No version |
| `report_edit_work` | **Yes** | the project or the look; what you do now, for the founder to read while you work; what they should know, with the moment; what became of the parts of the script; your own `runId` |
| `take_edit_comments` | **Yes** | 1 to 200 open comments that your run goes through, by id; your own `runId` |
| `answer_edit_comment` | **Yes** | a comment your run has taken: what you did, which marks it done, or a question, which leaves it open; your own `runId` |
| `cut_words`, `bring_back_words` | **Yes** | stretches, each by its first and last word or by a recording's times; each is a change of its own. No version |
| `accept_suggested_cuts` | **Yes** | kinds, or single cuts by id; cuts to leave out; how long a pause is too long. Each cut is a change of its own. No version |
| `split_edit_piece`, `trim_edit_piece`, `move_edit_piece` | **Yes** | a part and a moment of its recording, its edges, or the part it plays before. No version |
| `set_layout` | **Yes** | a layout, the words it stands on or the whole video, corner, size, shape and closeness of the camera. Only with a camera file. No version |
| `set_title`, `set_zoom` | **Yes** | what it stands on, and its words, kind, place and size, or the place it moves in on and how close (to 300%). `elementId` changes one that is there. No version |
| `set_picture`, `set_music`, `set_short_sound` | **Yes** | a file by what Workbench's `list_video_files` or `put_scene_files` answered, or one of a look, by its fingerprint in `get_look`; what it stands on; how loud. `elementId` changes one. A path is refused. No version |
| `set_crossfade` | **Yes** | the start, the end, or the jump nearest to a moment of the video, with a transition of the look or one of ours over it; its length, or off. A scene takes `page` and `values`. No version |
| `set_background` | **Yes** | a background of the look, one for this video alone, one of ours, a plain colour or none; behind the whole video, on words or from a moment on. No version |
| `wear_look` | **Yes** | a look, its dark or light version, the video's own look as it is now, or that it keeps the old one. No version |
| `use_edit_template` | **Yes** | a template of the video's shape; without its intro, outro or music; `isAskedFor` over what the founder changed. No version |
| `save_edit_template` | **Yes** | a name, what it is good for, whether it takes the place of the one called so, whether intro, outro and music come along. Answers in `lacks` why the video's music isn't in it. No version |
| `fix_colour`, `set_shape` | **Yes** | a recording or its camera, put right or moved by hand; wide, tall or square. No version |
| `clean_voice`, `set_volume` | **Yes** | how strongly; how loud the voice or a part is, or whether music or short sounds are silent. No version |
| `split_music` | **Yes** | a piece of music and a moment of the video. No version |
| `remove_edit_elements` | **Yes** | 1 to 50 things that were added; one change. No version |

Its looks, its templates and its skills need the plan too. How to use them is the `benevox-brand-kit` skill.

| Tool | Changes state | Takes |
| --- | --- | --- |
| `list_looks` | No | — Every look in short, with how many projects wear it and what an agent did there last; the fonts and sets of colours there are, the room that is left, the page |
| `get_look` | No | the look, `part` (`Overview`, `Style`, `Pieces`, `Piece`), `place`, `pieceId`, where to read on |
| `set_look` | **Yes** | the look, or none for a new one; only what changes of its name, colours, fonts, frame, words, where it was found and what it came from; `isForNewProjects`; `isAskedFor` for what the founder changed meanwhile; your own `runId`. No version |
| `set_look_piece` | **Yes** | the look, a piece of it or none for a new one, what changes of it, its program; `onlyForProjectId` for a graphic or a background of one video alone; `isAskedFor`; your own `runId`. An open page tries a program before it counts. No version |
| `request_look_file_upload` | **Yes** | the look, 1 to 100 files with their places and sizes; your own `runId`. Answers a command for your shell |
| `get_look_files` | No | the look, up to 50 files or pieces; your own `runId`. Answers a command for your shell |
| `offer_look_choice` | **Yes** | the look, 2 to 8 styles or logos with their pictures; the `runId` of a run on that look. No version |
| `decide_look_pieces` | **Yes** | the look, Keep or Remove, and what; only on the founder's word; your own `runId`. No version |
| `list_edit_templates` | No | a shape. The organisation's templates and ours, with what each does to a video |
| `set_edit_template` | **Yes** | a template of theirs, its name, what it is good for, whether new projects begin with it; your own `runId`. No version |
| `list_edit_skills` | No | — The skills that ship and the organisation's own, with their steps, what each works on and its page on Method |

Writing down a recording's words, naming the founder's files, showing the finished picture and making
the file are Workbench's own tools, not this server's.

## Watch channels

| Tool | Changes state | Takes |
| --- | --- | --- |
| `list_watch_channels` | No | `channelId`. Each watch channel with its version, YouTube channel id, title, handle, page, role, monitored, its latest profile only, its outlier count and linked value propositions |
| `get_watch_channel` | No | the watch channel whole: what found it, its offers, its links, its profiles newest first, the library's videos of its channel, its outliers in the promise groups |
| `add_watch_channel` | **Yes** | the own `channelId`, the YouTube channel id and handle (as `search_youtube_videos` answered them, `youTubeChannelId` and `channelHandle`), title, page, language, created date, and what found it: a shortlisted potential niche, the promise statement (none for the main term), the keyword. No version. A channel kept already only files the finding |
| `update_watch_channel` | **Yes** | its page, language and created date whole; the watch channel's version |
| `set_watch_channel_role` | **Yes** | `Competitor`, `Inspiration` or `Adjacent`, or none to clear it; the watch channel's version |
| `set_watch_channel_monitoring` | **Yes** | `isMonitored`; stopping keeps everything it holds, and no tool deletes one; the watch channel's version |
| `profile_watch_channel` | **Yes** — writes a new dated snapshot of the YouTube channel | the watch channel. No version. Reads YouTube through the platform's fact source on the long-call budget, so it is slow and not idempotent: once per channel |
| `add_watch_channel_offer`, `update_watch_channel_offer`, `remove_watch_channel_offer` | **Yes** | what it sells, price, members, the source page (required) and the day read; the watch channel's version |
| `link_watch_channel`, `unlink_watch_channel` | **Yes** | a value proposition or a segment of the channel's niche, not both; the watch channel's version |

## YouTube

| Tool | Changes state | Takes |
| --- | --- | --- |
| `search_youtube_videos` | **Yes** — writes every video it read into the library | keywords, channel ids, or both; `sort` (`Relevance` or `MostViewed`) and `longFormOnly` on every search; and the criteria: subscribers, views, views-to-subscribers, multiple of the channel's average, published window, duration, results per keyword (at most 200) |

Not idempotent and open-world: it reads YouTube. Each passing video carries `factsReadFrom`, the
source that read its facts (`Website` or `DataApi`); the answer carries `factSource`, the platform's
setting (`Website`, `DataApi`, `DataApiThenWebsite` or `WebsiteThenDataApi`), and `fallbackUsed`.
Keyword search always reads the YouTube website.

`MostViewed` answers the passing videos by their exact views, highest first; `longFormOnly: true`
keeps no Short and no video of 3 minutes or less.

When YouTube refuses — a bot check, the Data API's daily quota spent — it answers
UPSTREAM_UNAVAILABLE, "YouTube refused the search. Nothing was written; try again in a few
minutes." Retry a few minutes later, not at once. `profile_watch_channel` answers the same way, and
NOT_FOUND, "YouTube has no channel UC…. It answered "…"; nothing was written.", for a YouTube channel
id YouTube does not have.

When YouTube answers in a shape Studio cannot read, it also answers UPSTREAM_UNAVAILABLE, with
Studio's sentence naming the source and the call and ending "Nothing was written." Do not retry:
it fails the same way until Studio is updated. Tell the person.

## The second enforcement point

For any tool that reaches Studio, Studio then enforces **its own** permissions on the forwarded
token when the call arrives. So a caller needs both, and being refused by Studio rather than by
this server is the ordinary, correct outcome for somebody who may use this server and may not use
that data. A refusal that names a downstream is not a bug in this server.
