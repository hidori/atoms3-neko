# neko for M5Stack AtomS3

X Window 版 [xneko](https://github.com/masayuki-koba/xneko) の猫を、M5Stack AtomS3 の内蔵デバイス（画面、IMU、ボタン）だけで飼う素朴な電子ペットです。[pico-neko](https://github.com/hidori/pico-neko) の AtomS3 版で、遊び方は同じです。

猫は 256x256 の世界にいて、128x128 の画面は猫を常に中央にとらえてその世界を覗きます。世界の外側は、猫の線と同じ色で塗りつぶされています。本体を傾けると、猫は傾けた方向（8 方向）に走ります。

## ハードウェア

外付けの部品は要りません。

| 機種 | 動作確認 |
| --- | --- |
| M5Stack AtomS3 | 実機確認はこれから |
| M5Stack AtomS3R | 実機未確認 |

画面、IMU、ボタンは [M5Unified](https://github.com/m5stack/M5Unified) を通して使います。機種の違いは M5Unified が実行時に判別するので、ビルドは両機種で共通です。

## 開発環境

スケッチのフォルダ名と .ino の名前は同じである必要があるので、クローン先のフォルダ名は `atoms3-neko` のままにしてください（`git clone` の既定のままで大丈夫です）。

### arduino-cli で開発する

必要なツール（arduino-cli、make、gh）は [mise](https://mise.jdx.dev/) で入れます（mise 2026.1.4 以降）。コアとライブラリは、リポジトリ内の設定（`arduino-cli.yaml`）に従って入ります。

```sh
mise install                       # ツールを入れる（make が入る前なので直接実行する）
make install                       # ツール、コア、ライブラリを入れる
make all                           # ビルドする（build/ に出力。AtomS3 / AtomS3R 共通）
make upload/m5stack-atoms3         # 書き込む（既定のポートは /dev/ttyACM0。UPLOAD_PORT=... で変更）
make clean                         # build/ と .arduino/ を消す
```

GitHub に push すると、GitHub Actions が `make install` と `make all` でビルドを確認します。

### Arduino IDE で開発する

- ボード定義: [arduino-esp32](https://github.com/espressif/arduino-esp32)（Espressif Systems 版）
  - 「追加のボードマネージャの URL」に `https://espressif.github.io/arduino-esp32/package_esp32_index.json` を追加し、ボードマネージャで「esp32」をインストールします。
  - 「ツール → ボード」で **M5AtomS3** を選びます（AtomS3R も同じ）。
- ライブラリ（ライブラリマネージャからインストール）
  - M5Unified（M5GFX も一緒に入ります）

リポジトリ直下の `atoms3-neko.ino` を開いて書き込みます。

## ディレクトリ構成

```text
.
├── .claude/              # Claude Code の設定
├── .github/              # GitHub の設定（CI）
├── .gitignore            # git の除外設定
├── AGENTS.md             # コーディングエージェント指示書
├── CLAUDE.md             # Claude Code 指示書
├── LICENSE               # ライセンス（Apache License 2.0）の条文
├── Makefile              # 開発作業用のタスク定義
├── README.md             # プロジェクトの主旨と概要（このファイル）
├── arduino-cli.yaml      # arduino-cli の設定
├── atoms3-neko.ino       # スケッチ本体
├── mise.toml             # mise の設定
├── renovate.json         # Renovate の設定
└── src/                  # スケッチの各部（neko_bitmaps.h: 猫のビットマップ）
```

`src/` 以下は、スケッチの一部として自動でビルドされます。

## 遊び方

- 起動すると、猫は世界の中央でお座りします。しばらくすると、顔を洗う → 頭をかく → あくび → 寝る、と進みます。
- 本体を傾けると猫は目覚め、ゼロ位置から見て傾いた方向に走ります。
  - 途中で水平に戻すと、その場でお座りし、しばらくするとまた寝ます。
  - 壁に着いても傾けたままなら、壁際で走り続けます。
  - 壁際で水平に戻すと、壁をカリカリ引っ掻き、その後 頭をかく → あくび → 寝る、と進みます。
- ボタンをクリックすると、そのときの傾きを新しいゼロ位置として記憶し、猫を世界の中央に戻してお座りさせます。
- 画面は白黒反転（白地に黒い猫）が既定です。ボタンを約 1 秒長押しすると、白黒を切り替えます。
- ゼロ位置と白黒反転の状態はフラッシュ（Preferences ライブラリ）に保存され、次回の起動時に読み込まれます。一度もクリックしていないときは、起動時の姿勢をゼロ位置にします。

## 調整

スケッチ先頭の定数で調整できます。

| 定数 | 内容 | 初期値 |
| --- | --- | --- |
| `ANIM_FRAME_MS` | 絵の切り替え間隔 | 250 ms（xneko は 125 ms） |
| `NEKO_*_MS` | 各状態の長さ | xneko の 2 倍（お座りから寝るまで約 10 秒） |
| `NEKO_SPEED_PX_PER_SEC` | 走る速さ | 128 px/秒（xneko と同じ） |
| `FRAME_MS` | 傾きの読み取り・位置の更新・画面の書き換えの周期 | 40 ms |
| `TILT_ON_DEG` / `TILT_OFF_DEG` | 傾いたとみなす角度 / 水平に戻ったとみなす角度 | 8° / 6° |
| `TILT_SWAP_XY` / `TILT_INVERT_X` / `TILT_INVERT_Y` | センサーの軸と画面の向きの対応 | 加速度の +X が画面の右、+Y が画面の上（推定） |
| `BUTTON_LONGPRESS_MS` | 長押しとみなす時間 | 1000 ms |
| `DEFAULT_INVERTED` | 保存データが無いときに白黒反転するか | true（反転） |

猫の走る向きが傾きと合わない場合は、`TILT_*` を変えてください。

## 出典

猫のビットマップ（`src/neko_bitmaps.h`）は、Masayuki Koba さんの xneko（[masayuki-koba/xneko](https://github.com/masayuki-koba/xneko) の `bitmaps/*.xbm`、32x32）を 1.5 倍の 48x48 に拡大し、C 配列に変換したものです。pico-neko と同じファイルを使っています。拡大は、ドット絵向けの Scale3x で 3 倍にして半分に縮小したあと、細線化で線を 1 ピクセルの太さに戻しています。目や鼻のような孤立した点は、消えないように単純拡大したものを重ねて残しています。xneko は原作者により Public Domain Software として公開されており、README と xneko.c に「転載・改良は自由に行って下さい」と明記されています。

猫の状態遷移と 8 方向の判定は、xneko.c の処理をもとにしています。

## ライセンス

Copyright 2026 Hiroaki SHIBUKI

このプロジェクトは [Apache License 2.0](LICENSE) で公開しています。猫の絵の元データ（xneko のビットマップ）は Public Domain です（「出典」を参照）。
