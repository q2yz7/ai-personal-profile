# 工具与环境

> 填了这些，AI 就不用每次问我"你用什么系统"。想到什么加一行就行。

## 设备

> ⚠ 这是**用户手里的设备清单**，不是你的运行环境。你跑在哪台机器上，以你自己探测到的结果为准；不要假设自己是下面任何一台，也不要把它们叫作"本机"。

| 设备 | 系统 |
|---|---|
| 华为 MatePad 11 (2021) DBY-W09 | HarmonyOS 4.2 + Magisk 27.0（已 root）；Vector 2.2 + Zygisk Next 1.5.3；InxLocker 1.6 + InstallerX 接管系统安装器 |
| vivo V2507A（Android 手机） | Android 16（SDK 36），装甲壳虫 ADB 助手 |
| OPPO Watch 2 42mm | Android 8.1（API 27），方屏 372×430，USB 走充电底座 |
| TicWatch Pro 3 | Wear OS 3，圆屏 454×454 |

## 上次项目的构建环境（可复用）

| 项 | 内容 |
|---|---|
| 代码位置 | `/root/dsh-watch-lite`（Kotlin + Compose） |
| SDK | `/root/android-sdk`，platform 34 + build-tools 34.0.0 |
| Gradle | `/root/gradle-8.9/bin/gradle` |
| aapt2 | 只有 x86_64 版，经 `/root/aapt2` 包装脚本用 qemu 转译；`gradle.properties` 里 `android.aapt2FromMavenOverride=/root/aapt2` |
| debug 构建 | `pkill -9 -f GradleDaemon` 后 `:app:assembleDebug --no-daemon -Dorg.gradle.jvmargs=-Xmx900m`（约 2 分钟） |
| release 构建 | `:app:assembleRelease -x lintVitalRelease --no-daemon --max-workers=1 -Dorg.gradle.jvmargs=-Xmx850m`（8–16 分钟，R8 吃内存） |
| 产物 | `app/build/outputs/apk/release/app-release.apk`，复制到 `/sdcard/Download/DSH-Go/` |

## 我的环境特点

- **没有 PC**：所有操作在手机或平板上完成，桌面端工具（Android Studio、ADB 命令行）基本用不了
- 组装环境、编译、改仓库都靠手机端：Termux/Ubuntu 环境、GitHub 网页或手机端 git
- 不固定在一台设备上工作，东西要能跨设备打开
