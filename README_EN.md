<div align="center">

# 🦊 zstart

A tiny Windows Start Menu replacement written in Rust + Win32 GDI

> Tap `Win` and it's there · one exe under 400 KB · doesn't touch the system · opens instantly

[![Rust](https://img.shields.io/badge/Rust-1.101%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)](https://www.microsoft.com/)
[![Size](https://img.shields.io/badge/exe-%E2%89%88%20398%20KB-blue)](zstart-win-x64.zip)
[![Stack](https://img.shields.io/badge/Stack-Win32%20GDI-blueviolet)](https://learn.microsoft.com/en-us/windows/win32/gdi/windows-gdi)

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

</div>

---

## Yet another Start Menu, why? 😅

Windows 10's built-in Start Menu gets heavy after a while: a pile of background processes, a second or two to cold-start, and it's always indexing. Electron / WebView replacements are worse — hundreds of MB before you do anything.

I just wanted something that **pops up the instant I tap `Win`, launches apps as I type, and stays out of the way of RAM and the registry**. Hence zstart — one Win32 window with GDI double buffering. That's the whole thing.

Measured on Win10 Home 22H2 x64 (Build 19045):

| | zstart | Electron / WebView class | Win10 built-in |
|---|---|---|---|
| exe size | **≈ 398 KB** (logo included) | tens ~ hundreds of MB | system component |
| Memory | **≈ 2.3 MB** | hundreds of MB | several processes, tens ~ hundreds of MB |
| Idle CPU | **≈ 0** (no timers once hidden) | background always on | constant indexing |
| Time to open | **≈ 0.33 s** | seconds | often 1–2 s cold |
| Drawing | Win32 GDI + GDI+ (logo only) | Chromium / WebView2 | UWP / XAML |
| Registry / Explorer injection | **neither** | depends | — |

> To be fair: it does less than the built-in menu, on purpose. It's a small, fast window. The "light" comparison above is between things that equally take over the Start Menu.

---

## Three diagrams, to see how it ticks 📊

### 1️⃣ What happens when you press `Win` (no accidental native menu, no stuck keyboard)

Both down and up of a solitary `Win` press are swallowed by a `WH_KEYBOARD_LL` hook, so the system never sees it and the native menu can't pop up. Only when you chord (`Win+E`, etc.) does it re-inject `Win` tagged with `0x110` — the tag stops the hook from triggering itself.

```mermaid
flowchart TD
    K["Physical Win key down"] --> H["WH_KEYBOARD_LL low-level hook"]
    H --> M{"dwExtraInfo == 0x110 ?"}
    M -->|Yes · our own injection| P["Pass through · no re-entry"]
    M -->|No · real key| S{"Only Win pressed ?"}
    S -->|Yes| E["Swallow down / up · return 1"]
    E --> T["Explorer never sees it · no native menu"]
    T --> W["PostMessage to summon zstart"]
    W --> F["AttachThreadInput to grab focus"]
    F --> U("Live search · instant ⚡")
    S -->|No · Win held + another key| C["Re-inject tagged Win down"]
    C --> N("Win+E / L / R still work ⌨️")
    N --> R["Re-inject tagged Win up on release"]
    R --> OK("No stuck modifiers · keyboard never locks ✅")
```

### 2️⃣ Why it's so small (vs. the other approaches)

```mermaid
flowchart LR
    subgraph Z["zstart · one process · ~398 KB 🪶"]
        direction TB
        Z1["Win32 GDI double buffer"] --> Z2["One Win window"]
        Z3["GDI+ · logo only"] --> Z2
        Z4["WH_KEYBOARD_LL"] --> Z2
    end
    subgraph O["Built-in Start Menu · multi-process"]
        direction TB
        O1["StartMenuExperienceHost"] --> O2["UWP / XAML"]
        O3["Search indexer"] --> O2
        O2 --> O4["Tens ~ hundreds of MB resident"]
    end
    subgraph E["Electron / WebView class"]
        direction TB
        E1["Chromium renderer"] --> E2["Hundreds of MB · seconds to start"]
    end
    Z --> ADV("No Explorer injection · no registry · no idle timers 🚫")
```

### 3️⃣ Why the text stays crisp and motion stays smooth

Every spring is stepped once in `State::tick(dt)`. Show and close are the same spring played forward and backward, fully opaque — no alpha fade — so text never blurs or ghosts.

```mermaid
flowchart LR
    A["ANIM_TIMER 16 ms"] --> B["State::tick(dt) · single step point"]
    B --> C["win_sp spring 0 ↔ 1"]
    C --> D["dy = round((1 - v) × SLIDE) × dpi/96"]
    D --> E["SetWindowPos whole-window slide"]
    B --> F["color_sp / style_sp / panel_sp"]
    F --> G["paint reads display color · double-buffered BitBlt"]
    G --> H("Fully opaque · always sharp ✨")
```

---

## How to use it ⌨️

- **`Win`**: summon / hide; `Win+E` / `Win+L` / `Win+R` and friends keep working
- **🔍 Search**: type to filter as you go (reads Start Menu `.lnk` / `.exe`, Unicode including CJK), matches highlighted in the accent color
- **Keyboard**: `↑` `↓` move, `Enter` launch, `Esc` or click outside to close
- **🖱️ Mouse**: single-click select, double-click launch; double-click tray icon to summon, right-click → "Exit zstart"
- **🕘 Recent**: with an empty query the 5 most recently launched apps sit on top, all apps below, each with its real icon
- Settings auto-save to `%APPDATA%\zstart` and apply immediately

### What you can tweak 🎨

| Group | Options |
|---|---|
| Appearance style | **Normal** (rounded + Microsoft YaHei UI, antialiased) / **Pixel** (square + SimSun bitmap, no antialiasing) |
| Theme | Follow system / Light / Dark |
| Accent color | Green, Blue, Purple, Orange, Pink, Cyan (6) |
| Language | Follow system / 简体 / 繁體 / English / 日本語 |

> Both styles' font sizes are calibrated with `TEXTMETRIC`, so switching doesn't make text jump.

---

## Download & run 📦

1. Grab [`zstart-win-x64.zip`](zstart-win-x64.zip) (or just [`zstart.exe`](zstart.exe)), unzip, **double-click to run** — no installer.
2. It hides in the tray; press `Win` to bring it up.
3. No auto-start by default — add it to startup yourself if you want.

**Uninstall** 🗑️: right-click tray → "Exit zstart" or end the process, delete the exe and `%APPDATA%\zstart`. No registry writes, no Explorer injection.

**Data files**: `%APPDATA%\zstart\settings.txt` (preferences), `%APPDATA%\zstart\recent.txt` (recent apps, max 20).

**Tested on**: Win10 Home 22H2 x64 (Build 19045); plain Win32 API, works on Win11 too.

---

<div align="center">

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

</div>
