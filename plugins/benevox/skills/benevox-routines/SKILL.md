---
name: "benevox-routines"
description: "Routines: switch on, run now. The routines menu — what a Benevox channel has scheduled, switching a routine on or off in both places it lives (the Studio row and this machine's scheduler), rescheduling one, and running one now by hand. Use when the founder asks what runs on its own, wants the Nightly distiller or the Nightly linker switched on or off for a channel, wants a routine's time or zone changed, or wants a routine run right now."
argument-hint: "[switch on | switch off | reschedule | run now] [routine name] [channel name]"
allowed-tools: "mcp__plugin_benevox_benevox__list_channels, mcp__plugin_benevox_benevox__get_channel, mcp__plugin_benevox_benevox__list_agents, mcp__plugin_benevox_benevox__list_routines, mcp__plugin_benevox_benevox__get_routine, mcp__plugin_benevox_benevox__update_routine, mcp__plugin_benevox_benevox__enable_routine, mcp__plugin_benevox_benevox__disable_routine, Bash(node *), PowerShell(node *), Bash(npx *)"
---

# Benevox routines

A routine is a row in Studio, one set per channel: a name, a five-field cron line, the zone it is
read in, the agent it boots and instructions written to that agent. **Studio works out when it is due
and which computer runs it.** One computer runs it at a time, through Workbench or through this plugin.
Through the plugin a routine lives in two places: an entry in this computer's scheduler, and the row,
which names this computer. The entry asks Studio before it does anything, so one that is out of date
starts nothing.

Whoever has Workbench can tick the routine there instead, on its Routines page. It catches up on times it
missed, which an entry here never does.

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

Here `benevox-agent` boots Producer and hands you the session. The routine tools themselves take no
`runId`, so each call stays the founder's: a schedule is set by somebody who has read it. Studio
refuses every routine change made inside a run.

## The menu

With no argument: find the channel (`list_channels`), then `list_routines(channelId)` and, on this
machine, what is installed (`schedule list`, below). Show one line per routine — name · cron line ·
read in · who does it · on or off · next due · where it runs (`runner`) · what came of it last (`last`) · installed here or not — then offer: switch one on,
switch one off, reschedule one, run one now.

Every channel is born with two, both switched off until the founder reads them: **Nightly distiller**
(`0 2 * * *`: folds the day's insights into proposals) and **Nightly linker** (`0 1 * * *`: gives the
day's related links their word).

## The command on this machine

`benevox schedule` lives in the plugin's command-line tool.

Run it from the plugin itself: `node "${CLAUDE_PLUGIN_ROOT}/cli/bin/benevox.mjs" schedule …`.

```
benevox schedule computer
benevox schedule add --harness <claude-code|codex> --routine <id> --computer <id> --name "<name>" --cron "<m h dom mon dow>" --zone "<IANA zone>" --project-dir "<path>" --prompt "<text>"
benevox schedule remove --routine <id>
benevox schedule list [--project-dir "<path>"]
```

`computer` prints `{"id":"…","name":"…"}`: the identifier this computer keeps for good, and what it calls
itself. Studio knows the computer by it.

On macOS and Linux `add` writes one crontab line,
`<cron> cd '<dir>' && PATH='<your PATH>' <command> # benevox:<id>`, keeping every other line: cron's
own PATH carries no harness, so the line carries the installer's. On Windows it writes one Task
Scheduler task per time of day, named `Benevox <id>` (then `Benevox <id> 2`, …), each running a
script under `%LOCALAPPDATA%\Benevox\schedule\<id>.cmd` that changes to the directory and starts the
harness. The harness command is
`<path to claude> -p "<prompt>" --permission-mode auto --permission-prompts none` for Claude Code and
`<path to codex> exec "<prompt>" --skip-git-repo-check --sandbox workspace-write -c sandbox_workspace_write.network_access=true` (on Windows also `-c windows.sandbox=unelevated`)
for Codex, the program by the full path the installer's PATH finds it at. An entry the routine already has
is written over. `remove` finds the entry by the routine id it stamped and says
"nothing installed" when there is none. `list` prints every entry the command made.

`add` refuses before writing anything, and each refusal says what to change: a harness with no
verified way to run one prompt on its own; a harness this machine's PATH does not carry (run it from
a shell where `claude` or `codex` starts); a zone that is not this machine's; a line Task Scheduler
cannot express (steps, days of the month, months); a computer that is not this one; a prompt that does
not carry the routine's and the computer's ids.

## Switching a routine on

1. **The founder reads it.** `get_routine` and show the instructions whole, with its schedule and its zone.
   A routine is switched on by somebody who has read it. Offer to change what does not fit
   (rescheduling, below). Ask once whether to switch it on, on this computer. STOP and call the AskUserQuestion tool to clarify.
2. **Another computer runs it already?** The routine is on, its `runner` names a computer, and that is not
   this one as `schedule computer` prints it, or its `kind` is `Workbench`. Say "<computer> runs this now",
   and that its schedule, instructions and earlier runs stay as they are when it moves. Move it only on a
   second yes. Without it, stop: nothing has changed.
