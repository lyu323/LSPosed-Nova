# LSP Nova v2.1.0 · 双版本共存

> 基于官方 https://github.com/LSPosed/LSPosed.git 源码（master `df74d83eb03a`）的**完整**模块管理器，
> 不是演示壳。v2.1.0 彻底解决「已安装更高版本」冲突，并新增环境体检、帮助中心、双版本共存说明。

## 🔧 截图那个报错，已修好

「已安装更高版本 LSP Nova (1.9.2)，无法安装」的根因是旧版和手机上另一个管理器**共用了包名**
`org.lsposed.manager`，且版本号由 git 提交数推导（约 4203），容易被系统判为降级。

v2.1.0 的修复：

| 项 | 旧版 | v2.1.0 |
| :-- | :-- | :-- |
| 包名 | `org.lsposed.manager` | **`com.lyu323.lspnova.manager`**（全新） |
| versionCode | ~4203（动态） | **17000**（固定高位） |
| versionName | 1.9.2 | 2.1.0 |
| namespace | 跟包名走 | 固定 `org.lsposed.manager`（R 类零改动） |
| minSdk | 27 | 27（保持，见下方版本边界说明） |

包名一换，系统就当它是**全新的独立应用**安装，不会再和任何已装管理器比较版本，也不会覆盖谁。

## 📦 一个 Release，四个产物

Release 页：https://github.com/lyu323/LSPosed-Nova/releases/latest

| 文件 | 直链 | 用途 |
| :-- | :-- | :-- |
| 经典版 APK | **https://github.com/lyu323/LSPosed-Nova/releases/latest/download/LSP-Nova-Manager.apk** | Android 8.1~14 |
| 经典版框架 zip | **https://github.com/lyu323/LSPosed-Nova/releases/latest/download/LSP-Nova-Framework.zip** | 模块 id `zygisk_lsposed` |
| Pro 版 APK | **https://github.com/lyu323/LSPosed-Nova/releases/latest/download/LSP-Nova-Pro-Manager.apk** | Android 8.1~**17** |
| Pro 版框架 zip | **https://github.com/lyu323/LSPosed-Nova/releases/latest/download/LSP-Nova-Pro-Framework.zip** | 模块 id `zygisk_vector` |

## 🤝 互不干扰 + 两个都能激活

三个包名两两不同，数据目录、桌面图标、签名全都独立：

| 管理器 | 包名 | 框架模块 id |
| :-- | :-- | :-- |
| 官方原版 | `org.lsposed.manager` | `zygisk_lsposed` |
| LSP Nova 经典版 | `com.lyu323.lspnova.manager` | `zygisk_lsposed`（本仓库 zip） |
| LSP Nova Pro | `com.lyu323.lightclean.manager` | `zygisk_vector` |

- **两个管理器 App 可同时安装、同时打开**，谁也不会覆盖谁，原来的管理器不用卸载
- ⚠️ **但同一时刻只有一个框架能接管系统**：Vector 与 LSPosed 的 daemon 共用同一个
  `/data/adb/lspd`（数据库、socket、lock、manager.apk），谁先抢到谁提供 `ILSPManagerService`。
  两个框架模块同时启用时，只有对应的那一个管理器会显示「已激活」，另一个显示「未激活」。
  **不是 zip 没刷上，是两个框架在抢同一个位置。**
- 因此 Vector 的刷机脚本会自动禁用所有 LSPosed 系模块（v2.1.1 起按 `module.prop` 全量扫描，
  不再只认 `zygisk_lsposed` 一个目录）。刷完**必须重启**。
- 想切回官方 LSPosed：在 Root 管理器里禁用 `Vector`、重新启用 `LSPosed`，再重启即可，数据都保留。

## 🩺 刷了 zip 还是「未激活」——先看这里

这是本仓库最高频的问题，**不是 zip 坏了，也不是没刷成功**。

### 现象

- Root 管理器里 `Vector` 模块已启用 ✔️
- 官方 `LSPosed 2.2.2 (7954)` 也已激活 ✔️
- 但 Pro / 经典版管理器首页显示「未激活」，系统状态页里
  「SELinux 策略 未加载」「系统框架 未注入」，唯独「Dex 优化器包装 支持」

### 根因（源码级）

1. `FileSystem.kt` 把 daemon 数据目录写死为 **`/data/adb/lspd`**：
   `modules_config.db`、`.cli_sock`、`lock`、`manager.apk` 全在这里。
   Vector 和 LSPosed 用的是**同一个目录**。
2. 两个 Zygisk 框架都要往 system_server 注册 `ILSPManagerService`，
   只有一个能成功。谁先激活谁占住，另一个的 daemon 起不来。
3. 原版 `customize.sh` 只检查固定目录 `/data/adb/modules/zygisk_lsposed`。
   闭源 LSPosed 2.2.x 换了模块 id，逃过了这个检查 → 两个框架都启用 →
   Vector daemon 没起来 → 管理器 binder 连不上 → 「未激活」。
