# Release Notes — BBS CS (Catalyst Studio) vC1.3

**Release Tag:** `C1.3`  
**Minecraft Version:** `Fabric 1.20.4`  
**Status:** Feature Release  

Welcome to the **C1.3** update of **BBS CS (Catalyst Studio)** — drivable vehicles, lattice deformation, a portal engine and a guided first-time setup.

---

## 🌟 Major Highlights

### 🚗 Vehicle Mechanics & IK Simulation
* **Four-Point Suspension:** Every wheel follows the road on its own and the body leans into turns and braking.
* **Gravity on Parked Vehicles:** Remove the ground and the vehicle falls, settling onto slopes.
* **Rideable Vehicles:** Get in, drive and get out. Doors open and every drive is recorded.
* **Seat Planes & Multi-Seat Editing:** Each seat has its own plane, driver hand-over and exit point, and each passenger keeps their own recording.
* **Driving HUD:** Speed and driving information from the driver's seat.

### 🧊 Lattice & Mesh VFX
* **FFD Deformation:** Bend and crush models with control points and animate them with keyframes.
* **GPU Baking:** Still deformations are computed once, with no per-frame cost.
* **Sphere Bulge & Centre Gizmo:** Inflate or pinch with its own track, or move the whole lattice with one handle.
* **World Wobble & Crash Debris:** Warp the world, swap meshes and scatter vehicle debris.

### 🎥 Cinematic Infrastructure
* **Portal Engine:** Live projection, teleporting, seamless passage and a mirror mode.
* **Eye Tracking:** Autonomous gaze, micro-saccades and an actor follow engine.
* **3D Audio Form:** Doppler, muffling, waveforms and markers.
* **Compound FX & Height Fog:** Nest effects inside containers and add volumetric fog.
* **Projection Decal Form:** Project images onto surfaces in the scene.
* **Camera Shake & Motion:** A shake track, rotational motion blur and FOV punch.
* **Anchor & Pose Library:** Axis lock, prop transfer, thirty-four ready poses and jitter.
* **3D Text & Typography FX:** Glow, dissolve, shatter and new fonts.
* **Dynamic Lighting:** Integrated dynamic lights, with entity and particle support under shader packs.

### 🧭 User Experience & Setup
* **Setup Wizard:** Language, look, layout and keys on first launch.
* **Virtual Keyboard:** Assign keys on a drawn keyboard with blinking conflict warnings.
* **Personalization:** Palettes, color picker, interface scale, blur, shadows and glow.
* **FFmpeg Check:** Detects the installation and falls back to built-in frame capture.
* **Window & Layout Menu:** Seven ready layouts plus your own saved presets.

---

## ⚖️ Credits & Acknowledgments
* **Original Blockbuster Mod (BBS):** [McHorse](https://modrinth.com/mod/bbs-mod)
* **BBS FS Port & Codebase:** [Wemppy](https://modrinth.com/mod/bbs-fs)
* **Dynamic Lighting:** Based on irlight by **qualett** (MIT License)
* **BBS CS (Catalyst Studio):** Developed by **Kynix** & **iamnullman**
