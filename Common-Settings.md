The settings that are asked for most, each one checked to change the rendering (OSMD develop after 2.3.1, default sample of the demo).

There are two kinds of settings:
* **Options** ([IOSMDOptions](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/OpenSheetMusicDisplay/OSMDOptions.ts)): given to the constructor or to `osmd.setOptions({...})`. These are the supported settings.
* **EngravingRules** ([EngravingRules.ts](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/MusicalScore/Graphical/EngravingRules.ts)): `osmd.EngravingRules.SomeRule = value`. More detailed, but not all of them are meant to be changed. Up to OSMD 2.3.1, 64 of them had no effect at all; they are removed after 2.3.1 (list: [PR 2015](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/pull/2015)). Where a rule has no effect yet, its comment says so.

After changing a setting, call `osmd.render()`. You can try all of them in the browser console of the [demo](https://opensheetmusicdisplay.github.io/demo/), where `osmd` is the instance.

Distances and text heights are in units: 1 unit is the distance between two lines of a staff, 10 pixels at zoom 1.

```js
const osmd = new opensheetmusicdisplay.OpenSheetMusicDisplay(container, { drawTitle: false }); // options
osmd.EngravingRules.PageLeftMargin = 2; // a rule
osmd.load(url).then(() => osmd.render());

// later:
osmd.setOptions({ drawPartNames: false });
osmd.EngravingRules.LyricsHeight = 2.5;
osmd.render();
```

## Size of the score
```js
osmd.Zoom = 1.5; // 1 is the default: 150% means larger notes and fewer measures per system
osmd.render();
```
For less space around and between the notes instead of a smaller score, there is the option `drawingParameters: "compact"`, or `"compacttight"`, which also reduces the margins and hides the title and part names.

## Measures per system, system breaks
| Setting | Effect |
|---|---|
| `osmd.EngravingRules.RenderXMeasuresPerLineAkaSystem = 4` | 4 measures in every system. 0 (default): as many as fit. Too many for the width get crowded: zoom out or widen the container. |
| option `newSystemFromXML: true` | Starts a new system where the MusicXML has one (`<print new-system="yes"/>`). Default false. |
| option `newPageFromXML: true` | The same for pages (`new-page="yes"`), with a `pageFormat` like `"A4_P"`. |
| `osmd.EngravingRules.FixedMeasureWidth = true` | All measures of a system get the same width. |
| option `stretchLastSystemLine: true` | The last system is stretched to the full width. Default false. |
| option `pageFormat: "A4_P"` | Pages instead of one endless page (`"Endless"`, the default): `"A4_P"`, `"A4_L"`, `"Letter_P"`, `"Letter_L"`, ... |
| option `renderSingleHorizontalStaffline: true` | The whole score in one system (scroll horizontally). |

## Margins
| Rule (default) | Effect |
|---|---|
| `PageLeftMargin`, `PageRightMargin` (5) | Space left and right of the systems. |
| `PageTopMargin`, `PageBottomMargin` (5) | Space above the title (or the first system) and below the last system. |
| `SystemLeftMargin` (0) | Additional space left of each system. |
| `TitleTopDistance` (5), `TitleBottomDistance` (1) | Additional space above the title, and between the title block and the first system. |

## Distances between staves and systems
OSMD places the staves by their content (notes, lyrics, dynamics), so these are minimum distances, not fixed ones:

| Rule (default) | Effect |
|---|---|
| `MinimumStaffLineDistance` (4) | Minimum distance between two staves of a system, from the bottom line of one to the top line of the next. |
| `MinSkyBottomDistBetweenStaves` (1) | Minimum free space between the lowest element of a staff and the highest element of the staff below. |
| `MinimumDistanceBetweenSystems` (7) | Minimum distance between two systems. |
| `MinSkyBottomDistBetweenSystems` (5) | Minimum free space between the lowest element of a system and the highest element of the next. |

## Hiding clefs, key and time signatures, and other elements
| Setting | Effect |
|---|---|
| `osmd.EngravingRules.RenderClefsAtBeginningOfStaffline = false` | No clefs at the beginning of the systems. |
| `osmd.EngravingRules.RenderKeySignatures = false` | No key signatures. |
| option `drawTimeSignatures: false` (rule `RenderTimeSignatures`) | No time signatures. |
| options `drawTitle`, `drawSubtitle`, `drawComposer`, `drawLyricist` | Each part of the title block. `drawCredits: false` hides all of them. `drawTitle: false` hides the subtitle too: to show both again, give `drawTitle: true, drawSubtitle: true`. |
| options `drawPartNames`, `drawPartAbbreviations` | The instrument names left of the first system, and their abbreviations left of the following systems. |
| options `drawMeasureNumbers`, `measureNumberInterval: 1`, `drawMeasureNumbersOnlyAtSystemStart` | Measure numbers: none, at every measure (default: every second), only at the start of a system. |
| options `drawLyrics`, `drawFingerings`, `drawSlurs`, `drawMetronomeMarks` | Lyrics, fingerings, slurs, metronome marks. |

## Text sizes and font
| Setting (default) | Text |
|---|---|
| `SheetTitleHeight` (4), `SheetSubtitleHeight` (2), `SheetComposerHeight` (2), `SheetAuthorHeight` (2) | Title, subtitle, composer, lyricist. |
| `LyricsHeight` (2) | Lyrics. |
| `MeasureNumberLabelHeight` (1.5) | Measure numbers. |
| `InstrumentLabelTextHeight` (2) | Instrument (part) names. |
| `ChordSymbolTextHeight` (2) | Chord symbols. Set it before `load()`, or call `osmd.updateGraphic()` before `render()`: chord symbols are created with the notes. |
| option `defaultFontFamily: "Arial"` ("Times New Roman") | The font of all texts. The font has to be available in the browser. |

(The demo itself uses a smaller title than the default on its page.)

## Colors
See the options `defaultColorMusic`, `defaultColorNotehead`, `defaultColorStem`, `defaultColorRest`, `defaultColorLabel`, `defaultColorTitle`, `pageBackgroundColor` and `darkMode` in [IOSMDOptions](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/OpenSheetMusicDisplay/OSMDOptions.ts), and [[Exploring the Demo]] for coloring single notes. The note, stem and rest colors apply when the score is loaded: set them before `load()`, or call `osmd.updateGraphic()` before `render()`.
