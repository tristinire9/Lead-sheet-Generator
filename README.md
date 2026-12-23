# Lead sheet generator

A single-page notation editor. Open `index.html` in a browser; there is nothing to install or build, and it works offline.

1. Fill in the title, key, time signature and tempo.
2. **Notes** and **Rests**: pick a length, then click the staff (or use the piano keys, or type A to G). Keep the button down and drag up or down to set the pitch, or drag any existing note. Right-click a note to remove it. Click a notehead to select it, then tie or change it. On a touch screen, tap to add a note, then drag it.
3. **Chords**: click a beat and type `F#m7b5`, `C/E` and so on. Space moves to the next beat.
4. **Words**: click a note and type. Space moves to the next note; a hyphen splits a word.
5. **Bars**: insert, remove, repeats, endings and section names. Each page has buttons to add or remove bars.
6. **Key**: transpose the whole song by semitone or to a named key, or click a bar and give it a new key. *Move the music too* decides whether the notes and chords from there are transposed or keep their pitch.
7. **Play** hears the song, following repeats and endings (Space starts and stops). The Play tab turns melody, chords, metronome and swing on or off; click a bar there to start from it.
8. **Generate lead sheet** engraves the result, ready for PDF or print.

Work is kept in the browser automatically. **Save** and **Open** use a `.json` file.

## Credits

Music glyphs come from Bravura (Steinberg). Text is set in STIX Two Text and Figtree. All three are under the [SIL Open Font License 1.1](https://scripts.sil.org/OFL) and are embedded in `index.html`.
