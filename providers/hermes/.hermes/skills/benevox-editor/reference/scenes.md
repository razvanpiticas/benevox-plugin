# Writing a scene

A scene is a page of the web that you write for one stretch of a video: HTML, CSS, SVG, canvas, WebGL, WebGPU, three.js, Lottie, p5, any library, any font, any file. Benevox asks it for one picture after the other, in the preview and in the exported file alike. There is no list of what it may show and no highest size, length or number.

## Files

Work in a folder of your own on this computer. `put_scene_files(projectId, runId, from, to)` puts it into the project's folder with the same names. Texts (`.html`, `.css`, `.js`, `.json`, `.svg`, `.glsl`) go to Benevox's server as code, up to 16 MB for a scene. Pictures, clips, sounds, fonts, models stay on this computer, and so does every text that you name in `keepHere`: libraries and data belong there. Send again what changed: every scene that uses the file shows it.

Pages name files as on any site: `<script src="../shared/move.js">`, `url(paper.webp)`, `import`, `fetch("data.json")`. A page’s own folder counts, or its `<base href="/">`. The same rule applies to `piece.scene()` and `data-scene`. Nothing is fetched from the internet while a scene plays: put the library, the font and the picture into the folder. What ten scenes share stands once in the folder.

## The page

```html
<!doctype html>
<style>.sheet { position: absolute; inset: 0; background: var(--background) }
  .line { position: absolute; left: 8cqw; bottom: 20cqh; width: 60cqw; height: 1cqh; background: var(--highlight); transform-origin: left; animation: lit .3s var(--at-lit) both }
  @keyframes lit { from { scale: 0 1 } }</style>
<div class="sheet"></div>
<div class="line"></div>
<script>document.querySelector(".sheet").textContent = piece.settings.title</script>
```

The box is as large as the video: `piece.width` by `piece.height` points. Place by `%`, `cqw` and `cqh`, so another size of the video works. What you leave empty is see-through, with soft edges. Letters, HTML and SVG are drawn anew in every size. A canvas or a renderer is too when you size it by `devicePixelRatio`: `canvas.width = piece.width * devicePixelRatio`, `renderer.setPixelRatio(devicePixelRatio)`.

If you draw with WebGL or WebGPU, check the result of `canvas.getContext("webgl2")` or `await navigator.gpu?.requestAdapter()` before using it. A computer can draw the video with its processor and still lack either one. When possible, draw the same scene in 2D canvas or SVG if that happens. Keep the timing and settings the same. If the scene depends on a missing feature, throw an error naming the feature so the trial can explain what is missing. Check the picture with `see_video` before you finish.

## Time

You never play. You are asked for a moment, in any order. Three ways, found by themselves; say `piece.plays` to be sure.

| Way | You write | Costs |
| --- | --- | --- |
| `"Moments"` | CSS and SVG animations and the browser's own (set for you), or `piece.onMoment = ms => {…}` that works everything out from `ms`. GSAP: `timeline.totalTime(ms / 1000 + 1e-5)` of a paused one, for it does nothing when it is asked for the moment at which it stands. Lottie: `goToAndStop(ms, false)`. three.js: place, then `renderer.render(…)`, with `preserveDrawingBuffer: true` | nothing |
| `"Ticks"` | a live page: `requestAnimationFrame`, timers, `Date`, `Math.random()`. It gets every 1/60 s from its beginning, in turn | a jump into its middle takes a moment |
| `"Steps"` | what builds on its last picture: `piece.stepsASecond = 60`, `piece.onStart = () => {…}`, `piece.onStep = n => {…}`, then draw in `onMoment`. `piece.keep = () => state` and `piece.restore = state => {…}` make jumps quick | the same |

`onMoment` may answer a promise. A picture may take as long as it needs: call `piece.atWork(share)` now and then, or say `piece.takesMs`. `piece.ready = promise` when something has to be loaded first. `piece.cuts = [2000, 4100]` names the hard cuts inside the scene.

## What you are told

