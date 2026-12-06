# Multitrack Mixing and Recording

Press **`Cmd-4`** (`Ctrl-4` on Windows/Linux) or click **Multitrack** in the top-left corner to open Torqwave's non-destructive DAW timeline. Arrange audio clips, MIDI performances, and multi-channel Pattern Tracks, mix through buses, folders, and VCAs, record multi-take vocals or instruments, and export finished masters or stems.

![Torqwave Multitrack Session view](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/multitrack.png)

---

## Track Types

Right-click any empty lane space (or below the track list) to add a track, or use the **Multitrack** menu:

- **Audio Track (`Shift-Cmd-T`):** Holds audio clips with input selection (`In`), Record Arm, Input Monitoring, Mute (`M`), Solo (`S`), Automation (`A`), FX rack popover (`FX`), volume, pan, and live peak/clip meters.
- **Instrument Track (`Multitrack > Add Instrument Track...`):** Hosts any built-in or third-party instrument (`Inst` button, or press `Option-I` to open it), optional live MIDI FX before it, and audio FX after it. Defaults to **Musical Timebase** so clips stay locked to bars and beats if you change the tempo later.
- **Pattern Track:** Places patterns from the Pattern Editor directly on the timeline. Includes full volume, pan, sends, automation, FX, and collapsible mirrored MIDI lanes whenever you want to inspect the underlying notes.
- **Bus (`Shift-Cmd-B`):** Submix and FX return buses supporting pre-fader sends, post-fader sends, and bus-to-bus parallel routing with automatic latency compensation.
- **Folder Track:** Groups related tracks cleanly, lets you collapse them out of the way, cascades volume/mute/solo to child tracks, and exports dedicated **Folder Stems**.
- **VCA Fader:** Scales the volume of linked tracks proportionally without rerouting their audio.

*Tip:* Need more room for long track names? Drag the right divider edge of the track header column to widen or narrow it.

---

## Timeline Tools, Loops, and Editing Clips

### The 7 Timeline Tools (`1` through `7`)

