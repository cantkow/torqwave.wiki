# Architecture, Fuzzing and Testing

Torqwave is built as a **100% clean-room, zero-JUCE, zero-telemetry C++20 application** under **AGPL-3.0**. This page explains how Torqwave is structured under the hood and how every audio codec, file importer, DSP processor, plug-in host, and UI panel is verified.

![Torqwave Quality and Verification overview](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/site-quality.png)

---

## Clean-Room Runtime: `TorqCore` (Zero JUCE)

In version `0.25.0`, Torqwave replaced all 13 JUCE framework modules with **`TorqCore`**, our own clean-room C++20 runtime (`51,388+` lines of code). Owning the entire stack keeps Torqwave free of dual-licensing restrictions and lets us fix low-level platform, rendering, and plug-in bugs directly at the source:

- **Native OS integration:** Direct Cocoa / CoreAudio / CoreMIDI / AVFoundation on macOS, Win32 / WASAPI / WinMM on Windows, and X11 / ALSA on Linux.
- **Clean-room file codecs & parsers:** Native WAV/RF64/BW64/Ogg-in-WAV/ADM BWF, AIFF, FLAC, MP3, Ogg Vorbis, DEFLATE/zlib, ZIP, PNG, JPEG, TrueType fonts, XML, JSON, LV2 Turtle, Standard MIDI, DAWproject v1.0, FL Studio `.flp`/`.zip`, NI Maschine/Battery/Massive X, Akai MPC, SoundFont 2, and SFZ.
- **Native 64-bit plug-in hosts:** Audio Units (v2/v3), VST3, CLAP 1.2, 64-bit VST2, and LV2 with crash-isolated out-of-process scanning, clean transport reset, and natural tail ring-out on Stop.
- **Hard Zero-Telemetry Rule:** Torqwave has zero telemetry, zero analytics, zero crash beacons, zero license checks, and zero background update checks. The app never opens a network socket unless you explicitly trigger an action (opening a docs link or configuring an optional Ask Torq endpoint).

---

## Continuous Parser Fuzzing (ASan + UBSan)

Whenever you drop an unfamiliar WAV, FLAC, font, MIDI file, or third-party DAW project onto an audio app, your system runs C++ parsing code on untrusted binary bytes. Standard unit tests check *valid* files; fuzzing throws billions of corrupted, truncated, and adversarial files at our parsers under **AddressSanitizer (ASan)** and **UndefinedBehaviorSanitizer (UBSan)** to catch crashes, memory bugs, and hangs before users ever see them.

| Metric | Verified Result |
|---|---|
| **Active Fuzz Targets** | **10** targets covering every codec, archive, font, importer, spatial, and mixer parser |
| **Cumulative Executions** | **32.87B+** runs across macOS `arm64` and Linux `x86_64` (LLVM `libFuzzer`) |
| **Bugs Found & Fixed** | **12 / 12** fixed (`FUZZ-001` through `FUZZ-012`) |
| **Saved Crash/Hang Replays** | **169 / 169** replayed cleanly after fixes |
| **Open Findings** | **0** |

### What the 10 Fuzz Targets Cover (`Fuzz/`)
1. `fuzz_audio_codecs`: WAV/RF64/BWF, AIFF/AIFC, FLAC, and Ogg Vorbis (including hostile seeks).
2. `fuzz_data_formats`: DEFLATE/zlib, ZIP, PNG, JPEG, XML, JSON, LV2 Turtle, and Standard MIDI Files.
3. `fuzz_truetype`: `.ttf`/`.ttc` font tables and simple/compound glyph outlines.
4. `fuzz_ni_importers`: NI Maschine, Massive X `.nksf`, Battery 4, FastLZ decompression, and path-traversal guards.
5. `fuzz_sampler_importers`: SoundFont 2 (`.sf2`), SFZ (`.sfz`), and Akai MPC (`.xpm`).
6. `fuzz_markers_csv`: RFC 4180 CSV markers, WAV/AIFF cue metadata, and XML round-trips.
7. `fuzz_adm_bwf`: RIFF/RF64/BW64 ADM BWF parsing and validation across permissive, Dolby Atmos v1.1, and ITU-R BS.2076-3 profiles.
8. `fuzz_flp_import`: FL Studio `.flp`/`.zip` binary streams, archive bounds, and Fruity Wrapper chunks.
9. `fuzz_dawproject`: DAWproject v1.0 ZIP archives, zip-slip guards, XML validation, and routing-cycle rejection.
10. `fuzz_session_patterns`: Hostile MIDI, XML envelopes, session edits, and multi-channel / loop-folded mixer renders.

