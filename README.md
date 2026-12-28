<div align="center">

# ⚡ AutoClicker

**Lightweight native Windows autoclicker, macro recorder & automation utility built with C++, DirectX 11, and Dear ImGui.**

[![English](https://img.shields.io/badge/Lang-English-00BCD4?style=for-the-badge)](README.md)
[![Русский](https://img.shields.io/badge/Язык-Русский-2D2D2D?style=for-the-badge)](README.ru.md)

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(x64)-00BCD4?style=flat-square)
![Version](https://img.shields.io/badge/Version-3.9.9%20(C%2B%2B%20DX11)-69F0AE?style=flat-square)
![Engine](https://img.shields.io/badge/Engine-Native%20Win32%20%2F%20DX11-blue?style=flat-square)
![CPU](https://img.shields.io/badge/Idle%20in%20Tray-0%25%20CPU-69F0AE?style=flat-square)

[Download Latest Release](../../releases/latest) • [Features & Guide](#-detailed-feature-guide) • [Custom Themes](#-custom-xaml-themes) • [FAQ](#-faq--troubleshooting)

</div>

<!-- Paste main preview screenshot/GIF here (Ctrl+V) -->

---

## 🚀 Why AutoClicker?

AutoClicker is designed equally for **everyday routine automation** and **gaming workflows** without the bloat of .NET, Electron, or Java runtimes:

- **Native C++ & DirectX 11:** Instant startup, smooth 60 FPS animations, and hardware-accelerated UI (with automatic WARP fallback if no DX11 GPU is available).
- **Zero-CPU Sleep in Tray:** When minimized to the system tray, the main UI loop suspends completely (`GetMessageW`), consuming virtually `0%` CPU while background hooks and overlays remain responsive.
- **High-Precision Timing:** Uses `NtDelayExecution` and `timeBeginPeriod(1)` for accurate sub-millisecond-grade intervals from `1 ms` up to custom values.
- **Per-Monitor DPI v2:** Crisp fonts and vector UI scaling across mixed-DPI and 4K displays.
- **Zero External Dependencies:** Single portable executable — no installers, no runtimes, and built-in offline QR generation for phone control.

---

## 📥 Download & Installation

1. Open the [**Releases**](../../releases/latest) page and download the latest release archive.
2. Extract the archive into any convenient folder (keep the `Themes` folder next to `AutoClicker.exe` to use the bundled themes).
3. Run `AutoClicker.exe`.
4. On first launch:
   - Review and accept the **License Agreement** (available in RU / EN).
   - Choose your preferred **Window Mode** (*Compact* or *Standard* — can be changed anytime in **Customize**).

> **Tip:** Settings, profiles, and saved macros are stored in `HKEY_CURRENT_USER\Software\NeonClicker`. You can wipe all stored data in one click using **Clean Registry** in the *Advanced* tab.

---

## 🖼️ Window Modes & Screenshots

AutoClicker includes two full layouts so you can keep it tiny next to your work or expand it into a full control panel:

| Mode | Description |
| :--- | :--- |
| **Compact** | Narrow auto-fitting window (`420 px` base width) with collapsible animated settings tabs. |
| **Standard** | Wide resizable window (`760×480` default) with a sidebar navigation menu and maximize/restore support. |

### Compact Mode
<!-- Paste Compact Mode screenshot here (Ctrl+V) -->

### Standard Mode
<!-- Paste Standard Mode screenshot here (Ctrl+V) -->

### Tray Menu, Quick Profile Picker & Mini-Widget
<!-- Paste Tray / Mini-Widget screenshot here (Ctrl+V) -->

---

## 📖 Detailed Feature Guide

### 1. Main Control Panel
- **Live Status Card:** Displays current state (`ACTIVE`, `STOPPED`, `RECORDING MACRO...`), real-time speed (`ms` & `CPS`), recorded event count, and a live progress bar when **Timer** or **Click Limit** is enabled.
- **Trigger Hotkey:** Default is `F6`. Click the hotkey button, press any key to bind, and click `OK` to save. Press `Esc` to cancel capture.
- **Speed Control:** Drag the slider (`1–1000 ms`) or enable **Exact speed input** to type any millisecond value manually.
- **Self-Click Protection:** In standard mouse/scroll modes, AutoClicker automatically skips clicking if the cursor is hovering over its own window.

---

### 2. Customize Tab
| Option | Description |
| :--- | :--- |
| **Window Mode** | Switch instantly between **Compact** and **Standard** layouts. |
| **Theme** | Choose `Default` or any `.xaml` theme placed in the `Themes/` folder. |
| **Opacity** | Adjust window transparency from `20%` to `100%`. |
| **Window Size (Scale)** | Scale the entire UI from `0.8x` to `1.5x` with quick presets (`0.85x`, `1.0x`, `1.25x`, `1.5x`). |
| **Rounded** | Toggle native Windows 11 DWM rounded window corners. |
| **Save position** | Remember the last window position on the monitor between launches. |
| **Minimize to tray** | Hides the window to the system tray with a live color-coded status badge icon, dynamic tooltip, custom layered context menu, and a centered **Quick Profile Picker**. |
| **Mini-widget when minimized** | Shows a compact floating status & active profile card in the bottom-right corner while minimized to tray. |
| **Language** | Instant switching between **English**, **Русский**, **Français**, **Українська**, and **中文** (auto-detected on first launch). |

---

### 3. Advanced Tab

#### Input & Output Modes
- **Always on top:** Keep the AutoClicker window above all other windows.
- **Scroll Mode:** Automatically scrolls the mouse wheel **Up** or **Down** instead of clicking.
- **Exact speed input:** Replaces the speed slider with a numeric input field for exact millisecond values.
- **Use mouse (Trigger):** Activate clicking with a mouse button (`LMB`, `RMB`, `MMB`, `Mouse4`, `Mouse5`).
  > **How it works:** Double-click the chosen mouse button to **Start**, single-click to **Stop**.
- **Press key (Keyboard Output):** Press any keyboard key instead of the left mouse button (uses a natural randomized `15–30 ms` hold duration).

#### Background Window Binding
- **Bind to Window:** Click **Pick (3 sec)** and hover your mouse over the target window. After 3 seconds, AutoClicker locks onto that window handle (`HWND`) and local coordinates.
- Works for left clicks, keyboard presses, and macros (macros recorded while bound automatically store client-relative coordinates and route events to child controls).

#### Limiters, Humanization & Anti-AFK
- **Timer mode:** Automatically stops clicking after a set number of seconds.
- **Click limit:** Automatically stops after reaching the specified number of clicks.
- **Random Delay:** Adds a random `± ms` spread around your base speed to avoid robotic intervals.
- **Anti-AFK Mode:** Every `N` minutes, performs either a subtle random cursor nudge (`±5 px`) or a brief random key tap (`W`, `A`, `S`, `D`, or `Space`).

#### Macro Recorder & Editor
- Enable **Record Macros** and set your recording key (default `F7`).
- Press the record hotkey to record mouse movements and `LMB` / `RMB` presses & releases (up to `10,000` events, with `<15 ms` move throttling to keep macros clean).
- Start clicking (`F6`) to play the recorded macro in a loop.
- Open **Macro Editor** to:
  - Save, load, and delete named macros.
  - Inspect every event (`Move`, `LDown`, `LUp`, `RDown`, `RUp`).
  - Edit the delay (`ms`) of any step, delete individual steps, or clear the macro.

#### Screen Crosshair Overlay
- Click-through, anti-aliased crosshair rendered in the center of your primary monitor with a subtle dark outline for visibility on bright backgrounds.
- Customizable **Shape** (`Dot`, `Cross`, `Circle`), **Color** (`Red`, `Green`, `Cyan`, `White`, `Magenta`), and **Size** (`2–50 px`).

#### Web Companion (Phone Remote Control)
- Starts a lightweight local HTTP server on port `5050` in your local Wi-Fi network.
- Displays an **offline-generated QR code** directly inside the app — scan it with your phone camera (or click the URL to copy it).
- Control **Start / Stop** and switch **Profiles** directly from your mobile browser.

<!-- Paste Web Companion screenshot here (Ctrl+V) -->

#### Clean Registry
- Deletes the entire `HKCU\Software\NeonClicker` key (all settings, profiles, and macros) and exits cleanly.

---

### 4. Profiles Tab
- **Create / Save / Delete:** Maintain separate setups for different apps or games.
- **Process Bind (`.exe`):** Automatically switches to the matching profile whenever a bound `.exe` window becomes active. Type the process name manually or pick it from the live running processes dropdown.
- **Profile Hotkey:** Bind a dedicated keyboard shortcut to switch to a profile instantly (press `Backspace` or `Delete` while capturing to clear).
- **Import / Export (`.acp`):** Save any profile to a `.acp` (JSON) file to back it up or share it.

---

## 🎨 Custom `.xaml` Themes

Place `.xaml` files into the `Themes` folder next to `AutoClicker.exe` and select them in **Customize → Theme**.

### Included Themes
Alongside the built-in **Default** dark cyan theme, the release includes **3 ready-to-use themes**:

| Theme | Style & Palette | Background |
| :--- | :--- | :--- |
| **Matrix / Hacker** | Deep green-black (`#030A05`) with neon matrix green (`#00FF41` / `#39FF14`) accents and semi-transparent panels | Tiled SVG vector data streams, digital blocks, glitch lines & dot matrix (`DrawingBrush`) |
| **Cyberpunk** | Deep midnight (`#080811`) with cyber yellow (`#F3E600`), neon cyan (`#00F0FF`) & crimson (`#FF003C`) | Tiled SVG vector tech grid, cyan crosshairs, yellow diagonals & red markers (`DrawingBrush`) |
| **Neon Pink / Synthwave** | Deep twilight indigo (`#0D0D1A`) with hot neon pink (`#FF2A6D`) & electric cyan (`#05D9E8`) | Clean solid dark-neon surface (`SolidColorBrush`) |

<!-- Paste Themes showcase screenshot here (Ctrl+V) -->

<details>
<summary><b>🛠️ How to create your own .xaml theme (Template)</b></summary>

Create a new file `Themes/MyTheme.xaml` using the template below. You can use a flat `SolidColorBrush` for `WindowBg`, or a tiled vector `DrawingBrush` with `RectangleGeometry` and SVG `PathGeometry` (`M`, `L`, `H`, `V`, `Z`).

```xml
<ResourceDictionary xmlns="[http://schemas.microsoft.com/winfx/2006/xaml/presentation](http://schemas.microsoft.com/winfx/2006/xaml/presentation)" xmlns:x="[http://schemas.microsoft.com/winfx/2006/xaml](http://schemas.microsoft.com/winfx/2006/xaml)">

    <!-- Optional: replace WindowBg SolidColorBrush with a DrawingBrush for a tiled vector pattern -->
    <SolidColorBrush Color="#141414" x:Key="WindowBg"/>
    <SolidColorBrush Color="#1A1A1A" x:Key="TitleBarBg"/>
    <SolidColorBrush Color="#1E1E1E" x:Key="PanelBg"/>
    <SolidColorBrush Color="#2D2D2D" x:Key="InputBg"/>
    <SolidColorBrush Color="#333333" x:Key="ControlBg"/>
    <SolidColorBrush Color="#444444" x:Key="SwitchOffBg"/>

    <SolidColorBrush Color="#00BCD4" x:Key="AccentColor"/>
    <SolidColorBrush Color="#69F0AE" x:Key="SuccessColor"/>
    <SolidColorBrush Color="#FF5252" x:Key="DangerColor"/>
    <SolidColorBrush Color="#442222" x:Key="DangerDarkBg"/>

    <SolidColorBrush Color="#FFFFFF" x:Key="PrimaryText"/>
    <SolidColorBrush Color="#AAAAAA" x:Key="SecondaryText"/>
    <SolidColorBrush Color="#777777" x:Key="MutedText"/>
    <SolidColorBrush Color="#F2141414" x:Key="PopupBg"/>

</ResourceDictionary>
```

</details>

---

## ⌨️ Default Shortcuts

| Action | Shortcut |
| :--- | :--- |
| Start / Stop Clicking | `F6` |
| Start Macro Recording | `F7` |
| Cancel Hotkey Capture | `Esc` |
| Clear Profile Hotkey (while capturing) | `Backspace` / `Delete` |

---

## ❓ FAQ & Troubleshooting

<details>
<summary><b>Windows SmartScreen or my antivirus flagged AutoClicker.exe — is it safe?</b></summary>

Yes, this is a common false positive for unsigned native C++ automation tools. AutoClicker uses low-level global keyboard/mouse hooks (`WH_KEYBOARD_LL`, `WH_MOUSE_LL`) to detect hotkeys and record macros, `SendInput` / `PostMessage` to send clicks, and standard anti-tamper protections. Because the executable is not signed with a paid commercial code-signing certificate, Windows SmartScreen or heuristic scanners may show a warning.

</details>

<details>
<summary><b>Clicks or hotkeys do not work inside a specific game or app</b></summary>

If the target application runs with **Administrator privileges**, Windows blocks input and hooks from non-elevated apps (UIPI). Right-click `AutoClicker.exe` and choose **Run as administrator**.

</details>

<details>
<summary><b>Web Companion won't open on my phone</b></summary>

1. Make sure your PC and smartphone are connected to the **same Wi-Fi / local network**.
2. Allow `AutoClicker.exe` (TCP port `5050`) through **Windows Defender Firewall** on Private networks.

</details>

<details>
<summary><b>How do I completely uninstall AutoClicker?</b></summary>

Open **Settings → Advanced → Clean Registry** to remove all settings, profiles, and macros from the Windows Registry, then simply delete the folder with `AutoClicker.exe`.

</details>

---

## 📋 Changelog

<!-- Add version history here -->

---

## 🗺️ Roadmap

<!-- Add planned features here -->

---

## 🔗 Links & Support

- **GitHub (More Projects):** [ZerioCommand](https://github.com/ZerioCommand?tab=repositories)
- **Support Development:** [YooMoney](https://yoomoney.ru/fundraise/1HDE991OFG2.260427)
<!--
- **Website:** [Title](https://example.com)
- **Telegram:** [@username](https://t.me/username)
- **Discord:** [Server Invite](https://discord.gg/invite)
- **Email:** [email@example.com](mailto:email@example.com)
-->

---

## 📄 License

**© 2026 Zerio. All rights reserved.**

AutoClicker is distributed under a **limited, personal, non-commercial, revocable license** (v1.0, 2026):
- **Permitted:** Downloading and using the Software strictly for personal, non-commercial purposes.
- **Prohibited without prior written permission from the author (Zerio):** Redistributing copies in any form, modifying, decompiling, disassembling, or using the Software in commercial projects.
- **Warranty:** Provided **"AS-IS"** without warranties of any kind. Governed by the laws of the Russian Federation. The full license text is presented on first launch.
