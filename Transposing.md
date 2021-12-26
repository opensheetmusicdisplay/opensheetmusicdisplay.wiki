OSMD can transpose a sheet by a given number of semitones. (e.g. `-2` = 2 Semitones downwards, e.g. from D to C)

*Transposing Instructions taken from [this comment](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/issues/733#issuecomment-823530818):*

Our [index.js](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay/blob/develop/demo/index.js) shows how to use the TransposeCalculator:
```js
// (create osmd object etc)

osmd.TransposeCalculator = new opensheetmusicdisplay.TransposeCalculator();

// osmd.load(your sheet)

osmd.Sheet.Transpose = transposeValue; // e.g. -2 for 2 semitones downwards

// (if you've already rendered before:)
osmd.updateGraphic();

osmd.render();
```

![image](https://user-images.githubusercontent.com/33069673/115450603-690a5180-a21c-11eb-953d-841a106748b4.png)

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

Note that there is still an occasional problem when you transpose a second time after load and render to a new key like F# or B (+3 or -4 for Beethoven Geliebte),
but that can be solved by cleanly loading a sample (again) and setting the Transpose before the first render. (see #1012)

Also see #886, #769, #613, #886, #580, and #132, all obsolete (all issues about transposing!).

One possible addition would be to add methods to give a key to transpose to instead of a number of semitones, and choose a direction (up/down or closest), see #769 for a demo/description, but that should be discussed in a new issue.