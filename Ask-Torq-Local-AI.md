# Ask Torq (Optional Local AI)

**Ask Torq** turns plain-English requests into inspectable, auditionable edit plans that apply in a single undo step.

> **100% Optional & Privacy-First:** AI is **off by default**, Torqwave bundles **zero AI models**, depends on **no AI company**, and sends **zero telemetry**. Every Torqwave feature works completely without AI. Even with no model server configured, Ask Torq's built-in **Offline Direct Command Mode** handles direct file and session commands locally in C++ with zero network calls.

---

## Two Ways to Use It

### 1. Built-In Offline Direct Commands (Works Out of the Box)
Click **Ask** in the Editor or Multitrack view even without setting up a language model. Straightforward single or multi-step commands (chained with `and`, `then`, `;`, or `,`) run locally with zero network traffic and show the exact same preview and undo plan:

- *"Remove 60 Hz hum, match loudness to -16 LUFS, and trim silence"*
- *"Fade in 10 ms, fade out 50 ms, and normalize to -1 dB"*
- *"Set tempo to 124 BPM, add a reverb bus, and duck the bass under the kick"*
- *"Mute the vocal track, turn the drums down 2 dB, and open the Mixer"*

### 2. Optional Local LLM Server (Experimental)
Want Ask Torq to handle open-ended mixing questions, build effect chains, write drum or bass patterns, or analyze spectral overlap? Connect any OpenAI-compatible local server you run yourself (**Ollama**, **LM Studio**, **llama.cpp**, or **vLLM**):

1. Open **Settings > AI** (`Cmd-,` / `Ctrl-,`).
2. Click **Detect Local** (strictly on-demand when you click the button; never scans in the background) to check Ollama (`localhost:11434`), LM Studio (`localhost:1234`), and llama.cpp (`localhost:8080`), or type your own server address.
3. Pick any model reported by your server.
4. **API key (only if your server requires one):** Saved safely in **macOS Keychain** or **Windows Credential Manager**, or read from `TORQWAVE_AI_KEY` on Linux. Keys are never written to settings files, sessions, or logs.
5. Click **Test** to confirm a fast round-trip reply.

*Audio privacy:* Ask Torq only sends text to your server. Audio never leaves your computer unless you explicitly flip on the off-by-default **Let the model hear clips** switch in **Settings > AI** (used only if you want an audio-capable model to assist Torqwave Synth's Decrypt matcher).

---

## Preview First, Undo in One Click

Ask Torq never silently changes your project:

1. **Works on a scratch copy:** Every proposed edit runs through Torqwave's real menu commands and parameter checks on a temporary copy first.
2. **Easy-to-read transcript:** Reasoning (`Thinking:`) appears in muted italic cleanly separated from the bold orange **`Torq:`** reply.
3. **Pick and choose steps:** Each planned step shows before-and-after measurements and its own checkbox, so you can uncheck any step you do not want before applying.
4. **Hear it first (`Audition`):** Click **Audition** to listen to the proposed file edit (or up to 10 seconds of a proposed session change) before committing.
5. **Single Undo step:** Clicking **Apply** commits your checked steps as one normal undoable action (`Cmd-Z` / `Ctrl-Z` reverts everything at once). Every resulting edit, plug-in chain, note clip, or marker is ordinary Torqwave data with zero ongoing tie to AI.

---

## What Ask Torq Can Help With

- **Audio editing & cleanup (72 file actions):** Measure LUFS, true peak, and clipping; normalize or meet broadcast delivery specs; remove hum, noise, clicks, clipping, or reverb; trim silence; fade edges; rebalance stems; add markers; and build or tweak Effects Rack chains (including your third-party VST3, CLAP, AU, 64-bit VST2, and LV2 plug-ins).
- **Multitrack mixing & patterns (64 session actions):** Add tracks, buses, and folders; route sends, sidechains, and track ducking; add, configure, and automate built-in effects in a single turn; create and place multi-channel patterns; load factory synth patches, drum kits, sequences, or saved user instrument presets; slice an audio clip into Torqwave Sampler; run Torqwave Synth Decrypt; fit tempo to video hit markers; and position 3D Spatial objects.
- **Mix checks & masking analysis:** Render up to 30 seconds offline to measure master loudness, true peak, stereo correlation, per-track levels, and 5-band frequency masking between two tracks (such as kick vs bass or vocal vs guitar).
- **Finding commands in the UI:** Ask *"where is Fit Tempo to Hits?"* or *"open the Spatial Monitor"* and Ask Torq reads Torqwave's live menus and settings instead of guessing.
- **Built for smaller local models:** Automatic unit parsing (`"-6 dB"`, `"128 BPM"`, `"1.2 kHz"`, `"50%"`) helps everyday 7B-14B open-weights local models succeed reliably.

---

## Honest Limits

- **Still experimental:** Local LLM tool calling depends heavily on the model you run. Always review the step checklist and click **Audition** before applying.
- **Outside Ask Torq's scope:** Ask Torq cannot import brand-new audio files from disk, start live microphone recording, export multi-file stems, or click private controls inside a third-party plug-in's custom window that are not exposed as host parameters.

---

## Related Pages
- Previous: [Sound Library and Importers](Sound-Library-and-Importers)
- Next: [Keyboard Shortcuts and Mouse](Keyboard-Shortcuts-and-Mouse)
- [Troubleshooting and Limitations](Troubleshooting-and-Limitations)