| Key | Tool | What It Does |
|---|---|---|
| `1` | **Select** | Move and trim clips, marquee-drag empty lane space to select multiple audio and MIDI clips, or `Option-drag` to copy clips (`Option-drag` an audio clip's edge to stretch it) |
| `2` | **Draw** | Drag along an instrument lane to create a new note clip (or below the tracks to create a new track) |
| `3` | **Split** | Click anywhere on a clip to cut it (`Cmd-K` splits at the cursor; `Shift-Cmd-K` splits all tracks) |
| `4` | **Stretch** | Drag a clip edge to time-stretch audio or scale a MIDI clip's length |
| `5` | **Glue** | Click a note clip to merge it with the next clip on the same track |
| `6` | **Range** | Drag across lanes to highlight a time range over clips without moving them (works with Ripple Cut/Delete) |
| `7` | **Mute** | Click any clip to mute or unmute it quickly |

### Visual Loop Strip
Along the very top of the timeline ruler sits the **Loop Strip**:
- Drag across empty space on the strip to draw a loop region (Torqwave turns Loop Playback on automatically) and drag either bracket end to resize it.
- Right-click the loop bar (or any clip/pattern) for **Loop This Clip**, **Loop This Pattern**, **Loop to Selection (`Option-P`)**, or **Clear Loop**.
- Press **`Cmd-L`** anytime to toggle looping on or off.

### Crossfades, Clip Gain, and Tempo
- **Crossfades:** Turn on automatic overlap crossfades with **`X`**, crossfade selected clips with **`Shift-X`**, or **double-click the overlap** between two clips to turn the whole overlap into a crossfade and open the Crossfade Editor.
- **Clip Gain & Properties:** Draw gain curves right on audio clips, or press **`Shift-Cmd-I`** to inspect and type exact clip start, length, loop, and note settings.
- **Grouping & Locking:** Group clips (`Cmd-G` / `Shift-Cmd-G`), lock clips against accidental edits (`Shift-Cmd-L`), duplicate (`Cmd-D`), or duplicate an entire timeline section (`Option-Cmd-D`).
- **Bars, Beats, and Tempo:** Toggle **Bars and Beats (`B`)**, tap in a groove with **Tap Tempo (`T`)**, insert tempo or time-signature changes anywhere, or enable **Multitrack > Tempo > Time with Bars** to read bars and minutes/seconds together.

---

## Mixing, Mute/Solo Behavior, and Sliders

Open the full console view with **Mixer (`Shift-Cmd-M`)** or focus on one track in **Track Inspector**:

- **Additive Multi-Solo by default:** Click **`S`** on as many tracks, buses, or folders as you want to audition them together. Need quick exclusive solo on just one track? **`Alt-click`** (`Option-click`) its `S` button. Unsoloed tracks stay quiet without falsely lighting up red Mute buttons.
- **Folder & VCA Solo Cascade:** Soloing a folder lights up `S` on all tracks inside it. If you want to exclude one track inside that soloed folder, just click its `S` button off while leaving the rest soloed.
- **Clean Mute / Solo Rules:** A track cannot be muted and soloed at the same time; turning one on cleanly clears the other. Right-click any mixer strip for **Solo Safe** (keeps FX returns or click/reference tracks audible during any solo).
- **Direct Scroll-Wheel Control:** Hover over any volume slider, pan bar, mixer fader, send level, or inspector slider and scroll the mouse wheel to adjust it smoothly. Hold **`Shift`** while scrolling for exact **`0.1 dB`** or **`1%`** fine steps. Scrolling over a track header slider never scrolls the timeline underneath.
- **Auto-Clearing Clip Meters:** Red clip lights clear automatically as soon as you adjust volume, tweak track FX, or restart playback.
- **Sidechain, Ducking & Mixer Scenes:** Route any track into a plug-in's sidechain input from its `▾` slot menu, set up quick track ducking, and save/recall **Mixer Scenes** to compare mix balances.
- **Automatic Delay Compensation (PDC):** Tracks, buses, parallel bus-to-bus sends, pattern buses, and hardware inserts stay phase-aligned automatically.

---

## Automation and Modulators

- Click a track's **`A`** button (lit whenever the track has automation) to show envelopes for Volume, Pan, Sends, Surround/3D Spatial coordinates, or any plug-in parameter right over the lane.
- Click the line to add points, drag to shape, `Shift-click` to select several points, press `Delete` to remove them, or `Option-click` a point directly to delete it.
- Press **`W`** (**Write Automation**) and ride faders or plug-in knobs during playback to record live automation moves.
- Attach **Track Modulators** (LFOs and envelope followers) to animate parameters in sync with the song.

---

## Recording Audio, Takes, and MIDI

Set count-in, pre-roll, post-roll, metronome (`C`), input monitoring (`I`), and loop recording (`L`) under **Settings > Recording**:

1. Match your interface sample rate to your session in **Settings > Audio**.
2. Pick each audio track's hardware input (`In`), arm the track, and toggle **Input Monitoring (`I`)** if you want to hear yourself through Torqwave.
3. Press **`Shift-Space`** to record audio, or **`Option-R`** on an instrument track to record MIDI notes.
4. **Loop Takes & Comping (`L`):** Recording across a loop automatically stacks each pass as a separate take so you can audition and comp your best lines together.
5. **Capture MIDI (`Option-Shift-R`):** Played something great while rehearsing without hitting Record? Press **Capture MIDI** to rescue what you just played onto the selected instrument track.
6. **Hardware Control Surfaces:** Connect Mackie Control (MCU/HUI) or generic MIDI CC fader controllers via **Window > Control Surface**.

---

## Freezing, Bouncing, and Exporting

Find all render tools under **Multitrack > Render and Export**:

- **Freeze Track / Unfreeze Track:** Temporarily renders a CPU-heavy track to audio (bit-identical to live playback) while keeping all original MIDI and FX ready to unfreeze anytime.
- **Bounce Track:** Commits a track permanently to audio.
- **Mix Down (`Shift-Cmd-E`):** Renders your song (or selected range) through Master Bus Effects to WAV, AIFF, FLAC, MP3, AAC, or `ffmpeg` formats, with optional **Meet Delivery Spec** loudness targeting.
- **Export Stems:** Writes individual tracks, buses, or **Folder Stems** in one pass.
- **Open Interchange:** Export Type 1 `.mid`, portable `.dawproject`, or 3D spatial ADM BWF masters straight from the same menu.

---

## Related Pages
- Previous: [Effects, Plug-ins and Mastering](Effects-Plug-ins-and-Mastering)
- Next: [Pattern Editor and Pattern Library](Pattern-Editor-and-Pattern-Library)
- [Video, Surround and 3D Spatial](Video-Surround-and-3D-Spatial)
