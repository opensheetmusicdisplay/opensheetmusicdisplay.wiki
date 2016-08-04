This is how OSMD works internally, from the input MusicXML document to the output rendered sheet music.

1. It all starts with a MusicXML document. The element `score-partwise` is extracted from the XML document, and passed to a
`MusicSheetReader` object (see `src/MusicalScore/ScoreIO/MusicSheetReader.ts`):
    ```typescript
let path: string = "http://www.example.org/my-sheet-music.xml";
let doc: Document = /* Retrieve the XML document from the URL above */;
let score: Element = new IXmlElement(doc.getElementsByTagName("score-partwise")[0]);
let reader: MusicSheetReader = new MusicSheetReader();
let sheet: MusicSheet = reader.createMusicSheet(score, path);
```

2. ...
3. ...