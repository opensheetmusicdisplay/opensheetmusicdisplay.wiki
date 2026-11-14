Article guest-written by @praisethemoon, some edits by @sschmidTU

## 1. Introduction
When it comes to playing notes, the most important thing is timing. Your notes should be timed in order to play them accurately and change tempo dynamically later on.

In this tutorial, we will explore OSMD internal API for extracting notes and their times

## 2. API to use
We will use the cursor's iterator which is an instance `MusicPartManagerIterator` to extract notes. While notes themselves does not contain the actual timing, the iterator does. So at each cursor position, we extract notes and assign the iterator's current time stamp as their timing value. Note that at each cursor position, we obtain voice lists, which themselves contain note information.

## 3. OSMD timestamps to seconds
So, let's assume a fixed tempo of `60 bpm` and a `4/4` time signature. This implies that in `60` seconds, we play `60` notes of 4th. OSMD stores note timestamps in such patterns. The first note's timestamp is zero, the second is 0.25, the 3rd is `0.5`, the 4th is `0.75` and the first note in the next measure is `1`, but we will include that. If we multiply these values by 4, we get `[0, 1, 2, 3]`. These are the times in seconds of notes in the first measure.

Now let's consider the following measure: `[1/4, 1/8, 1/8, 1/4, 1/4]`, OSMD timestamps will be `[0, 0.25, 0.375, 0.5, 0.75]`.
`[0, 0.25, 0.375, 0.5, 0.75] * 4 ] = [0, 1, 1.5, 2, 3]`

Now let's write some code

(Note that this assumes the BPM stays constant across the whole sheet)
#### Code 1 - Inspect a sheet in the demo and paste the code
```
var allNotes = [];
osmd.cursor.reset();
const iterator = osmd.cursor.Iterator;

while (!iterator.EndReached) {
   const voices = iterator.CurrentVoiceEntries;
   for (let i = 0; i < voices.length; i++) {
      const v = voices[i];
      const notes = v.Notes;
      for (let j = 0; j < notes.length; j++) {
            const note = notes[j];
            // make sure our note is not silent
            if (note != null && note.halfTone != 0 && !note.isRest()) {
               allNotes.push({
                    "note": note,
                    "halftone": note.halfTone+12, // see issue #224
                    "time": iterator.CurrentSourceTimestamp.RealValue * 4
                    // note that `time` assumes that BPM doesn't change across the whole sheet
               });
            }
       }
    }
    iterator.moveToNext();
}
```

#### Results:

