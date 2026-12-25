<div align="center">

# zstart

**A minimal Windows Start Menu replacement written in pure Rust + Win32 GDI**

> Summon with a single `Win` press · single ~398 KB exe · no Explorer injection · no registry writes · instant response

[![Rust](https://img.shields.io/badge/Rust-1.101%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)](https://www.microsoft.com/)
[![Size](https://img.shields.io/badge/exe-%E2%89%88%20398%20KB-blue)](zstart-win-x64.zip)
[![Stack](https://img.shields.io/badge/Stack-Win32%20GDI-blueviolet)](https://learn.microsoft.com/en-us/windows/win32/gdi/windows-gdi)
[![No Electron](https://img.shields.io/badge/No%20Electron%20%7C%20No%20WebView-brightgreen)](zstart.exe)

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

</div>

---

## Why zstart

The built-in Start Menu is a multi-process UWP / XAML component that idles at tens to hundreds of MB and often takes 1–2 s to cold-start; Electron / WebView-based alternatives readily reach hundreds of MB. `zstart` takes another path: **one Win32 window with GDI double buffering, built to make "replacing the Start Menu" as light, fast, and predictable as possible**.

| Metric | zstart | Electron / WebView class | Win10 built-in Start Menu |
|---|---|---|---|
| Single exe size | **≈ 398 KB** (embedded multi-size logo) | Tens ~ hundreds of MB | System component |
| Private memory | **≈ 2.3 MB** | Hundreds of MB | Multi-process, up to tens ~ hundreds of MB |
| Idle CPU | **≈ 0** (no timers when hidden) | Always-on background | Continuous background indexing |
| Window ready | **≈ 0.33 s** | Seconds | Cold start often 1–2 s |
| Render stack | Win32 GDI + GDI+ (logo only) | Chromium / WebView2 | UWP / XAML (multi-process) |
| Injects Explorer / writes registry | **No / No** | Varies | — |

> zstart is a single-window lightweight implementation with fewer features than the full system menu; "lightest" compares size / memory under the same "take over the Start Menu" capability.

---

## Flowcharts: where the advantages come from

### 1. Single-press Win takeover — no native menu, no locked keyboard

A `WH_KEYBOARD_LL` hook swallows both down and up of a solitary Win press so the system (Explorer) never sees it. Only when a chord is detected does it re-inject Win with a `0x110` tag, preventing re-entry and "stuck modifier" states.

```mermaid
flowchart TD
    K["Physical Win key down"] --> H["WH_KEYBOARD_LL low-level hook"]
    H --> M{"dwExtraInfo == 0x110 ?"}
    M -->|Yes · injected| P["Pass through · no re-entry"]
    M -->|No · real key| S{"Solitary Win press ?"}
    S -->|Yes| E["Swallow down / up · return 1"]
    E --> T["Explorer never sees it · no native menu"]
    T --> W["PostMessage to summon zstart"]
    W --> F["AttachThreadInput to grab focus"]
    F --> U["Live search · instant response"]
    S -->|No · Win held + another key| C["Re-inject tagged Win down"]
    C --> N["Win+E / L / R chords work normally"]
    N --> R["Re-inject tagged Win up on release"]
    R --> OK["No stuck modifiers · keyboard never locks"]
```

### 2. Architecture comparison — why it is so light

```mermaid
flowchart LR
    subgraph Z["zstart · single process · ~398 KB"]
        direction TB
        Z1["Win32 GDI double buffer"] --> Z2["Single Win window"]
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
    Z --> ADV["No Explorer injection · no registry · zero idle timers"]
```

### 3. Animation & rendering — crisp text, smooth motion

All springs are stepped once per `State::tick(dt)`. Show and close are the same overdamped spring played in reverse, fully opaque with no alpha fade, so text never blurs or ghosts.

```mermaid
flowchart LR
    A["ANIM_TIMER 16 ms"] --> B["State::tick(dt) · single step point"]
    B --> C["win_sp spring 0 ↔ 1"]
    C --> D["dy = round((1 - v) × SLIDE) × dpi/96"]
    D --> E["SetWindowPos whole-window slide"]
    B --> F["color_sp / style_sp / panel_sp"]
    F --> G["paint reads display color · double-buffered BitBlt"]
    G --> H["Fully opaque · text always sharp"]
```

---

## Controls & features

- **Press `Win`**: summon / hide; chords such as `Win+E` / `Win+L` / `Win+R` keep working
- **Live search**: type to filter apps (parses Start Menu `.lnk` / `.exe`, Unicode including CJK), matched substrings highlighted in the accent color
- **Keyboard**: `↑` `↓` navigate, `Enter` launch, `Esc` or click outside to close
- **Mouse**: single-click select, double-click launch; double-click tray icon to summon, right-click tray → "Exit zstart"
- **Recent apps**: empty query shows the 5 most recently launched apps above all apps; each app shows its real icon
- **Instant save**: all settings are written automatically to `%APPDATA%\zstart`

### Settings panel

| Group | Options |
|---|---|
| Appearance style | **Normal** (rounded window + Microsoft YaHei UI antialiased) / **Pixel** (square window + SimSun bitmap, no antialiasing) |
| Theme | Follow system / Light / Dark |
| Accent color | Green, Blue, Purple, Orange, Pink, Cyan (6 accents) |
| Language | Follow system / 简体 / 繁體 / English / 日本語 |

> Font sizes of both styles are calibrated via `TEXTMETRIC` with vertical baseline compensation, so switching styles keeps size and position consistent.

---

## Download & run

1. Download [`zstart-win-x64.zip`](zstart-win-x64.zip) (or just [`zstart.exe`](zstart.exe)), unzip, and **double-click to run** — no installer.
2. It stays in the tray; press `Win` to summon.
3. No auto-start on first run; add it to your startup items if desired.

**Uninstall**: right-click tray → "Exit zstart" or end the process, delete the exe and `%APPDATA%\zstart`. No registry writes, no Explorer injection.

**Data files**: `%APPDATA%\zstart\settings.txt` (preferences), `%APPDATA%\zstart\recent.txt` (recent apps, max 20).

**Tested on**: Windows 10 Home 22H2 x64 (Build 19045); Win32 API is also compatible with Windows 11.

---

<div align="center">

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

Full source and development history: [Gitee development repo](https://gitee.com/KlowM/zstart.git)

</div>