3. **The entry first.** `schedule computer` for this computer's id and name, then `schedule add` with this
   boot prompt, on one line, every value filled in:

   > Use the benevox-agent skill: scheduled start of routine <routine id> on computer <computer id>
   > "<computer name>". Boot the agent "<agent name>" on the channel "<channel name>" and run its routine
   > "<routine name>".

   ```
   node "${CLAUDE_PLUGIN_ROOT}/cli/bin/benevox.mjs" schedule add --harness claude-code --routine <routineId> --computer <computerId> --name "<routine name>" --cron "<line>" --zone "<zone>" --project-dir "<this project's directory>" --prompt "<the boot prompt>"
   ```

   Not `--bare`: bare mode loads no plugin and reads no sign-in. Not a cloud routine (`/schedule`):
   it runs on a clone with neither this machine's sign-in nor this plugin. Not a scheduled task of the
   Claude Desktop app: Studio cannot tell which computer it runs on. Not `/loop`: it dies with the session.

   On a harness with no verified way to run a prompt on its own — Cursor, Gemini CLI, OpenCode,
   OpenClaw, Hermes — nothing is installed and the routine is not switched on. Say so, and offer
   Workbench, or running it by hand (*run now*). Do not guess a command.

   The command refuses a zone that is not this machine's: cron and Task Scheduler read the machine's
   clock, and a line cannot be moved between zones honestly. Then offer to set the routine's zone to
   this machine's with `update_routine`, and install again. Any refusal here ends the switching on: Studio
   has heard nothing yet, and whatever ran the routine before still does.

4. **Then Studio.** `enable_routine(routineId, computerId, computerName, agent: "claude-code" | "codex")`,
   with `replacesComputerId: <the id its runner had>` when the founder said yes to a move. It switches the
   routine on and gives it to this computer. **If Studio refuses**, take the entry back at once with
   `schedule remove --routine <routineId>`, and give the founder the sentence as it came. What ran the
   routine before still runs it.
5. **Run it once now** (below) before trusting the schedule. The first run proves the sign-in
   reaches a run nobody started by hand, and on Claude Code it is where the tool approvals are
   saved — `--permission-prompts none` denies anything that would have prompted.

Report: on, installed as `<what the command printed>`, next fires at `<time>` in `<zone>`. Studio →
Routines now shows "Runs on <computer> · plugin". The computer has to be on, awake and online at that time.

## Switching a routine off

`disable_routine`, then `schedule remove --routine <routineId>` when this computer has an entry. Nothing
starts from the first call on, on any computer: an entry left somewhere asks at its time and is refused
with "This routine is off." On a harness with no command, tell the founder which entry to remove.

## Rescheduling or editing

`update_routine` takes the schedule, the zone and the instructions together, with the routine's
`expectedVersion` — send the current values for what is not changing. When the line or the zone changed
and this computer runs the routine through the plugin, write its entry again in the same breath:
`schedule add` with the new line, which takes the old entry's place. An entry at the old time is refused
with "No scheduled time of this routine is due now." Workbench needs nothing: it asks Studio for the time.

Rewrite instructions the way the seeded ones are written: second person, to the
agent; every step naming a skill or a tool that exists; nobody is in the window, so what needs the
founder goes through `benevox-inbox`; the run is closed with a headline and a summary last.

## Running a routine now

Hand back to `benevox-agent` with the channel and the routine's name: its section "A routine asked for by
name" runs it in this session. This is how "run the linker" and "run the distiller" are done by hand, and
how a routine is tested once it is switched on (step 5 above). A routine that is off runs this way too,
and nothing about its schedule or its computer changes.

## Reading a refusal

- "This routine runs on <computer>." — another computer runs it. Say so, and move it only on the
  founder's word, with `replacesComputerId`.
- `INVALID_ARGUMENT` naming the schedule or the zone — the line does not parse, or the zone is not
  one Studio knows; show the founder the field.
- `CONFLICT` naming the routine's version — somebody edited it since you read it; read it again.
- "Only a person changes a routine. Call the routine tools with no run: they are the founder's own
  act." — the call carried a run. Nothing changed. Send it again with no `runId`: the change is the
  founder's, made on their word, never the run's.
- "This routine is off." — an entry still asks for a routine that is off. Nothing started. Switch it on, or
  remove the entry.
- "No scheduled time of this routine is due now.", "This scheduled time already ran." — the entry asked at
  another time than the routine's, or something else ran it. Compare `schedule list` with `get_routine`.
- `schedule add` refusing the zone, the line or a harness not on the PATH — the message says what to
  change.

## Rules that are easy to get wrong

- **Both places or neither.** The entry first, then Studio; refused by Studio, the entry goes again.
- **One computer runs it.** Moving it here takes a yes of its own.
- **Nobody switches on what they have not read.** `get_routine` first, always.
- **Never inside a run.** These are the founder's calls.
- **Never guess the zone.** Refuse to install a line the machine would read in another.
- **On is not enough.** A routine that is on and that no computer runs starts nowhere: "No computer runs
  this yet".
- **An entry an earlier plugin wrote** names no computer, so it is refused once a computer runs the routine.
  Switch the routine on again here, and the entry is written over.
- **A first run by hand before a first run by schedule.**
