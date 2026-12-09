# 干活规程（按本机实际情况）

> 讲「怎么动手」，不讲「怎么说话」。说话看 `how-to-work.md`。
> 环境：Android 手机 + Termux + proot Ubuntu（`/root`），`/sdcard` 与它同一个分区。没有 PC。

## 一、真正的瓶颈是内存，不是磁盘

2026-12-09 实测：

| 项 | 数值 | 含义 |
|---|---|---|
| 磁盘 | 107 G，空 56 G | **不紧张**，别花时间清磁盘 |
| 内存 | 5.7 G，可用约 1.7 G | 紧 |
| 交换分区 | 4.2 G，已用 2.6 G | 已经在换页，重活一多就卡 |
| CPU | 6 核 | proot 里重活基本单线程 |

所以：

- **一次只干一件重活**。跑 gradle 的时候别同时跑 jadx、别同时开一堆网页
- 构建前先看内存：`free -m`，可用低于 800 M 就先清一清再跑
- 构建参数固定用 `-Xmx900m`（debug）/ `-Xmx850m --max-workers=1`（release），**别加大**，会 OOM
- 卡死先怀疑内存和换页，不是先怀疑代码

## 二、四个东西丢了要重装，别当垃圾清

| 资产 | 位置 | 丢了会怎样 |
|---|---|---|
| Android SDK | `/root/android-sdk`（457 M） | 重下 platform-tools + platform 34 + build-tools，很慢 |
| aapt2 转译方案 | `/root/x86root`（17 M）+ 包装脚本 `/root/aapt2` | **这是你这台机器最麻烦的一步**：aapt2 只有 x86_64 版，靠 qemu 转译 + amd64 的 libc/libstdc++ 才跑得起来。删了要重新解 deb 包 |
| Gradle 8.9 | `/root/gradle-8.9`（145 M） | 去腾讯镜像重下 145 M |
| 签名密钥 | `/root/.android/debug.keystore` | **线上版本就更新不上**（签名变了，只能卸载重装，数据全丢） |

`debug.keystore` 必须另存一份到 `/sdcard/Download/DSH-Go/`，只留 `/root` 里等于只有一份。

## 三、构建：规矩固定，别每次试

```sh
# 每次先清锁，否则 journal 锁报错
pkill -9 -f GradleDaemon

export ANDROID_HOME=/root/android-sdk
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-arm64
export PATH=$JAVA_HOME/bin:$PATH

# debug，约 2 分钟
/root/gradle-8.9/bin/gradle :app:assembleDebug --no-daemon -Dorg.gradle.jvmargs=-Xmx900m

# release，8~16 分钟（R8 吃内存，只跑一个）
/root/gradle-8.9/bin/gradle :app:assembleRelease -x lintVitalRelease --no-daemon \
  --max-workers=1 -Dorg.gradle.jvmargs=-Xmx850m
```

- 构建前先报预计时间，超过 10 分钟要我先同意
- **一次只跑一个构建**，两个并行必 OOM
- 失败先清锁重试一次，还失败再看日志，别盲试

## 四、文件放哪

| 放什么 | 放哪 | 为什么 |
|---|---|---|
| 成品 APK、安装包、要交给我的东西 | `/sdcard/Download/DSH-Go/` | `/sdcard` 是唯一能被别的 App（含甲壳虫 ADB 助手）读到的地方 |
| 草稿、反编译、解包、临时脚本 | `/root/scratch/<项目>/` | 可重建，别混进项目根 |
| 项目源码 | `/root/<项目名>/` | 长期留 |
| 回收站 | `/root/.trash/YYYYMMDD/` | 删东西先移这里 |

- 反编译产物（jadx_out、apktool_out）一律进 `scratch/`，不要放项目根
- 装表取包也从 `/sdcard/Download/DSH-Go/` 拿

## 五、删除：先看再删

先出清单：**路径 / 大小 / 为什么能删**，等我说「删」。

| 类别 | 例 |
|---|---|
| ✅ 可清（能重建） | `scratch/` 里的反编译输出、`app/build/`、下载的 zip 安装包 |
| ⚠️ 先问我 | 备份目录、素材（开机动画帧）、旧版本 APK、`.gradle` 缓存 |
| 🚫 永不删 | 源码、`debug.keystore`、`/sdcard/Download/DSH-Go/` 的成品、上面第二节那四个资产 |

删就 `mv` 到 `/root/.trash/`，不直接 `rm`。

## 六、手表特别说明

- OPPO Watch 2：Android 8.1，**无 root**，0.86 G 内存。不要用需要 root 的方案，不要在上面跑重活
- 手表调试靠甲壳虫 ADB 助手（USB 走充电底座）或无线调试；手表端开不了无线调试时，改用 `/sdcard` 中转
- 装不上先看签名冲突：卸载旧包再装

## 七、进度：随时知道到第几步

每轮回复开头一行：

```
第 3/7 步 · 正在核对构建配置
```

结尾一行：

```
下一步：装表试跑，看布局
```

每个项目一份 `STATE.md`（放项目根）：

```md
# 当前状态
- 阶段：v2.1.1 待真表验证
- 已完成：构建通过、签名核对
- 正在做：手表布局
- 下一步：装表看布局 → 充值后测接口
- 坑：release 固定 debug 签名，换机前先备份 keystore
```

开新会话先读它，不要凭上一个会话的记忆开工。交接给别的 Agent 时，`STATE.md` + 源码包 + keystore 三样一起给。

## 八、错误沉淀

- 同一个错犯第二次 → 写进 `docs/常见错误.md`，别再口头道歉
- 格式：`现象 → 根因 → 下次怎么避免`
- 想复用就升级成 `~/.agents/skills/` 里的技能，但先写文档

## 九、成本

- 动手前报：预计多久、多少 token、要不要下载
- 能复用上次的产物就复用（`scratch/` 里的反编译结果、已下好的 SDK）
- 别为了「干净」重下已经有的东西——在你这台机器上，下载比删除贵
