# Effects, Plug-ins and Mastering

Torqwave gives you **36 built-in plug-ins** ready the moment you open the app, native hosting for **5 third-party 64-bit plug-in formats**, and built-in **EBU R128 / ATSC A/85** loudness, delivery compliance, and mastering tools.

![Parametric EQ with thermal spectrum heatmap and interactive bands](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-eq-dialog.png)

---

## Quick Menu Effects vs the Live Effects Rack

You can process audio in whichever style fits the moment:

- **Direct Menu Effects (`Effects` menu):** Pick an effect, audition it with `Space`, compare dry vs wet with **Bypass**, pick from **201 factory presets** (or save your own), and press `Return` to commit it as one undo step.
- **Live Effects Rack (`Window > Effects Rack`, `Option-Cmd-E`):** Stack multiple effects non-destructively and tweak them together while audio plays.
  - In the **Editor**, click **Apply** (`Cmd-R`) when you want to bake the chain into your file (Torqwave clears the rack automatically afterward so you do not hear the chain twice, and Undo brings both audio and rack back). Or leave the rack live and export straight through it using **Save As...**, **Save Selection As...**, **Export as MP3 or AAC...**, or **Export with ffmpeg...**.
  - In **Multitrack**, the same panel automatically switches to **Master Bus Effects** and saves with your session.
  - Save favorite chains anytime via **Window > Save Rack...** / **Load Rack...** (`.tqrack`).

---

## Working with Effect Chains

Every effect list in Torqwave (the **Effects Rack**, **Master Bus Effects**, **Track FX popover**, **Track Inspector**, and **Mixer strip FX**) works the exact same way:

- **Drag to reorder:** Grab the drag handle (`⋮⋮`) or drag a slot up or down. An orange line shows where it will drop.
- **Click a slot** to open its editor window.
- **Toggle the left switch** to bypass an effect while A/B comparing.
- **Click the `▾` button (or right-click)** to swap the plug-in **in place** without losing its position in the chain, pick a sidechain source, or move it.
- **Click `x`** to remove it.

---

## All 36 Built-in Plug-ins

Built-in plug-ins require no scanning, automate cleanly, and recall identically across macOS, Windows, and Linux.

### Core Mixing & Mastering (17)
- **EQ:** Parametric EQ (with live thermal heatmap, FFT histogram, and musical note/mix-band header), Dynamic EQ, 10-Band Graphic EQ, and 31-Band Graphic EQ.
- **Dynamics:** Compressor (with sidechain and linked surround detection), Multiband Compressor, True-Peak Limiter, Maximizer (with Transparent, Balanced, and Loud character modes plus Transient Emphasis), De-Esser, and Transient Shaper.
- **Tone & Stereo:** Exciter and Multiband Stereo Width (for tightening low end to mono while widening highs).
- **Space & Modulation:** Chorus, Flanger, Phaser, Algorithmic Reverb, and Convolution Reverb (loads your own impulse responses).

### Creative Live Effects (10)
- **Time & Space:** Delay (Stereo, Ping-Pong, Tape with wet ducking), Shimmer Delay (pitch-shifted grain reflections), and Spectral Freeze (live STFT freeze, blur, pitch shift, and brightness tilt).
- **Color & Movement:** Distortion (Tape, Tube, Soft/Hard Clip, Wavefold, and Bitcrush with 4x oversampling), Auto-Filter (LFO, envelope follower, or sidechain), Volume Shaper (tempo-synced sidechain pump and 8-step curve with low-band split), Noise Gate, Tremolo & Auto-Pan, Frequency Shifter (Hilbert single-sideband with stereo split and ring mod), and a 24-band Vocoder (internal chord synth or external sidechain carrier).

### Live MIDI FX (4), Instruments (4), and Hardware Utility (1)
- **MIDI FX (for instrument tracks):** MIDI Arpeggiator, MIDI Chord, MIDI Scale, and MIDI Echo.
- **Instruments:** Torqwave Synth, Basic Drums, Torqwave Sampler, and StringSwarm (see [Built-in Instruments](Built-in-Instruments)).
- **Hardware Insert:** Routes a track or bus out through your audio interface to outboard analog gear and back with automatic round-trip latency compensation.

