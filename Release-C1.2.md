# Release Notes — BBS CS (Catalyst Studio) vC1.2

**Release Tag:** `C1.2`  
**Minecraft Version:** `Fabric 1.20.4`  
**Status:** Feature Release  

Welcome to the **C1.2** update of **BBS CS (Catalyst Studio)** — new animation workspaces, full-body inverse kinematics and a much richer post-processing timeline.

---

## 🌟 Major Highlights

### 🎞️ New Workspaces
* **mMotion Studio:** A dedicated animation workspace with its own project hub, scene hierarchy, 3D viewport (lit, unlit and wireframe views), transform panel and animation timeline, with undo, redo and autosave.
* **Morphing Studio:** A searchable form library with a live 3D podium, favorites and recently used forms.
* **Central Hub:** A single starting panel with global tabs for moving between studios.

### 🦴 Full-Body Inverse Kinematics
* Whole-body solving that moves the root only when limb rotations are not enough, with stable behavior for opposing goals.
* **FK-Follow Layering:** IK targets act as offsets on top of the existing animation.
* **Foot Grounding:** Feet follow block surfaces with smooth steps, landing ramps and pelvis drop.
* Ready-made full-body presets for the player models.

### 🎬 Timeline, Camera & Post-Processing
* **Post-Process Overlay Clips:** Color Grade (Lift / Gamma / Gain), Cinematic Effects, Vignette, Letterbox, film Grain and an Eye mask.
* **Clip Creation Menu:** Five category tabs, live search and back navigation.
* **Anchor Controls:** The 3D gizmo follows the actor anchor offset, with XYZ trackpads in keyframe panels and cubic Bézier interpolation.
* **Radial Replay Selector:** Pick replays from a radial menu and record multiple takes with punch-in.

### ⚡ Catalyst Export & Playback
* Two-stage recording with fast, lossless audio muxing, matching Film Studio output.
* Fixed an encoder parameter crash on hardware-accelerated export.
* Fixed playback resolution downscaling and video preview deadlocks.
* An audible notification when a render completes.

---

## ⚖️ Credits & Acknowledgments
* **Original Blockbuster Mod (BBS):** [McHorse](https://modrinth.com/mod/bbs-mod)
* **BBS FS Port & Codebase:** [Wemppy](https://modrinth.com/mod/bbs-fs)
* **BBS CS (Catalyst Studio):** Developed by **Kynix** & **iamnullman**
