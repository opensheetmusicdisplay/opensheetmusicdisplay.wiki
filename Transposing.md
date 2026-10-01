OSMD can transpose a sheet by a given number of semitones. (e.g. `-2` = 2 Semitones downwards, e.g. from D to C)

*Transposing Instructions taken from [this comment](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/733#issuecomment-823530818):*

Our [index.js](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/demo/index.js) shows how to use the TransposeCalculator:
```js
// (create osmd object etc)

osmd.TransposeCalculator = new opensheetmusicdisplay.TransposeCalculator();

// osmd.load(your sheet)

osmd.Sheet.Transpose = transposeValue; // e.g. -2 for 2 semitones downwards

// necessary after every change of Transpose after load(), also before the first render():
//   otherwise, render() only transposes the key signatures, not the notes and chord symbols.
osmd.updateGraphic();

osmd.render();
```

![image](https://user-images.githubusercontent.com/33069673/115450603-690a5180-a21c-11eb-953d-841a106748b4.png)

`osmd.Sheet.Transpose` is always applied to the original notes, so setting it to 0 shows the original again. You can change it as often as you like (calling `updateGraphic()` and `render()` after each change): since OSMD 1.9.5, this gives the same result as setting it once after loading (see #1345, #1383 and #1639).

The transposed key signature has at most 6 sharps or 5 flats: C, G, D, A, E, B or F# major, or F, Bb, Eb, Ab or Db major (and the relative minor keys, e.g. Bb minor rather than A# minor). E.g. C major transposed by +1 gives Db major, not C# major, and by +6 F# major, not Gb major. A transposition by a multiple of 12 keeps the original key signature, e.g. C# major.

Note that a `note.Pitch` is the untransposed pitch. `note.TransposedPitch` is the transposed pitch, or undefined if no transposition was used. (`TransposedPitch` added in OSMD 1.3.2)

```js
// first note in voice:
osmd.Sheet.SourceMeasures[0].VerticalMeasureList[0].staffEntries[1].graphicalVoiceEntries[0].notes[0].sourceNote.TransposedPitch.ToString()
// 'Key: C, Note: 0, octave: 2'
```

If you want to **transpose single instruments**, you can do something like this (starting from OSMD 1.3.2):
```js
osmd.Sheet.Instruments[0].Transpose = 2
osmd.updateGraphic()
osmd.render()
```

## Keeping the note spelling: transposing by interval

The default `TransposeCalculator` chooses sharps or flats for each transposed note by the transposed key signature. Notes outside the key can then change their spelling: transposing from C major down a whole tone to Bb major turns the leading tones A# (to B) and D# (to E) into Ab and Db, because Bb major has flats.

The `IntervalTransposeCalculator` (added in #1770, in the releases after OSMD 2.1.3) transposes by interval instead, like MuseScore's "Transpose chromatically" to a key or by an interval. Every note moves by the same number of letter names, which follows from the original and the transposed key signature (C major -> Bb major: one letter down). So A# becomes G#, D# becomes C#, and in F# major the leading tone is E# (the default calculator writes F with a natural sign). Chord symbols follow the same rule, e.g. Ebmaj7 -> Dbmaj7 and F#m7b5 -> Em7b5.

```js
osmd.TransposeCalculator = new opensheetmusicdisplay.IntervalTransposeCalculator();

// osmd.load(your sheet)

osmd.Sheet.Transpose = -2;
osmd.updateGraphic();
osmd.render();
```

- The key signatures are the same as with the default calculator.
- Spelling by interval can need double sharps or flats, e.g. Ab in C major becomes Bbb in Db major (+1), and remote chords can get roots like Fb or Cb, e.g. Ebmaj7 in D major becomes Fbmaj7 in Eb major.
- A note that would need more than a double sharp or flat, or that has a microtonal accidental, is transposed by the default calculator.
- In the demo, check "Keep note spelling (transpose by interval)" next to the transpose input.

Also see #886, #769, #613, #580, and #132, all obsolete (all issues about transposing!).

One possible addition would be to add methods to give a key to transpose to instead of a number of semitones, and choose a direction (up/down or closest), see #769 for a demo/description, but that should be discussed in a new issue.
