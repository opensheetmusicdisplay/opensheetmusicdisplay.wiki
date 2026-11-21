## Learning OSMD

To get to know what OSMD can do, try [[Exploring the Demo]]!

## Quickstart (Plain Javascript/HTML)

This is a simplification of our [Plain Javascript usage example](https://github.com/opensheetmusicdisplay/RawJavascript-usage-example) index.html:
```html
<div id="osmdContainer"></div>
<script src="opensheetmusicdisplay.min.js"></script>
<script>
  var osmd = new opensheetmusicdisplay.OpenSheetMusicDisplay("osmdContainer");
  osmd.setOptions({
    backend: "svg",
    drawTitle: true,
    // drawingParameters: "compacttight" // don't display title, composer etc., smaller margins
  });
  osmd
    .load("https://opensheetmusicdisplay.github.io/demo/MuzioClementi_SonatinaOpus36No1_Part1.xml")
    .then(
      function() {
        osmd.render();
      }
    );
</script>
```

(Get the latest OSMD release min.js [here](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/releases), or use `https://unpkg.com/opensheetmusicdisplay@3.0.0/build/opensheetmusicdisplay.min.js` as the script's `src` for a quick try.)

The sample is loaded from our demo on GitHub Pages, which allows other sites to load it (CORS, see [Plain Javascript](#plain-javascript)).
To load a file from another server, that server has to allow it too.

For more details, see below, especially the [Plain Javascript section](#plain-javascript) and [usage example project](https://github.com/opensheetmusicdisplay/RawJavascript-usage-example).

For further options, see [IOSMDOptions](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/master/src/OpenSheetMusicDisplay/OSMDOptions.ts).

## Importing OSMD

Upgrading from OSMD 2.x to 3.0.0: see [[Upgrading]].

How to include OSMD in your software depends on which dynamic module loader you use.

These usage examples for OSMD are available from [our Github organization page](https://github.com/opensheetmusicdisplay):
* [webpack](https://github.com/opensheetmusicdisplay/webpack-usage-example)
* [SystemJS](https://github.com/opensheetmusicdisplay/systemjs-usage-example) (from 2018, not updated since)
* [Plain Javascript/HTML](https://github.com/opensheetmusicdisplay/RawJavascript-usage-example)
* [External: Vue example project](https://github.com/nicolas-cardona/vuejs2-opensheetmusicdisplay) ([see this issue](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/554#issuecomment-1856337405))

<!--
* [Browserify](https://github.com/opensheetmusicdisplay/browserify-usage-example):
Removed for now. There's no code in that project.
-->

Also, there's a [React Component (WIP)](https://github.com/opensheetmusicdisplay/react-opensheetmusicdisplay) and an [Angular OSMD-Component (3rd party)](https://gitlab.com/tomasjmonteiro/angular-utils#readme)

We offer an [npm package](https://www.npmjs.com/package/opensheetmusicdisplay) containing the build and its TypeScript type definitions.

You can also import OSMD more simply with plain html and javascript, see the [Plain Javascript section](#plain-javascript).

### npm and TypeScript
```bash
npm install opensheetmusicdisplay
```
```typescript
import { OpenSheetMusicDisplay } from "opensheetmusicdisplay";

const osmd: OpenSheetMusicDisplay = new OpenSheetMusicDisplay(document.getElementById("osmdContainer"), {
  backend: "svg",
  drawTitle: true,
});
await osmd.load(urlOrXmlString);
osmd.render();
```
All public classes are exported from the package's entry point, e.g. `Cursor`, `GraphicalNote`, `TransposeCalculator`, `IntervalTransposeCalculator` and `BrailleConverter`.
The [webpack usage example](https://github.com/opensheetmusicdisplay/webpack-usage-example) is a complete project like this.

### Mobile and server-side

**Mobile app integration** is also possible, though a bit trickier.
You could use a WebView and load OSMD on a page, as in the plain javascript example.

You can also use a node script to **generate PNGs and SVGs browserless** (e.g. server-side),<br>
see [[Exporting PNG, SVG and PDF]], [generateImages_browserless.mjs](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/test/Util/generateImages_browserless.mjs), and its usage in [package.json (generate commands)](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/package.json).

### Plain Javascript
First, you need the .js binary. Either download it from our [Github Releases](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/releases)
or [build it](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Build-Instructions) to use the latest develop branch version.

* OSMD can be loaded in the browser with a global statement like:
```html
<script src="opensheetmusicdisplay.min.js"></script>
```

This exposes the `opensheetmusicdisplay` object (with `opensheetmusicdisplay.OpenSheetMusicDisplay` and the other classes) to the `window` scope.

Alternatively, to import OSMD from a hosting server, you can use something like this:
```html
<script src="https://unpkg.com/opensheetmusicdisplay@3.0.0/build/opensheetmusicdisplay.min.js"></script>
```
(replace 3.0.0 with the [latest release](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/releases))<br>
This is useful for testing in a live sandbox environment, e.g. jsfiddle.
But be aware that this .min.js is about 1.5 MB in size (about 370 KB gzipped), taking some load time and bandwidth for every use.


To start displaying MusicXML documents, just pass the ID of a `div` element from your HTML to the constructor :
```javascript
var osmd = new opensheetmusicdisplay.OpenSheetMusicDisplay("div-container", {
  autoResize: true, // just an example for an option, no option is necessary.
  backend: "svg",
  drawTitle: true,
  // put further options here
});
```

(for information about options, see the section [OSMD Options](#osmd-options) below)

This is equivalent to:
```javascript
var container = document.getElementById("div-container");
var osmd = new opensheetmusicdisplay.OpenSheetMusicDisplay(container);
```

A MusicXML document can be loaded with:
```javascript
var loadPromise = osmd.load("http://www.example.org/my-score.xml");
```

As the argument to `load`, one can specify the URL of a XML/MXL document, or pass the document itself (as a string, or as a Javascript `Document` object).

Notice that `load` returns a promise object that we want to capture in a variable.

Note that to load a file the server and/or browser need to have [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) enabled. For security reasons you can't load files from your local file system in most browsers by default (unless it's chosen by the user via file dialog).
You can instead use a local server, see the [Plain Javascript example repo and README](https://github.com/opensheetmusicdisplay/RawJavascript-usage-example) for more details.

If you haven't set the container width via CSS or inline styling, do so before rendering:
```javascript
container.style.width = "720px";
```

After the `load` promise resolves we can render the sheet music with the `render` method:
```javascript
loadPromise.then(function(){
     osmd.render();
});
```

For transposing, see [[Transposing]]. The `TransposeCalculator` and `IntervalTransposeCalculator` are part of the build (`opensheetmusicdisplay.TransposeCalculator`), no plugin file is needed.

### Large scores: incremental rendering
`render()` lays out and draws the whole score before anything is shown. For a long score, `renderNext()` (OSMD 2.0.0+) draws it batch by batch, about 8 measures, ending on a whole system, so the first systems appear quickly:
```javascript
osmd.load(url).then(function() {
  // draws the first batch now, and the next ones when the user scrolls near the end of what is drawn:
  osmd.enableIncrementalRenderingOnScroll(); // or e.g. { measures: 16, scrollElement: myScrollingDiv }
});

// or drive it yourself:
const result = osmd.renderNext({ measures: 8 }); // or { systems: 2 }. result.done, result.renderedMeasures, result.totalMeasures
// before exporting or printing, draw the rest at once:
osmd.renderRemaining();
```
It works for the endless page (the default `pageFormat`) and for `renderSingleHorizontalStaffline`.
Like `render()`, a session lays the score out at the container's width when it starts.
With `autoResize` (on by default), a change of the container's width calls `render()`, which draws the whole score.
To stay incremental after a resize, set `autoResize: false` and start a new session yourself: `osmd.resetIncrementalRendering()`, then `renderNext()` or `enableIncrementalRenderingOnScroll()`.
In a container without a width (e.g. a hidden one), no session starts: `renderNext()` logs a warning and returns `done: true` with 0 measures (OSMD 3.0.0+).
See the JSDoc of `renderNext()` in [OpenSheetMusicDisplay.ts](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/OpenSheetMusicDisplay/OpenSheetMusicDisplay.ts), and the incremental rendering checkbox in the local demo.

## OSMD Options

Since OSMD 0.5.1, the constructor takes only one optional [IOSMDOptions object](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/master/src/OpenSheetMusicDisplay/OSMDOptions.ts) argument besides the HTMLElement container.<br>

For example: <br>
```
var osmd = new OpenSheetMusicDisplay(div, {
  autoResize: false,
  backend: "canvas",
  drawingParameters: "compacttight", // more compact spacing, less padding
  drawTitle: false, // included in "compacttight"
  pageFormat: "A4_P",
});
```
will set up OSMD in [compact mode (see setForCompactMode)](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/master/src/MusicalScore/Graphical/DrawingParameters.ts) so it uses less space,<br>
not displaying the title header and instrument names.<br>
(`drawingParameters: "compact"` does the same with the default margins, `"compacttight"` also reduces margins etc.)

For other options, check the IOSMDOptions interface in [OSMDOptions.ts](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/master/src/OpenSheetMusicDisplay/OSMDOptions.ts).

You can alternatively simply use the default options with:<br>
`var osmd = new OpenSheetMusicDisplay(div);`.

You can also set the options during runtime with `osmd.setOptions(optionsObject)`, also the render backend.<br>
To take effect, most of them need a call of `osmd.render()` afterwards.

To change the size of the score, set the zoom (not an option, 1 is the default size) and render again:
```js
osmd.Zoom = 1.5; // 150%: larger notes, fewer measures per system
osmd.render();
```
For measures per system, margins, staff distances, text sizes and hiding the clef, key or time signature, see [[Common Settings]].

For the first argument and how to use the OSMD object, see the [Plain Javascript section](#plain-javascript).

For more detailed but sometimes experimental options, you can try to modify some [EngravingRules](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/master/src/MusicalScore/Graphical/EngravingRules.ts):
```js
osmd.EngravingRules.StaffLineColor = "#AABBAA"; // grey instead of black
```
However, we can not support arbitrary modification of EngravingRules, because there are too many, and many of them are not supposed to be modified. For fully supported options, it's better to stick to OSMDOptions (though e.g. colors or StaffLineWidth should be safe to change).

### Automatic resize
OSMD renders the music sheet again when the width of its container changes, so that it always fits the container.<br>
This is enabled by default, but can be deactivated by an [IOSMDOptions](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/OpenSheetMusicDisplay/OSMDOptions.ts) parameter:
```javascript
var osmd = new opensheetmusicdisplay.OpenSheetMusicDisplay(container, {autoResize: false});
```
With `autoResize: false`, the score is only rendered when you call `osmd.render()`, e.g. from your own resize handling.

What "the width changes" means depends on the version:
* Up to OSMD 2.3.1, OSMD listens to the window's `resize` event and calls `osmd.render()` after each resize. A container that changes its width without a window resize (a sidebar that opens, a split pane, a tab that is shown) is not rendered again: call `osmd.render()` yourself then.
* Since OSMD 3.0.0, OSMD observes the container itself (with a [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver); in a browser without it, the window's `resize` event as before). It renders again 200 ms after the container's width last changed, whatever the cause: the window, a sidebar, a split pane, a flexbox. A change of the height alone does nothing.

Good to know (OSMD 3.0.0+):
* **Hidden containers:** a `render()` while the container has no width (`display: none`, a tab that isn't shown, an element that isn't in the document) is skipped with a console warning, instead of laying out one measure per system. With `autoResize`, the score is rendered once the container gets a width; without it, call `render()` again when it's visible.
* **Flexbox:** a flex item doesn't get narrower than its content by default, and the rendered SVG has a fixed width, so a container that is a flex item grows but doesn't shrink (see [issue 331](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/331)). Give the container `flex: 1 1 0; min-width: 0;` (or another width that doesn't depend on its content).
* **The page's scrollbar:** where scrollbars take space, a score taller than the window makes the scrollbar appear after the first render, which narrows the container. This doesn't render again, so the first rendering is wider than the container by the scrollbar. To avoid that, reserve the scrollbar's space with the CSS `scrollbar-gutter: stable` (or `overflow-y: scroll`) on the scrolling element, e.g. `html`.
* **Your own elements in the container** (an overlay, a loading indicator) stay: `render()` only removes the pages OSMD drew itself. (Up to 2.3.1, every render after the first one removed all children of the container.)
* **Elements you changed in the score:** a render replaces the SVG elements, also an automatic one. If you color notes or add listeners to them, do it in the `onRender` option, which is called after each `render()` and each `renderNext()` batch:
```javascript
var osmd = new opensheetmusicdisplay.OpenSheetMusicDisplay(container, {
  onRender: function (info) { // info.incremental: a renderNext() batch; info.done: all measures are drawn
    highlightMyNotes();
  }
});
```

### Removing an instance: destroy(), dispose() and clear()
For apps that create and remove OSMD instances while the page stays open, e.g. a React or Vue component:
* `osmd.destroy()` (OSMD 3.0.0+) ends the use of an instance and leaves its container as OSMD found it: it releases the score, aborts a `load()` that is still in progress, removes OSMD's observers and listeners, and removes the instance's pages and cursors from the container. Other elements in the container stay. Afterwards `load()` is rejected and `render()` throws: create a new instance to show a score again, in the same container or another one.
* `osmd.dispose()` only removes OSMD's observers and listeners. The drawing stays in the container, and the instance can still load and render. Use it to keep a rendered score as a static image.
* `osmd.clear()` empties the drawing and releases the score's memory; the instance stays ready for the next `load()`.

A new instance for a container replaces the drawing that an earlier instance left there (OSMD 3.0.0+; before, the container showed both scores). Use one container per instance: two instances can't draw into the same container at once.

Call `destroy()` in your component's cleanup, e.g. in React:
```javascript
useEffect(() => {
  const osmd = new OpenSheetMusicDisplay(containerRef.current);
  osmd.load(url).then(() => osmd.render()).catch((error) => {
    if (error.name !== "AbortError") { // not an error: the load was aborted by destroy()
      console.error(error);
    }
  });
  return () => osmd.destroy();
}, [url]);
```
(In Vue: `onUnmounted(() => osmd.destroy())`. Up to 2.3.1: `osmd.clear(); osmd.dispose(); container.innerHTML = "";`.)

**Loading several scores in a row:** since OSMD 3.0.0, the last `load()` call sets the score, also when an earlier file arrives later. A `load()` that hasn't finished when you call `load()` again, `clear()`, `dispose()` or `destroy()` is aborted: its promise is rejected with an error whose `name` is `"AbortError"`, which your `catch` can ignore, as in the example above.

### Part/Instrument selection

You can choose not to render certain parts contained in the XML (e.g. instead of voice+piano, just show voice), see here:
https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Exploring-the-Demo#part-selection-not-rendering-individual-partsinstruments

In general, we recommend the [Exploring the Demo page](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Exploring-the-Demo) as a next step to try out some things interactively and get to know OSMD better.