![image](https://user-images.githubusercontent.com/33069673/143027940-1e7287b2-82cb-4238-8e9d-22594bf15129.png)

The good thing about this, it will always work, even if the time signature is something like `3/8` or `2/2`, because iterator timestamp is relative to `60bpm`. But what if the tempo of the sheet is higher?

TempoInBPM gets the bpm for the current measure. You just multiply the time we just calculated by `60/bpm`. Because if the tempo is twice as high, we want timestamps to be twice as short, and vice versa. (note again this assumes the bpm doesn't change across the whole sheet)

Our new approach becomes:

#### Code 2:
```
var allNotes = [];
osmd.cursor.reset();
const iterator = osmd.cursor.Iterator;

while (!iterator.EndReached) {
   const voices = iterator.CurrentVoiceEntries;
   for (let i = 0; i < voices.length; i++) {
      const v = voices[i];
      const notes = v.Notes;
      const bpm = osmd.Sheet.SourceMeasures[iterator.CurrentMeasureIndex].TempoInBPM;
      for (let j = 0; j < notes.length; j++) {
            const note = notes[j];
            // make sure our note is not silent
            if (note != null && note.halfTone != 0 && !note.isRest()) {
               allNotes.push({
                  "note": note,
                  "halftone": note.halfTone+12, // see issue #224
                  "time": iterator.CurrentSourceTimestamp.RealValue * 4 * 60/bpm
                  // note that `time` assumes that BPM is constant across the whole sheet
               });
            }
       }
    }
    iterator.moveToNext();
}
```

#### Code 3 - tempo changes and repeats
When the tempo changes during the sheet (e.g. a second metronome mark), the time between two cursor positions depends on the tempo in between. So we add up the time from one position to the next, with the tempo of the previous position.
`CurrentEnrolledTimestamp` counts the repeats too (a repeated measure gets a later timestamp each time), so the times follow the playback order. `CurrentBpm` is the tempo at the current position.

```js
const iterator = new opensheetmusicdisplay.MusicPartManagerIterator(osmd.Sheet); // starts at the beginning
const allNotes = [];
let time = 0; // in seconds, of the current position
let lastTimestamp = 0; // in whole notes, of the previous position
let bpm = undefined; // of the previous position
while (!iterator.EndReached) {
    const timestamp = iterator.CurrentEnrolledTimestamp.RealValue;
    if (bpm !== undefined) {
        time += (timestamp - lastTimestamp) * 4 * 60 / bpm; // a quarter note (0.25) lasts 60 / bpm seconds
    }
    lastTimestamp = timestamp;
    bpm = iterator.CurrentBpm || iterator.CurrentMeasure.TempoInBPM;
    for (const voiceEntry of iterator.CurrentVoiceEntries) {
        for (const note of voiceEntry.Notes) {
            if (!note.isRest()) {
                allNotes.push({
                    note: note,
                    halftone: note.halfTone + 12, // see issue #224
                    time: time, // start, in seconds
                    duration: note.Length.RealValue * 4 * 60 / bpm, // in seconds
                });
            }
        }
    }
    iterator.moveToNext();
}
const totalDuration = Math.max(0, ...allNotes.map(n => n.time + n.duration)); // in seconds
console.log("total duration: " + totalDuration);
console.dir(allNotes);
```

E.g. for 4 quarter notes at 60 bpm, then a repeated measure of 4 quarter notes at 120 bpm, then 2 quarter notes at 60 bpm, the times are 0, 1, 2, 3, then 4, 4.5, 5, 5.5, 6, 6.5, 7, 7.5, then 8 and 9 seconds.
(A previous version of this code wrote each note's duration into `time`, not its start.)

Or in Typescript:
```ts
import { MusicPartManagerIterator, Note, OpenSheetMusicDisplay } from "opensheetmusicdisplay";

function getNoteTimes(osmd: OpenSheetMusicDisplay): { note: Note, time: number, duration: number }[] {
    const iterator: MusicPartManagerIterator = new MusicPartManagerIterator(osmd.Sheet);
    const allNotes: { note: Note, time: number, duration: number }[] = [];
    let time: number = 0;
    let lastTimestamp: number = 0;
    let bpm: number | undefined;
    while (!iterator.EndReached) {
        const timestamp: number = iterator.CurrentEnrolledTimestamp.RealValue;
        if (bpm !== undefined) {
            time += (timestamp - lastTimestamp) * 4 * 60 / bpm;
        }
        lastTimestamp = timestamp;
        bpm = iterator.CurrentBpm || iterator.CurrentMeasure.TempoInBPM;
        for (const voiceEntry of iterator.CurrentVoiceEntries) {
            for (const note of voiceEntry.Notes) {
                if (!note.isRest()) {
                    allNotes.push({ note: note, time: time, duration: note.Length.RealValue * 4 * 60 / bpm });
                }
            }
        }
        iterator.moveToNext();
    }
    return allNotes;
}
```

This concludes the tutorial for note timings.

Here are some more useful snippets using the `GraphicalNote` class, for example to get the SVG element and manipulate it without re-rendering (e.g. changing color or deleting it):
`const currentTopNote = osmd.cursor.Iterator.CurrentVoiceEntries[0].Notes[0];`
To get a GraphicalNote from Note:
```
const gNote = osmd.EngravingRules.GNote(currentTopNote);
gNote.getSVGGElement();
```
Get graphical notes directly from the cursor:
`osmd.cursor.GNotesUnderCursor()[0].getSVGGElement()`