4. 「Dex 优化器包装 支持」是**本地文件检查**，那个 wrapper 恰好是已激活的
   官方 LSPosed 注入的，所以看起来「部分正常」，特别容易误判。

### 立刻修好（不用重刷，3 步）

1. KernelSU / Magisk → 模块 → 找到官方 **`LSPosed 2.2.2 (7954)`** → **关闭开关（禁用）**
2. 保持 **`Vector v3.0.1`** 和 **`Zygisk Next`** 启用
3. **重启手机**（必须）→ 打开 Pro 管理器 → 显示「已激活」

> 此时官方原版管理器会变成「未激活」，这是正常的：框架归谁，谁的管理器才亮。

### 防止复发（v2.1.1 已修）

`LSP-Nova-Pro-Framework.zip` 的 `customize.sh` 改为扫描所有模块的 `module.prop`，
按 id 和名称禁用**每一种** LSPosed 框架（Zygisk / Riru / 闭源 2.2.x），
但**不会误伤 Zygisk Next**（它是 Zygisk 实现，必须保留）。
只创建 `disable` 标记、不删数据，随时能切回来。刷完会打印被禁用的模块列表并提醒重启。

### 想两个都用？

两个 **App** 能共存，但两个**框架**不能同时激活。按系统版本二选一：

| 系统 | 启用哪个框架 | 亮哪个管理器 |
| :-- | :-- | :-- |
| 8.1 ~ 14 | 经典版 `zygisk_lsposed` | 经典版 / 官方原版 |
| 15 / 16 / 17 | Pro `zygisk_vector` | Pro 版（`com.lyu323.lightclean.manager`） |

切换时：禁用 A、启用 B、重启。不用卸载任何东西。

## 🆕 新增功能

- **环境体检卡**：只读显示系统版本 / ABI / 框架连接状态 / 该用哪条版本线，不申请 Root 权限
- **帮助中心**：内置 FAQ，覆盖安装冲突、共存、Android 7、15/16/17 四个高频问题
- **一键诊断增强**：复制包名、versionCode、API、ABI、建议版本线，求助时直接粘贴
- **双版本说明卡**：直接在首页讲清两个图标的关系，附 Pro 下载入口
- 首页新手 4 步引导、模块仓库、检查更新按钮保留；品牌紫主题、圆角描边卡片保留

官方功能原样保留：模块启用/停用、作用域、日志、模块仓库、框架更新、19 色主题、深浅色、寄生管理器、备份恢复。

## 📱 版本适配（如实说明）

| 系统 | 管理器 | 框架能否激活 |
| :-- | :-- | :-- |
| Android 7（API 24/25） | ❌ 不支持 | ❌ 不支持 |
| Android 8.1 ~ 14 | ✅ 经典版 / Pro 都可 | ✅ 经典版 zip |
| Android 15 / 16 / 17 | ✅ Pro 版 | ✅ Pro zip（Vector 支持到 17） |

**Android 7 为什么没做**：app 依赖的 `:services:manager-service` 声明 `minSdk 27`，
manifest merger 直接拒绝降版本；且 `HomeFragment` 等使用 `java.nio.file`（API 26+）。
用 `tools:overrideLibrary` 强行压到 24 能装，但打开首页就会因缺类崩溃——那是假适配，
所以保留官方的 8.1 下限。LSPosed 与 Vector 的 ART 注入核心本身也不支持 Android 7，
7.0/7.1 请改用 EdXposed / Riru 老方案。

官方 LSPosed 源码 2024-01-07 停更，ART 注入核心最高只到 Android 14，**不换整套核心没法上 15+**，
所以 15/16/17 由 Pro 线（JingMatrix/Vector 最新源码）覆盖，不是把经典版硬改个数字假装支持。

## 🚀 新手 4 步

1. Magisk v24+ 开 Zygisk（KernelSU / APatch 配 Zygisk 模块）
2. Root 管理器 → 模块 → 从本地安装 → 选**对应系统版本的**框架 zip → **重启**
3. 装对应 APK，打开首页看「环境体检」里的框架状态和「已激活」
4. 模块页开开关 → 进模块选作用域 → 勾目标 App

⚠️ 只装 APK 不刷 zip 会显示「未激活」，zip 才是框架本体。

## 🔨 自己构建

Actions 手动运行 `Nova Build (APK + Framework Zip)`，会自动编译经典版两个产物、发布 Release，
并从 Pro 仓库附带 Pro 版两个产物。本地：

```bash
git clone --recurse-submodules https://github.com/lyu323/LSPosed-Nova.git
./gradlew :app:assembleRelease zipAll
```

构建环境：Gradle 8.5 / AGP 8.2.1 / JDK 17 / SDK 34 / NDK 26.1.10909125 / CMake 3.22.1，
libxposed 依赖锁在 2023-10 的 API 100 快照（见 [NOVA.md](NOVA.md)）。

## 📄 协议

GPL-3.0，保留官方 LICENSE 与全部版权声明。本项目为个人定制，与 LSPosed 官方无关联。
