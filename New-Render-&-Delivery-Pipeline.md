# Deliver Pipeline & Hardware-Accelerated Rendering

The **Deliver Pipeline** in BBS CS (Catalyst Studio) replaces traditional, slow, frame-by-frame screenshot dumpers with direct, hardware-accelerated video encoding directly inside the Minecraft engine.

---

## ⚡ Hardware Acceleration & Codecs

Powered by native FFmpeg integration, the Deliver Hub supports direct GPU pipeline encoding across multiple architectures:

* **NVIDIA NVENC:** Ultra-fast H.264 / HEVC (H.265) hardware encoding.
* **Apple Silicon VideoToolbox:** Hardware ProRes (Proxy, 422, 422 HQ) and HEVC on macOS.
* **AMD AMF & Intel QuickSync:** Hardware H.264/HEVC encoding pipelines for AMD and Intel GPUs.
* **Apple ProRes (Native Software/Hardware):** 10-bit color-accurate intermediate codecs ideal for direct import into DaVinci Resolve or Premiere Pro.

---

## 🎛️ Export Settings Overview

| Setting | Options / Recommendation | Description |
| :--- | :--- | :--- |
| **Container** | `.mp4`, `.mov`, `.mkv` | Master delivery wrapper. Use `.mov` for ProRes. |
| **Video Codec** | `ProRes 422`, `H.264 (NVENC)`, `HEVC` | Codec profile used for final frame compression. |
| **Resolution** | 1080p, 1440p, 4K UHD, Custom | Canvas render buffer resolution. |
| **Framerate** | 24, 30, 60, 120 fps | Frame pacing (24 fps recommended for film look). |
| **Motion Blur** | Sub-frame samples (e.g., 8–32 samples) | High-fidelity real temporal motion blur. |

---

## 🚀 How to Export a Sequence

1. Open your project inside the **Catalyst NLE Timeline**.
2. Set your timeline boundaries using `I` (In point) and `O` (Out point).
3. Click the **Deliver Hub** tab (or press the export shortcut).
4. Select your output preset (e.g., *ProRes 422 HQ 4K Master* or *Web H.264 Fast*).
5. Specify your export destination directory and click **Start Render**.