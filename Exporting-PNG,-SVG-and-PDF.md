OSMD supports exporting PNG and SVG via javascript, also browserless and server-side.<br>
PDF export is a feature of our demo that's not directly supported in OSMD, but can be tested for demonstration purposes.

## PNG and SVG export

For PNG and SVG, use the script in `test/Util/generateImages_browserless.mjs`:<br>
usage:<br>
`node test/Util/generateImages_browserless.mjs osmdBuildDir sampleDirectory imageDirectory svg|png [width|0] [height|0] [filterRegex|all|allSmall] [--debug|--osmdtesting] [debugSleepTime]`<br>
  (use pageWidth and pageHeight 0 to not divide the rendering into pages (endless page))

example:<br>
`node test/Util/generateImages_browserless.mjs ../../build ./test/data/ ./export png`

The script renders with the build in `build/opensheetmusicdisplay.min.js`, so run `npm run build` after changing the code (it warns if the build is older than a file in src/).
It also writes a `source_commit.txt` into the image directory, with the git branch and commit the images were generated from, see [[Testing]].
The package.json has commands for it, e.g. `npm run generatePNG` and `npm run generateSVG` (all samples in test/data into ./export).
Very tall pages (over the canvas limit of 32767 px) are saved in further PNG images, e.g. `ActorPreludeSample.xml_1_tile2.png` (OSMD 2.3.0+).

In the browser, the SVG backend's output is the `<svg>` element(s) in your container, e.g. `osmd.container.querySelector("svg").outerHTML`, one per page with a page format like A4.
If you use incremental rendering (`renderNext()`), call `osmd.renderRemaining()` first, so that the export contains every system.

Some more information might be found in [issue #670](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/670), especially historically on the implementation.

## PDF export
PDF export is not directly supported in OSMD, though it is a feature in [our demo](https://opensheetmusicdisplay.github.io/demo/) (click the `Generate PDF` button).<br>
The code for this is in the [demo index.js](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/9beed895e83efa9a75bc1486fc0649d01d1b4a88/demo/index.js#L967) (note this is a permalink to the version line of code at time of writing, there might be future updates).<br>
The PDF libraries we use have [some issues](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues?q=pdf) like [transparency](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/1296), and it was so far always just intended for demonstration purposes, which is why we don't declare this an official feature with direct support.<br>
We invite others to look for better PDF libraries, or to try to fix the current issues and submit a pull request.

