# Video, Surround and 3D Spatial

Torqwave is built for real audio-for-picture and immersive mixing: edit dialogue or score music to **frame-accurate video**, spot sound effects straight onto picture markers, mix in **5.1 or 7.1 surround**, or build **128-channel 3D spatial mixes** with clean-room **ADM BWF** export and import.

![Torqwave Video panel docked beside the waveform editor](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-video.png)

---

## Working to Picture

Open **Window > Video** to dock the picture monitor in your workspace or float it onto a second display.

### Two Ways to Work with Video
- **Fix a video's soundtrack directly (Editor):** Open an MP4, M4V, MOV, MKV, WebM, or AVI file via **File > Open** (requires `ffmpeg` for audio extraction and non-native containers). If you cut, paste, or insert silence, the picture automatically stays matched to your edits. When finished, choose **File > Save Sound into Video...** to write a new video file with your updated audio (video is copied losslessly if duration did not change, or cleanly recut if it did).
- **Score or design sound for picture (Multitrack):** Choose **File > Attach Video...** in your session and set where frame 1 begins via **File > Video Start...**. When your mix is ready, run **File > Save Mix into Video...** to mux your stereo or surround mix back into a clean copy of the picture.

### Frame-Accurate Video Sync (On by Default)
Torqwave locks video playback directly to your live heard audio clock, compensating automatically for plug-in latency (PDC) and audio interface output delay so dialogue lipsync, foley hits, and visual cuts stay tight across playback, jumps, and scrubbing.

- **Toggle & External Display Offset:** Open **Settings > Playback** to toggle **Frame-accurate video sync** (enabled by default) or dial **Video sync offset (`-250` to `+250 ms`)** if you monitor picture on an external HDMI TV or projector with display lag.

| Operating System | How Torqwave Displays Video |
|---|---|
| **macOS** | Native hardware playback for MP4, M4V, MOV (and compatible AVI); `ffmpeg` preview for MKV, WebM, and other containers |
| **Windows** | Native AVI playback; `ffmpeg` preview for MP4, M4V, MOV, MKV, WebM, and other formats |
| **Linux** | Direct `ffmpeg` frame decoding for all video formats (`ffmpeg` required) |

---

## Timecode, Scene Cuts, Tempo Fitting, and Spotting

All picture scoring tools live under **Multitrack > Picture**:

- **Session Timecode (`Session Timecode...`):** Set your frame rate (`23.976`, `24`, `25`, `29.97` drop-frame, `29.97` non-drop, or `30 fps`) and start timecode (like `01:00:00:00`), or click **From Video** to read frame rate and embedded timecode straight from the picture via `ffmpeg`.
- **Find Cuts:** Automatically scans the video for hard camera cuts and places `Cut 01`, `Cut 02`, ... markers right on the first frame of each shot.
- **Mark Hit (`Shift-M`):** Tap `Shift-M` in real time as the video plays to mark story beats (`Hit 01`, `Hit 02`, ...) that music or sound effects should land on.
- **Fit Tempo to Hits...:** Calculates either one best session tempo or a musical **Bar lines** tempo map (with pickup bars where needed) that lands your chosen hit markers squarely on downbeats, showing exact millisecond and frame error for every hit before you apply.
- **Sync-Point Sound Spotting:** Drag any sound from the Sound Library or your desktop onto a marker line in the timeline. Torqwave automatically lines up the sound's **sync point** directly on that marker:
  1. First choice: a cue marker in the file named `"Sync"` (or containing `"Sync"`),
  2. Second choice: the file's first cue marker,
  3. Fallback: the sound's loudest peak (the exact moment of a punch, door slam, or whoosh pass-by).

---

## 5.1 and 7.1 Surround

