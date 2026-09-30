# Catalyst NLE Timeline Workspace

The **Catalyst NLE Timeline** brings modern Non-Linear Editing (NLE) principles directly into the Minecraft client. It replaces static scene setups with a responsive, multi-track sequencing workflow designed for complex machinima workflows.

---

## 🖥️ Overview & Key Features

* **Multi-Track Stacking:** Stack camera cuts, recorded actor replays, sound effects, ambient beds, and HUD overlays across unlimited visual and audio tracks.
* **Precision Editing Tools:** 
  * **Razor Tool (Cut):** Split replay blocks and camera trajectories frame-accurately.
  * **Ripple Edit:** Automatically shift downstream clips when adjusting scene duration.
  * **Slip & Slide Tools:** Adjust clip in/out boundaries without altering timeline positioning.
* **Markers & Annotations:** Drop colored timeline markers with beat and cue labels to align audio cues with visual action.
* **Real-Time Scrubbing:** Fluid playback preview powered by decoupled client tick-interpolation.

---

## ⌨️ Essential Shortcuts

| Action | Default Shortcut |
| :--- | :--- |
| **Play / Pause Preview** | `Space` |
| **Split Clip at Playhead (Razor)** | `C` or `Ctrl + B` |
| **Ripple Delete Selected** | `Shift + Delete` |
| **Set In Point** | `I` |
| **Set Out Point** | `O` |
| **Add Marker** | `M` |
| **Toggle Snapping** | `N` |

---

## 💡 Workflow Tips

1. **Working with Replay Takes:** Drag replay recordings directly from the Catalyst Hub onto an empty visual track. Replays automatically align with current world time.
2. **Keyframing Camera Paths:** When attaching a camera track to a replay cut, double-click the camera track to reveal curve interpolation handles and focal length keyframes.
3. **Audio Sync:** Audio tracks visually display generated waveform peaks for tight lip-syncing and beat alignment.