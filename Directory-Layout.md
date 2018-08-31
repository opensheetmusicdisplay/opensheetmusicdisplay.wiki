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
    * **Logging.ts** for logging informational and debug messages.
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
* **Util** contains methods to operate on arrays, or wrappers to basic Maths functions.