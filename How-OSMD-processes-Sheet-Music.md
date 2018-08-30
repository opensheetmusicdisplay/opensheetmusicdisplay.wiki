This is a graphical overview of the main internal processes of OSMD,<br>
from the input MusicXML document to the output rendered sheet music:

![OSMD Flow Image](https://user-images.githubusercontent.com/33069673/44876900-a3590600-aca2-11e8-99d5-21f3acc59adc.png)


<!-- The following text is apparently not necessary anymore
[sschmidTU actually i think this was an abandoned work in progress,
but i think it's useful enough to keep here for now.
We should add e.g. descriptions of the graphical parts of score processing.]
-->

* <div>It all starts with a MusicXML document.<br>
The element `score-partwise` is extracted from the XML document, and passed to a
`MusicSheetReader` object<br>
(see `src/MusicalScore/ScoreIO/MusicSheetReader.ts`):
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
* then loops through all the instruments, trying to read a new measure with the `instrumentReader.readNextXmlMeasure` method.
</div>

Further descriptions also of the graphical processing methods will follow.