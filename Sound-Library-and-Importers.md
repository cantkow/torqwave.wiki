# Sound Library and Importers

Torqwave works cleanly with real studio libraries and other DAWs. Search tens of thousands of sound effects locally with the **UCS Sound Library**, exchange sessions via **DAWproject v1.0**, open **FL Studio** projects directly, and import drum and sampler libraries without proprietary lock-in.

![Torqwave UCS Sound Library panel with folder tree, search, and waveform preview](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-library.png)

---

## UCS Sound Library (`F5`)

Press **`F5`** (or open **Window > Sound Library**) to toggle your local SFX and sample browser, and point it at your sample folders under **Settings > Sound Library**.

- **Fast local SQLite indexing:** Reads **UCS (Universal Category System)** filenames, BWF/iXML notes, and audio tags completely offline with zero cloud uploads.
- **No duplicate clutter:** Use the **Formats** menu to control which formats show up (defaults to WAV so libraries containing both WAV and AIFF copies do not double-list; tick AIFF, FLAC, Ogg Vorbis, and Other whenever you want). Right-click any folder to hide it from search results without touching files on disk.
- **Rate, audition, and spot fast:**
  - Press **`Space`** to audition through Torqwave's clean preview output (bypassing the active Effects Rack).
  - Press **`0`-`5`** to rate sounds, **`F`** to mark favourites, or **`Return`** to insert the sound at the cursor.
  - Drag sounds directly onto the Multitrack timeline, onto a **marker** to spot by sync point, onto **Torqwave Sampler**, onto **Basic Drums** pads, or onto **Torqwave Synth Decrypt**.

---

## Exchanging Sessions with Other DAWs

### DAWproject v1.0 (`.dawproject`) Import & Export
Move sessions cleanly between Torqwave and **Cubase 14/15**, **Cubasis 3.7.5+**, **Bitwig Studio**, and **Studio One / Fender Studio Pro**:

- **Import (`File > Import DAWproject...`, `File > Open`, or drag and drop):** Brings in embedded audio clips, MIDI notes, CC and pitch-bend lanes, warp markers, clip gain, folders, buses, pre/post sends, VCAs, markers, tempo maps, automation, standard built-in EQ/dynamics, and matched **VST3, CLAP, AU, and 64-bit VST2** plug-ins with their saved states. If linked audio files moved on disk, an interactive **Relink Missing Audio** window helps locate them.
- **Export (`Multitrack > Render and Export > Export DAWproject...`):** Bundles your tracks, folders, buses, VCAs, sends, embedded audio, MIDI/pattern clips, fades, markers, tempo map, automation, standard EQ/dynamics, and third-party plug-in states into a single portable `.dawproject` archive.
- **Honest limits:** Proprietary DAW-only synths and effects (such as HALion Sonic, Retrologue, or Bitwig Polymer) cannot be recreated natively and are listed plainly in the import summary.

### FL Studio Projects (`.flp` and `.zip`)
Open an FL Studio `.flp` or zipped loop package directly via **File > Open** or drag and drop:

- **Patterns & Playlist:** Imports multi-channel patterns (up to 256 bars), Playlist arrangements onto Pattern Tracks (with an arrangement picker if the project has multiple arrangements), Automation Clips, Pattern Edit Events, and monophonic slide pitch-bends.
- **Audio & Missing Samples:** Unpacks zipped audio and decodes Ogg-in-WAV samples automatically; missing samples open an interactive **Missing-Sample Relinker**.
- **Mixer, Stock FX & Plug-ins:** Preserves mixer routing (including parallel bus-to-bus sends with latency compensation), maps core FL stock effects (`Parametric EQ 2`, `Reeverb 2`, `Delay 3`, `Limiter`, `Compressor`, `Chorus`, `Flanger`, `Phaser`, distortion, filters, stereo tools) and generators (`3xOsc`, `FPC`, `Slicex`, `Layer`), and matches **Fruity Wrapper** third-party plug-ins to your installed **64-bit VST2, VST3, CLAP, or AU** plug-ins.
- **Honest limits:** Closed-source FL native synths (such as Sytrus, Harmor, FLEX, and Patcher) cannot be recreated natively and are listed plainly after import.

