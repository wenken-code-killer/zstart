<div align="center">

# zstart

**一个用纯 Rust + Win32 GDI 写的极简 Windows 开始菜单替代程序**

> 单按 `Win` 唤出 · 单文件 ≈ 398 KB · 不注入 Explorer · 不写注册表 · 瞬时响应

[![Rust](https://img.shields.io/badge/Rust-1.101%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)](https://www.microsoft.com/)
[![Size](https://img.shields.io/badge/exe-%E2%89%88%20398%20KB-blue)](zstart-win-x64.zip)
[![Stack](https://img.shields.io/badge/Stack-Win32%20GDI-blueviolet)](https://learn.microsoft.com/en-us/windows/win32/gdi/windows-gdi)
[![No Electron](https://img.shields.io/badge/No%20Electron%20%7C%20No%20WebView-brightgreen)](zstart.exe)

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

</div>

---

## 为什么选 zstart

系统自带开始菜单是 UWP / XAML 多进程组件，常驻内存数十至上百 MB，冷启动常需 1–2 秒；而 Electron / WebView 类方案动辄数百 MB。`zstart` 走另一条路：**只用一个 Win32 窗口 + GDI 双缓冲，把"接管开始菜单"这件事做到最轻、最快、最可控**。

| 指标 | zstart | Electron / WebView 类 | Win10 系统原生开始菜单 |
|---|---|---|---|
| 单 exe 体积 | **≈ 398 KB**（含嵌入 logo 多尺寸资源） | 数十 ~ 上百 MB | 系统组件 |
| 私有内存 | **≈ 2.3 MB** | 数百 MB | 多进程合计可达数十至上百 MB |
| 空闲 CPU | **≈ 0**（隐藏时无定时器） | 常驻后台 | 后台持续索引 |
| 窗口就绪 | **≈ 0.33 s** | 秒级 | 冷启动常 1–2 s |
| 渲染栈 | Win32 GDI + GDI+（仅 logo） | Chromium / WebView2 | UWP / XAML（多进程） |
| 注入 Explorer / 写注册表 | **否 / 否** | 视实现而定 | — |

> zstart 是单窗口轻量实现，功能少于系统完整菜单；「最轻」是在同等「接管开始菜单」能力下的体积 / 内存对比。

---

## 流程图：优势是怎么来的

### 1. 单按 Win 接管 —— 不弹原生菜单、不锁键盘

`WH_KEYBOARD_LL` 钩子吞掉单按 Win 的按下与抬起，系统（Explorer）永远看不到这次按键；只有检测到组合键时，才用带 `0x110` 标记的注入事件把 Win 补发给系统，杜绝重入与"卡住的修饰键"。

```mermaid
flowchart TD
    K["物理 Win 键按下"] --> H["WH_KEYBOARD_LL 低级钩子"]
    H --> M{"dwExtraInfo == 0x110 ?"}
    M -->|是 · 注入事件| P["直接放行 · 杜绝重入"]
    M -->|否 · 真实按键| S{"单按 Win ?"}
    S -->|是| E["吞掉 down / up · return 1"]
    E --> T["Explorer 收不到 · 不弹原生菜单"]
    T --> W["PostMessage 唤出 zstart"]
    W --> F["AttachThreadInput 抢焦点"]
    F --> U["实时搜索 · 秒级响应"]
    S -->|否 · 按住 Win 又按他键| C["补发带标记 Win down"]
    C --> N["Win+E / L / R 等组合键照常"]
    N --> R["Win 抬起时补发带标记 up"]
    R --> OK["修饰键不残留 · 不锁键盘"]
```

### 2. 架构对比 —— 为什么这么轻

```mermaid
flowchart LR
    subgraph Z["zstart · 单进程 · 约 398 KB"]
        direction TB
        Z1["Win32 GDI 双缓冲"] --> Z2["单个 Win 窗口"]
        Z3["GDI+ · 仅绘制 logo"] --> Z2
        Z4["WH_KEYBOARD_LL"] --> Z2
    end
    subgraph O["系统原生开始菜单 · 多进程"]
        direction TB
        O1["StartMenuExperienceHost"] --> O2["UWP / XAML"]
        O3["搜索索引服务"] --> O2
        O2 --> O4["常驻数十 ~ 上百 MB"]
    end
    subgraph E["Electron / WebView 类"]
        direction TB
        E1["Chromium 渲染进程"] --> E2["数百 MB · 秒级启动"]
    end
    Z --> ADV["不注入 Explorer · 不写注册表 · 空闲零定时器"]
```

### 3. 动画与渲染 —— 为什么文字清晰、动画顺滑

所有弹簧只在 `State::tick(dt)` 里推进一次；弹出与关闭是同一条过阻尼弹簧的倒放，全程不透明，不做半透明淡入淡出，文字不会发虚或出现叠影。

```mermaid
flowchart LR
    A["ANIM_TIMER 16 ms"] --> B["State::tick(dt) · 唯一 step 点"]
    B --> C["win_sp 弹簧 0 ↔ 1"]
    C --> D["dy = round((1 - v) × SLIDE) × dpi/96"]
    D --> E["SetWindowPos 整体滑动"]
    B --> F["color_sp / style_sp / panel_sp"]
    F --> G["paint 只读显示色 · 双缓冲 BitBlt"]
    G --> H["全程不透明 · 文字始终清晰"]
```

---

## 操作与功能

- **按 `Win`**：唤出 / 隐藏；`Win+E` / `Win+L` / `Win+R` 等组合键照常可用
- **实时搜索**：输入即筛选应用（解析开始菜单 `.lnk` / `.exe`，支持中文等 Unicode），命中片段用主题色高亮
- **键盘**：`↑` `↓` 选择、`Enter` 启动、`Esc` 或点击窗口外关闭
- **鼠标**：单击选中、双击启动；双击托盘图标唤出，托盘右键「退出 zstart」
- **最近使用**：空查询时顶部显示最近启动的 5 个应用，下方为所有应用；每个应用显示其真实图标
- **即时生效并保存**：所有设置自动写入 `%APPDATA%\zstart`

### 设置页

| 分组 | 可选项 |
|---|---|
| 外观风格 | **普通**（圆角窗口 + 微软雅黑 UI 平滑抗锯齿）/ **像素**（直角窗口 + 宋体点阵无抗锯齿） |
| 界面主题 | 跟随系统 / 浅色 / 深色 |
| 主题色 | 绿、蓝、紫、橙、粉、青 6 种强调色 |
| 语言 | 跟随系统 / 简体 / 繁體 / English / 日本語 |

> 两种风格的字号按 `TEXTMETRIC` 校准并补偿垂直基线，切换时字大小与位置保持一致。

---

## 下载与运行

1. 下载 [`zstart-win-x64.zip`](zstart-win-x64.zip)（或直接取 [`zstart.exe`](zstart.exe)），解压后**双击运行**即可，无需安装。
2. 程序常驻托盘，按 `Win` 唤出。
3. 首次运行无自启；可在托盘或系统启动项自行添加。

**卸载**：托盘右键「退出 zstart」或结束进程，删除 exe，并删除 `%APPDATA%\zstart` 即可。不写注册表、不注入 Explorer。

**数据文件**：`%APPDATA%\zstart\settings.txt`（偏好设置）、`%APPDATA%\zstart\recent.txt`（最近使用，最多 20 条）。

**实测环境**：Windows 10 Home 22H2 x64（Build 19045）；Win32 API 亦兼容 Windows 11。

---

<div align="center">

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

完整源码与开发历史见 [Gitee 开发库](https://gitee.com/KlowM/zstart.git)

</div>