Full live campaign numbers and root-cause writeups live in [`docs/FUZZING.md`](https://github.com/BobClawblaw/torqwave/blob/main/docs/FUZZING.md).

---

## Automated Verification Suites

Torqwave builds a full console test suite (`TorqwaveTests`) alongside standalone runtime tests (`TorqCoreTests`), covering **128 suites and 3,376+ checks**:

- **Cross-platform builds:** Verified before every release on macOS Universal (**both Apple Silicon `arm64` and Intel `x86_64` under Rosetta**), Windows `x64`, and Linux `x86_64`.
- **`TorqCoreTests` (205+ checks):** Exercises codecs, XML/JSON, compression, images, TrueType rendering, FFT/filters, IPC, and graphics primitives directly.
- **`WaveSynth` 100% Bit-Identity (`--synth-identity`):** Confirms sample-for-sample identical synth output across existing patches, presets, and architectures whenever the synth changes.
- **Interactive Desktop GUI Checks (`--gui-interaction`, `--theme-sweep`):** Verifies widgets, curved vector strokes, cross-panel drag-and-drop, Piano Roll and Score input, zero missing glyphs across all 10 themes, and deterministic guide screenshots.
- **Real-World Plug-in Audits:** Audited against **1,050 installed plug-ins** (954 working, 96.3% Apple Silicon pass rate, 0 VST3/CLAP crashes) plus an 83-plug-in flagship GUI and audio/MIDI torture sweep.
- **83-Requirement ADM / Spatial Compliance Matrix:** Verified across four dedicated spatial test suites (see [`docs/verification/ADM-COMPLIANCE.md`](https://github.com/BobClawblaw/torqwave/blob/main/docs/verification/ADM-COMPLIANCE.md)).
- **Live Video Sync Soak (`--video`):** 29 multi-codec video checks plus repeated live playback soaks verifying `0.0 ms` drift between video frames and the heard audio clock.
- **Public Dogfooding Fix Log:** Every studio bug found in real use is logged openly in [`docs/DOGFOODING.md`](https://github.com/BobClawblaw/torqwave/blob/main/docs/DOGFOODING.md) (`172` fixes tracked on the road to `1.0.0`).

---

## Running Tests and Fuzzers Yourself

```bash
# Full headless suite
./build/TorqwaveTests_artefacts/Release/TorqwaveTests --headless

# Synth bit-identity verification
./build/TorqwaveTests_artefacts/Release/TorqwaveTests --synth-identity

# Standalone TorqCore runtime tests
./build/TorqCore/TorqCoreTests

# Focused feature suites (examples)
./build/TorqwaveTests_artefacts/Release/TorqwaveTests --patterns
./build/TorqwaveTests_artefacts/Release/TorqwaveTests --dawproject
./build/TorqwaveTests_artefacts/Release/TorqwaveTests --video

# Build & run coverage-guided ASan + UBSan fuzzers
bash Scripts/fuzz.sh
```

---

## Related Pages
- Previous: [Keyboard Shortcuts and Mouse](Keyboard-Shortcuts-and-Mouse)
- Next: [Troubleshooting and Limitations](Troubleshooting-and-Limitations)
- [Home](Home)
