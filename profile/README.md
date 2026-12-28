<div align="center">

# SPORE OS

<img src="https://raw.githubusercontent.com/SPORE-linux/.github/main/profile/assets/spore-mark.png" alt="SPORE OS Logo" width="92">

**Lightweight Void Linux distribution with a custom native desktop ecosystem written in Python 3, GTK3 & Cairo.**

[![Download ISO](https://shields.io/badge/Download-Alpha%200.0.3%20ISO-a3e635?style=for-the-badge&logo=linux&logoColor=0f172a)](https://archive.org/details/spore-os-0.0.3-alpha-x-86-64)
[![Base](https://shields.io/badge/Base-Void%20Linux%20(glibc)-478061?style=for-the-badge&logo=voidlinux&logoColor=white)](https://voidlinux.org)
[![RAM](https://shields.io/badge/Idle%20RAM-~550%20MB-38bdf8?style=for-the-badge)](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3)
[![Telegram](https://shields.io/badge/Telegram-@SPOREOSfern-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/SPOREOSfern)
[![Discord](https://shields.io/badge/Discord-@rusl0n773-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3)

</div>


<p align="center">
  <img src="https://raw.githubusercontent.com/SPORE-linux/.github/main/profile/assets/desktop-preview.png" alt="SPORE OS Desktop Preview" width="100%">
</p>

---

### ⬇️ Download & Release Info

> **Release:** `SPORE OS Alpha 0.0.3 (x86_64)` • ~2.3 GB • Legacy BIOS & UEFI  
> **Download ISO:** [Internet Archive Mirror](https://archive.org/details/spore-os-0.0.3-alpha-x-86-64) • **OTA Channel:** [spore-updates](https://github.com/SPORE-linux/spore-updates)  
> **SHA256:** `ce1193a79ebb651e2b45f84a9613ca0a1f7a0bfa80e3ffe3759eadffb8c3ceef`

---

### 🗂️ System Architecture & Directory Map

Click any module below to jump straight into its source directory inside **[SPORE-OS-Alpha-0.0.3](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3)**:

| Directory | Module | Description |
| :--- | :--- | :--- |
| **[`viget/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/viget)** | **SPORE Canopy & Notifyd** | 30px top dock (`spore-bar`), Privacy Dots, XComposite live window thumbnails, Start Menu & notification daemon. |
| **[`spore-theme/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/spore-theme)** | **Adaptive Theme Engine** | 24-segment HSV wallpaper color analyzer, dynamic GTK3 palette generator & `xfwm4` window border builder. |
| **[`icons/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/icons)** | **Dynamic Icon & Cursor Sync** | Real-time SVG folder recoloring & X11 cursor compilation (`rsvg-convert` + `xcursorgen`). |
| **[`lock/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/lock)** | **Spore Lock** | Real-time `GaussianBlur` lock screen with multi-monitor support & async PAM/shadow auth. |
| **[`switcher/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/switcher)** | **MRU Alt+Tab Switcher** | Low-level `python-xlib` window switcher with live cached thumbnails (`spore-alttab`). |
| **[`settings/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/settings)** | **Settings Center** | Modular GTK3 control panel for appearance, wallpapers, panel layout & system options. |
| **[`calendar/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/calendar)** | **SPORE Calendar** | Custom Cairo/GTK3 organizer with Month/Week/Day views, tags & dynamic SVG date icon. |
| **[`display/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/display)** | **Display Configurator** | Multi-monitor layout & resolution manager (`spore-display`) with 12-second safe rollback. |
| **[`widgets/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/widgets)** | **Desktop Widgets** | Lightweight Cairo desktop clock & system widgets synced to the active panel accent color. |
| **[`oobe/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/oobe)** | **OOBE & Installer** | First-boot setup wizard & graphical disk installer with automatic NVIDIA proprietary driver detection. |
| **[`update/`](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/tree/main/update)** | **OTA System Updater** | Over-The-Air update client (`spore-update.py` + GTK3 GUI) syncing patches from [`spore-updates`](https://github.com/SPORE-linux/spore-updates). |

---

### 🌐 Community & Feedback

* **Telegram Channel:** [t.me/SPOREOSfern](https://t.me/SPOREOSfern)
* **Developer Discord:** `@rusl0n773`
* **Bug Reports & Ideas:** [GitHub Issues](https://github.com/SPORE-linux/SPORE-OS-Alpha-0.0.3/issues)
