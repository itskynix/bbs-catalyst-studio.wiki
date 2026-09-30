# Audio Engine & Soxr Resampling

The **Audio Engine** in BBS CS (Catalyst Studio) completely re-engineers Minecraft's standard audio limitations into a 48kHz, 32-bit floating-point mastering workspace, ensuring zero clipping, artifact-free pitch changes, and frame-accurate lip-syncing.

---

## 🎧 Core Architecture

* **High-Precision Soxr Resampling:** Integrated Soxr (Sound eXchange Resampler) library provides pristine sample-rate conversion without high-frequency aliasing or phase distortion.
* **32-Bit Float Internal Pipeline:** Prevents digital clipping even when stacking multiple loud explosions, dynamic sound effects, and heavy background music.
* **Non-Destructive Gain Staging:** Clip volume adjustments, channel pan, and master faders operate cleanly without degrading original asset fidelity.

---

## 🎚️ Multi-Track Audio Features

* **Real-Time Waveform Rendering:** Pre-renders audio waveforms directly onto the Catalyst NLE timeline clips for tight dialog cuts and beat matching.
* **Volume Envelopes & Keyframing:** Draw continuous fade-ins, fade-outs, and custom crossfades directly on audio clips using Bézier volume curves.
* **Spatialized Sound Anchors:** Tie custom sound cues to world coordinates or actor entities with realistic distance attenuation and directional panning.

---

## 💡 Best Practices

* **Source Formats:** For optimal performance and zero recompression latency, provide sound assets in `.wav` format (48,000 Hz, 24-bit or 32-bit float). High-bitrate `.ogg` files are also natively supported.
* **Headroom Management:** Maintain master output meters peaking between -6 dB and -3 dB to ensure clean dynamics during video exports.