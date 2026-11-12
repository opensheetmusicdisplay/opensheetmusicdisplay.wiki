This page follows a MusicXML document through OSMD, from `osmd.load()` to the drawn score, and names the classes doing each step.
It helps to find where to look when something is read, laid out or drawn differently than expected.

![OSMD Flow Image](https://user-images.githubusercontent.com/33069673/44876900-a3590600-aca2-11e8-99d5-21f3acc59adc.png)

The diagram's three blocks are the steps 2 (Reader), 3 and 4 (Calculator) and 5 (Drawer) below. In short:

| Step | Called by | Main classes | Result |
| --- | --- | --- | --- |
| 1. [Loading](#1-loading) | `osmd.load()` | `OpenSheetMusicDisplay`, `AJAX`, `MXLHelper` | the XML document |
| 2. [Reading](#2-reading-the-musicxml-into-the-data-model) | `osmd.load()` | `MusicSheetReader`, `InstrumentReader`, `VoiceGenerator` | `osmd.Sheet` (`MusicSheet`) |
| 3. [Creating the graphic](#3-creating-the-graphical-objects) | `osmd.load()` (`updateGraphic()`) | `GraphicalMusicSheet`, `VexFlowMusicSheetCalculator` | `osmd.GraphicSheet`, with its measures and notes |
| 4. [Layout](#4-layout) | `osmd.render()` | `MusicSheetCalculator`, `MusicSystemBuilder`, `SkyBottomLineCalculator` | systems and pages, positions of everything |
| 5. [Drawing](#5-drawing) | `osmd.render()` | `VexFlowMusicSheetDrawer`, `SvgVexFlowBackend` | the SVG (or canvas) in your container |

Steps 1 to 3 happen once per `load()`. Steps 4 and 5 happen in every `render()`, e.g. after a resize or a changed option, because the layout depends on the width.

## 1. Loading

`osmd.load(content)` ([OpenSheetMusicDisplay.ts](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/OpenSheetMusicDisplay/OpenSheetMusicDisplay.ts)) accepts:
* a URL of a MusicXML or .mxl file, which it fetches with `AJAX.ajax()` (the server has to allow it, see [CORS in Getting Started](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Getting-Started#plain-javascript)),
* the MusicXML as a string, or as an XML `Document`,
* a compressed MusicXML file (.mxl), as a binary string or a `Blob`, which it unzips first (`MXLHelper`, `MXLFile`, using JSZip),
* a `Blob` or `File` of either kind, e.g. from a file input.

A string is parsed with the browser's `DOMParser`. Before that, the option `onXMLRead` can modify the XML string.
OSMD then looks for the `score-partwise` element. (`score-timewise` MusicXML isn't supported: convert it to partwise first, e.g. with MuseScore.)

## 2. Reading the MusicXML into the data model

`MusicSheetReader.createMusicSheet()` ([ScoreIO/MusicSheetReader.ts](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/MusicalScore/ScoreIO/MusicSheetReader.ts)) creates the `MusicSheet`, which you get as `osmd.Sheet`:
* It reads the labels: title, subtitle, composer, lyricist and copyright, from `<work>`, `<movement-title>`, `<identification>` and the `<credit>`s.
* It reads the `<part-list>`: an `Instrument` for each `<score-part>`, in `InstrumentalGroup`s for the `<part-group>`s, with their names and abbreviations.
* Then it reads the score **measure by measure**, across all parts: for each measure number, every part's `InstrumentReader` ([ScoreIO/InstrumentReader.ts](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/MusicalScore/ScoreIO/InstrumentReader.ts)) reads its next `<measure>` into the same `SourceMeasure`.
  `readNextXmlMeasure()` goes through the measure's children in order: `<note>`, `<backup>` and `<forward>` (which move the current time), `<attributes>` (clef, key, time, staves, transposition), `<direction>` (dynamics, words, wedges, pedals, tempo, ...), `<harmony>` (chord symbols), `<barline>` (repeats, endings), `<print>` and `<sound>`.
  The `VoiceGenerator` creates the `VoiceEntry`s and `Note`s, with helpers in [ScoreIO/MusicSymbolModules](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/tree/develop/src/MusicalScore/ScoreIO/MusicSymbolModules) for expressions, lyrics, articulations, slurs, chord symbols and repetition instructions.
  The measure's duration, whether it is a pickup measure, and its absolute timestamp (in whole notes from the start) are set when all parts are read.
* After the last measure, it calculates the repetitions (repeat signs, endings, D.C., segno, ...: `RepetitionCalculator`) and the tempos (`TemposCalculator`), and initializes the `MusicPartManager`, which maps the score's timestamps to the playback order with repeats ("enrolled" timestamps). The cursor iterates this order with a `MusicPartManagerIterator`.

The data model, in short:
```
MusicSheet (osmd.Sheet)
├── Instruments[]: Instrument (a part) ── Staves[], Voices[]
└── SourceMeasures[]: SourceMeasure (one measure of all parts)
    └── VerticalSourceStaffEntryContainers[] (one per timestamp in the measure)
        └── StaffEntries[]: SourceStaffEntry (one per staff, e.g. two for a piano)
            └── VoiceEntries[]: VoiceEntry (one per voice: a note, chord or rest, with its articulations, lyrics, ...)
                └── Notes[]: Note (Pitch, Length, ties, slurs, ...)
```
See [[Music Sheet Object Model]] for how this differs from VexFlow's model.
Times and durations are `Fraction`s of a whole note, e.g. a quarter note has the `Length` 1/4.

## 3. Creating the graphical objects

At the end of `load()`, `updateGraphic()` creates the `GraphicalMusicSheet` (`osmd.GraphicSheet`) with a `VexFlowMusicSheetCalculator`.
Its `prepareGraphicalMusicSheet()` ([Graphical/MusicSheetCalculator.ts](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/MusicalScore/Graphical/MusicSheetCalculator.ts)) creates the graphical counterpart of each object of the data model:
* a `GraphicalMeasure` (a `VexFlowMeasure`) for each `SourceMeasure` and staff, in `osmd.GraphicSheet.MeasureList[measureIndex][staffIndex]`,
* in it, a `GraphicalStaffEntry` for each `SourceStaffEntry`, a `GraphicalVoiceEntry` for each `VoiceEntry` and a `GraphicalNote` for each `Note` (`graphicalNote.sourceNote` leads back to the `Note`),
* the accidentals (an `AccidentalCalculator` per staff, which knows the key and the accidentals earlier in the measure),
* the transposed pitches and chord symbols, if a [[transposition|Transposing]] is set,
* the stem directions, beams and tuplets, and the graphical lyrics, articulations and ornaments of each voice entry,
* the multiple rest measures, and the VexFlow objects that are drawn later, e.g. a `Vex.Flow.StaveNote` per voice entry (`VexFlowMeasure.graphicalMeasureCreatedCalculations()`).

None of this depends on the width, so `render()` reuses it. Since OSMD 2.3.0, `render()` creates it again by itself after a change of the transposition or of the visible voices, or when the measures to draw (`drawFromMeasureNumber`, `drawUpToMeasureNumber`) begin or end inside a multiple rest measure. After changing another option that applies in this step, e.g. `EngravingRules.RenderHiddenNotes`, call `updateGraphic()` yourself.

## 4. Layout

`render()` sets the page width to the container's width (in OSMD units: pixels / 10 / zoom, so 1 unit is the distance of two staff lines) and the page height from the `pageFormat` (or an endless page, the default), then calls `osmd.GraphicSheet.reCalculate()`, which runs `MusicSheetCalculator.calculate()`:
1. **Horizontal layout of each measure** (`calculateXLayout()`): for the measures of all staves at one measure index, VexFlow's `Formatter` aligns the voices and gives the minimum width the measure needs, widened e.g. for lyrics.
2. **Systems** (`calculateMusicSystems()`): the `MusicSystemBuilder` (`buildMusicSystems()`) fills each system (line) with measures until the next one doesn't fit the width anymore, or a break is given (the options `newSystemFromXML` and `newPageFromXML`, or `EngravingRules.RenderXMeasuresPerLineAkaSystem`). It adds the clefs, keys and time signatures at the start of each system (and the courtesy ones at its end), and stretches the measures to fill the width (`stretchMusicSystem()`). Then `formatMeasures()` lets VexFlow position the notes within each measure's final width, and the beams get their final slopes.
3. **Within each system**: rests, articulations, ties, tuplet numbers, and then the **sky line and bottom line** of each staff (`SkyBottomLineCalculator`): the highest and lowest point drawn at each x position. Since OSMD 2.0, they are calculated geometrically, from the extents of what VexFlow draws for each measure; before (and still with the option `useGeometricSkyBottomLineCalculation: false`), each measure was drawn on a hidden canvas to read its pixels, which is much slower. Everything placed above or below the staff avoids the elements already there by these lines, and adds itself to them, in this order: measure numbers, fingerings, slurs, glissandi, ornaments, trill and other wavy lines, octave shifts, chord symbols, dynamics, other expressions (words), pedals, endings (voltas), tempo marks, repetition words (D.C., Coda, ...), rehearsal marks, lyrics. So the order decides what is closer to the staff.
4. **Vertical layout** (`MusicSystemBuilder.calculateSystemYLayout()`): the distances between the staves of a system and between the systems, from their sky and bottom lines, and the pages, if a page format is set. Then the lines, brackets and braces joining the staves of each system are created, and the title, composer and other labels are placed (`calculatePageLabels()`).
5. The relative positions are turned into absolute ones (`GraphicalMusicSheet.transformRelativeToAbsolutePosition()`): every graphical object's `PositionAndShape` (a `BoundingBox`) has a `RelativePosition` to its parent and an `AbsolutePosition` on the page, see [Positioning in Exploring the Demo](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Exploring-the-Demo#positioning-measures-in-osmdvexflow).

Many distances and switches of this step are [EngravingRules](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/MusicalScore/Graphical/EngravingRules.ts) (`osmd.EngravingRules`).

## 5. Drawing

`VexFlowMusicSheetDrawer.drawSheet()` ([Graphical/VexFlow/VexFlowMusicSheetDrawer.ts](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/MusicalScore/Graphical/VexFlow/VexFlowMusicSheetDrawer.ts), based on [Graphical/MusicSheetDrawer.ts](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/MusicalScore/Graphical/MusicSheetDrawer.ts)) draws page by page, each into its own backend: an `<svg>` element (`SvgVexFlowBackend`, the default) or a `<canvas>` (`CanvasVexFlowBackend`, option `backend: "canvas"`).
On each page, it draws system by system (`drawMusicSystem()`), and in it staff by staff (`drawStaffLine()`): each measure with VexFlow (`VexFlowMeasure.draw()`: the stave with its staff lines, clef, key and time signature, the voices with their notes, beams, tuplets and ties), with the fingerings, chord symbols and lyrics of its staff entries; then the staff's octave shifts, pedals, wavy lines, expressions (dynamics, words), slurs and glissandi. After the staves follow the beams between staves, the lines joining the staves at the barlines, the part names, braces and brackets, and the measure numbers.
In the SVG, each element gets a group with a class naming it, see [Styling with CSS](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Exploring-the-Demo#styling-with-css).
After drawing, `render()` shows the cursors where they were.

[Incremental rendering](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/wiki/Getting-Started#large-scores-incremental-rendering) (`renderNext()`) does steps 4 and 5 for a few systems at a time, appending them to what is drawn already.

## Where to look

| Something is wrong with ... | Look at |
| --- | --- |
| reading a file, missing or wrong notes, durations, voices | `InstrumentReader`, `VoiceGenerator` (check `osmd.Sheet` after `load()`) |
| title, composer, part names | `MusicSheetReader` (`pushSheetLabels()`, `createInstrumentGroups()`) |
| dynamics, words, wedges, tempo marks | `ExpressionReader` (reading), `MusicSheetCalculator` / `VexFlowMusicSheetCalculator` (placement) |
| repeats, endings, D.C./D.S. | `RepetitionInstructionReader`, `RepetitionCalculator`, `MusicPartManager` |
| accidentals | `AccidentalCalculator` |
| note spacing in a measure | `VexFlowMusicSheetCalculator.calculateMeasureXLayout()`, VexFlow's `Formatter` (patched in `src/VexFlowPatch`) |
| line (system) breaks, measures per line | `MusicSystemBuilder` |
| collisions above or below the staff | the sky and bottom lines (`SkyBottomLineCalculator`), the `calculate...()` method of the element in `MusicSheetCalculator` |
| distances between staves and systems | `MusicSystemBuilder.calculateSystemYLayout()`, EngravingRules like `BetweenStaffDistance`, `StaffDistance`, `MinSkyBottomDistBetweenStaves` |
| how an element is drawn | `VexFlowMusicSheetDrawer`, `VexFlowMeasure`, `VexFlowConverter` |

To compare the effect of a change on all samples, use the [[visual regression tests|Testing]]. To see the sky and bottom lines, set `osmd.DrawSkyLine = true` and `osmd.DrawBottomLine = true` and render again. For the folders and classes, see [[Directory Layout and Code Structure]].
