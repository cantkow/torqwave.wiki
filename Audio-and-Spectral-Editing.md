# Audio and Spectral Editing

The single-file Editor gives you sample-accurate waveform editing alongside an interactive spectrogram, surgical repair tools, time and pitch processing, and batch automation. Open it anytime from the top-left **Editor | Multitrack** toggle, or press `Cmd-1` (Waveform), `Cmd-2` (Spectrogram), or `Cmd-3` (both together).

![Waveform and Spectrogram view in Torqwave](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/editor.png)

---

## Everyday Waveform Editing

Every edit works on your current selection, or on the whole file if nothing is selected, with full undo and redo (`Cmd-Z` / `Shift-Cmd-Z`).

- **Start fresh or pull from the clipboard:** Press `Cmd-N` for a blank file at your chosen sample rate and bit depth, or `Option-Cmd-N` (**Paste Clipboard as New File**) to turn copied audio into a new file of the exact same length.
- **Edit clips straight from a Multitrack session:** Double-click any audio clip in Multitrack (`Option-E`) to open its range in the Editor. When you are done fixing it, press `Option-B` (**Back to Clip**) to jump straight back to the session.
- **Quick fades:** Drag the fade handle at the top-left or top-right corner of the waveform to add a fade, drag up or down to bend the curve, or double-click the handle to clear it.
- **Trim, crop, and blend:** Use `Cmd-T` to crop to your selection, or `Shift-Cmd-V` (**Paste Mix**) to blend clipboard audio over existing sound instead of inserting it.
- **Markers and Regions (`M`):** Press `M` to drop a marker at the cursor, or press `M` with a selection to name a Region. You can export every region as its own file, detect clipping automatically (**Markers > Add Markers at Clipping**), and import or export markers as CSV.

---

## Editing Inside the Spectrogram

While a waveform shows loudness over time, the spectrogram shows every frequency over time (low at the bottom, high at the top). A phone ring, chair squeak, camera click, or cough appears as its own distinct shape that you can erase or heal without touching the voice or music underneath.

![Lasso selection drawn around an unwanted tone in the spectrogram](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-lasso.png)

### Selection Tools

| Tool | Shortcut | Best For |
|---|---|---|
| **Time** | `A` | Normal full-frequency selections (`Option-drag` in the spectrogram draws a frequency box) |
| **Box** | `E` | Rectangular frequency bands; drag any edge or corner handle to adjust |
| **Lasso** | `D` | Freehand outlines around irregular sounds like coughs or squeaks |
| **Brush** | `P` | Painting along tonal lines and harmonics (`[` / `]` changes size; `Shift-[` / `Shift-]` changes strength in 10% steps) |
| **Hand** | `H` | Panning smoothly across a zoomed-in file |

**Quick tip:** Hold `Shift` while using Lasso or Brush to add to your selection, or `Option` (`Alt`) to erase part of it. Press `Cmd-Z` while drawing to undo just the last stroke.

### Example: Removing a Phone Ring Under Speech
1. Press **`Cmd-3`** to show both the waveform and spectrogram.
2. Spot the bright horizontal lines of the ring and its harmonics.
3. Press **`E`** (Box) or **`P`** (Brush) and select the lines.
4. Press **`Space`**: when a spectral selection is active, Torqwave plays **only what is inside the shape**, so you can confirm you captured the ring and not the voice.
5. Apply an action from **Effects > Spectral**:
   - **Heal (`Shift-Cmd-H`):** Rebuilds the hole from surrounding audio. Usually sounds most natural over speech or room tone.
   - **Attenuate Frequencies...:** Turns the selected sound down by a chosen number of dB without erasing it completely.
   - **Remove Frequencies (`Option-Delete` or `Delete`):** Cuts the selected frequencies out while leaving the file's length unchanged.

---

## Noise Reduction and Restoration

All repair tools live under **Effects > Noise Reduction and Repair**. Each dialog lets you press `Space` to preview, click **Bypass** to compare dry vs wet, browse factory and user presets, and press `Return` to apply.

![Noise Reduction dialog with Reduction, Threshold, Presets, Preview, and Bypass](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-noise-dialog.png)

### Cleaning Steady Background Noise (Hiss, Fans, Air Conditioning)
1. Highlight a quiet stretch containing **only the background noise**.
2. Press **`Shift-P`** (**Capture Noise Print**).
3. Select the section to clean (or deselect for the whole file) and press **`Shift-Cmd-P`** (**Noise Reduction...**).
4. Press `Space` to preview, dial **Reduction** back if the voice starts sounding watery, compare with **Bypass**, and press `Return`.

If the noise changes over time or there is no clean pause to sample, use **Adaptive Noise Reduction...** instead. For heavy background traffic, music, or chatter behind speech, try **Dialogue Isolation...**.

### Full Restoration Toolkit

| Effect | When to Reach for It |
|---|---|
| **Reduce Reverb...** | Too much room echo on dialogue or vocals |
| **Click and Pop Repair...** | Vinyl ticks, digital glitches, and bad edit clicks (leaves sharp drum hits alone) |
| **Mouth De-click...** | Close-mic lip smacks and tongue clicks in voiceover |
| **De-crackle...** | Dense micro-clicks on older analog transfers |
| **De-plosive...** | Hard "p" and "b" mic blasts |
| **Breath Control...** | Loud breaths between spoken or sung phrases |
| **Wind, Rustle and Bleed...** | Outdoor wind gusts, lavalier clothing rustle, and mic bleed |
| **Remove Hum...** | 50 Hz or 60 Hz electrical hum and its harmonics |
| **Repair Clipping...** | Flattened peaks from an overloaded recording |
| **Wow and Flutter...** | Pitch wobble on cassette, reel-to-reel, or vinyl transfers |
| **Spectral Recovery...** | Restoring upper sparkle on dull phone lines or low-bitrate files |
| **Capture Room Tone / Ambience Match...** | Filling edited silence with natural matching room tone |
| **Repair Selection / Remove DC Offset** | Smoothing tiny sample pops and centering off-axis waveforms |

---

## Rebalance, Time Stretching, and Pitch

- **Rebalance (`Effects > Spectral > Rebalance...`):** Adjusts the relative balance of vocals, bass, drums, and other elements on an already mixed stereo track using classical DSP (note: this is DSP-based rather than neural ML stem separation).
- **Stretch & Extreme Stretch (`Effects > Time and Pitch`):** Standard **Stretch** preserves crisp drum transients and stereo phase; **Extreme Stretch** creates lush, smooth ambient stretches without metallic chatter.
- **Shift Pitch & Pitch Correction:** Transpose audio cleanly while keeping its length, or correct vocal pitch using **Pitch Correction** and **Window > Pitch Editor**.
- **Dialogue Contour & Crossfade Loop:** Shape vocal inflection curves or build seamless click-free loops.

---

## Repeating Chains and Batch Jobs

- **Recorded Sequences (`Effects > Record Sequence`):** Turn on recording, run a series of menu effects (such as Remove Hum, Level Speech, and Match Loudness), stop and save the sequence, and replay it on any future file in one undoable step via **Effects > Play Sequence...**.
- **Batch Process (`File > Batch Process...`):** Apply your current Effects Rack, a Recorded Sequence, loudness targeting, sample-rate conversion, or format conversion across an entire folder of audio files at once.

---

## Related Pages
- Previous: [Workspaces and Navigation](Workspaces-and-Navigation)
- Next: [Effects, Plug-ins and Mastering](Effects-Plug-ins-and-Mastering)
- [Keyboard Shortcuts and Mouse](Keyboard-Shortcuts-and-Mouse)