- **Surround files:** Open, edit, and save 5.1 (`L R C LFE Ls Rs`) and 7.1 (`L R C LFE Lrs Rrs Lss Rss`) audio files directly. Split channels into individual WAVs via **File > Save Channels as Mono Files...**, reassemble mono stems with **File > New File from Mono Files...**, or fold down permanently via **Effects > Stereo and Channels > Make Stereo**.
- **Surround sessions:** Choose **Multitrack > Surround > 5.1 Master** or **7.1 Master**. Place mono or stereo tracks anywhere in the room using each mixer strip's **Surround Pad** (automating Left-Right, Front-Back, Width, and LFE), or convert a track into a native 5.1/7.1 surround track with linked-channel compressor and limiter detection.
- **Monitoring (`Transport` menu):** Switch freely between **Play Surround Folded Down** (for stereo speakers/headphones) and **Play Surround to Separate Outputs** (for multi-channel studio interfaces).

---

## 3D Spatial Mixing and ADM BWF

Turn on **Multitrack > Surround > 3D Spatial / ADM Master (7.1.2 + Objects)** and open **Window > Spatial Monitor** for object-based immersive mixing built on open ITU-R standards.

- **128-channel spatial layout:** One 10-channel **7.1.2 Bed** plus up to **118 dynamic 3D Object channels** (mono or stereo object pairs).
- **Interactive 3D Spatial Room:** Orbit the 3D room view, drag objects around the listener, and automate left/right (`X`), front/back (`Y`), height (`Z`), object **Size**, and **LFE**, plus per-track **Binaural Distance** (`Off`, `Near`, `Mid`, `Far`) for live headphone monitoring.
- **Real-time speaker & headphone monitoring:** Switch live between **Binaural (Headphones)**, **Stereo**, **5.1**, **5.1.4**, **7.1**, **7.1.2**, **7.1.4**, and **9.1.6** (up to 16 hardware outputs).
- **Live Atmos Music Loudness Meter:** Includes a dedicated 5.1 BS.1770-5 loudness and oversampled true-peak monitor targeting the `-18.0 LKFS / -1.0 dBTP` reference window.
- **Export & Import ADM BWF:**
  - **File > Export ADM BWF (Dolby Atmos Profile v1.1)...** (default): Exports 24-bit `48 kHz` or `96 kHz` ADM BWF `.wav` masters (automatically upgrading from RIFF to RF64 above 4 GiB) with post-export loudness QC.
  - **File > Export ADM BWF (ITU-R BS.2076-3 / BW64)...**: Exports open-standard ITU-R BS.2076-3 / BW64 masters.
  - **File > Import ADM BWF (.wav / .bw64)...**: Imports external RIFF, RF64, and BW64 ADM masters including Cartesian and Polar object trajectories.

<details>
<summary><strong>Technical ADM BWF details & honest clean-room notes</strong></summary>

- **Clean-room & not Dolby-certified:** Torqwave's ADM writer, reader, ITU-R BS.2127-1 renderer, and binaural headphone monitor are 100% clean-room AGPL-3.0 code with zero proprietary SDKs. Torqwave is **not affiliated with or certified by Dolby**, and exported masters have **not yet been hand-validated inside Dolby Atmos Renderer**.
- **Binaural Distance is session-local:** Dolby stores binaural distance metadata in an undocumented proprietary chunk outside the open ADM XML whitelist. Torqwave saves Binaural Distance in your `.tqsession` for live headphone monitoring and omits proprietary chunks on export.
- **Multichannel effects:** Hosted plug-ins run as linked stereo pairs (up to 8 pairs / 16 channels); native multichannel VST3/CLAP/AU speaker-arrangement negotiation is not yet implemented.
- Full 83-requirement spec traceability lives in [`docs/verification/ADM-COMPLIANCE.md`](https://github.com/BobClawblaw/torqwave/blob/main/docs/verification/ADM-COMPLIANCE.md).

</details>

---

## Related Pages
- Previous: [Built-in Instruments](Built-in-Instruments)
- Next: [Sound Library and Importers](Sound-Library-and-Importers)
- [Architecture, Fuzzing and Testing](Architecture-Fuzzing-and-Testing)
