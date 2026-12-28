<div align="center">

<img src="https://githubusercontent.com" alt="SPORE OS" width="100%" />

# SPORE OS

**Lightweight Void Linux distribution with a custom native desktop ecosystem written in Python 3, GTK3 & Cairo.**

[![Version](https://shields.io)](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3)
[![Base](https://shields.io)](https://voidlinux.org)
[![RAM](https://shields.io)](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3)
[![Telegram](https://shields.io)](https://t.me/SPOREOSfern)
[![Discord](https://shields.io)](https://github.com/SPORE-linux)

</div>

---

### ✨ What is SPORE OS?

**SPORE OS** is an independent Linux distribution developed by **Fern Organisation** on top of **Void Linux (`x86_64`, `glibc`, `runit`)**.  
Instead of heavy desktop environments, SPORE OS pairs a stripped-down **X11 + XFCE** core with a cohesive, custom-built desktop layer written from scratch in **Python 3, GTK3, and Cairo**.

* **Ultra-lightweight:** ~550 MB RAM at idle with preconfigured `zramen` (3 GB `zstd`) and `earlyoom`.
* **Real-Time Adaptive Aesthetics:** Wallpaper-driven 24-segment HSV color extraction that dynamically recolors GTK3 themes, SVG icons, window borders, and X11 cursors.
* **Over-The-Air (OTA) Updates:** Built-in GUI & CLI updater delivering patches, new wallpapers, icons, and UI improvements directly to installed systems.

---

### 📦 Repositories

| Repository | Description |
| :--- | :--- |
| **[SPORE-OS-Alpha-0.0.3](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3)** | Base release source code, OOBE installer, desktop components (`spore-bar`, `spore-theme`, `spore-lock`, `spore-alttab`, `spore-settings`) & build scripts. |
| **[spore-updates](https://github.com/SPORE-linux/spore-updates)** | Official Over-The-Air (OTA) update channel (`0.0.3.x` patches, assets, and system improvements). |

---

### 🧩 Core Ecosystem

* **SPORE Canopy (`spore-bar`)** — 30px top dock with Privacy Dots (mic/camera indicators), XComposite live window thumbnails, Start Menu with built-in calculator, and PipeWire / Wi-Fi / Bluetooth popovers.
* **Adaptive Theme Engine (`spore-theme`)** — Instant palette generation from any wallpaper with live SVG icon and X11 cursor compilation.
* **Spore Lock & Alt+Tab (`spore-lock`, `spore-alttab`)** — Real-time GaussianBlur lock screen and MRU window switcher with live thumbnails.
* **Built-in Apps & OOBE** — Graphical OOBE installer (with automatic NVIDIA proprietary driver setup), Settings Center, Calendar, Desktop Widgets, and OTA Updater.

---

### 🌐 Community & Contact

* **Telegram Channel:** [t.me/SPOREOSfern](https://t.me/SPOREOSfern)
* **Developer Discord:** `@rusl0n773`
* **Bug Reports & Feedback:** Open an issue in [SPORE-OS-Alpha-0.0.3](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3)
