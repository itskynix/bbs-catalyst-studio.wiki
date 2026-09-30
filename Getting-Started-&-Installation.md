# Getting Started with BBS CS (Catalyst Studio)

Welcome! This guide covers the installation requirements and initial configuration for **BBS CS (Catalyst Studio)** on Minecraft Fabric 1.20.4.

---

## ⚙️ Prerequisites

Ensure your game client meets the following environment specifications:
* **Minecraft:** 1.20.4
* **Mod Loader:** Fabric Loader (0.15.0 or newer recommended)
* **Dependencies:** Fabric API (matching 1.20.4)
* **System Utility:** FFmpeg (Required for audio resampling via Soxr and video exports in the Deliver Hub)

---

## 📥 Installation

1. Download the latest build from the [Modrinth Project Page](https://modrinth.com/mod/bbs-cs) or GitHub Releases.
2. Place the `.jar` file into your `.minecraft/mods` directory.
3. Launch Minecraft with your configured Fabric profile.
4. Verify that BBS CS initializes cleanly during game launch.

---

## 🛠️ Setting up FFmpeg

The **Deliver Pipeline** and **Lossless Soxr Audio** features require an accessible FFmpeg executable installed on your system PATH:

* **Windows:** Download FFmpeg essentials build, extract the archive, and add the `bin` folder path to your System Environment Variables (`PATH`).
* **macOS:** Install using Homebrew (`brew install ffmpeg`).
* **Linux:** Install via your package manager (`sudo apt install ffmpeg`).

After installing, verify functionality inside Minecraft via **Studio Settings > Deliver Pipeline**.