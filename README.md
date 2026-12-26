# SkyADB 实时对讲版（魔改）

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/yuzhouxiaoqi/SkyADB-Intercom?label=release)](https://github.com/yuzhouxiaoqi/SkyADB-Intercom/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/yuzhouxiaoqi/SkyADB-Intercom/total)](https://github.com/yuzhouxiaoqi/SkyADB-Intercom/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?logo=android&logoColor=white)](#环境要求)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)](#)

把一台安卓手机变成另一台安卓手机的远控台：投屏、镜像声音、摄像头推流、文件、任务监控、实时对讲、定位，全在手机上完成，不需要电脑、不需要 root。

> 基于 [sky22333/skyadb](https://github.com/sky22333/skyadb) 魔改，遵循 GPL-3.0，修改部分同样开源。

**[⬇ 下载最新版](https://github.com/yuzhouxiaoqi/SkyADB-Intercom/releases/latest)**

---

## 对比

scrcpy 是成熟优秀的 PC 投屏控制工具；原版 SkyADB 是手机端 ADB 管理工具，内置屏幕镜像。下表只区分场景与内置附加能力，不做优劣评判。

| 对比项 | scrcpy | 原版 SkyADB | 本魔改版（实时对讲版） |
| --- | --- | --- | --- |
| 主控运行载体 | Windows / Linux / macOS 电脑，命令行为主 | Android 手机 | Android 手机，纯手机对手机，不需要电脑 |
| 镜像声音 | 可采集音频；未加 `--audio-dup` 时设备自身会没声，需手动选参数避开 | 镜像无声音相关开关，无法控制被控端是否静音 | **独立镜像声音开关：关掉采集后被控端照常外放，不会被静音**，与对讲链路互不影响 |
| 双向对讲 | 支持采麦克风，但没有对讲代理兜底流程 | 无 | 双向实时对讲；shell 链路失败可弹窗确认装独立 App 代理兜底 |
| 视频参数 | 命令行自定义码率、帧率、编码 | 镜像画质预设档位 | 新增「**原生**」档：取设备真实上限，音频/码率/帧率/分辨率都有，面板展示实测规格 |
| 文件传输 | PC 拖拽推送，面向电脑工作流 | 目录浏览、单文件上传/下载 | 批量拉取、后台续传，退出页面不断传 |
| 进程监控 | 无内置进程面板 | 应用列表与启停，无进程级数据 | 任务管理器：OOMadj、nice、线程、Binder、网络实时监控 |
| 摄像头推流 | Android 12+ 支持摄像头镜像 | 无 | 支持摄像头推流、前后置切换 |
| 实时定位 | 无 | 无 | 内置定位桥，多 Provider 降级，超 2 秒无响应自动重启服务 |

## 功能

- **高帧率/高码率推流**：4K/2K、120/60fps、H.265，音频/码率/帧率/分辨率均有「原生」档（不设上限，设备能跑多少用多少）
- **镜像声音开关**：关掉后不抢被控端音路，防止目标机被静音
- **实时对讲**：手机录音 → 被控端播放（AudioTrack 代理，只放音不录音、不弹界面）
- **摄像头推流 + 前后置切换**
- **快速任务管理器**：OOMadj、nice、线程数、Binder、网络实时监控
- **文件拉取/批量/后台传**
- **定位桥**：1 秒间隔取点，超时自动重启（页面显示重启次数，不给你假状态），取点方式二选一（装 APK 或 shell 直推）

## 实时对讲是怎么跑通的

shell 里用 `app_process` 起播放器时，`AudioTrack` 的 `PlayerBase` 拿不到有效 `Context`，直接播放必挂。所以做了两条链路：

1. **shell 直推（默认）**：把 `assets/voice/skyadb-voice-v1.dex` 推到 `/data/local/tmp/`，用
   `CLASSPATH=... app_process / com.sky22333.voice.VoiceServer <socket> <rate>` 起进程
2. **桥接 APK 兜底**：直推失败时**弹窗让你确认**，确认后才把 `assets/voice/skyadb-voice-bridge.apk` 装到被控端；取消就不动设备

包内组件名（可自行 `aapt dump badging` 核对，与控制端常量一致）：

| 项 | 值 |
| --- | --- |
| 桥接包名 | `com.sky22333.voicebridge` |
| 桥接服务 | `com.sky22333.voicebridge/.VoiceService` |
| 桥接 APK | `assets/voice/skyadb-voice-bridge.apk`（12 687 B，minSdk 26 / targetSdk 29，`foregroundServiceType=mediaPlayback`，`exported=true`） |
| 设备端 dex | `assets/voice/skyadb-voice-v1.dex` → `/data/local/tmp/skyadb-voice-v1.dex` |
| 设备端主类 | `com.sky22333.voice.VoiceServer` |
| 采样率 / 帧长 | 16 000 Hz / 20 ms |
| 定位桥 assets | `assets/loc/skyadb-loc-bridge.apk`（+ `assets/loc/skyadb-loc-v1.dex`） |

## 安装

1. 下载 [最新 Release](https://github.com/yuzhouxiaoqi/SkyADB-Intercom/releases/latest) 里的 `SkyADB-v101356-intercom.apk`
2. 直接装。签名固定，以后升级可**覆盖安装**，不用先卸载
3. 目标机开 USB 调试或「无线调试」就能用；要跨网络就先自己组网（如 Tailscale）

当前版本：`versionCode 101356` / `versionName 10.1356` / 包名 `com.sky22333.skyadb`
SHA-256：`4b3433cfa1c4943a129d7174d1934da17395768947fd83b0aeae079d8694b7ad`

## 环境要求

- **Android 10 / API 29** 及以上最稳（对讲桥 `targetSdk 29`，「无线调试」配对需 Android 11+）；
  主 App `minSdkVersion 24`，Android 7.0+ 能装，但低版本只能用 USB/OTG
- ADB / 无线调试（USB 调试或「无线调试」配对）
- 跨网络远控需自行准备 Tailscale 等组网（本仓库不含中转服务器、Token、内网地址）

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| `SkyADB-实时对讲版.apk` | 已签名的可安装包 |
| `SkyADB-source-v101356.zip` | 本版本完整源码（可离线构建） |
| `LICENSE` | GNU GPL-3.0 全文 |

## 构建

```bash
unzip SkyADB-source-v101356.zip -d skyadb && cd skyadb
# 需要 JDK 17+（本项目用 JDK 21）、Android SDK Platform 37 / Build-Tools 37.0.0
echo "sdk.dir=/path/to/android-sdk" > local.properties
./gradlew :app:assembleRelease
```

`src-extra/` 是主工程 assets 里预编译产物的**源码**，方便审计与复现：

- `VoiceServer.java` —— shell/app_process 端播放器（`com.sky22333.voice`）
- `LocationBridge.java` —— shell 端定位桥（`com.sky22333.loc`）
- `bridges/voicebridge/` —— 对讲桥 App 源码 + 清单
- `bridges/locbridge/` —— 定位桥 App 源码 + 清单

## 已知限制与避坑

- **shell 下 `app_process` 的 `AudioTrack` `PlayerBase` 无有效 `Context`**：直接播会 NPE / E_NOCONTEXT，必须走桥接 App —— 这就是加「确认后装桥接 APK」分支的原因
- **部分机型 RAW 拍照被 shell uid 2000 拒绝**：系统权限限制，不是 bug，换 JPEG/常规模式
- **vivo 关联启动/省电策略可能杀后台**：i管家 → 权限管理 → 自启动/关联启动，给主 App 和 `com.sky22333.voicebridge` 放行，并允许后台高耗电
- **4K/120fps 发热降频/OOM**：长时间高码率推流会温控降频、严重时被 LMK 杀；先用「原生」档下的实测面板看设备上限再降档
- 若你用的是被魔改过的 ROM，ADB 授权弹窗可能不弹或自动拒绝，先在开发者选项里清掉旧授权重试

## FAQ

**要不要 root？** 不要。走 ADB 授权。
**能控 iPhone 吗？** 不能，对端必须是支持 ADB 的安卓设备。
**为什么别人能 4K 我不能？** 看编码器与散热，App 里的实测面板会告诉你这台机器的真实上限。
**会偷偷传数据吗？** 代码全在仓库里，无中转服务器，无统计上报。

## English

SkyADB Intercom is a modded fork of [skyadb](https://github.com/sky22333/skyadb): control one Android phone from another over ADB — screen mirroring up to 4K/120fps H.265, **an audio switch that keeps the target device audible** (no forced mute), camera streaming, batch/background file transfer, a task manager (OOMadj/nice/threads/binder/network), two-way audio intercom with a bridge-APK fallback, and a location bridge. No PC, no root. GPL-3.0, full source included.

## 安全与合规

- 仅用于**自有设备调试与学习**
- 禁止用于公网攻击、盗刷、黑产工具或侵犯他人设备与隐私的场景
- 本仓库**不含**任何 Token、私钥、keystore、签名口令、内网 IP 或中转服务器地址；`local.properties`、`*.jks`、`*.keystore` 已在 `.gitignore` 排除

## 开源协议

- **GNU GPL-3.0**，全文见 [LICENSE](LICENSE)
- 原版 SkyADB 本身即 GPL-3.0（`Copyright (C) 2026 github.com/sky22333`），本仓库修改部分（实时对讲桥接、定位桥、「原生」档与实测面板、镜像声音开关等）同样以 GPL-3.0 开源
- 可自由使用、修改、再分发；分发衍生作品必须同样开源并提供完整源码（含本仓库修改）

## 致谢

- 上游：[sky22333/skyadb](https://github.com/sky22333/skyadb)
- 推流内核参考：[Genymobile/scrcpy](https://github.com/Genymobile/scrcpy)
- 感谢上游作者与所有提交者

---

如果本项目对你的调试、玩机工作有帮助，可以点个 Star 支持项目持续迭代。
