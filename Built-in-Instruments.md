# Built-in Instruments

Torqwave ships with **four full-featured built-in instruments** so you can start writing music and designing sounds immediately with zero third-party downloads.

Every instrument window shares the same fast preset strip at the top: **Previous / Next** arrows (plus `Left` / `Right` keys and mouse wheel), categorized **Favourites**, **♪ Audition**, **Loop**, **Stop**, tempo-synced **Audition Patterns** tailored to basses, leads, chords, pads, and drums, and a built-in clickable/QWERTY **keyboard strip**.

---

## 1. Torqwave Synth

A deep wavetable and sound-design synthesizer with **478 parameters** and **3,685 factory patches** (including 116 Complex multi-layered sound-design presets). Every patch renders identically sample for sample on both Apple Silicon and Intel Macs.

![Torqwave Synth editor showing oscillators, filter, envelopes, and wavetable view](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-synth.png)

### What You Can Do With It
- **9 wavetable oscillators** plus custom **Sampled wavetables**: drag any audio file (or an open file from the Files panel) straight onto an oscillator's wavetable display to turn it into a playable wavetable.
- **Modern sound-shaping tools:** Dual Warp modes, Unison and Unison Chord voicing, Sample Noise Player, and audio-rate Filter 1 FM and feedback.
- **Built-in FX chain:** 3-band EQ, 3-band Multiband OTT compression, Hilbert Frequency Shifter, distortion, chorus, delay, and reverb.
- **Expressive playback:** Responds to Pitch Bend, Mod Wheel, Volume, Expression, Pan, Sustain, Cutoff, and Resonance with smooth, click-free voice stealing.

### Decrypt: Turn Any Audio Sample into a Playable Synth Patch
Have a cool bass stab, lead, or synth tone from a sample pack and wish you had the synth patch for it? Open Torqwave Synth's **Decrypt** tab and drag that audio file right onto the scope:

![Torqwave Synth Decrypt view matching an external recording to live synthesizer patch candidates](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-decrypt.png)

1. Decrypt analyzes the note's timbre, attack, and decay, then evolves Torqwave Synth parameters locally to match it.
2. It presents up to **8 distinct patch variations** on the scope along with a clickable **evolution chain** so you can hear how the match developed.
3. Click **Again** to refine further from any candidate you like, or click **Take** to name and save the patch permanently into your **Decrypted** presets folder.
4. Works 100% locally with no AI needed. If you have optional Ask Torq AI enabled, Decrypt can also ask your local model for structural hints and patch names (every idea is still auditioned and scored objectively, and kept only if it sounds closer).

### Experimental NI Massive X (`.nksf`) Import
Torqwave Synth includes an experimental importer for Native Instruments **Massive X `.nksf`** presets (browsable under a **Massive X Imported** folder). *Honest note:* This is a proof-of-concept clean-room translator; presets map as closely as Torqwave Synth's engine allows and are not exact clones of Massive X.

---

## 2. Basic Drums

A **64-pad drum machine** combining **54 synthesized drum engines** with a **16-layer sampler per pad** and **8 stereo output buses**.

![Basic Drums 64-pad view with pad controls and bus routing](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-drums.png)

- **Ready out of the box:** Every General MIDI drum (all 47 pieces, pitches 35-81) plus extended banks comes pre-voiced with punchy built-in drum synths and click-free choke groups.
- **Layer your own samples:** Drop up to 16 velocity-layered or round-robin samples onto any pad with per-pad trims, pitch, filter, envelopes, pan, and effects.
- **Mix each piece separately:** Route kicks, snares, hats, and percussion out to 8 independent stereo buses.
- **Bring your existing kits:** Imports **NI Maschine (`.mxgrp` / `.mxsnd`)** kits (including Drum Synth settings, per-pad FX, and embedded MIDI patterns), **NI Battery 4 (`.nbkt` / `.nbcl`)**, and **Akai MPC Drum programs (`.xpm`)**.

---

## 3. Torqwave Sampler

A dual-mode sampler for both **chromatic multisampled instruments (Keys)** and **beat/vocal slicing (Slices)**, with automatic pitch detection, automatic loop finding, and **Signalsmith Warp** time-stretching.

![Torqwave Sampler Keys mode with waveform editor, loop points, and zone mapping](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-sampler.png)

- **Keys mode:** Map single samples or full multi-velocity libraries across the keyboard with round-robin playback, forward/reverse/ping-pong loops, crossfades, one-shot mode, **Find Pitch**, and **Find Loop**.
- **Slices mode:** Automatically chop drum breaks or vocal phrases at transients or embedded file markers, fine-tune slice handles by hand, and play slices across your keyboard (or turn any Multitrack audio clip straight into a sliced sampler track with its MIDI pattern placed for you).

![Torqwave Sampler Slices mode cutting a loop across slice markers](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-sampler-slices.png)

- **Warp time-stretching:** Keep loops locked to your session tempo or stretch vocal samples across octaves without speeding them up.
- **Open library import:** Loads **SFZ (`.sfz`)**, **SoundFont 2 (`.sf2`)** with bank/preset switching, and **Akai MPC Keygroups (`.xpm`)**.

---

## 4. StringSwarm

An expressive guitar, plucked-string, and ensemble synth with **296 factory presets**.

![StringSwarm instrument window](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-swarm.png)

- **Expressive play modes:** Switch between **Poly**, **Legato**, and **Mono** with smooth portamento glide controlled by standard MIDI CC 5 (time) and CC 65 (on/off).
- **Clean to Fuzz amp stages:** Includes Clean, Crunch, and Fuzz amps with a dedicated post-amp **Velocity** control so soft and hard playing still feels dynamic even through heavy fuzz.
- **Lush ensemble spread:** Multi-string chorus, stereo widening, and built-in cabinet/ambience shaping.

---

## Related Pages
- Previous: [MIDI, Piano Roll and Score](MIDI-Piano-Roll-and-Score)
- Next: [Video, Surround and 3D Spatial](Video-Surround-and-3D-Spatial)
- [Sound Library and Importers](Sound-Library-and-Importers)
