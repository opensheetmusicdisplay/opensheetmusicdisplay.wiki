This is how OSMD works internally, from the input MusicXML document to the output rendered sheet music.

![OSMD Flow Image](images/flow.png)


<!-- The following text is apparently not necessary anymore 
* <div>It all starts with a MusicXML document. The element `score-partwise` is extracted from the XML document, and passed to a
`MusicSheetReader` object (see `src/MusicalScore/ScoreIO/MusicSheetReader.ts`):
```typescript
let path: string = "http://www.example.org/my-sheet-music.xml";
let doc: Document = /* Retrieve the XML document from the URL above */;
let score: Element = new IXmlElement(doc.getElementsByTagName("score-partwise")[0]);
let reader: MusicSheetReader = new MusicSheetReader();
let sheet: MusicSheet = reader.createMusicSheet(score, path);
```

The `MusicSheetReader.createMusicSheet` method:

* creates the `instrumentReaders`;
* initialises the `currentFraction`, which holds the global time of the music piece;
* finds out the number of instruments, and how many stave lines belong to each instrument;
* it then loops through all the instruments, trying to read a new measure with the `instrumentReader.readNextXmlMeasure` method.
</div>
* ...
* ...

-->