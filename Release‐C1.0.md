# Release Notes — BBS CS (Catalyst Studio) vC1.0

**Release Tag:** `C1.0`  
**Minecraft Version:** `Fabric 1.20.4`  
**Status:** Initial Public Release  

Welcome to the official launch of **BBS CS (Catalyst Studio)** — a high-performance, standalone machinima and video production framework for Minecraft.

---

## 🌟 Major Highlights

### 🎬 Catalyst NLE Timeline Workspace
* Multi-track video and audio sequencing environment directly inside the client.
* Dedicated editing toolset: Frame-accurate Razor cuts, Ripple edits, Slip & Slide trimming, and visual beat markers.
* Decoupled preview scrubbing allowing smooth, responsive frame navigation without game tick stutter.

### 📷 Pro Optics & Cinematography Suite
* Real-world prime lens emulation ranging from ultra-wide (14mm) to telephoto (135mm).
* Physically based Depth of Field (DoF) with customizable aperture blades (including anamorphic oval bokeh).
* Lens imperfection simulation: Chromatic aberration, barrel distortion, and anamorphic streak glare.
* Smooth camera path interpolation with Bézier/Quintic curves and natural handheld procedural camera shake.

### 🎧 Soxr Studio Audio Engine
* Replaced standard audio pipeline with a 48kHz, 32-bit floating-point mastering workspace.
* Pristine sample-rate conversion powered by the high-precision Soxr library (zero pitch aliasing).
* Timeline audio clip waveforms, Bézier volume curve automation, and spatialized 3D audio anchors.

### ⚡ Deliver Pipeline (Hardware-Accelerated Render Engine)
* Direct GPU-accelerated video encoding via FFmpeg integration (NVIDIA NVENC, Apple VideoToolbox, AMD AMF, Intel QuickSync).
* Native support for master editing codecs: Apple ProRes 422 / 422 HQ, HEVC (H.265), and high-bitrate H.264.
* Sub-frame temporal motion blur sampling (8 to 32 samples).

### 🚀 Replay LOD & Performance Architecture
* Dynamic Level of Detail (LOD) for background replay actors to minimize vertex overhead in crowded scenes.
* Aggressive frustum and occlusion culling for out-of-frame animation rigs.
* Isolated OpenGL render passes and smart scene chunk RAM caching.

---

## ⚖️ Credits & Acknowledgments
* **Original Blockbuster Mod (BBS):** [McHorse](https://modrinth.com/mod/bbs-mod)
* **BBS FS Port & Codebase:** [Wemppy](https://modrinth.com/mod/bbs-fs)
* **BBS CS (Catalyst Studio):** Developed by **Kynix** & **iamnullman**