## Upgrading to 3.0.0

OSMD 3.0.0 removes what OSMD changed outside its own instance (the `Array` prototype, loglevel's root logger, shared statics) and old API without effect. Most apps that create an `OpenSheetMusicDisplay`, `load()` and `render()` need no change. Check the points below that concern your app; the complete list is in the [changelog](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/CHANGELOG.md) (BREAKING CHANGES of 3.0.0).

### Installing: vexflow and loglevel
Installing OSMD no longer installs vexflow and loglevel: both are inside OSMD's build. If your app imports `"vexflow"` or `"loglevel"` itself, add them to your own package.json:
```
npm install vexflow@1.2.93 loglevel
```
Such an import of `"vexflow"` always was a second, unpatched copy beside the one in OSMD's build.

### Arrays: last(), contains() and clear()
OSMD no longer adds `last()`, `contains()` and `clear()` to `Array.prototype` of the page, nor to the `Array` type of TypeScript projects that import OSMD (the compiler shows where you used them). Replace them with:
```javascript
array[array.length - 1] // instead of array.last()
array.includes(element) // instead of array.contains(element)
array.length = 0;       // instead of array.clear()
```
Defining the methods on `Array.prototype` again in your app is not recommended: it can clash with other libraries or a future standard method.

### Logging
`osmd.setLogLevel()` sets OSMD's own loglevel logger, named `"OSMD"`, instead of loglevel's root logger, and no longer saves the level in localStorage: the level lasts until the page reloads, and it applies to all OSMD instances on the page.
```javascript
osmd.setLogLevel("warn"); // trace, debug, info, warn, error or silent
```
If your app imports OSMD's TypeScript sources (instead of the build that the npm package's entry point is) and sets loglevel's root level after the import to control OSMD's output, call `osmd.setLogLevel()`, `loglevel.getLogger("OSMD").setLevel()` or `loglevel.rebuild()` instead.

### Loading
* **Aborted loads:** a `load()` that hasn't finished when you call `load()` again, `clear()`, `dispose()` or `destroy()` is rejected with an Error whose `name` is `"AbortError"`, instead of resolving. Its `.then(() => osmd.render())` doesn't run, and your `catch` can ignore it:
```javascript
osmd.load(url).then(() => osmd.render()).catch((error) => {
  if (error.name !== "AbortError") { // not an error: another load() or destroy() came first
    console.error(error);
  }
});
```
* **Errors for an XML string or Document** are a rejected promise instead of an exception thrown by `load()`: handle them in `catch` (or `try` around `await osmd.load(...)`).
* **Error messages changed**, if your app checks their text: "given music sheet was incomplete or could not be loaded." is now "OpenSheetMusicDisplay: The given music sheet was incomplete or could not be loaded: " followed by the reason. Malformed XML gives "OpenSheetMusicDisplay: The XML is malformed: ..." with the parser's line and column, and "Invalid MXL file" is followed by the reason.
* **Only the string given to `load()` can be a URL:** if the text of a Blob, of an MXL file's score or of a URL's response isn't XML, `load()` rejects with "The file is not MusicXML" instead of requesting that text as a URL.
* **Zoom:** `load()` and `clear()` keep `osmd.Zoom` instead of setting it back to 1.0. If you relied on that, set `osmd.Zoom = 1` yourself.

### Rendering into your container
* `render()` removes only the pages it drew itself, not all children of the container: your own elements in the container (an overlay, a loading indicator) stay. If you relied on `render()` removing them, remove them yourself.
* With `autoResize` (the default), OSMD renders again when the container's width changes, e.g. from a sidebar or a flexbox, not only on window resizes. A `render()` into a container without a width (hidden) is skipped with a warning.
* To remove an instance, e.g. in a React or Vue component, call the new `osmd.destroy()`.

See [Automatic resize](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Getting-Started#automatic-resize) and [Removing an instance](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Getting-Started#removing-an-instance-destroy-dispose-and-clear) in [[Getting Started]].

### Removed and changed API
These were shared by all OSMD instances on the page, or had no effect anymore:

| Removed in 3.0.0 | Use instead |
| --- | --- |
| `MusicSheetCalculator.transposeCalculator` (static) | `osmd.TransposeCalculator` on each instance (code that already uses this setter needs no change), see [[Transposing]] |
| `MusicSheetCalculator.symbolFactory` (static) | `osmd.EngravingRules.SymbolFactory` |
| `MusicSheetCalculator.TextMeasurer` and `stafflineNoteCalculator` (static) | `osmd.EngravingRules.TextMeasurer` (each instance's own) |
| `InstantaneousDynamicExpression.dynamicToRelativeVolumeDict` and `staticConstructor()` | `osmd.EngravingRules.DynamicToRelativeVolumeDict` (`new EngravingRules().DynamicToRelativeVolumeDict` has the defaults) |
| the class `VexFlowBackends` (undefined at run time) | the enum `BackendType` |
| 64 EngravingRules without effect and the enum `PagePlacementEnum` (list: [PR 2015](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/pull/2015)) | nothing: remove the assignments from your code |
| the WebGL skyline settings: the option `preferredSkyBottomLineBatchCalculatorBackend`, the enum `SkyBottomLineBatchCalculatorBackendType` and the EngravingRules `PreferredSkyBottomLineBatchCalculatorBackend`, `DisableWebGLInFirefox`, `DisableWebGLInSafariAndIOS`, `SkyBottomLineWebGLMinMeasures`, `AlwaysSetPreferredSkyBottomLineBackendAutomatically`, `setPreferredSkyBottomLineBackendAutomatically()` | nothing: the WebGL backend was removed before |
| EngravingRules `SlurEndArticulationYOffset` and `SlurStartArticulationYOffsetOfArticulation` | nothing: they weren't read anymore |
| EngravingRules `SheetComposerSubtitleUseLegacyParsing` | nothing: the legacy parsing of title and composer (OSMD < 1.8.6) is removed |
| `ITextTranslation.defaultTextTranslation` | nothing |

Also changed:
* `ChordSymbolContainer.calculateChordText()` takes the transpose calculator as a new optional last parameter; without one it doesn't transpose.
* `InstantaneousDynamicExpression.Volume` and `MidiVolume` of a dynamic created by hand without a measure are undefined (NaN). Dynamics read from MusicXML always have a measure.
* Assigning `EngravingRules.unit` or `OpenSheetMusicDisplay.PageFormatStandards` is a TypeScript error (nothing changes at run time).
