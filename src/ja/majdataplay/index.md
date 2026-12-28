# MajdataPlay

::: warning

- MajdataPlay で maimai の公式譜面をプレイすることは推奨しません。アーケードゲームを応援してください。
- 他のソフトウェアで録画した動画を MajdataPlay のプレイ動画として表記しないでください。実際に MajdataPlay で録画した動画の共有は歓迎します。
- 本ソフトウェアは無料のオープンソースソフトウェアです。開発者は一切の保証を行いません。
:::

## オープンソース

<a href="https://github.com/LingFeng-bbben/MajdataPlay"><img class="repo-card" src="/assets/repo-cards/majdataplay.png" alt="MajdataPlay のリポジトリカード" width="360" loading="lazy"></a>

## 対応システム

| OS | 状況 | 最低バージョン | アーキテクチャ |
| --- | --- | --- | --- |
| [Windows](/ja/majdataplay/install#windows) | 対応 | — | x64 |
| [Linux](/ja/majdataplay/install#linux) | 一部対応 | — | x64 |
| [macOS](/ja/majdataplay/install#macos) | 対応 | macOS 12 | ARM64 |
| [Android](/ja/majdataplay/install#android) | 対応 | Android 7.1 | ARM64、ARMv7 |
| [iOS](/ja/majdataplay/install#ios) | 対応 | iOS 15 | ARM64 |
| [OpenHarmony](https://github.com/TeamMajdata/MajdataPlay/tree/platform/OpenHarmony) | 開発中 | 5.0.1 (API 13) | ARM64 |

OpenHarmony 版はまだリリースされていません。[Tuanjie エンジンで自分でビルド](https://github.com/TeamMajdata/MajdataPlay/blob/platform/OpenHarmony/Doc/Tuanjie_guide.md)する必要があります（手順は中国語）。

### 機能の対応状況

✅ 対応　⚠️ 制限あり、または十分にテストされていない　❌ 非対応

| 機能 | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| ローカル譜面 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [オンライン機能](/ja/majdataplay/configuration/online) | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| `.zip` / `.adx` を開いて譜面をインポート | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| xxlb（小小蓝白）の Live2D | ✅ | ✅ | ✅ | ⚠️ | ✅ | ⚠️ |
| タッチスクリーン | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| マウス | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| キーボード | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| ゲームパッド | ❌ | ❌ | ❌ | ✅ | ✅ | ⚠️ |
| シリアル接続のタッチパネル / LED、HID ボタンリング | ✅ | ⚠️ | ⚠️ | ❌ | ❌ | ❌ |
| Dao コントローラー | ✅ | ⚠️ | ✅ | ❌ | ❌ | ❌ |
| Nov コントローラーのタッチパネル、NPro コントローラー | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [外部 IO マネージャー](/ja/majdataplay/development/external-io-manager) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| WASAPI / ASIO | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| FFmpeg [録画](/ja/majdataplay/feature/record) | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ |
| OBS 録画 | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| 全画面、解像度の設定 | ✅ | ❌ | ⚠️ | — | — | — |
| 排他フルスクリーン、常に最前面 | ✅ | ❌ | ❌ | — | — | — |

- Linux では[デバイスの権限](/ja/majdataplay/configuration/external_device#linux-の権限)の設定が必要です。Linux と macOS では[シリアルポート](/ja/majdataplay/configuration/external_device#%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%83%9B%E3%82%9A%E3%83%BC%E3%83%88)の手動指定が必要な場合があります。
- macOS の解像度設定はウィンドウモードでのみ有効です。
- 32 ビット版 Android では Live2D は表示されません。
- OpenHarmony の音声出力は OHAudio を使用し、プロキシ設定は反映されません。

### 音声・動画形式

次の形式はすべての OS で再生できます。

- 音声：`.mp3`、`.ogg` (Vorbis)、`.opus`、`.aac`、`.wav`
- 動画：`.mp4`、`.webm`、`.mkv`、`.mov`

### 音声のデコード対応

✅ ゲーム内蔵のデコーダーを使用　🔷 システムのデコーダーを使用

| コーデック | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| MP3 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Vorbis | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Opus | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| AAC | ✅ | ✅ | 🔷 | ✅ | 🔷 | ✅ |
| WAV (PCM) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

- Windows で内蔵のデコーダーを利用できない場合、AAC はシステムのデコーダーで再生します。
- [オーディオバックエンド](/ja/majdataplay/configuration/configuration#audio-%E2%80%94-%E3%82%AA%E3%83%BC%E3%83%86%E3%82%99%E3%82%A3%E3%82%AA%E8%A8%AD%E5%AE%9A)を `Unity` に設定した場合、Opus と AAC には対応しません。

### 動画のデコード対応

✅ ハードウェアデコード対応　⚠️ ハードウェアデコードは十分にテストされていない（ソフトウェアデコードは可能）　🔵 ソフトウェアデコードのみ

| コーデック | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| H.264 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| H.265 (HEVC) | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| VP9 | ✅ | ✅ | ✅ | ✅ | ⚠️ | 🔵 |
| AV1 | ✅ | ✅ | ✅ | ✅ | ✅ | 🔵 |
| VP8 | 🔵 | ✅ | 🔵 | ✅ | 🔵 | 🔵 |
| MPEG-4 Part 2 | 🔵 | ✅ | ✅ | ✅ | ✅ | 🔵 |
| MPEG-2 | ✅ | ✅ | ✅ | ✅ | ✅ | 🔵 |
| H.266 (VVC) | 🔵 | 🔵 | 🔵 | 🔵 | 🔵 | 🔵 |

- ハードウェアデコードの可否は GPU、ドライバー、OS のバージョンにも依存します。利用できない場合は自動的にソフトウェアデコードに切り替わります。
- [デコード設定](/ja/majdataplay/configuration/configuration#decoding-%E2%80%94-%E3%83%86%E3%82%99%E3%82%B3%E3%83%BC%E3%83%88%E3%82%99%E8%A8%AD%E5%AE%9A)でソフトウェアデコードに変更できます。
- ソフトウェアデコードできるその他の形式は[全一覧](https://github.com/TeamMajdata/MajFFmpeg/blob/65cb9f16285460d0f34eedef246c8223f76563ff/Tools~/FFmpeg/CODEC-SUPPORT.md)（中国語）を参照してください。

### 録画のハードウェアエンコード

| OS | エンコーダー |
| --- | --- |
| Windows | NVENC、AMF、QSV |
| Linux | NVENC、VAAPI、QSV |
| macOS | VideoToolbox (H.264) |
| Android | MediaCodec。Android 10 以降が必要、ソフトウェアエンコード非対応 |
| iOS | VideoToolbox (H.264、HEVC) |
| OpenHarmony | OHCodec (H.264、HEVC) |

## プライバシーポリシー

[プライバシーポリシーを読む](/ja/majdataplay/privacy_policy)
