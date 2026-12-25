<div align="center">

# zstart

**純 Rust + Win32 GDI で書いた、最小限の Windows スタートメニュー代替ツール**

> `Win` キー単押しで起動 · 単一 exe 約 398 KB · Explorer へ注入しない · レジストリを書き換えない · 瞬時応答

[![Rust](https://img.shields.io/badge/Rust-1.101%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)](https://www.microsoft.com/)
[![Size](https://img.shields.io/badge/exe-%E2%89%88%20398%20KB-blue)](zstart-win-x64.zip)
[![Stack](https://img.shields.io/badge/Stack-Win32%20GDI-blueviolet)](https://learn.microsoft.com/en-us/windows/win32/gdi/windows-gdi)
[![No Electron](https://img.shields.io/badge/No%20Electron%20%7C%20No%20WebView-brightgreen)](zstart.exe)

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

</div>

---

## zstart を選ぶ理由

標準のスタートメニューは UWP / XAML の複数プロセス構成で、常時数十〜数百 MB を消費し、コールド起動には 1〜2 秒かかることがあります。また Electron / WebView 系では数百 MB に達することも。`zstart` は別のアプローチを取ります：**単一の Win32 ウィンドウ + GDI ダブルバッファだけで、「スタートメニューを乗っ取る」処理を最も軽く、最も速く、最も制御しやすく仕上げました**。

| 指標 | zstart | Electron / WebView 系 | Win10 標準スタートメニュー |
|---|---|---|---|
| 単一 exe サイズ | **約 398 KB**（複数サイズのロゴ埋め込み） | 数十〜数百 MB | システムコンポーネント |
| プライベートメモリ | **約 2.3 MB** | 数百 MB | 複数プロセス合計で数十〜数百 MB |
| アイドル時 CPU | **約 0**（非表示時はタイマー停止） | 常時バックグラウンド | 常時インデックス処理 |
| ウィンドウ表示 | **約 0.33 s** | 数秒 | コールド起動 1〜2 s |
| 描画スタック | Win32 GDI + GDI+（ロゴのみ） | Chromium / WebView2 | UWP / XAML（複数プロセス） |
| Explorer 注入 / レジストリ書込 | **なし / なし** | 実装による | — |

> zstart は単一ウィンドウの軽量実装であり、標準メニューより機能は少ないです。「最軽量」は同等の「スタートメニュー乗っ取り」能力におけるサイズ / メモリ比較です。

---

## フローチャート：強みの仕組み

### 1. Win キー単押しの乗っ取り — 標準メニューが出ず、キーボードもロックしない

`WH_KEYBOARD_LL` フックが単押し Win の押下・解放を両方飲み込み、システム（Explorer）には一切見せません。修飾キーとの同時押し（コード）を検出したときだけ `0x110` タグ付きで Win を再注入し、再入や「押しっぱなしの修飾キー」を防ぎます。

```mermaid
flowchart TD
    K["物理 Win キー押下"] --> H["WH_KEYBOARD_LL 低レベルフック"]
    H --> M{"dwExtraInfo == 0x110 ?"}
    M -->|はい · 注入イベント| P["そのまま通過 · 再入を防止"]
    M -->|いいえ · 実キー| S{"Win 単押し ?"}
    S -->|はい| E["down / up を飲み込む · return 1"]
    E --> T["Explorer に届かない · 標準メニュー非表示"]
    T --> W["PostMessage で zstart を起動"]
    W --> F["AttachThreadInput でフォーカス取得"]
    F --> U["リアルタイム検索 · 瞬時応答"]
    S -->|いいえ · Win 押下中に他キー| C["タグ付き Win down を再注入"]
    C --> N["Win+E / L / R などのショートカットは通常動作"]
    N --> R["解放時にタグ付き Win up を再注入"]
    R --> OK["修飾キー残りなし · キーボードをロックしない"]
```

### 2. アーキテクチャ比較 — なぜこれほど軽いのか

```mermaid
flowchart LR
    subgraph Z["zstart · 単一プロセス · 約 398 KB"]
        direction TB
        Z1["Win32 GDI ダブルバッファ"] --> Z2["単一の Win ウィンドウ"]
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
    Z --> ADV["Explorer 注入なし · レジストリ書込なし · アイドル時タイマーゼロ"]
```

### 3. アニメーションと描画 — 文字が鮮明で動きが滑らかな理由

すべてのバネは `State::tick(dt)` で一度だけ更新されます。表示と閉じる動作は同じ減衰バネの逆再生で、常に不透明（半透明フェードなし）なので、文字がぼやけたり重影が出たりしません。

```mermaid
flowchart LR
    A["ANIM_TIMER 16 ms"] --> B["State::tick(dt) · 唯一の step 点"]
    B --> C["win_sp バネ 0 ↔ 1"]
    C --> D["dy = round((1 - v) × SLIDE) × dpi/96"]
    D --> E["SetWindowPos でウィンドウ全体をスライド"]
    B --> F["color_sp / style_sp / panel_sp"]
    F --> G["paint は表示色のみ読む · ダブルバッファ BitBlt"]
    G --> H["常に不透明 · 文字はいつも鮮明"]
```

---

## 操作と機能

- **`Win` キー**：表示 / 非表示。`Win+E` / `Win+L` / `Win+R` などのショートカットは通常どおり動作
- **リアルタイム検索**：入力に応じてアプリを絞り込み（スタートメニューの `.lnk` / `.exe` を解析、日本語・中国語などの Unicode 対応）、一致部分をアクセント色でハイライト
- **キーボード**：`↑` `↓` で選択、`Enter` で起動、`Esc` または外側クリックで閉じる
- **マウス**：シングルクリックで選択、ダブルクリックで起動；トレイアイコンのダブルクリックで表示、右クリック → 「退出 zstart」
- **最近使ったアプリ**：検索欄が空のとき、上部に直近 5 件、その下に全アプリを表示。各アプリは実際のアイコンを表示
- **即時保存**：設定はすべて `%APPDATA%\zstart` に自動保存

### 設定画面

| 項目 | 選択肢 |
|---|---|
| 外観スタイル | **通常**（角丸ウィンドウ + Microsoft YaHei UI アンチエイリアス）/ **ピクセル**（角張ったウィンドウ + SimSun ビットマップ、アンチエイリアスなし） |
| テーマ | システムに合わせる / ライト / ダーク |
| アクセント色 | 緑・青・紫・オレンジ・ピンク・シアン（6 色） |
| 言語 | システムに合わせる / 简体 / 繁體 / English / 日本語 |

> 両スタイルの文字サイズは `TEXTMETRIC` で校正し、垂直ベースラインも補正しているため、切り替えても大きさや位置がずれません。

---

## ダウンロードと実行

1. [`zstart-win-x64.zip`](zstart-win-x64.zip) をダウンロード（または [`zstart.exe`](zstart.exe) のみ）して解凍し、**ダブルクリックで実行**。インストーラーは不要です。
2. トレイに常駐します。`Win` キーで呼び出します。
3. 初回起動時は自動起動しません。必要に応じてスタートアップに登録してください。

**アンインストール**：トレイを右クリック → 「退出 zstart」、またはプロセス終了後、exe と `%APPDATA%\zstart` を削除するだけです。レジストリ書込・Explorer 注入はありません。

**データファイル**：`%APPDATA%\zstart\settings.txt`（設定）、`%APPDATA%\zstart\recent.txt`（最近使ったアプリ、最大 20 件）

**動作確認環境**：Windows 10 Home 22H2 x64（Build 19045）。Win32 API のため Windows 11 でも動作します。

---

<div align="center">

[简体中文](README.md) · [English](README_EN.md) · [日本語](README_JA.md)

完全なソースコードと開発履歴は [Gitee 開発リポジトリ](https://gitee.com/KlowM/zstart.git) をご覧ください

</div>
