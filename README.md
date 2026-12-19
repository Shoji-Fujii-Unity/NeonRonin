# NEON RONIN（ネオン浪人 / 霓虹浪人）

A landscape action game that runs in the browser on **PC, smartphone and gamepad**.
Slash through endless waves of neon demons as a cyber-samurai, deflect energy orbs, and rack up combos.

ブラウザ（PC・スマートフォン・ゲームパッド）で遊べる横画面アクションゲーム。
ネオン煌めく電脳都市に迫る魔物のウェーブを、刀とダッシュで斬り刻め。

在浏览器中运行的横屏动作游戏（支持 PC、手机和手柄）。
化身赛博武士，在霓虹都市中挥刀斩魔、弹反能量弹，杀出重围。

---

## How to play / 遊び方 / 玩法

Open `index.html` in a browser (double-click works — no server or build step required).

`index.html` をブラウザで開くだけで遊べます（サーバーやビルド不要）。

用浏览器直接打开 `index.html` 即可游玩（无需服务器、无需构建）。

> The only external library is **Howler.js 2.2.4**, bundled in `vendor/` (with a CDN fallback).
> All sound effects and the stereo synthwave BGM are **synthesized in the browser** — no external audio files needed.
>
> 外部ライブラリは **Howler.js 2.2.4**（`vendor/` に同梱・CDN フォールバック付き）。
> 効果音とステレオ BGM はすべてブラウザ上で生成しており、外部音声ファイルは不要です。
>
> 唯一的外部库是 **Howler.js 2.2.4**（已保存在 `vendor/`，并内置 CDN 回退）。
> 所有音效与立体声合成器波 BGM 均由浏览器实时生成，无需任何外部音频文件。

## Controls / 操作方法 / 操作方式

| Action / 動作 / 动作 | Keyboard / キーボード / 键盘 | Gamepad / ゲームパッド / 手柄 | Touch / タッチ / 触屏 |
|---|---|---|---|
| Move / 移動 / 移动 | ← → or A D | Left stick / D-pad | ◀ ▶ (slide supported) |
| Jump (×2) / ジャンプ（2段） / 跳跃（二段） | ↑ W Space Z | A (or D-pad ↑) | ▲ |
| Slash & Deflect / 斬撃・弾き返し / 斩击与弹反 | J or X | X or Y | ⚔ |
| Dash / ダッシュ / 冲刺 | K C Shift | B or RB | ➤ |
| Pause / ポーズ / 暂停 | P or Esc | START | ❚❚ button |

- **Gamepad**: any standard-mapping controller (Xbox / PlayStation / etc.) is detected automatically via the Gamepad API. Press START or A on the title screen to begin.
- **Touch**: on-screen buttons appear automatically on touch devices (with slide-friendly D-pad) and hide automatically when keyboard or gamepad input is detected.
- **Screen**: landscape (16:9). On a portrait phone, a "rotate your device" prompt is shown. The fullscreen button (⛶) also requests landscape orientation lock.

- **ゲームパッド**: 標準マッピングのコントローラーに自動対応（Gamepad API）。タイトル画面で START または A を押すと開始できます。
- **タッチ操作**: タッチ端末では仮想ボタンが自動表示され、スライド移動にも対応します（キーボード・ゲームパッド操作時は自動で非表示）。
- **画面**: 横長（16:9）固定。縦持ちのスマホでは横向きへの回転案内を表示します。フルスクリーンボタン（⛶）で横画面ロックも試行します。

- **手柄**: 通过 Gamepad API 自动识别标准映射手柄（Xbox / PlayStation 等）。在标题界面按 START 或 A 即可开始。
- **触屏**: 触摸设备上自动显示虚拟按键（方向键支持滑动切换），检测到键盘或手柄输入时自动隐藏。
- **屏幕**: 横屏（16:9）。手机竖屏时会显示旋转提示，点击全屏按钮（⛶）会尝试锁定横屏方向。

## Supported languages / 対応言語 / 支持语言

The game fully supports **3 languages**. The entire UI — subtitle, menus, HUD, banners, controls guide, tips, and rotate-device prompt — is localized in all of them:

本ゲームは **3 言語**に完全対応しています。サブタイトル・メニュー・HUD・バナー・操作説明・ヒント・縦持ち時の案内など、すべての画面テキストが翻訳されています。

游戏**完整支持 3 种语言**。副标题、菜单、HUD、横幅提示、操作说明、玩法提示、竖屏提示等全部界面文本均已本地化：

| Language / 言語 / 语言 | Coverage / 対応範囲 / 覆盖范围 |
|---|---|
| **日本語 (Japanese)** | Full UI in natural Japanese (`電脳剣戟・ネオン浪人`) |
| **English** | Full UI in English (`CYBERPUNK BLADE ACTION`, default fallback) |
| **中文 (Simplified Chinese)** | Full UI in Simplified Chinese (`霓虹浪人 · 赛博剑戟`) |

- **Auto-detection**: on first launch the language is chosen from `navigator.language` (`ja*` → 日本語, `zh*` → 中文, others → English).
  初回起動時はブラウザの言語設定から自動で言語を決定します。
  首次启动时根据浏览器语言自动选择。
