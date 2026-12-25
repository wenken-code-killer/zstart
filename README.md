<div align="center">

# 🦊 zstart

一个用 Rust + Win32 GDI 写的 Windows 开始菜单小工具

> 按一下 `Win` 就出来 · 一个 exe 不到 400 KB · 不往系统里塞东西 · 秒开

[![Rust](https://img.shields.io/badge/Rust-1.101%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)](https://www.microsoft.com/)
[![Size](https://img.shields.io/badge/exe-%E2%89%88%20398%20KB-blue)](zstart-win-x64.zip)
[![Stack](https://img.shields.io/badge/Stack-Win32%20GDI-blueviolet)](https://learn.microsoft.com/en-us/windows/win32/gdi/windows-gdi)

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

</div>

---

## 为啥又造了个轮子 😅

Win10 自带的开始菜单，用久了是真的重：后台一堆进程，冷启动要等一两秒，还老在索引。Electron / WebView 那类替代方案更夸张，动不动几百 MB。

我就想要个东西：**按 `Win` 立刻弹出来，打两个字就开软件，别占内存、别改系统**。所以有了 zstart——一个 Win32 窗口 + GDI 双缓冲，没别的了。

实测（Win10 Home 22H2 x64，Build 19045）：

| | zstart | Electron / WebView 类 | Win10 原生菜单 |
|---|---|---|---|
| exe 大小 | **≈ 398 KB**（logo 都塞进去了） | 几十~上百 MB | 系统自带 |
| 内存 | **≈ 2.3 MB** | 几百 MB | 多个进程加起来几十~上百 MB |
| 空闲 CPU | **≈ 0**（藏起来就没定时器了） | 后台常驻 | 一直索引 |
| 弹出来要多久 | **≈ 0.33 s** | 秒级 | 冷启动常 1~2 s |
| 画图用的啥 | Win32 GDI + GDI+（只画 logo） | Chromium / WebView2 | UWP / XAML |
| 改注册表 / 注入 Explorer | **都不** | 看实现 | — |

> 说清楚：功能肯定没系统自带的多，它就是个轻快的小窗口。上面的「轻」是同样接管开始菜单的前提下比的。

---

## 三张图，看懂它怎么跑的 📊

### 1️⃣ 按 `Win` 时发生了什么（不会误弹原生菜单，也不会锁键盘）

单按 Win 的按下和抬起都被 `WH_KEYBOARD_LL` 钩子吞了，系统那边完全没收到，所以原生菜单不会偶尔冒出来。只有你按了 `Win+E` 这种组合键，才把带 `0x110` 标记的 Win 补发给系统——带标记是为了钩子不会自己触发自己。

```mermaid
flowchart TD
    K["物理 Win 键按下"] --> H["WH_KEYBOARD_LL 低级钩子"]
    H --> M{"dwExtraInfo == 0x110 ?"}
    M -->|是 · 自己注入的| P["放行 · 不重入"]
    M -->|否 · 真按键| S{"只按了 Win ?"}
    S -->|是| E["吞掉 down / up · return 1"]
    E --> T["Explorer 没收到 · 原生菜单不弹"]
    T --> W["PostMessage 叫出 zstart"]
    W --> F["AttachThreadInput 抢焦点"]
    F --> U("实时搜索 · 秒开 ⚡")
    S -->|否 · Win 还按着又按了别的| C["补发带标记的 Win down"]
    C --> N("Win+E / L / R 照常用 ⌨️")
    N --> R["松开 Win 时补发带标记的 up"]
    R --> OK("不留卡住的修饰键 · 不锁键盘 ✅")
```

### 2️⃣ 为啥这么小（跟别的方案比一下）

```mermaid
flowchart LR
    subgraph Z["zstart · 单进程 · ~398 KB 🪶"]
        direction TB
        Z1["Win32 GDI 双缓冲"] --> Z2["一个 Win 窗口"]
        Z3["GDI+ · 只画 logo"] --> Z2
        Z4["WH_KEYBOARD_LL"] --> Z2
    end
    subgraph O["系统原生菜单 · 多进程"]
        direction TB
        O1["StartMenuExperienceHost"] --> O2["UWP / XAML"]
        O3["搜索索引服务"] --> O2
        O2 --> O4["常驻几十~上百 MB"]
    end
    subgraph E["Electron / WebView 类"]
        direction TB
        E1["Chromium 渲染进程"] --> E2["几百 MB · 秒级启动"]
    end
    Z --> ADV("不注入 Explorer · 不写注册表 · 空闲没定时器 🚫")
```

### 3️⃣ 动画和文字为啥不发虚

所有弹簧都在 `State::tick(dt)` 里推一次。弹出和关闭是同一条弹簧正着放、倒着放，全程不透明，不做半透明淡入淡出——所以文字不会糊、也不会有叠影。

```mermaid
flowchart LR
    A["ANIM_TIMER 16 ms"] --> B["State::tick(dt) · 唯一推进点"]
    B --> C["win_sp 弹簧 0 ↔ 1"]
    C --> D["dy = round((1 - v) × SLIDE) × dpi/96"]
    D --> E["SetWindowPos 整窗滑动"]
    B --> F["color_sp / style_sp / panel_sp"]
    F --> G["paint 只读显示色 · 双缓冲 BitBlt"]
    G --> H("全程不透明 · 字一直清楚 ✨")
```

---

## 怎么用 ⌨️

- **`Win`**：唤出 / 收起；`Win+E` / `Win+L` / `Win+R` 这些组合键照常
- **🔍 搜索**：边打边筛（读开始菜单里的 `.lnk` / `.exe`，中文也没问题），命中的字用主题色标出来
- **键盘**：`↑` `↓` 选，`Enter` 开，`Esc` 或点窗口外面关
- **🖱️ 鼠标**：单击选中、双击打开；托盘图标双击也能叫出来，右键「退出 zstart」
- **🕘 最近用**：不输入时上面显示最近开过的 5 个，下面是全部应用，每个都带自己的真实图标
- 设置自动存到 `%APPDATA%\zstart`，改完立刻生效

### 设置里能调啥 🎨

| 分组 | 选项 |
|---|---|
| 外观风格 | **普通**（圆角 + 微软雅黑 UI，平滑）/ **像素**（直角 + 宋体点阵，无抗锯齿） |
| 界面主题 | 跟系统 / 浅色 / 深色 |
| 主题色 | 绿、蓝、紫、橙、粉、青，6 个 |
| 语言 | 跟系统 / 简体 / 繁體 / English / 日本語 |

> 两种风格的字号按 `TEXTMETRIC` 对齐过，切来切去大小位置都不跳。

---

## 下载 & 运行 📦

1. 下 [`zstart-win-x64.zip`](zstart-win-x64.zip)（或者单拿 [`zstart.exe`](zstart.exe)），解压，**双击就跑**，不用装。
2. 它缩在托盘里，按 `Win` 叫出来。
3. 默认不自启，想开机就跑的话自己丢进启动项。

**卸载** 🗑️：托盘右键「退出 zstart」或结束进程，删掉 exe 和 `%APPDATA%\zstart` 就干净了。不写注册表、不碰 Explorer。

**数据文件**：`%APPDATA%\zstart\settings.txt`（设置）、`%APPDATA%\zstart\recent.txt`（最近用，最多 20 条）。

**测试环境**：Win10 Home 22H2 x64（Build 19045）；Win32 API，Win11 也能跑。

---

<div align="center">

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

</div>
