# MajdataPlay

::: warning

- 我们不提倡使用 MajdataPlay 游玩 Maimai 官方谱面，请支持街机游戏
- 请勿将其他软件的游玩视频标为 MajdataPlay，欢迎你分享真 MajdataPlay 的游玩视频！
- 本软件为全开源免费软件，开发者不做任何保证
:::

## 开源

<a href="https://github.com/LingFeng-bbben/MajdataPlay"><img class="repo-card" src="/assets/repo-cards/majdataplay.png" alt="Readme Card" width="360" loading="lazy"></a>

## 系统支持

| 系统 | 状态 | 最低版本 | 架构 |
| --- | --- | --- | --- |
| [Windows](/majdataplay/install#windows) | 支持 | — | x64 |
| [Linux](/majdataplay/install#linux) | 部分支持 | — | x64 |
| [macOS](/majdataplay/install#macos) | 支持 | macOS 12 | ARM64 |
| [Android](/majdataplay/install#android) | 支持 | Android 7.1 | ARM64、ARMv7 |
| [iOS](/majdataplay/install#ios) | 支持 | iOS 15 | ARM64 |
| [开源鸿蒙 (OpenHarmony)](https://github.com/TeamMajdata/MajdataPlay/tree/platform/OpenHarmony) | 开发中 | 5.0.1 (API 13) | ARM64 |

开源鸿蒙版暂无发布构建，需要[使用团结引擎自行编译](https://github.com/TeamMajdata/MajdataPlay/blob/platform/OpenHarmony/Doc/Tuanjie_guide.md)。

### 功能支持

✅ 支持　⚠️ 有限制或未充分测试　❌ 不支持

| 功能 | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| 本地谱面 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [联网](/majdataplay/configuration/online) | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| 打开 `.zip` / `.adx` 导入谱面 | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| 小小蓝白 Live2D | ✅ | ✅ | ✅ | ⚠️ | ✅ | ⚠️ |
| 触摸屏 | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| 鼠标 | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| 键盘 | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| 手柄 | ❌ | ❌ | ❌ | ✅ | ✅ | ⚠️ |
| 串口触摸屏 / LED、HID 按键圈 | ✅ | ⚠️ | ⚠️ | ❌ | ❌ | ❌ |
| Dao 台 | ✅ | ⚠️ | ✅ | ❌ | ❌ | ❌ |
| Nov 台触摸屏、NPro 台 | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [外部 IO 管理器](/majdataplay/development/external-io-manager) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| WASAPI / ASIO | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| FFmpeg [录制](/majdataplay/feature/record) | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ |
| OBS 录制 | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| 全屏、分辨率设置 | ✅ | ❌ | ⚠️ | — | — | — |
| 独占全屏、窗口置顶 | ✅ | ❌ | ❌ | — | — | — |

- Linux 需要配置[设备权限](/majdataplay/configuration/external_device#linux-权限)；Linux 和 macOS 可能需要手动指定[串口](/majdataplay/configuration/external_device#串口)。
- macOS 的分辨率设置仅在窗口模式下生效。
- 32 位 Android 不显示 Live2D。
- 开源鸿蒙使用 OHAudio 输出音频，代理设置不生效。

### 音视频格式

以下格式在所有系统上均可播放：

- 音频：`.mp3`、`.ogg` (Vorbis)、`.opus`、`.aac`、`.wav`
- 视频：`.mp4`、`.webm`、`.mkv`、`.mov`

### 音频解码能力

✅ 使用游戏自带的解码器　🔷 使用系统解码器

| 编码格式 | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| MP3 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Vorbis | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Opus | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| AAC | ✅ | ✅ | 🔷 | ✅ | 🔷 | ✅ |
| WAV (PCM) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

- Windows 自带的 AAC 解码器不可用时，改用系统解码器。
- [音频后端](/majdataplay/configuration/configuration#audio-——-音频设定)设为 `Unity` 时，不支持 Opus 和 AAC。

### 视频解码能力

✅ 支持硬件解码　⚠️ 硬件解码未充分测试，可软件解码　🔵 不支持硬件解码，仅软件解码

| 编码格式 | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| H.264 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| H.265 (HEVC) | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| VP9 | ✅ | ✅ | ✅ | ✅ | ⚠️ | 🔵 |
| AV1 | ✅ | ✅ | ✅ | ✅ | ✅ | 🔵 |
| VP8 | 🔵 | ✅ | 🔵 | ✅ | 🔵 | 🔵 |
| MPEG-4 Part 2 | 🔵 | ✅ | ✅ | ✅ | ✅ | 🔵 |
| MPEG-2 | ✅ | ✅ | ✅ | ✅ | ✅ | 🔵 |
| H.266 (VVC) | 🔵 | 🔵 | 🔵 | 🔵 | 🔵 | 🔵 |

- 能否硬件解码还取决于显卡、驱动和系统版本，不可用时自动改用软件解码。
- 可在[解码设定](/majdataplay/configuration/configuration#decoding-——-解码设定)中改为软件解码。
- 其他可软件解码的格式见[完整列表](https://github.com/TeamMajdata/MajFFmpeg/blob/65cb9f16285460d0f34eedef246c8223f76563ff/Tools~/FFmpeg/CODEC-SUPPORT.md)。

### 音频编码能力

FFmpeg 录制的音轨固定为 AAC，所有系统均使用游戏自带的 `aac` 软件编码器，立体声码率为 320 kbps。

### 视频编码能力

以下为 FFmpeg 录制可用的编码格式，可在[编码设定](/majdataplay/configuration/configuration#encoding-——-编码设定)中选择。

✅ 支持硬件编码　⚠️ 硬件编码未充分测试　🔵 仅软件编码　❌ 不支持

| 编码格式 | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| H.264 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| H.265 (HEVC) | ✅ | ✅ | 🔵 | ✅ | ✅ | ⚠️ |
| VP9 | ✅ | ✅ | 🔵 | ✅ | 🔵 | 🔵 |
| AV1 | ✅ | ✅ | 🔵 | ✅ | 🔵 | 🔵 |
| MPEG-4 Part 2 | 🔵 | 🔵 | 🔵 | ❌ | 🔵 | 🔵 |

硬件编码器：

| 系统 | 编码器 | 编码格式 |
| --- | --- | --- |
| Windows | NVENC | H.264、H.265、AV1 |
| Windows | AMF | H.264、H.265、AV1 |
| Windows | QSV | H.264、H.265、VP9、AV1 |
| Linux | NVENC | H.264、H.265、AV1 |
| Linux | VAAPI | H.264、H.265、VP9、AV1 |
| Linux | QSV | H.264、H.265、VP9、AV1 |
| macOS | VideoToolbox | H.264 |
| Android | MediaCodec | H.264、H.265、VP9、AV1 |
| iOS | VideoToolbox | H.264、H.265 |
| OpenHarmony | OHCodec | H.264、H.265 |

软件编码器：`libx264` (H.264)、`libx265` (H.265)、`libvpx-vp9` (VP9)、`libaom-av1` (AV1)、`mpeg4` (MPEG-4 Part 2)

- 能否硬件编码还取决于显卡、驱动和系统版本，不可用时自动改用软件编码。
- Android 仅支持硬件编码，需要 Android 10 及以上。

## 隐私政策

[隐私政策](/majdataplay/privacy_policy)
