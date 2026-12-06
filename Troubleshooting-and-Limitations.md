# Troubleshooting and Limitations

We believe good documentation tells you both how to fix common problems and what the software honestly does not do yet.

![Torqwave Settings window](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/guide-settings.png)

---

## Where Torqwave Stands (Honest Limitations)

Torqwave is in **Feature Lock toward 1.0.0**. That means we are focusing on real-world studio reliability and fixing rough edges until a full round of daily studio work adds zero new bugs to [`docs/DOGFOODING.md`](https://github.com/BobClawblaw/torqwave/blob/main/docs/DOGFOODING.md).

Here is a plain summary of current gaps, trade-offs, and intentional non-goals:

| Area | Honest Status |
|---|---|
| **App Signing & Notarization** | Releases are ad-hoc signed on macOS and unsigned on Windows (not yet Apple-notarized or EV-signed). First launch requires **Open Anyway** (macOS) or **More info > Run anyway** (Windows). |
| **Windows & Linux Studio Testing** | macOS (`arm64` and `x86_64`) gets daily hands-on studio dogfooding. Windows and Linux builds pass our full automated headless test suites on every release, but have **not** yet had the same extensive hands-on testing across diverse physical interfaces and desktop setups. |
| **Linux Audio** | Uses **ALSA** only. PipeWire and PulseAudio work via their ALSA compatibility layer, but there is no native JACK backend yet. |
| **Stem Separation** | **Partial:** `Effects > Spectral > Rebalance` uses classical DSP rather than neural ML stem separation (neural models are intentionally kept out of the core app). |
| **Dolby Atmos / ADM BWF** | **Partial:** Clean-room ADM BWF authoring, monitoring, and binaural headphone preview built on open ITU-R specs. **Not affiliated with or certified by Dolby**, and exports have not yet been hand-tested in Dolby Atmos Renderer. Binaural Distance (`Off/Near/Mid/Far`) is saved locally in your session rather than written to proprietary Dolby metadata chunks. |
| **Ask Torq AI** | **Partial / Experimental:** Offline direct commands are deterministic, while local LLM tool calling depends on whichever external local model you connect. Always review and audition plans before clicking **Apply**. |
| **Third-Party Project Importers** | DAWproject, FL Studio `.flp`/`.zip`, and experimental Massive X `.nksf` import cannot recreate closed-source proprietary native synths (such as Sytrus, Harmor, FLEX, Patcher, HALion Sonic, or Polymer). Anything that cannot transfer is listed plainly after import. |
| **Intentionally Out of Scope** | **ARA 2** integration, **32-bit plug-ins / bit-bridging**, built-in **scripting APIs**, user accounts, telemetry, and bundled proprietary AI weights. |

---

## Quick Fixes for Common Issues

### Torqwave Won't Open on First Launch
- **macOS:** Launch once, dismiss the warning, then open **System Settings > Privacy & Security** and click **Open Anyway**.
- **Windows:** Click **More info > Run anyway** on the SmartScreen prompt.

### No Sound During Playback
1. Open **Settings > Audio** (`Cmd-,` / `Ctrl-,`) and check that the right audio interface, output channels, and a supported sample rate are chosen.
2. Check the **Output** selector in the bottom status bar.
3. Bypass plug-ins in the **Effects Rack**, **Master Bus Effects**, or on the active track in case a gate or effect is muting the signal.
4. In Multitrack, run **Multitrack > Tracks > Unsolo All** and **Unmute All**.
5. If a synth note is stuck, press **Silence All Instruments (`Shift-Cmd-.`)**.

### Crackles or Audio Dropouts
Keep an eye on the **CPU load & dropout counter** in the bottom-right corner:
- Raise your audio **buffer size** in **Settings > Audio**.
- Freeze heavy tracks with **Multitrack > Render and Export > Freeze Track**.
- Close heavy background apps competing for CPU.

### Recording Says Sample Rates Don't Match
Recording always runs at the open file's or session's sample rate. Either switch your interface's sample rate in **Settings > Audio**, or convert the audio file via **Edit > Convert Sample Rate...**.

### "Choose an input to record from first"
- **Editor:** Pick a hardware **Input** at the bottom of the window.
- **Multitrack:** Click the **`In`** button on each armed audio track header to choose its input channels.

### A Plug-in Is Missing or Marked "Not Working"
- Open **Window > Plug-ins...** and sort by **Status** (or scroll to the bottom) to see failed plug-ins. The exact reason is written to `Torqwave.log`.
- After updating a plug-in, click **Retry Not Working**.
- Make sure the plug-in is **64-bit** (32-bit plug-ins are not supported) and lives in one of the standard folders listed in [Effects, Plug-ins and Mastering](Effects-Plug-ins-and-Mastering).
- Remember that **instruments** load from an instrument track's **`Inst`** button, not from **`+ Add Effect`**.

### Video Panel Is Blank or a File Format Won't Open
Install optional **`ffmpeg`** for extra codecs (ALAC, WavPack, WMA, AC-3, Opus export) and video containers (MKV, WebM, audio extraction, Windows/Linux video playback):
- **macOS:** `brew install ffmpeg`
- **Windows:** `winget install Gyan.FFmpeg`
- **Linux:** `sudo apt install ffmpeg` (or your distribution's package manager)

### Video Feels Slightly Ahead or Behind on an External TV or Monitor
Open **Settings > Playback**, make sure **Frame-accurate video sync** is on (the default), and adjust **Video sync offset (`-250` to `+250 ms`)** to match your display's hardware lag.

---

## Where Settings and Logs Live on Disk

| Operating System | Settings & User Presets | Log File |
|---|---|---|
| **macOS** | `~/Library/Application Support/Torqwave` (and `~/Library/Torqwave` for user library presets) | `~/Library/Logs/Torqwave/Torqwave.log` |
| **Windows** | `%APPDATA%\Torqwave` | `%APPDATA%\Torqwave` |
| **Linux** | `~/.config/Torqwave` | `~/.config/Torqwave` |

`Torqwave.log` records audio device startup, plug-in scans, errors, and crash details. Everything stays strictly local on your machine and is never uploaded anywhere.

---

## Reporting a Bug

Open an issue at **[github.com/BobClawblaw/torqwave/issues](https://github.com/BobClawblaw/torqwave/issues)** and include:
1. Your **Torqwave version** (from **About Torqwave**, including commit/build date for source builds) and **OS / CPU**.
2. **What you did**, what happened, and what you expected.
3. The **file type or plug-in name/format** if one was involved.
4. Relevant lines from **`Torqwave.log`** (and on macOS after a crash, the matching `.ips` crash report from `~/Library/Logs/DiagnosticReports`).

---

## Related Pages
- Previous: [Architecture, Fuzzing and Testing](Architecture-Fuzzing-and-Testing)
- [Getting Started](Getting-Started)
- [Home](Home)
