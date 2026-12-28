# MajdataPlay

::: warning

- We discourage using MajdataPlay to play official maimai charts. Please support the arcade game.
- Do not label videos recorded with other software as MajdataPlay footage. You are welcome to share videos genuinely recorded in MajdataPlay.
- This software is free and open source. Its developers provide no warranties.
:::

## Open source

<a href="https://github.com/LingFeng-bbben/MajdataPlay"><img class="repo-card" src="/assets/repo-cards/majdataplay.png" alt="MajdataPlay repository card" width="360" loading="lazy"></a>

## System support

| System | Status | Minimum version | Architecture |
| --- | --- | --- | --- |
| [Windows](/en/majdataplay/install#windows) | Supported | — | x64 |
| [Linux](/en/majdataplay/install#linux) | Partially supported | — | x64 |
| [macOS](/en/majdataplay/install#macos) | Supported | macOS 12 | ARM64 |
| [Android](/en/majdataplay/install#android) | Supported | Android 7.1 | ARM64, ARMv7 |
| [iOS](/en/majdataplay/install#ios) | Supported | iOS 15 | ARM64 |
| [OpenHarmony](https://github.com/TeamMajdata/MajdataPlay/tree/platform/OpenHarmony) | In development | 5.0.1 (API 13) | ARM64 |

There are no OpenHarmony releases yet. You need to [build it yourself with the Tuanjie engine](https://github.com/TeamMajdata/MajdataPlay/blob/platform/OpenHarmony/Doc/Tuanjie_guide.md) (guide in Chinese).

### Feature support

✅ Supported　⚠️ Limited or not fully tested　❌ Not supported

| Feature | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Local charts | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Online services](/en/majdataplay/configuration/online) | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| Open `.zip` / `.adx` files to import charts | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| xxlb Live2D | ✅ | ✅ | ✅ | ⚠️ | ✅ | ⚠️ |
| Touchscreen | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| Mouse | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Keyboard | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Gamepad | ❌ | ❌ | ❌ | ✅ | ✅ | ⚠️ |
| Serial touch panel / LED, HID button ring | ✅ | ⚠️ | ⚠️ | ❌ | ❌ | ❌ |
| Dao controller | ✅ | ⚠️ | ✅ | ❌ | ❌ | ❌ |
| Nov controller touch panel, NPro controller | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| [External IO manager](/en/majdataplay/development/external-io-manager) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| WASAPI / ASIO | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| FFmpeg [recording](/en/majdataplay/feature/record) | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ |
| OBS recording | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Fullscreen and resolution settings | ✅ | ❌ | ⚠️ | — | — | — |
| Exclusive fullscreen, always on top | ✅ | ❌ | ❌ | — | — | — |

- Linux requires [device permissions](/en/majdataplay/configuration/external_device#linux-permissions). On Linux and macOS, you may need to specify the [serial port](/en/majdataplay/configuration/external_device#serial-ports) manually.
- On macOS, the resolution setting only takes effect in windowed mode.
- Live2D is not shown on 32-bit Android.
- OpenHarmony outputs audio through OHAudio, and proxy settings have no effect.

### Audio and video formats

These formats play on every system:

- Audio: `.mp3`, `.ogg` (Vorbis), `.opus`, `.aac`, `.wav`
- Video: `.mp4`, `.webm`, `.mkv`, `.mov`

### Audio decoding

✅ Decoder included with the game　🔷 System decoder

| Codec | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| MP3 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Vorbis | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Opus | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| AAC | ✅ | ✅ | 🔷 | ✅ | 🔷 | ✅ |
| WAV (PCM) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

- On Windows, AAC uses the system decoder when the included decoder is unavailable.
- Opus and AAC are not supported when the [audio backend](/en/majdataplay/configuration/configuration#audio-—-audio-settings) is set to `Unity`.

### Video decoding

✅ Hardware decoding　⚠️ Hardware decoding not fully tested; software decoding works　🔵 Software decoding only

| Codec | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| H.264 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| H.265 (HEVC) | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| VP9 | ✅ | ✅ | ✅ | ✅ | ⚠️ | 🔵 |
| AV1 | ✅ | ✅ | ✅ | ✅ | ✅ | 🔵 |
| VP8 | 🔵 | ✅ | 🔵 | ✅ | 🔵 | 🔵 |
| MPEG-4 Part 2 | 🔵 | ✅ | ✅ | ✅ | ✅ | 🔵 |
| MPEG-2 | ✅ | ✅ | ✅ | ✅ | ✅ | 🔵 |
| H.266 (VVC) | 🔵 | 🔵 | 🔵 | 🔵 | 🔵 | 🔵 |

- Hardware decoding also depends on the GPU, driver and system version. When it is unavailable, the game switches to software decoding automatically.
- You can switch to software decoding in the [decoding settings](/en/majdataplay/configuration/configuration#decoding-—-decoding-settings).
- For other formats that can be decoded in software, see the [full list](https://github.com/TeamMajdata/MajFFmpeg/blob/65cb9f16285460d0f34eedef246c8223f76563ff/Tools~/FFmpeg/CODEC-SUPPORT.md) (in Chinese).

### Audio encoding

FFmpeg recordings always use AAC audio. Every system uses the `aac` software encoder included with the game, at 320 kbps for stereo.

### Video encoding

These codecs are available for FFmpeg recording. Choose one in the [encoding settings](/en/majdataplay/configuration/configuration#encoding-—-encoding-settings).

✅ Hardware encoding　⚠️ Hardware encoding not fully tested　🔵 Software encoding only　❌ Not supported

| Codec | Windows | Linux | macOS | Android | iOS | OpenHarmony |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| H.264 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| H.265 (HEVC) | ✅ | ✅ | 🔵 | ✅ | ✅ | ⚠️ |
| VP9 | ✅ | ✅ | 🔵 | ✅ | 🔵 | 🔵 |
| AV1 | ✅ | ✅ | 🔵 | ✅ | 🔵 | 🔵 |
| MPEG-4 Part 2 | 🔵 | 🔵 | 🔵 | ❌ | 🔵 | 🔵 |

Hardware encoders:

| System | Encoder | Codecs |
| --- | --- | --- |
| Windows | NVENC | H.264, H.265, AV1 |
| Windows | AMF | H.264, H.265, AV1 |
| Windows | QSV | H.264, H.265, VP9, AV1 |
| Linux | NVENC | H.264, H.265, AV1 |
| Linux | VAAPI | H.264, H.265, VP9, AV1 |
| Linux | QSV | H.264, H.265, VP9, AV1 |
| macOS | VideoToolbox | H.264 |
| Android | MediaCodec | H.264, H.265, VP9, AV1 |
| iOS | VideoToolbox | H.264, H.265 |
| OpenHarmony | OHCodec | H.264, H.265 |

Software encoders: `libx264` (H.264), `libx265` (H.265), `libvpx-vp9` (VP9), `libaom-av1` (AV1), `mpeg4` (MPEG-4 Part 2)

- Hardware encoding also depends on the GPU, driver and system version. When it is unavailable, the game switches to software encoding automatically.
- Android supports hardware encoding only and requires Android 10 or later.

## Privacy policy

[Read the privacy policy](/en/majdataplay/privacy_policy)
