# FamiconWeb - NES Emulator in Rust + WebAssembly

## Project Overview

ブラウザ上で動作する NES (ファミコン) エミュレータ。
Rust で NES エミュレーションコアを実装し、WebAssembly にコンパイルして Canvas に描画する。

参考: https://bugzmanov.github.io/nes_ebook/ (bugzmanov - Writing NES Emulator in Rust)

## Tech Stack

- **Emulator Core**: Rust
- **Browser Integration**: wasm-pack / wasm-bindgen
- **Rendering**: HTML5 Canvas (via web-sys)
- **Frontend**: HTML / CSS / JavaScript (フレームワーク不使用、シンプルに保つ)
- **Build**: cargo / wasm-pack

## Architecture

```
src/
├── cpu.rs          # 6502 CPU (レジスタ、命令実行、アドレッシングモード)
├── opcodes.rs      # オペコードテーブル (命令定義)
├── bus.rs          # CPU Bus (メモリマップ、コンポーネント間通信)
├── cartridge.rs    # iNES ROM パーサー (PRG ROM / CHR ROM)
├── ppu.rs          # PPU - Picture Processing Unit (背景・スプライト描画)
├── joypad.rs       # コントローラー入力
├── render.rs       # フレーム描画 (タイル→ピクセル変換)
├── frame.rs        # フレームバッファ (RGB ピクセルデータ)
├── palette.rs      # NES システムパレット (52色)
├── trace.rs        # CPU 実行トレース (デバッグ用)
├── lib.rs          # Wasm エントリポイント
└── main.rs         # ネイティブ実行用 (テスト・デバッグ)

www/
├── index.html      # ブラウザ UI
├── index.js        # Wasm ロード & Canvas 描画
└── style.css
```

## Development Milestones

参考サイトの章立てに沿って段階的に実装する。

### Phase 1: CPU (Chapter 3)
- CPU 構造体 (レジスタ: A, X, Y, SP, PC, Status)
- 基本命令 (LDA, TAX, INX, BRK)
- メモリ読み書き (16-bit アドレス空間)
- アドレッシングモード (Immediate, ZeroPage, Absolute, Indirect, etc.)
- 全 6502 命令セット実装 (~256 opcodes)
- nestest.nes による検証

### Phase 2: Bus + Cartridge (Chapter 4-5)
- Bus モジュール (CPU ↔ RAM/PPU/Cartridge 間通信)
- RAM ミラーリング (0x0000-0x1FFF)
- iNES ROM フォーマットパーサー
- PRG ROM / CHR ROM マッピング

### Phase 3: PPU (Chapter 6)
- PPU レジスタ (0x2000-0x2007)
- NMI 割り込み (VBlank 通知)
- CHR ROM タイルパース (8x8 ピクセル, 2bit/pixel)
- システムパレット (52色 RGB)
- 背景描画 (ネームテーブル + パターンテーブル)
- スプライト描画 (OAM, 最大64個)

### Phase 4: Controller (Chapter 7)
- Joypad レジスタ (0x4016 / 0x4017)
- ストローブモードによるボタン状態読み取り
- キーボード → NES ボタンマッピング

### Phase 5: Wasm + Browser
- wasm-bindgen による Rust ↔ JS バインディング
- Canvas 描画ループ (requestAnimationFrame)
- ROM ファイルアップロード UI
- キーボード入力接続

### Phase 6 (Optional): APU
- 音声チャンネル (Pulse x2, Triangle, Noise, DMC)
- Web Audio API 出力

## NES Hardware Specs (Quick Reference)

- **CPU**: Ricoh 2A03 (MOS 6502 ベース, 1.789773 MHz)
- **PPU**: Ricoh 2C02 (CPU の 3 倍速)
- **RAM**: 2 KiB (CPU), 2 KiB (PPU VRAM)
- **Resolution**: 256 x 240 ピクセル
- **Colors**: 同時 25 色 (システム 52 色から選択)
- **Sprites**: 最大 64 個 (8x8 or 8x16)
- **ROM Format**: iNES (.nes) - Mapper 0 のみ対応

## Conventions

- コードもコメントも英語で書く
- テストは各モジュールに `#[cfg(test)] mod tests` として配置
- コミットメッセージは英語、Conventional Commits 形式 (feat:, fix:, test:, etc.)
- `cargo test` が常に通る状態を維持
- `cargo clippy` の警告をゼロに保つ

## Key Resources

- [NES Dev Wiki](https://www.nesdev.org/wiki/) - NES ハードウェア仕様の決定版
- [6502 Instruction Set Reference](https://www.nesdev.org/obelisk-6502-guide/reference.html)
- [nestest.nes](https://www.nesdev.org/wiki/Emulator_tests) - CPU 命令テスト ROM
- [NES Documentation (PDF)](http://nesdev.com/NESDoc.pdf)
