## 1. Introduction
When it comes to playing notes, the most important thing is timing. Your notes should be timed in order to play them accurately and change tempo dynamically later on.

In this tutorial, we will explore OSMD internal API for extracting notes and their times

## 2. API to use
We will use the cursor's iterator which is an instance `MusicPartManagerIterator` to extract notes. While notes themselves does not contain the actual timing, the iterator does. So at each cursor position, we extract notes and assign the iterator's current time stamp as their timing value. Note that at each cursor position, we obtain voice lists, which them selves contain note information.

## 3. OSMD timestamps to seconds
So, let's assume a fixed tempo of `60 bpm` and a `4/4` time signature. This implies that in `60` seconds, we play `60` notes of 4th. OSMD stores note timestamps in such patterns. The first note's timestamp is zero, the second is 0.25, the 3rd is `0.5`, the 4th is `0.75` and the first note in the next measure is `1`, but we will include that. If we multiply these values by 4, we get `[0, 1, 2, 3]`. These are the times in seconds of notes in the first measure.

Now let's consider the following measure: `[1/4, 1/8, 1/8, 1/4, 1/4]`, OSMD timestamps will be `[0, 0.25, 0.375, 0.5, 0.75]`.
`[0, 0.25, 0.375, 0.5, 0.75] * 4 ] = [0, 1, 1.5, 2, 3]`

Now let's write some code
#### Code 1 - Inspect a sheet in the demo and paste the code
```
var allNotes = []
this.osmd.cursor.reset()
const iterator = this.osmd.cursor.iterator;

while(!iterator.endReached){
   const voices = iterator.currentVoiceEntries;
   for(var i = 0; i < voices.length; i++){
      const v = voices[i];
      const notes = v.notes;
      for(var j = 0; j < notes.length; j++){
            const note = notes[j];
            // make sure our note is not silent
            if((note != null) && (note.halfTone != 0)){
               allNotes.push({
                  "note": note.halfTone+12, // see issue #224
                  "time": iterator.currentTimeStamp.realValue * 4
               })
            }
       }
    }
    iterator.moveToNext()
}
```

#### Results:

![https://i.imgur.com/P9Z9sHE.png](https://i.imgur.com/P9Z9sHE.png)

The good thing about this, it will always work, even if the time signature is something like `3/8` or `2/2`, because iterator timestamp is relative to `60bpm`. But what if the tempo of the sheet is higher?

Well, until they actually accept my PR `#558`, I am going to assume function `bpm = getBPMAtMeasure(i)` that returns the tempo of the current measure `i`. You just multiply the time we just calculated by `60/bpm`. Because if the tempo is twice as high, we want timestamps to be twice as shorter and opposite too. It's all about relativity.

Our new approach becomes:

#### Code 2: Pseudo-code (because of the magic function)
```
var allNotes = []
this.osmd.cursor.reset()
const iterator = this.osmd.cursor.iterator;

while(!iterator.endReached){
   const voices = iterator.currentVoiceEntries;
   for(var i = 0; i < voices.length; i++){
      const v = voices[i];
      const notes = v.notes;
      const bpm = getBPMAtMeasure(iterator.currentMeasureIndex);
      for(var j = 0; j < notes.length; j++){
            const note = notes[j];
            // make sure our note is not silent
            if((note != null) && (note.halfTone != 0)){
               allNotes.push({
                  "note": note.halfTone+12, // see issue #224
                  "time": iterator.currentTimeStamp.realValue * 4 * 60/bpm
               })
            }
       }
    }
    iterator.moveToNext()
}
```