---

## Third-Party Plug-ins (64-Bit Only)

Open **Window > Plug-ins...** and click **Scan for Plug-ins**. Scanning runs in an isolated worker process: if a plug-in crashes or hangs for more than 60 seconds, Torqwave logs the error, marks it **Not Working**, and keeps running. Click any table column header to sort by name, maker, format, or status, and click **Retry Not Working** after updating a plug-in.

| Format | Platforms | Default Folders Scanned |
|---|---|---|
| **Audio Units (AU v2 & AUv3)** | macOS | `/Library/Audio/Plug-Ins/Components`, `~/Library/Audio/Plug-Ins/Components`, AUv3 extensions |
| **VST3** | macOS, Windows, Linux | Standard system and user `VST3` folders on each OS |
| **CLAP 1.2** | macOS, Windows, Linux | Standard system and user `CLAP` folders plus `CLAP_PATH` |
| **64-bit VST2** | macOS, Windows, Linux | Standard system and user `VST` / `VstPlugins` folders plus `VST_PATH` (Linux) |
| **LV2** | macOS, Linux | Standard system and user `LV2` folders plus `LV2_PATH` |

*Note:* 32-bit plug-ins, bit-bridging, and ARA 2 are not supported.

---

## Metering, Loudness, and Mastering

Switch to **Window > Workspace > Analysis** to view **Levels**, **Frequency Analysis**, and the **Phase Meter** together, or open **Window > Tonal Balance** to compare your mix curve against genre targets (Full mix, Bass-heavy, Bright, Speech, Orchestral).

When a track, mixer strip, or transport meter flashes red for clipping (`>= 0 dBFS`), it latches so you notice it, then **clears automatically** as soon as you pull down the fader, tweak or bypass an effect, or press Play again (or click the meter anytime to clear it manually).

![Meet Delivery Spec dialog](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-delivery.png)

### Meeting a Broadcast or Streaming Spec in One Step
Choose **Effects > Level and Loudness > Meet Delivery Spec...** to hit a target loudness and true-peak ceiling automatically with a clear PASS/FAIL report:

| Preset Spec | Target | Tolerance | True-Peak Ceiling |
|---|---|---|---|
| **EBU R128** (European broadcast) | `-23 LUFS` | `±0.5 LU` | `-1.0 dBTP` |
| **ATSC A/85** (US broadcast) | `-24 LKFS` | `±2.0 LU` | `-2.0 dBTP` |
| **Podcast / Online -16** | `-16 LUFS` | `±1.0 LU` | `-1.0 dBTP` |
| **Streaming -14** | `-14 LUFS` | `±1.0 LU` | `-1.0 dBTP` |
| **Custom** | `-70 to 0 LUFS` | `0.1 to 10 LU` | `-30 to 0 dBTP` |

You can apply the exact same delivery specs directly inside **Multitrack > Mix Down** and **Export Stems** (when exporting stems, Torqwave applies one shared gain across all stems so they still sum back to your exact delivered master).

### Typical Mastering Order in Torqwave
1. **Balance tone:** Shape with **Parametric EQ** or borrow a reference track's curve using **Match EQ**, checking against **Tonal Balance**.
2. **Control dynamics:** Use gentle **Compressor**, **Multiband Compressor**, or **Transient Shaper** if needed.
3. **Check stereo image:** Tighten lows and open highs with **Multiband Stereo Width** while watching the **Phase Meter**.
4. **Set loudness:** Drive into **Maximizer** (or run **Meet Delivery Spec...**).
5. **Preview lossy codecs:** Open **Codec Preview...** to hear how MP3 or AAC compression affects your highs before exporting.
6. **Dither last:** Apply **Dither...** (None, Light, or Strong noise shaping) as the final step when saving to 16-bit or 24-bit integer files.

---

## Related Pages
- Previous: [Audio and Spectral Editing](Audio-and-Spectral-Editing)
- Next: [Multitrack Mixing and Recording](Multitrack-Mixing-and-Recording)
- [Built-in Instruments](Built-in-Instruments)
