# Programming a piece

A background, a transition, an effect, a card, a chart or a graphic is a program of yours: HTML with everything a page can show, such as CSS, SVG, canvas, WebGL, WebGPU, three.js, Lottie, GSAP, anime.js or video. Benevox asks it for one picture after the other, in the preview and in the exported file alike.

## What you write

One piece of HTML, up to 200,000 letters: `<style>`, elements, `<script>`. No `<html>`, no `<body>`. It stands in a box of `piece.width` by `piece.height` points: 1920 × 1080, 1080 × 1920 or 1080 × 1080, and has to look right in all three. Place by `%`, `cqw` and `cqh` (hundredths of the box), never by `vw` and `vh`; ask `@container (orientation: portrait)`, never `@media`. What you leave empty is see-through. Texts and figures are part of the HTML. Scripts stand in a `<script>` alone: one in an attribute such as `onclick`, one that is written while it runs, and an import map don't run.

```html
<style>.sheet { position: absolute; inset: 0; background: var(--background) }
.mark { position: absolute; left: 50%; top: 50%; width: 12cqw; aspect-ratio: 1; background: var(--main); animation: turn 8s linear infinite }
@keyframes turn { to { rotate: 360deg } }</style>
<div class="sheet"></div><div class="mark"></div>
```

**One canvas that is all of the picture**: `<canvas data-whole></canvas>` gets the size of the box and is drawn fastest. With it nothing else is seen. A canvas is enlarged in a 4K export; HTML and SVG are drawn anew and stay sharp.

## One moment, one picture

The film is not played to you. You are asked for moments in any order: 4.2 s, then 1 s, then 61 s, up to the length of the video, which may be an hour. **The same moment has to give the same picture, whatever was asked before.** Work everything out from the time; never add to what was there, and set all of it before you measure any of it.

CSS animations, the browser's own, SVG's and videos are set to the moment for you. Everything else you draw in `piece.onMoment = ms => { … }`, which may answer a promise:

| Library | There |
| --- | --- |
| Canvas, three.js, WebGL, WebGPU | work out every place from `ms`, then draw or `renderer.render(scene, camera)`. WebGL needs `preserveDrawingBuffer: true` |
| GSAP | `timeline.totalTime(ms / 1000)`, made with `paused: true` |
| Lottie | `animation.goToAndStop(ms % lengthMs, false)`, made with `autoplay: false` |
| anime.js | `timeline.seek(ms)`, made with `autoplay: false` |

Particles take no steps: say where each one is at `ms`, with numbers of its own: `const of = n => { const v = Math.sin(n * 127.1) * 43758.5; return v - Math.floor(v) }`. `Math.random()`, `Date` and the timers go by the moment too, but don't build on them.

## What you get

| | |
| --- | --- |
| `piece.width`, `piece.height` | the box |
| `piece.ms` | the moment, in milliseconds. Background: in the finished video. Transition: since it began. Effect, card, chart: since it came; come within a second, then stay or repeat |
| `piece.lengthMs`, `piece.cutAtMs` | of a transition alone: how long it is here, and when the jump is. It may be shorter than you made it, so go by shares |
| `piece.colours.main`, `second`, `text`, `background`, `highlight`; in CSS `var(--main)` | the look's, as `#rrggbb` |
| `piece.fonts.heading`, `body`; in CSS `var(--font-heading)` | the look's, for `font-family` and `ctx.font`. Each has the one weight it is drawn in: put `font-synthesis: none` |
| `piece.settings.<id>`; in CSS `calc(var(--set-<id>) * 1px)` | what the founder set, a bare number. A new one starts the piece anew |
| `piece.files.<name>`; in CSS `var(--file-<name>)`; `<img data-file="name">`, `<video data-file="name">`, `<script data-file="name"></script>` | a file you sent |
| `piece.isDark` | which version of the brand is shown |
| `piece.logoOn(colour)` | the look's logo that reads best on that colour, or null |

Use the look's colours and fonts by these names, and the piece follows when the founder changes one. A font that isn't in the look may be missing on their computer: send it as a file.

## What it brings along

It can't go online or open a file of the computer. Libraries, pictures, animations and models are sent with it, by `request_look_file_upload` with the place `ProgramFile`, once for all pieces of a look, and named in `files`. GSAP, Lottie and anime.js go as the one file they come in. three.js is made into one: `echo "export * from 'three'" > in.js; npx esbuild in.js --bundle --minify --format=iife --global-name=THREE --outfile=three.js`.

## Settings

Two or three questions that a founder would ask, in their words, each with a number to drag: `{ "id": "sparks", "question": "How many sparks?", "kind": "Number", "value": 400, "least": 50, "most": 1000, "by": 50 }`. Colours likewise: `{ "id": "line", "question": "Which colour should the line have?", "ref": "highlight" }`, with `ref` one of the five, the id of another colour of the look, or `#rrggbb`. It is then `piece.colours.line` and `var(--line)`. Another font of the look likewise: `"fonts": [{ "id": "notes", "ref": "<its id in get_look>" }]`, then `piece.fonts.notes` and `var(--font-notes)`.

## Each kind

| `place` | It |
| --- | --- |
| `Background` | fills the box, without an empty place. Screen and camera stand on it and cover the middle: about a tenth is free at each side |
| `Transition` | lies over the video, see-through where it shows nothing. At `piece.cutAtMs`, when the video jumps, and a little before and after it, it covers all of it |
| `Effect`, `Form` (a card or a chart) | stands alone and is read on a phone: let it fill most of the box, with no letters under `4cqmin`. In a tall box put side by side what stood side by side only when it stays that large. Leave the ground see-through: the look's own lies behind it |
| `Graphic` | is one still picture without a ground. `stillAtMs` says of which moment |

Up to 30 ms a picture it plays smoothly. A heavier one is never refused: the preview leaves pictures out, and the export takes longer.

## It is tried first

Each piece is run before it counts: at five moments, twice, in another order, and in a tall box. You are told what went wrong, with the line of your script, and what it wrote to the console, such as a shader that doesn't compile.

| You read | Do |
| --- | --- |
| "At 2.4 s it shows another picture when other moments were drawn before it." | Something adds up, or is measured before all is set. Work it out from `ms` |
| "It asks for https://…, and nothing is fetched while it plays." | Send the file along |
| "It doesn't come to an end at 2.4 s." | A loop never stops, or a promise is never kept |
| "It has a script in an attribute, such as onclick, or writes one while it runs. Only what stands in a <script> of yours runs." | Move it into your `<script>`, with `addEventListener` |
| "Nothing of it can be seen." | It draws outside the box, or not at all |

Then look at it with `look_at_moments(lookId, pieceId, momentsMs)`: that it runs doesn't say that it is good.
