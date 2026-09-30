# Replay LOD & Performance Architecture

Machinima scenes often feature dozens of animated actors, dense particle bursts, and massive architectural sets. **BBS CS (Catalyst Studio)** introduces an isolated rendering pipeline with dynamic Level of Detail (LOD) systems to maintain fluid framerates during playback and rendering.

---

## ⚡ Key Optimizations

* **Distance-Based Replay LOD:**
  * Background actors outside the active camera focus drop secondary bone calculations and non-essential model layers.
  * Preserves GPU and CPU overhead during large battle scenes or crowded city environments.
* **Frustum & Occlusion Culling:**
  * Replay models and animation rigs that fall outside the current camera FOV are immediately culled before reaching the vertex pipeline.
* **Decoupled Render Passes:**
  * Visual effects, depth buffers, and motion vector passes render in dedicated memory buffers, avoiding duplicate world geometry evaluation.
* **Memory Management:**
  * Cached replay frame data automatically unloads inactive scene chunks from RAM during prolonged editing sessions.

---

## 🛠️ Performance Tuning Tips

1. **Adjust LOD Distance:** In **Studio Settings > Performance**, tune the *Actor Detail Distance* threshold to balance visual accuracy against timeline playback FPS.
2. **Preview Playback Resolution:** Lower the timeline canvas preview scaling to 50% while editing complex multi-actor sequences; full 100% resolution will still be used during final render exports.