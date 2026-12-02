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

## 手机端开发环境（实测可用，无 PC）

前提：Android 手机 + Termux；手表调试用「甲壳虫 ADB 助手」。

**1. 装 Ubuntu 环境（proot，免 root）**
```
pkg update && pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu
```

**2. 装 JDK 与 Android SDK**
```
apt update && apt install -y openjdk-17-jdk unzip
# 下载 commandlinetools-linux-*.zip 到 /root/sdk-dl/
mkdir -p /root/android-sdk/cmdline-tools
cd /root/android-sdk/cmdline-tools && unzip /root/sdk-dl/cmdline.zip && mv cmdline-tools latest
export ANDROID_HOME=/root/android-sdk JAVA_HOME=/usr/lib/jvm/java-17-openjdk-arm64
yes | $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager --licenses
$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager "platform-tools" "platforms;android-34" "build-tools;34.0.0"
```

**3. 解决 aapt2 只有 x86_64 的问题（关键一步）**
```
apt install -y qemu-user-static
# 从 aliyun 镜像取 amd64 的 libc6/libstdc++6/libgcc-s1/zlib1g，dpkg-deb -x 解到 /root/x86root
# 写包装脚本 /root/aapt2，用 qemu-x86_64-static -L /root/x86root 调 build-tools 里的 aapt2
```
项目 `gradle.properties` 加：`android.aapt2FromMavenOverride=/root/aapt2`

**4. Gradle**
```
# 从 mirrors.cloud.tencent.com/gradle 下 gradle-8.9-bin.zip，解压到 /root/gradle-8.9
```

**5. 构建（每次先清锁，避免 journal 锁报错）**
```
pkill -9 -f GradleDaemon
export ANDROID_HOME=/root/android-sdk JAVA_HOME=/usr/lib/jvm/java-17-openjdk-arm64 PATH=$JAVA_HOME/bin:$PATH
# debug，约 2 分钟
/root/gradle-8.9/bin/gradle :app:assembleDebug --no-daemon -Dorg.gradle.jvmargs=-Xmx900m
# release（R8，8–16 分钟，内存吃紧时用 -Xmx850m --max-workers=1）
/root/gradle-8.9/bin/gradle :app:assembleRelease -x lintVitalRelease --no-daemon --max-workers=1 -Dorg.gradle.jvmargs=-Xmx850m
cp app/build/outputs/apk/release/app-release.apk /sdcard/Download/DSH-Go/
```

**6. 装到手表**
- 手表开 USB 调试（OPPO 走充电底座）或用无线调试
- 甲壳虫 ADB 助手连上后执行 `adb install -r /sdcard/Download/DSH-Go/xxx.apk`
- 装不上先看是不是签名冲突：卸载旧包再装

**替代方案**：仓库推到 GitHub，用 Actions 跑 `assembleDebug` 出包再下载（手机只负责装）。免费公开仓库不限构建次数。

## 我的环境特点

- **没有 PC**：所有操作在手机或平板上完成，桌面端工具（Android Studio、ADB 命令行）基本用不了
- 组装环境、编译、改仓库都靠手机端：Termux/Ubuntu 环境、GitHub 网页或手机端 git
- 不固定在一台设备上工作，东西要能跨设备打开
