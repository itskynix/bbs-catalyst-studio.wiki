# Release Notes — BBS CS (Catalyst Studio) vC1.1

**Release Tag:** `C1.1`  
**Minecraft Version:** `Fabric 1.20.4`  
**Status:** Stability & Rendering Patch Release  

Welcome to the **C1.1** update of **BBS CS (Catalyst Studio)** — focused on critical rendering bugfixes, timeline playback stability, and seamless compositing parity.

---

## 🌟 Major Highlights

### 🎬 Catalyst NLE Playback & Audio Stability
* **Asynchronous Video Decoding:** Completely eliminated main-thread render deadlocks and `(Not Responding)` freezes when loading or playing video layers on the timeline.
* **Background Audio Extraction:** Non-blocking FFmpeg audio demuxing operates via dedicated worker threads, maintaining a responsive 60 FPS UI while decoding waveforms.
* **Drift-Free Seeking & Scrubbing:** Fixed frame-index drift and process-kill loops when mixing framerates (e.g., 25/30 FPS video inside 60 FPS compositions); timeline scrubbing is now debounced and fluid.
* **High-Fidelity Stereo Audio:** Restored native 44.1/48 kHz channel pass-through without muffled downsampling or phase cancellation.

### 🖼️ Studio Viewport & Compositing Engine
* **Atmospheric Skybox & Fog Parity:** Viewport clears now bind to dynamic atmospheric fog color with full opacity (`alpha = 1.0`), eliminating harsh black horizon cuts and transparent background leaks.
* **Fabulous! Graphics Translucent Compositing:** Directly connected Minecraft's `transparencyPostProcessor` to the BBS Framebuffer, properly rendering water surfaces, stained glass, and translucent particles without vanishing in the studio viewport.
* **F1 Fullscreen Cinema Preview:** Restored active framebuffer texture presentation with aspect-ratio preservation when hiding the HUD.
* **Vanilla Leaf Parity:** Preserved Vanilla Fast graphics behavior with solid foliage passes, eliminating sky geometry bleed-through.
* **Sodium Compatibility:** Fully verified and working with Sodium (Fast & Fancy presets).

### ⚡ Deliver Pipeline & Export Integrity
* **Real-Time 1x Export Pacing:** Fixed a double-frame capture bug that caused exported videos to render in accidental slow-motion. Exports now record at an exact 1:1 timeline framerate.
* **100% Physical HUD Isolation:** Viewport monitors, render progress bars, and ETA readouts are completely excluded from exported MP4 files.
* **Clean Master Delivery:** Video frames are grabbed directly from raw world FBO passes before GUI pipelines, ensuring clean, watermark-free delivery.

---

## ⚖️ Credits & Acknowledgments
* **Original Blockbuster Mod (BBS):** [McHorse](https://modrinth.com/mod/bbs-mod)
* **BBS FS Port & Codebase:** [Wemppy](https://modrinth.com/mod/bbs-fs)
* **BBS CS (Catalyst Studio):** Developed by **Kynix** & **iamnullman**