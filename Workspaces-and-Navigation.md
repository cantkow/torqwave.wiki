# Workspaces and Navigation

Torqwave puts a single-file audio editor and a multitrack DAW inside one dockable window. You can clean up a vocal take or sound effect in the Editor and jump right back into your Multitrack mix without switching apps.

---

## Editor Mode vs Multitrack Mode

Switch between the two main modes using the **Editor | Multitrack** toggle in the top-left corner, or with shortcuts (`Ctrl` replaces `Cmd` on Windows and Linux):

- **Editor mode** (`Cmd-1` Waveform, `Cmd-2` Spectrogram, `Cmd-3` Waveform + Spectrogram): Designed for surgical work on individual audio files, including waveform cuts, spectral repair, loudness matching, and a live Effects Rack.
- **Multitrack mode** (`Cmd-4`): A full non-destructive DAW timeline for arranging audio, MIDI, and Pattern Tracks, mixing with buses and VCAs, recording takes, writing notation, and scoring to video.

The status bar at the bottom always tells you which mode you are in (**Editing file** or **Multitrack session**), along with your sample rate, device latency, CPU load, and dropout counter.

---

## Docking, Floating, and Built-in Workspaces

Every panel under the **Window** menu can be arranged to fit your screen:

- **Dock** a panel by dragging its tab to any edge of another panel.
- **Stack** panels as tabs by dropping one tab onto the middle of another panel.
- **Float** a panel onto a second monitor by dragging its tab outside the main window.
- **Maximize or restore** the active panel group by double-clicking its tab, clicking the `...` menu on the tab bar, or pressing **`Shift-Cmd-F`**.

Torqwave includes **5 ready-made Workspaces** under **Window > Workspace** (and you can save your own layouts with **Save Workspace As...**):

| Workspace | Best For |
|---|---|
| **Classic** | Everyday single-file editing: Editor in the center, Files on the left, Effects Rack and Selection/View on the right |
| **Editing** | Longer restoration sessions: adds Undo History beside the Effects Rack and a wide Levels meter across the bottom |
| **Multitrack** | Full DAW production: Track Inspector, Patterns, and Sequence Library on the left; Clip Properties, Master Bus Effects, Markers, and Clip List on the right; Mixer and Pattern Editor tabbed at the bottom |
| **Analysis** | Mastering and QC: Editor paired with Spectrum Analyzer, Phase Meter, and Levels across the bottom |
| **Sequencer** | Focused beat and riff writing: Sequencer in the center, Sequence Library on the left, and Idea Board at the bottom |

---

## Themes, Console Controls, and Time Formats

Customize how Torqwave looks and reads time in **Settings > Look** (`Cmd-,` / `Ctrl-,`):

- **10 Built-in Themes:** Six dark themes (`Dark`, `Darker`, `Slate`, `Charcoal`, `Studio`, `Midnight`), three light themes (`Light`, `Paper`, `Fog`), and `High Contrast`.
- **Custom Colors:** Pick your own highlight accent (`Blue`, `Teal`, `Orange`, or `Violet`) and waveform color independently of the theme.
- **Hardware-Style Console Controls:** Recessed fader tracks with clear detents and tick marks. Double-click any slider or knob to snap it right back to its default value.
- **Time Formats (*View > Time Format*):** Switch rulers and clocks between Minutes & Seconds, Decimal Seconds, Samples, Bars & Beats (optionally displaying clock time right underneath via **Multitrack > Tempo > Time with Bars**), and SMPTE timecodes (`23.976`, `24`, `25`, `29.97` drop-frame, `29.97` non-drop, and `30 fps`).

![Torqwave Light theme showing the waveform editor and docked panels](https://raw.githubusercontent.com/BobClawblaw/torqwave/main/docs/screenshots/theme-light.png)

---

## Everyday Navigation Habits Worth Knowing

- **Scroll wheel on any slider:** Hover over any track volume, pan, mixer fader, send, Track Inspector control, Settings slider, or plug-in parameter and turn the mouse wheel to adjust it smoothly.
- **Fine precision (`Shift + Scroll`):** Hold **`Shift`** while turning the mouse wheel for exact **`0.1 dB`** or **`1%`** steps.
- **Overview strip above the ruler:** Drag inside the highlighted window to pan across a long file or session, drag either edge to zoom, click anywhere to jump there, or double-click to show the whole timeline (`Cmd-0`).
- **Quick zooming and panning:** Use `Cmd-=` / `Cmd--` to zoom horizontally, `Cmd-E` to zoom into your selection, `Option-scroll` to zoom vertically, and `Shift-scroll` (or drag with the middle mouse button / `H` Hand tool) to pan left and right.
- **Scrubbing:** While stopped, click and drag across the time ruler to hear audio scrub live under the pointer.

---

## Related Pages
- Previous: [Getting Started](Getting-Started)
- Next: [Audio and Spectral Editing](Audio-and-Spectral-Editing)
- [Keyboard Shortcuts and Mouse](Keyboard-Shortcuts-and-Mouse)
