This is the general structure of the OSMD project:

* **build** contains build outputs.
* **dist** contains the output of the transpilation from TypeScript to Javascript.
* **src** contains all the source code.
* **test** contains code and resources for tests. This directory mirrors the structure of the src folder, with the convention that names for files end with the `_Test` suffix.
    * **data** contains sample MusicXML documents.
* **demo** contains the code for a sample sheet music browser.
* **external** contains the [typings](https://github.com/typings/typings) for [VexFlow](https://github.com/0xfe/vexflow) (which should be published in the registry)

After building OSMD, the following folders will appear:
* **node_modules** contains the npm packages which OSMD depends on.
* **typings** contains the type definitions for some dependencies.

## Structure of the source code
* **Common**
    * **DataObjects** contains basic data objects like fractions, points, rectangles, colours, ...
    * **Enums** contains constants for fonts and text styles.
    * **FileIO** contains code for handling .xml and .mxl files.
    * **Logging.ts** for messages logging.
* **MusicalScore**
    * **Graphical** contains definitions of "graphical" objects.
      * **VexFlow** implements the OSMD graphical objects with VexFlow.
      * **GraphicalNote** is the graphical counterpart of a `Note`.
      * **Measure** is the graphical counterpart of a `SourceMeasure`.
      * **GraphicalMusicSheet** is the graphical counterpart of a `MusicSheet`.
      * **MusicSheetCalculator** takes a `MusicSheet` and populates a `GraphicalMusicSheet`.
      * **MusicSheetDrawer** draws a `GraphicalMusicSheet`.
      * **MusicSystem** represents a "row" in a music sheet, which includes all instruments and measures until a new line.
      * **StaffEntry** is the graphical counterpart of a `SourceStaffEntry`.
      * ...
    * **Interfaces** contains interface classes for graphical symbols, text display and other, which are then implemented with VexFlow methods
    * **MusicParts** provides iteration through the music sheet (handles repetitions too)
      * **MusicPartManager.ts**
      * **MusicPartManagerIterator.ts**
    * **MusicSource**
      * ...
    * **ScoreIO**
      * InstrumentReader.ts
      * MusicSheetReader.ts
      * VoiceGenerator.ts
    * **VoiceData** contains definitions of "source" objects.
      * **Expressions** like crescendo, style of playing, ...
      * **Instructions** like clef signatures, key signatures, time signatures and repeats.
    * **Exceptions.ts** for errors in reading the music sheet
    * **Instrument.ts**
    * **InstrumentalGroup.ts**
    * **Label.ts** for text labels in music sheets
    * **MusicSheet.ts** logical representation of music sheets: title and other metadata, page width, instruments, measures, ....
    * **SubInstrument.ts**
* **OSMD**
    * **OSMD.ts** contains the API for OSMD
    * **Cursor.ts** implements the cursor iterating the music sheet
    * **AJAX.ts** provides support for loading sheet music by URL
    * **ResizeHandler.ts** implements the automatic resizing when window size changes
* **Util** contains methods to operate on arrays, or wrappers to basic Maths functions.