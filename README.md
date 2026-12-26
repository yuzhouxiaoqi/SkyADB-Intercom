# SkyADB 实时对讲版（魔改）

基于原版 SkyADB 魔改，支持高画质推流、文件管理、快速任务管理、摄像头推流与实时对讲。

> 本仓库是 [sky22333/skyadb](https://github.com/sky22333/skyadb) 的非官方魔改分支，遵循 GPL-3.0 开源，修改部分同样开源。

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| `SkyADB-实时对讲版.apk` | 已签名的可安装包（Release APK） |
| `SkyADB-source-v101356.zip` | 本版本完整源码压缩包（可离线构建） |
| `LICENSE` | GNU GPL-3.0 全文 |

当前版本：`versionCode 101356` / `versionName 10.1356`，包名 `com.sky22333.skyadb`。

## 功能列表

- 高帧率/高码率推流（4K/2K、120/60fps、H.265）
- 关闭音频采集防目标静音
- 文件拉取/批量/后台传
- 快速任务管理器（OOMadj、nice、线程、Binder、网络监控）
- 摄像头推流与前后置切换
- 实时对讲桥接（AudioTrack 播放代理，只放音不录音、不弹界面）
- 定位桥（独立 APK 或 shell 直推两种取点方式，1 秒定位间隔，2 秒无响应自动重启服务）
- 镜像/摄像头参数带「原生」档（不设上限，设备能跑多少用多少）与实测能力面板

## 实时对讲的实现与组件

手机端录音 → ADB shell 内 `app_process` 播放，但 shell 进程里的 `PlayerBase` 没有有效 `Context`，`AudioTrack` 直接播放会失败。因此做了两条链路：

1. **shell 直推（默认）**：把 `assets/voice/skyadb-voice-v1.dex` 推到 `/data/local/tmp/`，用
   `CLASSPATH=... app_process / com.sky22333.voice.VoiceServer <socket> <rate>` 起进程。
2. **桥接 APK 代理（兜底）**：直推失败时**弹窗询问用户确认**，确认后把 `assets/voice/skyadb-voice-bridge.apk`
   装到被控端，由桥接 App 的 `AudioTrack` 放音。取消则不写设备。

包内组件名（与控制端常量一致，可自行 `aapt dump badging` 核对）：

| 项 | 值 |
| --- | --- |
| 桥接包名 | `com.sky22333.voicebridge` |
| 桥接服务 | `com.sky22333.voicebridge/.VoiceService` |
| 桥接 APK（assets 内） | `assets/voice/skyadb-voice-bridge.apk`（12 687 B，minSdk 26 / targetSdk 29，`foregroundServiceType=mediaPlayback`，`exported=true`） |
| 设备端 dex | `assets/voice/skyadb-voice-v1.dex` → `/data/local/tmp/skyadb-voice-v1.dex` |
| 设备端主类 | `com.sky22333.voice.VoiceServer` |
| 采样率 / 帧长 | 16 000 Hz / 20 ms |
| 定位桥 assets | `assets/loc/skyadb-loc-bridge.apk`（+ `assets/loc/skyadb-loc-v1.dex`） |

## 环境要求

- **Android 10 / API 29** 及以上最稳（对讲桥 `targetSdk 29`，「无线调试」配对需要 Android 11+）；
  主 App `minSdkVersion 24`，Android 7.0+ 可以安装，但低版本只能用 USB/OTG 链路。
- ADB / 无线调试（USB 调试或「无线调试」配对）；
- 跨网络远控需自行准备 Tailscale 等组网（本仓库不含任何中转服务器、Token 或内网地址）。

## 安装与运行

1. 安装 `SkyADB-实时对讲版.apk`（固定 keystore 签名，可直接覆盖升级旧版本，无需卸载）。
2. 目标机开启「开发者选项 → USB 调试」或「无线调试」，用 App 连接目标端。
3. 需要远控时先组网（如 Tailscale），在 App 里填目标 IP + 端口连接。
4. 打开「实时对讲」，选麦克风输入 → 开始。若 shell 直推起不来，按弹窗确认安装桥接 APK
   （`com.sky22333.voicebridge`），装完重试即可；组件名与上表一致，不会装错。

## 构建源码

```bash
unzip SkyADB-source-v101356.zip -d skyadb && cd skyadb
# 需要 JDK 17+（本项目用 JDK 21）、Android SDK Platform 37 / Build-Tools 37.0.0
echo "sdk.dir=/path/to/android-sdk" > local.properties
./gradlew :app:assembleRelease
```

`src-extra/` 里是主工程 assets 中预编译产物的**源码**，方便审计与复现：

- `VoiceServer.java` —— shell/app_process 端播放器（`com.sky22333.voice`）
- `LocationBridge.java` —— shell 端定位桥（`com.sky22333.loc`）
- `bridges/voicebridge/` —— 对讲桥 App 源码 + 清单（`com.sky22333.voicebridge`）
- `bridges/locbridge/` —— 定位桥 App 源码 + 清单（`com.sky22333.locbridge`）

## 已知限制与避坑

- **shell 下 `app_process` 的 `AudioTrack` `PlayerBase` 无有效 `Context`**：直接播放会 NPE / E_NOCONTEXT，
  必须走桥接 App 代理，这是本版本加「确认后装桥接 APK」分支的原因。
- **部分机型 RAW 拍照被 shell uid 2000 拒绝**：系统权限限制，不是 App bug；换 JPEG/常规模式。
- **vivo 关联启动/省电策略可能杀后台**：需在 i管家 → 权限管理 → 自启动/关联启动里给主 App 和
  `com.sky22333.voicebridge` 放行，并允许后台高耗电。
- **4K/120fps 发热降频/OOM 风险**：高码率长时间推流会触发温控降频，严重时被 LMK 杀掉；建议先用
  「原生」档下的实测面板看设备上限，再按需降档。
- **定位桥**：2 秒内没有回调会判定通道卡死并自动重启服务（页面会打出重启次数，不是假状态）。

## 安全与合规

- 仅用于**自有设备调试与学习**。
- 禁止用于公网攻击、盗刷、黑产工具或任何侵犯他人设备与隐私的场景。
- 本仓库**不包含**任何 Token、私钥、keystore、签名口令、内网 IP 或中转服务器地址；
  `local.properties`、`*.jks`、`*.keystore` 已在 `.gitignore` 中排除。

## 开源协议

- 本项目以 **GNU GPL-3.0** 发布，全文见 [LICENSE](LICENSE)。
- 原版 SkyADB 本身即为 GPL-3.0（`Copyright (C) 2026 github.com/sky22333`），本仓库的修改部分
  （实时对讲桥接、定位桥、「原生」档与实测能力面板、关闭音频采集等）同样以 GPL-3.0 开源。
- 可自由使用、修改、再分发；分发衍生作品时必须同样开源并提供完整源码（含本仓库的修改）。

## 致谢与来源

- 上游项目：[sky22333/skyadb](https://github.com/sky22333/skyadb)
- 推流内核参考：[Genymobile/scrcpy](https://github.com/Genymobile/scrcpy)
- 感谢上游作者与所有提交者。