| | |
| --- | --- |
| `piece.ms`, `piece.lengthMs`, `piece.frameRate` | since the scene began; how long it is; pictures a second |
| `piece.settings.<id>`; in CSS `var(--set-<id>)` | what the founder set. A picture, clip or sound is an address, a table is rows of texts, yes or no is `true` or `false` |
| `piece.moments.<id>`; in CSS `var(--at-<id>)` | when a thing happens that hangs on a word or a beat, on this scene's clock. `animation: lit .3s var(--at-lit) both` needs no script |
| `piece.words` | what is said while the scene is seen: `text`, `startMs`, `endMs`, `sentence`, `voice`. Both times count from the start of this scene. Cut words are not in it, corrected ones as corrected |
| `piece.sound.all`, `piece.sound.by["song.wav"]` | what is heard now: `loudness`, `low`, `middle`, `high` from 0 to 1, `spectrum` with 64 bands from low to high |
| `piece.beats` | an array of beat times in milliseconds from this scene’s start, empty without a song |
| `piece.before`, `piece.after` | the scenes beside it: `name`, `lengthMs`, `settings`, `things` |
| `piece.under[0]`; `<canvas data-under="0">` | the picture that lies under the scene now, as a canvas that stays the same: bend it in a shader, blur it with CSS, cover a part of it |
| `piece.colours.main`, `second`, `text`, `background`, `highlight` and the look's others by their id; `var(--main)` | the look's colours |
| `piece.fonts.heading`, `body`; `var(--font-heading)`; `piece.logoOn(colour)`; `piece.isDark` | the look's fonts and logo |
| `piece.isForFile` | false in the preview. A scene with computed light draws a quick picture then, and the complete one when it is true |

A new value of a setting begins the scene anew. Fonts are there before your first script.

## A clip in it

`<video src="clips/book.webm" data-from="400">` begins 0.4 s after the scene, `data-clip-from` says where in the clip, `data-loop` repeats it, and `data-speed` how fast: `"50"` for half as fast all the time, or points of time and percent, `"0:100 1200:10 2000:0 3000:-100"`: 0 stands still, below 0 goes back. It is set to the moment for you. See-through clips are WebM. With `data-heard` its own sound is heard; how loud, say in `clipVolumes`. Draw a video into a canvas or a texture as you like.

## A page in a page, and HTML in 3D

`<canvas data-scene="cards/number.html" data-from="1200" data-set-count="40">` shows another page as a picture, with its own clock and settings. In code: `const screen = piece.scene("phone/app.html", { width: 1170, height: 2532, fromMs: 0, settings: {…} })` answers a canvas that stays the same: `new THREE.CanvasTexture(screen)`, and `texture.needsUpdate = true` at every moment.

## From one scene to the next

A scene with `between: { from, to, lengthMs }` stands in the middle of their edge and gets both: `piece.under[0]` is what goes, `piece.under[1]` what comes, both moving, and it shows what is seen meanwhile. It may last as long as you like. Of the two scenes the first goes on past its end meanwhile, and the second begins with the change: `piece.lengthMs` and `piece.moments` say so. Work by `piece.ms / piece.lengthMs`. On a jump of a recording it is `set_crossfade` with `page`.

A thing that flies over: name it in both scenes with `data-thing="word"`, and name it in `flies`. It is left out of both pictures, and you get it apart: `piece.before.things.word` and `piece.after.things.word`, each with `picture` and `place` (`x`, `y`, `width`, `height` as shares). Draw it on its way.

## Motion blur

It is made for you, exactly, when the video or the scene has it on: up to 64 moments and more become one picture. Name hard cuts in `piece.cuts`. A part that must stay sharp gets `data-sharp`; code draws it by `piece.pictureMs` in place of `piece.ms`. What a loop moves from tick to tick can't be blurred; with steps, go on by `piece.sinceStepMs` in `onMoment`.

## What a founder can change

`settings` of `set_scene`: questions in plain words, each with one control. `Text`, `Number` with `min`, `max`, `step`, `unit`, `Colour` (`main`, an id, or `#rrggbb`), `YesNo`, `Choice`, `Font`, `Picture`, `Clip`, `Sound`, `Table`. Offer what they would want to change without you. Say what the scene shows in `shows`, in one or two plain sentences: they read it.

## Quick to export again

Only what changed is made again. A scene that writes the words of a whole video changes with every word: make one for each voice file. A scene that needs more than a picture's time is drawn ahead and then plays smoothly.

## It is tried first

`set_scene` puts the scene into the video and answers what happened when it was run through: faults with their moment, file and line, what it wrote to the console, and notes. `Waiting` says that this isn't over yet: ask `read_scene` in a moment. A fault stops only this scene: its last good picture stands from there on. Then look at it with `see_video`: that it runs doesn't say that it is good.

## Two more timings

For a page at a recording's jump, `piece.cutAtMs` gives the jump on the page's clock.
With steps and `piece.keep`, set `piece.keepEverySeconds` to change how often the state is saved.
The default is once a second.
