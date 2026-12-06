# Pattern Editor and Pattern Library

Torqwave gives you an FL-style **Pattern Editor** (Channel Rack), a cross-project **Pattern Library**, a standalone **Sequencer**, and a clip-launching **Idea Board**. Sketch drums, basslines, and chords in seconds, then paint those patterns straight onto Multitrack **Pattern Tracks**.

![Pattern Editor with toolbar Key picker, pitch-labeled step pads, mini-knobs, and Graph drawer](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-pattern-editor.png)

---

## Build a Groove in the Pattern Editor

Open **Window > Pattern Editor** and flip the transport toggle to **`PAT`** to loop just the active pattern while you write (switch back to **`SONG`** whenever you want to hear the full arrangement).

### Setting Your Key and Length
- **Toolbar `Key:` picker:** Pick your song's musical key and scale right at the top of the Pattern Editor (Major, Minor, Modes, or Custom Key).
  - Newly clicked step pads automatically start on your chosen key's root note.
  - Controls **Auto-Transpose Library Drops & Audition** and **Piano Roll scale shading**.
  - Includes one-click **Transpose Active Pattern** to test your whole groove a few semitones up or down on the spot.
- **Pattern length & grid:** Stretch patterns up to **256 bars**, switch grid divisions (`1/16`, `1/8`, triplets), and dial in groove swing.

### Channel Controls (Each Row)
- **Mute / Solo**, inline **Pan (`P`)** and **Volume (`V`)** mini-knobs (both work with drag or mouse wheel), instrument picker, and an **`FX`** button that opens that channel's full drag-and-drop FX rack.
- **`Mini` / `Steps` toggle:** Switch cleanly between Step Pads and a compact inline piano-roll preview. Multi-pitch drum kits stay neatly in Step Pads without flipping away unexpectedly.
- **`Roll`:** Opens the full Piano Roll for that channel.
- **`Graph`:** Opens an inline per-step **Velocity**, **Pitch**, and **Pan** bar editor underneath the row (clicking an empty column in `Vel` or `Pitch` adds a new step immediately).
- **Right-click channel menu:** **Save Channel to Pattern Library...** sits right near the top, alongside **Transpose Channel**, **Fill Each 2 / 4 / 8 Steps**, **Clone**, **Clear**, and **Delete**.

### Direct Step Pad Pitch and Velocity Editing
Every active step pad displays its pitch name (like `A3`, `C4`, `E4`) right on the pad, highlights on hover with helpful tooltips, and lets you sculpt melodies without ever leaving Step Pads:

| Mouse Action on a Step Pad | What Happens |
|---|---|
| **Left-click** | Turn a step on or off (defaults to your active `Key:` root) |
| **Right-click** | Clear the step |
| **Scroll wheel** over an active pad | Move pitch up or down 1 semitone |
| **`Alt + Scroll`** over an active pad | Move pitch up or down 1 octave |
| **`Shift + Scroll`** over an active pad | Raise or lower that step's velocity |

---

## Arranging Patterns on the Timeline

Switch the transport to **`SONG`** and drag patterns from the **Patterns** panel (or paint them with the **Pattern Brush**) onto any **Pattern Track**:

- Editing a pattern updates every linked placement automatically, or right-click any placement to **Make Unique** (`Clone Pattern`), **Merge Pattern Clips**, **Split Pattern by Channel**, or **Quick Render Pattern as Audio Clip**.
- Pattern-only instrument tracks collapse tidily underneath their Pattern Track by default so your timeline stays clean, and you can expand them anytime to inspect live mirrored MIDI lanes.
- Click **`FX`** on a Pattern Track header to edit the Pattern Track's bus effects and jump straight into any channel's individual FX chain under **`PATTERN CHANNELS`**.

---

## The Pattern Library (`Patterns` Panel)

The resizable **Patterns** panel shows **This Project** at the top and your unified, searchable **Pattern Library** tree right below it:

![Patterns panel showing This Project and the organized Pattern Library tree](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-pattern-picker.png)

### Four Places It Pulls From
1. **My Library:** Patterns, single-channel sequences (`.tqseq`), and kits (`.tqkit`) you have saved.
2. **Other Projects:** Automatically indexes patterns from your other saved `.tqsession` files without needing to open them, so you can audition and reuse a drum beat or chord hook from an older track in seconds.
3. **Factory Kits (116 multi-part kits):** Full multi-instrument grooves across **37 styles** (Techno, House, Dark Floor, Lo-Fi, Hip-Hop, Trap, Ambient, Synthwave, Rock, Film Scoring, and more).
4. **Factory Patterns (1,024 unique sequences):** Single-part drums, basslines, chords, arps, and leads browsable by **Role** or **Style**.

### Fast Library Workflow
- **Audition with one click:** Single-click any pattern to hear it immediately, and press **`Space`** or **`Escape`** anywhere in the app to stop. Smart audition routing plays each pattern through its own preset voice whenever the currently selected track is a mismatched instrument, muted, or already playing notes in the song.
- **Open and edit directly:** Double-click a library pattern, press **`Enter`**, click the orange **`Edit`** button in the panel header, or right-click **Open & Edit in Pattern Editor**. Torqwave imports it linked to its library file, focuses the Pattern Editor on that channel, and switches to **`PAT`** mode without cluttering your Song timeline.
- **Swap notes into your current channel:** Right-click any library pattern and choose **Load into `<Pattern : Channel>`**.
- **Save as New or Overwrite:** Choose **Save to Pattern Library** or **Save Channel to Pattern Library...** from any pattern menu. The save prompt suggests the next clean unique name, lets you choose a folder, and offers **Save as New** (`Enter`) or **Overwrite Existing** when updating a saved user pattern.
- **Keep your library tidy:** Right-click user patterns in **My Library** to **Edit in Sequencer**, **Rename...**, or **Move to Trash**.

---

## Standalone Sequencer and Idea Board

For focused single-pattern authoring or clip-based jamming, switch to **Window > Workspace > Sequencer** (or open **Sequencer**, **Sequence Library**, and **Idea Board** from the **Window** menu):

![Sequence Library and Sequencer view](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-presets.png)

- **Sequencer:** Combines a drum grid, Piano Roll, Score view, voice FX sidebar, and one-click **Make Variation** button. You can also double-click `.tqseq` or `.tqkit` files directly in Finder or Explorer to open them in Torqwave.
- **Sequence Library:** Filter by search text, **By Style**, **Favourites (`F`)**, **Ratings (`0`-`5`)**, or click **Fits the Session** to narrow the library to patterns that match your current key and tempo.
- **Idea Board:** A live clip-launching grid for auditioning different combinations of drums, bass, and synths together before committing them to your timeline.

---

## Related Pages
- Previous: [Multitrack Mixing and Recording](Multitrack-Mixing-and-Recording)
- Next: [MIDI, Piano Roll and Score](MIDI-Piano-Roll-and-Score)
- [Built-in Instruments](Built-in-Instruments)
