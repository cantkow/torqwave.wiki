# Getting Started

This guide walks you through installing Torqwave, setting up your audio interface and plug-ins, installing optional `ffmpeg` for video and extra codecs, and building from source if you prefer to compile it yourself.

---

## 1. Download and Install

Download the latest release for your system from [GitHub Releases](https://github.com/BobClawblaw/torqwave/releases/latest).

### macOS 13+ (Apple Silicon & Intel Universal)
1. Open `Torqwave-<version>.dmg` and drag **Torqwave.app** into **Applications**.
2. **First launch note:** Releases are ad-hoc signed rather than Apple-notarized (full Developer ID notarization is planned post-1.0). If macOS blocks the first open, dismiss the warning, open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway**.

### Windows 10+ (64-bit)
- Run `Torqwave-<version>-windows-x64-setup.exe` for a standard install, or unzip `Torqwave-<version>-windows-x64.zip` to run it portably.
- If Windows SmartScreen appears on the unsigned installer, click **More info > Run anyway**.
- Supports **WASAPI**, **DirectSound**, and **ASIO** audio drivers.

### Linux (x86_64)
1. Extract `Torqwave-<version>-linux-x86_64.tar.gz`.
2. Run `./install.sh` to install for your user (`~/.local`), or `sudo ./install.sh --system` for all users.
- Uses **ALSA** for audio. PipeWire and PulseAudio work automatically through their ALSA compatibility layer (native JACK support is not yet implemented).

---

## 2. Optional: Install `ffmpeg`

Torqwave opens and saves WAV (including RF64, BW64, and ADM BWF), AIFF, FLAC, MP3, Ogg Vorbis, and system AAC out of the box.

Install `ffmpeg` once if you want video features (**Save Mix into Video**, **Find Cuts**, MKV/WebM previews on macOS, or video playback on Windows and Linux) or extra audio codecs (Apple Lossless, WavPack, Opus export, AC-3, WMA, DTS, and video soundtracks):

```bash
# macOS (Homebrew)
brew install ffmpeg

# Windows (winget)
winget install Gyan.FFmpeg

# Ubuntu / Debian Linux
sudo apt install ffmpeg
```

Torqwave automatically detects `ffmpeg` on your `PATH` and in standard Homebrew or system folders.

---

## 3. Five-Minute First Launch Setup

1. **Pick your audio interface:** Press **`Cmd-,`** (`Ctrl-,` on Windows/Linux) to open **Settings > Audio**. Choose your output device, input device, sample rate, and buffer size. You can also switch output and input devices anytime from the bottom status bar.
2. **Scan your third-party plug-ins:** Open **Window > Plug-ins...** and click **Scan for Plug-ins**. Every plug-in is tested in a separate helper process, so if a third-party plug-in crashes or freezes, Torqwave skips it safely and keeps running.
3. **Start working:**
   - Drag and drop any audio file, video, `.dawproject`, or FL Studio `.flp`/`.zip` onto the window.
   - Press **`Cmd-O`** (`Ctrl-O`) to open a file, **`Cmd-N`** (`Ctrl-N`) to create a blank file, or **`Cmd-4`** (`Ctrl-4`) to switch straight into a Multitrack DAW session.
   - Prefer skipping the Home Screen next time? Turn on **Settings > Start > Reopen last file** (or **Continue where you left off**).
4. **Keep the manual handy:** Press **`F1`** (*Help > User Guide*) anytime for the built-in offline documentation.

> **Upgrading from SpectraBlade (pre-0.16.0)?** Torqwave automatically migrates your old settings on first launch and opens `.sbproject`, `.sbsession`, and `.sbrack` files without any conversion step.

---

## 4. Building from Source

Torqwave has no external framework download (its runtime lives right inside `TorqCore/`). CMake only fetches LAME 4.0 and Signalsmith Stretch/Linear with SHA-256 verification.

### macOS (Xcode Command Line Tools + CMake 3.22+)
```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 12
open build/Torqwave_artefacts/Release/Torqwave.app
```

### Windows (Visual Studio 2022+ x64 Native Tools Prompt)
```bat
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
build\Torqwave_artefacts\Release\Torqwave.exe
```

### Linux (GCC 13+ or Clang 16+, CMake 3.22+)
```bash
sudo apt install build-essential cmake ninja-build pkg-config libasound2-dev \
    libx11-dev libxext-dev libxrender-dev libxrandr-dev libxcursor-dev libsqlite3-dev
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
build/Torqwave_artefacts/Release/Torqwave
```

To run the test suite or parser fuzzers on your build, see [Architecture, Fuzzing and Testing](Architecture-Fuzzing-and-Testing).

---

## Next Steps
- Next: [Workspaces and Navigation](Workspaces-and-Navigation)
- [Audio and Spectral Editing](Audio-and-Spectral-Editing)
- [Multitrack Mixing and Recording](Multitrack-Mixing-and-Recording)
