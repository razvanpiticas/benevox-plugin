# Scene tools

These examples show the arguments of each call. Use the actual ids from the project and run,
the returned `file` for `voiceFile`, and the paths of your own working folders on this computer.
Times in the video are in milliseconds. Use a scene's own time inside its page.

## On Benevox's server

```js
set_film({ projectId, size: "Wide", picturesASecond: 60, endsByItself: true,
  blur: { isOn: true, shutterDegrees: 180, opensAtDegrees: -90 }, runId })
set_scene({ projectId, page: "intro/title.html", name: "Opening words",
  shows: "The first line appears above the date.", startMs: 0, lengthMs: 3000,
  settings: [{ id: "title", kind: "Text", question: "What is the title?",
    line: null, value: "A week in June", mayBeEmpty: false }],
  values: { title: "A week in July" }, runId })
read_scene({ projectId, elementId: sceneId, part: "Scene", runId })
set_voice({ projectId, file: voiceFile, atMs: 500, volumePercent: 95, group: "Speech", runId })
set_loudness({ projectId, elementId: voiceId, points: [
  { atMs: 0, percent: 30, bend: 0.25 }, { atMs: 300, percent: 100, bend: 0 }
], runId })
set_effect({ projectId, name: "Warm edges", line: "The corners darken.",
  kind: "DarkerEdges", values: { percent: 42, reach: 0.6, soft: 0.5 },
  on: [{ elementId: sceneId }], runId })
hang_element({ projectId, elementId: sceneId, begins: { wordId: "v1.1.1", laterMs: -100 }, runId })
mark_as_meant({ projectId, findings: [{ kind: finding.kind, elementId: finding.elementId,
  what: finding.what }], isMeant: true, runId })
```

- A film with no recording takes `Wide`, `Tall`, `Square`, `FourByFive` or a custom width and height.
  Use `endsAtMs` for a fixed end. A recording keeps its own rate, size and length.
- To read one file, use `part: "Code"`, `path` and the next `from` until the end. `part: "Files"`
  lists the project folder. Use `page` to find uses of the same HTML.
- In the page, a `Font` answer is ready for CSS. For a setting named `face`, write
  `heading.style.fontFamily = piece.settings.face`. A `Colour` answer is ready for `style.color`.
  File answers are local addresses or `null`. Set `src` only when there is an answer.
- For a moment inside a scene send `hangs: [{ id: "here", what: "The date appears", word: "v1.1.1", laterMs: 0 }]`.
  For a beat replace `word` with `beat: { songElementId, beat: 4 }`. For an edge use
  `ends: { elementId: voiceId, of: "End", laterMs: 500 }`. Read back lost links.
- Use `inFront: { of: sceneId }` or `inFront: { behind: sceneId }` to order things. A transition
  between scenes takes `between: { from: oneId, to: otherId, lengthMs: 800, flies: ["word"] }`.
  On a recording's jump, `set_crossfade` can take a page. Its `piece.cutAtMs` marks the jump.
- Loudness points count from the sound's beginning. Use either `percent` from 0 to 400 or
  `decibels` up to 12. A bend of 0 is straight, the range is −1 to 1.

## On Workbench's server

```js
put_scene_files({ projectId, from: workFolder, to: "intro", asVoice: ["speech.wav"],
  keepHere: ["lib/*.js", "weather.json"], runId })
get_scene_files({ projectId, into: copyFolder, paths: ["intro/title.html", "intro/speech.wav"] })
see_video({ projectId, momentsMs: [0, 480, 960], size: "Small", asSheet: true, into: picturesFolder })
compare_pictures({ one: { projectId, momentsMs: [960] }, other: { video: exportedPath, momentsMs: [960] },
  into: comparisonsFolder })
hear_video({ projectId, elementId: voiceId, fromMs: 500, toMs: 2000 })
check_video({ projectId, elementIds: [sceneId], fromMs: 0, toMs: 3000 })
cut_out_person({ projectId, file: clipFileId, to: "intro" })
```

Use absolute paths for folders on this computer and relative paths inside the project. Texts go
to Studio unless named in `keepHere`. Each refusal names the file and what can be done.
`gone` removes project paths and leaves the originals on disk. A copy can lack files kept on
another computer. Read the missing list before changing a shared page.

For many pictures, `stretch: { fromMs: 0, toMs: 3000, count: 15 }` spaces them out. `stills: true`
gives the chosen pictures. Look at a page alone with `page`, `lengthMs` and `values`.
Use `size: "Full"` to judge small letters. A `corner` has `x`, `y`, `width`, `height` as shares.
Check the returned files for pictures beyond the ten small ones shown in the answer.
A comparison gives the pictures side by side, the difference, its extent and where it lies.
Sound measurements include LUFS, peaks, silences, beats and the words when available.
For a cut-out, use a project file id or a local `path`. Pass the destination folder as `to`.
Repeat the call for progress. A first download needs the founder's press.
The source stays as it was.

## Effect values

Use an element id, a recording with `of: "Camera"` or `"Screen"`, a sound group, `"Video"` or
`"Sound"` in the list `on`. The effect has one id. Changing its values changes every use of it.
An effect restricted to an area takes `within: { place: { x, y, width, height }, soft }`.
A number may change in time, as in
`{ over: [{ atMs: 0, value: 0, bend: 0 }, { atMs: 900, value: 40, bend: 0 }] }`.
Time begins with the thing, or with the film for a group or the whole mix.

