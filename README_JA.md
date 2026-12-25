<div align="center">

# 🦊 zstart

Rust + Win32 GDI で作った、ちいさな Windows スタートメニュー代替ツール

> `Win` を押すとすぐ出る · exe は 400 KB 未満 · システムをいじらない · 一瞬で開く

[![Rust](https://img.shields.io/badge/Rust-1.101%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)](https://www.microsoft.com/)
[![Size](https://img.shields.io/badge/exe-%E2%89%88%20398%20KB-blue)](zstart-win-x64.zip)
[![Stack](https://img.shields.io/badge/Stack-Win32%20GDI-blueviolet)](https://learn.microsoft.com/en-us/windows/win32/gdi/windows-gdi)

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

</div>

---

## また車輪を作った理由 😅

Win10 標準のスタートメニュー、使っているとだんだん重くなりますよね。裏でプロセスがいっぱい、起動に 1〜2 秒、しかも延々とインデックス処理。Electron / WebView 系の代替ツールはもっとひどくて、何もしてなくても数百 MB いきます。

欲しかったのはただ一つ：**`Win` 押したら即出て、文字を打ちながらアプリを開けて、メモリもレジストリも邪魔しないやつ**。そこで zstart です。Win32 ウィンドウひとつ + GDI ダブルバッファ、それだけ。

Win10 Home 22H2 x64（Build 19045）で測った値：

| | zstart | Electron / WebView 系 | Win10 標準 |
|---|---|---|---|
| exe サイズ | **約 398 KB**（ロゴ込み） | 数十〜数百 MB | システム標準 |
| メモリ | **約 2.3 MB** | 数百 MB | 複数プロセスで数十〜数百 MB |
| アイドル CPU | **約 0**（非表示ならタイマー停止） | 裏で常駐 | ずっとインデックス |
| 表示まで | **約 0.33 s** | 数秒 | コールド起動 1〜2 s |
| 描画 | Win32 GDI + GDI+（ロゴのみ） | Chromium / WebView2 | UWP / XAML |
| レジストリ書込 / Explorer 注入 | **どちらもなし** | 実装による | — |

> 正直に言うと、標準メニューより機能は少ないです。軽くて速い小窓を目指しただけ。「軽さ」の比較は、どちらもスタートメニューを乗っ取る同じ立場での数字です。

---

## 3 枚の図で、動きがわかる 📊

### 1️⃣ `Win` を押したとき何が起きるか（標準メニューが出ず、キーボードも固まらない）

単押しの `Win` は押下・解放どちらも `WH_KEYBOARD_LL` フックが飲み込むので、システムには届きません。だから標準メニューがたまに出てくることもない。`Win+E` みたいな同時押しのときだけ `0x110` タグ付きで Win を再注入します——このタグはフックが自分で自分を呼ばないためのものです。

```mermaid
flowchart TD
    K["物理 Win キー押下"] --> H["WH_KEYBOARD_LL 低レベルフック"]
    H --> M{"dwExtraInfo == 0x110 ?"}
    M -->|はい · 自分の注入| P["通過させる · 再入なし"]
    M -->|いいえ · 本物の入力| S{"Win だけ押した ?"}
    S -->|はい| E["down / up を飲み込む · return 1"]
    E --> T["Explorer に届かない · 標準メニュー非表示"]
    T --> W["PostMessage で zstart を呼び出す"]
    W --> F["AttachThreadInput でフォーカス取得"]
    F --> U("リアルタイム検索 · 一瞬 ⚡")
    S -->|いいえ · Win 押しっぱなしで他キー| C["タグ付き Win down を再注入"]
    C --> N("Win+E / L / R は普通に動く ⌨️")
    N --> R["離したときタグ付き Win up を再注入"]
    R --> OK("修飾キーが残らない · キーボード固まらない ✅")
```

### 2️⃣ なぜこれほど小さいか（他の方式と比べると）

```mermaid
flowchart LR
    subgraph Z["zstart · 単一プロセス · 約 398 KB 🪶"]
        direction TB
        Z1["Win32 GDI ダブルバッファ"] --> Z2["Win ウィンドウひとつ"]
        Z3["GDI+ · ロゴのみ"] --> Z2
        Z4["WH_KEYBOARD_LL"] --> Z2
    end
    subgraph O["標準スタートメニュー · 複数プロセス"]
        direction TB
        O1["StartMenuExperienceHost"] --> O2["UWP / XAML"]
        O3["検索インデクサ"] --> O2
        O2 --> O4["数十〜数百 MB 常駐"]
    end
    subgraph E["Electron / WebView 系"]
        direction TB
        E1["Chromium レンダラ"] --> E2["数百 MB · 起動に数秒"]
    end
    Z --> ADV("Explorer 注入なし · レジストリ書込なし · アイドル時タイマーなし 🚫")
```

### 3️⃣ 文字がぼやけず、動きが滑らかな理由

すべてのバネは `State::tick(dt)` で 1 回だけ進みます。表示と閉じるのは同じバネを順再生・逆再生しただけで、常に不透明（半透明フェードなし）。だから文字がにじんだり、重影が出たりしません。

```mermaid
flowchart LR
    A["ANIM_TIMER 16 ms"] --> B["State::tick(dt) · 唯一の進捗点"]
    B --> C["win_sp バネ 0 ↔ 1"]
    C --> D["dy = round((1 - v) × SLIDE) × dpi/96"]
    D --> E["SetWindowPos でウィンドウ全体をスライド"]
    B --> F["color_sp / style_sp / panel_sp"]
    F --> G["paint は表示色だけ読む · ダブルバッファ BitBlt"]
    G --> H("常に不透明 · 文字はいつも鮮明 ✨")
```

---

## 使い方 ⌨️

- **`Win`**：表示 / 非表示。`Win+E` / `Win+L` / `Win+R` などは普通に動きます
- **🔍 検索**：打ちながら絞り込み（スタートメニューの `.lnk` / `.exe` を読む、日本語・中国語も OK）、一致部分をアクセント色で強調
- **キーボード**：`↑` `↓` で選択、`Enter` で起動、`Esc` か外側クリックで閉じる
- **🖱️ マウス**：シングルクリックで選択、ダブルクリックで起動；トレイアイコンのダブルクリックでも呼び出せて、右クリック → 「退出 zstart」
- **🕘 最近使ったアプリ**：検索欄が空なら直近 5 件が上に、その下に全アプリ。それぞれ本物のアイコン付き
- 設定は `%APPDATA%\zstart` に自動保存、変更は即反映

### 設定でいじれること 🎨

| 項目 | 選択肢 |
|---|---|
| 外観スタイル | **通常**（角丸 + Microsoft YaHei UI、アンチエイリアス）/ **ピクセル**（角張り + SimSun ビットマップ、アンチエイリアスなし） |
| テーマ | システムに合わせる / ライト / ダーク |
| アクセント色 | 緑・青・紫・オレンジ・ピンク・シアン（6 色） |
| 言語 | システムに合わせる / 简体 / 繁體 / English / 日本語 |

> 両スタイルの文字サイズは `TEXTMETRIC` で揃えてあるので、切り替えても文字が飛びません。

---

## ダウンロード & 実行 📦

1. [`zstart-win-x64.zip`](zstart-win-x64.zip) をダウンロード（[`zstart.exe`](zstart.exe) だけでも可）して解凍、**ダブルクリックで実行**。インストーラーは不要です。
2. トレイに隠れるので、`Win` で呼び出します。
3. 自動起動はオフ。必要ならスタートアップに自分で追加してください。

**アンインストール** 🗑️：トレイを右クリック → 「退出 zstart」、またはプロセス終了後、exe と `%APPDATA%\zstart` を消すだけ。レジストリ書込・Explorer 注入はありません。

**データファイル**：`%APPDATA%\zstart\settings.txt`（設定）、`%APPDATA%\zstart\recent.txt`（最近使ったアプリ、最大 20 件）

**確認環境**：Win10 Home 22H2 x64（Build 19045）；Win32 API なので Win11 でも動きます。

---

<div align="center">

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

</div>
