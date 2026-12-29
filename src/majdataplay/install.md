# 安装

::: warning Linux / macOS 需要测试者
Linux 和 macOS 版的玩家很少，测试覆盖也有限：Linux 目前为**部分支持**，macOS 目前只完整测试过 DAO 设备。我们非常需要有人帮忙测试。如果你愿意，请在 [Issues](https://github.com/LingFeng-bbben/MajdataPlay/issues) 反馈系统版本、设备型号、复现步骤和 `Logs/` 日志。
:::

## Windows

### 使用 Majplay-update-cli

Majplay-update-cli 是 MajdataPlay 的 Windows 下载与更新工具，支持稳定版和 Nightly、系统代理和 GitHub 镜像，并会在更新完成后自动启动游戏。

<Links
  :items="[
    {
      image: 'https://github.githubassets.com/assets/pinned-octocat-093da3e6fa40.svg',
      name: 'Majplay-update-cli',
      desc: '推荐的 Windows 下载 / 更新方式',
      link: 'https://github.com/TeamMajdata/Majplay-update-cli',
      linkText: '前往 GitHub 仓库'
    }
  ]"
/>

使用方式：

1. 从仓库获取 `Update-MajdataPlay.ps1` 和 `Start-MajdataPlay-Updater.cmd`。
2. 将文件放在任意可写目录，双击 `Start-MajdataPlay-Updater.cmd`。
3. 首次运行选择稳定版或 Nightly；游戏会安装到脚本目录下的 `MajdataPlay` 文件夹。
4. 之后再运行会检查更新并启动游戏。

默认保留 `StreamingAssets` 中已有的自定义皮肤、音效和谱面资源。完整参数和说明见 [仓库 README](https://github.com/TeamMajdata/Majplay-update-cli#readme)。

### 使用 RhythmHub

RhythmHub 是 MajdataPlay 的桌面启动器，可通过启动器下载、更新并启动游戏。

<Links
  :grid="2"
  :items="[
    {
      image: 'https://rhythmhub.sparkbarry.com/favicon.ico',
      name: 'RhythmHub',
      desc: '下载桌面启动器',
      link: 'https://rhythmhub.sparkbarry.com/en/',
      linkText: '打开 RhythmHub'
    },
    {
      image: 'https://github.githubassets.com/assets/pinned-octocat-093da3e6fa40.svg',
      name: 'RhythmHub GitHub',
      desc: '源代码与 Release',
      link: 'https://github.com/sparkbarry/RhythmHub',
      linkText: '前往 GitHub 仓库'
    }
  ]"
/>

### 直接下载

稳定版建议使用上面的 Majplay-update-cli 自动安装与更新。若只需要手动获取 Nightly：

<Links
  :items="[
    {
      image: 'https://github.githubassets.com/assets/pinned-octocat-093da3e6fa40.svg',
      name: 'Nightly Build',
      desc: '测试版',
      link: 'https://github.com/LingFeng-bbben/MajdataPlay/releases/tag/nightly',
      linkText: '前往 GitHub Release 页面'
    }
  ]"
/>

## Linux

Linux 版目前以 Nightly 构建分发，官方没有提供安装器。目前只提供 **x64** 构建：

1. 从 [Nightly Release](https://github.com/LingFeng-bbben/MajdataPlay/releases/tag/nightly) 下载 `MajdataPlay-StandaloneLinux64-nightly.zip`。
2. 解压到任意目录，并给主程序添加可执行权限：`chmod +x MajdataPlay`
3. 在解压目录中运行 `./MajdataPlay`。

Linux 版依赖当前发行版的图形与音频环境。如果无法启动，请附上终端输出和 `Logs/` 日志反馈。

## macOS

macOS 版目前只提供 **Apple Silicon (ARM64)** 构建，推荐通过 [RhythmHub](https://rhythmhub.sparkbarry.com/en/) 安装和更新；也可以从 [Nightly Release](https://github.com/LingFeng-bbben/MajdataPlay/releases/tag/nightly) 下载 `MajdataPlay-StandaloneOSX-nightly.zip` 手动解压。Intel Mac 暂不提供现成构建。

首次打开 `MajdataPlay.app` 时，如果 macOS 提示无法验证开发者，请右键选择“打开”，或前往“系统设置 > 隐私与安全性”允许运行。

## iOS

iOS 分为稳定版和测试版, 其中测试版有 TestFlight 和 .ipa 文件, 稳定版有 App Store(国区也有)

<Links
  :grid="3"
  :items="[
    {
      image: 'https://testflight.apple.com/images/testflight-iOS-400x400_1x_40.png',
      name: 'TestFlight',
      desc: '要加入测试, 请先在 iPhone 或 iPad上安装 TestFlight, 然后打开链接.',
      link: 'https://testflight.apple.com/join/PwxCNk5n',
      linkText: '点击加入测试'
    },
    {
      image: 'https://apps.apple.com/assets/favicon/favicon-180.png',
      name: 'App Store',
      desc: '稳定版, 但也许比测试版更不稳定',
      link: 'https://apps.apple.com/app/majdataplay/id6760295251',
      linkText: '在 App Store 上获取'
    },
    {
      image: 'https://github.githubassets.com/assets/pinned-octocat-093da3e6fa40.svg',
      name: 'Nightly Build',
      desc: '需要自签的 ipa 文件, 现在应该用不上了',
      link: 'https://github.com/LingFeng-bbben/MajdataPlay/releases/tag/nightly',
      linkText: '前往 GitHub Release 页面'
    }
  ]"
/>

## Android

安卓分为稳定版和测试版

<Links
  :grid="2"
  :items="[
    {
      image: 'https://www.gstatic.com/android/market_images/web/favicon_v3.ico',
      name: 'Play 商店',
      desc: '稳定版.',
      link: 'https://play.google.com/store/apps/details?id=net.majdata.majdataplay',
      linkText: '立刻获取'
    },
    {
      image: 'https://github.githubassets.com/assets/pinned-octocat-093da3e6fa40.svg',
      name: 'Nightly Build',
      desc: 'apk 文件, 需要匠心手动安装',
      link: 'https://github.com/LingFeng-bbben/MajdataPlay/releases/tag/nightly',
      linkText: '前往 GitHub Release 页面'
    }
  ]"
/>

## 开源鸿蒙 (OpenHarmony) {#openharmony}

[下载 ARM64 测试包（.hap）](https://github.com/TeamMajdata/MajdataPlay/releases/download/openharmony-nightly/MajdataPlay-OpenHarmony-arm64-nightly.hap)，适用于 OpenHarmony 5.0.1（API 13）及以上版本。

[OpenHarmony Nightly](https://github.com/TeamMajdata/MajdataPlay/releases/tag/openharmony-nightly) 独立于其他平台的 Nightly。推送到 [`platform/OpenHarmony`](https://github.com/TeamMajdata/MajdataPlay/tree/platform/OpenHarmony) 分支的代码通过测试并成功构建后，发布页会更新为新的 HAP。

测试包使用团结引擎的开发签名，部分设备可能拒绝安装。需要自行签名时，请参考[团结引擎编译指南](https://github.com/TeamMajdata/MajdataPlay/blob/platform/OpenHarmony/Doc/Tuanjie_guide.md)。