- **Manual switch**: use the `日本語 / English / 中文` buttons on the title screen or pause menu. The choice is saved immediately.
  タイトル画面またはポーズメニューの言語ボタンでいつでも切り替え可能。設定は自動保存されます。
  可在标题界面或暂停菜单中随时切换，选择会立即保存。

## Save data / セーブデータ / 存档数据

Everything is stored **locally** in the browser (`localStorage`, key `neonronin.save.v1`). No account, no network, no telemetry.

すべてブラウザの `localStorage`（キー `neonronin.save.v1`）に**ローカル保存**されます。アカウント不要・通信なし。

所有数据均**保存在本地**浏览器的 `localStorage` 中（键名 `neonronin.save.v1`），无需账号，不上传任何数据。

| Data / 内容 / 内容 | Notes / 備考 / 说明 |
|---|---|
| Best score / ベストスコア / 最高分数 | Updated on game over |
| Best wave / 最高ウェーブ / 最高波数 | Updated when reached |
| Total kills / 総撃破数 / 总击杀数 | Accumulated across runs |
| Sound On/Off / サウンド ON/OFF / 声音开关 | Persisted |
| BGM On/Off / BGM ON/OFF / 音乐开关 | Persisted |
| Language / 言語 / 语言 | Persisted |

To reset, clear site data for the page (or run `localStorage.removeItem('neonronin.save.v1')` in the browser console).

## Features / 特徴 / 特性

- Multi-layer parallax Neo-Tokyo skyline with cyber-rain, wet-street reflections, neon Torii gate, searchlights, and beat-reactive glow
  （多層パララックスのネオン都市・電脳雨・濡れた路面の反射・ネオン鳥居・BGM ビート連動発光）
  （多层视差霓虹都市、赛博雨幕、湿润路面反射、霓虹鸟居与跟随节拍脉动的光效）
- Expressive cyber-samurai with physics-driven crimson scarf, double jump, invulnerable Iaido dash, combo slashes, and katana projectile deflection
  （物理演算でなびく紅スカーフ・2段ジャンプ・無敵居合ダッシュ・斬撃コンボ・エネルギー弾の弾き返し）
  （物理飘动绯红围巾、二段跳、无敌居合冲刺、连斩与刀光弹反）
- 3 distinct enemy types (Cyber Wisp, Armored Oni Charger, Karakuri Archer Drone) plus Elite Shogun Oni every 5 waves
  （3 種の敵キャラクター＋5 ウェーブごとの強敵「エリート鬼」）
  （3 种不同敌人＋每 5 波登场的精英鬼将）
- Procedurally synthesized 32 kHz stereo SFX (with spatial panning) and a seamless 16-bar cyberpunk synthwave BGM loop via Howler.js
  （Howler.js による 32kHz ステレオ合成効果音・空間パンニング・16 小節シームレスループのシンセウェーブ BGM）
  （基于 Howler.js 的 32kHz 立体声空间音效与 16 小节无缝循环赛博合成器波 BGM）
- Simultaneous keyboard, gamepad, and multi-touch support with Sound / BGM toggles and local save persistence
  （キーボード・ゲームパッド・マルチタッチ同時対応、サウンド／BGM 個別切替、ローカルセーブ対応）
  （同时支持键盘、手柄与多点触控，提供声音/音乐独立开关与本地存档）

## Folder structure / フォルダ構成 / 目录结构

```
NeonRonin/
├── index.html          ← complete game (UI, rendering, physics, i18n, stereo audio synthesis)
├── vendor/
│   └── howler.min.js   ← Howler.js 2.2.4 (fetched from cdnjs; CDN fallback included)
└── README.md
```

## Tech notes / 技術メモ / 技术说明

- Single-file game: no build tools, no external dependencies beyond Howler.js.
- Multi-layer Canvas 2D rendering with pre-rendered parallax cityscapes, glow sprite caching, and cached HUD DOM updates.
- Stereo 32 kHz PCM WAV data is synthesized in-browser at runtime and played through Howler.js with Web Audio & stereo panning (works offline and over `file://`).
- `window.__NR` exposes a lightweight debug hook (`state`, `score`, `wave`, `hp`, `enemies`, `soundOn`, `bgmOn`, `bgmPlaying`, `start`, `lang`, `sound`, `bgm`, `hurt`, `save`) for testing.

- 単一 HTML ファイル構成。ビルドツール不要、Howler.js 以外の外部依存なし。
- プリレンダリング多層パララックス背景・グロースプライトキャッシュ・差分更新 HUD による軽量な Canvas 2D 描画。
- 効果音・16 小節ステレオ BGM は実行時に 32kHz WAV として合成し、Howler.js 経由で再生（オフライン・`file://` 動作対応）。

- 单一 HTML 文件架构，无需构建工具，除 Howler.js 外无其他外部依赖。
- 采用预渲染多层视差背景、发光精灵缓存与 HUD 差异更新，保证 Canvas 2D 流畅运行。
- 音效与 16 小节立体声 BGM 均在运行时合成 32kHz WAV，通过 Howler.js 播放（支持离线及 `file://` 直接打开）。
