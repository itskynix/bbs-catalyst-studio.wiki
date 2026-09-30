# Pro Optics & Camera Suite

The **Pro Optics & Camera Suite** in BBS CS (Catalyst Studio) simulates real-world optical behavior, cinema prime lenses, and advanced motion curves to elevate Minecraft machinima to broadcast-quality cinematography.

---

## 📷 Optical & Sensor Controls

* **Focal Length Simulation:** Full focal range from ultra-wide (14mm) for architecture and landscapes to telephoto (135mm) for compressed portraits and cinematic close-ups.
* **Cinematic Depth of Field (DoF):** Physically based aperture (f-stops from f/1.2 to f/22) paired with customizable bokeh shape blades (circular, heptagonal, anamorphic oval).
* **Lens Artifacts & Character:**
  * **Chromatic Aberration:** Micro-fringing along high-contrast object silhouettes.
  * **Barrel & Pincushion Distortion:** Realistic lens bowing on ultra-wide shots.
  * **Anamorphic Streak Flares:** Subtle cinematic lens glare when facing intense light sources.

---

## 🎥 Camera Paths & Interpolation

* **Bezier & Quintic Easing:** Smooth camera translations without jarring robotic starts or stops.
* **Decoupled Target Tracking:** Track actors or coordinates independently from camera position vectors.
* **Dynamic Camera Shake:** Procedural handheld micro-jitter algorithms with adjustable frequency and amplitude for intense action or walk cycles.

---

## 💡 Quick Tips

* **Rack Focus:** Set two keyframes on the `Focus Distance` parameter to smoothly pull focus from a foreground actor to a background subject.
* **Natural Motion Blur:** Works automatically with configured shutter angles (default 180° for cinematic motion pacing) during final rendering.