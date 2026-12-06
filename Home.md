# Welcome to the Torqwave Wiki

**Torqwave is a single-file audio editor, spectral repair suite, mastering desk, and full multitrack DAW in one free native app.**

It runs on macOS, Windows, and Linux with **zero telemetry, zero tracking, no account, and no subscription**, licensed under GNU AGPL-3.0. Everything works completely offline.

![Torqwave Editor showing waveform, spectrogram, Effects Rack, and live meters](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/editor.png)

---

## Find What You Need

| What you want to do | Read this page |
|---|---|
| Install Torqwave, pick your audio interface, and scan plug-ins | [Getting Started](Getting-Started) |
| Learn the layout, dock panels, pick a theme, and get around fast | [Workspaces and Navigation](Workspaces-and-Navigation) |
| Edit waveforms, remove noise/clicks/hum, or paint edits in the spectrogram | [Audio and Spectral Editing](Audio-and-Spectral-Editing) |
| Build effect chains, host third-party plug-ins, and master to loudness specs | [Effects, Plug-ins and Mastering](Effects-Plug-ins-and-Mastering) |
| Record audio or MIDI, arrange clips, mix with buses/VCAs, and export stems | [Multitrack Mixing and Recording](Multitrack-Mixing-and-Recording) |
| Build beats in the Pattern Editor and browse your cross-project Pattern Library | [Pattern Editor and Pattern Library](Pattern-Editor-and-Pattern-Library) |
| Edit MIDI in the Piano Roll, read Grand-Staff Score, or export MusicXML | [MIDI, Piano Roll and Score](MIDI-Piano-Roll-and-Score) |
| Play and program Torqwave Synth (with Decrypt), Basic Drums, Sampler, and StringSwarm | [Built-in Instruments](Built-in-Instruments) |
| Sync to frame-accurate video, spot sound effects, or mix surround & 3D spatial audio | [Video, Surround and 3D Spatial](Video-Surround-and-3D-Spatial) |
| Search a UCS Sound Library or import DAWproject, FL Studio, Maschine, MPC, and SFZ/SF2 | [Sound Library and Importers](Sound-Library-and-Importers) |
| Use built-in offline text commands or connect your own local LLM server | [Ask Torq Local AI](Ask-Torq-Local-AI) |
| Look up keyboard shortcuts, mouse modifiers, and scroll-wheel gestures | [Keyboard Shortcuts and Mouse](Keyboard-Shortcuts-and-Mouse) |
| Explore TorqCore architecture, parser fuzzing, and automated test suites | [Architecture, Fuzzing and Testing](Architecture-Fuzzing-and-Testing) |
| Fix common problems and read what Torqwave honestly does not do yet | [Troubleshooting and Limitations](Troubleshooting-and-Limitations) |

---

## What Ships in the Box

- **Audio Editor & Spectral Repair:** Waveform and spectrogram views, box/lasso/brush spectral selection, Heal, noise reduction, dialogue cleanup, de-click/de-clip/de-reverb, time stretch, pitch editor, and batch processing.
- **36 Built-in Plug-ins (No Scan Needed):** 17 core and mastering effects, 10 creative live effects, 4 real-time MIDI effects, 4 built-in instruments, and Hardware Insert, plus 70+ direct menu repair and utility actions.
- **Third-Party 64-Bit Plug-in Hosting:** Audio Units (macOS), VST3, clean-room 64-bit VST2, CLAP 1.2 (with custom plug-in UIs on all three operating systems), and LV2 (macOS and Linux), scanned out of process so a bad plug-in never takes down your session.
- **Factory Sounds & Patterns:** 3,685 Torqwave Synth patches, 296 StringSwarm presets, a 64-pad Basic Drums machine with 54 synthesized drum sources, 1,024 unique sequences, and 116 multi-part kits across 37 musical styles.
- **Open Interchange:** Clean-room DAWproject v1.0 import and export, FL Studio `.flp`/`.zip` import, ADM BWF export/import, MusicXML 3.1 export, `.mid` import/export, and Maschine, Battery 4, Massive X (experimental), Akai MPC, SFZ, and SF2 importers.
- **Hardened Engineering:** Built on our clean-room, zero-JUCE C++20 runtime (**TorqCore**), backed by **32.87B+** ASan+UBSan parser fuzz runs (0 open crashes), **3,376+** automated tests across 128 suites, and **172** real-world studio fixes tracked publicly.

---

## Where Torqwave Is Right Now

Torqwave is in **Feature Lock toward 1.0.0**. All major editing, DAW, instrument, spatial, and video features are in place, and every release focuses on studio dogfooding, reliability, and polish tracked openly in the [Dogfooding Fix Log](https://github.com/BobClawblaw/torqwave/blob/main/docs/DOGFOODING.md).

We believe in being straightforward about trade-offs. See [Troubleshooting and Limitations](Troubleshooting-and-Limitations) for a clear summary of what Torqwave intentionally leaves out (such as 32-bit plug-in bridging, ARA 2, or bundled cloud AI), what is still experimental, and where Windows and Linux still need more hands-on studio hardware testing.

---

## Useful Links

- **Offline Manual Inside the App:** Press **`F1`** (*Help > User Guide*) anytime.
- **Latest Downloads:** [GitHub Releases](https://github.com/BobClawblaw/torqwave/releases/latest)
- **Feature Comparison:** [Torqwave vs 15 Editors & DAWs](https://github.com/BobClawblaw/torqwave/blob/main/docs/compare/MATRIX.md)
- **Full History:** [CHANGELOG.md](https://github.com/BobClawblaw/torqwave/blob/main/CHANGELOG.md)
- **Issues & Feedback:** [GitHub Issues](https://github.com/BobClawblaw/torqwave/issues)
