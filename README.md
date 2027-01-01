# SkyADB 魔改版（v10.1377 · 系统监测 / 唤醒锁 / Doze）

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?logo=android&logoColor=white)](#环境要求)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)](#)
[![Version](https://img.shields.io/badge/version-10.1377%20(vc%20101377)-orange.svg)](#安装)
[![Platform](https://img.shields.io/badge/phone--to--phone-ADB%20over%20WiFi-2ea44f.svg)](#)

把一台安卓手机变成另一台安卓手机的远控台：投屏、镜像声音、摄像头推流、文件、任务监控、实时对讲、定位、系统全状态监测，全在手机上完成，不需要电脑、不需要 root。

> 基于 [sky22333/skyadb](https://github.com/sky22333/skyadb) 魔改，遵循 GPL-3.0，修改部分同样开源。

**仓库里有两个 APK：** 老的 `SkyADB-实时对讲版.apk`（vc 101356）保留不动；新的是 `SkyADB-v101377-详情页入口版.apk`。两者签名相同，都能覆盖安装，新的直接把旧的盖掉。

---

## 这一版（v10.1377）真实改了什么

下面每一条都在这次的源码 zip 里，可以对着代码核；没做到的写「做不到」，不写成做了。

| 改动 | 具体做了什么 |
| --- | --- |
| 系统全状态监测（新增模块） | 新页面 `SysMonActivity`，四个分页：CPU/热、内存、存储、电源。数据全部来自设备真实节点 `/proc`、`/sys/.../cpufreq`、`thermal_zone`、`cooling_device`、`meminfo`、`dumpsys`，读不到就写「不可用 / 不存在」，不编数据 |
| 采集提速：同来源一次 shell 往返 | 快组 8 项、中组 20 多项**不再一条命令一个 `cat`**：同一来源的读取在 shell 内用内建 `read < 文件` 一次读完（零 fork，不再每项 fork 一次 `cat`），不同来源之间才并行跑 |
| 采样分档可调 | 快组 0.5 / 1 / 2 / 5 秒 / 无限制；中组 3 / 5 / 10 / 30 秒 / 无限制；重命令 手动 / 5 / 10 / 30 / 60 秒 / 无限制。「无限制」等于「跑完立刻再跑」，但重命令强制最小 3 秒间隔，避免一轮接一轮把设备拖死 |
| 降频状态可视化 | 每核拿 `scaling_cur_freq` / `scaling_max_freq` / `cpuinfo_max_freq` 对比：`scaling_max` 被压到硬件上限以下就标「**已降频 · cpuN**」，并单独出一张「降频状态（几档）」卡，把 `cooling_device` 各档当前档位列清楚；全部核心上限等于硬件上限时明确写「未降频」 |
| CPU 频率进度条 | 每个核心一张卡：当前频率 / 上限 / 硬件上限 / governor，配一条按「当前 ÷ 硬件上限」算的占比进度条，一眼看出降没降、降了多少 |
| 唤醒锁强制释放 | 电源页的 `WakeLock 数量` 点开：从 `dumpsys power` 的 Wake Locks 段取真实持有者，用 `ps -A -o PID,UID,NAME` + `pm list packages -U` 反查包名，逐条列出；每条挂「结束应用并释放」，顶部还有「全部释放」。释放后**同一条 `dumpsys power` 回读**，锁还在就如实显示「仍在持有」 |
| Doze 开关与档位 | 电源页的 `Doze 状态` 点开：顶部开关按 `cmd deviceidle enabled deep` 的**真实回读**渲染（开就是开、关就是关），点一下真下发 `disable` / `enable` 并回读确认；下面是档位列表，按 最活跃 → 最不活跃 排序（ACTIVE → IDLE_PENDING → SENSING → LOCATING → IDLE → IDLE_MAINTENANCE），选完真下发：ACTIVE 走 `force-active`，IDLE 走 `force-idle deep`，中间四档只能用 `step deep` 一档档推，推不到就直说「没有生效」，不假装成功。Doze 被禁用时档位整块置灰不可点 |
| 任务管理器 / 应用管理图标修复 | 新增 `AppMetaResolver`：图标走 `ApplicationInfo.loadIcon` 真取，名字走 `PackageManager` 的应用标签；查不到时用 `pm list packages -U` 与 `ps` 反查补齐，仍拿不到就显示包名。有图标的 App 现在都显示真实图标 + 真实应用名，不做占位假图标；清单里补了 `QUERY_ALL_PACKAGES` 权限，否则在 Android 11+ 上根本列不全 |
| 详情页快捷入口 | 设备详情页的「快捷操作」网格里新增「任务管理器」和「系统全状态监测」两张卡，和设置里点进去是同一个页面，不是另写的缩小版 |

### 这一版没做到的（别误会）

- **AOSP 没有「直接释放唤醒锁」的 shell 命令**（`PowerManagerShellCommand` 里没有 `release-wake-lock`）。所以「强制释放」的实际动作是 `am force-stop` 结束持有者进程，内核连带回收它持有的锁 —— 界面文案照实写的是「结束应用并释放」，不是凭空解锁。
- **Doze 中间四档只能逐级 `step deep`**，没有「一步跳到 SENSING」的命令；从 ACTIVE 一次点 IDLE_MAINTENANCE，会连推几步，每一步都回读，推不过去就报没生效。
- **部分 ROM 的 `cmd deviceidle` 被裁掉**：读不到就显示「该 ROM 未开放」，不会给你一个假的「已切换」。
- **`meminfo` 的 PSI（memory pressure）节点很多设备没有**：不存在就显示「memory PSI 不存在」，不硬编。

## 对比

scrcpy 是成熟优秀的 PC 投屏控制工具；原版 SkyADB 是手机端 ADB 管理工具，内置屏幕镜像。下表只区分场景与内置附加能力，不做优劣评判。

| 对比项 | scrcpy | 原版 SkyADB | 本魔改版（v10.1377） |
| --- | --- | --- | --- |
| 主控运行载体 | Windows / Linux / macOS 电脑，命令行为主 | Android 手机 | Android 手机，纯手机对手机，不需要电脑 |
| 镜像声音 | 可采集音频；未加 `--audio-dup` 时设备自身会没声，需手动选参数避开 | 镜像无声音相关开关，无法控制被控端是否静音 | **独立镜像声音开关：关掉采集后被控端照常外放，不会被静音**，与对讲链路互不影响 |
| 双向对讲 | 支持采麦克风，但没有对讲代理兜底流程 | 无 | 双向实时对讲；shell 链路失败可弹窗确认装独立 App 代理兜底 |
| 视频参数 | 命令行自定义码率、帧率、编码 | 镜像画质预设档位 | 新增「**原生**」档：取设备真实上限，音频/码率/帧率/分辨率都有，面板展示实测规格 |
| 文件传输 | PC 拖拽推送，面向电脑工作流 | 目录浏览、单文件上传/下载 | 批量拉取、后台续传，退出页面不断传 |
| 进程监控 | 无内置进程面板 | 应用列表与启停，无进程级数据 | 任务管理器：OOMadj、nice、线程、Binder、网络实时监控，显示真实应用图标与应用名 |
| 摄像头推流 | Android 12+ 支持摄像头镜像 | 无 | 支持摄像头推流、前后置切换 |
| 实时定位 | 无 | 无 | 内置定位桥，多 Provider 降级，超 2 秒无响应自动重启服务 |
| 系统全状态监测 | 无（PC 上另用 top / perfetto 等工具） | 无 | CPU 频率与降频档位、温度节点、内存、存储、电源、PSI，分页查看，可调采样间隔 |
| 唤醒锁查看与释放 | 无面板（需 `dumpsys power` 自己读） | 无 | 列出真实持有者与包名，可逐条 / 全部结束持有者进程，释放后回读校验 |
| Doze 控制 | 无（adb 命令行手动敲） | 无 | 界面开关 + 档位列表，按真实回读渲染，选择后真下发并回读 |

## 功能

- **系统全状态监测**：CPU/热、内存、存储、电源四页，指标搜索框，三档采样频率，读不到就写不可用
- **降频可视化**：每核频率进度条 + 「已降频 · cpuN」标注 + cooling_device 档位卡
- **唤醒锁管理**：持有者列表（tag / uid / pid / 持有多久 / 包名），逐条或全部释放，回读校验
- **Doze 控制**：顶部开关真读真写，档位按活跃度排序，中间档逐级 step 推进
- **高帧率/高码率推流**：4K/2K、120/60fps、H.265，音频/码率/帧率/分辨率均有「原生」档（不设上限，设备能跑多少用多少）
- **镜像声音开关**：关掉后不抢被控端音路，防止目标机被静音
- **实时对讲**：手机录音 → 被控端播放（AudioTrack 代理，只放音不录音、不弹界面）
- **摄像头推流 + 前后置切换**
- **快速任务管理器**：OOMadj、nice、线程数、Binder、网络实时监控，真实图标与应用名
- **文件拉取/批量/后台传**
- **定位桥**：1 秒间隔取点，超时自动重启（页面显示重启次数，不给你假状态），取点方式二选一（装 APK 或 shell 直推）

## 采样为什么这么快，又为什么「无限制」不一定更快

- 每个 `cat` 在设备侧都是一次 fork：一轮快组 170+ 次 fork，光调度就够把机器拖卡。这一版把同一来源的读取缝进**一次 shell 往返**，在 shell 里用内建 `read` 读文件（零 fork），只有跨来源才并行。
- 所以「一条命令一个协程」的写法被放弃了 —— ADB 连接是串行的，硬拆并发只是把排队搬到了协议层，实测更慢。
- 「无限制」= 上一轮跑完立刻开下一轮，没有固定间隔。设备慢或正在被别的重负载抢占时，它的实际周期会比 5 秒档还长，看着就像「更慢了」；想要稳定刷新节奏就选固定档位。重命令最小 3 秒间隔，是刻意留的。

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

1. 下仓库里的 `SkyADB-v101377-详情页入口版.apk`（老的 `SkyADB-实时对讲版.apk` 也在，想回退就装它）
2. 直接装。签名固定，以后升级可**覆盖安装**，不用先卸载
3. 目标机开 USB 调试或「无线调试」就能用；要跨网络就先自己组网（如 Tailscale）

当前版本：`versionCode 101377` / `versionName 10.1377` / 包名 `com.sky22333.skyadb` / `minSdk 24`
APK 大小：20 221 788 B（19.3 MiB）
SHA-256：`9269e88280fdb98d22ec608fe17bb91e14f38b2d5965b95ec7208f50e287b75e`

安装后进「设备详情 → 快捷操作」就能看到「任务管理器」「系统全状态监测」两个入口，跟设置里的是同一个页面。

## 环境要求

- **Android 10 / API 29** 及以上最稳（对讲桥 `targetSdk 29`，「无线调试」配对需 Android 11+）；
  主 App `minSdkVersion 24`，Android 7.0+ 能装，但低版本只能用 USB/OTG
- ADB / 无线调试（USB 调试或「无线调试」配对）
- 跨网络远控需自行准备 Tailscale 等组网（本仓库不含中转服务器、Token、内网地址）
- 系统监测里的部分指标依赖机型：`cooling_device`、`thermal_zone`、PSI 节点在部分 ROM 上不存在，页面会照实写「不可用」

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| `SkyADB-v101377-详情页入口版.apk` | 本版已签名安装包（vc 101377） |
| `SkyADB-source-v101377.zip` | 本版完整源码（可离线构建，已剔除 keystore / 签名口令 / `local.properties`） |
| `SkyADB-实时对讲版.apk` | 上一版安装包（vc 101356），保留供回退 |
| `SkyADB-source-v101356.zip` | 上一版源码 |
| `LICENSE` | GNU GPL-3.0 全文 |

## 构建

```bash
unzip SkyADB-source-v101377.zip -d skyadb && cd skyadb
# 需要 JDK 17+（本项目用 JDK 21）、Android SDK Platform 37 / Build-Tools 37.0.0
echo "sdk.dir=/path/to/android-sdk" > local.properties
./gradlew :app:assembleRelease
```

签名口令走环境变量 `KEY_STORE_PASSWORD` / `KEY_PASSWORD`（源码里不含任何口令或 keystore）：

```bash
KEY_STORE_PASSWORD=*** KEY_PASSWORD=*** ./gradlew :app:assembleRelease
```

`src-extra/` 是主工程 assets 里预编译产物的**源码**，方便审计与复现：

- `VoiceServer.java` —— shell/app_process 端播放器（`com.sky22333.voice`）
- `LocationBridge.java` —— shell 端定位桥（`com.sky22333.loc`）
- `bridges/voicebridge/` —— 对讲桥 App 源码 + 清单
- `bridges/locbridge/` —— 定位桥 App 源码 + 清单

这一版新增的源码位置（想改监测逻辑看这几个文件）：

| 文件 | 作用 |
| --- | --- |
| `sysmon/SysMonRepository.kt` | 快 / 中 / 重三组命令表，`runGroups` 并行调度，指标解析 |
| `sysmon/SysMonViewModel.kt` | 三档采样循环、间隔控制、重命令最小间隔 |
| `sysmon/SysMonScreen.kt` | 四页 UI、指标搜索、进度条 |
| `sysmon/WakeLockManager.kt` | `dumpsys power` 解析 + 包名反查 + force-stop 释放 + 回读 |
| `sysmon/DozeManager.kt` | `cmd deviceidle` 开关与档位推进、回读判定 |
| `localapps/AppMetaResolver.kt` | 应用图标 / 应用名三级来源解析 |
| `ui/device/DeviceScreen.kt` | 详情页快捷操作网格（本次新增两个入口） |

## 已知限制与避坑

- **shell 下 `app_process` 的 `AudioTrack` `PlayerBase` 无有效 `Context`**：直接播会 NPE / E_NOCONTEXT，必须走桥接 App —— 这就是加「确认后装桥接 APK」分支的原因
- **部分机型 RAW 拍照被 shell uid 2000 拒绝**：系统权限限制，不是 bug，换 JPEG/常规模式
- **vivo 关联启动/省电策略可能杀后台**：i管家 → 权限管理 → 自启动/关联启动，给主 App 和 `com.sky22333.voicebridge` 放行，并允许后台高耗电
- **4K/120fps 发热降频/OOM**：长时间高码率推流会温控降频、严重时被 LMK 杀；先用「原生」档下的实测面板看设备上限再降档
- **结束持有者进程会连带杀掉那个 App**：唤醒锁释放是 force-stop，正在前台用的 App 也会被结束 —— 这是 AOSP 没有直接解锁命令的代价
- **监测页的重命令别开「无限制」**：`dumpsys`、`logcat` 这类命令本身就要秒级时间，连跑只会发热掉电
- 若你用的是被魔改过的 ROM，ADB 授权弹窗可能不弹或自动拒绝，先在开发者选项里清掉旧授权重试

## FAQ

**要不要 root？** 不要。走 ADB 授权。
**能控 iPhone 吗？** 不能，对端必须是支持 ADB 的安卓设备。
**为什么别人能 4K 我不能？** 看编码器与散热，App 里的实测面板会告诉你这台机器的真实上限。
**为什么「无限制」比固定档位还慢？** 「无限制」是跑完立刻跑，没有节奏保证；设备忙的时候一轮会被拖长。要稳定就看 1 秒 / 2 秒档。
**唤醒锁「释放」是把锁解开吗？** 不是。AOSP 没有这个命令，实际是结束持有该锁的进程，再由内核回收。
**会偷偷传数据吗？** 代码全在仓库里，无中转服务器，无统计上报。

## English

SkyADB (modded fork, v10.1377) is a phone-to-phone ADB console for Android: screen mirroring up to 4K/120fps H.265, an audio switch that keeps the target device audible, camera streaming, batch/background file transfer, a real-time task manager with genuine app icons and labels, two-way audio intercom with a bridge-APK fallback, a location bridge, plus a full-device monitor (CPU frequency / throttling levels, thermals, memory, storage, power) with configurable sampling, wake-lock inspection with force-release, and Doze enable/level control that reads back the real state. No PC, no root. GPL-3.0, full source included.

## 安全与合规

- 仅用于**自有设备调试与学习**
- 禁止用于公网攻击、盗刷、黑产工具或侵犯他人设备与隐私的场景
- 本仓库**不含**任何 Token、私钥、keystore、签名口令、内网 IP 或中转服务器地址；`local.properties`、`*.jks`、`*.keystore` 已在 `.gitignore` 排除

## 开源协议

- **GNU GPL-3.0**，全文见 [LICENSE](LICENSE)
- 原版 SkyADB 本身即 GPL-3.0（`Copyright (C) 2026 github.com/sky22333`），本仓库修改部分（实时对讲桥接、定位桥、「原生」档与实测面板、镜像声音开关、系统全状态监测、唤醒锁与 Doze 控制、应用元信息解析等）同样以 GPL-3.0 开源
- 可自由使用、修改、再分发；分发衍生作品必须同样开源并提供完整源码（含本仓库修改）

## 致谢

- 上游：[sky22333/skyadb](https://github.com/sky22333/skyadb)
- 推流内核参考：[Genymobile/scrcpy](https://github.com/Genymobile/scrcpy)
- 感谢上游作者与所有提交者