| Kind | Names in `values` |
| --- | --- |
| `Exposure` | `by` Measured in stops. |
| `Contrast` | `by`, `around` |
| `LightParts` | `by` |
| `DarkParts` | `by` |
| `Warmth` | `by` |
| `Tint` | `by` |
| `Colourfulness` | `by` |
| `Wheels` | `shadows`, `middle`, `lights`, `all` Each is `{ colour: "#ff8800", strength: 0.25 }`. |
| `Curves` | `all`, `red`, `green`, `blue` Each is `{ curve: [[0, 0], [1, 1]] }` with coordinates from 0 to 1. |
| `OneRange` | `hue`, `width`, `soft`, `leastColour`, `leastLight`, `mostLight`, `turn`, `colourful`, `light` |
| `Lut` | `percent` Send `file` separately for a 1D or 3D `.cube`. |
| `Grain` | `percent`, `size` |
| `DarkerEdges` | `percent`, `reach`, `soft` |
| `Blur` | `size`, `way`, `angle` Choose `All`, `Along`, `Outwards` or `Around`. |
| `Glow` | `percent`, `size`, `from` |
| `Squares` | `size` |
| `ShiftedColours` | `by`, `angle` |
| `Paint` | `size` |
| `Tape` | `percent`, `speed`, `tracking` |
| `Film` | `percent`, `speed`, `dust`, `scratches`, `flicker` |
| `OldScreen` | `percent`, `speed`, `lines`, `bend`, `glow` |
| `Faults` | `percent`, `speed`, `blocks` |
| `PrintDots` | `size`, `angle` |
| `TwoInks` | `dark`, `light`, `paper` |
| `Letters` | `size`, `letters`, `isColoured` |
| `Engraving` | `lines`, `angle` |
| `Shader` | Your own values Send `file` separately for a `.glsl` or `.frag`, with one number for each `set_` uniform. |
| `LowPass` | `hz`, `sharpness` |
| `HighPass` | `hz`, `sharpness` |
| `BandPass` | `hz`, `sharpness` |
| `LowShelf` | `hz`, `db` |
| `HighShelf` | `hz`, `db` |
| `Gain` | `db` |
| `Compressor` | `fromDb`, `ratio`, `attackMs`, `releaseMs`, `kneeDb`, `liftDb` |
| `SoftLimiter` | `ceilingDb`, `releaseMs` |
| `HardLimiter` | `ceilingDb`, `releaseMs` |
| `Gate` | `underDb`, `attackMs`, `holdMs`, `releaseMs`, `downToDb` |
| `Saturation` | `driveDb`, `mix` |
| `CoarseSound` | `bits`, `keepsEvery` |
| `Echo` | `delayMs`, `again`, `mix` Keep `again` below one. |
| `Room` | `seconds`, `damping`, `beforeMs`, `mix` |
| `Chorus` | `turnsASecond`, `depth`, `mix` |
| `Phaser` | `turnsASecond`, `depth`, `mix`, `again`, `stages` |
| `Pitch` | `semitones` Applies before other effects. |

A shader sees `sampler2D picture`, `vec2 size`, `float ms, lengthMs`, `float set_<name>` for your
values, `in vec2 at` and `out vec4 colour`. On a compiler error the picture shows without that
effect. Read the reported line and mend the shader.

## What the check finds

| Kind | Meaning |
| --- | --- |
| `LeavesThePicture` | Letters stay more than two points out of view for at least 200 ms. |
| `Covered` | Over a tenth of a line is covered. |
| `HardToRead` | Contrast is below 4.5 to 1, or 3 to 1 for large type. |
| `StandsStill` | The picture hardly changes for three seconds. |
| `Empty` | There is no picture or the ground stands alone for half a second. |
| `FontMissing`, `FileMissing` | A font or a file could not be read. |
| `NeverComes` | A named part never appears or a hang has no moment inside the scene. |
| `Jumps` | A transition or flying thing moves abruptly at an edge. |

Words drawn on a canvas need a visual check. The report changes nothing. Read the picture at
each finding before deciding what to mend. Intended findings are reported separately.

## Exported files

`export_video({ projectId, kind: "WebM", size: "Hd1080", picturesASecond: 30, part: { elementId: sceneId } })`
makes a clip of one scene. Ask for `part: { fromMs: 1000, toMs: 3200 }` for a stretch, or leave
out `part` for the whole. Supply `rows` as objects or a CSV or JSON path, `values` for which columns
fill which settings, `nameBy` for the filename column. Follow the returned `exportId`. A stopped
export takes `goOn: true` on `follow_export`.

| Kind | Picture | Sound |
| --- | --- | --- |
| `Mp4` | H.264, opaque, up to 120 pictures a second in 8K | AAC |
| `Mp4` with `isFullColour` | H.264 4:4:4, keeps fine colour detail | AAC |
| `Mp4` with `isHdr` | 10-bit AV1, BT.2020 and PQ | AAC |
| `Mov` | ProRes 4444, keeps transparency, up to 8,192 a side | 24-bit PCM |
| `WebM` | VP9, keeps transparency, all editor sizes and rates | Opus |
| `Gif` | One palette, opaque, 720p at 25 by default, up to 50 pictures a second | None |
| `Pictures` | A numbered PNG for each picture, keeps transparency | None |
| One picture | A single PNG from the editor, or one moment with `see_video` | None |

Sizes are `AsRecorded`, `Hd720`, `Hd1080`, `Hd1440`, `Uhd4k` or `Uhd8k`.
An opaque file uses the look's ground under empty places.