---

## Third-Party Drum & Sampler Libraries

| Format | Extensions | Opens In | What Transfers |
|---|---|---|---|
| **NI Maschine** | `.mxgrp`, `.mxsnd` | Basic Drums + MIDI clip | Samples, Drum Synth settings, per-pad FX, and embedded MIDI patterns |
| **NI Battery 4** | `.nbkt`, `.nbcl` | Basic Drums | Multi-cell kit mapping and samples |
| **NI Massive X** | `.nksf` | Torqwave Synth | Experimental clean-room preset translation |
| **Akai MPC** | `.xpm` | Basic Drums / Torqwave Sampler | Drum programs and Keygroup multisamples |
| **SoundFont 2** | `.sf2` | Torqwave Sampler | Multi-preset banks and zones |
| **SFZ** | `.sfz` | Torqwave Sampler | Multisampled instrument definitions |

---

## Torqwave's Own File Types & Metadata

| File Type | What It Saves | Helpful Tip |
|---|---|---|
| `.tqproject` | Everything open: editor files (selections, zooms, videos), active Effects Rack, Multitrack session, and optional undo history | Unsaved audio is stored in `<project> Files/` right next to the file using relative paths; keep the folder with the file when moving it |
| `.tqsession` | Multitrack session (tracks, clips, patterns, buses, FX, automation, markers, tempo, video link, 3D spatial state) | Auto-saves recovery backups every 2 minutes; use **File > Save a Copy with Audio...** to gather all audio for another computer |
| `.tqrack` | An Effects Rack chain with all plug-in settings | Reuse across files via **Window > Load Rack...** |
| `.tqseq` / `.tqkit` | A saved pattern/sequence or multi-part kit | Double-click directly in Finder or Explorer to open in Torqwave |
| `.tqinstrument` | A saved instrument plug-in preset (including third-party drum kits) | Saved in your user `Instrument Presets` folder |

*Legacy SpectraBlade files (`.sbproject`, `.sbsession`, `.sbrack`) open directly in Torqwave.*

![File Info metadata and Broadcast Wave editor](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-fileinfo.png)

Open **File > File Info** to edit standard tags (Title, Artist, Album, Genre, Year, Track, Comment), embed front cover art (JPEG or PNG up to 8 MB), and edit Broadcast Wave (BWF) descriptions.

---

## Audio & Video Format Support

| Format | Opens | Exports / Saves |
|---|---|---|
| **WAV (PCM, Float, RF64, BW64, Ogg-in-WAV, ADM BWF)** | Native (with markers, regions, BWF/ADM) | 8/16/24-bit PCM, 32-bit float, 24-bit ADM BWF |
| **AIFF / AIFC** | Native (with markers & tags) | 8/16/24-bit with markers & tags |
| **FLAC** | Native (with tags) | 16-bit or 24-bit with tags |
| **MP3** | Native (sample-accurate seek) | 96-320 kbps CBR or V0/V2/V4 VBR |
| **AAC (`.m4a`)** | Native / `ffmpeg` on Linux | 96-320 kbps |
| **Ogg Vorbis** | Native | Read-only |
| **Opus** | Native / `ffmpeg` | Via `ffmpeg` |
| **Apple Lossless, WavPack, AC-3** | Via `ffmpeg` | Via `ffmpeg` |
| **WMA, E-AC-3, Monkey's Audio, TTA, MKA, MP2, AMR, DTS** | Via `ffmpeg` | Read-only |
| **Standard MIDI (`.mid`)** | Native | Type 1 `.mid` (session or pattern) |
| **Video Soundtracks (MP4, M4V, MOV, MKV, WebM, AVI)** | Via `ffmpeg` | **Save Sound/Mix into Video...** |

---

## Related Pages
- Previous: [Video, Surround and 3D Spatial](Video-Surround-and-3D-Spatial)
- Next: [Ask Torq Local AI](Ask-Torq-Local-AI)
- [Getting Started](Getting-Started)
