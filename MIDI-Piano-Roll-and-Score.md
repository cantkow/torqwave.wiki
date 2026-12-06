# MIDI, Piano Roll and Score

Write melodies, program expressive drums, read Grand-Staff notation, convert recordings to MIDI, and drive hardware synths, all inside the same Multitrack session.

![Piano Roll editor with notes, scale grid, and velocity lane](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-pianoroll.png)

---

## The Piano Roll

Double-click any note clip on an instrument track, click **`Roll`** on a Pattern Editor channel, or open **Window > Piano Roll**.

### Getting Around Quickly
- **Zoom horizontally:** `Cmd-scroll` (`Ctrl-scroll` on Windows/Linux), trackpad pinch, or `-` / `+` / `Fit`.
- **Change row height:** `Option-scroll` (`Alt-scroll`).
- **Select multiple notes:** Drag a box across empty grid space.
- **Draw a new note:** `Cmd-drag` (`Ctrl-drag`) across the grid, or double-click a grid cell.
- **Change note length:** Drag the right edge of any note, or press `Option-Left` / `Option-Right` (hold `Shift` for quarter-grid steps).
- **Move notes with the keyboard:**
  - `Up` / `Down` shifts pitch by 1 semitone (`Shift-Up` / `Shift-Down` shifts a full octave).
  - `Left` / `Right` nudges by 1 grid step (`Shift-Left` / `Shift-Right` nudges by a quarter step).
- **Hear notes as you work:** Clicking piano keys or dragging notes auditions live through the track's instrument, even while playback is stopped.

### Writing Better Parts Faster
- **Ghost Notes (ON by default):** Shows notes from other instrument tracks or pattern channels faintly behind your current clip so basslines, chords, and leads stay locked in harmony.
- **Scale Highlights:** Shades in-scale rows automatically using your session key (set in the Pattern Editor's `Key:` picker or **Multitrack > Tempo...**).
- **Ratchets, Micro-Timing, and Grooves:** Split notes into quick hi-hat or synth ratchets, push notes subtly off the grid for human feel, humanize velocities, or apply swing and groove templates.
- **Expression & CC Lanes:** Edit Velocity, Pitch Bend, Mod Wheel, Volume, Pan, Expression, Sustain, Filter Cutoff, Resonance, and general MIDI CCs in lanes directly underneath the notes.
- **Edit several clips at once (`Multitrack > Notes`):** Select multiple note clips on the timeline and batch **Transpose Notes...**, **Note Velocity...**, or **Quantize Notes...** in one undo step.

---

## Drum Grid and Drum Maps

Switch the Piano Roll to **Drums** mode to see named percussion rows instead of a piano keyboard (covering all 47 General MIDI drum instruments plus custom pad layouts).

If you use third-party drum plug-ins (like Battery, Maschine, Superior Drummer, or Addictive Drums), you can assign or save a custom **Drum Map** per track so every row shows the real drum name, and remap patterns cleanly between General MIDI and your kit's layout.

---

## Grand-Staff Score (`Option-S`)

Open **Window > Score / Notation (`Option-S`)** to view and edit MIDI on a classic treble and bass grand staff:

![Grand-Staff Score view in Torqwave](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-score.png)

- **Smart note spelling:** Automatically spells sharps and flats to fit your session's key signature.
- **Direct staff editing:** Click and drag notes right on the staff while listening live.
- **MusicXML 3.1 export:** Export `.musicxml` scores cleanly to MuseScore, Dorico, Sibelius, or Finale.

---

## Audio to MIDI

Turn audio recordings into editable MIDI clips with built-in DSP (no external AI models required):

- **Melody to MIDI:** Extracts monophonic melodies (vocals, bass lines, synth leads, solo instruments) into MIDI notes.
- **Drums to MIDI:** Detects percussive hits and timing accents so you can layer or replace drums quickly.

*Honest note:* Built-in Audio to MIDI focuses on monophonic melodies and percussive transients. Polyphonic chord transcription is not bundled.

---

## Playing Without a MIDI Controller (`Option-K`)

Press **`Option-K`** (or open **Window > On-Screen Keyboard**) to play any instrument from your computer keyboard, even while another window or instrument editor is in front:

- **White keys (starting on C):** `Q W E R T Y U I O P` (or switch to the `A` row inside the keyboard window).
- **Black keys:** `2 3 5 6 7 9 0` (or `W E T Y U O P` with the `A` row).
- **Octave Down / Up:** `Z` and `X` (also transposes built-in instrument audition phrases live).
- **Velocity Softer / Louder:** `C` and `V`.
- **Stuck note? Press Panic (`Shift-Cmd-.`):** Immediately silences all instruments across the session.

---

## Live MIDI Effects, Hardware Gear, and `.mid` Files

- **4 Real-Time MIDI FX:** Drop **MIDI Arpeggiator**, **MIDI Chord**, **MIDI Scale**, or **MIDI Echo** ahead of any built-in or third-party instrument on an instrument track.
- **External Hardware MIDI:** Route instrument tracks out to hardware synths and send MIDI Clock to keep external drum machines in sync.
- **Standard MIDI Files (`.mid`):** Import `.mid` files onto tracks or into the Sequence Library, and export full sessions or single patterns as Type 1 `.mid` via **Multitrack > Render and Export > Export MIDI File...**.

---

## Related Pages
- Previous: [Pattern Editor and Pattern Library](Pattern-Editor-and-Pattern-Library)
- Next: [Built-in Instruments](Built-in-Instruments)
- [Keyboard Shortcuts and Mouse](Keyboard-Shortcuts-and-Mouse)
