This is the general structure of the OSMD project:

* **src** contains all the source code.
* **test** contains code and resources for tests. This directory mirrors the structure of the src folder, with the convention that names for files end with the `_Test` suffix (see [[Testing]]).
    * **data** contains sample MusicXML documents, also used by the demo and the visual regression tests.
    * **Util** contains test helpers and scripts: `generateImages_browserless.mjs` (PNG/SVG export, see [[Exporting PNG, SVG and PDF]]), `visualRegression.mjs` (visual regression tests), `vitestSetup.mjs`.
* **demo** contains the code for the demo (`npm start`, see [[Debugging]]).
* **bin** contains scripts for maintenance, e.g. for the changelog and publishing the demo.
* **.github/workflows** contains the continuous integration (GitHub Actions).

After `npm install` and building OSMD, the following folders will appear:
* **node_modules** contains the npm packages which OSMD depends on.
* **build** contains build outputs: `opensheetmusicdisplay.min.js`, and the TypeScript type definitions in `build/dist/src`.
* **visual_regression** (after running the visual regression tests) contains the generated images and diffs. It's ignored by git.

## Structure of the source code
* **Common**
    * **DataObjects** contains basic data objects like fractions, points, rectangles, colours, ...
    * **Enums** contains constants for fonts and text styles.
    * **FileIO** contains code for handling .xml and .mxl files.
    * **Strings** contains string helpers.
    * (logging uses the [loglevel](https://github.com/pimterry/loglevel) package, see `osmd.setLogLevel()`)
* **MusicalScore**
    * **Graphical** contains definitions of "graphical" objects. **These should be Vexflow-independent**, see /VexFlow
      * **GraphicalNote** is the graphical counterpart of a `Note`.
      * **GraphicalMeasure** is the graphical counterpart of a `SourceMeasure`.
      * **GraphicalMusicSheet** is the graphical counterpart of a `MusicSheet`.
      * **MusicSheetCalculator** takes a `MusicSheet` and populates a `GraphicalMusicSheet`.
      * **MusicSheetDrawer** draws a `GraphicalMusicSheet`.
      * **MusicSystem** represents a "row" in a music sheet, which includes all instruments and measures until a new line.
      * **StaffEntry** is the graphical counterpart of a `SourceStaffEntry`.
      * ...
      * **VexFlow** **contains VexFlow-specific extended classes of the ones in Graphical**.<br>
For example, a VexFlowGraphicalNote extends GraphicalNote, and contains a vfnote (Vex.Flow.StaveNote).
    * **Interfaces** contains interface classes for graphical symbols, text display and other, which are then implemented with VexFlow methods
    * **MusicParts** provides iteration through the music sheet (will handle repetitions too)
    * **MusicSource**
      * ...
    * **ScoreIO** parses MusicXML
      * **InstrumentReader.ts** parses low-level MusicXML tags like the contents of a measure and individual notes
      * **MusicSheetReader.ts** parses high-level MusicXML tags like _part-list_, staves and measures
      * **VoiceGenerator.ts** creates objects of the classes Note, VoiceEntry, etc. from parameters given by InstrumentReader<br>
see the public methods read() and createVoiceEntry().
    * **VoiceData** contains definitions of "source" objects.
      * **Expressions** like crescendo, style of playing, ...
      * **Instructions** like clef signatures, key signatures, time signatures and repeats.
    * **Exceptions.ts** for errors in reading the music sheet
    * **MusicSheet.ts** logical representation of music sheets: title and other metadata, page width, instruments, measures, ....
* **OpenSheetMusicDisplay**
    * **OpenSheetMusicDisplay.ts** contains the API for OSMD
    * **Cursor.ts** implements the cursor iterating the music sheet
    * **AJAX.ts** provides support for loading sheet music by URL
    * **OSMDOptions.ts** contains the options (IOSMDOptions), see [[Getting Started]]
* **Plugins** contains optional modules, exported from the main build:
    * **Transpose**: TransposeCalculator and IntervalTransposeCalculator, see [[Transposing]]
    * **Braille**: Music Braille output (BrailleConverter), see its [README](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/Plugins/Braille/README.md) and [user guide](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/src/Plugins/Braille/UserGuide.md)
* **Util** contains methods to operate on arrays, or wrappers to basic Maths functions.
* **VexFlowPatch** contains OSMD's changes to VexFlow 1.2.93's source files, copied into node_modules/vexflow/src by `npm run prebuild`, which `npm run build`, `npm start` and `npm test` run first. Change VexFlow there, not in node_modules.