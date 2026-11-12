OSMD can transpose a sheet by a given number of semitones. (e.g. `-2` = 2 Semitones downwards, e.g. from D to C)

*Transposing Instructions taken from [this comment](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/733#issuecomment-823530818):*

Our [index.js](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/demo/index.js) shows how to use the TransposeCalculator:
```js
// (create osmd object etc)

osmd.TransposeCalculator = new opensheetmusicdisplay.TransposeCalculator();

// osmd.load(your sheet)

osmd.Sheet.Transpose = transposeValue; // e.g. -2 for 2 semitones downwards

// before OSMD 2.3.0 only: necessary after every change of Transpose after load(), also before the first render():
//   otherwise, render() only transposes the key signatures, not the notes and chord symbols.
// osmd.updateGraphic();

osmd.render();
```

Since OSMD 2.3.0 ([#1891](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/pull/1891)), `render()` applies a changed `Transpose` (of the sheet or an instrument) or a new `osmd.TransposeCalculator` itself, and keeps the cursors where they are.
Before 2.3.0, call `osmd.updateGraphic()` before `render()` after each change (it also works in 2.3.0+, but puts the cursors back to the start).

![image](https://user-images.githubusercontent.com/33069673/115450603-690a5180-a21c-11eb-953d-841a106748b4.png)

`osmd.Sheet.Transpose` is always applied to the original notes, so setting it to 0 shows the original again. You can change it as often as you like (calling `render()` after each change, and before 2.3.0 `updateGraphic()` first): since OSMD 1.9.5, this gives the same result as setting it once after loading (see [#1345](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/1345), [#1383](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/1383) and [#1639](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/1639)).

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
osmd.render() // before OSMD 2.3.0: osmd.updateGraphic() first
```

## Keeping the note spelling: transposing by interval

The default `TransposeCalculator` chooses sharps or flats for each transposed note by the transposed key signature. Notes outside the key can then change their spelling: transposing from C major down a whole tone to Bb major turns the leading tones A# (to B) and D# (to E) into Ab and Db, because Bb major has flats.

The `IntervalTransposeCalculator` (added in [#1770](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/1770), released in OSMD 2.2.0+) transposes by interval instead, like MuseScore's "Transpose chromatically" to a key or by an interval. Every note moves by the same number of letter names, which follows from the original and the transposed key signature (C major -> Bb major: one letter down). So A# becomes G#, D# becomes C#, and in F# major the leading tone is E# (the default calculator of OSMD 2.2.0 writes F with a natural sign, OSMD 2.2.1+ E# as well, see [#1790](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/1790)). Chord symbols follow the same rule, e.g. Ebmaj7 -> Dbmaj7 and F#m7b5 -> Em7b5.

```js
osmd.TransposeCalculator = new opensheetmusicdisplay.IntervalTransposeCalculator();

// osmd.load(your sheet)

osmd.Sheet.Transpose = -2;
osmd.render(); // before OSMD 2.3.0: osmd.updateGraphic() first
```

- The key signatures are the same as with the default calculator.
- Spelling by interval can need double sharps or flats, e.g. Ab in C major becomes Bbb in Db major (+1). See `AvoidDoubleAccidentals` below.
- A note that would need more than a double sharp or flat, or that has a microtonal accidental, is transposed by the default calculator.
- In the demo, check "Keep note spelling (transpose by interval)" next to the transpose input.

### Chord symbols and double sharps/flats

Two options of the `IntervalTransposeCalculator` (added in [#1787](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/1787), released in OSMD 2.2.1+) avoid unusual spellings:

- `SimpleChordSymbolSpelling` (default `true`): a chord symbol root or bass that the interval would spell with a double sharp or flat, or as Fb, Cb, E# or B#, is spelled like the default calculator does, as lead sheet readers expect. E.g. in D major transposed by +1 (Eb major), Ebmaj7, Ab7 and Bbm7/Db become Emaj7, A7 and Bm7/D, not Fbmaj7, Bbb7 and Cbm7/Ebb. The other chord symbols keep their interval spelling: Ab7 in D major transposed by +2 is Bb7 in E major, where the default calculator writes A#7. The notes aren't affected.
- `AvoidDoubleAccidentals` (default `false`): a note that the interval would spell with a double sharp or flat is spelled like the default calculator does instead, e.g. Ab in C major transposed by +1 (Db major) becomes A, not Bbb, like MuseScore with "Use double sharps and flats" unchecked. Fb, Cb, E# and B# stay. If `SimpleChordSymbolSpelling` is off, chord symbols are spelled like the notes, so this option applies to them too.

```js
const calculator = new opensheetmusicdisplay.IntervalTransposeCalculator();
calculator.SimpleChordSymbolSpelling = false; // chord symbols by interval, like the notes, e.g. Fbmaj7
calculator.AvoidDoubleAccidentals = true; // A instead of Bbb, in notes and (with the line above) chord symbols
osmd.TransposeCalculator = calculator;
```

After changing an option of the calculator you already use, call `osmd.updateGraphic()` and `osmd.render()` again: `render()` notices a new calculator or a changed `Transpose`, but not a changed option.

Also see [#886](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/886), [#769](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/769), [#613](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/613), [#580](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/580), and [#132](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/132), all obsolete (all issues about transposing!).

One possible addition would be to add methods to give a key to transpose to instead of a number of semitones, and choose a direction (up/down or closest), see [#769](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/769) for a demo/description, but that should be discussed in a new issue.
